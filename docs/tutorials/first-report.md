# Bài Học Đầu Tiên: Tạo Báo Cáo LaTeX Hoàn Chỉnh Trong 10 Phút

Hướng dẫn này dẫn dắt bạn từng bước từ con số 0: tải mã nguồn `Report-Template`, chỉnh sửa thông tin sinh viên trên trang bìa, thêm nội dung đầu tiên ở Chương 1 và biên dịch thành công tệp `main.pdf` trên máy tính cá nhân.

## Yêu cầu chuẩn bị

Trước khi bắt đầu, hãy đảm bảo máy tính của bạn đã cài đặt:

- Git CLI và Visual Studio Code (khuyên dùng kèm extension **LaTeX Workshop**).
- Trình biên dịch **TeX Live** hoặc **MiKTeX**.
- **Strawberry Perl** (bắt buộc trên Windows để chạy `makeglossaries`).

## Bước 1: Clone kho lưu trữ về máy

Mở Terminal (hoặc PowerShell) và chạy lệnh sau để tải bộ khung báo cáo về thư mục làm việc:

```bash
git clone https://github.com/Khoa35734/Report-Template.git
cd Report-Template
```

## Bước 2: Cá nhân hóa trang bìa (`titlepage.tex`)

Mở tệp `titlepage.tex` trong trình soạn thảo. Tìm các dòng khai báo tên đề tài, giảng viên hướng dẫn và danh sách sinh viên thực hiện, sau đó thay bằng thông tin của nhóm bạn:

```latex
\begin{center}
    \textbf{\fontsize{20pt}{0pt}\selectfont Đề tài: Hệ thống Quản lý Giải đấu Thể thao Điện tử\\}
\end{center}

\begin{center}
    \begin{tabular}{l l}
        \fontsize{14pt}{0pt}\selectfont Giảng viên hướng dẫn: & \fontsize{14pt}{0pt}\selectfont TS. Nguyễn Văn A\\[0.3cm]
        \fontsize{14pt}{0pt}\selectfont Sinh viên thực hiện:  & \fontsize{14pt}{0pt}\selectfont PHẠM MINH KHOA - 23T-DT2 \\
    \end{tabular}
\end{center}
```

Lưu tệp `titlepage.tex` lại.

## Bước 3: Viết nội dung đầu tiên trong Chương 1

Mở tệp `chapters/introduction.tex` và thay thế nội dung mẫu bằng đoạn văn bản có sử dụng trích dẫn `\cite{...}` và từ viết tắt `\gls{...}`:

```latex
\section{Mục đích}
Báo cáo này trình bày quy trình thiết kế hệ thống tài liệu kỹ thuật tự động
theo nghiên cứu nền tảng \cite{latexcompanion}.

Hệ thống giao tiếp dữ liệu thông qua \gls{api} theo kiến trúc \gls{rest}.

\section{Phạm vi}
Phạm vi thử nghiệm áp dụng cho môn học Quản trị và Phát triển Phần mềm Mã Nguồn Mở.
```

## Bước 4: Biên dịch theo chuỗi 5 bước chuẩn

Để `biblatex` (tài liệu tham khảo) và `glossaries` (danh mục từ viết tắt) hiển thị đầy đủ số trang và liên kết chéo, hãy thực thi đúng tuần tự 5 lệnh sau tại thư mục gốc `Report-Template`:

```bash
pdflatex main.tex
biber main
makeglossaries main
pdflatex main.tex
pdflatex main.tex
```

Giải thích ý nghĩa từng lượt chạy:

- Lượt 1 (`pdflatex`): Tạo tệp phụ trợ `.aux`, `.bcf` và `.glo`.
- Lượt 2 (`biber`): Đọc tệp `.bcf` và trích xuất dữ liệu từ `references.bib`.
- Lượt 3 (`makeglossaries`): Xử lý bảng thuật ngữ từ `.glo` để tạo danh mục từ viết tắt.
- Lượt 4 (`pdflatex`): Nhúng danh mục tài liệu tham khảo và từ viết tắt vào bản PDF.
- Lượt 5 (`pdflatex`): Cập nhật chính xác toàn bộ số trang, mục lục và tham chiếu chéo.

## Bước 5: Kiểm tra kết quả

Mở tệp `main.pdf` vừa được sinh ra tại thư mục gốc. Bạn sẽ thấy:

1. Trang bìa có khung viền đôi TikZ và logo Đại học Bách khoa.
2. Phần đầu đánh số La Mã (`i`, `ii`, ...) chứa *Lời mở đầu*, *Phân công nhiệm vụ*, *Danh mục hình ảnh*, *Danh mục bảng*, *Danh mục các từ viết tắt* và *Mục lục*.
3. Chương 1 bắt đầu đánh số Ả Rập (`1`, `2`, ...) kèm trích dẫn `[1]` và từ viết tắt `Application Programming Interface (API)` được mở rộng tự động ở lần xuất hiện đầu tiên.

## Bước tiếp theo

Sau khi đã làm quen với quy trình tạo báo cáo cơ bản, bạn có thể tham khảo hướng dẫn tác vụ nâng cao tại [Quản lý Trích dẫn & Từ viết tắt](../how-to/manage-citations-and-glossary.md).
