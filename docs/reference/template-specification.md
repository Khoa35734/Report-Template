# Đặc Tả Cấu Trúc, Thông Số Kỹ Thuật & OpenAPI Reference

Tài liệu **Technical Reference** này cung cấp bảng tra cứu chính xác toàn bộ cấu trúc tệp tin, tham số bố cục trang, gói thư viện LaTeX đang sử dụng trong `Report-Template` và chuẩn đặc tả API tài liệu hóa tự động theo **OpenAPI Specification (OAS 3.1.0)**.

## 1. Cấu trúc thư mục chuẩn của kho lưu trữ

```text
Report-Template/
├── .github/
│   ├── pull_request_template.md        # Checklist Definition of Done chống Rotting Docs
│   └── workflows/
│       └── docs-ci.yml                 # GitHub Actions kiểm thử Markdown, Link 404 & Deploy
├── docs/                               # Hệ thống tài liệu Diátaxis (MkDocs source)
│   ├── index.md
│   ├── tutorials/first-report.md
│   ├── how-to/manage-citations-and-glossary.md
│   ├── reference/template-specification.md
│   └── explanation/architecture-and-docs-as-code.md
├── chapters/                           # Các chương nội dung LaTeX
│   ├── acronyms.tex                    # Khai báo danh mục từ viết tắt (\newacronym)
│   ├── introduction.tex                # Chương 1: Giới thiệu
│   ├── chapter02.tex .. chapter07.tex  # Chương 2 đến Chương 7
│   └── appendix.tex                    # Phụ lục
├── images/                             # Thư mục lưu hình ảnh minh họa (logo.jpg, ...)
├── tables/                             # Thư mục lưu bảng tách rời (phan_cong_nhiem_vu.tex)
├── main.tex                            # Tệp LaTeX gốc điều phối toàn bộ báo cáo
├── packages.tex                        # Khai báo các gói thư viện dùng chung
├── titlepage.tex                       # Mã TikZ & bố cục trang bìa
├── abstract.tex                        # Nội dung Tóm tắt
├── references.bib                      # Cơ sở dữ liệu tài liệu tham khảo (BibLaTeX)
├── mkdocs.yml                          # Cấu hình trang web tài liệu MkDocs Material
├── README.md                           # Hồ sơ tổng quan OSS (Quy tắc 3 phút & MWE)
├── CONTRIBUTING.md                     # Hướng dẫn đóng góp & Conventional Commits
├── CHANGELOG.md                        # Nhật ký phát hành theo Keep a Changelog
└── SECURITY.md                         # Chính sách bảo mật & quy trình báo cáo lỗ hổng
```

## 2. Thông số bố cục trang và Việt hóa (`main.tex`)

| Tham số cấu hình | Giá trị thực tế trong `main.tex` | Ý nghĩa kỹ thuật |
| :--- | :--- | :--- |
| Document class | `\documentclass[11pt]{report}` | Cỡ chữ chuẩn 11pt, cấu trúc phân cấp theo Chương (`\chapter`) |
| Khổ giấy (`geometry`) | `paperwidth=21cm, paperheight=29.7cm` | Kích thước giấy A4 tiêu chuẩn |
| Căn lề in một mặt | `left=3cm, right=2cm, top=2cm, bottom=2.5cm` | Lề trái 3cm chừa khoảng đóng gáy; tối ưu in 1 mặt |
| Header / Footer (`fancyhdr`) | `\fancyfoot[R]{\thepage}`, `\renewcommand{\headrulewidth}{0pt}` | Số trang đặt ở góc dưới bên phải, ẩn đường kẻ header |
| Giãn dòng (`setspace`) | `\doublespacing` (nội dung), `\singlespacing` (tài liệu tham khảo) | Phân tách rõ phần thân bài và danh mục tham khảo |
| Thư viện tham khảo | `\usepackage[style=numeric,sorting=none]{biblatex}` | Đánh số thứ tự xuất hiện `[1], [2]`, xử lý qua `biber` |
| Việt hóa nhãn mặc định | `\renewcommand{\chaptername}{Chương}` (và 7 nhãn khác) | Thay thế toàn bộ tiêu đề tiếng Anh sang tiếng Việt |

