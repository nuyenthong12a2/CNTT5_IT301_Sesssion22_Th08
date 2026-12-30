# Phân tích lỗi: doanh thu theo khoảng ngày

## 1. Mảng cộng dồn và phép trừ hiện tại (ngày 3 đến 5)

`prefix = [0, 42, 80, 131, 191, 266, 346, 393, 432, 487, 550]`

Mã hiện tại tính `prefix[5] - prefix[3] = 266 - 131 = 135`. Đây là tổng `revenue[3:5]`, tức chỉ cộng ngày 4 và ngày 5 (60 + 75), thiếu ngày 3 (51).

## 2. Đổi ngày sang vị trí

| Trên lịch | Đoạn revenue[lo:hi] | Phép trừ |
|---|---|---|
| ngày 3 đến 5 | `revenue[2:5]` (lo = 2, hi = 5) | `prefix[5] - prefix[2]` = 266 - 80 = 186 |
| ngày first_day đến last_day | `revenue[first_day - 1 : last_day]` | `prefix[last_day] - prefix[first_day - 1]` |

## 3. Khoảng một ngày

Khi `first_day == last_day`, mã cũ tính `prefix[d] - prefix[d]`, một phần tử trừ chính nó nên luôn bằng 0.
Sau khi sửa, `period_total(prefix, 1, 1)` tính `prefix[1] - prefix[0] = 42 - 0 = 42`.

## 4. Không truy cập ngoài mảng

`prefix` có n + 1 phần tử, chỉ số hợp lệ từ 0 đến n. Vì `1 <= first_day <= last_day <= n` nên `0 <= first_day - 1 <= n - 1` và `1 <= last_day <= n`. Cả hai chỉ số đều hợp lệ.
Khi `first_day = 1`, phần tử được trừ là `prefix[0] = 0`.

## 5. Vì sao chậm

Dòng `prefix = build_prefix(revenue)` nằm trong vòng lặp câu hỏi, nên mảng bị dựng lại cho mỗi câu.
- Trước khi sửa: 20.000 câu × 20.000 ngày = khoảng 400.000.000 phép cộng.
- Sau khi sửa: 20.000 phép cộng để dựng mảng một lần, thêm 20.000 phép trừ để trả lời.

## 6. Khi dữ liệu thay đổi

Mảng cộng dồn đã dựng không tự cập nhật. Nếu sửa doanh thu ngày d, mọi khoảng có chứa ngày d sẽ trả kết quả cũ (sai) cho đến khi dựng lại mảng.

## 7. Độ phức tạp trước và sau khi sửa

- Trước: O(n·q).
- Sau: O(n + q) (dựng O(n), mỗi câu hỏi O(1)).

## 8. Bộ dữ liệu thử

Dữ liệu: `[42, 38, 51, 60, 75, 80, 47, 39, 55, 63]`

| Câu hỏi | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|
| Một ngày đầu: (1, 1) | 42 | 42 |
| Một ngày cuối: (10, 10) | 63 | 63 |
| Cả kỳ: (1, 10) | 550 | 550 |
| Hai ngày liền nhau: (4, 5) | 60 + 75 = 135 | 135 |
| Danh sách câu hỏi rỗng: [] | [] | [] |