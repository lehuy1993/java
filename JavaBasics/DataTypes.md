# Java Data Types

## What are Data Types?

Trong Java, các kiểu dữ liệu được chia thành hai nhóm chính:

```
Data Types in Java
├── Primitive Data Types(Kiểu dữ liệu nguyên thủy)
└── Non-Primitive Data Types(Reference Types)
```

---

## Primitive Data Types

These are the most basic data types available in Java. There are 8 types:

1. **boolean**: Stores true or false values.
2. **byte**: 8-bit signed integer. Range: -128 to 127.
3. **char**: 16-bit Unicode character. Range: '\u0000' (or 0) to '\uffff' (or 65,535).
4. **short**: 16-bit signed integer. Range: -32,768 to 32,767.
5. **int**: 32-bit signed integer. Range: -2,147,483,648 to 2,147,483,647.
6. **long**: 64-bit signed integer. Range: -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807.
7. **float**: 32-bit floating-point.
8. **double**: 64-bit floating-point.

### Example:

```java
boolean flag = true;
byte b = 100;
char c = 'A';
short s = 10000;
int i = 100000;
long l = 100000L;
float f = 234.5f;
double d = 123.4;
```

---

## Non-Primitive Data Types

Non-primitive data types are also called reference types because they refer to objects. These include:

* Class
* Interface
* Array
* String
* Object

![alt text](image.png)

### Example:

```java
String str = "Hello";
int[] arr = {1, 2, 3};
```

---

## Key Differences

| Feature           | Primitive Data Types           | Non-Primitive Data Types     |
| ----------------- | ------------------------------ | ---------------------------- |
| Memory            | Stack                          | Heap                         |
| Default value     | Based on type (e.g., 0, false) | null                         |
| Methods available | No                             | Yes                          |
| Customizability   | Fixed by language              | User-defined (e.g., classes) |

---

## Primitive Data Types in Java

![alt text](image-1.png)

---
## boolean Data Type (Kiểu dữ liệu boolean)

- `boolean` là một trong các **primitive data types** trong Java.
- Kiểu dữ liệu này chỉ có thể nhận **hai giá trị**: `true` hoặc `false`.
- Được sử dụng chủ yếu trong các phép kiểm tra điều kiện (condition checking) và điều khiển luồng (control flow), như trong `if`, `while`, `for`, v.v.

### Characteristics

| Property          | Value                           |
|--------------------|-------------------------|
| Kích thước          | 1 bit (Java không định rõ chính xác trong bộ nhớ, JVM xử lý nội bộ) |
| Giá trị mặc định     | `false`                |
| Giá trị hợp lệ       | `true`, `false`        |

---

### 📘 Example:

```java
public class Main {
    public static void main(String[] args) {
        boolean isJavaFun = true;
        boolean isFishTasty = false;

        System.out.println("Is Java fun? " + isJavaFun);
        System.out.println("Is fish tasty? " + isFishTasty);
    }
}
```
---
## byte Data Type

- `byte` là một kiểu dữ liệu nguyên thủy **primitive data type**  trong Java, thuộc nhóm kiểu số nguyên **integer types** .
- Đây là kiểu số nguyên có kích thước nhỏ nhất, chiếm 1 byte (8 bit) bộ nhớ.
- byte được dùng khi cần tiết kiệm bộ nhớ, ví dụ trong các mảng lớn hoặc khi xử lý dữ liệu nhị phân.

### Characteristics

| Property       | Value                         |
|----------------|-------------------------------|
| Size           | 1 byte (8 bits)               |
| Default Value  | 0                             |
| Range          | -128 to 127 (`-2^7` to `2^7-1`) |

---

### Example

```java
public class Main {
    public static void main(String[] args) {
        byte a = 100;
        byte b = -50;

        System.out.println("a = " + a);
        System.out.println("b = " + b);
    }
}
```
---
# short Data Type in Java

`short` là một kiểu dữ liệu nguyên thủy (**primitive data type**) trong Java, thuộc nhóm kiểu số nguyên (**integer types**).  
Nó chiếm 2 byte (16 bit) bộ nhớ và được dùng để lưu các số nguyên trong phạm vi nhỏ hơn `int` nhằm tiết kiệm bộ nhớ.

## Characteristics

| Property        | Value                              |
|-----------------|----------------------------------|
| Size            | 2 bytes (16 bits)                 |
| Default Value   | 0                                |
| Range           | -32,768 đến 32,767 (`-2^15` đến `2^15 - 1`) |

---

## Example

```java
public class Main {
    public static void main(String[] args) {
        short a = 10000;
        short b = -20000;

        System.out.println("a = " + a);
        System.out.println("b = " + b);
    }
}
```
## Notes