## 3. Danh mục các gói LaTeX cốt lõi (`packages.tex`)

| Tên gói (`\usepackage`) | Tùy chọn kích hoạt | Chức năng chính |
| :--- | :--- | :--- |
| `inputenc` | `utf8` | Cho phép nhập trực tiếp mã ký tự tiếng Việt Unicode |
| `fontenc` | `T5` | Bảng mã font T5 chuyên dụng hiển thị dấu tiếng Việt chính xác |
| `graphicx` | Mặc định | Nhúng hình ảnh đa định dạng từ `\graphicspath{ {images/} }` |
| `float` | Mặc định | Cung cấp tham số `[H]` khóa cứng vị trí hình và bảng |
| `tikz` + `calc` | `\usetikzlibrary{calc}` | Vẽ khung viền đôi trang bìa tính theo tọa độ góc trang |
| `multirow` & `array` | Mặc định | Gộp ô theo chiều dọc và căn chỉnh chiều rộng cột cố định `m{...}` |
| `glossaries` | `acronym, nonumberlist` | Khởi tạo từ điển viết tắt bằng `\makeglossaries` và in qua `\printglossary` |

## 4. Đặc tả API tự động hóa tài liệu chuẩn OpenAPI 3.1.0 (OAS)

Để minh họa chuẩn hóa tài liệu API tự động trong mô hình **Docs-as-Code** (nơi đặc tả YAML/JSON là nguồn chân lý duy nhất để sinh trang tra cứu tương tác như Swagger UI / Redoc), dưới đây là lược đồ OpenAPI 3.1.0 tham chiếu cho dịch vụ kiểm tra chất lượng và biên dịch báo cáo `Report-Template`:

```yaml
openapi: 3.1.0
info:
  title: Report-Template Build & Docs Verification API
  version: 1.3.0
  description: >
    API nội bộ chuẩn hóa cho phép kiểm thử cú pháp Markdown, xác minh liên kết tài liệu
    và kích hoạt tiến trình biên dịch PDF từ mã nguồn LaTeX của dự án Report-Template.
  license:
    name: MIT
    identifier: MIT

paths:
  /api/v1/builds/latex:
    post:
      summary: Biên dịch tệp main.tex thành tài liệu PDF
      operationId: compileLatexReport
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/LatexBuildRequest'
      responses:
        '200':
          description: Biên dịch thành công, trả về siêu dữ liệu bản PDF
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/LatexBuildResponse'
        '422':
          description: Lỗi cú pháp LaTeX hoặc thiếu tệp tham chiếu chéo (.bib/.tex)
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'

  /api/v1/docs/quality-check:
    post:
      summary: Chạy kiểm tra Markdownlint và Lychee Link Checker trên docs/
      operationId: verifyDocsQuality
      responses:
        '200':
          description: Toàn bộ tài liệu đạt chuẩn cú pháp và không có liên kết 404
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/DocsQualityReport'

components:
  schemas:
    LatexBuildRequest:
      type: object
      required:
        - entrypoint
        - enableShellEscape
      properties:
        entrypoint:
          type: string
          example: main.tex
        enableShellEscape:
          type: boolean
          default: false
          description: Phải đặt false theo chính sách SECURITY.md
    LatexBuildResponse:
      type: object
      properties:
        status:
          type: string
          enum: [success, failed]
        outputFile:
          type: string
          example: main.pdf
        pageCount:
          type: integer
          example: 24
    DocsQualityReport:
      type: object
      properties:
        markdownErrors:
          type: integer
          example: 0
        brokenLinks:
          type: integer
          example: 0
        mkdocsStrictPassed:
          type: boolean
          example: true
    ErrorResponse:
      type: object
      properties:
        success:
          type: boolean
          example: false
        message:
          type: string
          example: Missing glossary compilation step (makeglossaries main)
```
