
## Bước 1: Cài đặt môi trường

- Các bạn vào **C:\Program Files** vào tạo 1 thư mục có tên là *Theme Kit* 
- Click chuột phải vào biểu tượng my computer ở ngoài desktop chọn **properties**
- Chọn tiếp đến  **Advanced system settings** 
- Chọn **Environments Variables**
- Tìm dòng **PATH** ở phần **System variables** và thêm vào cuối đoạn *value* ở dòng đó đoạn text sau ;C:\Program Files\Theme Kit\
- Ấn **oke** để lưu thay đổi
## Bước 2: Tải bản thực thi môi trường của shopify
- Các bạn truy cập link sau : [Download environment](https://shopify.github.io/themekit/)
- Tìm đến mục **Manual Installation** và chọn phần phù hợp với hệ điều hành của máy (Mình đang giới thiệu cài đặt trên hệ điều hành Window)
## Bước 3: Cài đặt Git

- Các bạn download Git từ link sau : [Dowload Git](https://git-scm.com/downloads)
- Các bạn có thể xem hướng dẫn cài đặt ở đây : [Cài đặt Git](https://freetuts.net/cai-dat-git-tren-windows-1063.html)
## Bước 4: Tạo tài khoản
- Các bạn vào trang sau để đăng kí tài khoản (1 tài khoản có thể sử dụng để tạo nhiều site và ko giới hạn thời gian site tồn tại) : [Create Account](https://www.shopify.com/partners)
- Vào mục Partner Login để đăng nhập và đăng kí 1 tài khoản theo hướng dẫn
- Sau đó đăng nhập tài khoản để truy cập trang quản trị các site
## Bước 5: Tạo site và download mã nguồn site
- Sau khi đăng nhập tài khoản các bạn click **create site** ở bên phải trang
- Điền tên site (tên site sẽ có định dạng là tên.myshopify.com) các bạn chỉ cần điền tên và mật khẩu để truy cập site . Site hoạt động trên nền web như hotfree nhưng cần mật khẩu để truy cập. Sau đó save lại
- Một form thông tin hiện ra và bạn hãy điền thông tin mà bạn có vào đó sau đó ấn **Enter my store** để truy cập đến trang quản trị site của bạn
- Ở thanh menu bên trái các bạn chọn **APP+** và kéo xuống dưới tìm dòng *Working with a developer on your shop? Manage private apps* và click vào. Chọn **Create a new private app** . Điền 1 cái tên app và email ở phần  *Description* . Xuống phần *Admin App* thì bạn ấn** Review disabled Admin API permissions** để mở hết các tag và tìm đến mục **Theme templates and theme assets** chuyển từ *No access* thành *Read and write* . Cuối cùng save lại
- Vẫn ở giao diện site đó sẽ hiển thị thêm 1 phần thông tin về *API key,password,Example url,Shared secret* . Bây giờ copy đoạn mã sau **theme bootstrap --password=[your-password] --store=[your-store.myshopify.com]** và paste vào đâu đó để sửa *[your-password] = password hiển trị trên site ở bước trên* và *[your-store.myshopify.com] = tensite.myshopify.com*. Sau đó  các bạn tạo 1 folder ở ngoài desktop hoặc trong ổ nào cụng được click chuôt phải và chọn Git Base Here ( Các bạn phải cài Git trước nhé). Copy đoạn mã đã sửa vào cmd ấn enter
- Sau khi chạy xong thì tiếp tục copy đoạn mã sau và sửa **theme configure --password=[your-password] --store=[you-store.myshopify.com] --themeid=[your-theme-id]** . Đoạn này giống đoan trước nhưng thêm phần **themeid** , để lấy id site các bạn click **Online Store** ở thanh menu bên trái site . Chọn **Edit code** ở **Action** . Các bạn sẽ copy lại đoạn số trên url ( đó là id site) và thay thế cho *[your-theme-id]*. Cuối cùng là copy đoạn đã sửa paste vào cmd và chạy
- Để edit code thì các bạn có 2 cách: Một là chọn **Edit code** ở **Action** như bước trên và chọn file và sửa nó. Hai là các bạn download mã nguồn về cái thư mục mà mình bảo các bạn tạo như ở bước trên. Mỗi lần muốn sửa code các bạn phải bật cmd của Git ở trong thư mục đó lên và thực hiện 2 lệnh dưới đây
- Download code : gõ lệnh **theme download** (Lần đầu download sẽ hơi lâu, từ lần sau sẽ nhanh hơn)
- Lệnh thực hiện thay đổi : **theme watch** (Lệnh này sẽ đẩy code đã dc edit về server tự động khi có thay đổi vì vậy bạn phải luôn để cmd và ko tắt đi. Nếu tắt đi bạn sẽ cần phải thực hiện lại **theme download** và **theme watch**)
- Các bạn có thể sử dụng bất kì phần mêm nào để code và sửa code (sublimeText, dreamwweaver,notepad++,..)
## Bước 6 : Lấy và đổi password truy cập site
- Các bạn vào **Online Store** ở menu trái site và chọn **preferences**. Trong phần password page các bạn có thể bỏ dấu tích để cho phép mọi người có thể truy cập site mà ko cần password, Site sẽ hoạt động trên mạng như 1 host free. Hoặc để bảo vệ site các bạn có thể đặt password và thay đổi password sao cho dễ nhớ
## Tài liệu tham khảo
- [Link hướng dẫn bằng tiếng anh](https://shopify.github.io/themekit/)