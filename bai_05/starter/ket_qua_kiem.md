# Phiếu kết quả kiểm

Họ tên: Lương Thanh Thư

Lớp: CNTT2

Trình duyệt và phiên bản (chrome://version hoặc edge://version): Google Chrome 159.0.8154.113 (64 bit), Windows 11

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 81/81 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | 0 lỗi, 0 cảnh báo |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | 0 lỗi |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | 1 thẻ mỗi dòng; 2 cột mỗi dòng; không phải cuộn ngang |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | 159px |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Màu trắng, vì `.footer-col h2` (1 lớp, 1 thẻ) cao hơn `h2` trong `h1, h2, h3` (0 lớp, 1 thẻ), không phụ thuộc thứ tự |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Màu xanh mưa, vì hai bộ chọn bằng nhau (0 lớp, 1 thẻ) nên quy tắc viết sau thắng |