# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem các bưu cục** | Chọn `"1"` (`str`) | In từng bưu cục kèm số bưu phẩm (`1. Cầu Giấy: 3 bưu phẩm`...) | Danh sách rỗng hoặc bưu cục 0 bưu phẩm vẫn hiển thị bình thường (`0 bưu phẩm`). |
| **2. Nhận bưu phẩm** | `office_text: str`, `code: str`, `time_text: str` | `Đã nhận <MÃ> tại bưu cục <TÊN>` (mã in hoa, bỏ khoảng trắng) | **Bẫy 4 (đúng thứ tự kiểm tra):**<br>1. Sai bưu cục (`0`, `4`, `x`, kể cả khi mã/giờ cũng sai): `Lỗi: Bưu cục phải từ 1 đến <k>`<br>2. Sai mã (`VT2000`): `Lỗi: Mã bưu phẩm phải có dạng VP và 4 chữ số`<br>3. Trùng mã bất kỳ bưu cục (`vp1008`): `Lỗi: Mã bưu phẩm đã có: <MÃ>`<br>4. Sai giờ (`21:30`): `Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00`<br>5. Sớm hơn bưu phẩm cuối (`11:00` < `11:30`): `Lỗi: Giờ nhận không được sớm hơn bưu phẩm cuối của bưu cục (<giờ>)` |
| **3. Xem bảng kê chung** | Chọn `"3"` (`str`) | In bảng kê đã trộn và dòng `Tổng <n> bưu phẩm, <c> phép so sánh` | - **Bẫy 1 (cùng giờ):** Bưu cục đứng trước (`VP1001`) trước (`VP1002`).<br>- **Bẫy 2:** Rỗng / mọi bưu cục rỗng -> `Tổng 0 bưu phẩm, 0 phép so sánh`; 1 bưu cục -> trả list mới.<br>- **Bẫy 3:** Dữ liệu gốc từng bưu cục giữ nguyên. |
| **4. Xem bưu phẩm trong khung giờ** | `start_text: str`, `end_text: str` | In các dòng có `start <= giờ <= end` (tính cả 2 đầu) | - Giờ sai định dạng: `Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00`<br>- Khung giờ ngược (`10:00`..`09:00`): `Lỗi: Giờ bắt đầu không được muộn hơn giờ kết thúc`<br>- Không có bưu phẩm: `Không có bưu phẩm trong khung giờ này` |
| **5. Thoát** | `"5"` (`str`) | `Tạm biệt!` và kết thúc chương trình | Menu chính khác `"1"`..`"5"`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `offices = make_offices()`.
2. Lặp vô hạn:
   - Gọi `show_menu()`, nhận `choice = input("Chọn chức năng (1-5): ").strip()`.
   - `choice == "1"`: duyệt `offices` đánh số từ `1`, in tên bưu cục và `len(parcels)`.
   - `choice == "2"`: nhập số bưu cục, mã, giờ nhận; gọi `add_parcel(...)` trong `try/except ValueError`, in `Đã nhận ...` hoặc `Lỗi: <thông báo>`.
   - `choice == "3"`: gọi `merge_all(offices)`; nếu có dữ liệu thì gọi `show_rows(rows)`, luôn in `Tổng <n> bưu phẩm, <c> phép so sánh`.
   - `choice == "4"`: nhập giờ đầu, giờ cuối; gọi `in_window(...)` trong `try/except ValueError`, in `Không có bưu phẩm trong khung giờ này` nếu rỗng hoặc in qua `show_rows(rows)`.
   - `choice == "5"`: in `Tạm biệt!` và thoát vòng lặp.
   - Lựa chọn khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

### Giải thuật `merge_all(offices)`
- **B1:** Khởi tạo `merged = []`, `total_comparisons = 0`.
- **B2:** Với mỗi bưu cục `(_, parcels)` trong `offices`:
  - Gọi `merged, count = merge_two(merged, parcels)` (trong `merge_two(left, right)`: dùng hai chỉ số `i = j = 0`, mỗi bước tăng `comparisons += 1`, nếu `left[i][0] <= right[j][0]` lấy từ `left` ngược lại lấy từ `right`, rồi nối phần dư của hai bên thành một list mới).
  - Cộng dồn `total_comparisons += count`.
- **B3:** Trả về `(merged, total_comparisons)`. (Nếu `offices` chỉ có 1 bưu cục, `merge_two([], parcels)` vẫn tạo một list mới nên tách biệt hoàn toàn với dữ liệu gốc.)

### Lưu đồ `merge_all(offices)`

```text
[Bắt đầu merge_all(offices)]
              |
              v
  merged = []; total_comparisons = 0; k = 0
              |
              v
     <k < len(offices) ?> ---(Sai)---> [Trả (merged, total_comparisons)]
              | (Đúng)
              v
  _, parcels = offices[k]
  merged, count = merge_two(merged, parcels)
  total_comparisons += count
  k += 1  (quay lại kiểm tra k < len(offices))
```

### Chạy tay trên dữ liệu mẫu (`make_offices()`)

