# Spring Security 6 - Demo 1 & 2

Dự án này là một phần của bài thực hành môn Lập trình Web, minh họa các khái niệm cơ bản và nâng cao về Spring Security 6, được phát triển từ xác thực trong bộ nhớ (In-Memory) đến xác thực bằng cơ sở dữ liệu (Database).

## Các công nghệ sử dụng

- Java 17+
- Spring Boot 3+
- Spring Security 6+
- Spring Data JPA
- Maven
- Lombok
- SQL Server (hoặc MySQL)

## Mục tiêu của Demo

### Demo 1: Xác thực Trong Bộ nhớ (In-Memory Authentication)

-   Thiết lập một project Spring Boot với Spring Security.
-   Cấu hình người dùng và vai trò (roles) trực tiếp trong code (`InMemoryUserDetailsManager`).
-   Tạo các API đơn giản (`/hello`, `/customer/**`).
-   Phân quyền truy cập các API dựa trên vai trò (`ROLE_ADMIN`, `ROLE_USER`) bằng cách sử dụng annotation `@PreAuthorize`.
-   Sử dụng form đăng nhập mặc định của Spring Security.

### Demo 2: Xác thực bằng Cơ sở dữ liệu (Database Authentication)

-   Nâng cấp từ Demo 1.
-   Cấu hình kết nối đến cơ sở dữ liệu (SQL Server/MySQL).
-   Tạo Entity `UserInfo` để lưu thông tin người dùng.
-   Tạo `UserInfoRepository` để tương tác với DB.
-   Triển khai `UserDetailsService` để Spring Security có thể đọc thông tin người dùng từ DB.
-   Cấu hình `DaoAuthenticationProvider` để kết nối `UserDetailsService` và `PasswordEncoder`.
-   Sử dụng `CommandLineRunner` để tự động thêm người dùng mẫu (`admin`, `user`) vào DB khi ứng dụng khởi động.
-   **Cải tiến:** Tạo một trang chủ (`/`) hiển thị sau khi đăng nhập, chứa các liên kết để người dùng dễ dàng điều hướng.

## Hướng dẫn cài đặt và chạy

### Yêu cầu

-   JDK 17 hoặc cao hơn.
-   Maven 3.6+.
-   Một hệ quản trị CSDL: SQL Server hoặc MySQL.

### Các bước thực hiện

1.  **Clone repository:**
    ```bash
    git clone <your-repository-url>
    cd <project-folder>
    ```

2.  **Cấu hình Cơ sở dữ liệu:**
    -   Tạo một database mới (ví dụ: `springb3_security6` hoặc `SpringBootLoginRole`).
    -   Mở file `src/main/resources/application.properties`.
    -   Cập nhật lại các thông số `spring.datasource.url`, `spring.datasource.username`, và `spring.datasource.password` cho phù hợp với CSDL của bạn.

3.  **Thêm trang chủ (Home Controller):**
    -   Trong package `vn.iotstar.controller`, thêm một phương thức `@GetMapping("/")` vào `CustomerController.java` (hoặc tạo `HomeController` mới) với nội dung sau để tạo trang chủ:
        ```java
        @GetMapping("/")
        public String homePage() {
            return "<h1>Đăng nhập thành công!</h1>" +
                   "<p>Chào mừng đến với ứng dụng. Bây giờ bạn có thể truy cập các trang:</p>" +
                   "<ul>" +
                   "<li><a href='/hello'>/hello</a> (ai cũng vào được)</li>" +
                   "<li><a href='/customer/all'>/customer/all</a> (chỉ ADMIN)</li>" +
                   "<li><a href='/customer/001'>/customer/001</a> (chỉ USER)</li>" +
                   "</ul>";
        }
        ```

4.  **Build và Chạy ứng dụng:**
    -   Sử dụng IDE (IntelliJ, Eclipse/STS) để chạy file `...Application.java`.
    -   Hoặc dùng Maven:
        ```bash
        mvn spring-boot:run
        ```
    -   Khi ứng dụng khởi động lần đầu, nó sẽ tự động tạo bảng `user_info` và thêm 2 người dùng mẫu `admin` (pass: `admin123`) và `user` (pass: `user123`).

## Cách kiểm tra

Sau khi ứng dụng đã chạy:

1.  **Truy cập `http://localhost:8080/`:**
    -   Bạn sẽ được chuyển hướng đến trang đăng nhập.

2.  **Đăng nhập với tài khoản Admin:**
    -   **Username:** `admin`
    -   **Password:** `admin123`
    -   **Kết quả:** Bạn sẽ thấy trang "Đăng nhập thành công!" cùng danh sách các liên kết.
        -   Nhấp vào link `/customer/all` -> **Thành công**, thấy danh sách khách hàng (dạng JSON).
        -   Nhấp vào link `/customer/001` -> **Thất bại** (Lỗi 403 Forbidden), vì admin không có quyền `USER` trong ví dụ này.

3.  **Đăng nhập với tài khoản User:**
    -   Đăng xuất (nếu cần) và quay lại trang đăng nhập.
    -   **Username:** `user`
    -   **Password:** `user123`
    -   **Kết quả:** Bạn sẽ thấy trang "Đăng nhập thành công!" cùng danh sách các liên kết.
        -   Nhấp vào link `/customer/001` -> **Thành công**, thấy thông tin của một khách hàng (dạng JSON).
        -   Nhấp vào link `/customer/all` -> **Thất bại** (Lỗi 403 Forbidden), vì user không có quyền `ADMIN`.

4.  **Kiểm tra link công khai:**
    -   Ở cả hai trường hợp trên, khi nhấp vào link `/hello`, bạn đều sẽ thấy thông báo "hello is Guest".