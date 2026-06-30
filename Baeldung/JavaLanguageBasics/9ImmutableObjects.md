### **1. Immutable Object là gì?**

**Immutable Object** (đối tượng bất biến) là object mà **trạng thái nội bộ (internal state) không thay đổi** sau khi đã được tạo xong.

Một khi object được khởi tạo, bạn **không thể thay đổi** giá trị của nó nữa. Mọi operation "thay đổi" thực chất sẽ trả về **một object mới**.

**Ví dụ kinh điển: String**

```java
String name = "baeldung";
String newName = name.replace("dung", "----");

System.out.println(name);     // vẫn là "baeldung"
System.out.println(newName);  // là "bael----"s
```

`String` là immutable → rất an toàn và được dùng rộng rãi.

---

### **2. Tại sao cần Immutable Objects? (Lợi ích)**

1. **Thread-safe**: Có thể chia sẻ giữa nhiều thread mà không cần synchronization.
2. **Không có side-effect**: An toàn khi truyền vào method.
3. **Dễ cache**: Có thể lưu vào Map, Set mà không lo thay đổi.
4. **Dễ debug và bảo trì**.
5. **Hỗ trợ functional programming**.

**Nhược điểm**: Mỗi lần "thay đổi" phải tạo object mới → tốn bộ nhớ (nhưng JVM đã tối ưu rất tốt cho String, Integer...).

---

### **3. Cách Tạo Immutable Class trong Java**

#### **Quy tắc cốt lõi (theo Baeldung + Best Practices)**

1. **Khai báo class `final`** (không cho kế thừa).
2. **Tất cả fields đều `private final`**.
3. **Không có setter**.
4. **Khởi tạo tất cả fields trong constructor** (deep copy nếu cần).
5. **Không cho phép thay đổi nội bộ** (defensive copy).
6. **Getter trả về bản sao** nếu field là mutable object.

#### **Ví dụ triển khai đúng**

```java
public final class Money {
    private final double amount;
    private final Currency currency;   // mutable object

    public Money(double amount, Currency currency) {
        this.amount = amount;
        this.currency = Objects.requireNonNull(currency); // defensive
    }

    public double getAmount() {
        return amount;
    }

    public Currency getCurrency() {
        return currency;   // Currency thường immutable, nhưng vẫn cẩn thận
    }

    // Method "thay đổi" → trả object mới
    public Money add(double value) {
        return new Money(this.amount + value, this.currency);
    }
}
```

---

### **4. Xử lý Mutable Fields (Rất Quan Trọng)**

Nếu field là object mutable (List, Date, Map...), bạn **phải defensive copy**.

**Cách đúng:**

```java
public final class Student {
    private final String name;
    private final List<String> courses;   // mutable

    public Student(String name, List<String> courses) {
        this.name = name;
        this.courses = List.copyOf(courses);        // Java 10+ defensive copy
    }

    public List<String> getCourses() {
        return List.copyOf(courses);   // trả bản sao
    }
}
```

---

### **5. Immutable trong Java Standard Library**

Nhiều class built-in là immutable:
- `String`, `Integer`, `Long`, `Double`...
- `LocalDateTime`, `Instant`, `BigDecimal`, `UUID`
- Collections: `List.of()`, `Set.of()`, `Map.of()` (Java 9+)

---

### **6. Lưu Ý & Best Practices (Kiến thức bổ sung)**

- **Reflection** có thể phá immutability (set private field) → nhưng đây là hack, không nên dùng.
- Dùng **Lombok**: `@Value` hoặc `@Immutable` để tự động generate.
- **Records** (Java 16+): Cách đơn giản nhất để tạo immutable object.

```java
public record Person(String name, int age) { }
```

- Khi thiết kế API: Ưu tiên immutable cho **Value Objects** (Money, Email, Address...).
- Kết hợp với **Builder Pattern** cho object có nhiều fields.

---

### **Kết luận**

**Immutable Objects** là một trong những khái niệm quan trọng nhất trong Java hiện đại. Chúng mang lại:
- An toàn thread
- Code dễ dự đoán
- Dễ bảo trì

**Nguyên tắc vàng**:  
**"Nếu không cần thay đổi trạng thái → hãy làm nó immutable"**