Dữ liệu mẫu:
1. `Cầu Giấy`: `[("07:10", "VP1001"), ("08:40", "VP1004"), ("10:05", "VP1007")]`
2. `Hà Đông`: `[("07:10", "VP1002"), ("09:00", "VP1005")]`
3. `Long Biên`: `[("06:55", "VP1003"), ("08:40", "VP1006"), ("11:30", "VP1008")]`

- **Sau bưu cục 1 (`Cầu Giấy`):**
  - Trộn `[]` và `Cầu Giấy`: `left` rỗng, không chạy vòng `while`, chép 3 phần tử sang list mới.
  - Phép so sánh lượt này: `0` -> **Tổng: `0`**
  - Kết quả: `['VP1001', 'VP1004', 'VP1007']`
- **Sau bưu cục 2 (`Hà Đông`):**
  - Trộn `['VP1001'(07:10), 'VP1004'(08:40), 'VP1007'(10:05)]` và `['VP1002'(07:10), 'VP1005'(09:00)]`:
    1. `07:10 <= 07:10` -> lấy `VP1001`
    2. `08:40 <= 07:10` -> lấy `VP1002`
    3. `08:40 <= 09:00` -> lấy `VP1004`
    4. `10:05 <= 09:00` -> lấy `VP1005`; hết bên phải, nối `VP1007`.
  - Phép so sánh lượt này: `4` -> **Tổng: `4`**
  - Kết quả: `['VP1001', 'VP1002', 'VP1004', 'VP1005', 'VP1007']`
- **Sau bưu cục 3 (`Long Biên`):**
  - Trộn 5 bưu phẩm trên với `['VP1003'(06:55), 'VP1006'(08:40), 'VP1008'(11:30)]`:
    1. `07:10 <= 06:55` -> lấy `VP1003`
    2. `07:10 <= 08:40` -> lấy `VP1001`
    3. `07:10 <= 08:40` -> lấy `VP1002`
    4. `08:40 <= 08:40` -> lấy `VP1004`
    5. `09:00 <= 08:40` -> lấy `VP1006`
    6. `09:00 <= 11:30` -> lấy `VP1005`
    7. `10:05 <= 11:30` -> lấy `VP1007`; hết bên trái, nối `VP1008`.
  - Phép so sánh lượt này: `7` -> **Tổng: `11`**
  - Kết quả cuối: `['VP1003', 'VP1001', 'VP1002', 'VP1004', 'VP1006', 'VP1005', 'VP1007', 'VP1008']`

## 4. Quy định cùng giờ

Khi hai bưu phẩm có cùng giờ nhận (`left[i][0] == right[j][0]`):
- Nhờ điều kiện `left[i][0] <= right[j][0]`, phép trộn luôn lấy phần tử ở **`left`** trước **`right`**.
- Trong `merge_all`, danh sách tích lũy `merged` (chứa các bưu cục đứng trước) luôn đóng vai trò `left`, còn bưu cục kế tiếp là `right`.
- Do đó, bất kỳ bưu phẩm nào thuộc bưu cục đứng trước (như `VP1001` của Cầu Giấy lúc `07:10`, hoặc `VP1004` của Cầu Giấy trước `VP1006` của Long Biên lúc `08:40`) đều được đặt trước các bưu phẩm cùng giờ của bưu cục đứng sau, hoàn toàn ổn định và nhất quán qua mọi lần in.

## 5. Chi phí khi có k bưu cục

Giả sử có `k` bưu cục, mỗi bưu cục có `m` bưu phẩm (`n = k · m` tổng cộng):
- Khi trộn lần lượt từng bưu cục vào `merged`:
  - Lần 1 (`0` với `m`): chép `m` phần tử.
  - Lần 2 (`m` với `m`): chép `2m` phần tử.
  - Lần 3 (`2m` với `m`): chép `3m` phần tử.
  - ...
  - Lần `k` (`(k - 1)m` với `m`): chép `k · m` phần tử.
- **Tổng số phần tử được chép:**
  `m + 2m + 3m + ... + km = m · k · (k + 1) / 2` (xấp xỉ `k² · m / 2`), tức tăng bình phương theo số bưu cục `k` (những bưu phẩm của bưu cục đầu tiên bị chép đi chép lại tới `k` lần).
- **Cách trộn ít tốn hơn (mô tả):**
  - **Trộn chia đôi theo cặp (giống Merge sort từ dưới lên):** Thay vì trộn dồn vào một danh sách phình to dần, ở mỗi vòng ta trộn từng cặp 2 bưu cục kề nhau (giữ nguyên thứ tự trái–phải để bảo toàn quy tắc cùng giờ) thành `k/2` danh sách cỡ `2m`, vòng sau thành `k/4` danh sách cỡ `4m`... Qua `⌈log₂ k⌉` vòng, mỗi vòng chỉ chép tổng cộng `k · m` phần tử, nên tổng số lượt chép giảm từ `O(k² · m)` xuống chỉ còn **`O(k · m · log k)`**.
