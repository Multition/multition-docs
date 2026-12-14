# Hướng dẫn đăng case study Multition lên Behance

- **Tiêu đề dự án (Project Title)** · Multition — Mobile UX/UI Case Study
- **Lĩnh vực (Creative Fields)** · UI/UX, Interaction Design
- **Thẻ (Tags)** · Mobile App, Student Competitions, Team Recruitment, Figma

Mở [case study công khai](https://www.behance.net/gallery/258713943/Multition-Mobile-UIUX-case-study) hoặc [bản xem trước HTML](index.html) để duyệt nội dung tiếng Anh, hình ảnh và liên kết prototype.

Case study giữ kết quả nghiên cứu và kiểm thử của Assignment 2. Ảnh và mô tả luồng hiện tại theo Figma và [bản bàn giao Assignment 3](../development/assignment-3-handoff.md).

## Tải ảnh lên Behance

Dùng [00-thumbnail.png](exports/00-thumbnail.png) làm ảnh bìa hiển thị trên Behance. Trong phần nội dung dự án, tải các ảnh PNG rộng 1400 px theo thứ tự sau.

1. [Ảnh mở đầu](exports/01-cover.png)
2. [Vấn đề và kết quả khảo sát](exports/02-research.png)
3. [Luồng tìm đội và ứng tuyển](exports/03-applicant.png)
4. [Luồng tuyển thành viên của trưởng đội](exports/04-recruiter.png)
5. [Đăng ký và hồ sơ thành viên](exports/05-supporting.png)
6. [Chat cá nhân và chat nhóm](exports/06-chat.png)
7. [Màu sắc, kiểu chữ và bố cục](exports/07-foundations.png)
8. [Thành phần giao diện và trạng thái](exports/08-components.png)
9. [Prototype và thông tin nhóm](exports/09-prototype.png)
10. [Khám phá cuộc thi và luồng xác minh](exports/10-iteration.png)

[Hướng dẫn định dạng ảnh của Behance](https://help.behance.net/hc/en-us/articles/204484614-Guide-Formatting-Images-For-Display-On-Behance)

## Thêm liên kết và nhúng prototype

Sau ảnh cuối, thêm một khối **Text** trong trình chỉnh sửa Behance. Dán tiêu đề và các nhãn tiếng Anh dưới đây, rồi gắn URL tương ứng vào từng nhãn.

**Explore the Multition prototype**

- [Apply to Nova](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41754-2&starting-point-node-id=41754%3A2)
- [Review Orbit’s applicant](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41755-3172&starting-point-node-id=41755%3A3172)
- [Sign in with Google and create a profile](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41755-487&starting-point-node-id=41755%3A487)
- [Explore direct and group chat](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41756-2426&starting-point-node-id=41756%3A2426)
- [Suggest a competition and post a role](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41755-2601&starting-point-node-id=41755%3A2601)
- [Verify a competition as an admin](https://www.figma.com/proto/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=42209-5874&starting-point-node-id=42209%3A5874)
- [View the Figma project](https://www.figma.com/design/ENZdffcHP6mCAMzyCR0hgQ/Multition-Figma-Prototype?node-id=41751-4)
- [Visit the Multition website](https://multition-web.vercel.app/)

Trong Figma, chọn **Present** và mở luồng ứng tuyển vào Nova. Chọn **Share prototype**, sau đó chọn **Get embed code**. Sao chép đoạn mã `<iframe>` và dán vào khối **Embed Media** trên Behance. Nếu muốn nhúng riêng luồng duyệt ứng viên của Orbit, thêm một khối **Embed Media** thứ hai. [Hướng dẫn lấy mã nhúng từ Figma](https://help.figma.com/hc/en-us/articles/360039827134-Embed-files-and-prototypes) · [Hướng dẫn nhúng trên Behance](https://help.behance.net/hc/en-us/articles/204484594-Guide-Embedding-Media)

**Nguồn hình ảnh cuộc thi trong prototype** · [Poster RMIT Hackathon](https://vgu.edu.vn/image/journal/article?img_id=12360580&t=1758619220198) · [Vietnam Young Lions 2026 của AIM Academy trên Brands Vietnam](https://www.brandsvietnam.com/congdong/topic/tat-tan-tat-nhung-dieu-can-biet-ve-vietnam-young-lions-2026)

## Kiểm tra trước khi nộp

1. Xem trước bài Behance trên máy tính và điện thoại. Kiểm tra thứ tự ảnh, các liên kết và thao tác trong prototype nhúng.
2. Mở file Figma và các link prototype trong trình duyệt chưa đăng nhập để kiểm tra quyền xem. Sau khi nhóm duyệt, đăng bài Behance và kiểm tra URL công khai.
3. Điền URL bài Behance vào trường `behance` trong `multition-web/src/site.ts`, triển khai lại landing page và kiểm tra liên kết trên trang.
4. Nộp ba liên kết công khai gồm bài Behance, file thiết kế Figma và landing page.
