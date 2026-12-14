# Phân tích và thiết kế: quầy thuốc Long Châu

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không cần nhập | In từng thuốc theo số thứ tự rồi dòng: Đang lưu <size>/<capacity> ô, đã chép <copies> lần | Ô trống (None) không được in ra nhờ items() chỉ lấy size phần tử đầu |
| 2 | Mã thuốc (str), tên thuốc (str), số hộp (str -> int) | Mã mới: Đã thêm mới <MÃ>: còn <n> hộp.; mã đã có: Đã cộng thêm <MÃ>: còn <n> hộp. | Lỗi: Mã thuốc phải có dạng LC và 3 chữ số / Lỗi: Số hộp phải là số nguyên dương / Lỗi: Tên thuốc không được để trống (quầy giữ nguyên) |
| 3 | Mã thuốc (str) | Vị trí <i>: <tên>, còn <n> hộp (so sánh <k> mã). | Không có in: Không có thuốc này (so sánh <k> mã). (gõ chữ thường hoặc thừa dấu cách vẫn tìm được) |
| 4 | Mã thuốc (str), số hộp bán (str -> int) | Đã bán <MÃ>: còn <n> hộp. (bán hết thì còn 0 hộp) | Lỗi: Không có thuốc <MÃ> / Lỗi: Số hộp phải là số nguyên dương / Lỗi: Không đủ hàng: còn <n> hộp (quầy giữ nguyên) |
| Menu | Lựa chọn 1-5 (str) | Chạy đúng chức năng; chọn 5 in Đã đóng quầy. Chúc sức khỏe! rồi dừng | Nhập sai (chữ, số ngoài 1-5, Enter trống) in: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. rồi hỏi lại |

## 2. Luồng chương trình

1. Khởi tạo quầy thuốc ban đầu bằng make_shelf() (có sẵn 3 thuốc mẫu, copies và checks bằng 0).
2. Chạy vòng lặp while True:
   - In menu chính 1-5 và đọc lựa chọn người dùng.
   - Chọn 1: gọi show_shelf() để in các thuốc từ shelf.items() và thống kê size/capacity, copies.
   - Chọn 2: nhập mã, tên, số hộp rồi gọi receive(). Nếu hợp lệ thì in kết quả đã thêm mới hoặc đã cộng thêm; nếu có ValueError thì in "Lỗi: <thông báo>", quầy giữ nguyên.
   - Chọn 3: nhập mã, ghi lại checks trước và sau khi gọi shelf.find(code) để tính số mã đã so sánh trong lượt này, rồi in vị trí (đếm từ 1) hoặc báo không có.
   - Chọn 4: nhập mã và số hộp bán, gọi sell() để kiểm tra và trừ số hộp; lỗi thì in "Lỗi: <thông báo>".
   - Chọn 5: in lời chào rồi break để thoát.
   - Nhập khác 1-5: báo lựa chọn không hợp lệ rồi quay lại menu.

## 3. Mảng động khi thêm 1 đến 9 thuốc

Bắt đầu từ DrugArray rỗng (capacity = 1, size = 0, copies = 0):

| Lần thêm | size | capacity | copies |
|---|---|---|---|
| 1 | 1 | 1 | 0 |
| 2 | 2 | 2 | 1 |
| 3 | 3 | 4 | 3 |
| 4 | 4 | 4 | 3 |
| 5 | 5 | 8 | 7 |
| 6 | 6 | 8 | 7 |
| 7 | 7 | 8 | 7 |
| 8 | 8 | 8 | 7 |
| 9 | 9 | 16 | 15 |

Tổng số lần chép khi thêm n thuốc: nếu n nằm trong khoảng (2^(k-1), 2^k] thì tổng số lần chép là 1 + 2 + 4 + ... + 2^(k-1) = 2^k - 1, luôn nhỏ hơn 2n (ví dụ 9 thuốc chép 15 lần, 100.000 thuốc chép 131.071 lần).

Vì sao thêm vào cuối vẫn nhanh tính trung bình: cộng cả n lần ghi phần tử mới và dưới 2n lần chép khi mở rộng thì tổng chi phí cho n lần thêm nhỏ hơn 3n bước. Chia đều cho n lần thêm thì trung bình mỗi lần chỉ tốn chưa tới 3 bước, tức là O(1) khấu hao.

## 4. Tìm theo mã và Big-O

Số lần so sánh của `find` khi quầy có n thuốc:
- Mã ở đầu danh sách: 1 lần so sánh (tốt nhất).
- Mã ở cuối danh sách: n lần so sánh (xấu nhất).
- Mã không có trong quầy: n lần so sánh (xấu nhất).

| Thao tác | Big-O | Lý do |
|---|---|---|
| append (không đổi vùng) | O(1) | Ghi trực tiếp vào ô `_data[_size]` và tăng `_size` lên 1 |
| append (có đổi vùng) | O(n) | Tạo vùng lưu trữ gấp đôi và chép toàn bộ n phần tử đang có sang vùng mới (tính trung bình khấu hao là O(1)) |
| find | O(n) | Duyệt tuần tự từ đầu đến cuối mảng, trường hợp xấu nhất phải so sánh cả n mã |
| items | O(n) | Duyệt qua đúng `_size` phần tử đang lưu để tạo danh sách kết quả |
