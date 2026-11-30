# Quản Lý Trích Dẫn, Từ Viết Tắt, Hình Ảnh & Bảng Biểu

Tài liệu dạng **How-To Guide** này cung cấp các công thức thực hành trực tiếp nhằm giải quyết những tác vụ phổ biến nhất trong quá trình biên soạn báo cáo với `Report-Template`.

## Cách thêm tài liệu tham khảo mới với BibLaTeX & Biber

Mẫu sử dụng `biblatex` cấu hình `style=numeric,sorting=none`, nghĩa là các nguồn trích dẫn sẽ tự động đánh số `[1]`, `[2]` theo đúng thứ tự xuất hiện từ trên xuống dưới.

1. Mở tệp `references.bib` và bổ sung bản ghi BibTeX mới:

   ```bibtex
   @online{diataxis_framework,
       author = {Daniele Procida},
       title  = {Diátaxis: A systematic approach to technical documentation authoring},
       year   = {2024},
       url    = {https://diataxis.fr/}
   }
   ```

2. Gọi trích dẫn tại vị trí mong muốn trong các tệp chương (`chapters/*.tex`):

   ```latex
   Kiến trúc tài liệu áp dụng mô hình Diátaxis \cite{diataxis_framework}.
   ```

3. Chạy lại `biber main` sau đó chạy `pdflatex main.tex` hai lần để cập nhật mục *Tài liệu tham khảo*.

## Cách định nghĩa và gọi từ viết tắt (`glossaries`)

1. Mở tệp `chapters/acronyms.tex` (đã được nạp tại phần Preamble của `main.tex`).
2. Khai báo từ viết tắt mới theo cú pháp `\newacronym{<key>}{<viết_tắt>}{<tên_đầy_đủ>}`:

   ```latex
   \newacronym{oss}{OSS}{Open Source Software - Phần mềm Mã nguồn mở}
   \newacronym{oas}{OAS}{OpenAPI Specification}
   ```

3. Sử dụng `\gls{<key>}` trong văn bản chương:

   ```latex
   Quy trình phát triển \gls{oss} yêu cầu tài liệu chuẩn \gls{oas}.
   ```

- **Lần đầu tiên xuất hiện:** LaTeX tự động in *Open Source Software - Phần mềm Mã nguồn mở (OSS)*.
- **Từ lần thứ hai trở đi:** LaTeX rút gọn chỉ còn *OSS*.
- **Khắc phục lỗi không thấy Danh mục từ viết tắt trên Windows:** Kiểm tra biến môi trường `PATH` đã chứa `C:\Strawberry\perl\bin` và `C:\Strawberry\c\bin` chưa, sau đó khởi động lại Terminal hoặc VS Code trước khi chạy `makeglossaries main`.

## Cách chèn hình ảnh cố định vị trí (`images/`)

`main.tex` đã khai báo sẵn `\graphicspath{ {images/} }` và gói `float`.

1. Sao chép tệp hình ảnh (`.png`, `.jpg`) vào thư mục `images/`.
2. Chèn đoạn mã sau vào tệp chương `.tex`:

   ```latex
   \begin{figure}[H]
       \centering
       \includegraphics[width=0.85\textwidth]{ten_hinh_anh.png}
       \caption{Sơ đồ kiến trúc hệ thống Docs-as-Code}
       \label{fig:kien_truc_docs}
   \end{figure}
   ```

3. Tham chiếu trong đoạn văn bản bằng `Hình \ref{fig:kien_truc_docs}`. Lưu ý không cần ghi tiền tố `images/` trong `\includegraphics`.

## Cách chèn và căn chỉnh bảng biểu (`tables/`)

Đối với bảng dữ liệu dài hoặc có nhiều cột (tương tự `tables/phan_cong_nhiem_vu.tex`), tách riêng thành tệp `.tex` trong `tables/` và nhúng vào chương bằng `\input{tables/ten_bang.tex}`:

```latex
\begin{table}[H]
    \centering
    \caption{Kết quả kiểm thử hiệu năng biên dịch}
    \label{tab:hieu_nang}
    \vspace{0.2cm}
    \scalebox{0.95}{
        \begin{tabular}{|c|l|c|}
            \hline
            \textbf{STT} & \textbf{Công đoạn} & \textbf{Thời gian (s)} \\
            \hline
            1 & Markdown Linting & 4.2 \\
            \hline
            2 & Lychee Link Checker & 6.8 \\
            \hline
        \end{tabular}
    }
\end{table}
```

## Cách cấu hình VS Code LaTeX Workshop tự động chạy đủ 5 bước

Mở `settings.json` của VS Code và thêm công thức (`recipe`) sau để nhấn **Build LaTeX project** một lần là tự động chạy đủ `pdflatex` $\rightarrow$ `biber` $\rightarrow$ `makeglossaries` $\rightarrow$ `pdflatex`:

```json
{
  "latex-workshop.latex.tools": [
    { "name": "pdflatex", "command": "pdflatex", "args": ["-synctex=1", "-interaction=nonstopmode", "-file-line-error", "%DOC%"] },
    { "name": "biber", "command": "biber", "args": ["%DOCFILE%"] },
    { "name": "makeglossaries", "command": "makeglossaries", "args": ["%DOCFILE%"] }
  ],
  "latex-workshop.latex.recipes": [
    {
      "name": "pdflatex -> biber -> makeglossaries -> pdflatex*2",
      "tools": ["pdflatex", "biber", "makeglossaries", "pdflatex", "pdflatex"]
    }
  ]
}
```
