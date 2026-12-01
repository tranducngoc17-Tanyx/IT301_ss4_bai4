# Phân tích lỗi: số tháng tiết kiệm "Heo đất"

## 1. Chạy tay ví dụ 5 tháng

| Tầng | balance | Gọi tiếp với balance | Giá trị trả về trong mã cũ |
|---|---:|---:|---|
| 1 | 1.000.000 | 1.800.000 | Không trả về do lỗi lan lên |
| 2 | 1.800.000 | 2.600.000 | Không trả về do lỗi lan lên |
| 3 | 2.600.000 | 3.400.000 | Không trả về do lỗi lan lên |
| 4 | 3.400.000 | 4.200.000 | TypeError |
| 5 | 4.200.000 | 5.000.000 | None |
| 6 | 5.000.000 | Không gọi tiếp | 0 |

Tầng 6 trả 0. Tầng 5 tính 0 + 1 = 1 nhưng thiếu return nên mặc định trả None. Tầng 4 tính None + 1 gây TypeError vì không thể cộng NoneType với int. Các tầng trên không hoàn thành. Nếu sửa return, giá trị trả về từ tầng 6 đến tầng 1 lần lượt là 0, 1, 2, 3, 4, 5.

## 2. Điều kiện balance == goal và cơ sở đúng

Với số dư 0, mục tiêu 1.000.000, góp 300.000, số dư lần lượt là 0, 300.000, 600.000, 900.000, 1.200.000, ... Không bao giờ bằng đúng mục tiêu nên hàm gọi liên tục đến khi RecursionError. Sửa thành balance >= goal để dừng ở tháng thứ 4.

## 3. Góp 0đ: kiểm tra cần thêm

Nếu chưa đủ mục tiêu, góp 0 không làm thay đổi số dư; góp âm làm số dư giảm. Cần kiểm tra monthly <= 0 và trả None trước khi gọi đệ quy hoặc chạy vòng lặp, nhưng sau kiểm tra balance >= goal để ưu tiên trả 0 nếu đã đủ tiền.

## 4. Số tầng với mục tiêu 100 triệu; vì sao vẫn RecursionError

100.000.000 / 50.000 = 2.000 tháng, tương ứng 2.001 tầng tính cả lời gọi đầu tiên và tầng cơ sở. Python thường giới hạn khoảng 1.000 tầng, nên vẫn báo RecursionError dù đã sửa ba lỗi logic.

## 5. Cách vòng lặp; so sánh bộ nhớ phụ

```python
def months_to_goal(balance, goal, monthly):
    if balance >= goal:
        return 0
    if monthly <= 0:
        return None
    months = 0
    while balance < goal:
        balance += monthly
        months += 1
    return months
```

| Cách | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Đệ quy | O(n) | O(n) |
| Vòng lặp | O(n) | O(1) |

Với n tháng, đệ quy giữ các khung gọi hàm chưa hoàn thành, còn vòng lặp chỉ cập nhật số dư và biến đếm.

## 6. Vì sao không dùng sys.setrecursionlimit(100000)

Tăng giới hạn chỉ trì hoãn lỗi, không giảm bộ nhớ O(n), có thể gây tràn ngăn xếp hoặc làm tiến trình bị dừng. Nếu điều kiện dừng sai, tăng giới hạn cũng không sửa được lỗi. Vòng lặp phù hợp hơn.

## 7. Bốn bộ dữ liệu thử

| Trường hợp | balance | goal | monthly | Kết quả |
|---|---:|---:|---:|---|
| Số dư vượt mục tiêu | 6000000 | 5000000 | 800000 | 0 |
| Góp vượt tháng cuối | 0 | 1000000 | 300000 | 4 |
| Góp 0đ | 1000000 | 5000000 | 0 | None |
| Cần 20.000 tháng | 0 | 20000000 | 1000 | 20000 |
