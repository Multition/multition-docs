# Multition · Đặc tả MVP và kiến trúc Assignment 3

**Trạng thái tài liệu** · Bản để nhóm rà soát trước khi phân công phát triển.

Multition giúp học sinh và sinh viên tìm cuộc thi, đăng bài tuyển đồng đội, ứng tuyển và lập đội dựa trên kỹ năng, lịch rảnh, mục tiêu và bằng chứng năng lực. Hành trình chính là **xem cuộc thi → xem bài tuyển → ứng tuyển → trưởng đội duyệt → tham gia đội và vào chat nhóm**.

## Phạm vi MVP và vai trò

| Người dùng hoặc tính năng | Phạm vi bản đầu |
| --- | --- |
| Người tìm đội | Đăng nhập Google, tạo hồ sơ, khám phá cuộc thi và bài tuyển, ứng tuyển, theo dõi và rút đơn đang chờ. |
| Trưởng đội | Tạo hoặc chọn đội mình quản lý, đăng và cập nhật bài tuyển, xem hồ sơ ứng viên, duyệt hoặc từ chối đơn. |
| Thành viên đã xác nhận | Xem đội hình, trao đổi trong chat của đội và theo dõi cập nhật liên quan. |
| Hồ sơ năng lực | Kỹ năng, vai trò, lịch rảnh, mục tiêu, dự án hoặc link portfolio/GitHub và CV PDF riêng tư. |
| Chat và thông báo | Chat 1–1 theo yêu cầu trò chuyện, chat văn bản theo đội và hộp thông báo trong ứng dụng. |

Một người có thể là trưởng đội ở cuộc thi này và là ứng viên ở cuộc thi khác. Danh sách cuộc thi ban đầu do nhóm chuẩn bị từ nguồn chính thức. Phạm vi bản đầu tập trung vào ghép đội thủ công qua bài tuyển. Các hướng lời mời tham gia đội chủ động, tìm kiếm thành viên độc lập, ghép đội bằng AI và cổng riêng cho ban tổ chức nằm ngoài MVP.

## Luồng nghiệp vụ

### Đăng nhập và chuẩn bị hồ sơ

1. Người dùng đăng nhập Google qua Supabase Auth. Sau khi hoàn tất xác thực, app chuyển về màn hình tương ứng với trạng thái hồ sơ.
2. Người dùng bổ sung kỹ năng, vai trò mong muốn, lịch rảnh và bằng chứng năng lực. Bước chọn lĩnh vực quan tâm có thể bỏ qua theo thiết kế.
3. CV có thể tải lên hồ sơ trước khi gửi đơn. Người dùng chọn chia sẻ CV riêng cho từng lần ứng tuyển.

### Khám phá cuộc thi và bài tuyển

1. Home có hai tab con **Cuộc thi nổi bật** và **Bài tuyển hiện tại**. Chọn tab nào để xem danh sách tương ứng và cuộn dọc.
2. Tab Search dành cho **cuộc thi** và **đội/bài tuyển**. Người dùng chủ động đổi nhóm kết quả. Thanh tìm kiếm giữ cố định khi cuộn và mỗi tag lọc có nút gỡ riêng.
3. Xem chi tiết cuộc thi để kiểm tra lĩnh vực, thời hạn và nguồn chính thức. Khi mở nguồn chính thức rồi quay lại, app giữ người dùng ở luồng đang xem.
4. Bài tuyển cho biết đội tuyển vai trò gì, còn bao nhiêu chỗ, yêu cầu kỹ năng và mức cam kết thời gian để người dùng quyết định ứng tuyển.

### Đăng, sửa và đóng bài tuyển

1. Trưởng đội chọn đội mình quản lý và cuộc thi tương ứng. Mỗi bài tuyển có **một vai trò**, mô tả yêu cầu, số chỗ và hạn tuyển.
2. Sau khi đăng, bài xuất hiện trong danh sách tuyển hiện tại khi còn mở. Chỉ trưởng đội có quyền đăng, sửa hoặc đóng bài của đội mình.
3. Sau khi có đơn, trưởng đội có thể sửa mô tả. Đổi vai trò hoặc số chỗ sau mốc đó cần đóng bài hiện tại và đăng bài mới.
4. Khi bài đóng, hết hạn hoặc hết chỗ, app dừng nhận đơn mới. Các đơn đang chờ bị ảnh hưởng chuyển sang **Đã đóng** và hiển thị lý do.

