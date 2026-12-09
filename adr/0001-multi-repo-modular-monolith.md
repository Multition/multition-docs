# ADR 0001: Multi-repo với backend modular monolith

- Status: Accepted
- Date: 2026-09-28
- 2026-10-05 — Chốt phương án ban đầu gồm sáu repo và chuyển contracts vào Core API.
- 2026-12-08 — Thu gọn còn năm repo theo phạm vi sản phẩm.

## Context

Mobile, web và API có quy trình build và deploy riêng. Phương án ban đầu dành
một repo cho AI. Phạm vi hiện tại tập trung vào ghép đội thủ công và chat.

## Decision

- Dùng năm repository độc lập cho mobile, web, Core API, infra và docs.
- Giữ profile, competition, team, invitation, authorization và hard constraints trong Core API modular monolith.
- Dùng `multition-api/openapi/` làm nguồn OpenAPI/schema chuẩn giữa các repo.
- Generated types được commit trong từng client để clone và kiểm tra độc lập;
  chưa cần phát hành package contracts riêng.

## Consequences

- Mỗi app có CI/CD và release độc lập.
- Thay đổi cross-repo có thể cần nhiều pull request.
- Contract phải được review trước khi implement client hoặc service.
- Local development cần clone các repo thành thư mục sibling.
