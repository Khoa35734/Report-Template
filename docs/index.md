# Trang Chủ Tài Liệu Report-Template

Chào mừng bạn đến với hệ thống tài liệu kỹ thuật chính thức của **Report-Template** — bộ khung báo cáo LaTeX chuẩn hóa dành cho sinh viên Khoa Công nghệ Thông tin, Trường Đại học Bách khoa (Đại học Đà Nẵng).

Toàn bộ tài liệu được tổ chức theo triết lý **Docs-as-Code** và khung phân loại **Diátaxis Framework** gồm 4 miền chuyên biệt giúp bạn tiếp cận đúng thông tin theo đúng nhu cầu thực tế.

## Kiến trúc 4 miền Diátaxis Framework

| Miền tài liệu | Định hướng | Mục tiêu phục vụ | Tài liệu tương ứng |
| :--- | :--- | :--- | :--- |
| **🎓 Tutorials** | Học tập (Learning-oriented) | Dẫn dắt người mới từng bước từ số 0 tạo thành công file PDF đầu tiên | [Bài học đầu tiên](tutorials/first-report.md) |
| **💡 How-To Guides** | Giải quyết tác vụ (Task-oriented) | Hướng dẫn xử lý các công việc cụ thể khi đang soạn báo cáo | [Quản lý Trích dẫn & Từ viết tắt](how-to/manage-citations-and-glossary.md) |
| **📖 Technical Reference** | Tra cứu thông số (Information-oriented) | Mô tả chính xác cấu trúc file, gói lệnh, macro và schema OpenAPI | [Đặc tả Cấu trúc & Macros](reference/template-specification.md) |
| **🧠 Explanation** | Hiểu sâu bản chất (Understanding-oriented) | Phân tích lý do lựa chọn thiết kế LaTeX mô-đun và quy trình CI/CD | [Kiến trúc LaTeX & Docs-as-Code](explanation/architecture-and-docs-as-code.md) |

## Đặc điểm kỹ thuật nổi bật của dự án

- **Chuẩn in một mặt khổ A4:** Lề trái `3cm`, phải `2cm`, trên `2cm`, dưới `2.5cm`, số trang căn lề phải phía dưới.
- **Việt hóa tự động hoàn toàn:** Tự động chuyển các tiêu đề hệ thống (`Chương`, `Mục lục`, `Danh mục hình ảnh`, `Danh mục bảng`, `Tài liệu tham khảo`, `Phụ lục`).
- **Trích dẫn & Từ viết tắt tự động:** Hỗ trợ `biblatex` kết hợp `biber` (đánh số thứ tự xuất hiện `[1]`, `[2]`) và `glossaries` (`makeglossaries`).
- **Tự động hóa kiểm thử tài liệu:** Tích hợp GitHub Actions (`markdownlint` + `lychee` + `mkdocs gh-deploy`) đảm bảo chất lượng 0 lỗi cú pháp và 0 liên kết hỏng.

## Điều hướng nhanh

- Bạn lần đầu sử dụng mẫu LaTeX này? Hãy bắt đầu tại [Bài học đầu tiên](tutorials/first-report.md).
- Bạn cần tra cứu thông số kỹ thuật hoặc gói thư viện? Xem ngay [Đặc tả Cấu trúc & Macros](reference/template-specification.md).
- Bạn muốn đóng góp cải tiến mẫu báo cáo? Đọc quy chuẩn tại [kho lưu trữ GitHub](https://github.com/Khoa35734/Report-Template).
