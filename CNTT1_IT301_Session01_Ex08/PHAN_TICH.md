# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 | 6//3| 2|
| 7 | 7//3| 3|
| 0 | 8//3| 3|

Công thức làm tròn lên:
    Khi chia tổng đơn cho số lượng hiển thị trong 1 trang, dư bao nhiêu thì cũng làm tròn lên một trang hiển thị 
## 2. start của trang 1 và công thức đúng
    start = (page-1)*size vì index bắt đầu chạy từ 0
## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra
    Trang 0 trước đó vẫn hiện đơn do sử dụng start = page * size, lúc đó vẫn đang thao tác với index 0, validate khi nhập 0 sẽ trả về một list trống 
## 4. Bộ nhớ phụ của orders[::-1]
    O(n)
## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2
    
| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 7| "DH8008"|
| 2 | 8| "DH8009"|
| 3 | 9| "DH8010"|
lấy vị trí đơn mới nhất cuả trang page get_page(orders,1,3)

kết quả chạy trang 2 trươc thêm: ['DH8004', 'DH8003', 'DH8002']
Kết quả chạy trang 2 sau thêm: ['DH8007', 'DH8006', 'DH8005']

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa total_pages |O(1) |O(1) |
| Sau khi sửa total_pages |O(1) |O(1) |
| Trước khi sửa get_page |O(n) |O(n) |
| Sau khi sửa get_page |O(n) |O(n) |