# Kiến trúc và kế hoạch phát hành Assignment 3

Multition giúp học sinh và sinh viên tìm cuộc thi, đăng bài tuyển, ứng tuyển, xác nhận thành viên và trao đổi qua chat. Người dùng tự chọn đồng đội theo hồ sơ, kỹ năng và nhu cầu tuyển. Nhóm dùng kiến trúc dưới đây làm chuẩn triển khai và đối chiếu với APK thực tế khi viết báo cáo.

## Stack đã chốt

| Hạng mục | Công nghệ và vai trò |
| --- | --- |
| Mobile | React Native, Expo SDK 57, Expo Router, TypeScript. Android là nền tảng phát hành cho bài nộp. |
| Kiến trúc mobile | MVVM theo feature. Hook làm ViewModel, TanStack Query quản lý dữ liệu từ server, Expo SecureStore lưu thông tin phiên nhạy cảm. |
| Backend | Modular monolith, NestJS trên Express adapter, Node.js 24 và TypeScript. REST API và OpenAPI phát sinh từ NestJS. |
| Dữ liệu | PostgreSQL và Prisma ORM 7. Prisma Migrate quản lý schema nghiệp vụ. |
| Web | React + Vite. Landing page triển khai trên Vercel. |
| Hạ tầng | Render Web Service cho API, Render Postgres cho dữ liệu, Docker Compose để phát triển local. Object storage tương thích S3 nếu bản phát hành có tải tệp. |
| CI/CD | GitHub Actions kiểm tra PR và `main`. Render deploy API sau CI. Vercel deploy landing page từ `main`. EAS Build tạo APK Android ký số. |
| Giám sát | Sentry cho lỗi ứng dụng. Pino ở backend cho lỗi request và sự kiện nghiệp vụ có thể đối chiếu với kết quả pilot. |

## Ranh giới hệ thống

```mermaid
flowchart LR
  Mobile[Android APK] -->|HTTPS REST| API[NestJS API]
  API -->|Prisma| DB[(PostgreSQL)]
  Mobile -. lỗi theo phiên bản .-> Monitoring[Sentry]
  Landing[Landing page Vercel] --> Release[Link tải APK]
  Landing --> Design[Figma và Behance]
```

API triển khai như một ứng dụng. Các module dự kiến gồm `Auth`, `Profiles`, `Competitions`, `Recruitment`, `Messaging` và `Notifications`. Module truy cập nghiệp vụ của nhau thông qua service được export. Controller xử lý HTTP, service xác thực quyền và áp dụng quy tắc nghiệp vụ, Prisma truy cập dữ liệu. Mobile truy cập dữ liệu qua API. Landing page phục vụ giới thiệu và phân phối.

Khi duyệt đơn, API kiểm tra quyền người duyệt, hạn và số chỗ còn lại; thay đổi trạng thái ứng tuyển và tư cách thành viên trong cùng transaction. Kiểm thử hai request đồng thời ở vị trí cuối cùng. Messaging kiểm tra quyền thành viên mỗi khi đọc hoặc gửi. Chat text dùng REST và tải lại định kỳ khi mở hội thoại. Có thể thêm Socket.IO trong cùng backend nếu kết quả pilot cho thấy độ trễ ảnh hưởng tương tác.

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
| Merge API vào `main` | Render dùng chế độ **After CI Checks Pass**. Chạy Prisma Migrate trước khi API bản mới phục vụ traffic và kiểm tra health/readiness. Dùng pre-deploy command nếu gói hỗ trợ. |
| Merge landing page | Vercel build từ `main`. Cập nhật link tải khi APK đã qua kiểm tra trên thiết bị. |
| Phát hành APK | Workflow **Build Android APK** gọi EAS Build profile `release` sau khi project EAS, ký build và URL API HTTPS đã được cấu hình. Ghi version, commit và link tải trong GitHub Release. Thử tải, cài và dùng bằng mạng ngoài trên Android 13/API 33. |
| Pilot | Có ít nhất 5 người ngoài nhóm dùng APK. Đối chiếu tỷ lệ hoàn thành tác vụ ứng tuyển với lỗi/crash hoặc request thất bại. Ghi nhận vấn đề, sửa và kiểm tra lại. |

Chuỗi triển khai quan trọng nhất là **đăng nhập → xem cuộc thi → ứng tuyển → duyệt vào đội → mở chat nhóm**. Kiểm tra quyền, lỗi mạng, trạng thái trống và retry trên luồng này trước khi mời tester.

Stack trên là quyết định triển khai. Khi nộp, nhóm ghi rõ phần đã chạy, minh chứng CI/CD, phiên bản APK, kết quả pilot và các phần còn thiếu. Khai báo sử dụng công cụ AI theo mục 5 của đề, gồm `AI_ASSISTANCE.md` trong các repo mã nguồn và tuyên bố trong báo cáo.