### Nộp và theo dõi đơn

1. Ứng viên mở bài, xem lại thông tin và chọn có chia sẻ CV hay không trước khi gửi. Trao đổi 1–1 là bước tùy chọn trước khi nộp.
2. Mỗi người nộp **một đơn cho mỗi bài tuyển**. Có thể ứng tuyển nhiều bài trong cùng một cuộc thi khi chưa gia nhập đội. Giới hạn một đơn cho mỗi bài vẫn áp dụng sau khi rút hoặc bị từ chối.
3. Khi nộp thành công, app xác nhận và cho chọn **Về Home** hoặc **Xem đơn đã ứng tuyển**. Người dùng xem trạng thái tại danh sách đơn của mình và có thể rút đơn đang chờ.

### Duyệt đơn và xác nhận thành viên

1. Trưởng đội xem danh sách đơn thuộc bài của đội mình, mở hồ sơ ứng viên và xem CV nếu được chia sẻ.
2. Chỉ xét được đơn đang chờ. Khi duyệt, backend kiểm tra quyền người duyệt, bài còn hạn, vị trí còn chỗ và ứng viên chưa tham gia đội khác trong cùng cuộc thi.
3. Duyệt thành công **xác nhận gia nhập đội ngay**. Trạng thái đơn, số chỗ và tư cách thành viên được cập nhật trong cùng giao dịch. App hiển thị trạng thái mới và quyền vào chat nhóm.
4. Mỗi người chỉ tham gia **một đội tại một thời điểm trong cùng một cuộc thi**. Khi một đơn được duyệt, các đơn đang chờ của người đó trong cùng cuộc thi đóng với lý do **Đã tham gia đội khác**.
5. Hai lượt duyệt cùng tranh suất cuối hoặc cùng duyệt một ứng viên vào hai đội phải cho kết quả hợp lệ. Gửi lại thao tác sau lỗi mạng giữ đúng một đơn hoặc một tư cách thành viên đã được xác nhận.

### Trao đổi và theo dõi cập nhật

- **Chat 1–1.** Từ hồ sơ hoặc bài tuyển, người dùng có thể gửi yêu cầu trò chuyện. Người nhận có thể chấp nhận, bỏ qua hoặc chặn. Chấp nhận yêu cầu cấp quyền nhắn tin riêng.
- **Chat nhóm.** Thành viên đã được xác nhận xem lịch sử và gửi tin văn bản của đội. Backend kiểm tra tư cách thành viên mỗi khi đọc hoặc gửi. Khi người dùng mất tư cách thành viên, quyền truy cập hội thoại kết thúc.
- **Thông báo.** Theo dõi các sự kiện có liên quan như đơn mới, kết quả xét đơn, yêu cầu trò chuyện và tin nhắn. Khi mở thông báo, app lấy trạng thái hiện tại của đơn hoặc hội thoại.

## Trạng thái và quyền dữ liệu

### Trạng thái đơn ứng tuyển

| Trạng thái nghiệp vụ | Khi nào hiển thị |
| --- | --- |
| `PENDING` · Đang chờ | Ứng viên đã gửi đơn và đang chờ trưởng đội phản hồi. Ứng viên có thể rút đơn trong trạng thái này. |
| `ACCEPTED` · Đã chấp nhận | Trưởng đội duyệt thành công và tư cách thành viên được xác nhận. |
| `REJECTED` · Bị từ chối | Trưởng đội đã xét và quyết định từ chối. |
| `WITHDRAWN` · Đã rút | Ứng viên rút đơn khi còn đang chờ. |
| `CLOSED` · Đã đóng | Đơn đang chờ kết thúc vì bài đóng, hết hạn, hết chỗ hoặc ứng viên đã vào đội khác trong cuộc thi. Ghi rõ lý do cho người dùng. |

### Quyền truy cập

| Dữ liệu hoặc thao tác | Ai có quyền |
| --- | --- |
| Cập nhật hồ sơ và quản lý CV cá nhân | Chủ tài khoản. |
| Xem chi tiết đơn ứng tuyển | Chủ đơn và trưởng đội quản lý bài tuyển. |
| Rút đơn đang chờ | Chủ đơn. |
| Duyệt hoặc từ chối | Trưởng đội quản lý bài tuyển. |
| Mở CV từ một đơn ứng tuyển | Chủ CV. Trưởng đội được xem nếu có quyền xét đơn, đơn còn đang chờ và ứng viên đang chia sẻ CV cho đơn đó. |
| Xem lịch sử và gửi trong chat nhóm | Thành viên hiện tại của đội. |