- Giá trị gán cho biến kiểu short phải nằm trong phạm vi -32,768 đến 32,767, nếu vượt quá phạm vi sẽ gây lỗi biên dịch (compile-time error).
- short ít phổ biến hơn int nhưng được sử dụng khi cần tối ưu bộ nhớ hơn.
- Trong các phép toán số học, kiểu short thường được tự động nâng lên thành int.
- Việc sử dụng short có thể giúp tiết kiệm bộ nhớ trong các ứng dụng có yêu cầu lưu trữ lớn nhưng giá trị số nguyên không quá lớn.

## Summary
- short là kiểu dữ liệu nguyên thủy chiếm 2 byte bộ nhớ..
- Phạm vi giá trị từ -32,768 đến 32,767..
- Phù hợp cho các trường hợp cần tiết kiệm bộ nhớ khi lưu số nguyên lớn hơn byte.
- Thường được sử dụng khi yêu cầu tiết kiệm bộ nhớ hơn so với int nhưng vẫn cần lưu số nguyên trong phạm vi vừa phải.
---
# int Data Type in Java

`int` là một kiểu dữ liệu nguyên thủy (**primitive data type**) trong Java, thuộc nhóm kiểu số nguyên (**integer types**).  
Đây là kiểu dữ liệu số nguyên phổ biến nhất và chiếm 4 byte (32 bit) bộ nhớ.

### Characteristics

| Property        | Value                                |
|-----------------|------------------------------------|
| Size            | 4 bytes (32 bits)                   |
| Default Value   | 0                                  |
| Range           | -2,147,483,648 đến 2,147,483,647 (`-2^31` đến `2^31 - 1`) |


### Example

```java
public class Main {
    public static void main(String[] args) {
        int a = 100000;
        int b = -50000;

        System.out.println("a = " + a);
        System.out.println("b = " + b);
    }
}
```
---
# int Data Type in Java

`int` là một kiểu dữ liệu nguyên thủy (**primitive data type**) trong Java, thuộc nhóm kiểu số nguyên (**integer types**).  
Đây là kiểu dữ liệu số nguyên phổ biến nhất và chiếm 4 byte (32 bit) bộ nhớ.

### Characteristics

| Property        | Value                                |
|-----------------|------------------------------------|
| Size            | 4 bytes (32 bits)                   |
| Default Value   | 0                                  |
| Range           | -2,147,483,648 đến 2,147,483,647 (`-2^31` đến `2^31 - 1`) |

---

### Example

```java
public class Main {
    public static void main(String[] args) {
        int a = 100000;
        int b = -50000;

        System.out.println("a = " + a);
        System.out.println("b = " + b);
    }
}
```
### Notes
- int là kiểu dữ liệu số nguyên được sử dụng nhiều nhất trong Java cho các phép toán số học và lưu trữ giá trị số nguyên trong phạm vi lớn.
- Giá trị gán cho biến kiểu int phải nằm trong phạm vi -2,147,483,648 đến 2,147,483,647, nếu vượt quá sẽ gây lỗi biên dịch hoặc tràn số (overflow).
- Nếu cần lưu số nguyên lớn hơn phạm vi của int, có thể sử dụng kiểu long.
- int cũng là kiểu dữ liệu mặc định khi khai báo số nguyên trong Java.
### Summary
- int là kiểu dữ liệu nguyên thủy chiếm 4 byte bộ nhớ.
- Phạm vi giá trị từ -2,147,483,648 đến 2,147,483,647.
- Phù hợp cho hầu hết các phép toán số nguyên trong Java.
- Là kiểu số nguyên mặc định khi khai báo giá trị nguyên.
---
# long Data Type in Java

`long` là một kiểu dữ liệu nguyên thủy (**primitive data type**) trong Java, thuộc nhóm kiểu số nguyên (**integer types**).  
Nó có kích thước lớn hơn `int` và chiếm 8 byte (64 bit) bộ nhớ, dùng để lưu các số nguyên rất lớn.

### Characteristics

| Property        | Value                                |
|-----------------|------------------------------------|
| Size            | 8 bytes (64 bits)                   |
| Default Value   | 0L                                 |
| Range           | -9,223,372,036,854,775,808 đến 9,223,372,036,854,775,807 (`-2^63` đến `2^63 - 1`) |

---

### Example

