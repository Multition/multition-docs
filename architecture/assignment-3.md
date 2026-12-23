# Multition · Đặc tả MVP và kiến trúc Assignment 3

**Trạng thái tài liệu** · Đặc tả bàn giao Assignment 3. [Phân công và các mốc tích hợp](../development/assignment-3-handoff.md)

Multition giúp học sinh và sinh viên tìm cuộc thi, đăng bài tuyển đồng đội, ứng tuyển và lập đội dựa trên kỹ năng, lịch rảnh, mục tiêu và bằng chứng năng lực. Hành trình chính là **xem cuộc thi → xem bài tuyển → ứng tuyển → trưởng đội duyệt → tham gia đội và vào chat nhóm**.

## Phạm vi MVP và vai trò

| Người dùng hoặc tính năng | Phạm vi bản đầu |
| --- | --- |
| Người tìm đội | Đăng nhập Google, tạo hồ sơ, khám phá cuộc thi và bài tuyển, nộp đơn với lời nhắn tùy chọn, theo dõi và rút đơn đang chờ. |
| Trưởng đội | Tạo đội khi đăng bài đầu tiên, quản lý bài tuyển và đội hình, xem hồ sơ ứng viên, duyệt hoặc từ chối đơn. |
| Thành viên đã xác nhận | Xem đội hình, trao đổi trong chat của đội, theo dõi cập nhật liên quan và có thể tự rời đội. |
| Hồ sơ năng lực | Kỹ năng, vai trò, lịch rảnh, mục tiêu, dự án hoặc link portfolio/GitHub và CV PDF riêng tư. |
| Chat và thông báo | Chat 1–1 theo yêu cầu trò chuyện, chat văn bản theo đội và hộp thông báo trong ứng dụng. |
| Admin Multition | Xem đề xuất cuộc thi, chỉnh thông tin và xác minh, gộp đề xuất trùng hoặc từ chối. |

Một người có thể là trưởng đội ở cuộc thi này và là ứng viên ở cuộc thi khác. Nhóm chuẩn bị dữ liệu mẫu cuộc thi đã xác minh từ nguồn chính thức, gắn ID ổn định cho từng kỳ thi và dùng các bài tuyển mẫu để demo. Người dùng bổ sung cuộc thi qua đề xuất khi đăng bài. Phạm vi bản đầu tập trung vào ghép đội thủ công qua bài tuyển. Lời mời tham gia đội chủ động, tìm kiếm thành viên độc lập, ghép đội bằng AI và cổng riêng cho ban tổ chức nằm ngoài MVP.

## Luồng nghiệp vụ

### Đăng nhập và chuẩn bị hồ sơ

1. Người dùng đăng nhập Google qua Supabase Auth. Sau khi hoàn tất xác thực, app chuyển về màn hình tương ứng với trạng thái hồ sơ.
2. Người dùng bổ sung kỹ năng, vai trò mong muốn, lịch rảnh và bằng chứng năng lực. Bước chọn lĩnh vực quan tâm có thể bỏ qua theo thiết kế.
3. CV có thể tải lên hồ sơ trước khi gửi đơn. Người dùng chọn chia sẻ CV riêng cho từng lần ứng tuyển.

### Khám phá cuộc thi và bài tuyển

1. Home hiển thị **Cuộc thi nổi bật** trong một danh sách cuộn dọc. Người dùng có thể đổi lĩnh vực ngay trên Home.
2. Search có hai tab **Đội đang tuyển** và **Cuộc thi**. Người dùng chủ động đổi tab và tìm theo từ khóa. Thanh tìm cố định khi cuộn. Tab **Cuộc thi** chỉ trả kết quả đã xác minh, còn bài tuyển đang mở có thể hiển thị cuộc thi **Chưa xác minh** ngay trên bài.
3. Chi tiết một cuộc thi hiển thị thời hạn, nguồn chính thức và mục **Các đội thi đang tuyển** của đúng cuộc thi đó. Từ mỗi bài tuyển, người dùng có thể mở chi tiết rồi ứng tuyển. Đóng hộp thể lệ hoặc quay về từ nguồn chính thức đều đưa người dùng về ngữ cảnh cuộc thi đang xem.
4. Bài tuyển cho biết đội tuyển vai trò gì, còn bao nhiêu chỗ, yêu cầu kỹ năng và mức cam kết thời gian để người dùng quyết định ứng tuyển.

