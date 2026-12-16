# Stardome SEAD Gateway

**Single public HTTPS entry point for a SEAD node.** Terminates TLS, enforces
auth, and routes to the internal gRPC services (sead-core, edge-service,
source-data-service, pin-service) over the shared `sead-network` bridge.
Runs as a sidecar alongside each SEAD stack. The gateway is a **pure router**:
it holds no storage/IPFS logic or CID state — every storage call (pin,
retrieve, CID resolution) moves over gRPC to the pin service.

## Architecture

```mermaid
graph LR
    subgraph "Public Internet"
        Client[Third-party / cross-org clients]
    end

    subgraph "SEAD Node"
        GW[Go Gateway :30080<br/>TLS · auth · validate · route · metrics]
        SC[sead-core :50051 gRPC]
        ED[edge-service :50055 gRPC]
        SD[source-data-service :50053 gRPC]
        PS[pin-service :50056 gRPC<br/>sead_rpc.Storage — sole storage authority]
        GW -->|gRPC| SC
        GW -->|gRPC| ED
        GW -->|gRPC| SD
        GW -->|gRPC| PS
    end

    Client -->|HTTPS| GW
```

The gateway is the **only** public surface of a SEAD node. The C++ services are
**gRPC-only** and publish no public HTTP ports — they are reachable only on the
internal `sead-network` bridge. Cross-node sync fetch is gateway↔gateway HTTPS,
with the gateway's gRPC Sync server (`/sead_rpc.Sync`) on `GATEWAY_GRPC_PORT`
(50054) serving `gossip-node`'s cross-node fetch requests.

The pin service (`pin-service:50056`) owns the IPFS boundary and is the **sole
storage authority**. The gateway's `/pin`, `/cid`, and verify `resolveCID`
route to the pin service over gRPC; the pin service implements the
`sead_rpc.Storage` gRPC service (`AddToIPFS`, `RetrieveFromIPFS`,
`ResolveCIDByPayloadHash`) using Go's `net/http` with correct TLS. There is no
storage-gateway service anymore.

## Deploy

### Standalone gateway vs the combined SEAD stack

