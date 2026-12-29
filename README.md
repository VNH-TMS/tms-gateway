# tms-gateway

[![Nginx](https://img.shields.io/badge/Nginx-1.27--alpine-009639?logo=nginx&logoColor=white)](https://nginx.org/)
[![Protocol](https://img.shields.io/badge/Protocol-HTTP%20%7C%20WebSocket-2b5466)](#routing-table)
[![Ingress](https://img.shields.io/badge/Ingress-Cloudflare%20Tunnel-f38020?logo=cloudflare&logoColor=white)](#architecture)

Reverse proxy and unified API/WebSocket gateway for **VNH-TMS**, built on **`nginx:1.27-alpine`**.

---

## Architecture

```mermaid
flowchart LR
    CF["Cloudflare Tunnel (HTTPS)"] --> GW["tms-gateway (:3001)\nNginx 1.27-alpine"]
    GW -->|"/"| CL["tms-client:3000"]
    GW -->|"/socket.io"| CH["tms-chat:3050"]
    GW -->|"/notification-ws/..."| NO["tms-notification:3040"]
```

## Routing Table

| Path | Upstream | Notes |
| :--- | :--- | :--- |
| `/` | `http://tms-client:3000` | Main Next.js app & BFF API routes |
| `/socket.io` | `http://tms-chat:3050` | Real-time chat WebSocket upgrade (`3600s` timeout) |
| `/notification-ws/...` | `http://tms-notification:3040` | Real-time notification WebSocket upgrade |

## Key Engineering Details

- **Dynamic Container DNS:** Uses Docker's embedded resolver (`127.0.0.11`) so restarted backend containers resolve cleanly without stale IP 502 errors.
- **Upload Headroom:** Configured with `client_max_body_size 50M` to accommodate encrypted chat attachments and voice clips up to `25 MB` plus multipart overhead.
- **Zero Direct Exposure:** Sits behind Cloudflare Tunnel (`cloudflared`), keeping internal service ports off the public internet.

## Directory Structure

```text
config/
  default.conf           # Primary container gateway config
  host-nginx-tms.conf    # Reference host proxy template (redacted)
  DEPLOYMENT.md          # Manual reload guide (uses <SSH_USER>@<VM_HOST>)
Dockerfile               # Production nginx:1.27-alpine image
```

## Local Validation

```bash
docker build -t tms-gateway:local .
docker run --rm -p 3001:3001 tms-gateway:local
```

## CI/CD

GitHub Actions builds and pushes the gateway image on pushes to `develop` and `main` (PR checks scoped to `main`, with `concurrency` enabled).
