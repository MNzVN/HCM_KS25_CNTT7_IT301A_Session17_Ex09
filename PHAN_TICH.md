# Phân tích và thiết kế: bộ sắp xếp kết quả tìm chuyến

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `merge_sort_by(items, key)` | `items`: `list` các phần tử; `key`: hàm trích khóa so sánh. | `list` mới được sắp xếp tăng dần theo `key(x)`, ổn định. | **Bẫy 2:** bằng khóa giữ nguyên thứ tự gốc. **Bẫy 3:** không sửa `items`, trả về list mới. **Bẫy 4:** `items` rỗng trả `[]`; `1` phần tử trả list mới chứa đúng phần tử đó. |
| `sort_trips(trips, criterion)` | `trips`: `list[tuple[str, str, int, float]]`; `criterion`: `str`. | `list` mới đã xếp theo tiêu chí (`giá tăng`, `giờ sớm`, `đánh giá cao`). | **Bẫy 1 (sai/khác kiểu):** `"  Giờ Sớm "` chuẩn hóa thành `"giờ sớm"`; sai trả `"Tiêu chí không hợp lệ: <tên đã chuẩn hóa>"`. **Bẫy 2, 3, 4, 5:** ổn định, không sửa gốc, `20.000` chuyến xong `< 2s`. |
| `summary(trips, criterion)` | `trips`: `list[tuple]`; `criterion`: `str`. | Chuỗi `"<tiêu chí>: <mã>, <mã>, ..."`. | **Bẫy 1:** tiêu chí sai trả `"Tiêu chí không hợp lệ: <tên đã chuẩn hóa>"`. **Bẫy 4:** `trips` rỗng trả `"Không có chuyến"`. |

## 2. Giải thuật `merge_sort_by` và lưu đồ

- **Các bước:**
  - **B1 (Điều kiện dừng):** Nếu `len(items) <= 1`, trả về bản chép `list(items)`.
  - **B2 (Chia):** Tính `mid = len(items) // 2`. Đệ quy gọi `left = merge_sort_by(items[:mid], key)` và `right = merge_sort_by(items[mid:], key)`.
  - **B3 (Trộn):** Khởi tạo `result = []`, `i = 0`, `j = 0`.
  - **B4:** Trong khi `i < len(left)` và `j < len(right)`:
    - Nếu `key(left[i]) <= key(right[j])` thì thêm `left[i]` vào `result`, tăng `i`.
    - Ngược lại thêm `right[j]` vào `result`, tăng `j`.
  - **B5:** Nối phần còn sót lại của `left[i:]` hoặc `right[j:]` vào cuối `result` rồi trả về `result`.

- **Dòng bảo đảm tính ổn định:**
  Chính là điều kiện **`if key(left[i]) <= key(right[j]):`** (dùng dấu `<=` thay vì `<`). Khi hai chuyến có cùng khóa, phần tử nằm ở nửa `left` (vốn mở bán trước trong list gốc) luôn được chọn đưa vào `result` trước.

- **Lưu đồ:**
```text
[Bắt đầu merge_sort_by(items, key)]
             |
             v
    <len(items) <= 1?> --Đúng--> [Trả về list(items)] --> [Kết thúc]
             | Sai
             v
     [mid = len(items) // 2]
             |
   +---------+---------+
   v                   v
[left = sort(items[:mid])]   [right = sort(items[mid:])]
   +---------+---------+
             v
  [_merge(left, right, key) dùng <=]
             |
             v
      [Trả về result] --> [Kết thúc]
```

## 3. Chiều giảm mà vẫn ổn định

- **Cách đổi dấu khóa (`key=lambda t: -t[3]`):**
  Chạy tay trên 3 chuyến cùng `4.6` điểm (`FT105`, `FT103`, `FT110`): khóa mới đều là `-4.6`. Nhờ phép trộn dùng `<=`, thứ tự vẫn giữ nguyên: **`FT105, FT103, FT110`**.
