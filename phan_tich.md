# Phần 1 — Phân tích logic

JWT không hợp lệ vì chương trình dùng **2 Secret Key khác nhau** trong quá trình tạo và xác minh token.

Cụ thể, khi tạo JWT, chương trình ký token bằng Secret Key ban đầu:

```java
Key key = Keys.secretKeyFor(SignatureAlgorithm.HS256);
```

Nhưng khi xác minh JWT, chương trình lại tạo một Secret Key mới:

```java
Key differentKey = Keys.secretKeyFor(SignatureAlgorithm.HS256);
```

Sau đó chương trình dùng `differentKey` để xác minh token:

```java
.setSigningKey(differentKey)
```

Đây là lỗi logic chính của chương trình.

Với thuật toán `HS256`, JWT được ký và xác minh bằng **cùng một Secret Key**. Secret Key dùng để xác minh phải trùng với Secret Key đã dùng để ký token trước đó.

Nếu dùng một Secret Key khác, chữ ký của JWT sẽ không khớp. Khi đó thư viện JJWT không thể xác nhận token là hợp lệ, nên chương trình sẽ báo lỗi:

```text
Invalid JWT
```

Quy trình đúng của JWT là:

1. Khi người dùng đăng nhập thành công, hệ thống tạo JWT.
2. JWT được ký bằng một Secret Key.
3. Khi người dùng gửi JWT trong các request tiếp theo, hệ thống dùng lại đúng Secret Key đó để xác minh.
4. Nếu chữ ký hợp lệ và token chưa hết hạn, hệ thống mới cho phép lấy thông tin như `userId`, `roles`, `subject`.

Vì vậy, nguyên nhân JWT không hợp lệ là do chương trình đã dùng `differentKey` để xác minh thay vì dùng lại biến `key` ban đầu.

Cách sửa là bỏ dòng tạo key mới:

```java
Key differentKey = Keys.secretKeyFor(SignatureAlgorithm.HS256);
```

Và dùng lại `key` để xác minh JWT:

```java
.setSigningKey(key)
```