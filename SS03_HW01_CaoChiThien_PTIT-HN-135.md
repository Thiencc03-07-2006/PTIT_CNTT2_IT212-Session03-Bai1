## Đáp án: **Phương án B**

Phương án **B** là lựa chọn tối ưu nhất vì nó bao gồm đầy đủ **5 thành phần cốt lõi của một Prompt chất lượng cao**:

| Thành phần                    | Có trong B? | Nội dung                                                                                                                                         |
| ----------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Role (Vai trò)**            | ✅           | "Hãy đóng vai trò là một Java Developer chuyên nghiệp"                                                                                           |
| **Goal (Mục tiêu)**           | ✅           | "Viết class UserService xử lý đăng ký tài khoản (registerUser)"                                                                                  |
| **Context (Ngữ cảnh)**        | ✅           | "Dự án sử dụng Spring Boot 3.x và Java 17"                                                                                                       |
| **Constraint (Ràng buộc)**    | ✅           | "Kiểm tra trùng email qua userRepository.existsByEmail(); nếu trùng ném DuplicateEmailException; mật khẩu phải được mã hóa bằng PasswordEncoder" |
| **Format (Định dạng đầu ra)** | ✅           | "Trình bày dưới dạng mã nguồn Java kèm chú thích tiếng Việt rõ ràng ở từng bước"                                                                 |

---

# Phân tích chi tiết tại sao B là phương án tối ưu nhất

## 1. Role (Vai trò)

Prompt B chỉ định:

> "Hãy đóng vai trò là một Java Developer chuyên nghiệp"

### Tác dụng

Khi AI được gán vai trò cụ thể, nó sẽ:

* Sử dụng tư duy của lập trình viên chuyên nghiệp.
* Tuân thủ các best practice của Spring Boot.
* Thiết kế code theo chuẩn OOP.
* Ưu tiên tính bảo trì và khả năng mở rộng.

Nếu không có Role, AI có thể sinh ra đoạn code đúng chức năng nhưng chưa chắc đạt chất lượng kỹ thuật mong muốn.

---

## 2. Goal (Mục tiêu)

Prompt B xác định rất rõ:

> "Viết class UserService xử lý đăng ký tài khoản (registerUser)"

### Tác dụng

AI biết chính xác cần:

* Tạo lớp Service.
* Tập trung vào nghiệp vụ đăng ký tài khoản.
* Sinh phương thức registerUser().

Không bị hiểu nhầm thành:

* Controller
* Repository
* Entity
* API Endpoint

Mục tiêu càng cụ thể thì kết quả càng chính xác.

---

## 3. Context (Ngữ cảnh)

Prompt B cung cấp:

> "Dự án sử dụng Spring Boot 3.x và Java 17"

### Tác dụng

AI sẽ:

* Dùng cú pháp tương thích Java 17.
* Áp dụng các annotation và cấu trúc mới của Spring Boot 3.x.
* Tránh sinh code theo các phiên bản cũ.

Ví dụ:

* Constructor Injection thay vì Field Injection.
* Jakarta Validation thay cho javax Validation.
* Các API mới của Spring Security.

Ngữ cảnh giúp AI hiểu môi trường thực thi thực tế của dự án.

---

## 4. Constraint (Ràng buộc)

Prompt B mô tả rất rõ các quy tắc nghiệp vụ:

### Ràng buộc 1

> Kiểm tra email bằng userRepository.existsByEmail()

AI không được tự ý dùng:

```java
findByEmail()
```

hoặc:

```java
countByEmail()
```

---

### Ràng buộc 2

> Nếu trùng email thì ném DuplicateEmailException

AI biết chính xác exception phải sử dụng.

Không sinh:

```java
RuntimeException
```

hoặc:

```java
IllegalArgumentException
```

---

### Ràng buộc 3

> Mật khẩu phải được mã hóa bằng PasswordEncoder

AI bắt buộc phải có:

```java
passwordEncoder.encode(...)
```

trước khi lưu dữ liệu.

---

### Tác dụng chung

Constraint giúp giảm đáng kể nguy cơ:

* Sai nghiệp vụ.
* Thiếu bước xử lý.
* Sử dụng sai API.
* Vi phạm yêu cầu bảo mật.

Đây là thành phần quan trọng nhất để tránh hiện tượng **Garbage In → Garbage Out**.

---

## 5. Format (Định dạng đầu ra)

