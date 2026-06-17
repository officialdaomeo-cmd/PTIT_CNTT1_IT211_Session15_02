1. Sự khác biệt giữa CSRF trong Web truyền thống và REST API
   Web truyền thống (Session-Based Authentication)

Trong ứng dụng web truyền thống:

Người dùng đăng nhập thành công.
Server tạo Session và lưu Session ID.
Trình duyệt tự động gửi Cookie chứa Session ID trong mọi request.
2. Tại sao không nên vô hiệu hóa CSRF một cách mù quáng?

Nếu ứng dụng sử dụng:

Session + Cookie Authentication

mà lại:

csrf(csrf -> csrf.disable())

thì:

Mọi POST/PUT/DELETE request đều có thể bị giả mạo.
Hacker có thể lợi dụng Cookie đăng nhập của người dùng.
Dẫn đến mất dữ liệu, thay đổi thông tin tài khoản hoặc thực hiện giao dịch trái phép.