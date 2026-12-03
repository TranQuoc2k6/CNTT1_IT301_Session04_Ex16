# Phân tích và thiết kế: số cách chọn hộp quà

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `choose_count_v1(n, k)` | `n: int`, `k: int` | `int`: số cách chọn `k` ô trong `n` ô | - Bẫy 1 (`k = 0` hoặc `k = n`): trả về `1`<br>- Bẫy 2 (`k < 0` hoặc `k > n`): trả về `0` |
| `choose_count_v2(n, k)` | `n: int`, `k: int` | `int`: cùng kết quả `choose_count_v1(n, k)` | - Bẫy 1 (`k = 0` hoặc `k = n`): `1`<br>- Bẫy 2 (`k < 0` hoặc `k > n`): `0`<br>- Bẫy 4 & 5 (`300, 150`): số nguyên lớn chính xác, xong < 2s, không `RecursionError` |
| `prize_message(n, k)` | `n: int`, `k: int` | `"Có <số cách> cách chọn <k> ô trong <n> ô."` | - Bẫy 2 (`k > n`, `n > 0`): `"Không đủ ô: cần chọn <k> ô nhưng chỉ có <n> ô."`<br>- Bẫy 3 (`n <= 0` hoặc `k <= 0`): `"Dữ liệu trò chơi không hợp lệ."` |

## 2. Giải pháp 1 (Đệ quy thuần)

- **Ý tưởng:** Xét hộp thứ `n` (hộp cuối cùng): có 2 khả năng độc lập là chọn hộp này (còn phải chọn `k - 1` hộp trong `n - 1` hộp còn lại) hoặc không chọn hộp này (chọn `k` hộp trong `n - 1` hộp). Cộng số cách của hai nhánh lại sẽ ra kết quả.
- **Minh họa trên ví dụ ở mục 1 (`n = 5, k = 2`):**
  `C(5, 2) = C(4, 1) + C(4, 2) = 4 + 6 = 10` cách.
- **Mã giả:**
```text
HÀM choose_count_v1(n, k):
    NẾU k < 0 HOẶC k > n: TRẢ VỀ 0
    NẾU k == 0 HOẶC k == n: TRẢ VỀ 1
    TRẢ VỀ choose_count_v1(n - 1, k - 1) + choose_count_v1(n - 1, k)
```
- **Ba câu hỏi kiểm tra và độ sâu call stack lớn nhất:**
  1. *Điều kiện dừng (base case):* `k < 0` hoặc `k > n` trả về `0`; `k == 0` hoặc `k == n` trả về `1`.
  2. *Bước thu nhỏ:* mỗi lần gọi đệ quy giảm `n` đi `1` (`n - 1`), tiến gần về `k == 0` hoặc `k == n`.
  3. *Hội tụ:* vì `n` giảm đều và `k` bị chặn giữa `0` và `n`, mọi nhánh đều dừng sau hữu hạn bước.
  - *Độ sâu call stack lớn nhất:* **`O(n)`** (tối đa `n` tầng gọi lồng nhau).

## 3. Giải pháp 2 (Đệ quy có nhớ với `@lru_cache`)

- **Ý tưởng:** Vẫn dùng công thức đệ quy ở giải pháp 1 nhưng gắn `@lru_cache(maxsize=None)` để lưu kết quả của từng cặp `(n, k)` đã tính. Khi gặp lại cùng bài toán con, hàm lấy ngay kết quả trong cache thay vì gọi đệ quy lại.
- **Minh họa trên ví dụ ở mục 1 (`n = 5, k = 2`):**
  Tính `C(5, 2) = C(4, 1) + C(4, 2) = 4 + 6 = 10`; các bài toán con trùng như `C(3, 1)` và `C(2, 1)` được lấy lại từ cache.
- **Mã giả:**
```text
@lru_cache(maxsize=None)
HÀM choose_count_v2(n, k):
    NẾU k < 0 HOẶC k > n: TRẢ VỀ 0
    NẾU k == 0 HOẶC k == n: TRẢ VỀ 1
    TRẢ VỀ choose_count_v2(n - 1, k - 1) + choose_count_v2(n - 1, k)
```
- **Ba câu hỏi kiểm tra và độ sâu call stack lớn nhất:**
  - Giống giải pháp 1 về base case, bước thu nhỏ `n - 1`, và tính hội tụ; khác ở chỗ mỗi cặp `(i, j)` chỉ đi sâu xuống tối đa một lần.
  - *Độ sâu call stack lớn nhất:* **`O(n)`** (với `n = 300`, độ sâu tối đa là `300`, thấp hơn giới hạn mặc định `1000` của Python nên không bị `RecursionError`).

## 4. Đo thời gian và số lời gọi

