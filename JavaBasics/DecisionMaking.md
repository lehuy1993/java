
# Decision Making in Java

Decision-making statements trong Java cho phép thực hiện một khối lệnh dựa trên điều kiện. Tương tự như đời sống thực tế, Java có các cấu trúc điều khiển sau:

## Các loại câu lệnh điều kiện:

| Loại câu lệnh | Mục đích sử dụng | Ví dụ |
|---------------|------------------|-------|
| if            | Kiểm tra 1 điều kiện | `if (age >= 18)` |
| if-else       | Hai hướng lựa chọn | `if (x > y) {...} else {...}` |
| nested-if     | Điều kiện lồng nhau | `if (x > 10) { if (y > 5) {...} }` |
| if-else-if    | Nhiều điều kiện | `if (marks >= 90) {...} else if (...)` |
| switch-case   | Kiểm tra giá trị cụ thể | `switch (day) { case 1: ... }` |
| break         | Thoát vòng lặp/switch | `break;` |
| continue      | Bỏ qua vòng lặp hiện tại | `continue;` |
| return        | Thoát khỏi phương thức | `return result;` |

---

## 1. `if` Statement

- Thực thi khối lệnh khi điều kiện đúng.
- Nếu không dùng `{}`, chỉ dòng lệnh đầu tiên sau `if` được thực hiện có điều kiện.

```java
if (i < 15)
    System.out.println("Inside If block");
System.out.println("10 is less than 15"); // luôn chạy
```
#### if Statement Execution Flow

![alt text](image-6.png)

#### 🧪 Example

```java
// Java program to illustrate 
// if statement without curly block
import java.util.*;

class Geeks {
    public static void main(String args[])
    {
        int i = 10;

        if (i < 15)
          
            // part of if block(immediate one statement
            // after if condition)
            System.out.println("Inside If block");

        // always executes as it is outside of if block
        System.out.println("10 is less than 15");

        // This statement will be executed
        // as if considers one statement by default again
        // below statement is outside of if block
        System.out.println("I am Not in if");
    }
}
```

**Output**
```
Inside If block
10 is less than 15
I am Not in if
```

---

## 2. `if-else` Statement

- Nếu điều kiện đúng: thực hiện khối `if`.
- Nếu sai: thực hiện khối `else`.

```java
if (i < 15)
    System.out.println("i is smaller than 15");
else
    System.out.println("i is greater than 15");
```
#### if-else Statement Execution flow

![alt text](image-7.png)

#### 🧪 Example

```java
// Java program to demonstrate 
// the working of if-else statement
import java.util.*;

class Geeks {
    public static void main(String args[])
    {
        int i = 10;

        if (i < 15)
            System.out.println("i is smaller than 15");
        else
            System.out.println("i is greater than 15");
    }
}

```

**Output**
```
i is smaller than 15

```

---

## 3. `nested-if` Statement

- Cho phép lồng `if` trong `if` để kiểm tra nhiều điều kiện.

```java
if (i == 10 || i < 15) {
    if (i < 15)
        System.out.println("i is smaller than 15");
    if (i < 12)
        System.out.println("i is smaller than 12 too");
}
```
#### nested-if Statement Execution Flow

![alt text](image-8.png)

#### 🧪 Example

```java
// Java program to demonstrate the 
// working of nested-if statement
import java.util.*;

class Geeks {
    public static void main(String args[])
    {
        int i = 10;

        if (i == 10 || i < 15) {
          
            // First if statement
            if (i < 15)
                System.out.println("i is smaller than 15");

            // Nested - if statement
            // Will only be executed if statement above
            // it is true
            if (i < 12)
                System.out.println(
                    "i is smaller than 12 too");
        }
        else {
            System.out.println("i is greater than 15");
        }
    }
}

```

**Output**
```
i is smaller than 15
i is smaller than 12 too
```
---

## 4. `if-else-if` Ladder

- Kiểm tra nhiều điều kiện khác nhau.
- Thực hiện khối đầu tiên có điều kiện đúng, bỏ qua phần còn lại.

```java
if (i == 10)
    System.out.println("i is 10");
else if (i == 15)
    System.out.println("i is 15");
else
    System.out.println("i is not present");
```
#### if-else-if ladder Execution Flow

