## Thư viện sử dụng
[Download](https://www.facebook.com/)
## Code
```php
include "testgmail/class.phpmailer.php"; 
include "testgmail/class.smtp.php"; 
 
$mail = new PHPMailer();
$mail->IsSMTP();  // đặt phương thức gửi thư là smtp
$mail->Host = "smtp.office365.com"; // địa chỉ tên miền server  smtp.gmail.com với 465 hoặc smtp.office365.com với 587
$mail->Port = 587; // cổng kết nối tới máy chủ smtp, 587 hoặc 465
$mail->SMTPAuth = true; // Bật tính năng xác thức SMTP
$mail->SMTPSecure = 'tls'; // 'tls' với post = 587  'ssl' với post bằng 465
$mail->Username = "ducbye1@gmail.com"; // địa chỉ email người gửi
$mail->Password = "Ducbye96"; // password email người gửi
$from = "fromemail@somemail.com"; // địa chỉ email reply
$to="ducbye5@gmail.com"; // địa chỉ email người nhận
$name="Vo Duy Tuan"; // Tên người nhận
$ten="vo duy tuan";		// tên người gửi
$mail->From = $from; // địa chỉ email reply
$mail->FromName = $ten; // Name to indicate where the email came from when the recepient received
$mail->AddAddress($to,$name);
$mail->AddReplyTo($from,$ten);
//$mail->addAttachment('/var/tmp/file.tar.gz'); // Thêm file đính kém
$mail->WordWrap = 50; // set word wrap
$mail->IsHTML(true); // đặt là true - định dạng email gửi đi là html
$mail->CharSet = "utf-8";
$mail->Subject = "Test mail script from bloghoctap.com"; // tiêu đề mail
$mail->Body = "<b>Mail nay duoc goi bang phpmailer class. - <a href='http://bloghoctap.com'> //bloghoctap.com</a></b>"; // nội dung mail
$mail->AltBody = "Mail nay duoc goi bang phpmailer class. - bloghoctap.com"; //Text Body
//$mail->SMTPDebug = 4; // Bật tính năng gỡ lỗi 

if(!$mail->Send())
{
	echo "<h1>Loi khi goi mailer: " . $mail->ErrorInfo . '</h1>';
}
else
{
	echo "<h1>Send mail thanh cong</h1>";
}
```
## Các lỗi và cách khắc phục
**Lỗi : SMTP Error: Could not connect to SMTP host**
*Cách sửa* 

