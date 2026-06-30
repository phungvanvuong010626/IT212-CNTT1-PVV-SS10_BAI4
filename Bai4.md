Prompt
Act as a System Analyst.

Mục tiêu:
Viết tài liệu Non-Functional Requirements (NFR) cho hệ thống Guai-api.

Ngữ cảnh:
Hệ thống Shop AI sử dụng MySQL, JWT và chuẩn bị phục vụ lượng truy cập lớn.

Yêu cầu:

1. Đề xuất Response Time tối đa cho các endpoint tra cứu sản phẩm.
2. Đề xuất chiến lược tối ưu MySQL bằng Indexing.
3. Đặc tả yêu cầu về hiệu năng và bảo mật của luồng cấp phát/xác thực JWT.

Định dạng:
Trình bày kết quả dưới dạng bảng Markdown gồm các cột:

- Hạng mục
- Yêu cầu
- Chỉ tiêu kỹ thuật
  Bảng NFR do AI sinh ra
  | Hạng mục | Yêu cầu | Chỉ tiêu kỹ thuật |
  |----------|----------|-------------------|
  | Response Time | Endpoint tra cứu sản phẩm phản hồi nhanh | ≤ 500 ms với 95% request |
  | MySQL Indexing | Tối ưu truy vấn CSDL | Tạo Index cho các cột thường tìm kiếm như product_id, category_id, name |
  | JWT Performance | Cấp phát và xác thực token nhanh | Thời gian xác thực ≤ 100 ms |
  | JWT Security | Bảo vệ token | Sử dụng HTTPS, thời gian hết hạn hợp lý, chữ ký HMAC/RSA và kiểm tra token ở mọi request |
