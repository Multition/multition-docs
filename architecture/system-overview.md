# System Overview

Multition tổ chức mã nguồn theo nhiều repo. Ứng dụng mobile dùng Core API
để xử lý nghiệp vụ và lưu dữ liệu. Landing page triển khai độc lập.

[Đặc tả MVP và kiến trúc Assignment 3](assignment-3.md) ghi luồng nghiệp vụ, stack và quy trình nhóm sẽ triển khai.

Sơ đồ cloud nằm cùng [phương án triển khai](assignment-3.md#ranh-giới-hệ-thống).

## Repository boundaries

- `multition-mobile`: trải nghiệm chính cho học sinh/sinh viên.
- `multition-web`: landing page React/Vite, hướng phát hành trên Cloudflare Workers Static Assets.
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

- Mobile có bootstrap screen để xác nhận framework chạy. Landing page đã có giao diện giới thiệu.
- Core API có `GET /health`, `GET /ready` và Swagger tại `/api-docs`.
- Các luồng nghiệp vụ, Supabase Auth, R2 và hạ tầng cloud nằm trong kế hoạch Assignment 3.

Nhóm triển khai từng luồng qua Issues và Pull Requests dựa trên [API contract MVP v1](https://github.com/Multition/multition-api/blob/main/openapi/MVP-CONTRACT.md) và [EERD v0](eerd_v0.drawio.xml).
