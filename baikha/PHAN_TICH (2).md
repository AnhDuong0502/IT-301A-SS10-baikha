# Phân tích và thiết kế: kiểm tra thẻ định dạng

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `check_tags` | `text` (`str`): mô tả sản phẩm có thể chứa thẻ `<ten>`, `</ten>`, `<ten/>` hoặc ký tự `<` thường | `None` (kể cả chuỗi rỗng `""`, không có thẻ, thẻ `<br/>`, `<B>...</b>`, `Giá < 100k`, 20.000 thẻ lồng nhau) | Chuỗi (`str`) mô tả **lỗi đầu tiên**:<br>• Bẫy 1 (lồng sai): `Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8`<br>• Bẫy 2 (thừa đóng): `Thẻ </u> ở vị trí 12 không có thẻ mở`<br>• Bẫy 3 (chưa đóng gặp thẻ đóng ngoài): `Thẻ </ul> ở vị trí 28 không khớp với <li> ở vị trí 15`; hoặc hết chuỗi còn thẻ mở: `Thẻ <i> ở vị trí 8 chưa đóng`<br>• Bẫy 4 (`<br/>`, `<B>...</b>`) và Bẫy 5 (20.000 thẻ): `None` |
| `review_message` | `text` (`str`): mô tả sản phẩm | `"Hợp lệ (<số thẻ> thẻ)."` (đếm mọi thẻ hợp lệ kể cả thẻ tự đóng `<br/>`, hoặc `0 thẻ` nếu không có thẻ) | `"Từ chối: <dòng lỗi từ check_tags>"` |

## 2. Ngăn xếp lưu gì; chạy tay

Mỗi phần tử trong ngăn xếp `stack` lưu một tuple `(open_pos, open_name)`:
- `open_pos` (`int`): chỉ số của dấu `<` khi thẻ mở xuất hiện (để in `ở vị trí ...`).
- `open_name` (`str`): tên thẻ đã đưa về chữ thường bằng `.lower()` (để khớp không phân biệt hoa thường như `<B>` với `</b>` và in tên thẻ mở dạng chữ thường theo đúng yêu cầu).

Chạy tay với `<b>Giảm <i>50%</b></i>`:

| Thẻ (vị trí) | Hành động | Ngăn xếp sau thẻ |
|---|---|---|
| `<b>` (vị trí 0) | Thẻ mở → push `(0, "b")` | `[(0, "b")]` |
| `<i>` (vị trí 8) | Thẻ mở → push `(8, "i")` | `[(0, "b"), (8, "i")]` |
| `</b>` (vị trí 14) | Thẻ đóng `"b"` → pop `(8, "i")`, `"i" != "b"` → dừng ngay | Trả về `"Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8"` |
| `</i>` (vị trí 18) | Không xét tiếp vì đã trả về lỗi đầu tiên | — |

## 3. Ba kiểu sai và ba thông báo

So sánh với bài toán kiểm tra dấu ngoặc ở Lesson 02:

| Kiểu sai (Lesson 02) | Trường hợp ở thẻ Tiki | Thông báo lỗi của `check_tags` |
|---|---|---|
| Dấu đóng khác loại với dấu mở ở đỉnh ngăn xếp | Thẻ đóng `</x>` không trùng tên với thẻ mở `<y>` trên đỉnh ngăn xếp (hoặc thẻ `<y>` bị bỏ quên chưa đóng trước khi đóng thẻ bao ngoài) | `Thẻ </x> ở vị trí <pos> không khớp với <y> ở vị trí <open_pos>` |
| Gặp dấu đóng khi ngăn xếp rỗng | Có thẻ đóng `</x>` nhưng chưa có thẻ mở nào đang chờ đóng | `Thẻ </x> ở vị trí <pos> không có thẻ mở` |
| Duyệt hết chuỗi nhưng ngăn xếp chưa rỗng | Kết thúc mô tả vẫn còn một hoặc nhiều thẻ mở chưa được đóng | `Thẻ <y> ở vị trí <open_pos> chưa đóng` |

**Phản biện cách chỉ đếm số lượng thẻ mở/đóng theo tên:** Cách đếm sẽ **sai** với mô tả `"</b><b>"` hoặc `"<b><i></b></i>"`. Ví dụ `"<b><i></b></i>"` có đúng 1 `<b>`, 1 `</b>`, 1 `<i>`, 1 `</i>` (số lượng mở và đóng của từng tên bằng nhau) nhưng thứ tự lồng sai làm trang sản phẩm bị lệch, trong khi ngăn xếp bắt chính xác lỗi tại `</b>` ở vị trí 6.

