# Kiến trúc và kế hoạch phát hành Assignment 3

Multition giúp học sinh và sinh viên tìm cuộc thi, đăng bài tuyển, ứng tuyển, xác nhận thành viên và trao đổi qua chat. Người dùng tự chọn đồng đội theo hồ sơ, kỹ năng và nhu cầu tuyển. Nhóm dùng kiến trúc dưới đây làm chuẩn triển khai và đối chiếu với APK thực tế khi viết báo cáo.

## Stack đã chốt

| Hạng mục | Công nghệ và vai trò |
| --- | --- |
| Mobile | React Native, Expo SDK 57, Expo Router, TypeScript. Android là nền tảng phát hành cho bài nộp. |
| Kiến trúc mobile | MVVM theo feature. Hook làm ViewModel, TanStack Query quản lý dữ liệu từ server, Expo SecureStore lưu thông tin phiên nhạy cảm. |
| Backend | NestJS modular monolith trên AWS EC2, Express adapter, Node.js 24 và TypeScript. REST API và OpenAPI phát sinh từ NestJS. |
| Xác thực | Supabase Auth với Google OAuth và callback về Expo. API kiểm tra access token và quyền nghiệp vụ. |
| Dữ liệu | Supabase PostgreSQL và Prisma ORM 7. Prisma Migrate quản lý schema nghiệp vụ. |
| CV | Bucket private trên Cloudflare R2. NestJS kiểm tra quyền trước khi cấp link tải có thời hạn. |
| Web | React + Vite. Cloudflare Workers Static Assets phục vụ sản phẩm build `dist/` của landing page Assignment 3. |
| Hạ tầng | Docker Compose cho phát triển local. Dùng Cloudflare Tunnel nếu chọn tên miền Cloudflare cho HTTPS của API trên EC2. |
| CI/CD | GitHub Actions kiểm tra PR và `main`. Amazon ECR lưu image, AWS Systems Manager đưa bản đã kiểm tra lên EC2. Landing page phát hành độc lập. EAS Build tạo APK Android ký số. |
| Giám sát | Sentry cho lỗi ứng dụng. Pino ở backend cho lỗi request và sự kiện nghiệp vụ có thể đối chiếu với kết quả pilot. |

## Ranh giới hệ thống

```mermaid
flowchart LR
  Mobile[Android APK] -->|Google OAuth| Auth[Supabase Auth]
  Mobile -->|HTTPS REST| API[NestJS API trên AWS EC2]
  API -. xác thực access token .-> Auth
  API -->|Prisma| DB[(Supabase PostgreSQL)]
  API -->|S3 API| Storage[(R2 bucket riêng tư cho CV)]
  Mobile -. lỗi theo phiên bản .-> Monitoring[Sentry]
  Landing[React và Vite trên Cloudflare] --> Release[APK trên GitHub Release]
  Landing --> Design[Figma và Behance]
```

API triển khai như một ứng dụng. Các module dự kiến gồm `Auth`, `Profiles`, `Competitions`, `Recruitment`, `Messaging` và `Notifications`. Module truy cập nghiệp vụ của nhau thông qua service được export. Controller xử lý HTTP, service xác thực quyền và áp dụng quy tắc nghiệp vụ, Prisma truy cập dữ liệu. Mobile truy cập dữ liệu qua API. Landing page phục vụ giới thiệu và phân phối.

## Luồng nghiệp vụ và quyền dữ liệu

1. Sinh viên đăng nhập, tạo hồ sơ kỹ năng, lịch rảnh và bằng chứng năng lực.
2. Người tuyển đăng bài gắn với cuộc thi, vai trò, số chỗ và yêu cầu về kỹ năng hoặc thời gian.
3. Ứng viên xem bài, gửi đơn, chọn có chia sẻ CV và theo dõi trạng thái.
4. Trưởng đội xem hồ sơ rồi duyệt hoặc từ chối. Duyệt thành công cập nhật đơn, đội hình và quyền truy cập chat nhóm.

NestJS xác thực access token Supabase và dùng định danh `sub` để ánh xạ tài khoản. Quyền duyệt đơn và truy cập hội thoại dựa trên dữ liệu đội trong PostgreSQL. Khi EC2 kết nối Postgres qua IPv4, dùng địa chỉ Session pooler từ Supabase.

