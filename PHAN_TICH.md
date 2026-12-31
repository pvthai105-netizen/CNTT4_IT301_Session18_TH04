# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem các bưu cục** | Không cần nhập thêm | `<stt>. <tên bưu cục>: <số> bưu phẩm` | (Không có bẫy nhập liệu) |
| **2. Nhận bưu phẩm** | `office_text` (`str`: số `1..n`)<br>`code` (`str`: `VP` + 4 chữ số)<br>`time_text` (`str`: `HH:MM`) | `Đã nhận <MÃ> tại bưu cục <TÊN>` | `Lỗi: Bưu cục phải từ 1 đến <n>`<br>`Lỗi: Mã bưu phẩm phải có dạng VP và 4 chữ số`<br>`Lỗi: Mã bưu phẩm đã có: <MÃ>`<br>`Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00`<br>`Lỗi: Giờ nhận không được sớm hơn bưu phẩm cuối của bưu cục (<giờ>)` |
| **3. Xem bảng kê chung** | Không cần nhập thêm | Danh sách `<stt>. <giờ> \| <mã>`<br>`Tổng <tổng> bưu phẩm, <số> phép so sánh` | (Không có bẫy nhập liệu) |
| **4. Xem bưu phẩm trong khung giờ** | `start_text`, `end_text` (`str`: `HH:MM`) | Danh sách `<stt>. <giờ> \| <mã>` | `Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00`<br>`Lỗi: Giờ bắt đầu không được muộn hơn giờ kết thúc`<br>`Không có bưu phẩm trong khung giờ này` |
| **5. Thoát** | `choice` (`str`: `"5"`) | `Tạm biệt!` (dừng chương trình) | — |
| **Sai menu chính** | `choice` (`str` khác `1..5`) | — | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

*Dữ liệu:* `offices` là list các cặp `(tên_bưu_cục, list (giờ_nhận, mã_bưu_phẩm))` đã xếp tăng dần theo giờ.

## 2. Luồng chương trình

1. Khởi tạo `offices = make_offices()`.
2. Lặp `while True`: in menu chính (`show_menu()`), đọc `choice = input("Chọn chức năng: ").strip()`.
   - **`1`**: Duyệt `offices`, in tên và số lượng bưu phẩm từng bưu cục.
   - **`2`**: Nhập `office_text`, `code`, `time_text` → gọi `add_parcel(...)` trong `try/except ValueError` (kiểm tra theo đúng thứ tự: số bưu cục → mã → giờ → giờ không sớm hơn bưu phẩm cuối). Hợp lệ thì in xác nhận, lỗi thì in `Lỗi: ...`.
   - **`3`**: Gọi `merge_all(offices)` → in danh sách bằng `show_rows(rows)` và tổng số bưu phẩm + số phép so sánh.
   - **`4`**: Nhập `start_text`, `end_text` → gọi `in_window(...)` trong `try/except ValueError`. Rỗng thì báo `Không có bưu phẩm trong khung giờ này`, có dữ liệu thì in bằng `show_rows(rows)`.
   - **`5`**: In `Tạm biệt!` rồi `break`.
   - **Khác**: In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

### Giải thuật
```text
Hàm merge_two(left, right):
    result = []; i = 0; j = 0; count = 0
    Trong khi i < len(left) và j < len(right):
        count += 1
        Nếu left[i][0] <= right[j][0]:
            result.append(left[i]); i += 1
        Ngược lại:
            result.append(right[j]); j += 1
    Nối phần còn lại left[i:] và right[j:] vào result
    Trả về (result, count)

Hàm merge_all(offices):
    result = []; total_count = 0
    Với mỗi (_, parcels) trong offices:
        result, count = merge_two(result, parcels)
        total_count += count
    Trả về (result, total_count)
```

