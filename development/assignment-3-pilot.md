# Pilot Assignment 3 của Multition

Quan sát học sinh hoặc sinh viên tự tìm đội, gửi đơn và tham gia chat đội trên APK đã phát hành. Mời ít nhất năm người ngoài nhóm. Mỗi người có một mã `P01`, `P02`, … và được dùng dữ liệu thử riêng. [Bảng ghi kết quả](assignment-3-pilot-results.csv)

## Chuẩn bị

- Tải bản Android `0.1.3` từ GitHub Release và dùng tài khoản Google riêng cho mỗi người thử. [Tải APK](https://github.com/Multition/multition-mobile/releases/download/v0.1.3/Multition-0.1.3-android.apk) · [Hướng dẫn cài](https://multition-web.trannhatbaoanhtnba.workers.dev/#download)
- Trong **Tìm kiếm → Cuộc thi**, tìm **Multition Campus Case Challenge (Pilot)** và chọn bài **Thành viên phân tích case** của **Multition Case Team · Pilot**. Bài tuyển mẫu mở năm suất lúc bắt đầu. Bảo Anh giữ vai trò trưởng đội để tiếp nhận và duyệt đơn.
- Kiểm tra link tải, cài APK trên Android 13, đăng nhập và gọi API HTTPS bằng mạng ngoài. Ghi version, versionCode, commit API và khoảng thời gian pilot.
- Nếu cần chạy lại hoặc cho người thử thao tác với vai trò trưởng đội, chuẩn bị dữ liệu riêng để tránh thay đổi kết quả của lượt trước.
- Dùng tài khoản và tệp CV thử. Xin phép riêng trước khi chụp ảnh, ghi âm hoặc quay màn hình. Lưu kết quả theo mã tham gia và loại bỏ dữ liệu cá nhân trước khi chia sẻ.
- Kiểm tra trước một event thử trên Sentry và một request ID trên API. Phân biệt khoảng thời gian pilot với lần tạo lỗi thử.

## Tác vụ

| Mã | Yêu cầu đưa cho người tham gia | Mốc hoàn thành quan sát được |
| --- | --- | --- |
| A | Bạn muốn thi cùng một đội cần đúng kỹ năng của bạn. Tìm một bài tuyển phù hợp rồi gửi đơn. | Chọn đúng cuộc thi và bài tuyển, gửi đơn và tìm được đơn đang chờ. |
| B | Bạn là trưởng đội và vừa nhận một đơn từ người phù hợp. Xem hồ sơ rồi xác nhận người này vào đội. | Mở đúng đơn, duyệt thành công và thấy đội hình cập nhật. |
| C | Đội đã nhận bạn. Tìm nơi trao đổi với cả đội và gửi một lời chào. | Mở đúng chat đội và phía còn lại thấy lời chào thử. |

Đọc mục tiêu và để người tham gia tự thao tác trước khi gợi ý. Ghi `tự hoàn thành`, `hoàn thành có hỗ trợ` hoặc `chưa hoàn thành` cho mỗi tác vụ. Ghi bước bị kẹt, hành vi quan sát được và phản hồi về mức hữu ích sau buổi thử. Với lỗi kỹ thuật, ghi request ID hoặc Sentry event ID nếu có.

## Chỉ số và cải tiến

| Chỉ số | Cách tính và nguồn |
| --- | --- |
| Tự hoàn thành ứng tuyển | Số người tự hoàn thành A chia số người đã bắt đầu A. Lấy từ bảng quan sát và kèm số tuyệt đối. |
| Request lỗi server | Số phản hồi `5xx` chia tổng request API có log trong cửa sổ pilot. Giữ riêng các request kiểm tra định kỳ và lỗi đã chủ động tạo. |
| Lỗi hoặc crash mobile | Số event liên quan trên Sentry, lọc theo môi trường, release và thời gian pilot. Đối chiếu request ID nếu có. |

Chọn một điểm cản trở có bằng chứng, mở issue kèm điều kiện tái hiện và đề xuất sửa. Sau khi sửa, chạy lại tác vụ liên quan và ghi APK, kết quả trước/sau và link thay đổi. Báo cáo mẫu số, phạm vi quan sát và giới hạn của nhóm thử nhỏ.
