# Spring Security 6 - Demo 3: Ứng dụng Web hoàn chỉnh

Dự án này là bài thực hành Demo 3 môn Lập trình Web, xây dựng một ứng dụng CRUD (Create, Read, Update, Delete) hoàn chỉnh để quản lý sản phẩm. Ứng dụng tích hợp Spring Security 6 để phân quyền chi tiết và Thymeleaf để xây dựng giao diện người dùng.

## Các công nghệ sử dụng

- Java 17+
- Spring Boot 3+
- Spring Security 6+
- Spring Data JPA
- Thymeleaf
- Maven
- Lombok
- SQL Server

## Các tính năng chính

-   **Xác thực và Phân quyền:**
    -   Người dùng đăng nhập thông qua một form login tùy chỉnh.
    -   Phân quyền dựa trên các vai trò: `USER`, `ADMIN`, `CREATOR`, `EDITOR`.
    -   **ADMIN:** Có toàn quyền (xem, tạo, sửa, xóa).
    -   **EDITOR:** Có quyền xem và sửa.
    -   **CREATOR:** Có quyền xem và tạo mới.
    -   **USER:** Chỉ có quyền xem.
-   **Quản lý sản phẩm (CRUD):**
    -   Hiển thị danh sách sản phẩm.
    -   Thêm sản phẩm mới.
    -   Chỉnh sửa thông tin sản phẩm.
    -   Xóa sản phẩm.
-   **Khởi tạo dữ liệu (Hard-code):**
    -   Sử dụng `CommandLineRunner` để tự động thêm các vai trò (`ADMIN`, `USER`, `CREATOR`, `EDITOR`) và một tài khoản `admin` mặc định (với đầy đủ quyền) vào database khi ứng dụng khởi động. Điều này giúp hệ thống luôn có sẵn tài khoản quản trị cao nhất để kiểm tra.

## Hướng dẫn cài đặt và chạy

### Yêu cầu

-   JDK 17 hoặc cao hơn.
-   Maven 3.6+.
-   SQL Server.

### Các bước thực hiện

1.  **Clone repository:**
    ```bash
    git clone <your-repository-url>
    cd <project-folder>
    ```

2.  **Cấu hình Cơ sở dữ liệu:**
    -   Trong SQL Server, tạo một database mới có tên là `SpringBootLoginRole`.
    -   Mở file `src/main/resources/application.properties`.
    -   Đảm bảo các thông số `spring.datasource.url`, `spring.datasource.username`, và `spring.datasource.password` khớp với cấu hình SQL Server của bạn.

3.  **Build và Chạy ứng dụng:**
    -   Cách 1: Sử dụng IDE (IntelliJ, Eclipse/STS) để mở project và chạy file `SecurityDemo3Application.java`.
    -   Cách 2: Sử dụng dòng lệnh Maven:
        ```bash
        mvn clean install
        mvn spring-boot:run
        ```
    -   Khi ứng dụng khởi động lần đầu, `CommandLineRunner` sẽ tự động chạy, tạo các bảng cần thiết và thêm dữ liệu khởi tạo (các vai trò và user `admin`) vào database. Hãy kiểm tra console log để xem thông báo ">>> Creating default admin user...".

## Cách kiểm tra

Sau khi ứng dụng đã chạy trên cổng `8092`:

1.  **Truy cập `http://localhost:8092/`:**
    -   Bạn sẽ được chuyển hướng đến trang đăng nhập (`/login`).

2.  **Đăng nhập với tài khoản Admin (đã được hard-code):**
    -   **Username:** `admin`
    -   **Password:** `admin123`
    -   **Kết quả:** Bạn sẽ đăng nhập thành công và vào được trang chủ. Vì tài khoản `admin` có quyền `ADMIN` và `USER`, bạn sẽ thấy đầy đủ các nút chức năng:
        -   "Create New Product"
        -   "Edit"
        -   "Delete"

3.  **Kiểm tra các chức năng CRUD:**
    -   Nhấp vào "Create New Product", điền thông tin và lưu lại. Sản phẩm mới sẽ xuất hiện trong danh sách.
    -   Nhấp vào "Edit" trên một sản phẩm, thay đổi thông tin và lưu lại.
    -   Nhấp vào "Delete" để xóa một sản phẩm.

4.  **(Tùy chọn) Kiểm tra phân quyền với User thường:**
    -   Để kiểm tra, bạn có thể vào file `SecurityDemo3Application.java`, sửa lại `CommandLineRunner` để tạo thêm một user mới chỉ có quyền `USER`. Ví dụ:
        ```java
        // Thêm đoạn này vào trong CommandLineRunner
        if (userRepository.findByUsername("user").isEmpty()) {
            Users normalUser = new Users();
            normalUser.setUsername("user");
            normalUser.setPassword(passwordEncoder.encode("123"));
            normalUser.setEnabled(true);
            normalUser.setRoles(Set.of(userRole)); // userRole đã được lấy ở trên
            userRepository.save(normalUser);
        }
        ```
    -   Khởi động lại ứng dụng.
    -   Đăng xuất khỏi tài khoản `admin` và đăng nhập lại với `user` / `123`.
    -   **Kết quả:** Bạn sẽ vào được trang chủ nhưng **không** thấy các nút "Create New Product", "Edit", "Delete", chứng tỏ việc phân quyền đã hoạt động chính xác.