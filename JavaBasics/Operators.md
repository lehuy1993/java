
# Java Operators

Toán tử trong Java là các ký hiệu đặc biệt được sử dụng để thực hiện các phép toán trên biến và giá trị. Việc sử dụng toán tử giúp bạn thao tác dữ liệu một cách hiệu quả và rõ ràng trong lập trình.

## Example

```java
// Java program to show the use of + and - operators
public class Geeks {  
    public static void main(String[] args) {
        int num1 = 500;
        int num2 = 100;
        int sum = num1 + num2;
        System.out.println("The Sum is: " + sum);
        int diff = num1 - num2;
        System.out.println("The Difference is: " + diff);
    }
}
```

**Output**
```
The Sum is: 600
The Difference is: 400
```

## Types of Operators in Java

1. Arithmetic Operators(Toán tử số học)
2. Unary Operators(Toán tử một ngôi)
3. Assignment Operator(Toán tử gán)
4. Relational Operators(Toán tử quan hệ)
5. Logical Operators(Toán tử logic)
6. Ternary Operator(Toán tử ba ngôi)
7. Bitwise Operators(Toán tử bit)
8. Shift Operators(Toán tử dịch bit)
9. `instanceof` operator(Toán tử instanceof)

---

## 1. Arithmetic Operators

Arithmetic Operators are used to perform simple arithmetic operations.

- `*` : Multiplication
- `/` : Division
- `%` : Modulo
- `+` : Addition
- `-` : Subtraction

### Note
- Phép chia / trên số nguyên sẽ làm tròn xuống phần nguyên (cắt bỏ phần thập phân).
- Toán tử chia dư % hữu ích khi kiểm tra số chẵn/lẻ.
```java
if (x % 2 == 0) System.out.println("even");
else System.out.println("odd ");
```

```java
class Geeks {
    public static void main (String[] args) {
        int a = 10, b = 3;
        String n1 = "15", n2 = "25";
        int a1 = Integer.parseInt(n1);
        int b1 = Integer.parseInt(n2);
        System.out.println("a + b = " + (a + b));
        System.out.println("a1 + b1 = " + (a1 + b1));
    }
}
```

**Output**
```
a + b = 13
a1 + b1 = 40
```

## 2. Unary Operators

Toán tử một ngôi chỉ cần **1 toán hạng** để hoạt động. Chúng thường được dùng để:

* Tăng hoặc giảm giá trị
* Phủ định số
* Đảo giá trị boolean

| Toán tử | Mô tả                                                |
| ------- | ---------------------------------------------------- |
| `+`     | Giữ nguyên giá trị dương (tự động ép kiểu lên `int`) |
| `-`     | Đổi dấu âm (phủ định giá trị)                        |
| `++`    | Tăng thêm 1 đơn vị                                   |
| `--`    | Giảm đi 1 đơn vị                                     |
| `!`     | Phủ định logic (true → false, false → true)          |

**Tăng/Giảm tiền tố và hậu tố**:

* **`++x` (tiền tố)**: tăng trước rồi dùng giá trị
* **`x++` (hậu tố)**: dùng giá trị trước rồi mới tăng
* Tương tự với `--x` và `x--`

```java
int a = 5;
System.out.println(++a); // 6 → tăng trước, rồi in ra
System.out.println(a--); // 6 → in ra trước, rồi giảm còn 5
System.out.println(-a);  // -5 → phủ định giá trị

boolean b = false;
System.out.println(!b); // true → đảo giá trị boolean
```

```java
class Geeks {
    public static void main(String[] args) {
        int a = 10, b = 10;
        System.out.println("Postincrement : " + (a++));
        System.out.println("Preincrement : " + (++a));
        System.out.println("Postdecrement : " + (b--));
        System.out.println("Predecrement : " + (--b));
    }
}
```

## 3. 📝 Toán tử gán (Assignment Operators)

Toán tử gán được dùng để **gán giá trị cho biến**. Toán tử `=` gán giá trị từ phải sang trái, nghĩa là biểu thức bên phải được tính trước rồi gán vào biến bên trái.

**Cú pháp chung:**

```java
biến = giá_trị;
```

### Các toán tử gán kết hợp:

