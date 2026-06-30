### **1. Switch là gì? Tại sao nên dùng?**

`switch` là cấu trúc giúp **chọn một nhánh code** dựa trên giá trị của một biến.  

Nó thay thế cho chuỗi `if-else` dài dòng, làm code **sạch hơn, dễ đọc hơn**.

**Ví dụ minh họa:**

```java
// Cách cũ (if-else) - Khó đọc
if (animal.equals("DOG") || animal.equals("CAT")) {
    result = "domestic animal";
} else if (animal.equals("TIGER")) {
    result = "wild animal";
} else {
    result = "unknown animal";
}
```

**Dùng `switch` sẽ đẹp hơn nhiều:**

```java
switch (animal) {
    case "DOG":
    case "CAT":
        result = "domestic animal";
        break;
    case "TIGER":
        result = "wild animal";
        break;
    default:
        result = "unknown animal";
        break;
}
```

---

### **2. Cú pháp cơ bản của Switch (Traditional Switch)**

```java
switch (biến_để_kiểm_tra) {
    case giá_trị_1:
        // code
        break;
    case giá_trị_2:
        // code
        break;
    default:           // Trường hợp không khớp với case nào
        // code
        break;
}
```

**Quy tắc quan trọng:**

- `break` dùng để **thoát khỏi switch**. Nếu quên `break`, code sẽ **tiếp tục chạy** xuống các case bên dưới (**fall-through**).
- `default` là nhánh mặc định (không bắt buộc, nhưng nên có).

**Ví dụ fall-through (hành vi nguy hiểm nếu quên break):**

```java
switch (day) {
    case "MONDAY":
        System.out.println("Học Java");
    case "TUESDAY":
        System.out.println("Học Spring");  // Sẽ in cả 2 dòng nếu day = MONDAY
}
```

---

### **3. Những Kiểu Dữ Liệu Được Hỗ Trợ**

Switch hỗ trợ các kiểu sau:

- `byte`, `short`, `int`, `char` (và các wrapper tương ứng)
- `String` (từ Java 7)
- `enum` (từ Java 5)

**Không hỗ trợ**: `long`, `float`, `double`, boolean, và các object khác.

---

### **4. Switch Expression (Phiên Bản Mới – Java 14+)**

Từ Java 14, `switch` được nâng cấp thành **expression** (có thể gán giá trị trực tiếp).

**Cú pháp mới (rất đẹp):**

```java
String result = switch (animal) {
    case "DOG", "CAT" -> "domestic animal";
    case "TIGER"      -> "wild animal";
    default           -> "unknown animal";
};
```

**Ưu điểm của Switch Expression:**

- Dùng `->` thay vì `:` và `break`
- **Không fall-through** (tự động dừng sau mỗi case)
- Có thể dùng **code block** với `yield`:

```java
int days = switch (month) {
    case JANUARY, MARCH, MAY, JULY, AUGUST, OCTOBER, DECEMBER -> 31;
    case APRIL, JUNE, SEPTEMBER, NOVEMBER -> 30;
    case FEBRUARY -> {
        int year = 2025;
        yield (year % 4 == 0) ? 29 : 28;   // năm nhuận
    }
};
```
---
### **4. Returning Inside Switch Expressions**

Đây là điểm **rất quan trọng** và dễ nhầm lẫn:

- Trong **Switch Statement** (cũ): Bạn **có thể dùng `return`** bên trong.
- Trong **Switch Expression** (mới): **Không được dùng `return`** để trả giá trị ra ngoài.

**Ví dụ đúng:**

```java
// Switch Statement (cũ) - Dùng return được
switch (month) {
    case JANUARY, JUNE, JULY -> { return 3; }
    default -> { return 0; }
}
```

**Ví dụ sai (không compile):**

```java
// Switch Expression (mới) - Dùng return sẽ lỗi
var result = switch (month) {
    case JANUARY, JUNE, JULY -> { return 3; }   // LỖI!
    default -> { return 0; }
};
```

**Cách đúng trong Switch Expression:**

Dùng **`yield`** khi cần viết code block dài:

```java
var days = switch (month) {
    case JANUARY, MARCH, MAY, JULY, AUGUST, OCTOBER, DECEMBER -> 31;
    case FEBRUARY -> {
        int year = LocalDate.now().getYear();
        yield (year % 4 == 0 && year % 100 != 0) || (year % 400 == 0) ? 29 : 28;
    }
    default -> 30;
};
```

**Tóm tắt quy tắc**:
- Switch Expression → Dùng `yield` để trả giá trị.
- Switch Statement → Dùng `return` hoặc gán biến.

---

### **5. Exhaustiveness (Tính đầy đủ của các case)**

Đây là một thay đổi **rất hay** của Switch Expression.

- **Switch Statement** (cũ): Không bắt buộc phải liệt kê hết tất cả các trường hợp.
- **Switch Expression** (mới): **Bắt buộc phải bao quát tất cả các giá trị có thể** (exhaustive), nếu không compiler sẽ báo lỗi.

**Ví dụ sai (không compile):**

```java
var result = switch (day) {     // Day là enum có 7 ngày
    case MONDAY, TUESDAY -> "Weekday";
    // Thiếu các ngày khác → LỖI!
};
```

**Cách sửa (đầy đủ):**

```java
var result = switch (day) {
    case MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY -> "Weekday";
    case SATURDAY, SUNDAY -> "Weekend";
    // Không cần default nếu đã cover hết enum
};
```

**Lợi ích**: Compiler giúp bạn phát hiện trường hợp thiếu, tránh bug tiềm ẩn.

---
### **6. Bổ Sung Kiến Thức Thực Tế**

**Nên dùng khi nào?**
- Số lượng trường hợp **hạn chế** và **không thay đổi thường xuyên** (trạng thái, loại, ngày trong tuần…).
- Code cần **đọc nhanh**.

**Không nên dùng khi:**
- Số lượng case quá nhiều (trên 10–15) → Nên dùng **polymorphism** hoặc **Strategy Pattern**.
- Logic phức tạp, dễ thay đổi → Dùng `if-else` hoặc bảng mapping.

**Best Practices:**
- Luôn có `default` case.
- Dùng **Switch Expression** nếu dùng Java 14+ (rất khuyến khích).
- Kết hợp với `enum` để code an toàn và rõ ràng hơn.

**Ví dụ đẹp với Enum:**

```java
public enum Day { MONDAY, TUESDAY, ... }

String activity = switch (day) {
    case MONDAY, TUESDAY -> "Học Java";
    case SATURDAY, SUNDAY -> "Nghỉ ngơi";
    default -> "Làm việc";
};
```

---
