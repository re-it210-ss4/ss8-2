Phần 1 - Phân tích
Lỗi "400 Bad Request" và trang trắng xảy ra do vị trí sai của tham số trong Controller.

Nguyên nhân: Theo quy tắc của Spring MVC, đối tượng BindingResult bắt buộc phải đứng ngay sau đối tượng có gắn @Valid. Trong mã nguồn hiện tại, Model model đang đứng xen giữa @Valid EmployeeDto và BindingResult.

Hậu quả: Spring không tìm thấy BindingResult ở đúng vị trí nên khi có lỗi Validate, nó sẽ ném thẳng ngoại lệ MethodArgumentNotValidException thay vì lưu lỗi vào biến cho bạn xử lý. Trình duyệt nhận lỗi này và hiển thị trang trắng mặc định của Server.