![alt text](image-9.png)

#### 🧪 Example

```java
// Java program to demonstrate the
//  working of if-else-if ladder
import java.util.*;

class Geeks {
    public static void main(String args[])
    {
        int i = 20;

        if (i == 10)
            System.out.println("i is 10");
        else if (i == 15)
            System.out.println("i is 15");
        else if (i == 20)
            System.out.println("i is 20");
        else
            System.out.println("i is not present");
    }
}
```

**Output**
```
i is 20

```
---

## 5. `switch-case` Statement

- Dùng khi có nhiều giá trị cụ thể để so sánh.
- Dùng `break` để tránh thực hiện tiếp các case khác (fall-through).
- **Biểu thức trong `switch`** có thể là các kiểu: `byte`, `short`, `int`, `char`, hoặc **enum**.
- **Từ Java 7**, `switch` hỗ trợ cả kiểu **String**:

```java
switch (num) {
    case 5:
        System.out.println("It is 5");
        break;
    case 20:
        System.out.println("It is 20");
        break;
    default:
        System.out.println("Not present");
}
```
- **Không được phép có giá trị `case` trùng lặp**, ví dụ:
  ```java
  switch (x) {
      case 1:
      case 1: // ❌ Compile-time error
  }
  ```

- **`default` là tùy chọn**, nhưng nên dùng để xử lý các giá trị không mong đợi.

- **`break` rất quan trọng** trong `switch`. Nếu bỏ qua `break`, chương trình sẽ tiếp tục chạy các `case` tiếp theo, dẫn đến lỗi logic (hiện tượng *fall-through*).

```java
int day = 2;
switch (day) {
    case 1:
        System.out.println("Monday");
    case 2:
        System.out.println("Tuesday"); // Sẽ in cả dòng này và các dòng sau nếu không có break
    case 3:
        System.out.println("Wednesday");
        break;
}
```

**Kết quả**:
```
Tuesday
Wednesday
```

- Có thể cố ý dùng fall-through cho các case xử lý chung:

```java
switch (ch) {
    case 'a':
    case 'e':
    case 'i':
    case 'o':
    case 'u':
        System.out.println("Vowel");
        break;
    default:
        System.out.println("Consonant");
}
```

---



- Dùng khi có nhiều giá trị cụ thể để so sánh.
- Dùng `break` để tránh thực hiện tiếp các case khác (fall-through).
- Hỗ trợ từ Java 7: String cũng có thể dùng trong `switch`.

```java
switch (num) {
    case 5:
        System.out.println("It is 5");
        break;
    case 20:
        System.out.println("It is 20");
        break;
    default:
        System.out.println("Not present");
}
```

#### switch Statements Execution Flow


![alt text](image-11.png)

#### 🧪 Example

```java
// Java program to demonstrates the
//  working of switch statements
import java.io.*;

class Geeks {
    public static void main(String[] args)
    {
        int num = 20;
        switch (num) {
        case 5:
            System.out.println("It is 5");
            break;
        case 10:
            System.out.println("It is 10");
            break;
        case 15:
            System.out.println("It is 15");
            break;
        case 20:
            System.out.println("It is 20");
            break;
        default:
            System.out.println("Not present");
        }
    }
}
```

**Output**
```
It is 20

```
---

## 6. Jump Statements

#### 🔹 `break`
- Dùng để:
  - **Thoát khỏi vòng lặp** (`for`, `while`, `do-while`) ngay lập tức.
  - **Thoát khỏi `switch-case`** sau khi thực hiện xong một `case`.
  - **Không nên lạm dụng** vì có thể làm giảm khả năng đọc của mã nguồn.
- Example:
```java
for (int i = 0; i < 10; i++) {
    if (i == 5)
        break;
    System.out.println(i);
}
```
### `continue`
- Bỏ qua phần còn lại của vòng lặp trong lần lặp hiện tại và tiếp tục vòng lặp kế tiếp.
- Thường dùng khi muốn bỏ qua một điều kiện cụ thể trong vòng lặp.

```java
for (int i = 0; i < 10; i++) {
    if (i % 2 == 0)
        continue;
    System.out.print(i + " ");
}
```

### `return`
- Dùng để thoát khỏi phương thức đang chạy và trả về giá trị (nếu có).

