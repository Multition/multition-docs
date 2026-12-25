# Khai báo đóng góp AI của Multition

Hồ sơ Assignment 3 của nhóm Cyberware, đối chiếu với bản v1 của tài liệu *Multition AI Contribution*. Số thứ tự của 13 hạng mục khớp với mục 9.3 trong [báo cáo chính thức](reports/Cyberware_report.pdf). L0 là sinh viên tự thực hiện, L1 là AI hỗ trợ, L2 là AI tạo một phần với đóng góp đáng kể của sinh viên. Các tệp theo repo ghi phạm vi triển khai và minh chứng kỹ thuật.

## 1. Kiến trúc hệ thống và nghiệp vụ

- **Phụ trách** — Trần Nhật Bảo Anh, Nguyễn Quốc Trung, Trương Hữu Quốc, Trần Nguyễn Kim Hoàng.
- **Công cụ và mức** — Codex — L1.
- **Đóng góp của AI** — Gợi ý kiến trúc và đề xuất chỉnh sửa một số luồng hoạt động.
- **Sinh viên thực hiện và xác minh** — Nhóm thảo luận và đưa ra quyết định chốt các công nghệ và kiến trúc, các tính năng, luồng hoạt động cần thiết đối với MVP và khả năng mở rộng.

## 2. API contracts

- **Phụ trách** — Trần Nhật Bảo Anh.
- **Công cụ và mức** — Codex — L2.
- **Đóng góp của AI** — Tạo bộ khung backend và soạn một phần API contracts.
- **Sinh viên thực hiện và xác minh** — Bảo Anh phụ trách API contracts và tích hợp giữa backend và mobile. Nhóm đối chiếu API contracts với nghiệp vụ, kiểm tra phản hồi API và xác nhận kiểu dữ liệu giữa hai ứng dụng khớp nhau.

## 3. Cơ sở dữ liệu và dữ liệu mẫu

- **Phụ trách** — Trương Hữu Quốc.
- **Công cụ và mức** — Claude Code (Opus) — L2.
- **Đóng góp của AI** — Soạn phần lớn bản nháp schema, ràng buộc, dữ liệu mẫu, tài liệu và kiểm thử cơ sở dữ liệu.
- **Sinh viên thực hiện và xác minh** — Quốc xác định phạm vi từ mô hình dữ liệu và yêu cầu nghiệp vụ, dựng môi trường, rà soát các ràng buộc và quyết định cách tổ chức dữ liệu mẫu. Quốc kiểm tra việc khởi tạo cơ sở dữ liệu từ đầu, nạp lại dữ liệu và xử lý giao dịch đồng thời.

## 4. Đăng nhập và quản lý phiên

- **Phụ trách** — Trần Nhật Bảo Anh.
- **Công cụ và mức** — Codex — L1.
- **Đóng góp của AI** — Hỗ trợ một phần hiện thực xác thực, phân quyền, đăng nhập Google và lưu phiên trên mobile.
- **Sinh viên thực hiện và xác minh** — Bảo Anh phụ trách cấu hình môi trường xác thực và tích hợp phiên đăng nhập với ứng dụng. Nhóm kiểm tra đăng nhập, đăng xuất, làm mới phiên và giữ phiên khi nâng cấp APK.

## 5. Khám phá và tra cứu cuộc thi

- **Phụ trách** — Trần Nguyễn Kim Hoàng, Nguyễn Quốc Trung, Trần Nhật Bảo Anh.
- **Công cụ và mức** — OpenCode (OpenAI), Codex — L2.
- **Đóng góp của AI** — Hiện thực một phần API tra cứu và soạn phần lớn kiểm thử; hỗ trợ đối chiếu giao diện với thiết kế và tích hợp luồng tìm kiếm.
- **Sinh viên thực hiện và xác minh** — Hoàng chọn giải pháp, hoàn thiện API, kiểm thử các trường hợp người dùng chưa có hồ sơ và trường hợp truy cập thành công. Trung phát triển màn hình khám phá và tìm kiếm; Bảo Anh tích hợp với API. Nhóm kiểm tra dữ liệu cuộc thi trên bản Android phát hành.

