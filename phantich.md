# Phân tích lỗi

## Chạy tay

Với số dư 1.000.000đ, mục tiêu 5.000.000đ, góp 800.000đ:

`1.000.000 → 1.800.000 → 2.600.000 → 3.400.000 → 4.200.000 → 5.000.000`

Ở 5.000.000đ, hàm trả về `0`. Nhưng lời gọi đệ quy không có `return`, nên tầng trước trả về `None`. Phép tính `None + 1` gây `TypeError`.

## Các lỗi khác

- Dùng `balance == goal` sẽ bỏ sót trường hợp số dư vượt mục tiêu. Sửa thành `balance >= goal`.
- Góp `0` hoặc số âm không giúp số dư tiến tới mục tiêu. Kiểm tra `monthly <= 0` và trả về `None`.
- Góp 50.000đ để đạt 100 triệu cần 2.000 tháng. Đệ quy tạo hơn 2.000 tầng, vượt giới hạn mặc định của Python.
- Đệ quy dùng O(n) bộ nhớ phụ; vòng lặp dùng O(1). Không nên chỉ tăng giới hạn đệ quy vì vẫn tốn stack và có thể làm cạn bộ nhớ.

## Dữ liệu thử

| Lời gọi | Kết quả |
|---|---:|
| `months_to_goal(6_000_000, 5_000_000, 800_000)` | `0` |
| `months_to_goal(0, 1_000_000, 300_000)` | `4` |
| `months_to_goal(1_000_000, 5_000_000, 0)` | `None` |
| `months_to_goal(0, 20_000, 1)` | `20_000` |