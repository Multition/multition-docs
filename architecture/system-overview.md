# System Overview

Multition tổ chức mã nguồn theo nhiều repo. Ứng dụng mobile dùng Core API
để xử lý nghiệp vụ và lưu dữ liệu. Landing page triển khai độc lập.

[Kiến trúc và kế hoạch phát hành Assignment 3](assignment-3.md) ghi stack và quy trình nhóm sẽ triển khai.

```mermaid
flowchart TB
  Mobile[Expo Mobile] --> API[Core API - NestJS]
  Web[Landing page - React] --> Design[Figma và Behance]
  Contracts[OpenAPI trong API repo] -. governs .-> Mobile
  Contracts -. governs .-> API
  API --> DB[(PostgreSQL)]
  API -.-> Storage[(S3 compatible storage)]
  Infra[Infra Repo] -. runs .-> API
  Infra -. runs .-> DB
  Infra -. runs .-> Storage
```

## Repository boundaries

- `multition-mobile`: trải nghiệm chính cho học sinh/sinh viên.
- `multition-web`: landing page giới thiệu sản phẩm, prototype và case study.
- `multition-api`: NestJS modular monolith, OpenAPI và Prisma migrations.
- `multition-infra`: môi trường local, database, object storage và deployment config.
- `multition-docs`: product definition, ADR, research và assignment artifacts.

## Local ports

| Service | Port |
|---|---:|
| API | 4000 |
| Web | 5173 |
| PostgreSQL | 5432 |
| MinIO API | 9000 |
| MinIO Console | 9001 |
| Expo | do Expo CLI cấp |

## Trạng thái codebase hiện tại

- Mobile có bootstrap screen để xác nhận framework chạy. Landing page đã có giao diện giới thiệu.
- Core API có `GET /health`.
- Ghép đội thủ công và chat là các luồng sản phẩm dự kiến triển khai trong ứng dụng mobile.

Nhóm sẽ triển khai từng vertical slice thông qua Issues và Pull Requests sau khi
chốt UI, database schema và API contract.