Khi duyệt đơn, API kiểm tra quyền người duyệt, hạn và số chỗ còn lại; thay đổi trạng thái ứng tuyển và tư cách thành viên trong cùng transaction. Kiểm thử hai request đồng thời ở vị trí cuối cùng. Messaging kiểm tra quyền thành viên mỗi khi đọc hoặc gửi. Chat text dùng REST và tải lại định kỳ khi mở hội thoại. Có thể thêm Socket.IO trong cùng backend nếu kết quả pilot cho thấy độ trễ ảnh hưởng tương tác.

CV ở MVP dự kiến là PDF tối đa 5 MB. Mobile gửi file qua NestJS. API kiểm tra file, lưu object vào R2 và ghi owner, object key, tên hiển thị và kích thước trong PostgreSQL. Quyền xem dựa trên lựa chọn chia sẻ của ứng viên và quyền duyệt đơn hiện tại. Sau khi kiểm tra, API mới cấp link tải có thời hạn ngắn. Khi ứng viên rút đơn hoặc đổi quyền, API dừng cấp link mới. Access key R2 giữ ở backend và giới hạn vào bucket CV.

## Kiến trúc mobile

- `src/app/` chứa route và điều hướng Expo Router.
- `src/features/<feature>/` chứa giao diện, hook ViewModel và lớp truy cập API của tính năng. Tách file theo trách nhiệm khi tính năng cần.
- View nhận dữ liệu và hành động từ ViewModel. ViewModel phối hợp query, mutation và trạng thái hiển thị. API client gửi request và chuẩn hóa lỗi. OpenAPI là nguồn kiểu dữ liệu truyền qua HTTP.
- Dữ liệu server dùng query cache. Trạng thái như ô tìm, tag lọc và modal dùng state tại màn hình hoặc ViewModel. Khi app quay lại foreground hoặc kết nối phục hồi, tải lại dữ liệu cần thiết.

Ví dụ: Search bỏ một tag → ViewModel cập nhật bộ lọc → query tải danh sách tương ứng → View hiển thị kết quả. Home giữ hai tab con cuộc thi nổi bật và bài tuyển. Search dành cho cuộc thi và bài tuyển theo lần chỉnh prototype. Hồ sơ vẫn hỗ trợ quyết định tuyển và trao đổi.

## CI/CD và kiểm chứng phát hành

| Mốc | Quy trình |
| --- | --- |
| Pull request | API kiểm tra contract, typecheck, test và build. Mobile kiểm tra lint và typecheck. Web kiểm tra lint, typecheck và build. Infra kiểm tra shell và Compose. |
| Merge API vào `main` | Sau khi CI đạt, build Docker image theo commit và push ECR. Dùng GitHub OIDC và AWS Systems Manager cho bước triển khai. EC2 pull image, áp dụng Prisma migrations, cập nhật container, rồi kiểm tra `/health`, `/ready` và `/api-docs` qua HTTPS. |
| Merge landing page | Build React/Vite bằng `npm run build` rồi deploy `dist/` lên Cloudflare Workers Static Assets. Logo, CSS, ảnh công khai và nội dung giới thiệu nằm trong bản build. Cập nhật link tải khi APK đã qua kiểm tra trên thiết bị. |
| Phát hành APK | Workflow **Build Android APK** gọi EAS Build profile `release` sau khi project EAS, ký build và URL API HTTPS đã được cấu hình. Ghi version, commit và link tải trong GitHub Release. Thử tải, cài và dùng bằng mạng ngoài trên Android 13/API 33. |
| Pilot | Có ít nhất 5 người ngoài nhóm dùng APK. Đối chiếu tỷ lệ hoàn thành tác vụ ứng tuyển với lỗi/crash hoặc request thất bại. Ghi nhận vấn đề, sửa và kiểm tra lại. |

Chuỗi triển khai quan trọng nhất là **đăng nhập → xem cuộc thi → ứng tuyển → duyệt vào đội → mở chat nhóm**. Kiểm tra quyền, lỗi mạng, trạng thái trống và retry trên luồng này trước khi mời tester.

## Trạng thái triển khai

Workspace hiện có scaffold NestJS/OpenAPI, CI, build React/Vite và cấu hình EAS. Các luồng nghiệp vụ, kết nối Supabase, R2, triển khai AWS và phát hành landing page lên Cloudflare là các phần sẽ được triển khai. Landing page Vercel là sản phẩm tham chiếu Assignment 2.

Khi nộp, nhóm ghi rõ phần đã chạy, minh chứng CI/CD, phiên bản APK, kết quả pilot và các phần còn thiếu. Khai báo sử dụng công cụ AI theo mục 5 của đề, gồm `AI_ASSISTANCE.md` trong các repo mã nguồn và tuyên bố trong báo cáo.