### Lưu đồ
```text
Bắt đầu -> result = [], total_count = 0
  -> [Còn bưu cục chưa trộn?] --(Không)--> Trả về (result, total_count)
        | (Có)
  -> Lấy parcels của bưu cục kế tiếp
  -> Gọi merge_two(result, parcels):
       i = 0, j = 0, count = 0
       -> [i < len(left) và j < len(right)?] --(Không)--> Nối left[i:], right[j:]
             | (Có)                                       -> total_count += count
       -> count += 1                                      -> Quay lại kiểm tra bưu cục
       -> [left[i][0] <= right[j][0]?]
            |--(Có)--> thêm left[i], i += 1  (quay lại while)
            |--(Không)-> thêm right[j], j += 1 (quay lại while)
```

### Chạy tay trên `make_offices()`
- **Bước 1 — Trộn `[]` và Cầu Giấy** (`[(07:10, VP1001), (08:40, VP1004), (10:05, VP1007)]`):
  Không vào vòng lặp `while` → **`0` phép so sánh**.
  `result` = `[VP1001(07:10), VP1004(08:40), VP1007(10:05)]`.
- **Bước 2 — Trộn `result` và Hà Đông** (`[(07:10, VP1002), (09:00, VP1005)]`):
  So sánh: `07:10<=07:10` (chọn VP1001), `08:40>07:10` (chọn VP1002), `08:40<=09:00` (chọn VP1004), `10:05>09:00` (chọn VP1005), nối `VP1007` → **`4` phép so sánh**.
  `result` = `[VP1001(07:10), VP1002(07:10), VP1004(08:40), VP1005(09:00), VP1007(10:05)]`.
- **Bước 3 — Trộn `result` và Long Biên** (`[(06:55, VP1003), (08:40, VP1006), (11:30, VP1008)]`):
  So sánh: `07:10>06:55` (VP1003), `07:10<=08:40` (VP1001), `07:10<=08:40` (VP1002), `08:40<=08:40` (VP1004), `09:00>08:40` (VP1006), `09:00<=11:30` (VP1005), `10:05<=11:30` (VP1007), nối `VP1008` → **`7` phép so sánh**.

**Kết quả:** `["VP1003", "VP1001", "VP1002", "VP1004", "VP1006", "VP1005", "VP1007", "VP1008"]`, tổng **`0 + 4 + 7 = 11` phép so sánh**.

## 4. Quy định cùng giờ

Trong `merge_two(left, right)` dùng dấu **`<=`** (`left[i][0] <= right[j][0]`):
- Khi hai bưu phẩm có cùng giờ nhận, phần tử ở **`left`** luôn được lấy trước.
- Vì `merge_all` trộn lần lượt từ bưu cục đầu đến cuối (`result` luôn chứa các bưu cục đứng trước), nên bưu phẩm của **bưu cục đứng trước trong danh sách luôn đi trước** (đảm bảo tính ổn định / *stable*).
- Ví dụ: cùng `07:10` thì `VP1001` (Cầu Giấy) trước `VP1002` (Hà Đông); cùng `08:40` thì `VP1004` (Cầu Giấy) trước `VP1006` (Long Biên).

## 5. Chi phí khi có k bưu cục

Giả sử có $k$ bưu cục, mỗi bưu cục có $m$ bưu phẩm (tổng $N = k \cdot m$ bưu phẩm):
- **Trộn lần lượt (như `merge_all` hiện tại):**
  - Lần thứ $r$ trộn danh sách dài $(r-1)m$ với danh sách dài $m$, tốn tối đa khoảng $r \cdot m$ bước.
  - Tổng chi phí: $\sum_{r=1}^{k} r \cdot m = O(m \cdot k^2) = O(N \cdot k)$.
  - Bộ nhớ phụ: $O(N)$ để tạo list mới mà không sửa dữ liệu gốc.
- **Nhận xét khi `k` lớn:** Trộn lần lượt sẽ kém dần theo $k$ (vì các phần tử ở bưu cục đầu bị quét lặp lại gần $k$ lần). Nếu muốn tối ưu hơn cho $k$ lớn, có thể dùng trộn chia để trị theo cặp (giảm còn $O(N \log k)$).