The gateway is **already bundled** inside the `stardome-sead`
[`docker-compose.remote.yml`](https://github.com/Stardome-technology/stardome-sead/blob/main/docker-compose.remote.yml)
as a `gateway` service. That combined stack is the normal path for a full SEAD
node — you should **not** deploy this repo's gateway alongside it, or you'll get
two gateways fighting over port `30080`.

In the combined stack the cert mount is `./secrets:/etc/gateway/certs:ro`, so
`server.crt` + `server.key` go in `~/stardome-sead/secrets/`. In this
standalone repo the mount is `./certs:/etc/gateway/certs:ro`, so they go in
`~/stardome-sead-gateway/certs/`. The deployed file names are the same either
way.

**The private key must be readable by uid `10001`.** From `v0.1.0` the gateway
image runs as `sead` (uid/gid `10001`), and it drops all capabilities, so it
obeys file permissions like any user — root included. A `server.key` at mode
`0600` owned by anyone else, root or your login user, makes the gateway exit at
start with `permission denied` and crash-loop. Set the owner and mode on the
host, in the directory the compose file mounts:

```bash
# Group-readable by 10001: the host usually has no `sead` user, so use the
# numeric gid. `root:10001 0640` keeps the key out of the operator's hands.
sudo chown root:10001 certs/server.key
sudo chmod 640 certs/server.key
sudo stat -c '%U:%G %a' certs/server.key   # → root:10001 640
```

`server.crt` is public and needs no special ownership. On Docker Desktop the
mounted file appears to the container as owned by its user, so the mode alone
is enough there.

The **standalone** gateway repo is for cases where you want the gateway as the
single public HTTPS entry point **without** running the full C++ services, or
where the gateway runs on a separate host/VM from its backend:

- **IPFS-auth / minimal stack** — a minimal `sead-core` + gateway node that only
  exposes IPFS pinning (see
  [stardome-ipfs](https://github.com/Stardome-technology/stardome-ipfs)).
- **Gateway on its own host** — you run `stardome-sead` on node A and put this
  gateway on node B, pointing `SVC_*_GRPC` at A's services. Both must be on the
  same `sead-network` bridge (or the target must otherwise be DNS-resolvable
  from the gateway container).

In every case, at least one `sead-core` is required so the gateway can resolve
keys; the gateway cannot serve events/pins on its own.

### Prerequisites

- Docker + Docker Compose plugin
- A running SEAD stack (see [stardome-sead](https://github.com/Stardome-technology/stardome-sead))
- The gateway image is pre-built at
  `ghcr.io/stardome-technology/stardome-sead-gateway` (multi-arch amd64 +
  arm64). `docker-compose.remote.yml` pins it as
  `<tag>@sha256:<digest>` — a release tag plus the digest of the multi-arch
  index — so a node runs that build until the pin is bumped. Do not switch it
  back to `:latest`: the tag moves with every publish, and from `v0.1.0` the
  image runs as uid `10001`, which changes what it can read on the host.

### Quick start

```bash
# 1. Configure runtime env
cp .env.example .env
#    edit .env — set SEAD_AUTH_SECRET, TLS, and service targets

# 2. Pull and run (joins the existing sead-network bridge)
docker compose -f docker-compose.remote.yml pull
docker compose -f docker-compose.remote.yml up -d

# 3. Verify (TLS on by default; -k for self-signed)
curl -k https://localhost:30080/health
```

> **Network:** the gateway joins the external `sead-network` bridge that the
> SEAD stack creates. It resolves the internal services by their compose
> service names (`sead-core`, `edge-service`, `pin-service`,
> `source-data-service`). Start the SEAD stack first so the network exists.

### TLS: public cert (production) vs self-signed (isolated/own-party)

The gateway terminates TLS using the certificate and key you point
`GATEWAY_TLS_CERT`/`GATEWAY_TLS_KEY` at. Choose based on who connects to
`:30080`:

- **Production / cross-org (default posture) — public cert.** Use a
  Let's Encrypt (or other CA) certificate for the gateway's public hostname.
  Third-party orgs' brokers/nodes then trust it through the standard PKI with
  no manual CA distribution. Get and renew one with `certbot` as
  [Getting a Let's Encrypt certificate with certbot](#getting-a-lets-encrypt-certificate-with-certbot)
  describes.
- **Isolated / own-party only — self-signed.** For isolated deployments where
  every node is under your control, a self-signed cert avoids public cert
  issuance. Mount `./certs/server.{crt,key}` and have your own clients trust
  the CA (`SEAD_CA_CERT` in the broker/explorer). Do **not** use this for a
  gateway reachable by genuine third parties.

> **Why not a CA "over the SEAD"?** SEAD already has its own trust model (the
> DAG: org genesis → edge authorization → XMSS signatures). TLS is only
> *transport* encryption — it must not become a second authority layered on
> top of the DAG. Keep transport trust (public PKI at the edge, private CA/mTLS
> internally) separate from SEAD identity.

#### Where the certificate lives: host path vs container path

`GATEWAY_TLS_CERT`/`GATEWAY_TLS_KEY` default to `/etc/gateway/certs/server.crt`
and `server.key` — **paths inside the gateway container**. The host has no
`/etc/gateway`: Compose bind-mounts a host directory there read-only, and that
host directory is where you place the pair.

| Deployment | Host directory (mount source) | Container path |
|---|---|---|
| Combined SEAD stack (`stardome-sead` compose) | `<stack clone>/secrets` | `/etc/gateway/certs` |
| This repo, standalone | `./certs` | `/etc/gateway/certs` |

So on a full node the files are `<stack clone>/secrets/server.crt` and
`server.key` — never `/etc/gateway/...` on the host. The gateway reads its
certificate **only at startup**: after replacing the pair, restart the gateway
container.

#### Getting a Let's Encrypt certificate with certbot

certbot and the gateway never share a path. certbot issues into
`/etc/letsencrypt/live/<domain>/`; the gateway reads only its mounted
`secrets/` (or standalone `certs/`) directory. The two files the gateway
needs are **copies** of two of certbot's files, under fixed names:

| certbot issues (host) | the gateway reads (container) | copied to (host) |
|---|---|---|
| `/etc/letsencrypt/live/<domain>/fullchain.pem` — leaf + intermediate chain | `/etc/gateway/certs/server.crt` | `<mount>/server.crt` |
| `/etc/letsencrypt/live/<domain>/privkey.pem` — the private key | `/etc/gateway/certs/server.key` | `<mount>/server.key` |

(`<mount>` = `<stack clone>/secrets` or the standalone clone's `certs` — see
[Where the certificate lives](#where-the-certificate-lives-host-path-vs-container-path).)
The other certbot files (`cert.pem` alone, `chain.pem`) are not what the
gateway wants: it needs the **full chain** as `server.crt`. Nothing is
automatic: a renewal lands only in `/etc/letsencrypt/`, so a **deploy hook**
is what copies the pair into the mount and restarts the gateway. One-time
setup and renewal are the same two `install` commands:

```bash
sudo install -m 0644 -o root -g 10001 \
  /etc/letsencrypt/live/<domain>/fullchain.pem <mount>/server.crt
sudo install -m 0640 -o root -g 10001 \
  /etc/letsencrypt/live/<domain>/privkey.pem  <mount>/server.key
sudo docker restart stardome-sead-gateway-1
```

The steps below wrap exactly these commands into the certbot flow.

1. Install certbot from its snap — self-updating and current (the Ubuntu
   archive build lags, e.g. no ACME Renewal Information support):

   ```bash
   sudo snap install --classic certbot
   sudo ln -sf /snap/bin/certbot /usr/local/bin/certbot
   ```

2. Issue the certificate for the gateway's public hostname. When the gateway
   serves `30080` itself and nothing listens on port 80, use standalone:

   ```bash
   sudo certbot certonly --standalone -d edge.example.com
   ```

   If nginx fronts the host, use `--nginx` instead — see
   [Letting nginx terminate TLS instead](#letting-nginx-terminate-tls-instead).

3. Install a deploy hook so every renewal re-runs the copy above. For
   the combined stack, write
   `sudo tee /etc/letsencrypt/renewal-hooks/deploy/sead-gateway-cert.sh`:

   ```bash
   #!/usr/bin/env bash
   set -euo pipefail
   SEAD_DIR=/home/ubuntu/stardome-sead   # the stack clone; standalone: its ./certs
   [ -d "$SEAD_DIR/secrets" ] || exit 0
   install -m 0644 -o root -g 10001 "$RENEWED_LINEAGE/fullchain.pem" "$SEAD_DIR/secrets/server.crt"
   install -m 0640 -o root -g 10001 "$RENEWED_LINEAGE/privkey.pem"  "$SEAD_DIR/secrets/server.key"
   docker restart stardome-sead-gateway-1 || true
   ```

   then `sudo chmod 755` it. The `root:10001` owner with mode `0640` on the
   key is what the gateway needs: it runs as uid `10001` with all capabilities
   dropped, so it reads the key through its group and cannot rewrite it.

4. Check the whole chain:

   ```bash
   sudo certbot renew --dry-run
   ```

   The snap's dry-run waits a random delay of a few minutes before simulating;
   a pause is not a hang.

The
[`gateway_tls` role of the node playbook](https://github.com/Stardome-technology/stardome-sead-node-playbook/blob/v0.1.0/README.md#gateway_tls)
automates exactly this flow in its `acme_http01` mode: issue, deploy hook,
restart.

#### Letting nginx terminate TLS instead

If nginx already fronts the host on `443`, the gateway needs no certificate of
its own: set `GATEWAY_TLS_ENABLED=false`, publish `30080` on `127.0.0.1` only
(in a Compose override of your own), and let nginx use the certbot
certificate (`/etc/letsencrypt/live/<domain>/fullchain.pem`) directly and
proxy to the gateway over plain HTTP. This is how the Stardome IPFS-auth
nodes run. `stardome-sead`'s
[setup-vps.md](https://github.com/Stardome-technology/stardome-sead/blob/main/docs/setup-vps.md#6-nginx-reverse-proxy)
shows the nginx site config for that variant.

## Public ports to open

For the gateway to be reachable by third-party / cross-org clients, open on the
host firewall (and any cloud security group):

- **`30080/tcp`** — HTTPS public API (all endpoints)

The gateway is the cross-org entry point (Go Gateway migration phase 4.4, replaces sead-core's former public port).
See the [public port contract](https://github.com/Stardome-technology/stardome-sead/blob/main/docs/public-port-contract.md)
for the full list of standardized federation ports.

The internal gRPC ports (`50051`–`50055`) are **private** and must NOT be
exposed publicly — they are reachable only on the `sead-network` bridge.

## Configuration

All configuration via environment variables (see `.env.example`):

| Variable | Default | Description |
|----------|---------|-------------|
| `GATEWAY_LISTEN_ADDR` | `:30080` | Address to listen on |
| `GATEWAY_TLS_ENABLED` | `true` | Enable TLS termination (integrator mounts a self-signed cert in `./certs`) |
| `GATEWAY_TLS_CERT` | `/etc/gateway/certs/server.crt` | Path to TLS certificate |
| `GATEWAY_TLS_KEY` | `/etc/gateway/certs/server.key` | Path to TLS private key |
| `GATEWAY_AUTH_ENABLED` | `true` | Enable Bearer token auth |
| `SEAD_AUTH_SECRET` | | Shared secret for token validation |
| `GATEWAY_EDGE_TOKENS` | | Comma-separated edge token secrets |
| `GATEWAY_AUTH_CBOR_ENABLED` | `true` | CBOR auth-token verification (key resolution via SVC_SEAD_CORE_GRPC) |
| `GATEWAY_AUTH_CBOR_CACHE_TTL` | `60` | Key cache TTL (s) |
| `GATEWAY_AUTH_CBOR_SKEW_TOLERANCE` | `30` | Token skew tolerance (s) |
| `GATEWAY_METRICS_ENABLED` | `true` | Enable `/metrics` endpoint |
| `GATEWAY_LOG_LEVEL` | `info` | Log level |
| `GATEWAY_READ_TIMEOUT` | `30s` | HTTP read timeout |
| `GATEWAY_WRITE_TIMEOUT` | `30s` | HTTP write timeout |
| `GATEWAY_IDLE_TIMEOUT` | `90s` | HTTP idle timeout |
| `GATEWAY_PROXY_TIMEOUT` | `30s` | Upstream proxy timeout |
| `SVC_SEAD_CORE_GRPC` | `sead-core:50051` | sead-core gRPC target |
| `SVC_EDGE_SERVICE_GRPC` | `edge-service:50055` | edge-service gRPC target |
| `SVC_STORAGE_GRPC` | `pin-service:50056` | pin-service gRPC target (gateway `/pin` `/cid` + verify proxy here) |
| `SVC_SOURCE_DATA_GRPC` | `source-data-service:50053` | source-data-service gRPC target |
| `GATEWAY_GRPC_PORT` | `50054` | Gateway Sync gRPC port |

## Endpoints

### Public API (authenticated)

| Path | Method | Backend |
|------|--------|---------|
| `/ingest` | POST | edge-service |
| `/receipt/{id}` | GET | edge-service |
| `/chain-of-custody/{hash}` | GET | edge-service |
| `/verification-package/{hash}` | GET | edge-service |
| `/events/{id}` | GET | sead-core |
| `/events/batch-resolve` | POST | sead-core |
| `/peers` | GET | sead-core |
| `/frontier-summary` | POST | sead-core |
| `/frontier` | GET | sead-core |
| `/orgs/{id}` | GET | sead-core |
| `/edges/{id}` | GET | sead-core |
| `/events/by-org/{org}/genesis` | GET | sead-core |
| `/events/by-edge/{org}/{edge}/authorizations` | GET | sead-core |
| `/events/by-org/{org}/revocations` | GET | sead-core |
| `/events/by-edge/{org}/{edge}/revocations` | GET | sead-core |
| `/events/{id}/dependencies` | GET | sead-core |
| `/pin` | POST | gateway → pin-service (Go IPFS client owns the IPFS boundary) |
| `/cid/{hash}` | GET | gateway → pin-service (Go IPFS client owns the IPFS boundary) |
| `/verify` | POST | gateway (collapsed verifier) |
| `/disclosure/request` | POST | source-data-service |
| `/source-data/{hash}` | GET | source-data-service |
| `/source-data/{hash}/audit` | GET | source-data-service |

### Internal (no auth)

| Path | Method | Description |
|------|--------|-------------|
| `/health` | GET | Health check |
| `/metrics` | GET | Prometheus metrics |

## Development

The gateway source lives in the private repo
(`stardome-sead-gateway-private`). This public repo is the deployment surface:
it references the published `ghcr.io` image and documents the runtime
configuration. See the private repo's `Makefile` for the multi-arch build/push
workflow.

## Git workflow
This repository follows GitHub Flow (https://docs.github.com/en/get-started/using-github/github-flow).
The authoritative rules for contributors and agents are in the `## Git workflow`
section of [AGENTS.md](AGENTS.md).

## License

Apache License 2.0 — see [LICENSE](LICENSE).