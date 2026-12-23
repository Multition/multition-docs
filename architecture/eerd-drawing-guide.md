# Multition · Hướng dẫn vẽ EERD trên draw.io

[Bản EERD Draw.io cập nhật](eerd_v0.drawio.xml) dùng cách ánh xạ 18 bảng của nhóm. Các mục bên dưới mô tả EERD khái niệm, với quy tắc ánh xạ PostgreSQL ở phần cuối.

## Đề tài và sản phẩm

**Đề tài** là ứng dụng mobile hỗ trợ học sinh và sinh viên tìm đồng đội cho các cuộc thi học thuật. Khi thông tin cuộc thi và bài tuyển nằm rải rác ở nhiều kênh, người tìm đội khó biết vị trí nào còn trống và người tuyển khó đối chiếu kỹ năng, mức cam kết và minh chứng năng lực của ứng viên.

**Multition** đưa quá trình đó về một ứng dụng. Người dùng xem cuộc thi, tạo hồ sơ, đăng bài tuyển theo vai trò hoặc ứng tuyển vào đội. Trưởng đội duyệt đơn để xác nhận thành viên. Chat 1–1, chat đội và thông báo hỗ trợ trao đổi trong quá trình tuyển. [Đặc tả nghiệp vụ Assignment 3](assignment-3.md)

**Luồng chính** · Xem cuộc thi → mở bài tuyển → ứng tuyển → trưởng đội duyệt → vào đội và chat nhóm.

## Chuẩn bị bản vẽ

Vẽ **một EERD Chen với 14 thực thể**. Đặt hồ sơ và CV phía trên, cuộc thi và ứng tuyển ở giữa, chat và thông báo phía dưới hoặc bên phải.

| Bước | Cụm | Thực thể mới | Tổng số thực thể |
| --- | --- | ---: | ---: |
| 1 | Hồ sơ và CV | 3 | 3 |
| 2 | Cuộc thi, đội và ứng tuyển | 5 | 8 |
| 3 | Yêu cầu chat, hội thoại và tin nhắn | 5 | 13 |
| 4 | Thông báo | 1 | 14 |

- Dùng **hình chữ nhật** cho thực thể, **ellipse** cho thuộc tính và **ellipse đôi** cho thuộc tính đa trị. Gạch chân thuộc tính định danh.
- Dùng **hình thoi** cho quan hệ. Trên hai đầu mỗi quan hệ, ghi `1` hoặc `N` theo các bảng bên dưới. `1:1` và `1:N` cho biết số lượng tối đa ở mỗi phía. Điều kiện bắt buộc hay tùy chọn được ghi bằng chữ cạnh hình thoi.
- Đặt ghi chú **Supabase Auth cấp `sub`** cạnh `UserProfile` và **R2 private lưu PDF theo `objectKey`** cạnh `CvDocument`.

Ví dụ `Team — 1 — ĐĂNG — N — RecruitmentPost`. Đặt `1` sát `Team` và `N` sát `RecruitmentPost`. Một đội có thể đăng nhiều bài, mỗi bài thuộc một đội.

## Bước 1 · Hồ sơ và CV

Đặt `UserProfile` phía trên hàng trung tâm. Đặt `ProfileEvidence` gần hồ sơ và `CvDocument` về phía vị trí sẽ đặt `Application`.

| # | Thực thể | Định danh | Thuộc tính |
| --- | --- | --- | --- |
| 1 | `UserProfile` | `userId` | `displayName`, `avatarUrl`, `school`, `bio`, `desiredRole`, `availabilityMode`, `minHoursPerWeek`, `maxHoursPerWeek`, `goal`, `updatedAt`, **`skills`**, **`interests`** |
| 2 | `ProfileEvidence` | `evidenceId` | `kind`, `label`, `description`, `url` |
| 3 | `CvDocument` | `cvId` | `objectKey`, `fileName`, `sizeBytes`, `uploadedAt`, `retiredAt` |

| Thực thể A | Cạnh A | Hình thoi | Cạnh B | Thực thể B |
| --- | --- | --- | --- | --- |
| `UserProfile` | `1` | `CÓ_MINH_CHỨNG` | `N` | `ProfileEvidence` |
| `UserProfile` | `1` | `SỞ_HỮU_CV` | `N` | `CvDocument` |