### Đăng, sửa và đóng bài tuyển

1. Ở lần đăng đầu tiên, người dùng tìm cuộc thi đã xác minh theo từ khóa, nhập thông tin đội và bài tuyển rồi xem trước. Nếu chưa có cuộc thi, người dùng có thể điền thêm tên, ban tổ chức, lĩnh vực và link nguồn trong cùng form. Khi đăng thành công, hệ thống đồng thời liên kết cuộc thi, tạo đội, xác nhận người đăng là trưởng đội, tạo chat đội và xuất bản bài đầu tiên. Trưởng đội là thành viên đầu tiên được tính vào đội hình.
2. Các lần sau, trưởng đội chọn đội mình quản lý. Mỗi bài tuyển có **một vai trò**, mô tả yêu cầu, số suất và hạn tuyển. Số thành viên mục tiêu phải nằm trong giới hạn quy mô mà cuộc thi công bố, nếu có.
3. Chỉ trưởng đội có quyền đăng, sửa hoặc đóng bài của đội mình. Hệ thống chặn thao tác đăng hoặc thay đổi số lượng nếu tổng suất vượt hạn mức. Sau khi có đơn, trưởng đội có thể sửa mô tả. Đổi vai trò hoặc số suất sau mốc đó cần đóng bài hiện tại và đăng bài mới.
4. Bài đang mở xuất hiện trong danh sách tuyển hiện tại. Khi bài đóng, hết hạn hoặc lấp đủ suất, bài dừng nhận đơn và các đơn đang chờ bị ảnh hưởng chuyển sang **Đã đóng** cùng lý do. Phần suất chưa lấp của bài đã đóng hoặc hết hạn trở lại hạn mức tuyển của đội.

**Số suất có thể đăng thêm** bằng số thành viên mục tiêu trừ số thành viên hiện tại đã xác nhận trên Multition, gồm trưởng đội, và trừ tổng số suất chưa lấp của các bài đang mở.

Ví dụ, đội Nova có 3/4 thành viên và đang mở một suất developer. Hạn mức đăng thêm lúc này bằng 0. Một suất developer vẫn có thể nhận nhiều đơn ứng tuyển, với tối đa một ứng viên được duyệt vào suất đó.

### Đề xuất và xác minh cuộc thi

1. Đề xuất mới dùng trạng thái `PENDING_VERIFICATION`. Bài đang mở xuất hiện ngay trong Search → **Đội đang tuyển**. Cuộc thi chỉ xuất hiện kèm bài tuyển hoặc đơn liên quan trong thời gian chờ và chưa xuất hiện ở Home, Search → **Cuộc thi** hay form chọn cuộc thi.
2. Ứng viên gửi, rút và theo dõi đơn trong thời gian chờ. Trưởng đội xem và có thể từ chối đơn. Hệ thống chỉ cho phép **chấp nhận ứng viên** khi cuộc thi đã xác minh.
3. Admin xác minh sau khi kiểm tra nguồn và có thể chỉnh tên, ban tổ chức, URL chính thức, hạn hoặc thông tin liên quan. Hệ thống giữ nguyên `competitionId` khi xác minh. Home, Search, bài tuyển và đơn đọc từ cùng bản ghi. Sau khi xác minh, cuộc thi hiển thị trong danh mục và gợi ý đăng bài. Home hiển thị cuộc thi khi admin đánh dấu nổi bật.
4. Nếu đề xuất trùng một kỳ thi đã xác minh, admin có thể gộp các đội phù hợp vào bản ghi đích, giữ bài và đơn theo ID cũ. Khi có đội xung đột do trưởng đội đã có đội ở đích hoặc sai quy mô đội, admin phải xác nhận đóng các bài còn mở của những đội xung đột. Nếu từ chối đề xuất, admin ghi lý do, bài còn mở và đơn đang chờ kết thúc, các bên liên quan nhận thông báo. Lịch sử vẫn có thể xem theo quyền.

