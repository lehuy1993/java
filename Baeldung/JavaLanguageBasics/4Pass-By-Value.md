# Pass-By-Value Trong Java – Cơ Chế Truyền Tham Số

## 1. Tổng Quan
Java **luôn luôn sử dụng Pass-by-Value** (truyền theo giá trị). 

Điều này gây nhầm lẫn cho nhiều người vì khi truyền **object**, ta có thể thay đổi nội dung của object từ bên trong method. Tuy nhiên, bản chất vẫn là **pass-by-value**.

**Khác biệt quan trọng**:
- **Primitive types** (int, double, boolean...): Truyền bản sao giá trị.
- **Object types** (class, interface...): Truyền bản sao **reference** (địa chỉ) của object.

---

## 2. Pass-by-Value vs Pass-by-Reference

- **Pass-by-Value**: Truyền bản sao. Thay đổi trong method **không ảnh hưởng** đến biến gốc.
- **Pass-by-Reference**: Truyền chính object. Thay đổi trong method **ảnh hưởng trực tiếp** đến object gốc.

**Java**: Luôn là **Pass-by-Value**, ngay cả với object (chỉ copy reference).

---

## 3. Truyền Primitive Types

```java
public class PrimitivesExample {
    
    public static void main(String[] args) {
        int a = 10;
        int b = 20;
        
        System.out.println("Trước: a = " + a + ", b = " + b);
        modifyPrimitives(a, b);
        System.out.println("Sau: a = " + a + ", b = " + b);  // Vẫn là 10 và 20
    }
    
    public static void modifyPrimitives(int x, int y) {
        x = 99;
        y = 88;
        System.out.println("Trong method: x = " + x + ", y = " + y);
    }
}
```

**Giải thích**: Khi gọi `modifyPrimitives(a, b)`, Java tạo **bản sao** của `a` và `b`. Thay đổi `x`, `y` chỉ ảnh hưởng đến bản sao.

---

## 4. Truyền Object References

```java
class Person {
    String name;
    
    Person(String name) {
        this.name = name;
    }
}

public class ObjectExample {
    
    public static void main(String[] args) {
        Person p1 = new Person("Alice");
        Person p2 = new Person("Bob");
        
        System.out.println("Trước: " + p1.name + ", " + p2.name);
        modifyObjects(p1, p2);
        System.out.println("Sau: " + p1.name + ", " + p2.name);
        // Kết quả: Alice -> Charlie, Bob vẫn là Bob
    }
    
    public static void modifyObjects(Person a, Person b) {
        a.name = "Charlie";     // Thay đổi nội dung object → ảnh hưởng gốc
        
        b = new Person("David"); // Gán object mới → không ảnh hưởng biến gốc
        b.name = "Eve";
    }
}
```

**Giải thích**:
- `a.name = "Charlie"` → Thay đổi **nội dung object** (cùng reference) → ảnh hưởng ngoài method.
- `b = new Person(...)` → Gán **reference mới** cho tham số → không ảnh hưởng biến `p2` bên ngoài.

---

## 5. Bổ Sung Kiến Thức Chuyên Gia

### Tại sao nhiều người nhầm là Pass-by-Reference?
Vì khi truyền object, ta có thể **mutate** (thay đổi trạng thái) của object. Nhưng reference bản thân nó vẫn được truyền theo kiểu **value** (copy reference).

### Best Practices & Lưu Ý:
1. **Immutable objects** (String, Integer, LocalDateTime...) → Không thể thay đổi nội dung sau khi tạo.
2. Muốn thay đổi giá trị primitive → Dùng **wrapper class**, array, hoặc trả về giá trị mới.
3. Muốn "pass-by-reference" thực sự → Có thể dùng **array** hoặc **wrapper object** (nhưng không khuyến khích).
4. Trong code thực tế, nên **trả về giá trị** (`return`) thay vì mutate parameter khi có thể.

**Ví dụ thay thế tốt**:
```java
// Thay vì mutate parameter
public int increase(int number) {
    return number + 1;
}

// Hoặc với object
public Person updateName(Person p, String newName) {
    p.setName(newName);  // mutate
    return p;
}
```

---