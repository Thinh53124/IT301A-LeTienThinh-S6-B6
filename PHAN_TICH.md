# Phân tích lỗi: chèn điểm dừng vào lộ trình

## 1. Chạy tay chèn "Chợ Lớn" với mã ban đầu
Sau ba lần `append`: `_size = 3`, `_capacity = 4`, `_data = ['Đón khách', 'Bến Thành', 'Sân bay', None]`.
Gọi `insert(1, "Chợ Lớn")`. Vòng cũ chạy từ `j = 1` lên `j = 2`:
| Vòng             | Lệnh gán                  | `_data` sau vòng                                           |
|------------------|---------------------------|------------------------------------------------------------|
| `j = 1`          | `_data[2] = _data[1]`     | `['Đón khách', 'Bến Thành', 'Bến Thành', None]`            |
| `j = 2`          | `_data[3] = _data[2]`     | `['Đón khách', 'Bến Thành', 'Bến Thành', 'Bến Thành']`     |
| Gán giá trị mới  | `_data[1] = 'Chợ Lớn'`    | `['Đón khách', 'Chợ Lớn', 'Bến Thành', 'Bến Thành']`       |

Điểm "Sân bay" bị ghi đè ở vòng `j = 1`: `_data[2]` bị ghi bằng "Bến Thành" trước khi "Sân bay" được dịch sang ô kế tiếp.

## 2. Dịch đúng chiều
Phải dịch từ cuối về đầu, để mỗi giá trị được đọc trước khi ô nguồn có thể bị ghi đè:

for j in range(self._size, index, -1):
    self._data[j] = self._data[j - 1]
    self.moves += 1

Chạy tay với cùng dữ liệu ban đầu:
| Vòng             | Lệnh gán                  | `_data` sau vòng                                           |
|------------------|---------------------------|------------------------------------------------------------|
| `j = 3`          | `_data[3] = _data[2]`     | `['Đón khách', 'Bến Thành', 'Sân bay', 'Sân bay']`         |
| `j = 2`          | `_data[2] = _data[1]`     | `['Đón khách', 'Bến Thành', 'Bến Thành', 'Sân bay']`       |
| Gán giá trị mới  | `_data[1] = 'Chợ Lớn'`    | `['Đón khách', 'Chợ Lớn', 'Bến Thành', 'Sân bay']`         |

Có 2 tham chiếu được dịch, vì `3 - 1 = 2`; do đó `moves` tăng 2.

## 3. Nguyên nhân `IndexError` và chỉ số âm
Sau lần chèn đầu, mã cũ đã tăng `_size` thành 4 nhưng không tăng `_capacity`, nên lúc bắt đầu lần chèn thứ hai `_size = 4` và `_capacity = 4`. Chỉ số `-1` không được chuẩn hóa; vòng cũ bắt đầu ở `j = -1` và cuối cùng thử ghi `_data[4]`, vượt các chỉ số hợp lệ `0..3`, gây `IndexError`. Ngoài ra, mảng đã đầy và đáng lẽ cần được mở rộng trước khi dịch.

Trong mã cũ, `index = -1` được dùng nguyên giá trị âm trong `range(index, self._size)`; đây không phải cách xử lý đúng theo đặc tả. Với 4 điểm, `-1` phải thành chỉ số `4 + (-1) = 3`, tức chèn trước điểm cuối. Với `index = -99`, chỉ số phải được chặn về `0`, tức chèn đầu.

## 4. Số tham chiếu cần dịch và độ phức tạp
Với lộ trình 6 điểm, chèn tại chỉ số `i` cần dịch `6 - i` tham chiếu sang phải:
| Chỉ số chèn | Số tham chiếu dịch |
|-------------|--------------------|
| `0`         | 6                  |
| `2`         | 4                  |
| `len` (6)   | 0                  |

Trường hợp xấu nhất là chèn ở đầu, cần dịch tất cả `n` tham chiếu: O(n). Trường hợp tốt nhất là chèn cuối khi còn chỗ, không cần dịch tham chiếu: O(1). Nếu mảng đầy thì việc mở rộng cần chép các phần tử hiện có, nên thao tác đó là O(n).

## 5. Bộ dữ liệu thử và kết quả mong đợi
| Trường hợp     | Lộ trình ban đầu             | Thao tác             | Kết quả mong đợi                           |
|----------------|------------------------------|----------------------|--------------------------------------------|
| Lộ trình rỗng  | `[]`                         | `insert(0, "A")`     | `['A']`                                    |
| Chèn khi đầy   | `['A', 'B']` (dung lượng 2)  | `insert(0, "X")`     | `['X', 'A', 'B']`                          |
| Chỉ số âm      | `['A', 'B', 'C']`            | `insert(-1, "X")`    | `['A', 'B', 'X', 'C']`                     |
| Chỉ số vượt    | `['A', 'B']`                 | `insert(99, "X")`    | `['A', 'B', 'X']`                          |
