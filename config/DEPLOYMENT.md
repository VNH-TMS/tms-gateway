# TMS Gateway — Nginx Deployment Guide

## Cách deploy `default.conf` lên server

File `config/default.conf` trong repo này là nginx config **đã được git-tracked** để tránh config drift.

### Lần đầu deploy (copy lên server)

```bash
# Từ máy local:
scp config/default.conf vinh@192.168.150.130:~/tms-server/gateway/default.conf

# Sau đó reload nginx:
ssh vinh@192.168.150.130 'docker exec tms-server-gateway-1 nginx -s reload'
```

### Khi update config

1. Sửa `config/default.conf` locally
2. Commit và push
3. Deploy lên server:
```bash
scp config/default.conf vinh@192.168.150.130:~/tms-server/gateway/default.conf
ssh vinh@192.168.150.130 'docker exec tms-server-gateway-1 nginx -t && docker exec tms-server-gateway-1 nginx -s reload'
```

### Kiểm tra syntax trước khi deploy

```bash
# Test nginx config syntax (requires docker):
docker run --rm -v $(pwd)/config/default.conf:/etc/nginx/conf.d/default.conf nginx nginx -t
```

---

## Notification Socket Path

Từ phiên Sep 9, 2026, notification socket dùng custom path để tránh conflict với chat socket:

| Service | Nginx location | Socket path |
|---------|----------------|-------------|
| Chat (tms-chat:3050) | `/socket.io` | `/socket.io` (mặc định) |
| Notification (tms-notification:3040) | `/notification-ws/socket.io` | `/notification-ws/socket.io` |

**Client-side:** `useNotificationSocket.ts` đã được update để dùng `path: '/notification-ws/socket.io'`.

**Server-side:** Nginx config đã có block `location ^~ /notification-ws/socket.io` proxy đến `tms-notification:3040`.

---

## Upstreams

```
tms_client       → tms-client:3000     (Next.js frontend)
tms_chat         → tms-chat:3050       (Chat service)
tms_notification → tms-notification:3040 (Notification service)
```

---

*Last updated: Sep 9, 2026*
