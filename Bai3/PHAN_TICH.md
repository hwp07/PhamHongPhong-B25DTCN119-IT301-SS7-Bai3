# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem danh sách đơn** | Không nhập thêm (đọc list `orders`) | Từng dòng `<i>. <mã> \| <trạng thái> \| <tiền>` và cuối cùng `Tổng: <n> đơn` | Danh sách rỗng (`[]`): in `Chưa có đơn nào.` |
| **2. Nhận đơn** | `code` (`str`), `amount_text` (`str`) | `Đã nhận đơn <MÃ> (<tiền>).` (thêm `[<MÃ>, "MOI", <tiền>]` vào cuối list) | Mã không đúng dạng `PC` + 4 chữ số: `Lỗi: Mã đơn phải có dạng PC và 4 chữ số`. Tiền không phải số nguyên dương ($\le 0$ hoặc chứa chữ): `Lỗi: Số tiền phải là số nguyên dương` |
| **3. Hủy đơn** | `code` (`str`) | `Đã hủy <k> đơn.` (đổi tất cả đơn có mã `<MÃ>` đang `"MOI"` sang `"HUY"`) | Không tồn tại mã hoặc các đơn trùng mã đều đã `"HUY"`: `Lỗi: Không có đơn <MÃ> đang chờ` |
| **4.1. Bỏ đơn hủy** | Chọn `1` (`str`) | `Đã bỏ <k> đơn hủy. Còn <n> đơn.` (giữ nguyên thứ tự các đơn `"MOI"`) | Danh sách toàn `"MOI"` hoặc rỗng: `Đã bỏ 0 đơn hủy. Còn <n> đơn.` |
| **4.2. Gộp đơn trùng** | Chọn `2` (`str`) | `Đã gộp <k> đơn trùng. Còn <n> đơn.` (giữ đơn đầu mỗi cụm trùng liền kề) | Các đơn trùng nhưng không liền nhau (`A, B, A`) hoặc list rỗng / 1 phần tử: `Đã gộp 0 đơn trùng. Còn <n> đơn.` |
| **4.3. Đảo thứ tự** | Chọn `3` (`str`) | `Đã đảo thứ tự danh sách.` (hoán đổi tại chỗ từ hai đầu vào giữa) | List rỗng hoặc 1 phần tử: giữ nguyên danh sách, vẫn báo `Đã đảo thứ tự danh sách.` |
| **Menu chính / Menu phụ** | `choice` (`str`), `sub_choice` (`str`) | Thực thi chức năng tương ứng; chọn `5` in `Đã chốt danh sách đơn. Tạm biệt!` và thoát | Menu chính ngoài `1-5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`. Menu phụ ngoài `1-3`: `Lựa chọn không hợp lệ.` |

## 2. Luồng chương trình

1. Khởi tạo `orders = make_orders()` gồm 9 đơn mẫu.
2. Bắt đầu vòng lặp vô hạn `while True`:
   - Gọi `show_menu()` để hiển thị 5 chức năng.
   - Đọc chuỗi lựa chọn từ người dùng, loại bỏ khoảng trắng thừa (`strip()`).
   - **Nếu chọn `1`**: gọi `show_orders(orders)` duyệt qua từng phần tử bằng `enumerate(..., 1)` để định dạng tiền tệ và in ra.
   - **Nếu chọn `2`**: nhập `code` và `amount_text`; gọi `add_order()` trong khối `try...except ValueError` để bắt lỗi định dạng mà không làm dừng chương trình.
   - **Nếu chọn `3`**: nhập `code`; gọi `cancel_order()` trong khối `try...except ValueError`.
   - **Nếu chọn `4`**: gọi `clean_menu(orders)` hiển thị menu phụ (`1`, `2`, `3`), gọi hàm xử lý tại chỗ tương ứng (`drop_cancelled`, `merge_duplicates`, `reverse_in_place`).
   - **Nếu chọn `5`**: in lời chào tạm biệt và dùng `break` thoát vòng lặp.
   - **Trường hợp khác**: báo lựa chọn không hợp lệ và quay lại đầu vòng lặp.

