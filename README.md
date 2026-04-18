# TMS API Gateway

API Gateway cho TMS (Task Management System) - điểm đầu vào cho tất cả các microservices.

## Cấu trúc

- `src/` - Source code
- `config/` - Configuration files
- `docker/` - Docker configuration

## Yêu cầu

- Node.js 18+
- Redis 6+ (caching)

## Cài đặt

```bash
npm install
```

## Chạy

```bash
npm start
```

## Phát triển

```bash
npm run dev
```

## Chức năng

- Request routing
- Authentication/Authorization
- Rate limiting
- Load balancing
- API documentation
