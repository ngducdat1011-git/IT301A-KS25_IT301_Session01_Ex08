# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 | 2| 2|
| 7 | 2| 3|
| 0 | 0| 0|

Công thức làm tròn lên:
(n_orders + size - 1)//size với size > 0 và n_orders >=0
Kiểm tra:
- 6 đơn: (6 + 3 - 1) //3 = 8 //3 = 2
- 7 đơn: (7 + 3 - 1) //3 = 9 //3 = 3
- 0 đơn: (0 + 3 - 1) //3 = 2 //3 = 0
## 2. start của trang 1 và công thức đúng
- Với trang 1 mã hiện tại tính start=1 * 3 = 3
- Trong newest_first đơn mới nhất nằm ở vị trí đầu tiên
- Công thức đúng: start = (page - 1)*size
## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra
- Khi page = 0 công thức cũ tính start = 0 * 3 = 0, nên trả về đúng 3 đơn mới nhất của trang 0
- cần kiểm tra tính hợp lệ của trang và kích thước: nếu page <1 hoặc size <=0 thì trả về ngay danh sách rỗng 
## 4. Bộ nhớ phụ của orders[::-1]
- lát cắt orders[::-1] tạo thêm một danh sách mới gồm 50000 phần tử
- Bộ nhớ phụ của get_page hiện tại là O(n)
## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2
-Danh sách orders xếp từ cũ đến mới nên đơn mới nhất toàn bộ nằm ở chỉ số n - 1, để hiển thị trang page cần bỏ qua (page - 1) * size đơn mới hơn ở các trang trước
- Vậy vị trí (chỉ số) của đơn mới nhất thuộc trang page trong orders là: first = n - 1 - (page - 1) * size
- first = 7 - 1 - (2 - 1) * 3 = 3 (orders[3] = "DH8004"), duyệt lùi tối đa 3 phần tử về chỉ số 1:

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 3| "DH8004"|
| 2 | 2| "DH8003"|
| 3 | 1| "DH8002"|
## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa |O(n) |O(n) |
| Sau khi sửa |O(size) |O(size) |
