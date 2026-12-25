# Multition — Đặc tả kiến trúc và hướng giám sát sau pilot

**Mốc đối chiếu.** Chín sinh viên dùng thử APK **0.1.2** trong đợt đánh giá 18–24/12/2026. Bản kiến trúc pilot trong tài liệu này dùng snapshot đã phát hành và kiểm chứng kỹ thuật **APK Android 0.1.3** (build **4**, commit **0cbe28e**), **API c70cdb0** và **landing page d4998ac**. Log vận hành ngày 24–25/12 được dùng làm dữ liệu lịch sử. Các thành phần CloudWatch bổ sung, ECS Fargate, SQS, tracing phân tán, Prometheus và Grafana trong phương án sau pilot là **đề xuất triển khai**. [APK và thông tin phát hành](https://github.com/Multition/multition-mobile/releases/tag/v0.1.3) · [Mã nguồn mobile](https://github.com/Multition/multition-mobile/tree/0cbe28ed2e9271e77ec8e45da69916d12713603d) · [Mã nguồn API](https://github.com/Multition/multition-api/tree/c70cdb00c31cebe71568df82b5ddf7490937e359)

[Báo cáo Assignment 3](../reports/Cyberware_report.pdf) dùng Hình 6 cho kiến trúc pilot, Hình 11 cho bước củng cố EC2, Hình 12–13 cho kiến trúc dịch vụ và giám sát đề xuất, Hình 16 cho ba tuyến CI/CD và phát hành. Mục 4.8 giải thích cách tính tải thử.

| Sơ đồ | Phạm vi | Trạng thái |
|---|---|---|
| 1 | Stack production và đường đi của yêu cầu | Snapshot pilot |
| 2 | CI/CD, phát hành và đối chiếu phiên bản | Đã dùng ở pilot, là nền triển khai post-pilot |
| 3 | Sentry, Pino, Supabase SQL Editor, SSM và kiểm tra HTTPS | Đã dùng ở pilot |
| 4 | MVVM mobile, phiên đăng nhập, truy vấn và phát lỗi | Snapshot pilot, áp dụng cho phương án post-pilot |
| 5–6 | Toàn hệ thống và luồng giám sát bằng CloudWatch | Đề xuất post-pilot |
| 7 | Grafana, Prometheus, Node Exporter và Alertmanager | Phương án mở rộng theo nhu cầu |

## 4.1. Tổng quan hệ thống và ranh giới triển khai

Multition tổ chức việc tìm đồng đội quanh cuộc thi, bài tuyển và đơn ứng tuyển. Mobile điều phối tương tác, còn backend xác thực người gọi, kiểm tra quyền và quyết định trạng thái nghiệp vụ. Backend dùng **NestJS trên Node.js 24 theo modular monolith**. Cách tổ chức này cho phép các module tuyển đội phối hợp trong cùng một giao dịch PostgreSQL khi việc duyệt đơn đồng thời thay đổi đơn, số suất, thành viên và thông báo. [Đặc tả MVP](https://github.com/Multition/multition-docs/blob/a4381e440905bce2eb5c13bf08396e2680120f51/architecture/assignment-3.md)

### Sơ đồ 1 — Stack và tuyến runtime ở giai đoạn pilot

~~~mermaid
flowchart LR
    Student["Sinh viên · Android · đã thử API 33"]
    APK["APK · React Native 0.86 + Expo SDK 57 + TypeScript"]
    Edge["Cloudflare DNS và HTTPS công khai"]
    Web["React 19 + Vite 8 · Workers Static Assets"]
    Release["GitHub Release · APK 0.1.3 ký số"]
    Sentry["Sentry · lỗi phía thiết bị"]

    subgraph EC2["AWS EC2 · Linux · Docker Engine"]
        Tunnel["Cloudflare Tunnel · cloudflared"]
        API["NestJS 12 + Express · Node.js 24 · TypeScript"]
        Domain["Auth, hồ sơ/CV, cuộc thi, đội, bài tuyển, đơn, chat, thông báo"]
        Logs["Pino + pino-http → stdout → Docker json-file"]
        Tooling["OpenAPI / Swagger · /health · /ready"]
        Tunnel -->|"127.0.0.1:4000"| API
        API --> Domain
        API --> Tooling
        API --> Logs
    end

    subgraph Data["Dịch vụ xác thực và lưu trữ"]
        Google["Google OAuth"]
        Auth["Supabase Auth · phiên và access token"]
        DB[("Supabase PostgreSQL · dữ liệu nghiệp vụ và metadata CV")]
        R2[("Cloudflare R2 · bucket CV riêng tư")]
        Auth <-->|"Xác thực Google"| Google
    end

    Student --> APK
    Student --> Web
    Web -->|"Hướng dẫn cài và link tải"| Release
    Release -->|"Cài APK"| APK
    APK -->|"REST /v1/ · Bearer token"| Edge
    Edge -->|"Kết nối tunnel"| Tunnel
    APK -->|"supabase-js · OAuth/PKCE"| Auth
    API -.->|"Xác minh access token"| Auth
    Domain -->|"Prisma ORM 7 · PostgreSQL/TLS"| DB
    Domain -->|"AWS SDK S3 · lưu CV và cấp URL tải"| R2
    APK -->|"Tải CV khi có URL hợp lệ"| R2
    APK -.->|"Sentry SDK"| Sentry
~~~

Mũi tên liền thể hiện thao tác hoặc đường dữ liệu. Mũi tên đứt thể hiện xác thực hoặc tín hiệu vận hành. Hình 6 trong báo cáo mô tả cùng ranh giới triển khai. Các phiên bản dưới đây lấy từ manifest tại snapshot đã dùng cho báo cáo. [Manifest mobile](https://github.com/Multition/multition-mobile/blob/0cbe28ed2e9271e77ec8e45da69916d12713603d/package.json) · [Manifest backend](https://github.com/Multition/multition-api/blob/c70cdb00c31cebe71568df82b5ddf7490937e359/package.json) · [Manifest web](https://github.com/Multition/multition-web/blob/d4998ac02cc0781a4d0a2bc1a32128cfdce08c01/package.json)

### 4.1.1. Các đường đi chính

| Luồng | Cách hệ thống xử lý |
|---|---|
| **Gọi API** | APK gọi HTTPS tại [hostname API production](https://multition-api.brainstorm-challenge.id.vn/api-docs). Cloudflare chuyển qua tunnel của tiến trình `cloudflared` trên EC2, rồi đến cổng `127.0.0.1:4000` được ánh xạ vào container NestJS. Route nghiệp vụ theo hợp đồng OpenAPI dưới `/v1/`. |
| **Đăng nhập và phân quyền** | Supabase Auth thực hiện Google OAuth/PKCE và cấp phiên. APK gửi access token qua `Authorization: Bearer …`. API xác minh token theo cấu hình Supabase, sau đó kiểm tra quyền với dữ liệu nghiệp vụ. Ví dụ, quyền xét đơn thuộc trưởng đội hiện tại của bài tuyển. |
| **Lưu dữ liệu và CV** | Prisma truy cập Supabase PostgreSQL cho hồ sơ, cuộc thi, bài tuyển, đơn, đội hình và hội thoại. R2 giữ tệp CV trong bucket riêng tư. PostgreSQL lưu metadata và liên kết chia sẻ theo đơn. API kiểm tra quyền trước khi cấp URL tải có thời hạn. |
| **Phân phối** | Landing page React/Vite chạy trên Cloudflare Workers Static Assets và dẫn đến APK có chữ ký trên GitHub Release. APK 0.1.3 đã được thử nâng cấp trên Android 13 và gọi API triển khai. |
| **Phát hành backend** | GitHub Actions kiểm thử mã và image. Job deploy dùng GitHub OIDC, Amazon ECR và AWS Systems Manager để phát hành theo commit. EC2 chạy migration trước khi thay container. Kiểm tra `/health`, `/ready`, Swagger và revision sau khi đổi. Khi quay lui container, migration đã áp dụng vẫn có hiệu lực. |

[Runbook EC2 và khôi phục](https://github.com/Multition/multition-infra/blob/main/aws/README.md) · [Landing page công khai](https://multition-web.trannhatbaoanhtnba.workers.dev/#download)

### Sơ đồ 2 — Build, phát hành và tiếp nhận phiên bản

Đây là tuyến phát hành đã dùng ở pilot và là nền cho post-pilot. Pipeline Android, backend và web có điểm phát hành riêng. Build APK 0.1.3 dùng EAS trên máy nhóm. Workflow build Android theo yêu cầu là đường build bổ sung trong repo. [Phát hành mobile](https://github.com/Multition/multition-mobile/tree/0cbe28ed2e9271e77ec8e45da69916d12713603d/.github/workflows) · [Workflow API](https://github.com/Multition/multition-api/blob/c70cdb00c31cebe71568df82b5ddf7490937e359/.github/workflows/ci.yml) · [Deploy landing page](https://github.com/Multition/multition-web/blob/d4998ac02cc0781a4d0a2bc1a32128cfdce08c01/README.md)

~~~mermaid
flowchart LR
    subgraph Mobile["Mobile"]
        MobileSrc["Repo mobile · React Native, Expo, TypeScript"]
        MobileCI["GitHub Actions · typecheck, lint, contract tests"]
        EAS["EAS Build · profile release · ký Android"]
        APK["GitHub Release · APK 0.1.3 + SHA-256"]
        MobileSrc --> MobileCI
        MobileSrc -->|"Build trên máy nhóm"| EAS -->|"Đưa bản đã kiểm tra lên Release"| APK
    end

    subgraph Backend["Backend và hạ tầng"]
        APISrc["Repo API · OpenAPI, Prisma, NestJS"]
        APIActions["GitHub Actions · verify → images → deploy"]
        Role["AWS IAM deploy role · GitHub OIDC"]
        ECR["Amazon ECR · runtime image + migration image"]
        SSM["AWS Systems Manager · Run Command / SSM Agent"]
        Migrate["Prisma Migrate → Supabase PostgreSQL"]
        Runtime["EC2 · thay container Docker"]
        Smoke["Smoke check · /health, /ready, Swagger, revision"]
        Infra["Repo infra · CloudFormation · IAM và ECR"]
        APISrc --> APIActions --> Role
        Infra --> Role
        Infra --> ECR
        Role -->|"Đẩy image theo SHA"| ECR
        Role -->|"Gửi lệnh deploy"| SSM
        SSM -->|"Chạy migration trước"| Migrate
        ECR -->|"Pull image đúng revision"| Runtime
        Migrate -->|"Migration thành công"| Runtime
        Runtime --> Smoke
        Smoke -.->|"Nếu kiểm tra thất bại và có bản trước"| Runtime
    end

    subgraph WebTrack["Landing page"]
        WebSrc["Repo web · React, Vite, TypeScript"]
        WebCI["GitHub Actions · kiểm tra bản dựng"]
        Wrangler["Wrangler · phát hành Vite dist/"]
        Workers["Cloudflare Workers Static Assets"]
        WebSrc --> WebCI
        WebSrc --> Wrangler --> Workers
    end

    Workers -->|"Link tải"| APK
~~~

### 4.1.2. Sơ đồ 3 — Công cụ, nguồn tín hiệu và minh chứng pilot

~~~mermaid
flowchart LR
    App["APK 0.1.3 · Sentry React Native SDK"]
    Sentry["Sentry · pilot · release và issue"]
    Pino["NestJS · pino-http · JSON stdout"]
    DockerLogs[("Docker json-file trên EC2 · xoay vòng")]
    Read["AWS SSM / docker logs · đọc và tổng hợp"]
    Auth["Supabase Auth và hồ sơ PostgreSQL"]
    SQL["SQL Editor · truy vấn đếm tổng hợp"]
    Check["curl / CI smoke check · HTTPS qua tunnel"]
    Routes["NestJS /health và /ready"]
    DB["PostgreSQL · kiểm tra kết nối"]
    Review["Minh chứng báo cáo · ảnh thật, số tổng hợp và phạm vi đo"]
    App -->|"Lỗi mạng hoặc API 5xx được chọn"| Sentry
    Pino --> DockerLogs --> Read --> Review
    Sentry --> Review
    Sentry -.->|"request_id khi API có trả"| Read
    Auth --> SQL --> Review
    Check --> Routes
    Routes -->|"/ready"| DB
    Routes -->|"HTTP status, revision, request ID"| Review
~~~

- **Pino trên API.** `pino-http` ghi phương thức, đường dẫn bỏ query string, mã HTTP và `responseTime`. Giá trị `X-Request-ID` do API cấp khớp với `req.id` trong log. Container hiện ghi JSON qua driver `json-file`, xoay vòng tối đa ba file 10 MB. Nhóm đọc bằng `docker logs` qua AWS Systems Manager. Khi container được thay hoặc log xoay vòng, khả năng truy vết lịch sử phụ thuộc dữ liệu còn lưu. [Middleware Pino](https://github.com/Multition/multition-api/blob/c70cdb00c31cebe71568df82b5ddf7490937e359/src/app.ts) · [Script triển khai](https://github.com/Multition/multition-api/blob/c70cdb00c31cebe71568df82b5ddf7490937e359/scripts/deploy-ec2.sh)
- **Sentry trên mobile.** APK báo lỗi mạng và phản hồi HTTP 5xx ở các thao tác được gắn nhãn. Bản pilot tắt performance tracing. Một số sự kiện giữ `request_id` nếu API đã trả mã. Khi mất kết nối trước lúc nhận phản hồi, sự kiện có thể thiếu mã để đối chiếu trực tiếp với Pino. [Tích hợp Sentry](https://github.com/Multition/multition-mobile/blob/0cbe28ed2e9271e77ec8e45da69916d12713603d/src/lib/monitoring.ts)
- **Kiểm tra dịch vụ.** `/health` xác nhận tiến trình HTTP trả lời. `/ready` kiểm tra thêm khả năng truy cập PostgreSQL. Kiểm tra qua hostname công khai đi qua cả Cloudflare và tunnel. Ca thử OAuth hoặc CV/R2 cần minh chứng riêng. [Runbook kiểm tra triển khai](https://github.com/Multition/multition-infra/blob/main/aws/README.md)
- **Supabase SQL Editor.** Snapshot đếm 14 tài khoản Auth liên kết Google, 13 tài khoản có mốc đăng nhập và 12 hồ sơ app. Đây là ảnh chụp truy vấn tổng hợp. Bảng audit Postgres trống ở lần lấy mẫu, vì vậy nhóm chưa có tổng số lượt đăng nhập hay tỷ lệ OAuth thành công. [Hồ sơ đánh giá local](../development/assignment-3-pilot.md)
- **Kết quả lịch sử.** Từ 15:00 ngày 24/12 đến 00:16 ngày 25/12/2026 (ICT), mẫu Pino ghi **1.406** phản hồi `/v1/`, **0 phản hồi 5xx**, trung vị **642 ms** và p95 **1.354 ms** tại API. Mẫu gồm lưu lượng nghiệp vụ ghi được, có thể gồm thao tác thử. Số request, số tài khoản Auth và số người tham gia pilot có mẫu số riêng. [Hồ sơ đánh giá local](../development/assignment-3-pilot.md)

## 4.2. Kiến trúc mobile và quản lý trạng thái

APK dùng **TypeScript, React Native, Expo SDK 57 và Expo Router**. Mã được tổ chức theo feature và tách trách nhiệm theo MVVM. Màn hình nhận state và thao tác từ ViewModel, lớp API của feature ánh xạ tác vụ sang hợp đồng HTTP, còn HTTP client dùng chung quản lý phiên, timeout và lỗi. [Mã nguồn mobile tại mốc phát hành](https://github.com/Multition/multition-mobile/tree/0cbe28ed2e9271e77ec8e45da69916d12713603d/src)

### Sơ đồ 4 — Kiến trúc mobile và vị trí phát tín hiệu lỗi

~~~mermaid
flowchart LR
    subgraph Phone["Android · React Native 0.86 · Expo SDK 57 · TypeScript"]
        Router["Expo Router · tab và stack"]
        View["Màn hình React Native · hiển thị và nhận thao tác"]
        VM["ViewModel · React hooks · state và hành động"]
        Query["useResource / usePages · abort, refresh và cursor"]
        Feature["API của feature · kiểu từ OpenAPI"]
        Http["HTTP client · Bearer token, timeout, lỗi JSON"]
        Auth["AuthProvider + supabase-js · Google OAuth/PKCE"]
        Store[("Expo SecureStore · phiên")]
        SDK["Sentry SDK · sự kiện đã lọc dữ liệu cá nhân"]
        Router --> View --> VM
        VM -->|"Truy vấn danh sách"| Query --> Feature
        VM -->|"Thao tác ghi"| Feature
        Feature --> Http
        Http -.->|"Dữ liệu hoặc lỗi qua lớp API"| VM
        VM -.->|"Trạng thái hiển thị"| View
        Auth -->|"Access token"| Http
        Auth <-->|"Lưu / khôi phục phiên"| Store
        Http -.->|"ops được gắn nhãn · network / 5xx"| SDK
    end
    Supabase["Supabase Auth"]
    Backend["Cloudflare Tunnel → NestJS REST /v1/"]
    Sentry["Sentry · môi trường pilot"]
    Auth <-->|"OAuth, phiên và làm mới token"| Supabase
    Http <-->|"HTTPS, JSON, X-Request-ID"| Backend
    SDK --> Sentry
~~~

### 4.2.1. Chủ sở hữu và vòng đời của state

| Nhóm state | Nơi giữ và cách cập nhật |
|---|---|
| **Tương tác màn hình** | View hoặc ViewModel giữ từ khóa, tab, biểu mẫu và trạng thái hiển thị trong bộ nhớ. |
| **Danh sách và truy vấn** | Hook theo feature điều phối loading, dữ liệu rỗng, lỗi, refresh và phân trang bằng cursor. Có thể giữ kết quả cũ khi làm mới cùng truy vấn. |
| **Phiên đăng nhập** | Supabase Auth SDK và AuthProvider chia sẻ phiên. Expo SecureStore lưu để khôi phục khi mở lại app. HTTP client có thể thử lại một lần sau `401` khi đã lấy được token khác. |
| **Đơn, đội hình và quyền chat** | Backend/PostgreSQL giữ trạng thái chính thức. Mobile tải lại dữ liệu khi vào màn hình hoặc sau thao tác. API kiểm tra quyền theo tư cách thành viên hiện hành. |

### 4.2.2. Hành vi khi người dùng đổi ngữ cảnh

1. **Tìm kiếm.** ViewModel đợi từ khóa ổn định khoảng 300 ms, gọi truy vấn theo tab và hủy request cũ khi bộ tải thay đổi. Request đã hủy không cập nhật state. Kết quả có dữ liệu hiện thành danh sách. Truy vấn rỗng hiện thông báo, có thể xóa từ khóa. Lỗi tải có nút thử lại. [ViewModel tìm kiếm](https://github.com/Multition/multition-mobile/blob/0cbe28ed2e9271e77ec8e45da69916d12713603d/src/features/discovery/view-models.ts) · [Hook truy vấn](https://github.com/Multition/multition-mobile/blob/0cbe28ed2e9271e77ec8e45da69916d12713603d/src/features/discovery/queries.ts)
2. **Hội thoại và vòng đời.** Màn chat đồng bộ qua REST khoảng 5 giây một lần khi có focus và app đang hoạt động. Khi quay lại app, màn hình tải tiếp dữ liệu. Độ trễ người dùng nhìn thấy phụ thuộc chu kỳ tải, đường truyền và thời gian xử lý. [Mã nguồn nhắn tin](https://github.com/Multition/multition-mobile/tree/0cbe28ed2e9271e77ec8e45da69916d12713603d/src/features/messaging)
3. **Thao tác ghi.** API xác nhận kết quả chính thức. Với các thao tác hỗ trợ idempotency như gửi tin, lần gửi lại của cùng thao tác dùng cùng `Idempotency-Key`. Timeout có thể xảy ra sau khi request đã được ghi. [HTTP client](https://github.com/Multition/multition-mobile/blob/0cbe28ed2e9271e77ec8e45da69916d12713603d/src/lib/api.ts) · [Hợp đồng API](https://github.com/Multition/multition-api/blob/c70cdb00c31cebe71568df82b5ddf7490937e359/openapi/MVP-CONTRACT.md)

## Kiến trúc cải tiến sau pilot

### Quyết định đề xuất

**Ưu tiên CloudWatch cho EC2 và log API, tiếp tục dùng Sentry cho lỗi APK.** Một EC2 và một API hiện có ba nhu cầu vận hành cụ thể: phát hiện gián đoạn từ bên ngoài, tìm log của một request qua nhiều bản phát hành và biết khi nào máy cạn tài nguyên. CloudWatch đáp ứng các nhu cầu này mà không cần vận hành thêm máy thu metrics. Grafana có thể đọc trực tiếp CloudWatch khi nhóm cần dashboard chung. Prometheus có giá trị khi cần metrics ứng dụng chi tiết và truy vấn dài hạn theo nhiều dịch vụ. [EC2 và CloudWatch](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/viewing_metrics_with_cloudwatch.html) · [Grafana CloudWatch data source](https://grafana.com/docs/grafana/latest/datasources/aws-cloudwatch/) · [Prometheus data source](https://grafana.com/docs/grafana/latest/datasources/prometheus/)

### Lưu lượng pilot và kịch bản kiểm thử

Mẫu vận hành từ 15:00 ngày 24/12 đến 00:16:04 ngày 25/12/2026 (ICT) ghi 1.406 phản hồi API nghiệp vụ, trung bình khoảng 0,042 yêu cầu/giây, với 0 mã 5xx và p95 tại API là 1.354 ms. Ba route đọc có nhiều phản hồi 200 nhất là số hội thoại chưa đọc (351), danh sách cuộc thi (285) và danh sách bài tuyển (181). Chúng chiếm khoảng 58% số phản hồi trong mẫu. 9 người dùng thử, 14 tài khoản Auth, 12 hồ sơ và 6 tài khoản có lần đăng nhập gần nhất trong cửa sổ quan sát có phạm vi đếm khác nhau. Chưa đo DAU, tải đỉnh theo phút và số phiên đồng thời. [Hồ sơ pilot và minh chứng](../development/assignment-3-pilot.md)

Giả định để kiểm thử sau pilot gồm 20 request nền/người/ngày và 20% tập trung trong 15 phút cao điểm. Mỗi màn hình chat đang mở có thể tạo 2–3 request mỗi chu kỳ 5 giây. Ước lượng đỉnh ghép tải nền trong 15 phút với polling đồng thời. Tải bổ sung từ phân trang, retry và ghi nhận đã đọc được đo riêng trong phép thử.

| Kịch bản giả định | DAU | Request nền/ngày | Mở chat đồng thời | Đỉnh kết hợp trong 15 phút |
| --- | ---: | ---: | ---: | ---: |
| Một cộng đồng sinh viên | 100 | 2.000 | 5 | 2,4–3,4 yêu cầu/s |
| Nhiều trường trong một kỳ tuyển | 500 | 10.000 | 25 | 12,2–17,2 yêu cầu/s |
| Nhiều cuộc thi cùng hạn | 2.000 | 40.000 | 100 | 48,9–68,9 yêu cầu/s |

Chạy thử 4, 18 và 70 yêu cầu/giây trên staging, giữ mỗi mức 15 phút. Đo độ trễ từ đầu vào công khai, tỷ lệ 5xx, tải và kết nối PostgreSQL, các mã lỗi nghiệp vụ và thời gian phát thông báo. Ngưỡng thử ban đầu là p95 dưới 2 giây, 5xx dưới 1% và ca tranh suất cuối giữ đúng một người nhận. Các mức trên là đầu vào thử, chưa xác định năng lực của EC2 hay ECS.

### Kiến trúc dịch vụ đề xuất khi cần mở rộng riêng

- **API Gateway HTTP API → VPC Link → internal ALB → ECS Fargate.** Giữ hợp đồng REST /v1 và triển khai riêng Profile/CV, Messaging, Recruitment Core, Notifications API và worker. PostgreSQL dùng cùng một cụm trong giai đoạn chuyển tiếp với quyền ghi theo chủ dữ liệu. [Private integration](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-private.html)
- **Recruitment Core → transactional outbox → SQS → worker.** Đơn, suất và thành viên giữ cùng giao dịch với bản ghi outbox. Worker chống trùng theo mã sự kiện và chuyển lỗi nhiều lần vào DLQ. Kiểm chứng riêng tính nhất quán nghiệp vụ, độ trễ thông báo và giới hạn pool kết nối khi tăng task. [Transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
- **Giám sát dịch vụ.** CloudWatch thu access logs, log Pino, metrics Gateway/ECS/SQS và kết quả canary. Alarms gửi SNS. ADOT nhận span OTLP từ NestJS và worker để gửi X-Ray. Sentry tiếp tục ghi lỗi APK. [SQS metrics](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html) · [OpenTelemetry và X-Ray](https://docs.aws.amazon.com/xray/latest/devguide/xray-sdk-migration.html)

Ưu tiên đo trên modular monolith trước. Sau khi tối ưu truy vấn và giảm tải polling, cân nhắc tách thành phần còn nghẽn hoặc cần phát hành riêng. Dùng bằng chứng theo từng thành phần để chọn tách Messaging hay worker thông báo, đồng thời giữ giao dịch tuyển đội trong Core.

### Sơ đồ 5 — Phương án trung gian trên EC2 với CloudWatch

Sơ đồ vẽ cả stack vận hành và các đường telemetry để có thể đọc độc lập với sơ đồ pilot. Đường phát hành theo Sơ đồ 2. Hạ tầng bổ sung gồm nhóm log, chỉ số máy, probe công khai, dashboard, luật cảnh báo và đường gửi thông báo. [CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/MonitoringLogData.html) · [CloudWatch Agent](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html) · [CloudWatch Synthetics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Synthetics_Canaries.html)

~~~mermaid
flowchart LR
    Android["Android · React Native + Expo Router + TypeScript · MVVM"]
    Landing["React + Vite · Cloudflare Workers Static Assets"]
    Release["EAS Build → GitHub Release · APK ký số"]
    Edge["Cloudflare · DNS / HTTPS"]
    Google["Google OAuth"]
    Auth["Supabase Auth · PKCE / JWT"]
    PG[("Supabase PostgreSQL")]
    R2[("Cloudflare R2 · CV private")]
    Delivery["GitHub Actions · IAM OIDC, ECR và SSM"]
    Infra["Repo infra · CloudFormation và cấu hình giám sát đề xuất"]

    subgraph EC2["AWS EC2 · runtime và nguồn tín hiệu"]
        Tunnel["cloudflared"]
        API["Docker · NestJS + Express · Node.js 24"]
        DBClient["Prisma ORM 7"]
        R2Client["AWS SDK S3 · URL tải có thời hạn"]
        Pino["Pino/pino-http · JSON stdout"]
        Driver["Docker awslogs · chuyển log API"]
        CWAgent["CloudWatch Agent · RAM, đĩa"]
        Native["EC2 → AWS/EC2 · CPU, mạng, status check"]
        Tunnel -->|"127.0.0.1:4000"| API
        API --> DBClient
        API --> R2Client
        API --> Pino --> Driver
    end

    subgraph Ops["Giám sát sau pilot · đề xuất"]
        Probe["CloudWatch Synthetics · probe HTTPS"]
        Logs[("CloudWatch Logs · log group API")]
        Insights["Logs Insights · tra ID, đọc p50 / p95"]
        CW["CloudWatch Metrics · EC2, API và probe"]
        Board["CloudWatch Dashboard"]
        Alarm["CloudWatch Alarms"]
        SNS["Amazon SNS · thông báo đến người phụ trách"]
        Logs -->|"Metric filters"| CW
        Logs --> Insights
        CW --> Board
        CW --> Alarm --> SNS
    end

    Sentry["Sentry · issue theo app release, lỗi mạng / 5xx"]
    Owner["Người vận hành"]
    Landing -->|"Link tải"| Release --> Android
    Android -->|"Bearer token /v1/"| Edge --> Tunnel
    Android -->|"Đăng nhập và khôi phục phiên"| Auth
    Auth <-->|"Đăng nhập Google"| Google
    API -.->|"Xác minh access token"| Auth
    DBClient --> PG
    R2Client --> R2
    Delivery -.->|"Migration rồi phát hành image theo commit"| API
    Infra -.->|"Cấu hình log group, quyền và retention"| Logs
    Infra -.->|"Cài Agent và cấu hình metrics"| CWAgent
    Infra -.->|"Cấu hình alarm và kênh nhận cảnh báo"| Alarm
    Android -->|"Tải CV qua URL được cấp"| R2
    Android -.->|"Sentry SDK"| Sentry
    Driver --> Logs
    CWAgent --> CW
    Native --> CW
    Probe -->|"GET /ready qua HTTPS"| Edge
    Probe -->|"Kết quả và thời gian trả lời"| CW
    SNS --> Owner
    Owner --> Board
    Owner --> Insights
    Owner --> Sentry
    Sentry -.->|"Tra X-Request-ID khi có"| Insights
~~~

### Sơ đồ 6 — Tín hiệu, bộ thu, nơi lưu và nơi đọc

~~~mermaid
flowchart LR
    Req["Request hoàn tất dưới /v1/"]
    Host["EC2 host"]
    Path["Tuyến công khai · HTTPS → cloudflared → /ready → PostgreSQL"]
    Client["Android · lỗi có ngữ cảnh thiết bị và release"]
    AuthDB["Supabase Auth + hồ sơ app"]
    Native["AWS/EC2 · metrics gốc"]
    Agent["CloudWatch Agent · RAM, filesystem"]
    Probe["Synthetics canary · chạy ngoài EC2"]
    Pino["Pino · req.id, method, route chuẩn hóa, statusCode, responseTime"]
    Driver["Docker awslogs · IAM instance profile"]
    LogGroup[("CloudWatch Logs · /multition/production/api")]
    Filters["CloudWatch metric filters · tổng request và 5xx"]
    CW[("CloudWatch Metrics")]
    Insights["Logs Insights · tìm request ID, p50/p95 theo route"]
    Dash["CloudWatch Dashboard · EC2, API và probe"]
    Alarm["CloudWatch Alarms · status check, đĩa, probe, 5xx"]
    SNS["Amazon SNS · kênh của nhóm"]
    Sentry["Sentry · issue và lỗi theo release"]
    Report["Người vận hành · runbook và minh chứng"]
    SQL["Supabase SQL Editor · thống kê Auth có phạm vi"]

    Req --> Pino --> Driver --> LogGroup
    LogGroup --> Filters --> CW
    LogGroup --> Insights --> Report
    Host --> Native --> CW
    Host --> Agent --> CW
    Probe -->|"Kiểm tra truy cập công khai"| Path
    Probe -->|"Thành công, thất bại và độ trễ probe"| CW
    CW --> Dash --> Report
    CW -->|"Metric math + điều kiện đủ mẫu"| Alarm --> SNS --> Report
    Client --> Sentry --> Report
    Sentry -.->|"Lookup thủ công bằng request_id nếu có"| Insights
    AuthDB --> SQL -->|"Số liệu sử dụng, đọc theo đợt"| Report
~~~

### Giai đoạn 1 — CloudWatch cho vận hành

| Việc cần làm | Thiết kế đề xuất | Cách nghiệm thu |
|---|---|---|
| **Đo tình trạng EC2** | Dùng metrics EC2 có sẵn cho CPU, mạng và status checks. Dùng CloudWatch Agent cho RAM và dung lượng phân vùng chứa Docker. Nếu loại máy dùng CPU credits, theo dõi thêm số dư credit. | Dashboard có chuỗi dữ liệu, đúng dimension và thể hiện được khoảng mất dữ liệu. [Metrics EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/viewing_metrics_with_cloudwatch.html) · [CloudWatch Agent](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html) |
| **Tập trung log API** | Tạo log group `/multition/production/api`, retention ban đầu đề xuất **14 ngày**. Đổi logging driver của riêng container API sang `awslogs` trong đợt phát hành có kiểm soát. Pre-create log group, cấp quyền theo log group và dùng instance profile. Chọn một đường chuyển log cho cùng container để tránh đếm trùng. | Truy vấn được log JSON theo `req.id` từ một request có `X-Request-ID`. Kiểm tra rotation, truy cập log tại máy qua dual logging và hành vi khi đích gửi log tạm không sẵn sàng trước khi bật production. [Docker awslogs](https://docs.docker.com/engine/logging/drivers/awslogs/) · [Docker dual logging](https://docs.docker.com/engine/logging/dual-logging/) |
| **Đo mức sẵn sàng từ bên ngoài** | Probe HTTPS `/ready` qua hostname công khai, có thể dùng CloudWatch Synthetics. Đặt chu kỳ ban đầu phù hợp chi phí và yêu cầu phát hiện gián đoạn. Cảnh báo khi thất bại liên tiếp. | Probe xác nhận API phản hồi từ bên ngoài EC2. Thử cảnh báo bằng một đích staging có lỗi có kiểm soát, rồi xác minh trạng thái phục hồi. [CloudWatch Synthetics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Synthetics_Canaries.html) |
| **Đo request, lỗi và độ trễ** | Từ log hoàn tất `/v1/`, lấy tổng lượt và số 5xx bằng metric filters. Dùng metric math cho tỷ lệ 5xx với ngưỡng mẫu tối thiểu. Dùng Logs Insights để đọc p50/p95 theo cửa sổ và nhóm route khi đã chuẩn hóa route. Giữ lỗi 4xx và probe ở nhóm riêng. | So sánh một cửa sổ CloudWatch với mẫu Docker logs. Kiểm tra đủ tử số, mẫu số, đơn vị mili giây và trạng thái thiếu dữ liệu. [Metric filters](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/MonitoringLogData.html) · [Metric math](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/using-metric-math.html) · [Logs Insights](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_QuerySyntax-Stats.html) |
| **Đưa cảnh báo đến người phụ trách** | CloudWatch Alarm gửi trạng thái qua một SNS topic của nhóm. Cảnh báo lỗi mobile tiếp tục theo dõi ở Sentry theo release. | Trigger một cảnh báo staging, xác nhận người nhận biết được dịch vụ, nguồn tín hiệu, thời gian và bước kiểm tra tiếp theo. [CloudWatch và SNS](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Notify_Users_Alarm_Changes.html) |

**Quy tắc vận hành.** Ưu tiên cảnh báo probe, status check và đĩa gần đầy. Với traffic ít, đọc cả số lượt 5xx lẫn tỷ lệ và phân biệt không có request với mất dữ liệu thu thập. Đặt kỳ retention, số alarm và tần suất probe theo ngân sách. Chi phí phụ thuộc khu vực, lượng log đi vào, lưu trữ, truy vấn, custom metrics và số lần chạy probe. [Bảng giá CloudWatch](https://aws.amazon.com/cloudwatch/pricing/)

**Quy tắc dữ liệu.** Giữ request ID để truy vết trong log. Dùng route template như `/v1/recruitment-posts/:id`, method, status class và environment cho metric labels. Loại email, token, URL tải CV có chữ ký, nội dung CV/chat và payload người dùng trước khi chuyển log. Pino hiện bỏ query string, còn URL path có thể chứa ID thực. Cần rà các trường ghi log và chuẩn hóa route trước khi mở rộng thu thập. [Thực hành instrumentation của Prometheus](https://prometheus.io/docs/practices/instrumentation/)

### Giai đoạn 2 — Khi nào cần Grafana hoặc Prometheus

| Phương án | Khi phù hợp với Multition | Đánh đổi |
|---|---|---|
| **CloudWatch dashboard + Sentry** | Một backend EC2, cần biết server đang khỏe hay không, tìm request khi có lỗi và giám sát lỗi APK. | Ít thành phần tự vận hành. Cần theo dõi chi phí ingest, truy vấn, metrics và probe. |
| **Grafana đọc CloudWatch** | Cần một dashboard nhóm dễ chia sẻ, trong khi dữ liệu vận hành vẫn ở CloudWatch. | Thêm một lớp hiển thị và quyền đọc. Có thể giữ cảnh báo ở CloudWatch để tránh gửi trùng. [Grafana CloudWatch](https://grafana.com/docs/grafana/latest/datasources/aws-cloudwatch/) |
| **Prometheus + Grafana** | Cần histogram cho từng nhóm route định danh ổn định, độ trễ phụ thuộc như DB/R2 hoặc metrics nhiều instance/dịch vụ. | Thêm instrumentation, lưu trữ chuỗi thời gian, retention và giám sát chính collector. Prometheus thu và truy vấn metrics. Grafana trình bày dashboard. Pino vẫn cung cấp chi tiết từng request và Sentry cung cấp ngữ cảnh lỗi APK. [Loại metrics Prometheus](https://prometheus.io/docs/concepts/metric_types/) · [Grafana Prometheus](https://grafana.com/docs/grafana/latest/datasources/prometheus/) |

Nếu chọn Prometheus, ưu tiên hai metric ứng dụng: counter `http_requests_total` và histogram `http_request_duration_seconds`. Đặt endpoint `/metrics` ở mạng nội bộ hoặc listener riêng, giới hạn truy cập từ collector, không công bố qua hostname API. Node Exporter có thể bổ sung metrics máy khi nhóm cần thu qua Prometheus. Probe từ bên ngoài vẫn cần chạy độc lập với EC2 để phát hiện khi cả máy hoặc tunnel gián đoạn. [Prometheus Node Exporter](https://prometheus.io/docs/guides/node-exporter/)

### Sơ đồ 7 — Mở rộng tùy chọn với Grafana và Prometheus

Mũi tên từ Grafana và Prometheus hướng tới nơi công cụ chủ động truy vấn. Grafana có thể chỉ dùng CloudWatch ở bước đầu. Khi có Prometheus, dùng PromQL để đọc counter và histogram. Nếu bật Alertmanager, phân công cảnh báo hạ tầng cho CloudWatch/SNS và cảnh báo theo metrics ứng dụng cho Prometheus/Alertmanager để một sự cố không gửi lặp từ hai bộ luật. [Grafana CloudWatch](https://grafana.com/docs/grafana/latest/datasources/aws-cloudwatch/) · [Prometheus Alertmanager](https://prometheus.io/docs/alerting/latest/overview/)

~~~mermaid
flowchart LR
    Host["EC2 Linux"]
    Nest["NestJS API"]
    Mobile["Android APK"]
    Metrics["Endpoint nội bộ /metrics · counter và histogram"]
    Node["Node Exporter nội bộ · tùy chọn khi cần metrics host trong Prometheus"]
    Prom[("Prometheus · scrape, lưu time series, PromQL")]
    AManager["Alertmanager · tùy chọn cho alert từ Prometheus"]
    Grafana["Grafana · dashboard có xác thực"]
    CW["CloudWatch Metrics và Logs · nguồn AWS"]
    CWAlarm["CloudWatch Alarms → SNS · cảnh báo EC2 và probe"]
    Pino["Pino JSON · request log"]
    Sentry["Sentry · lỗi APK theo release"]
    Owner["Người vận hành"]

    Host --> Node
    Nest --> Metrics
    Nest --> Pino -->|"Docker awslogs"| CW
    Mobile --> Sentry
    Prom -->|"Scrape riêng tư"| Metrics
    Prom -->|"Scrape riêng tư nếu chọn"| Node
    Grafana -->|"PromQL"| Prom
    Grafana -->|"CloudWatch data source · IAM read-only"| CW
    Prom -->|"Alert rules nếu bật"| AManager --> Owner
    CW --> CWAlarm --> Owner
    Owner --> Grafana
    Owner --> Sentry
~~~

Nếu cần điều tra một thao tác cụ thể, kỹ sư đọc Sentry theo bản APK và Pino theo request ID. Nếu cần biết lỗi có lặp theo dịch vụ hay khung giờ, dùng CloudWatch Metrics hoặc Prometheus. Độ trễ API, độ trễ nhìn từ probe và độ trễ người dùng thấy trên thiết bị là ba phép đo khác nhau.

### Thứ tự bàn giao khi bắt đầu triển khai

1. **Hạ tầng.** Chốt log group, thời gian lưu, IAM, nguồn metrics EC2, chi phí probe và kênh nhận cảnh báo.
2. **Backend và CI/CD.** Thử chuyển log ở staging. Đối chiếu request ID, mã HTTP, định dạng route và dữ liệu đã che. Tích hợp thay đổi cấu hình logging vào quy trình deploy và kiểm tra lại rollback.
3. **Vận hành.** Nghiệm thu dashboard và ít nhất một cảnh báo chạy được. Ghi runbook tra theo thứ tự **probe công khai → tình trạng EC2/tunnel → /ready → Pino/request ID → Sentry nếu lỗi xuất hiện trên APK**.
4. **Đánh giá sau khi có dữ liệu mới.** Đối chiếu giai đoạn tương đương với pilot. Tách tỷ lệ lỗi và độ trễ khỏi chỉ số hoàn thành nghiệp vụ. Tỷ lệ ứng viên gửi đơn, nhận phản hồi và chốt đội cần bộ mẫu người dùng hoặc dữ liệu nghiệp vụ có định nghĩa riêng.