```java
public class Main {
    public static void main(String[] args) {
        long a = 10000000000L;
        long b = -5000000000L;

        System.out.println("a = " + a);
        System.out.println("b = " + b);
    }
}
```
---
### Notes
- Giá trị gán cho biến kiểu long phải được kết thúc bằng ký tự L hoặc l để phân biệt với kiểu int.
- long dùng khi giá trị số nguyên vượt quá phạm vi của int.
- Khi làm việc với số nguyên lớn, cần lưu ý sử dụng long để tránh tràn số (overflow).
- long thường dùng trong các ứng dụng cần xử lý dữ liệu số lớn như thời gian, số lượng lớn, hoặc các phép tính chính xác cao.
---
## 6. float Data Type

- `float` là kiểu số thực dấu chấm động đơn (single-precision 32-bit IEEE 754 floating-point).
- Dùng khi cần tiết kiệm bộ nhớ trong các mảng số thực lớn.
- Kích thước: 4 bytes (32 bits).

### Cú pháp

```java
float floatVar;
```

### Ví dụ

```java
// Demonstrating float data type
public class Geeks {
    public static void main(String[] args) {
        float pi = 3.14f;
        float gravity = 9.81f;

        System.out.println("Value of Pi: " + pi);  
        System.out.println("Gravity: " + gravity); 
    }
}
```

### Output

```
Value of Pi: 3.14
Gravity: 9.81
```

---

# double Data Type

- `double` là kiểu số thực dấu chấm động kép (double-precision 64-bit IEEE 754 floating-point).
- Thường là kiểu mặc định cho các giá trị số thực.
- Kích thước: 8 bytes (64 bits).

> **Lưu ý:** Cả `float` và `double` đều phù hợp cho tính toán khoa học, nơi sai số xấp xỉ có thể chấp nhận. Nếu cần độ chính xác cao tuyệt đối, nên dùng lớp `BigDecimal`.

### Cú pháp

```java
double doubleVar;
```

### Ví dụ

```java
// Demonstrating double data type
public class Geeks {
    public static void main(String[] args) {
        double pi = 3.141592653589793;
        double an = 6.02214076e23;

        System.out.println("Value of Pi: " + pi);  
        System.out.println("Avogadro's Number: " + an); 
    }
}
```

### Output

```
Value of Pi: 3.141592653589793
Avogadro's Number: 6.02214076E23
```

---

# char Data Type

- `char` là kiểu ký tự Unicode 16-bit, kích thước 2 bytes (16 bits).
- Khác với C/C++ dùng ASCII, Java dùng Unicode để hỗ trợ đa ngôn ngữ.

### Cú pháp

```java
char charVar;
```

### Ví dụ

```java
// Demonstrating char data type
public class Geeks {
    public static void main(String[] args) {
        char g = 'A';
        char s = '$';

        System.out.println("Grade: " + g); 
        System.out.println("Symbol: " + s); 
    }
}
```

### Output

```
Grade: A
Symbol: $
```

---

### Tại sao `char` có kích thước 2 bytes?

Java sử dụng Unicode thay vì ASCII, cho phép biểu diễn đa dạng ký tự của nhiều ngôn ngữ khác nhau như Latin, Greek, Cyrillic, Chinese, Arabic,... Unicode cần hơn 8 bit để lưu ký tự, nên Java dùng 2 bytes cho `char`.

---

## Ví dụ tổng hợp các kiểu primitive data types

```java
class Geeks {
    public static void main(String[] args) {
        char a = 'G';
        int i = 89;
        byte b = 4;
        short s = 56;
        float f = 4.7333434f;
        double d = 4.355453532;
        long l = 12121;

        System.out.println("char: " + a);
        System.out.println("integer: " + i);
        System.out.println("byte: " + b);
        System.out.println("short: " + s);
        System.out.println("float: " + f);
        System.out.println("double: " + d);
        System.out.println("long: " + l);
    }
}
```

### Output

```
char: G
integer: 89
byte: 4
short: 56
float: 4.7333436
double: 4.355453532
long: 12121
```

---

# Non-Primitive (Reference) Data Types

- Kiểu tham chiếu không lưu giá trị trực tiếp mà lưu địa chỉ bộ nhớ chứa giá trị.
- Bao gồm: `String`, `Class`, `Object`, `Interface`, `Array`.

---

## 1. String

- Là một mảng các ký tự (array of characters).
- Khác với mảng char, `String` lưu chuỗi ký tự trong một biến duy nhất.
- Không bị kết thúc bởi ký tự null như trong C/C++.

### Cú pháp

```java
String str = "Hello, World!";
```

### Ví dụ

```java
public class Geeks {
    public static void main(String[] args) {
        String n = "Geek1";
        String m = "Hello, World!";

        System.out.println("Name: " + n);
        System.out.println("Message: " + m);
    }
}
```

### Output

```
Name: Geek1
Message: Hello, World!
```