Prompt B yêu cầu:

> "Trình bày kết quả dưới dạng khối mã nguồn Java kèm chú thích tiếng Việt rõ ràng ở từng bước"

### Tác dụng

AI sẽ:

* Trả về code Java hoàn chỉnh.
* Có comment giải thích từng bước.
* Dễ đọc.
* Dễ học tập.
* Giảm thời gian chỉnh sửa sau khi sinh.

Ví dụ:

```java
// Kiểm tra email đã tồn tại hay chưa
if(userRepository.existsByEmail(email)){
    throw new DuplicateEmailException(...);
}
```

Thay vì chỉ trả về code khô khan.

---

# Tại sao phương án A chưa đạt chuẩn?

Prompt A:

> "Hãy viết code Java Spring Boot xử lý đăng ký tài khoản người dùng, nhớ mã hóa mật khẩu và kiểm tra xem email đã tồn tại chưa."

## Đánh giá theo 5 thành phần

| Thành phần | Có?           |
| ---------- | ------------- |
| Role       | ❌             |
| Goal       | ✅ (khá mơ hồ) |
| Context    | ❌             |
| Constraint | ⚠️ Một phần   |
| Format     | ❌             |

---

## Thiếu Role

Không xác định AI là:

* Java Developer
* Spring Architect
* Backend Engineer

=> Chất lượng thiết kế code có thể không đồng đều.

---

## Thiếu Context

Không nói rõ:

* Java 17
* Spring Boot 3.x

=> AI có thể sinh code theo:

* Java 8
* Spring Boot 2.x

---

## Constraint chưa đầy đủ

Chỉ nói:

> "kiểm tra email đã tồn tại"

Không chỉ rõ:

```java
userRepository.existsByEmail()
```

và không yêu cầu:

```java
DuplicateEmailException
```

=> AI có thể chọn cách triển khai khác với yêu cầu.

---

## Thiếu Format

Không yêu cầu:

* Chú thích tiếng Việt.
* Cấu trúc lớp.
* Định dạng đầu ra.

=> Kết quả có thể khó đọc hoặc không phù hợp mục đích học tập.

---

# Tại sao phương án C chưa đạt chuẩn?

Prompt C:

> "Tôi có một dự án Spring Boot. Hãy tạo hàm đăng ký tài khoản. Ràng buộc là phải check trùng email và ném lỗi DuplicateEmailException. Định dạng là code Java."

## Đánh giá theo 5 thành phần

| Thành phần | Có?        |
| ---------- | ---------- |
| Role       | ❌          |
| Goal       | ✅          |
| Context    | ⚠️ Rất yếu |
| Constraint | ✅ Một phần |
| Format     | ✅          |
|            |            |

---

## Thiếu Role

Không định hướng chuyên môn cho AI.

=> Có thể sinh code ở mức cơ bản, chưa theo chuẩn enterprise.

---

## Context chưa đủ

Chỉ nói:

> "Dự án Spring Boot"

Không nói:

* Spring Boot 3.x
* Java 17

=> AI thiếu thông tin môi trường phát triển.

---

## Constraint chưa đầy đủ

Có:

* Check trùng email.
* Ném DuplicateEmailException.

Nhưng thiếu:

* `userRepository.existsByEmail()`
* `PasswordEncoder.encode()`

Trong khi đây là yêu cầu nghiệp vụ quan trọng.

AI có thể quên mã hóa mật khẩu hoặc sử dụng phương thức kiểm tra email khác.

---

# Kết luận

✅ **Lựa chọn đúng: B**

Vì đây là phương án duy nhất đáp ứng đầy đủ và rõ ràng cả **5 thành phần cốt lõi của Prompt chất lượng cao**:

1. **Role** → Java Developer chuyên nghiệp.
2. **Goal** → Viết UserService xử lý đăng ký tài khoản.
3. **Context** → Java 17, Spring Boot 3.x.
4. **Constraint** → Kiểm tra email bằng `userRepository.existsByEmail()`, ném `DuplicateEmailException`, mã hóa mật khẩu bằng `PasswordEncoder`.
5. **Format** → Mã nguồn Java có chú thích tiếng Việt chi tiết.

Do đó, **Prompt B có khả năng tạo ra mã nguồn chính xác ngay từ lần đầu cao nhất và giảm tối đa nhu cầu chỉnh sửa thủ công sau khi AI sinh kết quả.**