| Toán tử | Mô tả           | Ví dụ                 |
| ------- | --------------- | --------------------- |
| `=`     | Gán             | `a = 10;`             |
| `+=`    | Cộng rồi gán    | `a += 5;` (a = a + 5) |
| `-=`    | Trừ rồi gán     | `a -= 3;`             |
| `*=`    | Nhân rồi gán    | `a *= 2;`             |
| `/=`    | Chia rồi gán    | `a /= 4;`             |
| `%=`    | Chia dư rồi gán | `a %= 3;`             |

```java
int a = 5;
a += 3; // tương đương a = a + 3;
System.out.println(a); // 8
```
```java
int a = 5;

a += 3;  // a = 8
a *= 2;  // a = 16
a -= 4;  // a = 12
a /= 3;  // a = 4
a %= 3;  // a = 1
```
📌 **Lưu ý:** Có thể kết hợp với toán tử bit như `&=`, `|=`, `^=`, `<<=`, `>>=`, `>>>=`.

---


## 4. 🔍 Toán tử quan hệ (Relational Operators)

| Toán tử | Mô tả             |
| ------- | ----------------- |
| `==`    | Bằng              |
| `!=`    | Không bằng        |
| `<`     | Nhỏ hơn           |
| `>`     | Lớn hơn           |
| `<=`    | Nhỏ hơn hoặc bằng |
| `>=`    | Lớn hơn hoặc bằng |

```java
int a = 5, b = 10;
System.out.println(a < b);  // true
```

---

## 5. ⚙️ Toán tử logic (Logical Operators)

Toán tử logic được dùng để kết hợp các điều kiện boolean:

| Toán tử | Mô tả                                                     |    |                                                           |
| ------- | --------------------------------------------------------- | -- | --------------------------------------------------------- |
| `&&`    | **AND** – Trả về `true` nếu **cả hai** điều kiện đều đúng |    |                                                           |
| \`      |                                                           | \` | **OR** – Trả về `true` nếu **ít nhất một** điều kiện đúng |
| `!`     | **NOT** – Đảo ngược giá trị boolean (true ⇄ false)        |    |                                                           |

📌 **Lưu ý:** Java sử dụng **short-circuit evaluation**:

* Với `&&`: nếu vế trái là `false`, vế phải **không được đánh giá** nữa.
* Với `||`: nếu vế trái là `true`, vế phải **không được đánh giá** nữa.

```java
boolean a = true, b = false;
System.out.println(a && b);  // false
System.out.println(a || b);  // true
System.out.println(!a);      // false
```

---

## 6. ❓ Toán tử ba ngôi (Ternary Operator)

Toán tử ba ngôi là cách viết ngắn gọn của cấu trúc `if-else`. Cú pháp:

```java
condition ? value_if_true : value_if_false;
```

📌 Nếu biểu thức `condition` trả về `true`, kết quả là `value_if_true`; ngược lại là `value_if_false`.

```java
int a = 10, b = 20;
int max = (a > b) ? a : b;
System.out.println("Giá trị lớn hơn là: " + max); // 20
```

👉 Có thể lồng ghép nhiều toán tử ba ngôi để thay cho nhiều nhánh `if-else`, nhưng cần đảm bảo dễ đọc.

```java
int x = 5, y = 10, z = 3;
int max = (x > y) ? (x > z ? x : z) : (y > z ? y : z);
System.out.println("Số lớn nhất: " + max); // 10
```

---

## 7. 🧠 Toán tử bit (Bitwise Operators)

Toán tử bit hoạt động trực tiếp trên các bit nhị phân của số nguyên. Chúng hữu ích khi cần xử lý dữ liệu ở mức thấp hoặc tối ưu hiệu suất.

| Toán tử | Mô tả                                            |                                                  |
| ------- | ------------------------------------------------ | ------------------------------------------------ |
| `&`     | Bitwise AND – cả hai bit là 1 → kết quả là 1     |                                                  |
| \`      | \`                                               | Bitwise OR – ít nhất một bit là 1 → kết quả là 1 |
| `^`     | Bitwise XOR – hai bit khác nhau → kết quả là 1   |                                                  |
| `~`     | Bitwise NOT – đảo ngược tất cả bit (phủ định 1s) |                                                  |

```java
int a = 0b1010; // 10
int b = 0b1100; // 12