**Nếu sau này cho phép thuộc tính trong thẻ (ví dụ `<a href=...>`):**
- **Phần phải đổi:** Hàm `find_tags(text)` (cần cho phép khoảng trắng, dấu `=`, `"`, đường dẫn... bên trong `<...>` thay vì chỉ `core.isalpha()`, đồng thời trích xuất phần tên thẻ đứng ngay sau `<` hoặc `</` trước khoảng trắng đầu tiên).
- **Phần giữ nguyên:** Toàn bộ logic ngăn xếp trong `check_tags` (vẫn chỉ push/pop `(pos, tag_name)` bằng chữ thường, bỏ qua thẻ kết thúc bằng `/>`) và hàm `review_message` đều giữ nguyên.

## 4. Thẻ chưa đóng: báo thẻ nào

Khi hết mô tả mà ngăn xếp vẫn còn nhiều thẻ chưa đóng, cần báo **thẻ mở sau cùng** (phần tử ở đỉnh ngăn xếp `stack[-1]`) vì:
1. Thẻ mở sau cùng nằm ở lớp trong cùng — chính là nơi người bán quên đóng gần vị trí hiện tại nhất (ví dụ `"<b>Hàng <i>mới"` thì `<i>` ở vị trí 8 phải được đóng thành `</i>` trước khi có thể đóng `</b>`).
2. Thẻ này nằm ngay tại đỉnh ngăn xếp nên truy cập trực tiếp trong $O(1)$.

## 5. Bộ dữ liệu thử

| Mô tả | Kết quả mong đợi (`review_message`) | Kết quả chạy thật (`py kiem_tra_the.py`) |
|---|---|---|
| `"<b>Tai nghe</b> <i>chống ồn</i><br/>Pin <b>30 giờ</b>"` | `"Hợp lệ (7 thẻ)."` | `"Hợp lệ (7 thẻ)."` |
| `"<b>Giảm <i>50%</b></i>"` | `"Từ chối: Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8"` | `"Từ chối: Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8"` |
| `"Giá < 100k, </u>bảo hành 12 tháng"` | `"Từ chối: Thẻ </u> ở vị trí 12 không có thẻ mở"` | `"Từ chối: Thẻ </u> ở vị trí 12 không có thẻ mở"` |
| `"<ul><li>Màu đen<li>Màu trắng</ul>"` | `"Từ chối: Thẻ </ul> ở vị trí 28 không khớp với <li> ở vị trí 15"` | `"Từ chối: Thẻ </ul> ở vị trí 28 không khớp với <li> ở vị trí 15"` |
| `"<b>Hàng <i>mới"` | `"Từ chối: Thẻ <i> ở vị trí 8 chưa đóng"` | `"Từ chối: Thẻ <i> ở vị trí 8 chưa đóng"` |
| `"<B>Hàng chính hãng</b>"` | `"Hợp lệ (2 thẻ)."` | `"Hợp lệ (2 thẻ)."` |
| `"<b>" * 20000 + "x" + "</b>" * 20000` | `"Hợp lệ (40000 thẻ)."` | `"Hợp lệ (40000 thẻ)."` |
| `"Không có thẻ nào"` | `"Hợp lệ (0 thẻ)."` | `"Hợp lệ (0 thẻ)."` |

## 6. Độ phức tạp

Gọi $n = \text{len}(\text{text})$ là độ dài mô tả và $t$ là số thẻ tìm được ($t \le n/3$):
- **Thời gian:** $O(n)$ (chi tiết là $O(n + t)$): `find_tags(text)` duyệt qua mỗi ký tự trong `text` đúng một lần ở $O(n)$, sau đó `check_tags` duyệt qua $t$ thẻ, mỗi thẻ chỉ tốn $O(1)$ cho thao tác `append`/`pop` trên `stack`. Không dùng đệ quy nên chạy an toàn với 20.000 thẻ lồng sâu.
- **Bộ nhớ phụ:** $O(t)$ (tối đa $O(n)$ trong trường hợp xấu nhất khi toàn chuỗi là thẻ mở lồng nhau) để lưu danh sách `tags` từ `find_tags` và ngăn xếp `stack` chứa tối đa $t$ thẻ mở.
