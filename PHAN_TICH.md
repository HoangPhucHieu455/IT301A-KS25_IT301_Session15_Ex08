# Phân tích lỗi: chọn cách xếp

## 1. Chạy tay count_out_of_order

Chạy tay mã hiện tại (`for k in range(len(prices)):` và `if prices[k] >= prices[k + 1]:`) trên list `[75, 99, 99, 129, 149]` (`len(prices) = 5`):

| k | Cặp | Kết quả so sánh |
|---|---|---|
| `0` | `(prices[0], prices[1])` = `(75, 99)` | `75 >= 99` → `False` (`count = 0`) |
| `1` | `(prices[1], prices[2])` = `(99, 99)` | `99 >= 99` → `True` (`count = 1`, **đếm nhầm cặp bằng nhau!**) |
| `2` | `(prices[2], prices[3])` = `(99, 129)` | `99 >= 129` → `False` (`count = 1`) |
| `3` | `(prices[3], prices[4])` = `(129, 149)` | `129 >= 149` → `False` (`count = 1`) |
| `4` | `(prices[4], prices[5])` = `(149, ???)` | **Lỗi `IndexError: list index out of range`** (chỉ số `5` không tồn tại!) |

- **Lỗi sập chương trình xảy ra ở `k = 4`** (`len(prices) - 1`), vì `prices[k + 1]` truy cập `prices[5]` vượt ngoài phạm vi chỉ số hợp lệ `0..4`.

## 2. Lỗi với giá bằng nhau

- Nếu chỉ sửa phạm vi vòng lặp thành `for k in range(len(prices) - 1):` mà vẫn giữ `if prices[k] >= prices[k + 1]:`:
  - Trên list `[75, 99, 99, 129, 149]`, cặp `(99, 99)` ở `k = 1` thỏa `99 >= 99`, nên hàm đếm được **`1` cặp lệch**.
  - `choose_algorithm` thấy `bad = 1` (`1 <= 2`) nên gợi ý sai là **`"Gần xếp xong: Insertion sort"`**, thay vì `"Đã xếp: không cần xếp"`.
- **Dòng gây ra lỗi:** `if prices[k] >= prices[k + 1]:` (dòng 5) — phải đổi thành **`>`** nghiêm ngặt vì hai giá bằng nhau vẫn đúng thứ tự tăng dần.

## 3. Lỗi với list một phần tử

- Với list `[120]` (`len(prices) = 1`):
  - `bad = count_out_of_order([120]) = 0`.
  - `len(prices) - 1 = 1 - 1 = 0`.
- Trong mã cũ, nhánh `if bad == len(prices) - 1:` được đặt **trước** nhánh `if bad == 0:`. Vì `0 == 0` là `True`, `choose_algorithm([120])` lọt ngay vào nhánh đầu tiên và trả sai là **`"Xếp ngược: đảo list"`**.
- **Cách sửa mà không thêm trường hợp riêng cho list 1 phần tử:** Đưa nhánh **`if bad == 0:` lên đầu tiên** (đúng theo thứ tự xét của đặc tả):
  - List `[]` (`bad = 0`) và `[120]` (`bad = 0`) đều trúng ngay `if bad == 0:` và trả `"Đã xếp: không cần xếp"`.
  - Với list `>= 2` phần tử xếp ngược hoàn toàn, `bad = n - 1 >= 1` nên không trúng `bad == 0` mà trúng đúng nhánh `if bad == len(prices) - 1:`.

## 4. Danh sách lỗi và dữ liệu làm lộ

Có tất cả **3 lỗi độc lập** trong `chon_cach_xep.py`:

| Lỗi | Dòng | Dữ liệu làm lộ |
|---|---|---|
| **1. Vòng lặp vượt chỉ số cuối (`range(len(prices))` thay vì `range(len(prices) - 1)`)** | Dòng 4 (`for k in range(len(prices)):`) | `[10]` (chỉ 1 phần tử cũng bị `IndexError` tại `k = 0` khi đọc `prices[1]`) |
| **2. Đếm nhầm cặp bằng nhau (`>=` thay vì `>`)** | Dòng 5 (`if prices[k] >= prices[k + 1]:`) | `[5, 5]` (đếm ra `1` cặp lệch thay vì `0`) |
| **3. Thứ tự kiểm tra `if` sai trong `choose_algorithm`** | Dòng 13–16 (`bad == len(prices) - 1` đặt trước `bad == 0`) | `[120]` (trả `"Xếp ngược: đảo list"` thay vì `"Đã xếp: không cần xếp"`) |

## 5. List xếp ngược

