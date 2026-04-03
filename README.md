BÁO CÁO THỰC HÀNH: TRIỂN KHAI HEADLESS API VỚI BAGISTO
Sinh viên: Khuất Quang Tiến

MSSV: 23810310413
I. Kết quả Phần 2: Khai thác Headless API (GraphQL)
Dưới đây là các minh chứng về việc truy vấn dữ liệu thông qua Postman:

Truy vấn danh sách Categories:
![Categories](Screenshot 2026-04-03 200002.png) 

Truy vấn 5 sản phẩm mới nhất:
![Latest Products](Screenshot 2026-04-03 195651.png) 

Truy vấn lọc sản phẩm theo tên sinh viên (Kèm Console định danh):
![Identify Console](Screenshot 2026-04-03 200100.png) 

II. Kết quả Phần 3: Xây dựng Frontend đơn giản
Giao diện hiển thị danh sách sản phẩm lấy từ API Bagisto:
![Frontend UI](Screenshot 2026-04-03 202352.png) (Ứng với ảnh giao diện thành công của bạn)

III. Câu hỏi bắt buộc (Phần IV)
So sánh sự khác biệt về lưu lượng dữ liệu (Payload) giữa REST API và GraphQL:

Trả lời: REST API thường trả về toàn bộ cấu trúc dữ liệu của đối tượng (Over-fetching), dẫn đến lưu lượng Payload lớn và chứa nhiều dữ liệu thừa. Ngược lại, GraphQL cho phép client chỉ yêu cầu các trường dữ liệu cụ thể cần thiết (ví dụ: chỉ lấy id, name, price), giúp tối ưu hóa băng thông và làm cho Payload nhẹ hơn đáng kể.

Nếu muốn thay đổi giá của một sản phẩm qua Headless API, em sẽ sử dụng loại hành động nào? Giải thích tại sao?

Trả lời: Em sẽ sử dụng hành động Mutation. Trong GraphQL, Query được sử dụng để truy vấn (đọc) dữ liệu mà không làm thay đổi trạng thái server, trong khi Mutation được thiết kế riêng cho các hành động gây ra sự thay đổi dữ liệu trên server như Thêm, Sửa (cập nhật giá) hoặc Xóa.