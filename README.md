# 📄 Report-Template: Khung Báo Cáo LaTeX Đồ Án & Luận Văn (DUT)

[![Documentation CI](https://github.com/Khoa35734/Report-Template/actions/workflows/docs-ci.yml/badge.svg)](https://github.com/Khoa35734/Report-Template/actions/workflows/docs-ci.yml)
[![Docs - GitHub Pages](https://img.shields.io/badge/docs-GitHub_Pages-indigo)](https://khoa35734.github.io/Report-Template/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Release](https://img.shields.io/badge/release-v1.3.0-orange.svg)](CHANGELOG.md)

`Report-Template` là bộ khung tài liệu LaTeX mã nguồn mở được chuẩn hóa dành cho sinh viên Khoa Công nghệ Thông tin — Trường Đại học Bách khoa (Đại học Đà Nẵng), hỗ trợ sẵn tiếng Việt UTF-8, định dạng trang A4 chuẩn in một mặt (`trái 3cm, phải 2cm, trên 2cm, dưới 2.5cm`), tự động sinh mục lục, danh mục hình ảnh/bảng, danh mục từ viết tắt (`glossaries`) và trích dẫn tài liệu tham khảo (`biblatex` + `biber`).

## ⚡ QuickStart (Minimal Working Example - MWE)

```bash
# 1. Clone kho lưu trữ về máy cá nhân
git clone https://github.com/Khoa35734/Report-Template.git
cd Report-Template

# 2. Tùy biến trang bìa (titlepage.tex) và nội dung chương 1 (chapters/introduction.tex)
# Sau đó biên dịch đầy đủ theo chuỗi 5 bước chuẩn (LaTeX + Biber + Glossaries)
pdflatex main.tex
biber main
makeglossaries main
pdflatex main.tex
pdflatex main.tex
```

Kết quả đầu ra là tệp `main.pdf` hoàn chỉnh với đầy đủ bìa, bảng phân công, danh mục hình ảnh/bảng, từ viết tắt, mục lục và tài liệu tham khảo được đánh số thứ tự tự động.

## 📦 Cài đặt

Để biên dịch báo cáo PDF offline trên máy cá nhân và xem trước trang tài liệu hướng dẫn:

- **Trình biên dịch LaTeX:** Cài đặt [TeX Live](https://tug.org/texlive/acquire-netinstall.html) (khuyên dùng) hoặc [MiKTeX](https://miktex.org/download) trên Windows; [MacTeX](https://tug.org/mactex/) trên macOS; hoặc `sudo apt-get install texlive-full` trên Ubuntu/Linux.
- **Strawberry Perl (bắt buộc trên Windows):** Cài đặt [Strawberry Perl](https://strawberryperl.com/) để chạy lệnh `makeglossaries` sinh danh mục từ viết tắt.
- **Trình soạn thảo:** Khuyên dùng [Visual Studio Code](https://code.visualstudio.com/) kèm extension **LaTeX Workshop** hoặc [TeXstudio](https://github.com/texstudio-org/texstudio).
- **Xem trước tài liệu Docs-as-Code (tùy chọn):** Cài đặt Python 3.10+ và chạy lệnh sau để xem trang tài liệu cục bộ:

```bash
pip install mkdocs-material
mkdocs serve
```

## 📚 Tài liệu chi tiết

Trang tài liệu chính thức được xây dựng theo mô hình **Diátaxis Framework** và tự động xuất bản tại:

- **GitHub Pages:** [https://khoa35734.github.io/Report-Template/](https://khoa35734.github.io/Report-Template/)
- [Trang chủ tài liệu](docs/index.md) — Tổng quan kiến trúc 4 miền tài liệu
- [Tutorials — Bài học đầu tiên](docs/tutorials/first-report.md) — Hướng dẫn từng bước từ A-Z cho người mới bắt đầu
- [How-To Guides — Quản lý Trích dẫn & Từ viết tắt](docs/how-to/manage-citations-and-glossary.md) — Giải quyết các tác vụ thực tế khi viết báo cáo
- [Technical Reference — Đặc tả Cấu trúc & Macros](docs/reference/template-specification.md) — Tra cứu thông số trang, gói lệnh và chuẩn OpenAPI mẫu
- [Explanation — Kiến trúc LaTeX & Docs-as-Code](docs/explanation/architecture-and-docs-as-code.md) — Phân tích quyết định thiết kế kỹ thuật

## 🤝 Đóng góp

Mọi đóng góp nhằm hoàn thiện mẫu báo cáo và tài liệu đều được hoan nghênh. Vui lòng đọc kỹ:

- [CONTRIBUTING.md](CONTRIBUTING.md) — Quy trình thiết lập môi trường, chuẩn Conventional Commits và Checklist trước khi gửi Pull Request.
- [CHANGELOG.md](CHANGELOG.md) — Nhật ký thay đổi qua các phiên bản theo chuẩn Keep a Changelog.
- [SECURITY.md](SECURITY.md) — Chính sách bảo mật khi biên dịch LaTeX và quy trình báo cáo lỗ hổng.

## 📜 Giấy phép

Dự án được phát hành theo giấy phép [MIT License](LICENSE).
