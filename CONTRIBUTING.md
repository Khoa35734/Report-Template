# Hướng Dẫn Đóng Góp (Contributing Guide)

Cảm ơn bạn đã quan tâm và đóng góp cho dự án **Report-Template**. Tài liệu này quy định quy trình thiết lập môi trường cục bộ, chuẩn đặt tên commit và các bước kiểm thử bắt buộc trước khi gửi Pull Request (PR).

## 1. Thiết lập môi trường cục bộ (Local Setup)

### 1.1. Công cụ LaTeX (Bắt buộc khi chỉnh sửa `.tex`)

1. Cài đặt **TeX Live** hoặc **MiKTeX**.
2. Trên Windows, cài đặt **Strawberry Perl** để hỗ trợ `makeglossaries`.
3. Kiểm tra nhanh qua Terminal:

```bash
pdflatex --version
biber --version
makeglossaries --version
```

### 1.2. Môi trường Python & MkDocs (Bắt buộc khi chỉnh sửa tài liệu `.md`)

Khởi tạo môi trường ảo (`virtualenv`) để tránh xung đột thư viện hệ thống:

```bash
# Tạo môi trường ảo
python -m venv .venv

# Kích hoạt trên Windows (PowerShell)
.\.venv\Scripts\Activate.ps1

# Hoặc kích hoạt trên Linux / macOS
source .venv/bin/activate

# Cài đặt MkDocs Material
pip install mkdocs-material
```

Chạy máy chủ tài liệu cục bộ để kiểm tra trực quan giao diện và các liên kết nội bộ:

```bash
mkdocs serve
```

Truy cập `http://127.0.0.1:8000` trên trình duyệt để xem trước.

## 2. Quy trình làm việc với Git & Conventional Commits

Dự án áp dụng **GitHub Flow** kết hợp chuẩn **Conventional Commits** cho mọi thông điệp commit và tiêu đề PR.

### 2.1. Tạo nhánh theo chức năng

- `feat/<ten-tinh-nang>`: Bổ sung gói LaTeX mới hoặc mẫu chương/bảng mới.
- `fix/<ten-loi>`: Sửa lỗi biên dịch, lỗi font chữ hoặc liên kết hỏng.
- `docs/<noi-dung>`: Cập nhật hoặc bổ sung tài liệu trong `README.md`, `docs/`.
- `ci/<noi-dung>`: Chỉnh sửa workflow GitHub Actions.

### 2.2. Định dạng Conventional Commits

Cú pháp bắt buộc:

```text
<type>(<scope>): <mô tả ngắn gọn bằng tiếng Việt hoặc tiếng Anh>
```

Các `<type>` được hỗ trợ chính thức:

- `feat`: Thêm tính năng hoặc thành phần tài liệu mới (ví dụ: `feat(tables): add evaluation metrics table template`).
- `fix`: Khắc phục lỗi biên dịch LaTeX, lỗi định dạng hoặc liên kết hỏng (ví dụ: `fix(tex): resolve glossary build order in main.tex`).
- `docs`: Thay đổi liên quan đến tài liệu hướng dẫn (ví dụ: `docs(diataxis): add tutorial for first-time users`).
- `style`: Định dạng lại mã nguồn, khoảng trắng không làm thay đổi logic.
- `ci`: Thay đổi cấu hình GitHub Actions hoặc công cụ lint.
- `chore`: Cập nhật cấu hình phụ trợ, `.gitignore`, giấy phép.

## 3. Kiểm thử trước khi gửi Pull Request (Definition of Done)

Trước khi mở Pull Request về nhánh `main`, tác giả **bắt buộc** phải hoàn thành tất cả các bước kiểm tra sau:

### 3.1. Kiểm thử biên dịch LaTeX (nếu có chỉnh sửa `.tex`)

```bash
pdflatex -interaction=nonstopmode main.tex
biber main
makeglossaries main
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```

### 3.2. Kiểm thử đóng gói tài liệu MkDocs chế độ nghiêm ngặt

```bash
mkdocs build --strict
```

### 3.3. Kiểm tra cú pháp Markdown và đồng bộ mã nguồn — tài liệu

- Mọi thay đổi về tên tệp, macro LaTeX hoặc quy trình biên dịch đều phải được cập nhật đồng bộ trong `README.md`, thư mục `docs/` và `CHANGELOG.md`.
- Không để sót liên kết 404 hoặc lỗi thụt lề/cú pháp Markdown vi phạm `.markdownlint.json`.
- Không commit thư mục `site/`, `.venv/` hoặc các tệp rác sinh ra trong quá trình thử nghiệm tạm thời ngoài cấu hình gốc.
