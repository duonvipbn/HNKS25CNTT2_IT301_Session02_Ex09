# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| Hàm | Đầu vào | Trả về thông thường | Trường hợp biên / lỗi |
|---|---|---|---|
| `parse_hour(text)` | Một chuỗi thời điểm | Số nguyên giờ từ 0 đến 23 | Chuỗi sai định dạng, ngoài phạm vi hoặc không phải chuỗi: `None` |
| `count_by_hour(times)` | Iterable các chuỗi | `(counts, invalid)`, trong đó `counts` có đúng 24 số nguyên | Giờ hợp lệ tăng ô tương ứng; mỗi dòng không hợp lệ tăng `invalid`; danh sách rỗng cho 24 số 0 và 0 lỗi |
| `peak_hour_message(times)` | Iterable các chuỗi | Chuỗi giờ cao điểm, số đơn và số lỗi | Hòa thì lấy giờ sớm hơn; không có dòng hợp lệ thì thông báo riêng, kể cả khi đầu vào rỗng |

## 2. Vì sao đủ 24 ô đếm

Chỉ cần biết tần suất của từng giờ; thứ tự của từng đơn không ảnh hưởng. Vì một ngày luôn có đúng 24 khung giờ, một list cố định 24 ô chứa đủ thông tin để tìm giờ có số đơn lớn nhất, không cần giữ danh sách giờ của từng đơn.

Các ô khác 0 sau khi xử lý kịch bản chính:

| Giờ | Số đơn |
|---:|---:|
| 9 | 1 |
| 13 | 2 |
| 20 | 3 |
| 21 | 2 |

## 3. Các bước kiểm tra trong `parse_hour`

1. Xác nhận đầu vào là chuỗi và xóa khoảng trắng hai đầu.
2. Kiểm tra độ dài đúng 5 và ký tự ở vị trí 2 là `:`.
3. Kiểm tra bốn ký tự còn lại là chữ số ASCII.
4. Chuyển phần giờ và phút sang số nguyên.
5. Kiểm tra giờ không quá 23 và phút không quá 59; nếu hợp lệ trả giờ.

Phải kiểm tra độ dài và dấu phân cách trước khi lấy phần giờ/phút hoặc gọi `int()` để chuỗi thiếu ký tự/sai cấu trúc được trả về `None`, không phát sinh `ValueError` khi chuyển đổi.

## 4. Mã giả `peak_hour_message`

```text
counts, invalid = count_by_hour(times)
nếu tổng counts bằng 0:
    trả thông báo không có đơn hợp lệ và số dòng lỗi
peak = 0
duyệt hour từ 1 đến 23:
    nếu counts[hour] > counts[peak]:
        peak = hour
trả thông báo định dạng HH:00 - HH:59, số đơn và số lỗi
```

So sánh bằng `>` chứ không phải `>=` giúp giữ giờ nhỏ nhất khi có nhiều giờ cùng số đơn cao nhất.

## 5. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `parse_hour` | `O(1)` | `O(1)` |
| `count_by_hour` | `O(n)` | `O(1)` – luôn 24 ô |
| `peak_hour_message` | `O(n)` | `O(1)` – luôn 24 ô |

Nếu lưu tất cả các giờ rồi sắp xếp, thời gian là `O(n log n)` và bộ nhớ phụ `O(n)`. 24 ô đếm giữ thời gian tuyến tính và bộ nhớ cố định, không phụ thuộc số dòng.

## 6. Thêm khung giờ vắng nhất

Sau khi đếm, duyệt 24 ô và chọn số đếm nhỏ nhất nhưng lớn hơn 0. Chỉ cần thêm một lần quét cố định 24 ô; thời gian vẫn `O(n)` và bộ nhớ vẫn `O(1)`.