Chi tiết về khóa chống trùng URL, xác minh, quyền và xử lý đồng thời nằm trong [hợp đồng API](https://github.com/Multition/multition-api/blob/main/openapi/MVP-CONTRACT.md).

### Nộp và theo dõi đơn

1. Ứng viên mở bài, có thể viết một lời nhắn ngắn và chọn có chia sẻ CV hay không. App cho xem lại thông tin trước khi gửi. Trao đổi 1–1 là bước tùy chọn trước khi nộp.
2. Mỗi người có tối đa một đơn đang chờ cho mỗi bài tuyển. Khi tư cách thành viên kết thúc, người đó có thể nộp đơn mới vào bài còn nhận đơn. Đơn cũ vẫn nằm trong lịch sử. Đơn đã rút hoặc bị từ chối vẫn chặn nộp lại vào cùng bài.
3. Khi nộp thành công, app xác nhận và cho chọn **Về Trang chủ** hoặc **Xem ứng tuyển của tôi**, kể cả khi cuộc thi đang chờ xác minh. Mục **Ứng tuyển của tôi** hiển thị đơn vừa gửi, trạng thái hiện tại và thao tác rút đơn khi đơn còn chờ.

### Duyệt đơn và xác nhận thành viên

1. Trưởng đội xem danh sách đơn thuộc bài của đội mình, mở hồ sơ ứng viên và xem CV nếu được chia sẻ.
2. Chỉ xét được đơn đang chờ. Khi chấp nhận, backend kiểm tra quyền người duyệt, cuộc thi đã xác minh, bài còn mở và còn hạn, vị trí còn suất, đội còn chỗ và ứng viên chưa thuộc đội nào trong cùng cuộc thi.
3. Duyệt thành công **xác nhận gia nhập đội ngay**. Trạng thái đơn, số chỗ và tư cách thành viên được cập nhật trong cùng giao dịch. App hiển thị trạng thái mới và quyền vào chat nhóm.
4. Mỗi người chỉ tham gia **một đội tại một thời điểm trong cùng một cuộc thi**. Khi người đó có đội, các đơn còn chờ của họ trong cùng cuộc thi đóng với lý do **Đã có đội trong cuộc thi**.
5. Hai lượt duyệt cùng tranh suất cuối hoặc cùng duyệt một ứng viên vào hai đội phải cho kết quả hợp lệ. Gửi lại thao tác sau lỗi mạng giữ đúng một đơn hoặc một tư cách thành viên đã được xác nhận.

### Quản lý đội hình

- Đội hình và số thành viên được tính từ các tài khoản có tư cách thành viên hiện tại trên Multition. Điều kiện này cũng áp dụng khi kiểm tra hạn mức đăng bài.
- Thành viên thường có thể tự rời đội. Trưởng đội có thể loại thành viên khác khỏi đội mình quản lý.
- Khi một người rời hoặc bị loại, đội hình cập nhật và quyền truy cập chat nhóm của người đó kết thúc. Tin nhắn đã gửi và kết quả xét đơn trước đó vẫn thuộc lịch sử. Suất vừa trống trở lại hạn mức để trưởng đội có thể mở bài tuyển mới.

### Trao đổi và theo dõi cập nhật

- **Chat 1–1.** Từ hồ sơ hoặc bài tuyển, người dùng có thể gửi yêu cầu trò chuyện. Người nhận có thể chấp nhận, bỏ qua hoặc chặn. Chấp nhận yêu cầu cấp quyền nhắn tin riêng.
- **Chat nhóm.** Mỗi đội có một hội thoại văn bản. Thành viên hiện tại xem lịch sử và gửi tin. Backend kiểm tra tư cách thành viên mỗi khi đọc hoặc gửi.
- **Thông báo.** Theo dõi đơn mới, kết quả xét đơn, kết quả xác minh cuộc thi và yêu cầu trò chuyện đến. Tin nhắn thường xuất hiện trong mục Tin nhắn. Số chưa đọc ở Trang chủ tính mỗi hội thoại và mỗi yêu cầu đến một lần. Vuốt trái để xóa thông báo khỏi danh sách cá nhân.

## Trạng thái và quyền dữ liệu

### Trạng thái đơn ứng tuyển

| Trạng thái nghiệp vụ | Khi nào hiển thị |
| --- | --- |
| `PENDING` · Đang chờ | Ứng viên đã gửi đơn và đang chờ trưởng đội phản hồi. Ứng viên có thể rút đơn trong trạng thái này. |
| `ACCEPTED` · Đã chấp nhận | Trưởng đội duyệt thành công và tư cách thành viên được xác nhận. |
| `REJECTED` · Bị từ chối | Trưởng đội đã xét và quyết định từ chối. |
| `WITHDRAWN` · Đã rút | Ứng viên rút đơn khi còn đang chờ. |
| `CLOSED` · Đã đóng | Đơn đang chờ kết thúc vì bài đóng, hết hạn, hết suất hoặc ứng viên đã có đội trong cuộc thi. Ghi rõ lý do cho người dùng. |

### Quyền truy cập

| Dữ liệu hoặc thao tác | Ai có quyền |
| --- | --- |
| Cập nhật hồ sơ và quản lý CV cá nhân | Chủ tài khoản. |
| Xem chi tiết đơn ứng tuyển | Chủ đơn và trưởng đội quản lý bài tuyển. |
| Rút đơn đang chờ | Chủ đơn. |
| Duyệt hoặc từ chối | Trưởng đội quản lý bài tuyển. |
| Rời đội hoặc loại thành viên | Thành viên thường có thể tự rời. Trưởng đội có thể loại thành viên khác trong đội mình quản lý. |
| Mở CV từ một đơn ứng tuyển | Chủ CV. Trưởng đội được xem nếu có quyền xét đơn, đơn còn đang chờ và ứng viên đang chia sẻ CV cho đơn đó. |
| Xem lịch sử và gửi trong chat nhóm | Thành viên hiện tại của đội. |
| Xem hàng chờ, xác minh và chỉnh cuộc thi | Admin Multition được cấp quyền phía backend. |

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
| `Competitions` | Danh mục đã xác minh, tìm theo từ khóa, đề xuất và thao tác xác minh của admin. |
| `Recruitment` | Đội, bài tuyển, đơn ứng tuyển, quyền xem CV theo đơn và xác nhận thành viên. |
| `Messaging` | Yêu cầu trò chuyện 1–1, tin nhắn và quyền truy cập chat đội theo tư cách thành viên. |
| `Notifications` | Cập nhật đơn ứng tuyển, kết quả xác minh cuộc thi và hội thoại trong ứng dụng. |

NestJS xác thực access token Supabase và dùng định danh `sub` để ánh xạ tài khoản. Quyền duyệt đơn, xem CV và đọc chat dựa trên dữ liệu nghiệp vụ trong PostgreSQL. Khi EC2 kết nối Postgres qua IPv4, dùng địa chỉ Session pooler từ Supabase.

Landing page phục vụ nội dung giới thiệu và phân phối APK. Mã nguồn của app, backend, landing page, hạ tầng và tài liệu nằm trong năm repo với các trách nhiệm ở [Repository Map](repository-map.md).

## Kiến trúc mobile

- `src/app/` chứa route và điều hướng Expo Router.
- `src/features/<feature>/` chứa giao diện, hook ViewModel và lớp truy cập API của tính năng. Tách file theo trách nhiệm khi tính năng cần.
- View nhận dữ liệu và hành động từ ViewModel. ViewModel phối hợp query, mutation và trạng thái hiển thị. API client gửi request và chuẩn hóa lỗi. OpenAPI là nguồn kiểu dữ liệu truyền qua HTTP.
- Dữ liệu server dùng query cache. Từ khóa theo từng tab và modal dùng state tại màn hình hoặc ViewModel. Khi app quay lại foreground hoặc kết nối phục hồi, tải lại dữ liệu cần thiết.
- Chat bản đầu dùng REST, tải định kỳ khi mở hội thoại và đồng bộ lại sau khi có mạng. Socket.IO được cân nhắc nếu pilot cho thấy độ trễ ảnh hưởng trải nghiệm.

Khi người dùng đổi từ khóa, ViewModel tải lại trang đầu cho tab hiện tại. Sau khi admin xử lý đề xuất, app làm mới danh mục, chi tiết bài tuyển, đơn và thông báo liên quan. Các màn hình chính cần thể hiện trạng thái đang tải, trống, lỗi và thử lại.

## Tiêu chí nghiệm thu

| Kịch bản | Kết quả mong đợi |
| --- | --- |
| Đăng bài tuyển đầu tiên | Một lần đăng thành công tạo đội, xác nhận trưởng đội và xuất bản bài tuyển. Hạn mức tính cả trưởng đội. |
| Tổng suất tuyển của đội | Đội có 3/4 người và một suất đang mở dùng hết hạn mức. Hai thao tác đăng hoặc sửa đồng thời vẫn giữ tổng suất trong giới hạn. |
| Nộp và duyệt đơn | Ứng viên gửi đơn với lời nhắn và CV tùy chọn. Trưởng đội thấy nội dung đã gửi, xét đơn, ứng viên thấy kết quả và mở được chat đội khi được duyệt. |
| Hai lượt duyệt tranh suất cuối | Chỉ một ứng viên được xác nhận. Đơn còn lại hiển thị kết quả nhất quán với số chỗ. |
| Hai đội cùng duyệt một ứng viên | Chỉ một đội xác nhận ứng viên trong cuộc thi đó. Đơn còn lại đóng đúng lý do. |
| Rút đơn, đổi quyền chia sẻ hoặc mất quyền xét đơn | Thao tác duyệt bị từ chối khi đơn đã rút. API dừng cấp link CV mới khi người xem mất quyền. |
| Tài khoản ngoài đội thử truy cập | Không xem được chi tiết đơn hoặc CV riêng tư ngoài quyền, cũng không đọc hay gửi tin trong chat đội. |
| Mất mạng sau khi gửi hoặc duyệt | App hiển thị trạng thái phù hợp và đồng bộ khi kết nối lại. Thử lại không tạo đơn hoặc thành viên trùng. |
| Đóng bài khi còn đơn đang chờ | Bài dừng nhận đơn, ứng viên thấy trạng thái đã đóng cùng lý do và các suất chưa lấp trở lại hạn mức tuyển của đội. |
| Rời đội hoặc bị loại | Quyền chat nhóm kết thúc và lịch sử được giữ. Thành viên bị loại nhận thông báo và có thể nộp đơn mới cho bài còn nhận đơn khi chưa có đội trong cuộc thi. Suất trống trở lại hạn mức mở bài của đội. |
| Home và Search | Home và Search mở cùng ID cuộc thi. Chi tiết chỉ liệt kê bài thuộc cuộc thi đó. Search dùng từ khóa, đổi tab theo thao tác người dùng và giữ ngữ cảnh khi quay lại từ link chính thức. |
| Đề xuất, ứng tuyển và xác minh | Bài tuyển lên Search ngay khi còn mở. Cuộc thi đang chờ chỉ xuất hiện kèm bài. Ứng viên nộp đơn được, trưởng đội xác nhận sau xác minh. Chỉnh tên hoặc URL giữ nguyên ID và được phản ánh trên toàn luồng. |
| Gộp trùng và từ chối | Tài khoản thường không gọi được API admin. Gộp không đổi ID bài và đơn. Từ chối hoặc đóng đội xung đột kết thúc đúng bài còn mở và đơn còn chờ, đồng thời giữ lịch sử. |

## CI/CD và kiểm chứng phát hành

| Mốc | Quy trình |
| --- | --- |
| Pull request | API kiểm tra contract, typecheck, test và build. Mobile kiểm tra lint và typecheck. Web kiểm tra lint, typecheck và build. Infra kiểm tra shell và Compose. |
| Merge API vào `main` | Sau khi CI đạt, build Docker image theo commit và push ECR. Dùng GitHub OIDC và AWS Systems Manager cho bước triển khai. EC2 pull image, áp dụng Prisma migrations, cập nhật container, rồi kiểm tra `/health`, `/ready` và `/api-docs` qua HTTPS. |
| Merge landing page | CI kiểm tra hai bản build React/Vite. Dùng `npm run deploy` để build chế độ phát hành Android và đưa `dist/` lên Cloudflare Workers Static Assets. Cập nhật link tải sau khi cài thử APK. |
| Phát hành APK | EAS Build dùng profile `release` và khóa ký phát hành. Bản 0.1.3 được build bằng EAS trên máy phát triển, sau đó cài đè lên 0.1.2 trên Android 13/API 33 và kiểm tra với API production. GitHub Release ghi phiên bản, commit và link tải. |
| Pilot | Có ít nhất 5 người ngoài nhóm dùng APK. Đối chiếu tỷ lệ hoàn thành tác vụ ứng tuyển với lỗi/crash hoặc request thất bại. Ghi nhận vấn đề, sửa và kiểm tra lại. |

Chuỗi triển khai quan trọng nhất là **đăng nhập → xem cuộc thi → ứng tuyển → duyệt vào đội → mở chat nhóm**. Kiểm tra quyền, lỗi mạng, trạng thái trống và retry trên luồng này trước khi mời tester.

## Trạng thái bàn giao

API NestJS trên EC2 phục vụ APK 0.1.3. CI kiểm tra Prisma migrations trên PostgreSQL mới, đối chiếu OpenAPI và chạy các ca nghiệp vụ qua HTTP. Trên Android 13, bản 0.1.3 cài đè được lên 0.1.2, giữ phiên và tải dữ liệu production. Nhóm dùng kịch bản pilot để ghi kết quả kiểm thử với người dùng và số liệu vận hành. [Bản phát hành Android](https://github.com/Multition/multition-mobile/releases/tag/v0.1.3) · [Kịch bản pilot](../development/assignment-3-pilot.md)

Landing page Assignment 3 chạy trên Cloudflare và cung cấp APK đã phát hành. Trang Vercel trình bày prototype Assignment 2. [Landing page Assignment 3](https://multition-web.trannhatbaoanhtnba.workers.dev/) · [Landing page Assignment 2](https://multition-web.vercel.app/)

Nhóm triển khai theo [phân công và mốc tích hợp](../development/assignment-3-handoff.md). Đối chiếu luồng với [API contract](https://github.com/Multition/multition-api/blob/main/openapi/MVP-CONTRACT.md) và [EERD](eerd_v0.drawio.xml) trước khi mở pull request.

Đối chiếu bản phát hành với đề Assignment 3 trên BK LMS. Báo cáo nêu phiên bản APK, phần đã hiện thực, minh chứng CI/CD, kiểm thử, pilot và kết quả giám sát. Landing page cập nhật link tải và hướng dẫn cài khi có APK đã kiểm chứng. Bộ nộp gồm poster PDF A0 cùng các liên kết yêu cầu. Khai báo sử dụng công cụ AI theo mục 5 của đề, gồm `AI_ASSISTANCE.md` trong các repo mã nguồn và tuyên bố trong báo cáo.
