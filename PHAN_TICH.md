# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem kho | Không nhập thêm; nhận danh sách `books` gồm các list `[mã, tên, tồn, giá]`. | In từng đầu sách theo thứ tự kho, có số thứ tự; cuối cùng in `Tổng: <a> đầu sách, <b> cuốn, trị giá <c>`. | Nếu kho rỗng: `Kho sách đang trống.` |
| 2. Nhập sách | `code`, `title`, `price_text`, `qty_text` là chuỗi nhập từ bàn phím. Nếu mã đã có thì chỉ cần `code` và `qty_text`. | Mã cũ: báo tên và tồn hiện tại, cộng số lượng nhập thêm, in `Đã cộng thêm sách. Tồn mới: <n>.` Mã mới: thêm cuối kho, in `Đã thêm sách mới <MÃ>. Kho có <n> đầu sách.` | Số lượng sai: `Lỗi: Số lượng phải là số nguyên dương`. Mã trống: `Lỗi: Mã sách không được để trống`. Mã trùng: `Lỗi: Mã sách <MÃ> đã có trong kho`. Tên trống: `Lỗi: Tên sách không được để trống`. Giá sai: `Lỗi: Giá bán phải là số nguyên dương`. Khi dữ liệu sai, kho không đổi. |
| 3. Bán sách | `code` và `qty_text` là chuỗi. | Trừ đúng số cuốn khỏi tồn và in `Đã bán. <Tên sách> còn <n> cuốn.` Bán bằng đúng tồn được phép và tồn còn 0. | Mã không có: `Lỗi: Mã sách <MÃ> không có trong kho`. Số lượng sai: `Lỗi: Số lượng phải là số nguyên dương`. Bán vượt tồn: `Lỗi: Không đủ sách: còn <n> cuốn`. Các lỗi không làm đổi tồn. |
| 4. Top 3 | Không nhập thêm; nhận danh sách `books`. | In `Top 3 sách tồn nhiều nhất:` rồi tối đa 3 sách có tồn cao nhất; nếu bằng tồn thì giữ thứ tự xuất hiện trong kho. | Kho rỗng: `Kho sách đang trống.` Việc xem top không thay đổi thứ tự kho. |
| Menu | Chuỗi lựa chọn `1` đến `5`. | Gọi chức năng tương ứng. Chọn `5` in `Đã đóng sổ kho. Hẹn gặp lại!` và kết thúc. | Lựa chọn khác `1`–`5`, kể cả chữ hoặc chuỗi rỗng: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi hiện menu lại. |

## 2. Luồng chương trình

1. `main()` tạo kho ban đầu bằng `make_books()`; hàm này trả về bản sao nên thao tác không làm thay đổi dữ liệu mẫu gốc.
2. Lặp: in menu, nhận lựa chọn và xử lý một chức năng. Khi thao tác nhập/bán gặp `ValueError`, menu bắt lỗi, in `Lỗi: ...`, giữ chương trình chạy tiếp.
3. **Xem kho:** duyệt danh sách theo thứ tự hiện tại, định dạng mỗi dòng bằng `format_book()`, sau đó dùng `stock_summary()` để in số đầu sách, tổng số cuốn và tổng giá trị tồn.
4. **Nhập sách:** chuẩn hóa mã bằng cách bỏ khoảng trắng hai đầu và đổi thành chữ hoa. Nếu tìm thấy mã bằng `find_book()`, chỉ hỏi số lượng và dùng `add_stock()` để cộng dồn. Nếu chưa có, hỏi tên, giá, số lượng rồi gọi `add_book()`. `add_book()` kiểm tra toàn bộ dữ liệu trước khi append, nên lỗi không để lại sách mới hoặc thay đổi kho.
5. **Bán sách:** gọi `sell_book()`. Hàm tìm mã, kiểm tra số lượng nguyên dương và kiểm tra tồn đủ trước khi trừ kho.
6. **Top 3:** gọi `top_stock(books, 3)` và in kết quả. Hàm tạo danh sách sắp xếp riêng, không sắp xếp trực tiếp `books`.
7. Khi chọn `5`, in lời chào kết thúc và thoát vòng lặp.

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

Không sắp xếp trực tiếp `books` vì như vậy thứ tự kho gốc sẽ bị thay đổi sau khi nhân viên chỉ xem danh sách top. Thứ tự kho cần được giữ ổn định cho các lần xem, nhập, bán và đối chiếu.

Cách triển khai dùng `sorted(books, key=lambda book: book[2], reverse=True)[:k]`. `sorted()` tạo một danh sách mới, không sửa danh sách gốc. Thuật toán sắp xếp ổn định nên các sách có cùng số lượng tồn vẫn giữ thứ tự ban đầu. Sau đó lấy tối đa `k` phần tử đầu.

Với `n` đầu sách, danh sách sắp xếp mới chứa tối đa `n` tham chiếu đến các đầu sách, vì vậy bộ nhớ phụ là **O(n)**. Lát cắt kết quả tạo thêm tối đa `k` phần tử; tổng vẫn là O(n) (với top 3, phần này là O(1)). Các list con chứa thông tin sách không bị sao chép.

## 4. Big-O

Gọi `n` là số đầu sách trong kho.

| Chức năng / thao tác | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem kho (`show_books`, `stock_summary`) | O(n) | Duyệt n đầu sách để in từng dòng và tính tổng số cuốn, tổng giá trị tồn. |
| 2. Nhập sách đã có (`find_book` + `add_stock`) | O(n) | Tìm mã có thể phải duyệt toàn bộ n đầu sách; cộng tồn sau khi tìm thấy là O(1). |
| 2. Nhập sách mới (`find_book` + `add_book`) | O(n) | Kiểm tra mã trùng bằng tìm kiếm tuyến tính O(n); kiểm tra số liệu và append là O(1) trung bình. |
| 3. Bán sách (`sell_book`) | O(n) | Tìm mã bằng duyệt tuyến tính O(n); kiểm tra và trừ tồn là O(1). |
| 4. Top 3 (`top_stock`) | O(n log n) | Sắp xếp bản sao danh sách n đầu sách; lấy 3 phần tử đầu là O(1) với k = 3. |

Các hàm nghiệp vụ trong `kho_sach.py` chỉ nhận dữ liệu và trả kết quả hoặc phát sinh `ValueError`; chúng không gọi `input()` hay `print()`. Phần nhập/xuất được đặt trong `main.py`.
