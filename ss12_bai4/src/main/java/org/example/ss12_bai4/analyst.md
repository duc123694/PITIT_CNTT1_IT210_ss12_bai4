Phần 1 - Phân tích: Cách Spring Boot quản lý cấu hình mặc định
Spring Boot hoạt động theo triết lý "Convention over Configuration" (Ưu tiên quy ước hơn là cấu hình).

1. Spring Boot quản lý Default Properties như thế nào?
   Spring Boot đi kèm với một danh sách khổng lồ các cấu hình mặc định được định nghĩa sẵn trong các file cấu hình nội bộ của framework.

Khi ứng dụng khởi chạy, nó sẽ nạp các giá trị mặc định này vào một đối tượng gọi là Environment.

Cơ chế ghi đè: Nếu bạn khai báo một thuộc tính trong file application.properties (hoặc application.yml), Spring Boot sẽ ưu tiên lấy giá trị của bạn để ghi đè (override) lên giá trị mặc định. Điều này giúp bạn chỉ cần cấu hình những gì thực sự cần thay đổi, thay vì phải cấu hình lại từ đầu toàn bộ hệ thống.

2. Tìm danh sách cấu hình này ở đâu?
   Bạn có thể tìm thấy danh sách đầy đủ các thuộc tính (Common Application Properties) tại:

Tài liệu chính thức: Trang chủ của Spring.io. Tại đây họ liệt kê hàng nghìn thuộc tính từ Web, Security, Data cho đến Actuator.

Trong mã nguồn: Bạn có thể tìm file spring-configuration-metadata.json bên trong các file JAR của Spring Boot (ví dụ: spring-boot-autoconfigure.jar).

IntelliJ Suggestion: Một cách cực nhanh cho Sơn là chỉ cần gõ chữ cái đầu (ví dụ: server.) trong file application.properties, IntelliJ sẽ tự động gợi ý các thuộc tính kèm mô tả chi tiết.