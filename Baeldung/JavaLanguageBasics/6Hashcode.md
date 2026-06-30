### ** `hashCode()` trong Java**

#### **1. `hashCode()` là gì?**
`hashCode()` là method trả về một số nguyên (`int`) đại diện cho đối tượng.  
Mục đích chính là hỗ trợ các cấu trúc dữ liệu **dựa trên Hash** như `HashMap`, `HashSet`, `Hashtable`.

Nó giúp tìm kiếm dữ liệu nhanh hơn rất nhiều so với duyệt tuyến tính.

---

#### **2. Mối Quan Hệ Giữa `equals()` và `hashCode()`**

Đây là phần **quan trọng nhất**:

- Nếu `a.equals(b) == true` → thì `a.hashCode() == b.hashCode()` **bắt buộc**.
- Ngược lại, nếu hai object có cùng `hashCode()` thì **không chắc** chúng `equals()` nhau (có thể bị collision).

**Quy tắc contract của `hashCode()`** (theo Java Specification):

1. **Consistent**: Trong cùng một lần chạy chương trình, nếu object không thay đổi thì `hashCode()` phải luôn trả về cùng một giá trị.
2. **Consistent with equals()**: Nếu hai object bằng nhau theo `equals()`, chúng phải có cùng `hashCode()`.
3. **Không bắt buộc unique**: Hai object khác nhau có thể có cùng `hashCode()` (nhưng càng ít collision càng tốt để hiệu năng cao).

---

#### **3. Ví Dụ Minh Họa**

**Ví dụ sai (Nguy hiểm):**

```java
@Override
public int hashCode() {
    return 1;   // Luôn trả về 1
}
```

→ Tất cả object đều rơi vào **cùng một bucket** → HashMap hoạt động như List bình thường (rất chậm).

**Ví dụ đúng (Khuyến nghị):**

```java
@Override
public int hashCode() {
    return Objects.hash(id, name, email);  // Java 7+
}
```

---

#### **4. Các Cách Implement `hashCode()`**

Baeldung đưa ra nhiều cách:

1. **Cách thủ công cơ bản** (dùng số nguyên tố 31):
2. **Dùng `Objects.hash()`** — cách ngắn và tốt nhất.
3. **IDE tự generate** (IntelliJ, Eclipse).
4. **Lombok** (`@EqualsAndHashCode`).
5. **Apache Commons Lang** (`HashCodeBuilder`).

**Ví dụ implement thủ công tốt:**

```java
@Override
public int hashCode() {
    int result = 1;
    result = 31 * result + (int) (id ^ (id >>> 32));
    result = 31 * result + (name == null ? 0 : name.hashCode());
    result = 31 * result + (email == null ? 0 : email.hashCode());
    return result;
}
```

**Tại sao dùng 31?**  
Vì `31 * i` có thể tối ưu bằng phép dịch bit (`i << 5 - i`), giúp chạy nhanh hơn.

---

#### **5. Heap Pollution & An Toàn Khi Dùng**

Khi dùng `hashCode()` với **generic types** (ví dụ `List<T>`), có nguy cơ **Heap Pollution** dẫn đến `ClassCastException` ở runtime.  

**Giải pháp**:
- Dùng `@SafeVarargs` nếu chắc chắn an toàn.
- Tránh trả reference của array varargs ra ngoài.

---

#### **6. `System.identityHashCode()`**

Dùng khi bạn muốn lấy **hashCode gốc** của object (dựa trên địa chỉ bộ nhớ), ngay cả khi class đã override `hashCode()`.

```java
System.identityHashCode(user1);   // HashCode theo identity
```

---

### **Tóm tắt Quan Trọng**

- Luôn override `hashCode()` nếu bạn override `equals()`.
- Nên dùng `Objects.hash(...)` cho đơn giản và an toàn.
- `hashCode()` ảnh hưởng rất lớn đến hiệu năng của `HashMap` / `HashSet`.
- Không nên dùng `hashCode()` để so sánh logic business (chỉ dùng `equals()` cho việc đó).

---
