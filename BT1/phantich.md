JWT bị lỗi vì bạn tạo token bằng key này:
Key key = Keys.secretKeyFor(SignatureAlgorithm.HS256);

nhưng khi xác minh lại dùng một key mới khác:
Key differentKey = Keys.secretKeyFor(SignatureAlgorithm.HS256);

JWT hoạt động theo nguyên tắc:
Token được ký bằng Secret Key nào
→ phải được xác minh bằng đúng Secret Key đó

Vì differentKey không giống key, chữ ký của JWT không khớp nên JJWT báo: Invalid JWT