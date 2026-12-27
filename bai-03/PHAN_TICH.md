# Phân tích và thiết kế: lịch suất chiếu CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem lịch theo tiêu chí** | `criterion: str` (`"1"`, `"2"` hoặc `"3"`) | In danh sách đã xếp bằng `show_rows(rows)` (`<i>. <MÃ> \| <GIỜ> \| P<PHÒNG> \| <PHIM> \| <GHẾ> ghế`) | - Tiêu chí khác `1, 2, 3`: `Lỗi: Tiêu chí phải là 1, 2 hoặc 3`<br>- **Bẫy 1 (cùng ghế):** `S03` (09:15 P2), `S06` (19:30 P1), `S01` (19:30 P3).<br>- **Bẫy 2 (cùng giờ):** `S02` (P1) trước `S03` (P2); `S06` (P1) trước `S01` (P3).<br>- **Bẫy 3:** Lịch gốc `shows` giữ nguyên. |
| **2. Đặt vé** | `code: str` (không phân biệt hoa thường), `seats_text: str` | `Đã đặt vé suất <MÃ>, còn <n> ghế` (trừ trực tiếp số ghế của suất) | - Mã không tồn tại (`s09`): `Lỗi: Không có suất S09`<br>- **Bẫy 4 (hết vé):** Suất `0` ghế (`S04`): `Lỗi: Suất S04 đã hết vé`<br>- Số vé `<= 0`, `> ghế trống`, thập phân, rỗng, chữ: `Lỗi: Số vé phải từ 1 đến <ghế trống>` |
| **3. Xem suất còn vé** | Chọn `"3"` (`str`) | In các suất có `ghế > 0` xếp theo tiêu chí `"1"` (giờ tăng, phòng tăng) | - Suất về `0` ghế sau khi đặt vé không còn xuất hiện; nếu tất cả hết vé in `Tất cả các suất đã hết vé.` |
| **4. Thoát** | `"4"` (`str`) | `Tạm biệt!` và kết thúc chương trình | Menu chính khác `"1"`..`"4"`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