### Lưu và chia sẻ CV

App gửi PDF tối đa **5 MB** qua NestJS. Backend kiểm tra file, lưu vào bucket R2 riêng tư và ghi metadata như chủ sở hữu, mã đối tượng, tên và kích thước trong PostgreSQL. Việc chia sẻ liên kết với **một đơn cụ thể**.

Mỗi lần trưởng đội mở CV, backend kiểm tra lại quyền rồi cấp link tải có thời hạn ngắn. Khi đơn được duyệt, bị từ chối, rút hoặc đóng, hoặc khi quyền chia sẻ thay đổi, backend dừng cấp link mới cho trưởng đội. Link đã cấp hết hiệu lực theo thời hạn của nó. Quyền truy cập R2 nằm ở backend và log loại trừ file, token và nội dung tin nhắn.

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
| Hạ tầng | Docker Compose chạy API và PostgreSQL local. Nếu chọn tên miền Cloudflare cho API trên EC2, dùng Cloudflare Tunnel cho HTTPS. |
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

NestJS triển khai như **một ứng dụng modular monolith**. Controller xử lý HTTP, service áp dụng quy tắc nghiệp vụ và Prisma truy cập dữ liệu. Các module dùng service được export để phối hợp.

| Module dự kiến | Trách nhiệm |
| --- | --- |
| `Auth` | Xác thực phiên Supabase và xác định người dùng cho các thao tác tiếp theo. |
| `Profiles` | Hồ sơ, bằng chứng năng lực và quyền sở hữu CV. |
| `Competitions` | Danh sách, chi tiết và lọc cuộc thi. |
| `Recruitment` | Đội, bài tuyển, đơn ứng tuyển, quyền xem CV theo đơn và xác nhận thành viên. |
| `Messaging` | Yêu cầu trò chuyện 1–1, tin nhắn và quyền truy cập chat đội theo tư cách thành viên. |
| `Notifications` | Cập nhật liên quan đến đơn ứng tuyển và hội thoại trong ứng dụng. |

NestJS xác thực access token Supabase và dùng định danh `sub` để ánh xạ tài khoản. Quyền duyệt đơn, xem CV và đọc chat dựa trên dữ liệu nghiệp vụ trong PostgreSQL. Khi EC2 kết nối Postgres qua IPv4, dùng địa chỉ Session pooler từ Supabase.

Landing page phục vụ nội dung giới thiệu và phân phối APK. Mã nguồn của app, backend, landing page, hạ tầng và tài liệu nằm trong năm repo với các trách nhiệm ở [Repository Map](repository-map.md).

## Kiến trúc mobile

- `src/app/` chứa route và điều hướng Expo Router.
- `src/features/<feature>/` chứa giao diện, hook ViewModel và lớp truy cập API của tính năng. Tách file theo trách nhiệm khi tính năng cần.
- View nhận dữ liệu và hành động từ ViewModel. ViewModel phối hợp query, mutation và trạng thái hiển thị. API client gửi request và chuẩn hóa lỗi. OpenAPI là nguồn kiểu dữ liệu truyền qua HTTP.
- Dữ liệu server dùng query cache. Trạng thái như ô tìm, tag lọc và modal dùng state tại màn hình hoặc ViewModel. Khi app quay lại foreground hoặc kết nối phục hồi, tải lại dữ liệu cần thiết.
- Chat bản đầu dùng REST, tải định kỳ khi mở hội thoại và đồng bộ lại sau khi có mạng. Socket.IO được cân nhắc nếu pilot cho thấy độ trễ ảnh hưởng trải nghiệm.

Ví dụ, khi người dùng gỡ một tag ở Search, ViewModel cập nhật bộ lọc, query tải danh sách mới và View hiển thị kết quả. Các màn hình chính cần thể hiện trạng thái đang tải, trống, lỗi và thử lại.

## Tiêu chí nghiệm thu