## 6. Đăng tuyển, ứng tuyển và quản lý đội

- **Phụ trách** — Trần Nguyễn Kim Hoàng, Nguyễn Quốc Trung, Trần Nhật Bảo Anh.
- **Công cụ và mức** — OpenCode (OpenAI), Codex — L2.
- **Đóng góp của AI** — Soạn các phần xử lý bài tuyển, xét đơn và thành viên; hỗ trợ biểu mẫu, điều hướng và kiểm tra quyền, gửi lại yêu cầu và tranh suất cuối.
- **Sinh viên thực hiện và xác minh** — Hoàng chốt quy tắc nghiệp vụ, cung cấp mã mẫu, thử đăng bài bằng phiên đăng nhập thật và yêu cầu chỉnh cấu trúc phần xét đơn sau khi rà soát. Trung phát triển các luồng mobile; Bảo Anh tích hợp vào ứng dụng. Nhóm kiểm tra giao dịch trên cơ sở dữ liệu và chạy thử các tình huống chính trên mobile với dữ liệu mẫu.

## 7. Quản trị cuộc thi

- **Phụ trách** — Trần Nguyễn Kim Hoàng, Nguyễn Quốc Trung, Trần Nhật Bảo Anh.
- **Công cụ và mức** — OpenCode (OpenAI), Codex — L2.
- **Đóng góp của AI** — Soạn các phần API xét duyệt và gộp cuộc thi; hỗ trợ tích hợp phân quyền và kiểm thử mobile.
- **Sinh viên thực hiện và xác minh** — Hoàng xác định phạm vi và quy tắc xử lý. Trung hiện thực màn quản trị; Bảo Anh phụ trách tích hợp. Nhóm kiểm tra thủ công các thao tác xác minh, chỉnh sửa, từ chối và kiểm tra tình huống gộp cuộc thi trên dữ liệu thử.

## 8. Chat và thông báo

- **Phụ trách** — Trương Hữu Quốc, Nguyễn Quốc Trung, Trần Nhật Bảo Anh.
- **Công cụ và mức** — Claude Code (Opus), Codex — L2.
- **Đóng góp của AI** — Soạn các phần backend chat và thông báo cùng kiểm thử; hỗ trợ tích hợp mobile, đồng bộ tin nhắn và xử lý gửi lại.
- **Sinh viên thực hiện và xác minh** — Quốc rà soát thiết kế backend, đọc lại mã, chạy lại kiểm thử và trực tiếp thử API thông báo. Trung phát triển luồng chat và thông báo trên mobile; Bảo Anh phụ trách tích hợp. Nhóm kiểm tra gửi lại tin nhắn, mở thông báo và thu hồi quyền chat khi rời đội.

## 9. Hồ sơ và CV riêng tư

- **Phụ trách** — Trần Nguyễn Kim Hoàng, Nguyễn Quốc Trung, Trần Nhật Bảo Anh.
- **Công cụ và mức** — OpenCode (OpenAI), Codex — L2.
- **Đóng góp của AI** — Soạn các phần API hồ sơ, lưu trữ và chia sẻ CV; hỗ trợ tích hợp mobile, sửa lỗi tải PDF và soạn hướng dẫn kiểm tra kho lưu trữ.
- **Sinh viên thực hiện và xác minh** — Hoàng thiết kế cách lưu tệp, xử lý lỗi khi ghi dữ liệu và thu hồi quyền chia sẻ. Trung hiện thực màn hồ sơ và CV; Bảo Anh phụ trách tích hợp và cấu hình kho lưu trữ. Nhóm kiểm tra quyền chia sẻ và thử tải lên, tải xuống, xóa PDF tổng hợp trên môi trường thật.

## 10. Hạ tầng, phát hành và giám sát