System.out.println(a & b); // 8  → 0b1000
System.out.println(a | b); // 14 → 0b1110
System.out.println(a ^ b); // 6  → 0b0110
System.out.println(~a);    // -11 → phủ định toàn bộ bit
```

📌 **Lưu ý:** Các toán tử bit thường kết hợp với dịch bit (`<<`, `>>`) để thao tác hiệu quả trên bit.

---


## 8. ⏩ Toán tử dịch bit (Shift Operators)

Toán tử dịch bit được dùng để **dịch các bit sang trái hoặc phải**, tương đương với **nhân hoặc chia cho 2^n**:

| Toán tử | Mô tả                                                       |
| ------- | ----------------------------------------------------------- |
| `<<`    | Dịch trái – nhân số với 2^n (thêm bit 0 vào bên phải)       |
| `>>`    | Dịch phải – chia số cho 2^n, giữ lại bit dấu                |
| `>>>`   | Dịch phải không dấu – chia cho 2^n, thêm bit 0 vào bên trái |

```java
int a = 10; // 0b1010
System.out.println(a << 1);  // 20 (dịch trái 1 bit → nhân 2)
System.out.println(a >> 1);  // 5  (dịch phải 1 bit → chia 2)
System.out.println(a >>> 1); // 5  (với số dương, >> và >>> giống nhau)
```

📌 **Lưu ý:** `>>>` hữu ích khi làm việc với số âm và muốn thao tác ở dạng nhị phân không dấu.

---


## 9. 🔎 Toán tử `instanceof`

Toán tử `instanceof` dùng để **kiểm tra kiểu đối tượng** – liệu một biến có thuộc kiểu lớp nào đó hoặc interface hay không.

**Cú pháp:**

```java
biến instanceof TênLớp
```

Trả về `true` nếu biến là một thể hiện (instance) của lớp hoặc interface tương ứng.

```java
class Animal {}
class Dog extends Animal {}

Animal a = new Dog();
System.out.println(a instanceof Animal); // true
System.out.println(a instanceof Dog);    // true
```

📌 Dùng phổ biến trong xử lý đa hình (polymorphism) để kiểm tra trước khi ép kiểu (cast).

---

## Precedence and Associativity of Java Operators

Operators have rules that determine their precedence and associativity.

![alt text](image-5.png)


```java
class Geeks {
    public static void main(String[] args) {
        int a = 20, b = 10, d = 20, e = 40, f = 30;
        System.out.println("a+b/d = " + (a + b / d));
    }
}
```
## 10. ✅ Ưu điểm và Nhược điểm của toán tử

### ✅ Ưu điểm:

* Cú pháp ngắn gọn, dễ đọc và dễ viết khi xử lý các phép toán.
* Giúp **giảm số dòng mã** cần viết trong các thao tác logic/phép tính thông thường.
* Hầu hết các toán tử được **tối ưu ở mức phần cứng**, nên hiệu năng cao.

### ❌ Nhược điểm:

* **Độ ưu tiên của toán tử** có thể dẫn đến kết quả không như mong muốn nếu không dùng dấu ngoặc rõ ràng.
* **Tự động ép kiểu** giữa các kiểu dữ liệu (như `int` với `float`) có thể gây lỗi ngầm nếu không chú ý.

---

## 11. ⚠️ Những lỗi thường gặp với toán tử Java

* **Nhầm lẫn giữa `==` và `=`**:

  ```java
  if (a = 5) // ❌ gán giá trị → lỗi biên dịch
  if (a == 5) // ✅ so sánh đúng cách
  ```

* **So sánh số thực (`float`, `double`) bằng `==`**:

  ```java
  double x = 0.1 + 0.2;
  if (x == 0.3) // ❌ có thể sai do sai số
  ```

  👉 Nên dùng `Math.abs(a - b) < epsilon` để so sánh gần đúng.

* **Chia số nguyên bị làm tròn**:

  ```java
  int result = 5 / 2; // 2 chứ không phải 2.5
  ```

* **Lạm dụng toán tử `+` để nối chuỗi trong vòng lặp**:

  ```java
  for (...) {
    str = str + "abc"; // ❌ mỗi lần tạo 1 String mới → chậm
  }
  ```

  👉 Dùng `StringBuilder` thay cho nối chuỗi bằng `+` trong vòng lặp.

---

