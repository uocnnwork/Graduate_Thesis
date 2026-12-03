# Khóa luận DPGR

Nội dung đã được thay trực tiếp bằng đề tài mạng đa robot theo Wi-Fi Direct. Không giữ bản sao lưu đề tài cũ theo yêu cầu của tác giả.

## Cấu trúc

- `main.tex`: điểm vào, giữ nguyên preamble và thiết lập trang của bản ban đầu.
- `cover/Biangoai.tex`, `cover/Biatrong.tex`: hai trang bìa được giữ nguyên từng byte.
- `cover/tomtat.tex`: tóm tắt tiếng Việt và Abstract.
- `cover/vietat.tex`: chữ viết tắt và ký hiệu.
- `chapter/01_Introduction.tex`: vấn đề, mục tiêu, phạm vi.
- `chapter/02_Foundations.tex`: WFD, SD, mạng phân tán và nghiên cứu liên quan.
- `chapter/03_System_Model_and_DPGR_Reconfiguration.tex`: mô hình hệ thống và cơ chế tái cấu hình DPGR.
- `chapter/04_Evaluation_Methodology_and_Results.tex`: khảo sát thông lượng/kết nối/SD trên phần cứng, cấu hình và kết quả mô phỏng, thiết kế thực nghiệm năm TB4.
- `chapter/05_Conclusion.tex`: kết luận thiết kế và giới hạn.
- `cover/phuluc.tex`: đối chiếu mã và hợp đồng dữ liệu.
- `references.tex`: tài liệu tham khảo có URL/DOI.
- `source-manifest.json`: hash nguồn dự án đã đối chiếu.
- `preservation-manifest.json`: hash hai bìa, logo và preamble để kiểm tra bảo toàn định dạng.

## Phạm vi học thuật

Chương đánh giá đã có kết quả mô phỏng định lượng tạm thời và thiết kế thực nghiệm năm robot. Kết quả thực nghiệm robot chính thức sẽ được bổ sung sau khi hoàn tất phiên đo và kiểm toán dữ liệu.

Mô hình ns-3 dùng AdhocWifiMac với luật nhóm ở tầng ứng dụng; không phải ngăn xếp WFD/SD thực. Nhu cầu dữ liệu chỉ được phục vụ trong cùng nhóm. Phần cứng chỉ dùng SD GO–GO trực tiếp; relay nhiều chặng thuộc phạm vi mô phỏng. Xác minh trước tách là admission/điều kiện dự báo; xác minh kết nối là ACK ứng dụng sau gia nhập.

Các hệ số chấm điểm và mặc định thời gian được mô tả đúng theo mã tại thời điểm đối chiếu, chưa phải tham số đã hiệu chuẩn cho TB4. Một số giới hạn trong scheduler và cách chấm điểm được nêu rõ ở chương 3.

## Biên dịch

Điểm vào là `main.tex`, biên dịch bằng **pdfLaTeX** (`latexmk -pdf -outdir=build main.tex`). Preamble dùng gói VnTeX/T5 cho tiếng Việt; XeLaTeX không tương thích với cấu hình font này và làm mất dấu trong PDF. Không cần BibTeX vì tài liệu tham khảo dùng `thebibliography`. Thư mục `build/` chứa PDF và các file trung gian.

Hai trang bìa và toàn bộ preamble được giữ nguyên; không thay thông số khổ A4, lề trái 3 cm, phải 2 cm, trên 2,5 cm, dưới 3 cm hay thiết lập font/giãn dòng. Các hình của đề tài cũ và PDF cũ đã được loại khỏi cây nội dung, giữ logo của bìa. `Word_template.docx` được giữ như tài liệu mẫu định dạng, không nằm trong chuỗi biên dịch LaTeX.
