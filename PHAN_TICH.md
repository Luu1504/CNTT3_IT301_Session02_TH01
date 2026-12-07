# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output


| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ                                                                                                      | Thông báo trong các bẫy                                                                        |
| ----------- | ----------------------- | --------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| 1           | String                  | List , In từng đơn trên một dòng kèm số thứ tự                                                                          | Không được để trống                                                                         |
| 2           | 4 String                | List , in "Đã thêm đơn <MÃ>. Hiện có  đơn."                                                                            | Không được để trống , Mã đã tồn tại , Tiền là số âm                                |
| 3           | String                  | List , Nếu mã không tồn tại trong danh sách thì in "Không tìm thấy đơn <MÃ> (đã so sánh  mã)."                  | Nếu mã không tồn tại in Mã không tồn tại                                                  |
| 4           | String                  | List , In "Quận <tên quận> có  đơn."                                                                                       | Nếu tên quận để trống thì in Quận không được để trống"                             |
| Menu        | String                  | Thực hiện đúng chức năng tương ứng. Chọn "5" thì in "Đã lưu ca làm việc. Tạm biệt!" và thoát chương trình. | Nhập chữ (abc), số ngoài phạm vi (7), số thập phân (2.5) hoặc bấm Enter không nhập gì |

## 2. Luồng chương trình

* In danh sách 5 chức năng của menu chính.
* Nhận lựa chọn từ người dùng và xóa khoảng trắng thừa hai đầu.
* Nếu chọn "1": Gọi hàm hiển thị danh sách và tổng tiền thu hộ.
* Nếu chọn "2": Hỏi lần lượt 4 thông tin đơn hàng. Gọi hàm thêm đơn trong khối try-except để bắt ValueError; nếu lỗi thì in thông báo lỗi, không làm sập chương trình.
* Nếu chọn "3": Hỏi mã đơn, gọi hàm tìm kiếm tuần tự và in kết quả kèm số lần so sánh.
* Nếu chọn "4": Hỏi tên quận; nếu rỗng thì báo lỗi, ngược lại đếm và in số đơn.
* Nếu chọn "5": In lời chào tạm biệt và dừng vòng lặp để thoát.
* Các trường hợp khác: In thông báo lựa chọn không hợp lệ và quay lại đầu vòng lặp.

## 3. Số lần so sánh của tra cứu


| Trường hợp  | 5 đơn mẫu | n đơn |
| -------------- | ------------ | ------- |
| Mã ở đầu   | 1 lần       | 1       |
| Mã ở cuối   | 5 lần       | n       |
| Mã không có | 5 lần       | n       |

## 4. Big-O


| Chức năng | Big-O thời gian | Lý do                                                                                             |
| ----------- | ---------------- | -------------------------------------------------------------------------------------------------- |
| 1           | O(n)             | Vì phải duyệt qua từng mảng trong danh sách để in ra                                       |
| 2           | O(n)             | Vì trước khi tạo đơn phải duyệt qua hết phần tử xem có bị trùng không               |
| 3           | O(n)             | Vì phải tìm kiếm toàn bộ danh sách để so sánh xem có đúng không                      |
| 4           | O(n)             | Phải duyệt qua tất cả n đơn để kiểm tra tên quận của từng đơn và tăng biến đếm |
