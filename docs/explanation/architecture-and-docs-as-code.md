# Kiến Trúc LaTeX Mô-đun & Triết Lý Docs-as-Code

Tài liệu **Explanation** này giải thích các quyết định thiết kế kỹ thuật cốt lõi đằng sau bộ khung **Report-Template**, lý do lựa chọn từng công cụ trong hệ sinh thái LaTeX hiện đại và cách thức kết hợp **Diátaxis Framework** với **Docs-as-Code** để bảo vệ chất lượng tài liệu lâu dài.

## 1. Tại sao tách kiến trúc LaTeX thành nhiều tệp mô-đun?

Thay vì dồn toàn bộ hàng nghìn dòng nội dung vào một tệp `main.tex` duy nhất, `Report-Template` chia cấu trúc thành các phần tách biệt rõ ràng:

- **Tách phần cấu hình (`packages.tex`, `main.tex`) khỏi nội dung (`chapters/*.tex`):** Người viết tập trung hoàn toàn vào nội dung học thuật trong `chapters/`, không vô tình làm hỏng lệnh khởi tạo `\makeglossaries` hoặc cấu hình lề trang `geometry`.
- **Tách tài nguyên nặng (`images/`, `tables/`):** Cho phép nhiều thành viên trong nhóm đồ án cùng chỉnh sửa các chương khác nhau hoặc cập nhật bảng biểu song song trên Git mà **giảm tối đa xung đột hợp nhất (Merge Conflict)**.
- **Dễ bảo trì và tái sử dụng:** Sinh viên chỉ cần thay đổi `titlepage.tex` và `chapters/*.tex` cho từng môn học (PBL3, PBL4, PBL5, PBL6, Đồ án tốt nghiệp) trong khi giữ nguyên toàn bộ bộ khung chuẩn Việt hóa.

## 2. Tại sao chọn `biblatex + biber` thay cho `bibtex` truyền thống?

Trong hệ sinh thái LaTeX, `bibtex` cổ điển được thiết kế từ thập niên 1980 với bộ mã ASCII 7-bit, thường xuyên gặp lỗi khi xử lý tên tác giả hoặc tiêu đề tiếng Việt có dấu UTF-8. Dự án lựa chọn `biblatex` kết hợp trình xử lý `biber` vì ba lý do kỹ thuật:

1. **Hỗ trợ gốc Unicode UTF-8:** `biber` đọc trực tiếp ký tự tiếng Việt có dấu từ `references.bib` mà không cần mã hóa ký tự thoát phức tạp.
2. **Kiểm soát thứ tự trích dẫn chính xác:** Cấu hình `style=numeric,sorting=none` đảm bảo tài liệu nào được `\cite{...}` trước trong báo cáo sẽ mang số `[1]`, giúp người đọc đối chiếu thuận tiện theo mạch trình bày.
3. **Khả năng mở rộng kiểu trích dẫn:** Dễ dàng chuyển đổi giữa chuẩn số học (`numeric`), chuẩn `ieee` hoặc tác giả-năm (`apa`) chỉ bằng cách sửa một tham số duy nhất tại dòng `\usepackage` trong `main.tex`.

## 3. Tại sao áp dụng Diátaxis Framework cho tài liệu dự án?

Một lỗi phổ biến của các dự án mã nguồn mở là viết một tệp `README.md` dài hàng nghìn dòng trộn lẫn cả hướng dẫn cài đặt, tham số kỹ thuật, lý thuyết thiết kế và giải đáp lỗi. Mô hình **Diátaxis** giải quyết vấn đề này bằng ma trận 2 chiều phân tách nhu cầu người đọc:

| Nhu cầu người dùng | Định hướng hành động (Practical) | Định hướng nhận thức (Theoretical) |
| :--- | :--- | :--- |
| **Đang học (Study)** | **Tutorials** (`tutorials/first-report.md`) — Cầm tay chỉ việc, tạo kết quả nhanh để xây dựng sự tự tin | **Explanation** (`explanation/architecture-and-docs-as-code.md`) — Giải thích bối cảnh, kiến trúc và sự đánh đổi |
| **Đang làm việc (Work)** | **How-To Guides** (`how-to/manage-citations-and-glossary.md`) — Chuỗi bước giải quyết một bài toán thực tế cụ thể | **Technical Reference** (`reference/template-specification.md`) — Bảng tra cứu khô khan, chính xác, đầy đủ |

Việc tách bạch 4 miền giúp người mới không bị choáng ngợp bởi bảng thông số phức tạp khi mới bắt đầu, đồng thời giúp người đã có kinh nghiệm tra cứu ngay tham số cần thiết trong vài giây.

## 4. Triết lý Docs-as-Code và ngăn chặn Tài liệu mục nát (Rotting Docs)

**Docs-as-Code** coi tài liệu kỹ thuật có vòng đời và kỷ luật kỹ nghệ ngang hàng với mã nguồn phần mềm:

1. **Lưu trữ cùng kho mã nguồn (Single Repository):** Tài liệu nằm trong `docs/`, `README.md`, `CHANGELOG.md` ngay cạnh tệp `.tex`, được quản lý phiên bản bằng Git.
2. **Đánh giá đồng cấp qua Pull Request (Code Review):** Mọi thay đổi cấu trúc template phải đi kèm cập nhật tài liệu, được kiểm soát qua `.github/pull_request_template.md`.
3. **Kiểm thử tự động hóa trên CI/CD (`.github/workflows/docs-ci.yml`):**
   - `markdownlint` đảm bảo 100% tài liệu sạch lỗi cú pháp Markdown.
   - `lychee` quét tự động toàn bộ liên kết nội bộ và liên kết ngoài để tiêu diệt lỗi 404.
   - `mkdocs gh-deploy` tự động biên dịch và xuất bản phiên bản mới nhất lên nhánh `gh-pages` mỗi khi Pull Request được hợp nhất vào `main`.
