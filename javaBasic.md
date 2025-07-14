# Java Identifiers 

## 1. Identifier là gì?

Trong Java, **identifier** (định danh) là tên được sử dụng để xác định các thành phần do lập trình viên định nghĩa như:

* Biến (variables)
* Phương thức (methods)
* Lớp (classes)
* Giao diện (interfaces)
* Gói (packages)

Nói cách khác, bất kỳ tên nào bạn đặt trong chương trình đều là một identifier.

---

## 2. Quy tắc đặt tên Identifier trong Java

Java có một số **quy tắc cú pháp** khi đặt tên định danh:

| Quy tắc                                                   | Mô tả                                           |
| --------------------------------------------------------- | ----------------------------------------------- |
| **Bắt đầu bằng chữ cái, dấu gạch dưới `_`, hoặc dấu `$`** | Không được bắt đầu bằng số.                     |
| **Các ký tự tiếp theo**                                   | Có thể là chữ cái, số, `_`, `$`.                |
| **Không trùng với từ khóa Java**                          | Ví dụ: `class`, `public`, `int`...              |
| **Phân biệt chữ hoa - thường**                            | `MyVar` và `myvar` là hai identifier khác nhau. |
| **Không giới hạn độ dài**                                 | Nhưng nên đặt ngắn gọn, rõ nghĩa.               |

#### Ví dụ:

```java
// Hợp lệ
int age;
double _salary;
String $name;
int soLuong;

// Không hợp lệ
int 1number;     // Bắt đầu bằng số
float class;     // "class" là từ khóa
String my-name;  // Dấu "-" không hợp lệ
```

---

## 3. Mỗi biến phải có tên duy nhất trong phạm vi

Trong Java, **mỗi biến phải được định danh bằng một tên duy nhất trong cùng phạm vi (scope)**.

> ✅ **Every Java variable must be identified with a unique name.**

Nếu bạn cố gắng khai báo hai biến trùng tên trong cùng phạm vi, trình biên dịch sẽ báo lỗi.

```java
public class Example {
    public static void main(String[] args) {
        int number = 10;
        int number = 20;  // ❌ Lỗi: "number" đã tồn tại
    }
}
```

Tuy nhiên, trong các khối lồng nhau, có thể dùng cùng tên, nhưng cần cẩn thận tránh gây nhầm lẫn:

```java
public class Example {
    public static void main(String[] args) {
        int number = 10;
        {
            int number = 20;  // ✅ Hợp lệ vì là block riêng biệt
            System.out.println(number);  // In ra 20
        }
        System.out.println(number);  // In ra 10
    }
}
```

---

## 4. Quy ước đặt tên (Naming Conventions)

Để mã dễ đọc, dễ bảo trì, Java có một số quy ước đặt tên phổ biến:

| Thành phần         | Quy ước đặt tên               | Ví dụ                        |
| ------------------ | ----------------------------- | ---------------------------- |
| Biến, phương thức  | `camelCase`                   | `studentName`, `getSalary()` |
| Lớp, Interface     | `PascalCase`                  | `Employee`, `Runnable`       |
| Hằng số (constant) | `UPPER_CASE_WITH_UNDERSCORES` | `MAX_SPEED`, `PI`            |

---

## 5. Phân biệt Identifier, Keyword và Literal

| Thành phần     | Ý nghĩa                                                            |
| -------------- | ------------------------------------------------------------------ |
| **Identifier** | Tên do lập trình viên tự định nghĩa                                |
| **Keyword**    | Từ khóa đặc biệt của Java như `if`, `while`, `public`, `static`... |
| **Literal**    | Giá trị cố định như `"Hello"`, `100`, `true`...                    |

---

## 6. Một số lưu ý khác

* Dù `$` và `_` hợp lệ, nhưng nên tránh dùng nếu không có lý do cụ thể.
* Không nên đặt tên trùng với các lớp trong thư viện Java (`String`, `System`, `List`...).
* Nên chọn tên mô tả đúng chức năng để mã rõ ràng, dễ hiểu.

---

## 7. Tổng kết

* Identifier là phần rất quan trọng trong Java.
* Cần tuân theo các quy tắc đặt tên để tránh lỗi biên dịch.
* Mỗi biến phải có tên duy nhất trong phạm vi của nó.
* Làm theo quy ước đặt tên giúp mã dễ đọc, dễ duy trì.

---