```java
public static int multiply(int a, int b) {
    if (a == 0 || b == 0)
        return 0;
    return a * b;
}

```
#### Note: 
- break, continue, và return là công cụ hữu ích nhưng cần được sử dụng một cách có kiểm soát để đảm bảo logic chương trình rõ ràng và dễ bảo trì.

---

## So sánh `if-else` vs `switch-case`

| Tiêu chí         | if-else                          | switch-case                            |
|------------------|----------------------------------|----------------------------------------|
| Mục đích         | Kiểm tra điều kiện linh hoạt     | So sánh giá trị chính xác              |
| Khả năng đọc     | Tốt với ít điều kiện             | Tốt với nhiều giá trị cụ thể           |
| Hiệu suất        | Chậm hơn khi có nhiều điều kiện  | Nhanh hơn, tối ưu                      |
| Tính linh hoạt   | Hỗ trợ biểu thức phức tạp        | Chỉ hỗ trợ so sánh giá trị             |

---

## Best Practices

- Dùng `switch` cho nhiều giá trị cụ thể.
- Tránh lồng nhiều `if`.
- Luôn thêm `default` trong `switch`.
- Dùng `if-else` khi cần kiểm tra phạm vi hoặc điều kiện phức tạp.

---

**Nguồn**: [GeeksForGeeks - Decision Making in Java](https://www.geeksforgeeks.org/java/decision-making-javaif-else-switch-break-continue-jump/)

---

## 📘 Bổ sung kiến thức nâng cao

### 🔁 Sự khác biệt giữa `break` và `continue` trong vòng lặp

| Câu lệnh   | Tác dụng |
|------------|----------|
| `break`    | Dừng toàn bộ vòng lặp ngay lập tức và thoát khỏi nó. |
| `continue` | Bỏ qua phần còn lại của vòng lặp hiện tại, chuyển sang lần lặp tiếp theo. |

Ví dụ:

```java
for (int i = 1; i <= 5; i++) {
    if (i == 3)
        break; // Vòng lặp kết thúc khi i = 3
    System.out.println(i);
}
```

```java
for (int i = 1; i <= 5; i++) {
    if (i == 3)
        continue; // Bỏ qua khi i = 3
    System.out.println(i);
}
```

---

### 🔄 Khi nào nên dùng `switch` thay vì `if-else-if`

- **Sử dụng `switch`** khi:
  - Có một biến cụ thể cần kiểm tra với **nhiều giá trị cố định**.
  - Giá trị so sánh là `int`, `char`, `enum`, `String` (Java 7+).
  - Bạn muốn chương trình rõ ràng, dễ đọc, và tránh nhiều `else if`.

- **Sử dụng `if-else-if`** khi:
  - Các điều kiện là **biểu thức phức tạp** (so sánh phạm vi, toán tử logic).
  - Không thể dùng `switch` vì điều kiện không phải giá trị cố định.

---

### ⚠️ Tránh lỗi thường gặp khi dùng `if`, `else`, và `switch`

- Quên dấu ngoặc `{}` khiến logic không đúng khi thêm nhiều dòng lệnh.
- Không dùng `break` trong `switch` dẫn đến hiện tượng fall-through.
- So sánh `String` nên dùng `.equals()` thay vì `==` trong `if`:

```java
String s = "hello";
if (s == "hello") // KHÔNG nên
if ("hello".equals(s)) // ✅ An toàn
```

---

### 🔍 Tips chuyên sâu

- `switch` trong Java 14+ hỗ trợ **Switch Expressions** (trả về giá trị):

```java
String result = switch (day) {
    case 1 -> "Monday";
    case 2 -> "Tuesday";
    default -> "Unknown";
};
```

- Dùng `return` trong `void` method để thoát sớm thay vì dùng `if` lồng nhau:

```java
void checkAge(int age) {
    if (age < 18) {
        System.out.println("Too young");
        return;
    }
    System.out.println("Access granted");
}
```

---

#### ✅ Ghi nhớ
- Chỉ dùng if khi có một điều kiện đơn.
- Dùng if-else if khi có nhiều điều kiện cần phân nhánh.
- Dùng switch khi giá trị cần so sánh là int, char, String, enum.
- Toán tử ?: giúp viết code ngắn gọn hơn.

---