- **Phụ trách** — Trần Nhật Bảo Anh.
- **Công cụ và mức** — Codex — L1.
- **Đóng góp của AI** — Soạn cấu hình ban đầu cho môi trường phát triển, triển khai API, phát hành Android và giám sát lỗi; hỗ trợ viết hướng dẫn vận hành và quay lui.
- **Sinh viên thực hiện và xác minh** — Bảo Anh chọn môi trường triển khai, phụ trách rà soát cấu hình và tổ chức phát hành. Nhóm xác nhận API đã triển khai thành công và kiểm tra nâng cấp APK trên Android 13, giữ phiên đăng nhập và tải dữ liệu từ API thực tế.

## 11. Trang giới thiệu và hướng dẫn cài đặt

- **Phụ trách** — Trần Nhật Bảo Anh.
- **Công cụ và mức** — Codex — L1.
- **Đóng góp của AI** — Hỗ trợ xây bố cục, soạn nội dung song ngữ, cập nhật ảnh minh họa, hướng dẫn cài đặt và liên kết tải APK.
- **Sinh viên thực hiện và xác minh** — Bảo Anh phụ trách nội dung, chốt hướng phát hành và đưa trang lên môi trường công khai. Nhóm kiểm tra bản dựng, truy cập trang đã triển khai và đối chiếu bản APK tải từ trang với bản đã thử cài.

## 12. Kịch bản dùng thử và phân tích phản hồi

- **Phụ trách** — Nguyễn Quốc Trung, Trần Nhật Bảo Anh.
- **Công cụ và mức** — Không dùng AI — L0.
- **Đóng góp của AI** — Không có.
- **Sinh viên thực hiện và xác minh** — Trung phụ trách tổ chức dùng thử. Bảo Anh phối hợp chuẩn bị bản phát hành và giám sát. Nhóm chuẩn bị kịch bản, biểu mẫu và tổng hợp phản hồi ban đầu. [Hồ sơ đánh giá APK 0.1.2](development/assignment-3-pilot.md)

## 13. Tài liệu dự án, poster và báo cáo cuối kỳ

- **Phụ trách** — Trần Nhật Bảo Anh (điều phối).
- **Công cụ và mức** — Codex, Claude Code (Opus) — L1.
- **Đóng góp của AI** — Hỗ trợ soạn API contracts, tài liệu cơ sở dữ liệu, hướng dẫn triển khai và nội dung trang giới thiệu. Hỗ trợ kiểm tra các lỗi ngữ nghĩa.
- **Sinh viên thực hiện và xác minh** — Quốc đối chiếu tài liệu cơ sở dữ liệu với mô hình của nhóm. Bảo Anh phụ trách tổng hợp tài liệu, poster, báo cáo và điều phối. Trung, Quốc, Hoàng đảm nhiệm rà soát mã nguồn, các phần việc còn tồn đọng và hỗ trợ hoàn thiện báo cáo. Nhóm đã công bố poster và kiểm tra khả năng tải công khai.

## Biên tập hồ sơ nộp Assignment 3

Codex (L2) hỗ trợ Bảo Anh đối chiếu kết quả pilot, khai báo AI, mã nguồn và minh chứng vận hành. Codex cũng hỗ trợ biên tập theo tài liệu môn học, phân tích giả định, soạn kế hoạch kiểm chứng tiếp, đưa bảng đối tượng và thiết bị từ hồ sơ pilot vào báo cáo, đồng bộ tài liệu và rà bản PDF. Công việc này sử dụng hồ sơ gốc do nhóm thực hiện và cung cấp. Bảo Anh điều phối bản nộp và nhóm chịu trách nhiệm về nội dung.

[Mobile](https://github.com/Multition/multition-mobile/blob/main/AI_ASSISTANCE.md) · [Backend](https://github.com/Multition/multition-api/blob/main/AI_ASSISTANCE.md) · [Landing page](https://github.com/Multition/multition-web/blob/main/AI_ASSISTANCE.md) · [Hạ tầng](https://github.com/Multition/multition-infra/blob/main/AI_ASSISTANCE.md)