- Vẽ `skills` và `interests` bằng ellipse đôi. `userId` lấy từ `sub` đã xác thực. Hồ sơ được tạo khi hoàn tất onboarding.
- Mỗi minh chứng và mỗi CV thuộc đúng một hồ sơ. Hồ sơ có thể chưa có minh chứng hoặc CV. `ProfileEvidence.kind` gồm `GITHUB`, `PORTFOLIO`, `PROJECT`, `ACHIEVEMENT`.
- Mỗi hồ sơ có tối đa **một CV hiện hành**, nhận biết bằng `retiredAt IS NULL`. PDF tối đa 5.000.000 byte, metadata thuộc `CvDocument`. Nếu khai báo lịch rảnh, cung cấp hình thức, giờ tối thiểu và giờ tối đa trong khoảng 0–168 giờ mỗi tuần. Giờ tối thiểu phải nhỏ hơn hoặc bằng giờ tối đa.

## Bước 2 · Cuộc thi, đội và ứng tuyển

Đặt `Competition`, `Team`, `RecruitmentPost` và `Application` thành một hàng. Đặt `TeamMembership` dưới `Team`, gần `Application` để dễ nối đơn đã duyệt.

| # | Thực thể | Định danh | Thuộc tính |
| --- | --- | --- | --- |
| 4 | `Competition` | `competitionId` | `title`, `organizerName`, `category`, `description`, `coverImageUrl`, `locationLabel`, `mode`, `registrationDeadlineAt`, `officialUrl`, `minTeamSize`, `maxTeamSize`, `featured`, `verificationStatus`, `reviewReason`, `createdAt` |
| 5 | `Team` | `teamId` | `name`, `targetTeamSize`, `createdAt` |
| 6 | `TeamMembership` | `membershipId` | `role`, `joinedAt`, `endedAt` |
| 7 | `RecruitmentPost` | `postId` | `role`, `slotsTotal`, `description`, `commitmentMode`, `minHoursPerWeek`, `maxHoursPerWeek`, `goal`, `closesAt`, `status`, `createdAt`, `updatedAt`, **`requiredSkills`** |
| 8 | `Application` | `applicationId` | `message`, `status`, `closedReason`, `createdAt`, `resolvedAt` |

Vẽ `requiredSkills` bằng ellipse đôi. Quan hệ tham gia đội đi qua `TeamMembership` để lưu từng lượt tham gia. Quan hệ ứng tuyển đi qua `Application` để lưu lời nhắn, trạng thái và kết quả xét duyệt.

| Thực thể A | Cạnh A | Hình thoi | Cạnh B | Thực thể B |
| --- | --- | --- | --- | --- |
| `Competition` | `1` | `CÓ_ĐỘI` | `N` | `Team` |
| `Competition` (bản ghi đích) | `1` | `GỘP_VÀO` | `N` | `Competition` (đề xuất nguồn) |
| `Team` | `1` | `CÓ_LƯỢT_THAM_GIA` | `N` | `TeamMembership` |
| `UserProfile` | `1` | `THAM_GIA` | `N` | `TeamMembership` |
| `Team` | `1` | `ĐĂNG` | `N` | `RecruitmentPost` |
| `RecruitmentPost` | `1` | `NHẬN_ĐƠN` | `N` | `Application` |
| `UserProfile` | `1` | `NỘP` | `N` | `Application` |
| `CvDocument` | `1` | `ĐÍNH_KÈM_CV` | `N` | `Application` |
| `Application` | `1` | `XÁC_NHẬN_THÀNH_VIÊN` | `1` | `TeamMembership` |

**Ghi chú đặt cạnh các hình thoi**

