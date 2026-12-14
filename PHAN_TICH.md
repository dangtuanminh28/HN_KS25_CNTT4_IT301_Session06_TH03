# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không có | In danh sách chi tiết đơn, tổng đơn | Bẫy 3: "Chưa có đơn nào" |
| 2 | mã(str), số tiền(int)| Thêm đơn mới, trạng thái "MOI" và thông báo thêm thành công| Bẫy 5: <br> - Nhập sai mã đơn: "Mã đơn phải có dạng PC và 4 chữ số" <br> - Số tiền âm: "Số tiền phải là số nguyên dương"|
| 3 | mã(str) | In ra "Đã hủy 1 đơn" và chuyển trạng thái "MOI" -> "HUY"|  In ra "Không có đơn <MÃ> đang chờ" |
| 4 | choice_mini(str) | Menu phụ: <br> - Chức năng 1: "Đã bỏ <k> đơn hủy. Còn <n> đơn" <br> - Chức năng 2: "Đã gộp <k> đơn trùng. Còn <n> đơn" <br> - Chức năng 3: "Đã đảo thứ tự danh sách."| Bẫy 3: "Chưa có đơn nào" <br> Nhập sai chức năng: "Lựa chọn không hợp lệ."|
| 5 | Không có | In ra "Đã chốt danh sách đơn. Tạm biệt!"| In ra ""Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5." |


## 2. Luồng chương trình
- Tạo orders bằng make_orders(), rồi lặp: in menu, đọc lựa chọn
- Lựa chọn 1: show_orders hiển thị chi tiết đơn, tổng đơn
- Lựa chọn 2: hỏi mã và số tiền, kiểm tra mã trước rồi số tiền, đúng thì thêm đơn
- Lựa chọn 3: hỏi mã, nếu không có đơn đang MOI thì in lỗi, ngược lại hủy
- Lựa chọn 4: danh sách rỗng thì in "Chưa có đơn nào."; ngược lại in menu phụ, 1.drop_cancelled, 2.merge_duplicates, 3.reverse_in_place, còn lại "Vui lòng nhập (1-3)!"
- Lựa chọn 5: thông báo thoát và dừng. Lựa chọn khác: in ""Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5." rồi hỏi lại
- Các hàm dọn đều sửa chính list orders tại chỗ, nên kết quả trả về ở chức năng 1
## 3. Chạy tay compact

| Chỉ số đọc | Chỉ số ghi | Danh sách mã sau bước | Số lần gán |
|---|---|---|---|
| 0 (1001, MOI)	| 1 | 1001,1002H, 1003, 1003, 1004H, 1005, 1005, 1005, 1006 | 0
| 1 (1002, HUY) | 1 | không đổi | 0
| 2 (1003, MOI) | 2 | 1001, 1003, 1002H, 1003, 1004H, 1005, 1005, 1005, 1006 | 2
| 3 (1003, MOI) | 3 | 1001, 1003, 1003, 1002H, 1004H, 1005, 1005, 1005, 1006 | 4
| 4 (1004, HUY) | 3 | không đổi	| 4
| 5 (1005, MOI) | 4 | 1001, 1003, 1003, 1005, 1004H, 1002H, 1005, 1005, 1006 | 6
| 6 (1005, MOI) | 5 | 1001, 1003, 1003, 1005, 1005, 1002H, 1004H, 1005, 1006 | 8
| 7 (1005, MOI) | 6 | 1001, 1003, 1003, 1005, 1005, 1005, 1004H, 1002H, 1006 | 10
| 8 (1006, MOI) | 7 | 1001, 1003, 1003, 1005, 1005, 1005, 1006, 1002H, 1004H | 12

Kết quả: compact trả (7, 12). Bảy đơn MOI đứng đầu theo đúng thứ tự cũ, hai đơn HUY ở cuối. drop_cancelled chỉ cần cắt phần đuôi từ ô 7, bỏ 2 đơn
## 4. remove trong vòng lặp và dồn tại chỗ

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| remove trong vòng lặp | 11 | O(n^2)|
| Dồn tại chỗ | 12 | O(n)|

Vì chỉ chạy 1 lần sau vòng lặp, không dịch dồn nhiều lần, các phần tử cần giữ (0 đến k - 1) đã ở đúng vị trí đầu danh sách nên không phải dịch phần tử giữ lại nào. Thao tác chỉ cắt bỏ đoạn đuôi [k:], giữ tổng chi phí ở mức O(n)