1. Khởi tạo `shows = make_shows()`.
2. Lặp vô hạn:
   - Gọi `show_menu()`, nhận `choice = input("Chọn chức năng (1-4): ").strip()`.
   - Nếu `choice == "1"`: in 3 lựa chọn tiêu chí, đọc `criterion`, gọi `sort_shows(shows, criterion)` trong `try/except ValueError` rồi in qua `show_rows` hoặc in `Lỗi: <thông báo>`.
   - Nếu `choice == "2"`: nhập mã suất và số vé, gọi `book(shows, code, seats_text)` trong `try/except ValueError`, in `Đã đặt vé suất <mã>, còn <n> ghế` hoặc `Lỗi: <thông báo>`.
   - Nếu `choice == "3"`: gọi `still_open(shows)`, nếu rỗng in `Tất cả các suất đã hết vé.`, ngược lại in bằng `show_rows`.
   - Nếu `choice == "4"`: in `Tạm biệt!` và thoát vòng lặp.
   - Ngược lại: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.`.

## 3. Khóa tuple của ba tiêu chí, chạy tay tiêu chí 2

Với mỗi suất `s = [mã, phim, giờ, phòng, ghế_trống]`:
- **Tiêu chí `"1"` (giờ tăng, cùng giờ phòng tăng):** `(s[2], s[3])`
- **Tiêu chí `"2"` (ghế trống giảm, cùng ghế giờ tăng, rồi phòng tăng):** `(-s[4], s[2], s[3])`
- **Tiêu chí `"3"` (tên phim A-Z, cùng phim giờ tăng):** `(s[1], s[2])`

**Cách Python so sánh hai tuple:**
Python so sánh lần lượt từ phần tử đầu tiên (chỉ số `0`); nếu hai phần tử khác nhau thì phần tử nhỏ hơn quyết định ngay tuple nhỏ hơn đứng trước. Chỉ khi các phần tử đứng trước **bằng nhau** thì Python mới xét tiếp phần tử kế tiếp.

**Chạy tay tiêu chí `"2"` trên 6 suất mẫu (khóa `(-ghế_trống, giờ, phòng)`):**

| Suất gốc | Khóa `(-s[4], s[2], s[3])` |
|---|---|
| `S01` (`Lật Mặt 8`, `19:30`, `P3`, `42`) | `(-42, "19:30", 3)` |
| `S02` (`Doraemon`, `09:15`, `P1`, `120`) | `(-120, "09:15", 1)` |
| `S03` (`Lật Mặt 8`, `09:15`, `P2`, `42`) | `(-42, "09:15", 2)` |
| `S04` (`Mai`, `21:50`, `P1`, `0`) | `(0, "21:50", 1)` |
| `S05` (`Doraemon`, `14:00`, `P2`, `80`) | `(-80, "14:00", 2)` |
| `S06` (`Mai`, `19:30`, `P1`, `42`) | `(-42, "19:30", 1)` |

Sắp tăng dần theo khóa tuple trên:
1. `(-120, "09:15", 1)` -> **`S02`** (120 ghế)
2. `(-80, "14:00", 2)` -> **`S05`** (80 ghế)
3. `(-42, "09:15", 2)` -> **`S03`** (42 ghế, `09:15`)
4. `(-42, "19:30", 1)` -> **`S06`** (42 ghế, `19:30`, `P1`)
5. `(-42, "19:30", 3)` -> **`S01`** (42 ghế, `19:30`, `P3`)
6. `(0, "21:50", 1)` -> **`S04`** (0 ghế)

Thứ tự kết quả: `['S02', 'S05', 'S03', 'S06', 'S01', 'S04']`.

## 4. Vì sao reverse=True sai

Nếu dùng khóa `(s[4], s[2], s[3])` kèm `reverse=True`, `sorted` sẽ **đảo ngược chiều so sánh của toàn bộ các phần tử trong tuple** (tức là ghế giảm dần, **giờ cũng giảm dần**, và **phòng cũng giảm dần**).
- Riêng nhóm 3 suất cùng `42` ghế (`S03`, `S06`, `S01`):
  - Khóa `(42, "19:30", 3)` của `S01` > `(42, "19:30", 1)` của `S06` > `(42, "09:15", 2)` của `S03`.
  - Khi bật `reverse=True`, kết quả nhóm 42 ghế bị đảo ngược hoàn toàn thành **`S01 -> S06 -> S03`** (suất `19:30` đứng trước `09:15`, và `P3` đứng trước `P1`), cho toàn bộ thứ tự sai là `['S02', 'S05', 'S01', 'S06', 'S03', 'S04']` thay vì `['S02', 'S05', 'S03', 'S06', 'S01', 'S04']`.
- Muốn chỉ giảm dần ở tiêu chí số ghế mà vẫn giữ giờ và phòng tăng dần, phải đổi dấu thành `-s[4]` và không dùng `reverse=True`.

## 5. Big-O, sorted và list.sort()

- **Độ phức tạp của `sort_shows` với `n` suất (Python dùng Timsort):**
  - Thời gian: **`O(n log n)`** trong trường hợp trung bình và xấu nhất (`O(n)` nếu danh sách gần như đã có thứ tự), vì gọi `sorted()` đúng một lần và tạo khóa tuple cho mỗi phần tử mất `O(1)`.
  - Bộ nhớ phụ: **`O(n)`** để tạo list kết quả mới và vùng nhớ đệm của Timsort.
- **Vì sao `sorted(shows, ...)` trả list mới còn `shows.sort(...)` trả `None`:**
  - `sorted(...)` là hàm dựng sẵn nhận mọi iterable, **không làm thay đổi dữ liệu gốc** và **trả về một list mới đã sắp xếp** — phù hợp với yêu cầu Bẫy 3 là giữ nguyên thứ tự lên lịch ban đầu của `shows` khi xem theo nhiều tiêu chí khác nhau.
  - `list.sort(...)` là phương thức **sắp xếp tại chỗ (in-place)** trực tiếp trên list `shows` để tiết kiệm bộ nhớ, và theo quy ước thiết kế của Python, các phương thức biến đổi list tại chỗ (`sort`, `append`, `reverse`) đều trả về `None` để nhắc lập trình viên biết dữ liệu gốc đã bị thay đổi.
