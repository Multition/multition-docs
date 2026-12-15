# System Overview

Multition tổ chức mã nguồn theo nhiều repo. Ứng dụng mobile dùng Core API
để xử lý nghiệp vụ và lưu dữ liệu. Landing page triển khai độc lập.

[Đặc tả MVP và kiến trúc Assignment 3](assignment-3.md) ghi luồng nghiệp vụ, stack và quy trình nhóm sẽ triển khai.

Sơ đồ cloud nằm cùng [phương án triển khai](assignment-3.md#ranh-giới-hệ-thống).

## Repository boundaries

- `multition-mobile`: trải nghiệm chính cho học sinh/sinh viên.
- `multition-web`: landing page React/Vite trên Cloudflare Workers Static Assets.
- `multition-api`: NestJS modular monolith, OpenAPI và Prisma migrations. Môi trường cloud dự kiến chạy trên AWS EC2 với Supabase và R2.
- `multition-infra`: Docker Compose cho API và PostgreSQL local, hướng dẫn hạ tầng.
- `multition-docs`: product definition, ADR, research và assignment artifacts.

## Local ports

| Service | Port |
|---|---:|
| API | 4000 |
| Web | 5173 |
| PostgreSQL | 5432 |
| Expo | do Expo CLI cấp |

## Trạng thái codebase hiện tại

- Mobile trên `main` có Google OAuth qua Supabase và Sentry. Luồng khám phá và ứng tuyển đang tích hợp qua PR. [Bàn giao Assignment 3](../development/assignment-3-handoff.md)
- API có `GET /health`, `GET /ready`, `GET /v1/me` và Swagger tại `/api-docs`. Prisma schema và seed phục vụ phát triển các luồng MVP. [Hướng dẫn API](https://github.com/Multition/multition-api/blob/main/README.md)
- Repo infra ghi cách dựng PostgreSQL local, triển khai backend trên AWS và cấu hình R2. [Hướng dẫn hạ tầng](https://github.com/Multition/multition-infra)

Nhóm triển khai từng luồng qua Issues và Pull Requests dựa trên [API contract MVP v1](https://github.com/Multition/multition-api/blob/main/openapi/MVP-CONTRACT.md) và [EERD v0](eerd_v0.drawio.xml).
