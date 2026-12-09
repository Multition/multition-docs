# ADR 0001: Multi-repo với backend modular monolith

- Status: Accepted
- Date: 2026-09-28
- 2026-12-09 — Cập nhật phạm vi tuyển đội và nơi triển khai cho Assignment 3.

## Context

Mobile, landing page và API có quy trình build và deploy riêng. Việc duyệt đơn,
cập nhật đội hình và cấp quyền chat cần được kiểm soát trong cùng backend.

## Decision

- Dùng năm repository độc lập cho mobile, web, Core API, infra và docs.
- Tổ chức nghiệp vụ hồ sơ, cuộc thi, bài tuyển, ứng tuyển, đội và chat theo module trong một NestJS API trên AWS EC2.
- NestJS xử lý quyền nghiệp vụ và quyền truy cập CV. Supabase cung cấp Auth và PostgreSQL, Cloudflare R2 lưu CV.
- NestJS sinh OpenAPI tại `multition-api/openapi/`. Mobile commit snapshot kiểu dữ liệu để clone và kiểm tra độc lập.
- Landing page build riêng lên Cloudflare Workers Static Assets.

## Consequences

- Mỗi app có CI/CD và release độc lập.
- Thay đổi cross-repo có thể cần nhiều pull request.
- Contract phải được review trước khi implement client hoặc service.
- Local development cần clone các repo thành thư mục sibling.