1. **Đội và trưởng đội.** Bài đầu tiên tạo `Team`, membership `CAPTAIN`, bài tuyển và chat đội trong cùng giao dịch. Đội thuộc đúng một cuộc thi, có đúng một trưởng đội đang hiệu lực và có ít nhất một bài trong lịch sử. Cuộc thi có thể chưa có đội. `targetTeamSize` từ 2 trở lên và theo giới hạn công bố nếu có.
2. **Tư cách thành viên.** Mỗi membership thuộc một hồ sơ và một đội. Tư cách đang hiệu lực có `endedAt IS NULL`. Một người có tối đa một tư cách đang hiệu lực trong cùng cuộc thi. Khi ánh xạ PostgreSQL, dùng partial unique index theo `(userId, competitionId)` trên các membership đang hiệu lực và FK ghép về `Team` để bảo đảm đúng cuộc thi. [PostgreSQL về partial unique index](https://www.postgresql.org/docs/18/indexes-partial.html)
3. **Đơn và kết quả duyệt.** Bài có thể chưa có đơn. Mỗi đơn thuộc một ứng viên và một bài. Một cặp ứng viên và bài tuyển có thể có nhiều lượt trong lịch sử, với tối đa một đơn đang chờ. Đơn `ACCEPTED` tạo đúng một membership. Membership trưởng đội có nguồn từ thao tác tạo đội. Mỗi lần tái gia nhập dùng một `membershipId` mới.
4. **Số suất.** Hạn mức đăng thêm bằng quy mô mục tiêu trừ số thành viên hiện tại và trừ tổng suất chưa lấp trên các bài mở còn hạn. Mỗi bài tuyển một `role` với `slotsTotal` suất. Khi đã có đơn, vai trò và số suất được khóa. Các thao tác đăng, sửa số suất và duyệt kiểm tra hạn mức trong giao dịch ghi.
5. **CV theo từng đơn.** Ứng viên có quyền nộp đơn chưa đính kèm CV. CV được gắn vào đơn phải thuộc ứng viên. Trưởng đội được cấp link khi đơn còn `PENDING` và CV còn được chia sẻ. Thay hoặc gỡ CV làm phiên bản cũ hết hiệu lực chia sẻ.
6. **Xác minh.** Dùng ràng buộc duy nhất theo URL HTTPS chuẩn hóa trong hai trạng thái `PENDING_VERIFICATION` và `VERIFIED`. Xác minh cập nhật cùng bản ghi. Giao dịch xác nhận ứng viên yêu cầu `VERIFIED`. `reviewReason` dành cho đề xuất bị từ chối. Bài tuyển ghi `moderationClosedReason` khi đóng do admin.
7. **Gộp và từ chối.** Ánh xạ `GỘP_VÀO` thành FK tự tham chiếu `mergedIntoCompetitionId` chỉ có trên nguồn `MERGED`, trỏ tới đích `VERIFIED`. Cập nhật `Team.competitionId` và khóa ghép của membership cho đội được chuyển trong cùng giao dịch. Đội xung đột giữ bản ghi nguồn. Cập nhật lý do đóng bài, đơn và thông báo cùng giao dịch, giữ lịch sử và tư cách thành viên. Bài đã hết hạn xử lý theo quy tắc hết hạn.

| Thuộc tính | Giá trị |
| --- | --- |
| `category`, `interests` | `TECHNOLOGY`, `BUSINESS`, `DESIGN`, `MARKETING`, `FINANCE`, `ENVIRONMENT`, `OTHER` |
| `mode`, `availabilityMode`, `commitmentMode` | `ONLINE`, `IN_PERSON`, `HYBRID` |
| `TeamMembership.role` | `CAPTAIN`, `MEMBER` |
| `RecruitmentPost.status` | `OPEN`, `CLOSED`, `EXPIRED`, `FILLED` |
| `Competition.verificationStatus` | `PENDING_VERIFICATION`, `VERIFIED`, `REJECTED`, `MERGED` |
| `RecruitmentPost.moderationClosedReason` | `COMPETITION_REJECTED`, `COMPETITION_MERGE_CONFLICT` hoặc trống. |
| `Application.status` | `PENDING`, `ACCEPTED`, `REJECTED`, `WITHDRAWN`, `CLOSED` |
| `Application.closedReason` | `POST_CLOSED`, `POST_EXPIRED`, `POST_FILLED`, `ALREADY_IN_TEAM`, `COMPETITION_REJECTED`, `COMPETITION_MERGE_CONFLICT`. Chỉ có giá trị khi đơn `CLOSED`. |

`registrationDeadlineAt` là hạn đăng ký chính thức. `closesAt` là hạn nhận đơn trên Multition. Khi bài mở hết hạn, đơn đang chờ chuyển `CLOSED` với lý do `POST_EXPIRED` và `resolvedAt = closesAt`.

**Kiểm tra khi vẽ** · Đội Nova có 3/4 thành viên và đang mở một suất. Duyệt An giúp Nova đủ 4 người, bài sang `FILLED` và các đơn còn chờ của bài đóng với `POST_FILLED`. Các đơn đang chờ khác của An trong cùng cuộc thi đóng với `ALREADY_IN_TEAM`. Khi An rời đội, điền `endedAt`. Đơn của An vẫn `ACCEPTED`, bài cũ vẫn `FILLED` và đội có hạn mức đăng thêm một suất.

## Bước 3 · Yêu cầu chat, hội thoại và tin nhắn

Đặt `Conversation` cạnh `Message`. Đặt `TeamConversation` về phía `Team` và `DirectConversation` về phía `ChatRequest`.

| # | Thực thể | Định danh | Thuộc tính |
| --- | --- | --- | --- |
| 9 | `ChatRequest` | `requestId` | `openingText`, `decision`, `createdAt`, `decidedAt` |
| 10 | `Conversation` | `conversationId` | `kind`, `createdAt` |
| 11 | `TeamConversation` | Kế thừa `conversationId` | Liên kết đội qua hình thoi `CÓ_CHAT_ĐỘI` |
| 12 | `DirectConversation` | Kế thừa `conversationId` | Liên kết yêu cầu đã được chấp nhận qua hình thoi `MỞ_CHAT_TRỰC_TIẾP` |
| 13 | `Message` | `messageId` | `text`, `createdAt` |

| Thực thể A | Cạnh A | Hình thoi | Cạnh B | Thực thể B |
| --- | --- | --- | --- | --- |
| `UserProfile` | `1` | `GỬI_YÊU_CẦU` | `N` | `ChatRequest` |
| `UserProfile` | `1` | `NHẬN_YÊU_CẦU` | `N` | `ChatRequest` |
| `RecruitmentPost` | `1` | `CUNG_CẤP_NGỮ_CẢNH` | `N` | `ChatRequest` |
| `Team` | `1` | `CÓ_CHAT_ĐỘI` | `1` | `TeamConversation` |
| `ChatRequest` | `1` | `MỞ_CHAT_TRỰC_TIẾP` | `1` | `DirectConversation` |
| `Conversation` | `1` | `CHỨA_TIN_NHẮN` | `N` | `Message` |
| `UserProfile` | `1` | `GỬI_TIN_NHẮN` | `N` | `Message` |

**Thêm hai nhánh IS-A.** Vẽ đường đôi từ `Conversation` tới vòng tròn `d`, rồi nối tới hai subtype. Đây là chuyên biệt hóa toàn phần và rời nhau. Mỗi hội thoại thuộc đúng một subtype theo `kind = TEAM` hoặc `DIRECT`.

- Một yêu cầu trò chuyện có một người gửi, một người nhận khác người gửi và có thể kèm bài tuyển làm ngữ cảnh.
- Một yêu cầu đang chờ có `decision = NULL`. `ACCEPT` tạo một hội thoại trực tiếp và đưa lời mở đầu vào lịch sử đúng một lần. `IGNORE` và `BLOCK` cùng trả `CLOSED` qua API. `decidedAt` dùng để tính 24 giờ chờ gửi lại sau `IGNORE`.
- Xét A gửi B và B gửi A theo cùng một cặp hồ sơ. Mỗi cặp có tối đa một yêu cầu đang chờ hoặc một hội thoại đã được chấp nhận. `BLOCK` chặn yêu cầu mới ở cả hai chiều.
- Mỗi đội có đúng một chat đội. Đội hình đang hiệu lực cấp quyền đọc và gửi tin. Mỗi tin thuộc một hội thoại và một người gửi. Tin cũ được giữ khi người gửi rời đội.

## Bước 4 · Thông báo

Đặt `Notification` gần `Application`, `ChatRequest` và `Message`.

| # | Thực thể | Định danh | Thuộc tính |
| --- | --- | --- | --- |
| 14 | `Notification` | `notificationId` | `type`, `createdAt`, `readAt` |

| Thực thể A | Cạnh A | Hình thoi | Cạnh B | Thực thể B |
| --- | --- | --- | --- | --- |
| `UserProfile` | `1` | `NHẬN_THÔNG_BÁO` | `N` | `Notification` |
| `UserProfile` | `1` | `THỰC_HIỆN_HÀNH_ĐỘNG` | `N` | `Notification` |
| `Application` | `1` | `THÔNG_BÁO_VỀ_ĐƠN` | `N` | `Notification` |
| `ChatRequest` | `1` | `THÔNG_BÁO_VỀ_YÊU_CẦU_CHAT` | `N` | `Notification` |
| `Message` | `1` | `THÔNG_BÁO_TIN_NHẮN` | `N` | `Notification` |
| `RecruitmentPost` | `1` | `THÔNG_BÁO_VỀ_BÀI_TUYỂN` | `N` | `Notification` |

Mỗi thông báo có đúng một người nhận. Thông báo hệ thống có thể bỏ trống tác nhân. Ghi cạnh các đường nguồn rằng **mỗi thông báo chọn đúng một nguồn phù hợp với `type`**. `readAt` rỗng biểu thị chưa đọc.

| Nguồn | `type` | Đích khi mở thông báo |
| --- | --- | --- |
| `Application` | `APPLICATION_SUBMITTED`, `APPLICATION_ACCEPTED`, `APPLICATION_REJECTED`, `APPLICATION_WITHDRAWN`, `APPLICATION_CLOSED` | Đơn ứng tuyển |
| `ChatRequest` | `CHAT_REQUEST_RECEIVED` | Yêu cầu trò chuyện |
| `ChatRequest` | `CHAT_REQUEST_ACCEPTED` | Hội thoại trực tiếp được tạo từ yêu cầu |
| `Message` | `MESSAGE_RECEIVED` | Hội thoại chứa tin nhắn |
| `RecruitmentPost` | `COMPETITION_VERIFIED`, `COMPETITION_REJECTED`, `COMPETITION_MERGED` | Bài tuyển gần nhất của đội tại thời điểm xử lý |

Chống tạo thông báo trùng theo **người nhận + loại sự kiện + bản ghi nguồn**. Hai tin nhắn khác nhau trong cùng hội thoại là hai sự kiện riêng.

## Đối chiếu với 18 bảng của thiết kế cơ sở dữ liệu

- 14 thực thể trên được ánh xạ thành 14 bảng. Hai subtype của hội thoại dùng `conversationId` làm PK và FK.
- Ba ellipse đôi được ánh xạ thành `ProfileSkill(userId, skillName)`, `ProfileInterest(userId, category)` và `RecruitmentPostSkill(postId, skillName)`.
- Bảng kỹ thuật thứ 18 là `IdempotencyRecord` với khóa ghép `(userId, method, requestPath, key)` và các cột `requestHash`, `resultKind`, `resultId`, `expiresAt`. Có thể ghi chú bảng này ở lề bản vẽ khi cần liên hệ với cơ chế retry của API.

## Rà bản vẽ

- [ ] Đếm 14 hình chữ nhật và ba ellipse đôi `skills`, `interests`, `requiredSkills`.
- [ ] Đặt đúng `1` hoặc `N` ở từng đầu của 24 hình thoi. Ghi điều kiện tham gia bằng chữ tại các quan hệ cần thiết.
- [ ] Cuộc thi có trạng thái xác minh và quan hệ tự tham chiếu cho bản ghi được gộp. Thông báo xác minh trỏ tới bài tuyển.
- [ ] Ghi điều kiện `endedAt IS NULL`, quy tắc một đội mỗi cuộc thi và quy tắc đơn `ACCEPTED` sinh một membership.
- [ ] Ghi điều kiện CV thuộc người nộp đơn và quyền cấp link khi đơn còn chờ.
- [ ] `Conversation` có vòng `d`, đường đôi và đúng hai nhánh subtype.
- [ ] `ChatRequest` có hai quan hệ gửi và nhận. `Notification` phân biệt người nhận với tác nhân và có quy tắc chọn đúng một nguồn.

Đối chiếu quy tắc nghiệp vụ ở [đặc tả Assignment 3](assignment-3.md) và API contract trong `multition-api/openapi/MVP-CONTRACT.md`.
