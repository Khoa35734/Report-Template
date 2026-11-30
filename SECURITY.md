# Chính Sách Bảo Mật (Security Policy)

## 1. Các phiên bản được hỗ trợ (Supported Versions)

| Phiên bản | Trạng thái hỗ trợ | Ghi chú |
| :--- | :--- | :--- |
| `1.3.x` | Đang hỗ trợ | Phiên bản hiện hành tích hợp Docs-as-Code và CI/CD |
| `1.2.x` | Chỉ vá lỗi nghiêm trọng | Khuyên dùng nâng cấp lên `1.3.x` |
| `< 1.2.0` | Ngừng hỗ trợ | Không còn nhận bản vá lỗi biên dịch và bảo mật |

## 2. Quy trình báo cáo lỗ hổng bảo mật (Reporting a Vulnerability)

Nếu bạn phát hiện bất kỳ rủi ro bảo mật nào trong mẫu LaTeX, tệp cấu hình workflow GitHub Actions hoặc công cụ đóng gói tài liệu:

1. **Tuyệt đối không mở Issue công khai** đối với các lỗ hổng có khả năng khai thác thực thi mã từ xa hoặc lộ thông tin nhạy cảm.
2. Sử dụng tính năng **Private Vulnerability Reporting** trên tab **Security** của kho lưu trữ GitHub [Khoa35734/Report-Template](https://github.com/Khoa35734/Report-Template/security) hoặc liên hệ trực tiếp Maintainer qua GitHub profile.
3. Cung cấp tối thiểu các thông tin sau:
   - Đường dẫn tệp bị ảnh hưởng (ví dụ: `.github/workflows/docs-ci.yml` hoặc `packages.tex`).
   - Các bước tái hiện cụ thể và phiên bản công cụ (`pdflatex`, `mkdocs-material`, Python).
   - Đánh giá mức độ tác động và hướng khắc phục đề xuất (nếu có).
4. **Cam kết phản hồi (SLA):** Maintainer sẽ xác nhận tiếp nhận trong vòng **48 giờ** và công bố bản vá kèm ghi chú mục `Security` trong `CHANGELOG.md` sau khi xử lý hoàn tất.

## 3. Thực hành an toàn cho dự án LaTeX & CI/CD

### 3.1. An toàn khi biên dịch LaTeX cục bộ

- **Không kích hoạt `--shell-escape` (hoặc `-enable-write18`)** trừ khi bạn kiểm soát hoàn toàn nội dung của mọi tệp `.tex` và gói mở rộng. Cờ `--shell-escape` cho phép mã LaTeX thực thi trực tiếp lệnh shell hệ điều hành trong quá trình biên dịch PDF.
- Chỉ tải bản cài đặt **TeX Live**, **MiKTeX** và **Strawberry Perl** từ trang chủ chính thức của dự án.

### 3.2. An toàn chuỗi cung ứng trên GitHub Actions

- Tất cả các action bên thứ ba quan trọng trong `.github/workflows/docs-ci.yml` (như `actions/checkout`) được ghim cứng theo mã băm **Commit SHA** bất biến thay vì tham chiếu tag động có thể bị thay thế.
- Workflow áp dụng nguyên tắc đặc quyền tối thiểu (`Least Privilege`), phân tách rõ công việc kiểm thử `lint-and-check-links` và công việc triển khai `deploy-docs` chỉ chạy khi push vào nhánh `main`.
- Tuyệt đối không lưu trữ mật khẩu, khóa API cá nhân hoặc token cứng trong các tệp `.tex`, `.bib`, `mkdocs.yml` hay lịch sử Git.
