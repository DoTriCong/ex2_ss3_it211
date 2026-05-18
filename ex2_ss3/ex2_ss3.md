Bài tập 2: HTTP Request / Response và các thành phần
1. Các thành phần của HTTP Request

HTTP Request gồm các thành phần:

Thành phần	Ví dụ	Ý nghĩa
Method	GET	Phương thức gửi request
URL	/api/sanpham	Địa chỉ tài nguyên
Headers	Content-Type, Accept	Thông tin bổ sung
Body	JSON/XML	Dữ liệu gửi lên server
Ý nghĩa các Header
Content-Type

Cho server biết kiểu dữ liệu client gửi lên.

Ví dụ:

Content-Type: application/json

nghĩa là dữ liệu gửi dưới dạng JSON.

Accept

Cho server biết client muốn nhận dữ liệu kiểu gì.

Ví dụ:

Accept: application/json

nghĩa là client muốn nhận JSON.

2. Các thành phần của HTTP Response

HTTP Response gồm:

Thành phần	Ý nghĩa
Status Code	Mã trạng thái phản hồi
Headers	Thông tin phản hồi
Body	Dữ liệu server trả về
Mã trạng thái 201 Created
Thuộc nhóm:
2xx Success
Ý nghĩa:
Request thành công và tài nguyên mới đã được tạo.

Ví dụ:

tạo tài khoản mới
thêm sản phẩm mới
3. Nếu GET sản phẩm không tồn tại

Request:

GET /api/sanpham/999

Nếu sản phẩm không tồn tại:

404 NOT FOUND
Ý nghĩa

Server không tìm thấy tài nguyên theo ID yêu cầu.

4. Khi server gặp lỗi không xác định

Mã trạng thái thường dùng:

500 INTERNAL SERVER ERROR
Thuộc nhóm
5xx Server Error
Ý nghĩa

Server gặp lỗi trong quá trình xử lý request nhưng không xác định được lỗi cụ thể.