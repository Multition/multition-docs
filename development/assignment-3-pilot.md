# Đánh giá sau phát hành của Multition

## Đợt đánh giá APK 0.1.2

Bản cập nhật *Báo cáo phản hồi và đánh giá sản phẩm từ người dùng* ghi nhận chín sinh viên từ bốn trường, gồm một sinh viên năm hai, bảy sinh viên năm ba và một sinh viên năm tư. Nhóm đã xác nhận bảy người trong mẫu ban đầu ở ngoài nhóm phát triển. Hai người bổ sung chưa có ghi nhận về quan hệ với nhóm trong hồ sơ. Người tham gia dùng APK 0.1.2 trên thiết bị cá nhân và phản hồi từ xa qua Messenger hoặc Zalo.

### Đối tượng và thiết bị

| Mã | Năm học | Trường | Thiết bị | Hệ điều hành |
| --- | ---: | --- | --- | --- |
| P01 | 3 | Đại học Kinh tế TP.HCM | Xiaomi Redmi Note 14 | Android 16 |
| P02 | 3 | Trường ĐH Bách khoa, ĐHQG TP.HCM | Xiaomi Redmi Note 10 Pro 5G | Android 13 |
| P03 | 3 | Trường ĐH CNTT và Truyền thông Việt – Hàn, ĐH Đà Nẵng | Xiaomi Redmi 13 | Android 14 |
| P04 | 2 | Trường ĐH Bách khoa, ĐHQG TP.HCM | OPPO Reno11 5G | Android 16 |
| P05 | 4 | Trường ĐH Bách khoa, ĐHQG TP.HCM | Xiaomi Redmi Note 14 | Android 16 |
| P06 | 3 | Trường ĐH Bách khoa, ĐHQG TP.HCM | Xiaomi Redmi K70E | Android 16 |
| P07 | 3 | Trường ĐH Công nghệ Thông tin, ĐHQG TP.HCM | Samsung Galaxy S20 FE | Android 13 |
| P08 | 3 | Trường ĐH Bách khoa, ĐHQG TP.HCM | Google Pixel 6a | Android 16 |
| P09 | 3 | Trường ĐH Bách khoa, ĐHQG TP.HCM | OPPO Find X9s | Android 17 |

### Quy trình và câu hỏi

Nhóm gửi APK, để người tham gia tự trải nghiệm, thu nhận phản hồi, hỏi lại khi cần, lưu minh chứng và mã hóa nhận xét theo chủ đề. Dữ liệu là tự báo cáo, không có quan sát trực tiếp hoặc kịch bản tác vụ chuẩn hóa.

1. Người dùng có nhận ra mục đích của ứng dụng khi chưa được hướng dẫn?
2. Sau khi hiểu mục đích, họ dự đoán ứng dụng có những chức năng chính nào?
3. Luồng nào khó hiểu, khó thao tác hoặc gây khó chịu?
4. Giao diện có dễ dùng và dễ đọc?

Nhóm hỏi thêm về ứng tuyển, đăng bài tuyển và đề xuất cải tiến.

### Kết quả

- 9/9 nhận diện được mục đích, 9/9 dự đoán được ít nhất một chức năng MVP và 9/9 tự báo đã thử ứng tuyển và đăng tuyển.
- Hồ sơ ghi 24 ý kiến tích cực. Giao diện được mô tả là rõ ràng, dễ nhìn, nhưng còn đơn giản và thiếu điểm nhấn.
- Có bốn vấn đề và mười đề xuất. Số người báo từng vấn đề có thể trùng nhau.

Mốc **18–24/12/2026** theo mục 1.2 của hồ sơ đánh giá. Mục 3 ghi đến 23/12. Mẫu số 9 và tần suất từng vấn đề lấy từ bảng người tham gia và các bảng chi tiết ở mục 4.1–4.2. Chưa có thời điểm trả lời riêng để phân bổ kết quả theo ngày.

