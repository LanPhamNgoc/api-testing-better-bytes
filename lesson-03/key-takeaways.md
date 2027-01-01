Nội dung bài học 03
# Base64: thuật toán biến chuỗi kí tự mã hóa từ 3 bytes => 4 bytes (và thêm 2 dữ liệu bất kì)
## Địa chỉ mã hóa tại trang https://www.base64encode.org/
* VD: username:passwword => dXNlcm5hbWU6cGFzc3d3b3Jk
* phần encode của cặp username-password sẽ nằm trong header- phần authorization của API (để đăng nhập vào 1 user qua API thay vì đăng nhập qua giao diện)
# JWT: JSON Web Token: là chuỗi mã hóa gồm 3 phần
## gồm 3 phần: đầu.thân.chữ kí
### đầu-header:
### thân-payload: chứa nội dung chính, đưa tt liên quan đến phiên đăng nhập
### chữ kí- signature
* có 2 loại mã hóa: đối xứng và bất đối xứng
* Mã hóa đối xứng: có thể encode-decode ngược lại
* Mã hóa bất đối xứng: chỉ có thể encode, không thể decoce ngược lại
* trong phần chữ kí của JWT: chỉ đóng góp là 1 nửa của cả key, 1 nửa còn lại ko chạy qua internet => hạn chế rất nhiều nguy cơ lộ thông tin
# Postman:được phát minh bởi 1 người Mỹ gốc Ấn, với mục đích visualize các phần của API (header, body, console...) so với việc chạy API terminal trong local. 
* các cặp key-vale trong header bắt đầu từ dấu "?" sau mục path (được cách nhau bởi"/"), và cách nhau bởi "&" => là phần queries trong 1 URL
# Cookie: chứa các cặp key- value và phiên đăng nhập (giới hạn thời gian) trong mục Console => Application của 1 tài khoản đăng nhập trên web
* Cookie đi từ Client sang Serve khi đăng nhâp
# API Key: sử dụng REST API thông qua postman tạo repository lên trên github
* Bằng cách chạy API và đưa key (từ github) trong value của Authorizeration => API 201 => tạo repo mới thành công trên github
# Khai báo biến trong JavaScript