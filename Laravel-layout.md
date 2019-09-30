### app()->getLocale() : lấy ra ngôn ngữ của trang đang sử dụng
### str_replace : thay thế 1 chuỗi bằng 1 chuối khác
### csrf_token() : tạo 1 mã bảo mật để chống hacker
### config('app.name', 'Laravel') : lấy tên ứng dụng laravel từ file cấu hình
### asset('js/app.js') : chèn 1 file js hoặc css vào laravel
### url('/') : tạo ra 1 link với link được chèn vào trong hàm url() nhớ chỉ chèn link sau tên miền domain


### secure_asset() hoặc là asset() nhúng css,js,hình ảnh vào trong view của laravel
### secure_asset() hỗ trợ cả http và https
### asset() chỉ hỗ trợ http

### tạo link trong laravel sử dụng 2 hàm url() hoặc secure_url()

### @yield("tên vị trí") đặt cái lệnh này vào trong file layout để load nội dung động của các view con