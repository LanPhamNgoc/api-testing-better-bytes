Tóm tắt nội dung bài 2
# API gồm: Request và Response
## Request gồm: 
### Method
### URL
### Header
### Body
## Response gồm:
### Status code
### Header
### Body 
*Việc chia API ra nhiều thành phần giúp việc gửi- nhận DL hiệu quả hơn*
1. Kích thước request nhỏ hơn
2. Server chỉ đọc DL từ Client khi thật sự cần thiết (nếu method và header valid thì sẽ đọc đến mục tiếp theo:body)
3. Rõ ràng về ý định (header)
4. Linh hoạt: cho phép tái sử dụng và tùy chỉnh thành từng phần mà ko làm lẫn toàn book request

# Thành phần bên trong Request
## Http method: các method phổ biến: 
*GET* 
*POST* 
*PUT* 
*PATCH* 
*DELETED* 
*HEAD (lấy metadata của resource)* 
*OPTIONS (lấy thông tin về method)*

## URL
* VD: https://my.bba.com/khoahoc/api_testing?campain=bba_march&git=123#course-content
### scheme: https
### domain: my.bba.com
### path: khoahoc/api_testing
### queries: "campain=bba_march" , "git=123"
### fragment: course-content
  *trong đó, HTTP: ko bảo mật, https: web được bảo mật*

## Header: là các cặp key-value, các nhóm header
### Authen:
#### Authenticator: dùng để xác thực có đúng đối tượng đang đăng nhập ko
#### Authorization: dùng để phân quyền đối tượng
### Content: khai báo kiểu dữ liệu mà client gửi lên
### Caching header: dùng để lưu trữ và tái sử dụng dữ liệu đã được Server trả về trước đó
### Security header: bảo mật header
### CORs header: để chia sẻ dữ liệu giữa các domain khác nhau

## Body: nội dung chính của request, gồm các định dạng sau:
* Json: DL được đặt trong dấu {}, biến và string được đặt trong cặp "", cuối câu lệnh có dấu "," trừ dòng cuối cùng, biến nhiều DL nằm trong cặp [], ứng dụng phổ biến trong REST API, WEB API
* XML: dữ liệu nằm trong thẻ đóng thẻ mở <>, thẻ đóng </>, dùng nhiều vs SOAP, RSS
* HTML: định dạng web
* Plain Text
* Binary: dữ liệu nhị phân 0 và 1, ứng dụng trong file download, media
**=> các dữ liệu nhạy cảm cần mã hóa theo Base64...**

# Các thành phần trong Response
## Status code:
### 1XX cho biết request dc server chấp nhận và đang xử lý
* 101: thông tin đã được xử lý
### 2XX: request được xử lý thành công
* 201: tạo dữ liệu thành công
### 3XX: Server đã chuyển sang địa chỉ khác => đổi URL khác
* 301/302: URL đã được chuyển hướng vĩnh viễn/ chuyển hướng tạm thời
### 4XX: lỗi từ request (sai hoặc thieeys thông tin) ở phía client
* 400: Request không hợp lệ (thiếu thông tin)
* 401: Unauthorized: tài khoản chưa được xác thực
* 403: kài khoản không có quyền truy cập
* 404: không tìm thấy tài nguyên
### 5XX: Serve lỗi
* 502: không kết nối được với database/gateway phía sau
* 500: server gặp lỗi nội bộ
* 503: server lỗi tạm thời
### 6XX: lỗi cấu hình

## Header: giống header của request, nhưng lần này là metadata của response
## Body: Nội dung chính của Response, gửi dữ liệu đầu ra cho client