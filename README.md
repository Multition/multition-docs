# Multition

<img src="assets/multition-logo.png" alt="Logo Multition" width="120" />

**WE connect, YOU collab**

Ứng dụng mobile-first giúp học sinh, sinh viên tìm và tuyển đồng đội cho cuộc thi thông qua hồ sơ năng lực, nhu cầu tuyển rõ ràng và quy trình xác nhận thành viên.

**Mobile Development · L02 · Assignment 1: Product Discovery & Foundation**

## Project entry point

| Nội dung | Liên kết |
| --- | --- |
| Project documentation | [Wiki — Product Discovery & Foundation](https://github.com/Multition/multition-docs/wiki) · [Báo cáo BTL 1 (PDF)](reports/multition-assignment-1.pdf) |
| GitHub Organization | [Multition](https://github.com/Multition) |
| GitHub Project | [Multition · MVP Development](https://github.com/orgs/Multition/projects/3) |
| Research evidence | [Kết quả khảo sát tìm kiếm đồng đội](https://docs.google.com/spreadsheets/d/1psu8uWvu9DSsDXeeGCLJ9KWcaDzIQKc1x70J1XTbzUg/edit?usp=sharing) |

## Thiết kế và bản giới thiệu

[Figma prototype](https://www.figma.com/design/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41751-4) · [Behance case study](https://www.behance.net/gallery/258713943/Multition-Mobile-UIUX-case-study) · [Landing page trên Vercel](https://multition-web.vercel.app/) · [Nguồn case study và ảnh xuất](behance/PUBLISH.md)

## Phạm vi MVP Assignment 3

- Đăng nhập Google và xây hồ sơ kỹ năng, lịch rảnh, mục tiêu và bằng chứng năng lực.
- Khám phá cuộc thi nổi bật, xem đội đang tuyển theo từng cuộc thi và tìm theo từ khóa ở hai tab Search.
- Đăng bài tuyển, đề xuất cuộc thi nếu chưa có, ứng tuyển, duyệt đơn và xác nhận thành viên. Ứng viên chọn có đính kèm CV khi gửi đơn.
- Admin xác minh và chỉnh thông tin cuộc thi. Bài còn mở nhận đơn trong lúc chờ. Trưởng đội có thể xác nhận ứng viên sau khi cuộc thi được xác minh.
- Chat trực tiếp theo yêu cầu trò chuyện, chat nhóm gắn với đội và thông báo trong app.

## Assignment 3

[Bàn giao phát triển, issue và prompt cho agent](development/assignment-3-handoff.md) · [GitHub Project](https://github.com/orgs/Multition/projects/3)

| Nội dung | Liên kết |
| --- | --- |
| Đề bài và bắt đầu làm việc | [Đề Assignment 3](assignment-3.md) · [Developer Onboarding](development/onboarding.md) |
| Kiến trúc và nghiệp vụ | [Đặc tả MVP](architecture/assignment-3.md) · [Tổng quan hệ thống](architecture/system-overview.md) · [Kiến trúc pilot và phương án sau pilot](architecture/assignment-3-architecture-post-pilot.md) |
| Frontend | [React Native và APK](https://github.com/Multition/multition-mobile/blob/main/README.md) · [Landing page](https://github.com/Multition/multition-web/blob/main/README.md) |
| Backend và contract | [NestJS API](https://github.com/Multition/multition-api) · [Hợp đồng API](https://github.com/Multition/multition-api/blob/main/openapi/MVP-CONTRACT.md) · [OpenAPI YAML](https://github.com/Multition/multition-api/blob/main/openapi/mvp-v1.yaml) |
| Dữ liệu | [EERD Draw.io](architecture/eerd_v0.drawio.xml) · [Hướng dẫn EERD](architecture/eerd-drawing-guide.md) · [Prisma schema](https://github.com/Multition/multition-api/blob/main/prisma/schema.prisma) |
| Hạ tầng và phát hành | [Docker Compose local](https://github.com/Multition/multition-infra/blob/main/compose.dev.yaml) · [Kế hoạch CI/CD và pilot](architecture/assignment-3.md#cicd-và-kiểm-chứng-phát-hành) |

### Phát hành và minh chứng

| Nội dung | Liên kết |
| --- | --- |
| Báo cáo Assignment 3 | [Cyberware_report.pdf](reports/Cyberware_report.pdf) |
| Android 0.1.3 | [Tải APK](https://github.com/Multition/multition-mobile/releases/download/v0.1.3/Multition-0.1.3-android.apk) · [Bản phát hành và commit](https://github.com/Multition/multition-mobile/releases/tag/v0.1.3) |
| Giới thiệu sản phẩm | [Landing page và hướng dẫn cài](https://multition-web.trannhatbaoanhtnba.workers.dev/#download) · [Poster Multition A0](reports/Multition_Poster_A0.pdf) |
| Thiết kế Assignment 2 | [File Figma](https://www.figma.com/design/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41751-4) · [Prototype tương tác](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41754-2&starting-point-node-id=41754%3A2) · [Behance](https://www.behance.net/gallery/258713943/Multition-Mobile-UIUX-case-study) · [Bản lưu thiết kế](behance/PUBLISH.md) |
| Kiểm thử và triển khai | [CI mobile](https://github.com/Multition/multition-mobile/actions/runs/51334682338) · [CI/CD backend](https://github.com/Multition/multition-api/actions/runs/51335370073) · [CI landing page](https://github.com/Multition/multition-web/actions/runs/51340006761) · [Swagger production](https://multition-api.brainstorm-challenge.id.vn/api-docs) |
| Đánh giá với người dùng | [Đối tượng, thiết bị và phản hồi](development/assignment-3-pilot.md) · [Kết quả tổng hợp từ 9 người dùng](development/assignment-3-pilot-results.csv) · [Theo dõi các vấn đề còn mở](https://github.com/Multition/multition-mobile/issues/33) |
| Giám sát | [Tích hợp Sentry](https://github.com/Multition/multition-mobile/blob/v0.1.3/src/lib/monitoring.ts) · [Hồ sơ thu thập minh chứng](https://github.com/Multition/multition-infra/issues/4) |
| Khai báo hỗ trợ AI | [13 hạng mục và phần biên tập bản nộp](AI_ASSISTANCE.md) · [Mobile](https://github.com/Multition/multition-mobile/blob/main/AI_ASSISTANCE.md) · [Backend](https://github.com/Multition/multition-api/blob/main/AI_ASSISTANCE.md) · [Web](https://github.com/Multition/multition-web/blob/main/AI_ASSISTANCE.md) · [Hạ tầng](https://github.com/Multition/multition-infra/blob/main/AI_ASSISTANCE.md) |