[Bảng kết quả tổng hợp](assignment-3-pilot-results.csv) · [Chương 8 trong báo cáo chính thức](../reports/Cyberware_report.pdf) · [Bản release 0.1.2](https://github.com/Multition/multition-mobile/releases/tag/v0.1.2) · [Issue kiểm thử APK](https://github.com/Multition/multition-mobile/issues/4)

## Phát hiện và việc cần theo dõi

[GitHub Issue #33](https://github.com/Multition/multition-mobile/issues/33) theo dõi B01, B03 và B04 với điều kiện kiểm chứng cho từng ca. Kết quả chạy lại B02 nằm trong Chương 8 của báo cáo.

| Mã | Phát hiện | Người báo | Ưu tiên | Kiểm chứng hoặc bước tiếp theo |
| --- | --- | --- | --- | --- |
| B01 | Back hệ thống lặp và không thoát theo kỳ vọng. | 2/9 | Cao | APK 0.1.3 trên máy ảo Android 13 đã về launcher ở lần Back thứ hai sau chuỗi Trang chủ → Tìm kiếm → Trang chủ. Cần chạy lại cử chỉ hệ thống trên thiết bị của người báo. |
| B02 | Quay lại từ chi tiết đội nhảy về Trang chủ. Mở lại Tìm kiếm thấy chi tiết cũ. | 2/9 | Cao | APK 0.1.3 trên Android 13 quay về đúng danh sách đội trong Tìm kiếm và giữ từ khóa `Multition`. [Thay đổi điều hướng](https://github.com/Multition/multition-mobile/commit/0cbe28ed2e9271e77ec8e45da69916d12713603d) |
| B03 | Chọn được hạn nhận đơn muộn hơn hạn đăng ký cuộc thi. | 1/9 | Cao | Cần chạy lại khi tạo và sửa bài. Đề xuất kiểm tra ở form và API khi cuộc thi có hạn đăng ký. |
| B04 | Trang chủ hiển thị tất cả lĩnh vực sau khi người dùng chọn mối quan tâm. | 1/9 | Trung bình | Cần kiểm chứng việc lưu, khôi phục lựa chọn và áp dụng ở Trang chủ, kể cả khi mở lại app. |

### Đề xuất từ người dùng

| Mã | Nhu cầu | Hướng xử lý |
| --- | --- | --- |
| F01 | Mở rộng lĩnh vực cuộc thi. | Bổ sung dữ liệu và đối chiếu danh mục với bộ lọc. |
| F02 | Chế độ sáng/tối. | Rà độ tương phản và độ dễ đọc ở cả hai chế độ. |
| F03 | Biên tập CV trực tiếp trong app. | Phân biệt nhu cầu biên tập tài liệu với cập nhật hồ sơ. |
| F04 | Xem hồ sơ, thành tích và thông tin uy tín. | Xác định thông tin nên hiển thị từ bài tuyển, đơn hoặc đội hình và người được phép xem. |
| F05 | Màu nền và thẩm mỹ. | Cải thiện nhận diện đồng thời duy trì độ dễ đọc. |
| F06 | Gợi ý khi tìm kiếm. | Xem từ khóa và các trường hợp không có kết quả trước khi thiết kế gợi ý. |
| F07 | Về đầu trang nhanh. | Thử chạm lại tab hoặc nút về đầu với danh sách dài. |
| F08 | Lưu nháp lời nhắn ứng tuyển và chỉnh sửa hồ sơ. | Thử lưu nháp hoặc xác nhận trước khi rời màn hình có thay đổi. |
| F09 | Giới hạn quy mô đội và số giờ mỗi tuần. | Kiểm chứng nhu cầu và tác động trước khi đặt quy tắc. |
| F10 | Có chỗ thêm CV ngay khi ứng tuyển. | Thử lối mở màn tải CV từ đơn, giữ dữ liệu đã nhập và cho phép gửi đơn khi thiếu CV. |

Rà soát các trường trong thiết lập hồ sơ lần đầu là đề xuất bổ sung của nhóm. APK 0.1.3 cho phép tải CV trong mục Cá nhân và chia sẻ CV tùy chọn theo từng đơn. F10 đề nghị đưa lối tải CV đến gần bước gửi đơn hơn.

## Minh chứng vận hành sau phát hành

Cửa sổ tổng hợp từ 15:00:00 ngày 24/12 đến 00:16:04 ngày 25/12/2026 ICT, giao với ngày cuối của đợt đánh giá. Số liệu vận hành tổng hợp theo nguồn và chưa ghép với từng người tham gia.

| Nguồn | Kết quả | Phạm vi |
| --- | --- | --- |
| Supabase Auth | 14 tài khoản, cả 14 liên kết Google. 13 có thời điểm đăng nhập, 12 có hồ sơ app. | Mỗi tài khoản đếm một lần. Loại tài khoản đã xóa và ẩn danh. Có thể gồm tài khoản của nhóm và tài khoản kiểm thử. |
| Supabase Auth trong cửa sổ | 4 tài khoản được tạo, 6 có thời điểm đăng nhập gần nhất trong khoảng này. | Bảng audit Postgres trống ở lần kiểm tra. Số 6 đếm tài khoản theo thời điểm gần nhất, chưa đo tổng số lần đăng nhập. |
| Pino trên EC2 | 1.406 phản hồi API, gồm 1.402 mã 2xx và 4 mã 4xx. Không có 5xx trong mẫu. Trung vị 642 ms, p95 1.354 ms. | Request hoàn tất dưới /v1/ còn lưu trong container revision c70cdb0. Loại 16 lượt health, readiness và Swagger. Thời gian đo tại API. |
| Pino của thao tác ghi | 5 phản hồi 201 khi nộp đơn, 3 khi đăng tuyển và 3 khi gửi tin. | Đếm phản hồi theo route và mã HTTP. Có thể gồm hoạt động kiểm thử. |
| Sentry pilot | Hai nhóm với ba sự kiện trong bộ lọc 24 giờ khi kiểm tra rạng sáng 25/12. Ví dụ MULTITION-MOBILE-4, sự kiện de2cc675 lúc 22:42:37 ngày 24/12. Android 14, APK 0.1.3 build 4, current-user, status=network, handled=yes. | Số đếm theo dashboard và phạm vi lọc. Ca ngắt mạng kiểm soát ở MULTITION-MOBILE-6 được ghi riêng. |

Ảnh trong [báo cáo](../reports/Cyberware_report.pdf) được cắt từ màn hình Supabase SQL Editor, Sentry và đầu ra AWS Systems Manager. Ảnh Pino lưu lần đọc mẫu ban đầu gồm 589 phản hồi lúc 21:21 ngày 24/12. Bảng trên dùng lần đọc mở rộng.

Mẫu mở rộng tương đương khoảng 0,042 phản hồi API nghiệp vụ mỗi giây trong 9 giờ 16 phút 4 giây. Ba route đọc nhiều nhất là số hội thoại chưa đọc (351 phản hồi 200), danh sách cuộc thi (285) và danh sách bài tuyển (181). Xem giả định tải đỉnh, polling và tiêu chí kiểm thử trong [kiến trúc sau pilot](../architecture/assignment-3-architecture-post-pilot.md#lưu-lượng-pilot-và-kịch-bản-kiểm-thử).

## Kịch bản kiểm chứng lại trên APK 0.1.3

### Chuẩn bị

- Tải bản Android `0.1.3` từ GitHub Release và dùng tài khoản Google riêng cho mỗi người thử. [Tải APK](https://github.com/Multition/multition-mobile/releases/download/v0.1.3/Multition-0.1.3-android.apk) · [Hướng dẫn cài](https://multition-web.trannhatbaoanhtnba.workers.dev/#download)
- Trong **Tìm kiếm → Cuộc thi**, tìm **Multition Campus Case Challenge (Pilot)** và chọn bài **Thành viên phân tích case** của **Multition Case Team · Pilot**. Bài tuyển mẫu mở năm suất lúc bắt đầu. Bảo Anh giữ vai trò trưởng đội để tiếp nhận và duyệt đơn.
- Kiểm tra link tải, cài APK trên Android 13, đăng nhập và gọi API HTTPS bằng mạng ngoài. Ghi version, versionCode, commit API và khoảng thời gian pilot.
- Nếu cần chạy lại hoặc cho người thử thao tác với vai trò trưởng đội, chuẩn bị dữ liệu riêng để tránh thay đổi kết quả của lượt trước.
- Dùng tài khoản và tệp CV thử. Xin phép riêng trước khi chụp ảnh, ghi âm hoặc quay màn hình. Lưu kết quả theo mã tham gia và loại bỏ dữ liệu cá nhân trước khi chia sẻ.
- Kiểm tra trước một event thử trên Sentry và một request ID trên API. Phân biệt khoảng thời gian pilot với lần tạo lỗi thử.

### Tác vụ

| Mã | Yêu cầu đưa cho người tham gia | Mốc hoàn thành quan sát được |
| --- | --- | --- |
| A | Bạn muốn thi cùng một đội cần đúng kỹ năng của bạn. Tìm một bài tuyển phù hợp rồi gửi đơn. | Chọn đúng cuộc thi và bài tuyển, gửi đơn và tìm được đơn đang chờ. |
| B | Bạn là trưởng đội và vừa nhận một đơn từ người phù hợp. Xem hồ sơ rồi xác nhận người này vào đội. | Mở đúng đơn, duyệt thành công và thấy đội hình cập nhật. |
| C | Đội đã nhận bạn. Tìm nơi trao đổi với cả đội và gửi một lời chào. | Mở đúng chat đội và phía còn lại thấy lời chào thử. |

Đọc mục tiêu và để người tham gia tự thao tác trước khi gợi ý. Ghi `tự hoàn thành`, `hoàn thành có hỗ trợ` hoặc `chưa hoàn thành` cho mỗi tác vụ. Ghi bước bị kẹt, hành vi quan sát được và phản hồi về mức hữu ích sau buổi thử. Với lỗi kỹ thuật, ghi request ID hoặc Sentry event ID nếu có.

### Chỉ số và cải tiến

| Chỉ số | Cách tính và nguồn |
| --- | --- |
| Tự hoàn thành ứng tuyển | Số người tự hoàn thành A chia số người đã bắt đầu A. Lấy từ bảng quan sát và kèm số tuyệt đối. |
| Request lỗi server | Số phản hồi `5xx` chia tổng request API có log trong cửa sổ pilot. Giữ riêng các request kiểm tra định kỳ và lỗi đã chủ động tạo. |
| Lỗi hoặc crash mobile | Số event liên quan trên Sentry, lọc theo môi trường, release và thời gian pilot. Đối chiếu request ID nếu có. |

Chọn một điểm cản trở có bằng chứng, mở issue kèm điều kiện tái hiện và đề xuất sửa. Sau khi sửa, chạy lại tác vụ liên quan và ghi APK, kết quả trước/sau và link thay đổi. Báo cáo mẫu số, phạm vi quan sát và giới hạn của nhóm thử nhỏ.

## Kế hoạch kiểm chứng giá trị trong kỳ tuyển thật

A2 từ Assignment 1 đặt câu hỏi liệu thông tin kỹ năng, lịch và mục tiêu có khiến hai bên sẵn sàng liên hệ khi chưa quen. A4 đặt câu hỏi liệu cùng một cuộc thi có đủ đội đang tuyển và ứng viên có nhu cầu vào đúng thời điểm. Kịch bản với dữ liệu mẫu phía trên kiểm tra thao tác trên app. Phép thử dưới đây cần người có nhu cầu thật và bài tuyển thật.

1. Chọn một cuộc thi đang mở. Mời cả người tìm đội lẫn trưởng đội có vị trí còn thiếu. Ghi kỳ thi, vị trí, hạn và điều kiện tham gia.
2. Hỏi về lần tìm đội gần đây trước khi giới thiệu ứng dụng. Sau đó giao mục tiêu cho người thử và quan sát việc chọn bài, gửi đơn, nhận phản hồi và xác nhận vào đội. Ghi riêng trường hợp tự hoàn thành và cần hỗ trợ.
3. Lấy số người tìm thấy bài phù hợp trên số người tìm đội đủ điều kiện, số người gửi đơn trên số người tìm thấy bài phù hợp, số đơn được phản hồi trên số đơn thật và số suất lấp trước hạn trên số suất tuyển thật. Ghi số tuyệt đối, thời điểm và bối cảnh.
4. Khi thiếu bài phù hợp, xem lại nguồn bài tuyển trước khi đánh giá hồ sơ. Khi có bài phù hợp nhưng người dùng nhiều lần dừng vì cùng một trường thông tin hoặc bước tương tác, sửa bước đó rồi thử lại. Nếu họ vẫn chỉ nhận người quen dù có đủ thông tin, thử giới thiệu qua câu lạc bộ.

Có thể thử riêng đóng góp của một trường thông tin bằng các thẻ bài tuyển minh họa. Giữ nguyên cuộc thi, vai trò và hạn, thay đổi một yếu tố như lịch dự kiến rồi đảo thứ tự trình bày. Ghi người dùng chọn hay bỏ qua và vì sao. Đợt thử thật tiếp theo dùng các yếu tố này để quan sát hành vi gửi đơn và phản hồi.

Chỉ lưu mã người thử và dữ liệu tối thiểu cần để phân tích. Dùng số liệu của nhóm chat làm đối chiếu khi có bối cảnh tương đương. Kết quả hiện có của APK 0.1.2 chưa đủ để so sánh tỷ lệ chốt đội trước hạn.
