# Changelog

Tất cả các thay đổi đáng chú ý của dự án **Report-Template** sẽ được ghi nhận đầy đủ tại tệp này.

Định dạng tuân thủ theo quy chuẩn [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) và đánh số phiên bản theo [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Dự kiến bổ sung script `Makefile` hỗ trợ biên dịch một lệnh cho Linux/macOS và PowerShell build script cho Windows.
- Dự kiến bổ sung mẫu sơ đồ khối kiến trúc vẽ bằng `tikz` trong thư mục `chapters/`.

## [1.3.0] - 2026-11-30

### Added

- Biên soạn bộ hồ sơ tài liệu cốt lõi chuẩn OSS: `README.md` (tuân thủ Quy tắc 3 phút & MWE), `CONTRIBUTING.md`, `CHANGELOG.md`, `SECURITY.md` và `LICENSE` (MIT).
- Tổ chức hệ thống tài liệu kỹ thuật theo 4 miền **Diátaxis Framework** trong thư mục `docs/` (`tutorials/`, `how-to/`, `reference/`, `explanation/`).
- Bổ sung đặc tả cấu trúc dự án và mô hình OpenAPI Specification 3.1.0 mẫu trong `docs/reference/template-specification.md`.
- Thiết lập cấu hình `mkdocs.yml` sử dụng giao diện **Material for MkDocs** (hỗ trợ Light/Dark mode, navigation tabs, search suggest và nút copy code).
- Thiết lập quy trình CI/CD Docs-as-Code tại `.github/workflows/docs-ci.yml` tự động chạy `markdownlint`, `lychee` link checker và deploy lên GitHub Pages (`gh-pages`).
- Bổ sung `.markdownlint.json`, `.gitignore` và mẫu `.github/pull_request_template.md` thực thi Definition of Done chống tài liệu mục nát (Rotting Docs).

### Changed

- Tái cấu trúc tài liệu hướng dẫn cài đặt và biên dịch từ `README.md` cũ sang hệ thống 4 miền Diátaxis để tối ưu trải nghiệm người đọc mới lẫn tra cứu kỹ thuật.

### Fixed

- Chuẩn hóa đường dẫn và mô tả quy trình chạy `pdflatex` → `biber` → `makeglossaries` nhằm tránh nhầm lẫn thứ tự biên dịch danh mục từ viết tắt.

## [1.2.0] - 2026-06-21

### Added

- Hoàn thiện tích hợp danh mục từ viết tắt tự động (`glossaries`) và khởi tạo dữ liệu mẫu trong `chapters/acronyms.tex`.
- Bổ sung bảng phân công nhiệm vụ chi tiết với `multirow` và `scalebox` tại `tables/phan_cong_nhiem_vu.tex`.

### Fixed

- Khắc phục lỗi thứ tự khởi tạo `\makeglossaries` và nạp `chapters/acronyms.tex` ở phần Preamble trong `main.tex` (FIX LỖI 1 & FIX LỖI 2).

## [1.1.0] - 2026-06-21

### Changed

- Tinh chỉnh bố cục trang bìa `titlepage.tex` với khung viền đôi TikZ và căn chỉnh logo Trường Đại học Bách khoa Đà Nẵng.
- Cập nhật danh mục các gói mở rộng gợi ý trong `packages.tex`.

### Deprecated

- Không khuyến khích sử dụng trực tiếp công cụ `bibtex` truyền thống; chuyển sang dùng `biblatex` kết hợp `biber` để hỗ trợ UTF-8 tiếng Việt đầy đủ.

## [1.0.0] - 2026-06-12

### Added

- Khởi tạo khung dự án LaTeX báo cáo đồ án/luận văn với cấu hình khổ A4 một mặt, Việt hóa tiêu đề tự động và các chương mẫu `chapters/introduction.tex` đến `chapters/chapter07.tex`.

### Removed

- Loại bỏ các cấu hình mặc định tiếng Anh của lớp tài liệu `report` thông qua các lệnh `\renewcommand` trong `main.tex`.

### Security

- Không bật tùy chọn nguy hiểm `--shell-escape` trong cấu hình biên dịch mặc định nhằm ngăn chặn thực thi lệnh hệ thống ngoài ý muốn từ gói LaTeX bên thứ ba.
