# Phiếu kết quả kiểm

Họ tên: Nguyễn Minh Tùng
Lớp: CNTT3
Trình duyệt và phiên bản (chrome://version hoặc edge://version): [Ví dụ: Chrome 134.0.0.0]

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | [Ghi số mục đạt/tổng số mục script in ra, mọi mục đạt] |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | [Ghi kết quả thật sau khi tải tệp lên validator.w3.org/nu/, thường: 0 lỗi, 0 cảnh báo] |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | [Ghi kết quả thật sau khi tải tệp lên jigsaw.w3.org/css-validator/, thường: 0 lỗi] |
| 390 px: phần đầu trang xếp dọc hay một hàng; khung lọc ẩn hay hiện; số thẻ mỗi dòng | Phần đầu trang xếp dọc; khung lọc ẩn; 1 thẻ mỗi dòng |
| 768 px: phần đầu trang xếp dọc hay một hàng; khung lọc ẩn hay hiện; số thẻ mỗi dòng | Phần đầu trang xếp dọc; khung lọc ẩn; 2 thẻ mỗi dòng |
| 1024 px: phần đầu trang xếp dọc hay một hàng; khung lọc rộng bao nhiêu; số thẻ mỗi dòng; nút Giỏ hàng cao bao nhiêu | Phần đầu trang 1 hàng; khung lọc rộng 220 px; 4 thẻ mỗi dòng; nút Giỏ hàng cao [đo thực tế trên Elements, khoảng 45,6 px] |
| 1280 px: phần đầu trang xếp dọc hay một hàng; khung lọc ẩn hay hiện; số thẻ mỗi dòng | Phần đầu trang 1 hàng; khung lọc hiện; 4 thẻ mỗi dòng |
| Kéo bề rộng từ 320 px tới 1400 px: có lúc nào hiện thanh cuộn ngang không | Không có thanh cuộn ngang ở bất kỳ bề rộng nào từ 320 px đến 1400 px |
| Ngăn Styles ở 1024 px, chọn một thẻ: dòng `flex-basis` nào đang thắng, nằm trong khối `@media` nào; dòng nào bị gạch | Dòng `flex-basis: 20%;` trong khối `@media (min-width: 1024px)` đang thắng; dòng `flex-basis: 40%;` trong khối `@media (min-width: 768px)` bị gạch và phần cơ sở `100%` trong `flex: 1 1 100%;` ở quy tắc gốc bị ghi đè |