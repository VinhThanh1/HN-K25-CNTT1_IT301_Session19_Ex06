# Phân tích lỗi: báo cáo số đơn theo khung giờ

## 1. List gộp của mã hiện tại

Với hai list đầu vào:

- `kho_a = ['07:05', '07:40', '08:00', '09:15', '10:00']`
- `kho_b = ['07:30', '08:00', '08:45', '10:00', '11:20']`

Mã cũ dùng `kho_a + kho_b`, nên list nhận được là:

```python
['07:05', '07:40', '08:00', '09:15', '10:00', '07:30', '08:00', '08:45', '10:00', '11:20']
```

Cặp phần tử liền kề đầu tiên vi phạm thứ tự tăng dần là `'10:00'` và `'07:30'`: phần tử đứng sau nhỏ hơn phần tử đứng trước. Nối hai list đã sắp xếp không đảm bảo list kết quả vẫn được sắp xếp.

## 2. Vị trí chèn trên list chưa xếp

Trên list chưa xếp ở mục 1, `bisect_left(times, '08:00')` trả về `3`. Tuy nhiên, đây không phải số đơn trước 08:00: trong list có các giá trị nhỏ hơn 08:00 là `07:05`, `07:40`, `07:30` (3 đơn), nhưng thuật toán tìm kiếm nhị phân chỉ có ý nghĩa khi dữ liệu tăng dần. Kết quả `3` ở trường hợp này chỉ là vị trí mà quá trình tìm kiếm nhị phân dừng lại, không phải một phép đếm đáng tin cậy.

Sau khi sắp xếp đúng, list là:

```python
['07:05', '07:30', '07:40', '08:00', '08:00', '08:45', '09:15', '10:00', '10:00', '11:20']
```

Khi đó `bisect_left(times, '08:00')` trả về `3`, đúng bằng số phần tử nhỏ hơn 08:00.

## 3. Ngày chỉ có một kho

Nếu chỉ một kho gửi đơn thì `load_times` cũ trả về `kho_a + []` hoặc `[] + kho_b`, tức chính thứ tự của list kho đó. Vì đề bài đảm bảo mỗi list kho đã tăng dần, dữ liệu vẫn tăng dần và `bisect` hoạt động đúng. Khi có cả hai kho, việc nối nguyên list thứ nhất với list thứ hai có thể tạo ra điểm giảm thứ tự tại ranh giới hai list.

## 4. Lỗi đếm trùng ở biên

Sau khi sửa `load_times`, list tăng dần có 10 phần tử. Các vị trí chèn là:

| Giờ | `bisect_left` | `bisect_right` |
|---|---:|---:|
| `08:00` | 3 | 5 |
| `10:00` | 7 | 9 |
| `12:00` | 10 | 10 |

`bisect_left(x)` trả về vị trí trước các phần tử bằng `x`, tức số phần tử nhỏ hơn `x`. `bisect_right(x)` trả về vị trí sau các phần tử bằng `x`, tức số phần tử nhỏ hơn hoặc bằng `x`.

Mã cũ tính `bisect_right(times, end) - bisect_left(times, start)`. Với khung đầu `[07:00, 08:00)`, `bisect_right(..., '08:00')` tính cả hai đơn đúng 08:00 vào khung kết thúc lúc 08:00. Với khung kế tiếp, hai đơn đó lại được tính từ biên bắt đầu 08:00. Tương tự, hai đơn lúc 10:00 bị tính ở cả khung 08:00–10:00 và 10:00–12:00. Vì vậy tổng bị tăng thêm 4 đơn.

## 5. Quy ước [start, end) và hàm bisect

Khung `[start, end)` gồm các giá trị thỏa `start <= t < end`. Số phần tử nhỏ hơn `end` là `bisect_left(times, end)`; số phần tử nhỏ hơn `start` là `bisect_left(times, start)`. Lấy hiệu hai vị trí này sẽ đếm đúng các phần tử từ `start` đến trước `end`:

```python
bisect_left(times, end) - bisect_left(times, start)
```

Vì vậy phải dùng `bisect_left` cho cả hai biên. Nếu quy ước đổi thành `[start, end]` (gồm cả hai đầu), dùng `bisect_right(times, end) - bisect_left(times, start)`.

## 6. Gộp bằng sorted hay merge

Gọi tổng số phần tử của hai kho là `n = len(kho_a) + len(kho_b)`.

- `sorted(kho_a + kho_b)` tạo list nối có `n` phần tử rồi sắp xếp: thời gian `O(n log n)` trong trường hợp tổng quát, bộ nhớ phụ `O(n)` cho list kết quả.
- Gộp hai list đã tăng dần bằng thuật toán merge (hai con trỏ), mỗi lần lấy phần tử nhỏ hơn ở đầu hai list: thời gian `O(n)`, bộ nhớ `O(n)` cho list kết quả.

Merge hiệu quả hơn về thời gian vì tận dụng thứ tự sẵn có của hai list. `sorted` ngắn gọn và dễ đọc, phù hợp yêu cầu bài này.

## 7. Độ phức tạp

`count_in_window` thực hiện tối đa hai lần tìm kiếm nhị phân bằng `bisect_left`. Mỗi lần có độ phức tạp `O(log n)`, nên tổng thời gian là `O(log n)`. Phần kiểm tra `start > end` là `O(1)`. Hàm không duyệt từng đơn.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Khung rỗng `[08:00, 08:00)` trên list mẫu | `0` đơn | `0` đơn |
| Khung sai `[10:00, 08:00)` | `Khung giờ không hợp lệ: 10:00 - 08:00` | `Khung giờ không hợp lệ: 10:00 - 08:00` |
| List rỗng, khung `[07:00, 12:00)` | `0` đơn | `0` đơn |
| Hai khung liền nhau `[07:00, 09:00)` và `[09:00, 12:00)` phủ dữ liệu mẫu | Tổng hai khung bằng `10` đơn | `6 + 4 = 10` đơn |
| Giờ trùng đúng biên: `[07:00, 08:00)` và `[08:00, 10:00)` | Hai đơn `08:00` chỉ thuộc khung thứ hai; số đếm lần lượt `3` và `4` | `3` và `4` đơn |

Các kết quả sau khi sửa được kiểm tra bằng bộ test tự động. Chạy `pytest -q` trong thư mục chứa hai file Python sẽ chạy 5 test, bao gồm kịch bản đề bài, hai khung liền nhau, khung rỗng/khung sai/list rỗng, không sửa list đầu vào và 200 trường hợp ngẫu nhiên đối chiếu với cách đếm trực tiếp.
