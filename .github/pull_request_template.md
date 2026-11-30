# Mô tả thay đổi (Summary)

Mô tả ngắn gọn nội dung thay đổi và lý do thực hiện Pull Request này:

- Loại thay đổi: `[ ] feat` | `[ ] fix` | `[ ] docs` | `[ ] ci` | `[ ] style`

## Danh sách kiểm tra hoàn thành (Definition of Done)

- [ ] Tôi đã chạy kiểm thử biên dịch LaTeX (`pdflatex -> biber -> makeglossaries -> pdflatex -> pdflatex`) nếu có sửa tệp `.tex`.
- [ ] Tôi đã chạy `mkdocs build --strict` cục bộ và không có lỗi/cảnh báo nào.
- [ ] Mọi thay đổi về macro, tham số, cấu trúc thư mục hoặc yêu cầu môi trường đã được cập nhật đồng bộ trong `README.md` và `docs/`.
- [ ] Tôi đã cập nhật mục `[Unreleased]` trong `CHANGELOG.md` theo chuẩn Keep a Changelog.
- [ ] Các đoạn mã ví dụ (MWE) đã được kiểm chứng chạy đúng thực tế, không gây ra tài liệu mục nát (Rotting Docs).
