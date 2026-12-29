Bài 2: Xác định các status code trong mỗi tình huống sau
* a. Đăng kí tài khoản mới thành công => 201: tạo mới tài khoản thành công
* b. Đăng kí nhưng bỏ trống email bắt buộc => 400: Bab Request (thiếu thông tin email)
* c. Xem đơn hàng khi chưa đăng nhập => 401: Unauthorized: chưa xác thực (chưa đăng nhập tài khoản nào)
* d. Đã đăng nhập, nhưng xóa đơn hàng của người khác => 403: Forbidden: Không có quyền truy cập để xóa đơn hàng của TK khác
* e. Xem một sản phẩm ko tồn tại => 404 not found
* f. Request đúng nhưng server mất kết nối database => 502: Bad Gateway