Phiên bản Python và máy đo: Python 3.14.5, Apple M1 (macOS 26.7.2).

| Kích thước (`n, k`) | Giải pháp 1 (giây) | Giải pháp 2 (giây) | Số lời gọi GP1 | Số lời gọi GP2 (`misses + hits`) |
|---|---|---|---|---|
| `16, 8` | `0.001423` | `0.000018` | `25.739` | `129` (`80 + 49`) |
| `18, 9` | `0.006043` | `0.000025` | `97.239` | `163` (`99 + 64`) |
| `20, 10` | `0.021375` | `0.000036` | `369.511` | `201` (`120 + 81`) |
| `22, 11` | `0.101227` | `0.000034` | `1.410.863` | `243` (`143 + 100`) |

## 5. So sánh

| Tiêu chí | Giải pháp 1 (Đệ quy thuần) | Giải pháp 2 (Đệ quy có nhớ `@lru_cache`) |
|---|---|---|
| Thời gian (Big-O) | `O(2^n)` | `O(n * k)` (tức `O(n²)` khi `k = n/2`) |
| Bộ nhớ phụ, kể cả call stack (Big-O) | `O(n)` (call stack) | `O(n * k)` (cache + call stack `O(n)`) |
| Kết quả đo | `0.1012s` ở `n = 22`; đứng yên ở `n = 40` | `0.000034s` ở `n = 22`; `300 chọn 150` < 0.1s |
| Dễ đọc, dễ bảo trì | Rất ngắn, dễ hiểu | Rất ngắn, chỉ thêm 1 decorator `@lru_cache` |
| Phù hợp với bối cảnh | Chỉ dùng được cho bản đồ nhỏ (`n <= 20`) | Phù hợp cho cả `40 chọn 20` và `300 chọn 150` |

**Giải pháp được chọn và lý do:** Chọn **Giải pháp 2 (`choose_count_v2`)** cho `prize_message` vì giảm thời gian từ hàm mũ `O(2^n)` xuống `O(n * k)`, xử lý bản đồ `300 chọn 150` trong chưa tới 2 giây với số nguyên chính xác (không qua số thực), đồng thời giữ code ngắn gọn và dễ bảo trì.

## 6. Chạy tay (`5` hộp chọn `2`)

**Giải pháp 1 (cây lời gọi đầy đủ — dấu `*` là bài toán con bị tính lặp lại):**
```text
(5,2)
├── (4,1)
│   ├── (3,0)=1
│   └── (3,1)
│       ├── (2,0)=1
│       └── (2,1)
│           ├── (1,0)=1
│           └── (1,1)=1
└── (4,2)
    ├── (3,1)*  [lặp lại nhánh (3,1)]
    │   ├── (2,0)=1
    │   └── (2,1)*  [lặp lại (2,1)]
    │       ├── (1,0)=1
    │       └── (1,1)=1
    └── (3,2)
        ├── (2,1)*  [lặp lại (2,1)]
        │   ├── (1,0)=1
        │   └── (1,1)=1
        └── (2,2)=1
```

**Giải pháp 2 (bảng giá trị được điền và dùng lại từ cache):**

| Bước | Trạng thái `(n, k)` | Giải pháp 1 | Giải pháp 2 (`@lru_cache`) |
|---|---|---|---|
| 1 | `(5, 2)` | Gọi `(4, 1)` + `(4, 2)` | Gọi `(4, 1)` + `(4, 2)` (miss) |
| 2 | `(4, 1)` | Tính `(3, 0)=1`, `(3, 1)=3` -> `4` | Tính và lưu cache `(3,0)=1, (2,0)=1, (1,0)=1, (1,1)=1, (2,1)=2, (3,1)=3, (4,1)=4` |
| 3 | `(4, 2)` -> `(3, 1)` | Tính lại `(3, 1)` và `(2, 1)` từ đầu | **Cache hit** ở `(3, 1)` -> trả ngay `3` |
| 4 | `(4, 2)` -> `(3, 2)` | Tính lại `(2, 1)` từ đầu và `(2, 2)=1` | **Cache hit** ở `(2, 1)` -> trả ngay `2`; tính `(2, 2)=1` -> `(3, 2)=3` |
| 5 | Kết quả `(5, 2)` | `4 + 6 = 10` | `4 + 6 = 10` |

- Bài toán con bị tính lặp lại ở Giải pháp 1: `(3, 1)` lặp lại `1` lần, `(2, 1)` lặp lại `2` lần.
- Tổng số lời gọi với `(5, 2)`: **Giải pháp 1 = `19` lời gọi**; **Giải pháp 2 = `13` lời gọi** (`11` lần tính mới + `2` lần lấy từ cache).
