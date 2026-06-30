### **1. Giới thiệu về forEach()**

`forEach()` được giới thiệu từ **Java 8**, là một phương thức thuộc interface `Iterable` (Collection kế thừa từ nó).

Mục đích: Cung cấp cách **ngắn gọn, hiện đại** để duyệt qua các phần tử của Collection.

Cú pháp chính:

```java
void forEach(Consumer<? super T> action)
```

Nó nhận vào một **Consumer** (hàm lambda) và thực thi action đó với **mỗi phần tử**.

---

### **2. Sử dụng forEach() cơ bản**

**So sánh với Enhanced for-loop:**

```java
// Cách cũ (Enhanced for-loop)
List<String> names = List.of("Larry", "Steve", "James", "Conan", "Ellen");

for (String name : names) {
    System.out.println(name);
}
```

```java
// Cách mới (forEach)
names.forEach(name -> System.out.println(name));

// Hoặc ngắn hơn với method reference
names.forEach(System.out::println);
```

---

### **3. forEach() với Map**

Map **không phải là Iterable**, nên có `forEach()` riêng (nhận `BiConsumer`).

```java
Map<Integer, String> map = new HashMap<>();
map.put(1, "Larry");
map.put(2, "Steve");
map.put(3, "James");

map.forEach((key, value) -> System.out.println(key + " = " + value));
```

Hoặc duyệt qua `entrySet()`:

```java
map.entrySet().forEach(entry -> 
    System.out.println(entry.getKey() + " = " + entry.getValue()));
```

---

### **4. forEach() với Parallel Stream**

Dùng cho collection lớn để tận dụng đa lõi CPU:

```java
names.parallelStream().forEach(System.out::println);
```

**Lưu ý**: Thứ tự thực thi **không đảm bảo**, và tốn nhiều tài nguyên hơn.

---

### **5. Những Điều KHÔNG NÊN Làm Với forEach() (Rất Quan Trọng)**

#### 5.1. Không dùng trực tiếp trên Array

```java
String[] array = {"A", "B", "C"};
array.forEach(...);        // LỖI - Array không có forEach()
```

**Cách đúng**:

```java
Arrays.stream(array).forEach(System.out::println);
```

#### 5.2. Không được sửa Collection trong lúc duyệt

```java
names.forEach(name -> {
    if (name.equals("Larry")) {
        names.remove(name);   // → ConcurrentModificationException
    }
});
```

#### 5.3. Không dùng break / continue

```java
names.forEach(name -> {
    if (name.equals("Steve")) {
        break;        // LỖI - Không compile
    }
});
```

#### 5.4. Không thay đổi biến counter bên ngoài

```java
int count = 0;
names.forEach(name -> count++);   // LỖI - Variable must be final/effectively final
```

**Giải pháp**: Dùng `AtomicInteger` nếu thật sự cần.

#### 5.5. Không truy cập phần tử trước/sau

`forEach()` không cung cấp index, nên không biết được phần tử trước hay sau.

---

### **6. So sánh forEach() với các vòng lặp khác**

| Tiêu chí                        | Traditional for | Enhanced for | forEach()          |
|--------------------------------|-----------------|--------------|--------------------|
| Có index                        | Có              | Không        | Không              |
| Có thể break/continue           | Có              | Có           | Không              |
| Có thể sửa Collection           | Có              | Không (an toàn) | Không (nguy hiểm) |
| Parallel dễ dàng                | Khó             | Khó          | Dễ (`parallelStream`) |
| Code ngắn gọn                   | Trung bình      | Tốt          | **Tốt nhất**       |
| Iterator loại                   | External        | External     | **Internal**       |

**Internal Iterator** (`forEach`): Bạn chỉ nói **"làm gì"**, Java lo phần **"làm như thế nào"**.

**External Iterator** (for-loop): Bạn tự kiểm soát toàn bộ quá trình lặp.

---

### **Kết luận & Best Practices**

- Dùng `forEach()` khi: Muốn code ngắn gọn, logic đơn giản, chỉ đọc hoặc thực hiện action.
- Dùng **Enhanced for-loop** hoặc **Stream** khi: Cần break, modify collection, hoặc logic phức tạp.
- Ưu tiên **method reference** (`System.out::println`) để code sạch hơn.
- Tránh lạm dụng `parallelStream()` trừ khi collection rất lớn và operation không phụ thuộc thứ tự.

---
