# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output


| Chức năng | Dữ liệu nhập (kiểu)                                                                           | Kết quả in ra khi hợp lệ                                                                       | Thông báo trong các bẫy                                                        |
| ----------- | ------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| 1           | Lựa chọn chức năng: str                                                                       | Danh sách sách trong kho                                                                         | Thông báo lỗi "Lựa chọn không hợp lệ, vui lòng nhập số từ  1 đến 5" |
| 2           | Mã sách, câu trả lời số lượng nhập thêm, cộng dồn, số lượng nhập, tên, giá: str | Thông báo nhập sách thành công                                                               | Báo lỗi không tìm thấy / sai kiểu dữ liệu tương ứng                     |
| 3           | Mã sách, số lượng bán: str                                                                  | Thông báo bán sách thành công kèm số sách còn lại                                       | Báo lỗi không tìm thấy / sai kiểu dữ liệu tương ứng                     |
| 4           | Lựa chọn chức năng: str                                                                       | Danh sách 3 cuốn bán chạy nhất theo nguyên tắc nhiều trước, bằng nhau thì giữ nguyên | Thông báo lỗi "Lựa chọn không hợp lệ, vui lòng nhập số từ  1 đến 5" |
| Menu        | Lựa chọn chức năng: str                                                                       | Thông báo thoát chương trình                                                                 | Thông báo lỗi "Lựa chọn không hợp lệ, vui lòng nhập số từ  1 đến 5" |

## 2. Luồng chương trình

Khởi động chương trình --> Người dùng chọn chức năng --> Chương trình trả về kết quả tương ứng --> Quay lại menu --> Chọn chức năng 5 --> Thoát chương trình

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

dùng sorted để tạo danh sách mới. Python dùng sắp xếp ổn định nên các sách có số tồn bằng nhau vẫn giữ thứ tự tương đối ban đầu. Sau đó lấy tối đa k phần tử đầu.

## 4. Big-O


| Chức năng / thao tác | Big-O thời gian | Lý do                                                                                    |
| ----------------------- | ---------------: | ----------------------------------------------------------------------------------------- |
| Xem kho và tính tổng |             O(n) | Duyệt danh sách một lần để in và tính tổng                                       |
| Nhập sách             |             O(n) | Tìm mã có thể phải duyệt toàn bộ kho; thêm cuối danh sách là O(1) trung bình |
| Bán sách              |             O(n) | Tìm mã có thể phải duyệt toàn bộ kho; cập nhật tồn là O(1)                    |
| Top 3                   |       O(n log n) | Sắp xếp bản sao danh sách có n đầu sách; cắt 3 phần tử là O(1) với k=3      |