- Một list xếp ngược (giảm dần nghiêm ngặt) có `n` phần tử (`n >= 1`) có đúng **`n - 1` cặp kề nhau sai thứ tự**.
- Chỉ cần **đảo ngược list** (ví dụ 2 con trỏ từ hai đầu đổi chỗ vào giữa, tốn `O(n)` với `n // 2` phép đổi chỗ và **`0` phép so sánh** phần tử) thay vì chạy Bubble sort:
  - Với **`n = 1.000`** phần tử xếp ngược, **Bubble sort** phải thực hiện tới:
    $$\frac{n(n - 1)}{2} = \frac{1000 \times 999}{2} = \mathbf{499.500}\text{ phép so sánh (và 499.500 lần đổi chỗ!)}$$
  - Trong khi đảo ngược tại chỗ chỉ tốn đúng **`500` lần đổi chỗ** (`O(n)`), nhanh hơn gần **1.000 lần**!

## 6. Chi phí đo trước

- Chi phí của `count_out_of_order(prices)` với list `n` phần tử (`n >= 1`) là đúng **`n - 1` phép so sánh** (`O(n)` thời gian, `O(1)` bộ nhớ phụ).
- **Việc "đo trước" hoàn toàn đáng giá**, vì:
  - Chi phí đo trước chỉ là tuyến tính `n - 1` bước (cực nhỏ).
  - Nếu là list **đã xếp**, tiết kiệm việc xếp lại không cần thiết; nếu là list **xếp ngược**, chuyển sang đảo list `O(n)` thay vì `O(n²)` giúp tiết kiệm gần $\frac{n^2}{2}$ phép so sánh.
  - Nếu là list **gần xếp xong**, Insertion sort vốn đã tốn cỡ `n` phép so sánh (`O(n)`), cộng thêm `n - 1` phép đo trước vẫn chỉ là `O(n)`.
  - Nếu là list **xáo trộn** lớn, tránh chạy nhầm Bubble/Insertion `O(n²)` mà chuyển thẳng sang `sorted()` (`O(n log n)`).

## 7. Một cặp lệch mà vẫn tốn nhiều

- **Ví dụ list `n = 6` có đúng `1` cặp kề nhau lệch:** `[2, 3, 4, 5, 6, 1]` (chỉ duy nhất cặp kề `(6, 1)` ở cuối là sai thứ tự → `count_out_of_order == 1`).
- **Số phép so sánh thật của Insertion sort trên `[2, 3, 4, 5, 6, 1]`:**
  - `i = 1` (`key = 3`): `1` lần so (`2 > 3` là `False`).
  - `i = 2` (`key = 4`): `1` lần so (`3 > 4` là `False`).
  - `i = 3` (`key = 5`): `1` lần so (`4 > 5` là `False`).
  - `i = 4` (`key = 6`): `1` lần so (`5 > 6` là `False`).
  - `i = 5` (`key = 1`): **`5` lần so** (`6 > 1, 5 > 1, 4 > 1, 3 > 1, 2 > 1` đều `True` vì phần tử nhỏ nhất nằm ở tận cuối!).
  - **Tổng:** `1 + 1 + 1 + 1 + 5 =` **`9` phép so sánh** (tổng quát là `2(n - 1) - 1 = 2n - 3` nếu dừng tại `j = -1`, ở đây `n = 6` ra `9` — vẫn gấp đôi list đã xếp `5` phép so sánh, và nếu vài phần tử nhỏ nhất nằm cuối thì số phép so sánh tiến nhanh lên `O(n)` hoặc `O(n²)`). Điều này cho thấy số cặp **kề nhau** sai thứ tự không luôn phản ánh đúng tổng số cặp nghịch thế của list.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Rỗng `[]` | `0 \| Đã xếp: không cần xếp` | `0 \| Đã xếp: không cần xếp` (Đạt) |
| Một phần tử `[120]` | `0 \| Đã xếp: không cần xếp` | `0 \| Đã xếp: không cần xếp` (Đạt) |
| Hai phần tử bằng nhau `[20, 20]` | `0 \| Đã xếp: không cần xếp` | `0 \| Đã xếp: không cần xếp` (Đạt) |
| Hai phần tử giảm dần `[20, 10]` | `1 \| Xếp ngược: đảo list` | `1 \| Xếp ngược: đảo list` (Đạt) |
| Có giá trùng đã xếp `[75, 99, 99, 129, 149]` | `0 \| Đã xếp: không cần xếp` | `0 \| Đã xếp: không cần xếp` (Đạt) |
| Xáo trộn `[259, 99, 389, 149, 459, 129]` | `3 \| Xáo trộn: sorted()` | `3 \| Xáo trộn: sorted()` (Đạt) |
