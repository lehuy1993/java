### Varargs là gì? 

**Varargs** = **Variable Arguments** (Số lượng tham số thay đổi).

Nghĩa là: Bạn có thể truyền **bao nhiêu tham số cũng được** vào một method, miễn là cùng kiểu dữ liệu.

Trước Java 5, nếu muốn truyền nhiều giá trị, bạn phải làm theo cách rất bất tiện. Varargs ra đời để giải quyết vấn đề đó.

---

### 1. Trước khi có Varargs (Cách cũ – Khó chịu)

Giả sử bạn muốn viết một method ghép nhiều chuỗi lại:

```java
// Cách cũ – Phải viết nhiều method
public String join(String a) { ... }
public String join(String a, String b) { ... }
public String join(String a, String b, String c) { ... }
// Và còn phải viết tiếp nếu cần 4, 5, 6... tham số → rất dài dòng!
```

Hoặc dùng mảng:

```java
public String join(String[] values) { ... }

// Gọi thì phải làm thế này:
String[] arr = {"A", "B", "C"};
join(arr);
```

---

### 2. Sử dụng Varargs (Cách mới – Rất tiện)

Chỉ cần thêm **ba chấm `...`** sau kiểu dữ liệu:

```java
public String join(String... values) {
    // values bên trong method là một mảng String[]
    String result = "";
    for (String s : values) {
        result += s + " ";
    }
    return result.trim();
}
```

**Cách gọi siêu đơn giản:**

```java
join();                    // Truyền 0 tham số
join("Hello");             // 1 tham số
join("Hello", "World");    // 2 tham số
join("Java", "is", "awesome", "and", "easy");  // 5 tham số
```

---

### 3. Quy Tắc Quan Trọng Khi Dùng Varargs

1. **Chỉ được có 1 varargs** trong một method.
2. **Varargs phải là tham số cuối cùng**.

Ví dụ đúng:
```java
public void method(String name, int age, String... hobbies)
```

Ví dụ sai:
```java
public void method(String... hobbies, int age)  // Sai!
```

---

### 4. Ví Dụ Thực Tế (Dễ Hiểu)

**Ví dụ 1: Tính tổng nhiều số**

```java
public int sum(int... numbers) {
    int total = 0;
    for (int num : numbers) {
        total += num;
    }
    return total;
}

// Gọi:
sum(1, 2, 3);        // = 6
sum(10, 20, 30, 40); // = 100
sum();               // = 0 (không truyền gì)
```

**Ví dụ 2: In log với nhiều thông tin**

```java
public void log(String level, String... messages) {
    System.out.println("[" + level + "]");
    for (String msg : messages) {
        System.out.println(" - " + msg);
    }
}

log("INFO", "User logged in", "Email sent");
```

---

### 5. Lưu Ý & Best Practices

- Bên trong method, `values` là một **mảng** (`String[]`, `int[]`...).
- Bạn có thể truyền mảng trực tiếp vào varargs.
- Nên dùng varargs khi số lượng tham số **không cố định**.
- Tránh lạm dụng varargs với kiểu generic (List<T>..., Map<T>... ) vì có thể gây lỗi **Heap Pollution** (lỗi runtime khó debug).

**Mẹo hay**: Nhiều method trong Java chuẩn dùng varargs, ví dụ:
- `String.format(String format, Object... args)`
- `System.out.printf(String format, Object... args)`
- `List.of(...)`, `Set.of(...)` (Java 9+)