- **Cách xếp tăng rồi đảo ngược list kết quả (`[::-1]`):**
  Khi xếp tăng, 3 chuyến bằng điểm nằm đúng thứ tự `FT105, FT103, FT110`. Khi đảo ngược toàn bộ list, thứ tự bị lộn ngược thành **`FT110, FT103, FT105`** — **sai quy định ổn định** (chuyến mở bán sau lại lên trước).

## 4. Cây chia và các lần trộn (giá tăng)

Dữ liệu (ghi gọn `mã(giá)`): `[FT105(290), FT101(250), FT108(290), FT103(250), FT102(310), FT110(275)]`.

```text
Chia:
[FT105(290), FT101(250), FT108(290), FT103(250), FT102(310), FT110(275)]
               /                                      \
 [FT105(290), FT101(250), FT108(290)]    [FT103(250), FT102(310), FT110(275)]
        /                 \                      /                 \
  [FT105(290)]   [FT101(250), FT108(290)]  [FT103(250)]   [FT102(310), FT110(275)]
                     /          \                             /          \
              [FT101(250)]  [FT108(290)]               [FT102(310)]  [FT110(275)]

Trộn:
- Trộn [FT101(250)] & [FT108(290)] -> [FT101(250), FT108(290)]
- Trộn [FT105(290)] & [FT101(250), FT108(290)] -> [FT101(250), FT105(290), FT108(290)] (FT105 trước FT108 nhờ <=)
- Trộn [FT102(310)] & [FT110(275)] -> [FT110(275), FT102(310)]
- Trộn [FT103(250)] & [FT110(275), FT102(310)] -> [FT103(250), FT110(275), FT102(310)]
- Trộn cuối: [FT101(250), FT103(250), FT110(275), FT105(290), FT108(290), FT102(310)]
```

## 5. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `summary(TRIPS, "  Giờ Sớm ")` *(Bẫy 1)* | `"giờ sớm: FT101, FT108, FT102, FT103, FT110, FT105"` | Khớp hoàn toàn |
| `summary(TRIPS, " Rẻ ")` *(Bẫy 1)* | `"Tiêu chí không hợp lệ: rẻ"` | Khớp hoàn toàn |
| `summary(TRIPS, "đánh giá cao")` *(Bẫy 2)* | `"đánh giá cao: FT108, FT101, FT102, FT105, FT103, FT110"` | Khớp hoàn toàn |
| `ranked = sort_trips(trips, "giá tăng")` *(Bẫy 3)* | `trips` giữ nguyên và `ranked is not trips` | Khớp hoàn toàn |
| `summary([], "giờ sớm")` & `sort_trips([TRIPS[0]], "đánh giá cao")` *(Bẫy 4)* | `"Không có chuyến"` và `[TRIPS[0]]` | Khớp hoàn toàn |
| `20.000` chuyến ngẫu nhiên, `sort_trips(trips, "giá tăng")` *(Bẫy 5)* | Xong `< 2 giây`, khớp `sorted(trips, key=lambda t: t[2])` | Đạt chuẩn (`< 0.2s`) |

## 6. Độ phức tạp

- **Thời gian:** **$O(n \log n)$** trong mọi trường hợp (tốt nhất, trung bình, xấu nhất), vì mảng luôn được chia đôi đều tạo ra $\log_2 n$ tầng và mỗi tầng trộn hết $n$ phần tử.
- **Bộ nhớ phụ:** **$O(n)$** để lưu các mảng con và mảng `result` trong quá trình trộn.
- **So sánh với Insertion sort ở `n = 20.000`:**
  - **Merge sort:** số phép so sánh khoảng $n \log_2 n \approx 20{,}000 \times 14{,}3 \approx \mathbf{286{,}000}$ phép.
  - **Insertion sort (trường hợp xấu nhất):** $\frac{n(n-1)}{2} \approx \mathbf{200{,}000{,}000}$ phép (chậm hơn gần **700 lần**).