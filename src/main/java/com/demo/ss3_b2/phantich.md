1. HTTP Request:
   - Method: POST (Phương thức tạo mới dữ liệu). 
   - URL (Path): /api/sanpham 
   - HTTP Version: HTTP/1.1 
   - Headers & Ý nghĩa:
     + Host: example.com: Định danh tên miền của server nhận request. 
     + Content-Type: application/json: Khai báo định dạng dữ liệu gửi đi trong Body là JSON. 
     + Authorization: Bearer abc123: Chứa token (abc123) để xác thực quyền truy cập của client.
     + Content-Length: 48: Kích thước (tính bằng byte) của phần Body. 
     + Body: {"ten":"Laptop","gia":15000000,"tonkho":10} (Thông tin sản phẩm mới cần tạo).

2. HTTP Response 
   - Các thành phần:
     + Status line (Dòng trạng thái): HTTP/1.1 201 Created 
     + Headers: Date, Content-Type, Location 
     + Body: {"id":101,"ten":"Laptop","gia":15000000,"tonkho":10} 
   - Mã trạng thái 201 Created:
     + Thuộc nhóm: 2xx (Thành công - Success). 
     + Ý nghĩa: Yêu cầu đã được xử lý thành công và một tài nguyên mới đã được tạo ra trên server (cụ thể là sản phẩm có id: 101).

3. Xử lý khi sản phẩm không tồn tại 
   + Mã trạng thái trả về: 404 Not Found
   + Giải thích: Nhóm 4xx biểu thị lỗi từ phía Client. Mã 404 được dùng khi server không tìm thấy tài nguyên (sản phẩm với ID 999) theo đường dẫn được yêu cầu.

4. Xử lý khi Server gặp lỗi không xác định
   - Mã trạng thái trả về: 500 Internal Server Error
     - Giải thích: Đây là mã trạng thái chuẩn thuộc nhóm 5xx (Lỗi từ phía Server), dùng để thông báo rằng server đã gặp phải một tình huống bất ngờ hoặc lỗi mã nguồn nội bộ mà không thể xử lý cụ thể hơn.