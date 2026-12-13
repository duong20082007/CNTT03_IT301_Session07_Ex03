# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 |Không cần nhập thêm |In từng dòng . <mã> |<trạng thái> |
| 2 |Mã đơn: str, số tiền: number |Thêm đơn trạng thái "MOI" vào cuối và in Đã nhận đơn <mã> (<tiền>) |Mã sai dạng PC + 4 chữ số in lỗi. Số tiền <= 0, thập phân, chữ, trống lỗi |
| 3 |Mã đơn: str |Chuyển mọi đơn mã đó đang "MOI" sang "HUY" và in Đã hủy đơn |Không có đơn mã đó đang "MOI" in lỗi|
| 4 |Lựa chọn thao tác phụ: str |Chọn 1: Đã bỏ đơn hủy. Chọn 2: Đã gộp đơn trùng. Chọn 3: Đã đảo thứ tự danh sách |Danh sách rỗng hoặc 1 đơn: không lỗi, đảo 1 đơn giữ nguyên. Chỉ gộp đơn trùng liền nhau. Nhập sai menu phụ in Lựa chọn không hợp lệ |
| Menu |Lựa chọn chức năng: str |Chạy chức năng tương ứng; chọn 5 thì in ... và thoát |Nhập ngoài 1-5 in Lựa chọn không hợp lệ, và hỏi lại |

## 2. Luồng chương trình
1. Khởi tạo danh sách 9 đơn mẫu ban đầu bằng make_orders().
2. Bắt đầu vòng lặp vô hạn (while True) để in menu 5 chức năng và đọc lựa chọn từ bàn phím.
3. Kiểm tra lựa chọn:
    - Chọn 1: Nếu danh sách rỗng thì in Chưa có đơn nào ngược lại duyệt qua danh sách in từng đơn và tổng số đơn.
    - Chọn 2: Đọc mã đơn và số tiền, gọi add_order(). Nếu hợp lệ thì thêm đơn mới vào cuối; nếu sai định dạng thì bắt ValueError và in Lỗi ...
    - Chọn 3: Đọc mã đơn, gọi cancel_order() để chuyển tất cả đơn "MOI" trùng mã sang "HUY" nếu không có đơn chờ nào thì bắt ValueError và in Lỗi ...
    - Chọn 4: Hiển thị menu phụ 3 thao tác và gọi hàm xử lý tại chỗ tương ứng; nhập sai thì in Lựa chọn không hợp lệ
    - Chọn 5: In thông báo chốt danh sách và thoát vòng lặp 
    - Nhập sai: In thông báo nhắc nhập lại và quay về bước 2.

## 3. Chạy tay compact

| Chỉ số đọc | Chỉ số ghi | Danh sách mã sau bước | Số lần gán |
|---|---|---|---|
| 0 |0 -> 1 |[PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006] |0 (read_idx == write_idx, giữ nguyên) |
| 1 |1 |[PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006] |0 (bỏ qua đơn HUY) |
| 2 |1 -> 2 |[PC1001, PC1003, PC1002, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006] |2 (đổi chỗ vị trí 1 và 2) |
| 3 |2 -> 3 |[PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006] |4 (đổi chỗ vị trí 2 và 3) |
| 4 |3 |[PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006] |4 (bỏ qua đơn HUY) |
| 5 |3 -> 4 |[PC1001, PC1003, PC1003, PC1005, PC1004, PC1002, PC1005, PC1005, PC1006] |6 (đổi chỗ vị trí 3 và 5) |
| 6 |4 -> 5 |[PC1001, PC1003, PC1003, PC1005, PC1005, PC1002, PC1004, PC1005, PC1006] |8 (đổi chỗ vị trí 4 và 6) |
| 7 |5 -> 6 |[PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1004, PC1002, PC1006] |10 (đổi chỗ vị trí 5 và 7) |
| 8 |6 -> 7 |[PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006, PC1002, PC1004] |12 (đổi chỗ vị trí 6 và 8) |

## 4. remove trong vòng lặp và dồn tại chỗ

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| remove trong vòng lặp |Mỗi lần gọi remove() phải duyệt tìm và dồn toàn bộ phần tử phía sau sang trái với k đơn hủy trên n đơn, tổng số phần tử bị dịch lên tới khoảng k * (n - k/2) |O(n^2) |
| Dồn tại chỗ |Mỗi phần tử chỉ được xét đúng 1 lần bằng hai con trỏ read_idx và write_idx; số lần gán tối đa không quá 2n |O(n) |
