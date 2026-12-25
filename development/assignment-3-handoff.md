# Multition · Bàn giao phát triển Assignment 3

Multition giúp học sinh, sinh viên tìm cuộc thi, tìm đội đang tuyển hoặc đăng bài tìm đồng đội. Luồng nhóm cần demo là **mở cuộc thi → xem bài tuyển → nộp đơn → trưởng đội chấp nhận → vào đội và chat nhóm**.

## Bắt đầu ở đâu

Mở cả workspace từ `multition-infra/Multition.code-workspace` hoặc mở thư mục cha chứa các repo đã clone. Agent cần đọc được ít nhất repo mình làm, `multition-docs` và `multition-api`. Mỗi repo có nhánh và PR riêng. Xem [Developer Onboarding](onboarding.md).

| Cần biết gì | Đọc ở đâu |
| --- | --- |
| Đề bài, tiêu chí và sản phẩm nộp | [Đề Assignment 3](../assignment-3.md) |
| Luồng sản phẩm, quyền và stack | [Đặc tả MVP và kiến trúc](../architecture/assignment-3.md) |
| Method, payload, response, mã lỗi | [OpenAPI MVP](https://github.com/Multition/multition-api/blob/main/openapi/mvp-v1.yaml) · [Quyền, giao dịch, retry và ca nghiệm thu](https://github.com/Multition/multition-api/blob/main/openapi/MVP-CONTRACT.md) |
| Kiểu dữ liệu mobile | [Kiểu MVP cho UI và dữ liệu mock](https://github.com/Multition/multition-mobile/blob/main/src/types/generated/mvp-v1.d.ts) · [Kiểu API runtime](https://github.com/Multition/multition-mobile/blob/main/src/types/generated/core-api.d.ts) |
| Cơ sở dữ liệu | [EERD chỉnh sửa được](../architecture/eerd_v0.drawio.xml) và [hướng dẫn ánh xạ PostgreSQL](../architecture/eerd-drawing-guide.md) |
| Giao diện và điều hướng | [Figma prototype](https://www.figma.com/design/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41751-4) |

Dùng OpenAPI làm nguồn cho giao tiếp HTTP, tài liệu nghiệp vụ cho quyền và chuyển trạng thái, Figma cho giao diện. Nếu các nguồn lệch nhau, ghi ví dụ cụ thể vào issue để Bảo Anh chốt cùng người phụ trách trước khi sửa contract. Bản tài liệu, ảnh và Behance của Assignment 1–2 ghi lại các giai đoạn trước.

Hồ sơ bàn giao Assignment 3 gồm [báo cáo PDF](../reports/Cyberware_report.pdf), [đánh giá từ 9 người dùng](assignment-3-pilot.md), [bảng kết quả](assignment-3-pilot-results.csv) và [khai báo AI theo 13 hạng mục](../AI_ASSISTANCE.md). Nhóm xác nhận ít nhất 7 người ngoài nhóm phát triển. Các phản hồi thử từ xa thuộc APK 0.1.2. Kiểm thử hồi quy và minh chứng phát hành dùng APK 0.1.3. Tệp khai báo tổng hợp dẫn đến nhật ký AI của từng repo.

Tệp nộp qua trang môn học là [Cyberware_report.pdf](../reports/Cyberware_report.pdf). Báo cáo dẫn đến [APK 0.1.3](https://github.com/Multition/multition-mobile/releases/tag/v0.1.3), [landing page và hướng dẫn cài](https://multition-web.trannhatbaoanhtnba.workers.dev/#download), [poster A0](../reports/Multition_Poster_A0.pdf) và [GitHub Project](https://github.com/orgs/Multition/projects/3). Các vấn đề sau pilot còn mở được theo dõi ở [Mobile #33](https://github.com/Multition/multition-mobile/issues/33).

## Codebase Assignment 3

| Repo | Phần đã tích hợp | Tiêu chí bàn giao codebase |
| --- | --- | --- |
| `multition-mobile` | Đăng nhập Google, onboarding, hồ sơ/CV, Home/Search, đăng tuyển, xét đơn, quản lý đội, chat, thông báo và quản trị cuộc thi. | Typecheck, lint, test contract và sinh bundle Android. [Hồ sơ/CV #26](https://github.com/Multition/multition-mobile/pull/26) · [Quản trị #27](https://github.com/Multition/multition-mobile/pull/27) |
| `multition-api` | NestJS có đủ 38 thao tác MVP, xác thực Supabase, lưu CV riêng tư, cùng Prisma schema, migrations và seed. | Migrate trên database trống, kiểm tra drift, seed, OpenAPI, test, kiểm thử đồng thời và build. [Hướng dẫn API](https://github.com/Multition/multition-api/blob/main/README.md) · [Hồ sơ/CV #26](https://github.com/Multition/multition-api/pull/26) |
| `multition-infra` | Compose cho PostgreSQL và API local, script clone, cấu hình workspace và hướng dẫn AWS/R2. | Compose nhận cấu hình Supabase và cấu hình R2 tùy chọn để thử luồng CV. [Developer Onboarding](onboarding.md) |
| `multition-web` | Landing page React/Vite song ngữ và cấu hình Cloudflare Workers. | Lint, typecheck và build. [Issue landing page phát hành](https://github.com/Multition/multition-web/issues/3) |
| `multition-docs` | Đề bài, kiến trúc, EERD, luồng nghiệp vụ, hướng dẫn và minh chứng thiết kế. | Handoff dẫn đến source hiện tại và tiêu chí nghiệm thu. [Kiến trúc và luồng MVP](../architecture/assignment-3.md) |

`openapi/openapi.json` là Swagger sinh từ NestJS. Mobile lưu `core-api.d.ts` cho API runtime và `mvp-v1.d.ts` cho hợp đồng nghiệp vụ. Khi ghép thay đổi liên repo, so hai tệp với thư mục `openapi/generated/` trong revision API dùng để kiểm thử.

### Kết quả nghiệm thu local

- PostgreSQL 18 áp dụng đủ hai migration trên database trống, kiểm tra schema đạt và hai lần seed cho cùng số bản ghi. API qua 862 ca tự động và 5 ca kiểm thử đồng thời.
- Mobile đạt typecheck, lint và 30 ca kiểm thử contract. Export bundle Android và build landing page đều thành công.
- Client mobile chạy qua HTTP với NestJS và PostgreSQL local. Các ca đi qua tạo hồ sơ, đăng tuyển kèm đề xuất, gửi đơn với CV, xác minh, duyệt vào đội, chat và thông báo. Dùng JWT ký bằng khóa thử và kho CV mô phỏng để kiểm tra local. Kiểm chứng Google OAuth và R2 thật thuộc mốc phát hành.

## Phân công

| Thành viên | Phạm vi | Đầu ra bàn giao |
| --- | --- | --- |
| **Trần Nhật Bảo Anh** | Chủ trì API contract, tích hợp source, Google OAuth/Supabase, cấu hình và kết nối môi trường AWS/R2/Cloudflare, CI/CD, monitoring, landing page, release và báo cáo. | Môi trường tích hợp, API HTTPS, GitHub Release có APK tương thích Android 13, landing page có link tải, ảnh app thực tế, hướng dẫn cài và kênh phản hồi, báo cáo và link minh chứng. |
| **Nguyễn Quốc Trung** | React Native và MVVM. Làm onboarding, hồ sơ/CV, Home, Search, đăng tuyển, ứng tuyển, quản lý bài và đơn, màn admin từ Figma, chat và thông báo. Kết nối module xác thực do Bảo Anh bàn giao. | Màn hình và điều hướng chạy trên Android, tích hợp API theo contract, xử lý loading/empty/error/retry. Cung cấp ảnh màn hình app thật và ca kiểm thử mobile. |
| **Trương Hữu Quốc** | Prisma schema, migrations, ràng buộc, indexes và seed. Backend REST cho chat 1–1, chat đội và thông báo. Phối hợp với Hoàng về giao dịch và dữ liệu nguồn của các sự kiện. | Database dựng được từ đầu, seed tái lập, API chat/thông báo và test quyền chat, chống trùng tin nhắn/thông báo. |
| **Trần Nguyễn Kim Hoàng** | NestJS cho hồ sơ, CV, cuộc thi và admin, đội, bài tuyển, ứng tuyển và membership. Viết thao tác lưu và cấp link CV trên bucket cấu hình sẵn, kiểm tra quyền và viết giao dịch nghiệp vụ. | Controller, service, DTO theo OpenAPI và test cho quyền, xác minh, hạn mức suất, duyệt đồng thời, CV và retry. |

## Mốc tích hợp

| Mốc | Công việc và tiêu chí nghiệm thu |
| --- | --- |
| **1. Khám phá** | Quốc chuẩn bị migration và seed cho cuộc thi, đội và bài tuyển. Hoàng hiện thực API đọc. Trung dùng kiểu DTO từ OpenAPI để làm UI với dữ liệu mẫu trong lúc chờ API rồi chuyển sang API chạy thực. Demo được **Home → chi tiết cuộc thi → bài tuyển**. Home, Search và form đăng dùng cùng ID cho mỗi kỳ thi. |
| **2. Codebase MVP** | Chạy client mobile qua NestJS và PostgreSQL local cho **đăng tuyển → gửi đơn → xác minh cuộc thi → duyệt → vào đội → chat nhóm**. Kiểm tra thêm hồ sơ/CV, chat 1–1, thông báo, quyền truy cập và retry. Chốt revision API và mobile sau khi kiểm thử. |
| **3. Phát hành và đánh giá** | Bảo Anh tích hợp release và landing page. Cả nhóm kiểm tra APK cài được trên Android 13, mời ít nhất 5 người ngoài nhóm thao tác theo [kịch bản pilot](assignment-3-pilot.md) và ghi phản hồi, số liệu giám sát. Người phụ trách feature sửa và kiểm chứng phần cải tiến. Bảo Anh tổng hợp báo cáo, poster A0 và các link minh chứng. |

## Các issue triển khai

| Issue | Ai làm, repo nào | Bắt đầu và bàn giao |
| --- | --- | --- |
| Schema và dữ liệu demo cho luồng khám phá | **Quốc** · `multition-api` | Schema và seed đã có trên `main`. Dùng ID demo và các ca nghiệm thu để kiểm tra API. [Hướng dẫn seed](https://github.com/Multition/multition-api/blob/main/prisma/SEED.md) |
| API đọc cuộc thi và bài tuyển | **Hoàng** · `multition-api` | Đọc OpenAPI cho `GET /v1/competitions`, chi tiết cuộc thi, `GET /v1/recruitment-posts` và chi tiết bài. Có thể viết DTO và test song song với schema. Bàn giao dữ liệu live và các test lọc theo ID cuộc thi, tìm theo `q` và hiển thị theo trạng thái xác minh. |
| Home, Search và chi tiết bài tuyển | **Trung** · `multition-mobile` | Mở PR từ Figma với DTO mock dùng kiểu sinh sẵn. Demo **Home → cuộc thi → đội đang tuyển → bài tuyển** và Search hai tab. Nối API thật khi Hoàng bàn giao, xử lý loading, rỗng, lỗi và retry trong ViewModel. |
| Đăng nhập và môi trường tích hợp | **Bảo Anh** · `multition-mobile`, `multition-api`, `multition-infra` | Bàn giao OAuth callback/session cho mobile, định danh người gọi và quyền admin cho backend, bộ tài khoản dev/test và cấu hình local. Các bạn chạy mock UI hoặc test riêng khi phần này đang làm. |
| Hồ sơ, CV và đăng tuyển | **Hoàng + Trung** · API và mobile, **Quốc** phụ trách schema | Bàn giao hồ sơ, CV tùy chọn, tạo đội ở bài đầu tiên, đăng thêm cho đội hiện có, sửa và đóng bài. Phối hợp với Bảo Anh để kiểm thử tích hợp R2 và quyền truy cập CV. |
| Đề xuất và xác minh cuộc thi | **Hoàng + Trung** · API và mobile, **Quốc** phụ trách schema | Khi chưa có cuộc thi, đăng tuyển và đề xuất trong cùng thao tác. Test bài lên Search ngay, admin sửa cùng ID, kiểm soát quyền, gộp trùng và từ chối. |
| Ứng tuyển, duyệt đơn và đội hình | **Hoàng + Trung** · API và mobile, **Quốc** phụ trách schema | Demo nộp, theo dõi, rút, chấp nhận hoặc từ chối và xác nhận thành viên. Test hai yêu cầu tranh suất cuối, gửi lại khi lỗi mạng và quyền sau khi rời đội. |
| Chat đội, chat 1–1 và thông báo | **Quốc** · API, **Trung** · mobile | Dùng quyền membership của luồng duyệt. Chat REST tải định kỳ khi hội thoại đang mở. Bàn giao quyền đọc/gửi, chống lặp tin hoặc thông báo và điều hướng từ thông báo. |
| Phát hành, kiểm thử thực tế và báo cáo | **Bảo Anh** chủ trì, cả nhóm tham gia | Dùng APK có version xác định, API HTTPS và landing page công khai. Lưu minh chứng người dùng thực tế, số liệu giám sát và ít nhất một cải tiến đã kiểm chứng khi khả thi. |

Khi xử lý lỗi tích hợp, gắn issue với repo và revision đã kiểm tra. Với luồng qua nhiều repo, liên kết các issue phụ thuộc trong GitHub Project.

## Quy tắc cần giữ khi hiện thực

- Home có danh sách cuộc thi nổi bật. Search có hai tab **Đội đang tuyển** và **Cuộc thi**, dùng từ khóa. Các bài trong chi tiết cuộc thi và form đăng bài phải dùng đúng ID cuộc thi.
- Cuộc thi chờ xác minh chỉ xuất hiện kèm bài tuyển hoặc đơn liên quan. Ứng viên vẫn gửi đơn. Chỉ thao tác chấp nhận ứng viên cần cuộc thi đã xác minh. Admin sửa trên cùng record, còn gộp hoặc từ chối phải giữ lịch sử theo contract.
- Số suất đăng thêm bằng quy mô mục tiêu trừ thành viên hiện tại, gồm trưởng đội, rồi trừ các suất chưa lấp của bài đang mở. Mỗi người tối đa một đơn đang chờ mỗi bài và một membership đang hiệu lực trong mỗi cuộc thi. Giữ lịch sử đơn khi tư cách thành viên kết thúc và cho phép nộp lại vào bài còn nhận đơn. Duyệt đơn, giữ chỗ và ghi hiệu ứng liên quan trong cùng giao dịch.
- CV PDF riêng tư. Người nộp chọn chia sẻ theo từng đơn. Backend kiểm tra quyền khi cấp link, giới hạn quyền chat đội theo membership đang hiệu lực và kiểm tra quyền admin ở từng thao tác.

## Bàn giao giữa các repo

- Ghi issue ở repo thực hiện và đưa vào [GitHub Project](https://github.com/orgs/Multition/projects/3). Với một tính năng qua nhiều repo, liên kết issue và PR để có thể chạy trọn luồng khi tích hợp.
- Quốc bàn giao Prisma model và seed có ID ổn định. Quốc và Hoàng thống nhất các thao tác chung như kiểm tra thành viên và ghi thông báo trong giao dịch. Hoàng bàn giao endpoint và lỗi nghiệp vụ theo OpenAPI để Trung tích hợp.
- Thay đổi method, payload, mã lỗi hoặc quyền cần cập nhật OpenAPI và types trước khi tích hợp mobile. Bảo Anh giữ đầu mối review thay đổi contract.

## Prompt khởi động cho từng agent

Thành viên có thể gửi đúng prompt dưới đây sau khi mở workspace. Khi đã có issue, thêm URL hoặc nội dung issue để agent biết phạm vi PR hiện tại.

### Trung · Mobile

```text
Tôi là Nguyễn Quốc Trung, phụ trách mobile Multition. Hãy đọc
multition-mobile/AGENTS.md và multition-docs/development/assignment-3-handoff.md,
rồi đối chiếu issue với Figma và API types MVP đã tích hợp trên main.
Kiểm tra thay đổi trên Expo Router và ViewModel tương ứng. Ghi chế độ mock hoặc
API trong từng ca cùng kết quả typecheck, lint, test contract và thao tác Android.
```

### Quốc · Database và backend chat/thông báo

```text
Tôi là Trương Hữu Quốc, phụ trách Prisma/PostgreSQL và backend chat/thông báo.
Hãy đọc multition-api/AGENTS.md, README và bảng ánh xạ EERD. Giúp tôi làm
multition-api#2 và #3 cho chat 1–1, chat đội và thông báo. Dùng các helper
cursor và Idempotency-Key đã có. Kiểm tra quyền hội thoại ở từng thao tác,
ghi thông báo cùng giao dịch và test gửi lại khi mất mạng. Phối hợp với
Hoàng về sự kiện ứng tuyển, thành viên và xác minh cuộc thi.
```

### Hoàng · Backend nghiệp vụ chính

```text
Tôi là Trần Nguyễn Kim Hoàng, phụ trách backend nghiệp vụ trong multition-api.
Hãy đọc AGENTS.md của repo, bản bàn giao và openapi/mvp-v1.yaml cùng
MVP-CONTRACT.md. Giúp tôi bàn giao multition-api#6 cho Home/Search/chi tiết.
Dùng Prisma và seed của Quốc, guard hồ sơ và helper cursor đã có. Kiểm thử
trạng thái xác minh, từ khóa, phân trang và ID cuộc thi. Ghi payload mẫu,
mã lỗi và kết quả test để Trung nối API. Dùng GET /v1/me hiện có khi bổ sung
PUT /v1/me/profile trong multition-api#9.
```

### Bảo Anh · Tích hợp và phát hành

```text
Tôi là Trần Nhật Bảo Anh, phụ trách OpenAPI, OAuth, hạ tầng, tích hợp, landing
page, phát hành và báo cáo Multition. Đọc bản bàn giao và đặc tả kiến trúc.
Giúp tôi review các PR theo contract, chuẩn bị môi trường dev cho nhóm rồi
kiểm chứng luồng trên Android. Nêu dependency và kết quả thực tế theo từng repo.
Khi nhận yêu cầu release, đối chiếu APK với commit, API HTTPS, landing page và
minh chứng môn học. Giữ cấu hình thật trong secret store của môi trường.
```

## Khi đánh dấu một issue hoàn thành

1. PR nêu luồng người dùng, dependency và bằng chứng chạy. Backend ghi dữ liệu seed, request/response và lỗi đã kiểm tra. Mobile ghi màn hình, thao tác kiểm thử, phiên bản API và phần nào còn dùng mock.
2. Chạy nhóm lệnh tương ứng trong [Onboarding](onboarding.md). Khi contract đổi, kiểm tra hai bản OpenAPI và đồng bộ kiểu API/mobile. Khi migration đổi, chạy trên database phát triển hoặc test được tạo mới để kiểm tra setup từ đầu.
3. Người phụ trách review diff, chạy lại hoặc kiểm chứng ca chính và giải thích được quyết định kỹ thuật. Với trợ giúp AI đáng kể, cập nhật `AI_ASSISTANCE.md`, ghi phần AI gợi ý hoặc tạo, phần thành viên tự hiện thực, mức đóng góp và bằng chứng xác minh. Cả nhóm dùng các bản ghi này cho báo cáo.

## Công bố bộ bàn giao

Bảo Anh đối chiếu commit API, snapshot mobile và kết quả kiểm thử local. Dùng mục **Assignment 3** trong README và GitHub Project để nhóm mở cùng bộ tài liệu.
