# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

Với 7 đơn và mỗi trang 3 đơn, `7 // 3` bằng **2** (bỏ phần dư 1, khiến trang cuối chứa `DH8001` bị mất).

| Số đơn | `n_orders // size` | Số trang đúng |
| :----- | :----------------: | :-----------: |
| 6      |         2          |       2       |
| 7      |         2          |       3       |
| 0      |         0          |       0       |

Công thức làm tròn lên (chỉ dùng phép tính số nguyên, với `n_orders >= 0` và `size > 0`):

- `(n_orders + size - 1) // size` (hoặc `0` khi `n_orders <= 0` hoặc `size <= 0`).

Kiểm tra:

- `6` đơn, `size = 3`: `(6 + 3 - 1) // 3 = 8 // 3 = 2`.
- `7` đơn, `size = 3`: `(7 + 3 - 1) // 3 = 9 // 3 = 3`.
- `0` đơn, `size = 3`: trả về `0` (nếu áp dụng `(0 + 3 - 1) // 3 = 2` thì sai với `0` đơn, nên cần kiểm tra `n_orders <= 0` trả về `0`).

## 2. start của trang 1 và công thức đúng

- Với `page = 1` và `size = 3`, mã hiện tại tính `start = 1 * 3 = 3` (trỏ sang phần tử thứ 4 của `newest_first`, tức `"DH8004"` thay vì đơn mới nhất).
- Trong `newest_first` (`orders[::-1]`), đơn mới nhất nằm ở vị trí chỉ số `0`.
- Sửa công thức: trang `page` (tính từ 1) có `(page - 1) * size` đơn mới hơn đứng trước. Khi duyệt trực tiếp trên `orders` (xếp từ cũ đến mới, độ dài `n`), chỉ số của đơn mới nhất thuộc trang `page` là:
  `start_idx = n - 1 - (page - 1) * size`

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra

- Khi `page = 0`, mã cũ tính `start = 0 * 3 = 0` và cắt `newest_first[0:3]`, nên trả về 3 đơn mới nhất (`['DH8007', 'DH8006', 'DH8005']`).
- Điều kiện cần kiểm tra trước khi lấy đơn:
  1. `page < 1` (loại bỏ `0` và số âm).
  2. `size <= 0` hoặc `not orders` (`len(orders) == 0`).
  3. `page > total_pages(len(orders), size)` (hoặc `start_idx < 0`, tức vượt quá tổng số trang).

## 4. Bộ nhớ phụ của orders[::-1]

- Với khách có `50.000` đơn, lát cắt `orders[::-1]` tạo thêm một danh sách mới gồm **50.000** tham chiếu phần tử.
- Bộ nhớ phụ của `get_page` hiện tại là **`O(n)`** (do tạo bản sao đảo ngược toàn bộ `n` đơn hàng).

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

- Với danh sách `orders` độ dài `n` (chỉ số từ `0` đến `n - 1`, đơn mới nhất ở `n - 1`), đơn mới nhất của trang `page` nằm ở vị trí:
  `n - 1 - (page - 1) * size`.
- Chạy tay với `orders` gồm 7 đơn (`"DH8001"` ở chỉ số `0` ... `"DH8007"` ở chỉ số `6`), `page = 2`, `size = 3`:
  `start_idx = 7 - 1 - (2 - 1) * 3 = 3` (`"DH8004"`), duyệt lùi tối đa `3` bước (`i` từ `3` về `1`):

| Lượt | `i` | Đơn thêm vào kết quả |
| :--: | :-: | :------------------- |
|  1   |  3  | `"DH8004"`           |
|  2   |  2  | `"DH8003"`           |
|  3   |  1  | `"DH8002"`           |

## 6. Bảng độ phức tạp

|               | Thời gian | Bộ nhớ phụ |
| :------------ | :-------: | :--------: |
| Trước khi sửa |  `O(n)`   |   `O(n)`   |
| Sau khi sửa   | `O(size)` | `O(size)`  |
