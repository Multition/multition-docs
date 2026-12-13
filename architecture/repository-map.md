# Repository Map

| Repository | Deployable | Data ownership | Không được làm |
|---|---|---|---|
| `multition-mobile` | Expo app | Local session/cache | Truy cập DB trực tiếp |
| `multition-web` | React/Vite trên Cloudflare Workers Static Assets | Landing page và phân phối APK, do Bảo Anh phụ trách | Chứa business rules quan trọng |
| `multition-api` | NestJS modular monolith trên AWS EC2 | OpenAPI, Prisma schema, nghiệp vụ và quyền xem CV | Phụ thuộc vào mã nguồn của client |
| `multition-infra` | Compose/deploy config | Volumes/secrets references | Commit secret thật |
| `multition-docs` | Không | Product/architecture knowledge | Trở thành nguồn API contract thứ hai |

## Thứ tự triển khai một feature cross-repo

1. Thống nhất HTTP contract và trạng thái UI cho feature.
2. Implement Core API, DTO, test và migration cần thiết. Mobile có thể làm UI song song bằng kiểu DTO từ contract MVP.
3. Chạy `npm run contracts:check` và `npm run contracts:sync` tại API repo. Commit spec và các snapshot types được cập nhật.
4. Nối mobile với API thật và kiểm tra luồng qua cả hai repo.
5. Cập nhật architecture/product docs nếu behavior thay đổi.
6. Deploy dependency trước, client sau; giữ backward compatibility trong migration window.
