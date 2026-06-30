# Hướng Dẫn Về Java Packages

## 1. Tổng Quan
**Package** trong Java là cách **tổ chức code** bằng cách nhóm các class, interface, enum và sub-package liên quan với nhau.

### Lợi ích chính của Package:
- **Tổ chức code**: Dễ tìm kiếm và quản lý khi dự án lớn.
- **Tránh xung đột tên**: Có thể có nhiều class cùng tên ở các package khác nhau.
- **Kiểm soát truy cập**: Kết hợp với access modifiers (`public`, `protected`, package-private).
- **Hỗ trợ modularization** (Java 9+ Modules).

**Không nên** dùng **default package** (không khai báo package) trong dự án thật.

---

## 2. Tạo Package

Để tạo package, khai báo dòng đầu tiên trong file `.java`:

```java
package com.baeldung.packages.domain;

public class TodoItem {
    private Long id;
    private String description;
    
    // getters, setters, constructors...
}
```

### Quy tắc đặt tên Package (Naming Convention):
- Viết **toàn bộ chữ thường**.
- Dùng dấu chấm `.` để phân cấp.
- Thường bắt đầu bằng **domain ngược** của công ty:  
  Ví dụ: `com.baeldung`, `vn.company.project`, `io.github.username`...

**Cấu trúc thư mục** phải khớp với package name:

```
src/
 └── com/
      └── baeldung/
           └── packages/
                └── domain/
                     └── TodoItem.java
```

---

## 3. Sử Dụng Package (Import)

### Import một class cụ thể:
```java
import com.baeldung.packages.domain.TodoItem;
```

### Import toàn bộ package (wildcard):
```java
import com.baeldung.packages.domain.*;
```

### Import static (thường dùng với utility):
```java
import static java.lang.Math.PI;
import static java.util.Collections.sort;
```

### Fully Qualified Name (Khi bị xung đột tên):
```java
// Khi dùng cả java.util.Date và java.sql.Date
java.util.Date utilDate = new java.util.Date();
java.sql.Date sqlDate = new java.sql.Date(utilDate.getTime());
```

---

## 4. Ví Dụ Thực Tế – Cấu Trúc Package Chuẩn

Một dự án Spring Boot thường có cấu trúc package như sau:

```
com.mycompany.ecommerce
├── EcommerceApplication.java          (root)
├── config
├── controller
├── service
├── repository
├── model / domain
├── dto
├── exception
├── security
└── util
```

**Ví dụ code**:

```java
// com.mycompany.ecommerce.model.User.java
package com.mycompany.ecommerce.model;

public class User { ... }

// com.mycompany.ecommerce.service.UserService.java
package com.mycompany.ecommerce.service;

import com.mycompany.ecommerce.model.User;   // import

@Service
public class UserService {
    public void register(User user) { ... }
}
```

---

## 5. Biên Dịch và Chạy Với Package (Command Line)

```bash
# Biên dịch
javac com/baeldung/packages/domain/TodoItem.java

# Biên dịch với classpath
javac -classpath . com/baeldung/packages/*.java

# Chạy
java com.baeldung.packages.TodoApp
```

**Lưu ý**: Khi dùng IDE (IntelliJ, Eclipse, VS Code), IDE sẽ tự động quản lý package và import.

---

## Bổ Sung Kiến Thức Chuyên Gia

### Best Practices:
1. **Một class một file**, và package phải phản ánh chức năng rõ ràng.
2. Tránh package quá sâu (quá nhiều tầng) hoặc quá nông.
3. Sử dụng **package-private** (không ghi modifier) cho class chỉ dùng nội bộ package.
4. Java 9+ → Nên học **Java Modules** (`module-info.java`) để kiểm soát chặt chẽ hơn.
5. Trong dự án lớn, tuân thủ **Layered Architecture** (Controller → Service → Repository).

### Lỗi thường gặp:
- Quên khai báo `package` ở đầu file.
- Cấu trúc thư mục không khớp với package name.
- Import sai package → lỗi `cannot find symbol`.
- Xung đột tên class từ các thư viện khác nhau.

---