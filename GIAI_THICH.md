# Bài tập 1: Giải thích lỗi file .gitlab-ci.yml

## Các lỗi trong file gốc

1. **Thiếu khai báo `image`.**
   Runner mặc định không có sẵn JDK/Gradle trong môi trường chạy job, nên khi gọi `./gradlew` hệ thống báo `command not found` (hoặc không tìm thấy `java`). Cần chỉ định Docker image chứa JDK 17 và Gradle.

2. **`stages` khai báo sai cú pháp YAML.**
   `stages` phải là một mảng (danh sách). Viết `build_app` như một chuỗi đơn lẻ là sai kiểu dữ liệu, GitLab sẽ báo lỗi cấu hình. Đúng là:
   ```yaml
   stages:
     - build_app
   ```

3. **Thiếu quyền thực thi cho `gradlew` (lỗi tiềm ẩn).**
   Khi file `gradlew` được commit mà không giữ quyền `x`, lệnh `./gradlew` sẽ báo `Permission denied`. Thêm `chmod +x ./gradlew` trước khi build để job luôn chạy được.

## Cách sửa
- Thêm `image: gradle:8.5-jdk17` (chứa JDK 17 và Gradle).
- Sửa `stages` thành dạng mảng.
- Thêm `chmod +x ./gradlew` rồi chạy `./gradlew clean build -x test`.