> **Lưu ý:** Chuỗi (`String`) không thể thay đổi sau khi tạo. Nếu cần thao tác nhiều với chuỗi, nên dùng `StringBuilder`.

---

## 2. Class

- Là khuôn mẫu (blueprint) do người dùng định nghĩa để tạo các đối tượng (`objects`).
- Bao gồm
    Modifiers : A class can be public or has default access. 
    Class name: The name should begin with an initial letter (capitalized by convention).
    Superclass(if any): The name of the class's parent (superclass), if any, preceded by the keyword extends. A class can only extend (subclass) one parent.
    Interfaces(if any): A comma-separated list of interfaces implemented by the class, if any, preceded by the keyword implements. A class can implement more than one       interface.
    Body: The class body is surrounded by braces, { }.

### Ví dụ

```java
class Car {
    String model;
    int year;

    Car(String model, int year) {
        this.model = model;
        this.year = year;
    }

    void display() {
        System.out.println(model + " " + year);
    }
}

public class Geeks {
    public static void main(String[] args) {
        Car myCar = new Car("Toyota", 2020);
        myCar.display();
    }
}
```

### Output

```
Toyota 2020
```

---

## 3. Object

- Là thể hiện cụ thể của class.
- State: It is represented by the attributes of an object. It also reflects the properties of an object.
- Behavior: It is represented by the methods of an object. It also reflects the response of an object to other objects.
- Identity: It gives a unique name to an object and enables one object to interact with other objects..

### Ví dụ

```java
class Car {
    String model;
    int year;

    Car(String model, int year) {
        this.model = model;
        this.year = year;
    }
}

public class Geeks {
    public static void main(String[] args) {
        Car myCar = new Car("Honda", 2021);

        System.out.println("Car Model: " + myCar.model);
        System.out.println("Car Year: " + myCar.year);
    }
}
```

### Output

```
Car Model: Honda
Car Year: 2021
```

---

## 4. Interface

- Giống class nhưng chỉ khai báo các phương thức trừu tượng (abstract methods).
- Quy định những gì class phải làm, không định nghĩa cách làm.
- Một class implement interface phải triển khai tất cả phương thức trong interface hoặc khai báo abstract.

### Ví dụ

```java
interface Animal {
    void sound();
}

class Dog implements Animal {
    public void sound() {
        System.out.println("Woof");
    }
}

public class InterfaceExample {
    public static void main(String[] args) {
        Dog myDog = new Dog();
        myDog.sound();
    }
}
```

### Output

```
Woof
```

---

## 5. Array

Một **Array** là tập hợp các biến có cùng kiểu (like-typed variables) và được tham chiếu bằng một tên chung.

Trong Java, mảng hoạt động khác so với C/C++. Dưới đây là một số điểm quan trọng cần lưu ý:

- ✅ Trong Java, **tất cả mảng đều được cấp phát động** (dynamically allocated).
- ✅ Vì mảng là đối tượng (object) trong Java, chúng ta có thể lấy **độ dài** bằng thuộc tính `.length`. Điều này khác với C/C++ nơi độ dài được tính bằng `sizeof`.
- ✅ Biến mảng có thể được khai báo giống các biến khác, với `[]` đặt sau kiểu dữ liệu.
- ✅ Các phần tử trong mảng được sắp xếp theo thứ tự và mỗi phần tử có chỉ số bắt đầu từ 0.
- ✅ Mảng có thể được sử dụng như:
        Biến static field
        Biến local variable
        Tham số trong method
- ✅ Kích thước của mảng phải được chỉ định bằng một giá trị kiểu int, không thể dùng long hay short.
- ✅ Lớp cha trực tiếp (direct superclass) của mọi kiểu mảng là Object.
- ✅ Tất cả các kiểu mảng đều triển khai các interface Cloneable và java.io.Serializable.

### Ví dụ

```java
public class Geeks {
    public static void main(String[] args) {
        int[] num = {1, 2, 3, 4, 5};
        String[] arr = {"Geek1", "Geek2", "Geek3"};

        System.out.println("First Number: " + num[0]);
        System.out.println("Second Fruit: " + arr[1]);
    }
}
```

### Output

```
First Number: 1
Second Fruit: Geek2
```
###  Note: 
 - Vì mảng trong Java là đối tượng, bạn có thể truyền chúng như tham số đến phương thức hoặc trả về từ một phương thức, và có thể dùng clone() để sao chép chúng.
---

# Primitive vs Non-Primitive Data Types

| Aspect   | Primitive                | Non-Primitive           |
|----------|--------------------------|------------------------|
| Memory   | Stored on the stack       | Stored on the heap      |
| Speed    | Faster                   | Slower                 |
| Example  | `int x = 5;`             | `String s = "Geeks";`  |

---