## 3. Chạy tay compact

Danh sách mã ban đầu (9 phần tử): `["PC1001"(MOI), "PC1002"(HUY), "PC1003"(MOI), "PC1003"(MOI), "PC1004"(HUY), "PC1005"(MOI), "PC1005"(MOI), "PC1005"(MOI), "PC1006"(MOI)]`.

Sử dụng kỹ thuật hoán đổi `orders[write_idx], orders[read_idx] = orders[read_idx], orders[write_idx]` khi `orders[read_idx]` là `"MOI"` và `read_idx != write_idx` (mỗi lần hoán đổi tính 2 lần gán phần tử vào list):

| Chỉ số đọc (`read_idx`) | Chỉ số ghi (`write_idx` sau bước) | Danh sách mã sau bước | Số lần gán tích lũy |
|---|---|---|---|
| `0` (`PC1001` - MOI) | `1` (trùng vị trí, không đổi chỗ) | `PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006` | `0` |
| `1` (`PC1002` - HUY) | `1` (bỏ qua) | `PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006` | `0` |
| `2` (`PC1003` - MOI) | `2` (đổi chỗ idx 1 và 2) | `PC1001, PC1003, PC1002, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006` | `2` |
| `3` (`PC1003` - MOI) | `3` (đổi chỗ idx 2 và 3) | `PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006` | `4` |
| `4` (`PC1004` - HUY) | `3` (bỏ qua) | `PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006` | `4` |
| `5` (`PC1005` - MOI) | `4` (đổi chỗ idx 3 và 5) | `PC1001, PC1003, PC1003, PC1005, PC1004, PC1002, PC1005, PC1005, PC1006` | `6` |
| `6` (`PC1005` - MOI) | `5` (đổi chỗ idx 4 và 6) | `PC1001, PC1003, PC1003, PC1005, PC1005, PC1002, PC1004, PC1005, PC1006` | `8` |
| `7` (`PC1005` - MOI) | `6` (đổi chỗ idx 5 và 7) | `PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1004, PC1002, PC1006` | `10` |
| `8` (`PC1006` - MOI) | `7` (đổi chỗ idx 6 và 8) | `PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006, PC1002, PC1004` | `12` |

Kết thúc vòng lặp: hàm trả về `(7, 12)`.

## 4. remove trong vòng lặp và dồn tại chỗ

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| `remove` trong vòng lặp | Mỗi lần gọi `remove()` phải dò tìm từ đầu mảng và dịch trái toàn bộ phần tử đứng sau vị trí bị xóa. Nếu có $k$ đơn hủy phân bố đều trong $n$ phần tử, tổng số lượt dịch chuyển xấp xỉ $\frac{k \cdot n}{2}$ (với $n = 200.000, k = 100.000$ thì lên tới $\approx 10^{10}$ phép dịch). | $O(n^2)$ |
| Dồn tại chỗ | Mỗi phần tử `"MOI"` được ghi đè trực tiếp vào đúng vị trí cuối cùng (`write_idx`) tối đa 1 lần duy nhất (tối đa $n - k$ phép gán), không dịch chuyển dây chuyền các phần tử phía sau. | $O(n)$ |

**Vì sao `del orders[write_idx:]` ở cuối chỉ chạy một lần là chấp nhận được?**
- Trong Python, `list` được cài đặt dưới dạng mảng động chứa các con trỏ tham chiếu (dynamic array of pointers).
- Lệnh `del orders[write_idx:]` cắt bỏ phần đuôi tính từ chỉ số `write_idx` đến hết danh sách nên **không có bất kỳ phần tử nào phía sau phải dịch chuyển sang trái** để lấp chỗ trống.
- Thao tác này chỉ giải phóng các tham chiếu ở phần đuôi và cập nhật lại kích thước (`ob_size`) của `list` trong một lần duy nhất với chi phí tuyến tính $O(k)$ (thực tế chỉ mất vài micro-giây cho $100.000$ con trỏ), đảm bảo tổng thời gian toàn hàm `drop_cancelled` vẫn giữ nguyên độ phức tạp $O(n)$ và hoàn thành trong vài chục mili-giây.