| Kịch bản | Kết quả mong đợi |
| --- | --- |
| Nộp và duyệt đơn | Ứng viên gửi đơn có hoặc không kèm CV, trưởng đội duyệt, ứng viên thấy trạng thái và mở được chat đội. |
| Hai lượt duyệt tranh suất cuối | Chỉ một ứng viên được xác nhận. Đơn còn lại hiển thị kết quả nhất quán với số chỗ. |
| Hai đội cùng duyệt một ứng viên | Chỉ một đội xác nhận ứng viên trong cuộc thi đó. Đơn còn lại đóng đúng lý do. |
| Rút đơn, đổi quyền chia sẻ hoặc mất quyền xét đơn | Thao tác duyệt bị từ chối khi đơn đã rút. API dừng cấp link CV mới khi người xem mất quyền. |
| Tài khoản ngoài đội thử truy cập | Không xem được chi tiết đơn hoặc CV riêng tư ngoài quyền, cũng không đọc hay gửi tin trong chat đội. |
| Mất mạng sau khi gửi hoặc duyệt | App hiển thị trạng thái phù hợp và đồng bộ khi kết nối lại. Thử lại không tạo đơn hoặc thành viên trùng. |
| Đóng bài khi còn đơn đang chờ | Bài dừng nhận đơn và ứng viên thấy trạng thái đã đóng cùng lý do. |
| Home và Search | Đổi tab đổi đúng danh sách, gỡ một tag chỉ bỏ bộ lọc đó, quay lại từ link chính thức giữ được ngữ cảnh. |

## CI/CD và kiểm chứng phát hành

| Mốc | Quy trình |
| --- | --- |
| Pull request | API kiểm tra contract, typecheck, test và build. Mobile kiểm tra lint và typecheck. Web kiểm tra lint, typecheck và build. Infra kiểm tra shell và Compose. |
| Merge API vào `main` | Sau khi CI đạt, build Docker image theo commit và push ECR. Dùng GitHub OIDC và AWS Systems Manager cho bước triển khai. EC2 pull image, áp dụng Prisma migrations, cập nhật container, rồi kiểm tra `/health`, `/ready` và `/api-docs` qua HTTPS. |
| Merge landing page | Build React/Vite bằng `npm run build` rồi deploy `dist/` lên Cloudflare Workers Static Assets. Logo, CSS, ảnh công khai và nội dung giới thiệu nằm trong bản build. Cập nhật link tải khi APK đã qua kiểm tra trên thiết bị. |
| Phát hành APK | Workflow **Build Android APK** gọi EAS Build profile `release` sau khi project EAS, ký build và URL API HTTPS đã được cấu hình. Ghi version, commit và link tải trong GitHub Release. Thử tải, cài và dùng bằng mạng ngoài trên Android 13/API 33. |
| Pilot | Có ít nhất 5 người ngoài nhóm dùng APK. Đối chiếu tỷ lệ hoàn thành tác vụ ứng tuyển với lỗi/crash hoặc request thất bại. Ghi nhận vấn đề, sửa và kiểm tra lại. |

Chuỗi triển khai quan trọng nhất là **đăng nhập → xem cuộc thi → ứng tuyển → duyệt vào đội → mở chat nhóm**. Kiểm tra quyền, lỗi mạng, trạng thái trống và retry trên luồng này trước khi mời tester.

## Rà soát trước khi phân công

Workspace hiện có scaffold NestJS/OpenAPI, CI, build React/Vite và cấu hình EAS. Các luồng nghiệp vụ, kết nối Supabase, R2, triển khai AWS và phát hành landing page lên Cloudflare là các phần sẽ được triển khai. Landing page Vercel là sản phẩm tham chiếu Assignment 2.

Nhóm rà lại phạm vi, cách chuyển trạng thái, quyền xem CV và trách nhiệm của mỗi thành phần trên cùng tài liệu này. Sau khi thống nhất, nhóm mới phân công theo repo và đặc tả dữ liệu cùng API contract cho từng luồng.

Đối chiếu bản phát hành với đề Assignment 3 trên BK LMS. Báo cáo nêu phiên bản APK, phần đã hiện thực, minh chứng CI/CD, kiểm thử, pilot và kết quả giám sát. Landing page cập nhật link tải và hướng dẫn cài khi có APK đã kiểm chứng. Bộ nộp gồm poster PDF A0 cùng các liên kết yêu cầu. Khai báo sử dụng công cụ AI theo mục 5 của đề, gồm `AI_ASSISTANCE.md` trong các repo mã nguồn và tuyên bố trong báo cáo.
