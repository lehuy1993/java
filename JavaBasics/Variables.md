
# Java Variables


Trong Java, **variables** (biến) là các vùng chứa (container) lưu trữ dữ liệu trong bộ nhớ. Việc hiểu rõ cách sử dụng biến đóng vai trò rất quan trọng vì nó ảnh hưởng đến cách dữ liệu được lưu trữ, truy cập và xử lý.

## 🔑 Key Components of Variables in Java

Một biến trong Java có 3 thành phần chính:

- **Data Type**: Kiểu dữ liệu lưu trữ (ví dụ: `int`, `String`, `float`).
- **Variable Name**: Tên định danh duy nhất, tuân theo quy tắc đặt tên của Java.
- **Value**: Giá trị thực tế được gán cho biến.

📌 **Note**: Có 3 loại biến chính trong Java:
- Local Variable
- Instance Variable
- Static Variable

## 🧪 Example

```java
// Demonstrating how to declare and use a variable in Java
class Geeks {
    public static void main(String[] args) {
        int age = 25;
        String name = "GeeksforGeeks";
        double salary = 50000.50;

        System.out.println("Age: " + age);
        System.out.println("Name: " + name);
        System.out.println("Salary: " + salary);
    }
}
```

**Output**:
```
Age: 25
Name: GeeksforGeeks
Salary: 50000.5
```

---

## 🏗️ How to Declare Java Variables

Khi khai báo một biến trong Java, cần lưu ý:

- **data type**: Xác định kiểu dữ liệu của biến.
- **variable name**: Phải tuân thủ quy tắc đặt tên của Java (thường dùng camelCase).

## 🚀 Variable Initialization
![alt text](image-2.png)

- data type: In Java, a data type define the type of data that a variable can hold. 
- variable name: Must follow Java naming conventions (e.g., camelCase).

Biến có thể được khởi tạo bằng hai cách:

1. Gán giá trị trực tiếp
2. Gán thông qua input

### 🧪 Example

```java
class Geeks {
    public static void main(String[] args) {
        float si = 5.5f;
        int t = 10;
        int s = 20;
        char var = 'h';

        System.out.println("Simple Interest: " + si);
        System.out.println("Speed: " + s);
        System.out.println("Time: " + t);
        System.out.println("Character: " + var);
    }
}
```

**Output**
```
Simple Interest: 5.5
Speed: 20
Time: 10
Character: h
```
### How to Initialize Java Variables?

![alt text](image-3.png)

### 🧪 Example

```java
// Demonstrating how to intialize variables
// of different types in Java

class Geeks{
    public static void main(String[] args) {
        // Declaring and initializing variables
        
        // Initializing float variable
        float si = 5.5f; 
        
        // Initializing integer variables
        int t = 10; 
        int s = 20; 
        
        // Initializing character variable
        char var = 'h';               

        // Displaying the values of the variables
        System.out.println("Simple Interest: " + si);  
        System.out.println("Speed: " + s);                      
        System.out.println("Time: " + t);                        
        System.out.println("Character: " + var);                
    }
}
```

**Output**
```
Simple Interest: 5.5
Speed: 20
Time: 10
Character: h
```

---

## 📂 Types of Java Variables
Now let us discuss different types of variables  which are listed as follows: 

- Local Variable
- Instance Variable
- Static Variable

![alt text](image-4.png)


### 1. Local Variables

- Được khai báo trong method, constructor hoặc block.
- Tạo tại thời điểm khai báo và bị hủy khi method/block kết thúc.
- Không được sử dụng trước khi được gán giá trị.

#### 🧪 Example

```java
class Geeks {
    public static void main(String[] args) {
        int var = 10;
        System.out.println("Local Variable: " + var);
    }
}
```

```java
public class Geeks {
    public static void main(String[] args) {
        int x = 10;
        String message = "Hello, world!";

        if (x > 5) {
            String result = "x is greater than 5";
            System.out.println(result);
        }

        for (int i = 0; i < 3; i++) {
            String loopMessage = "Iteration " + i;
            System.out.println(loopMessage);
        }
    }
}
```

**Output**
```
x = 10
message = Hello, world!
x is greater than 5
Iteration 0
Iteration 1
Iteration 2
```

---

### 2. Instance Variables

- Không khai báo với `static`, nằm ngoài method/block.
- Khởi tạo khi object được tạo và hủy khi object bị hủy.
- Có thể có access modifier.
- Có giá trị mặc định nếu không khởi tạo.

#### 🧪 Example

```java
class Geeks {
    public String geek;
    public int i;
    public Integer I;

    public Geeks() {
        this.geek = "Sweta Dash";
    }

    public static void main(String[] args) {
        Geeks name = new Geeks();
        System.out.println("Geek name is: " + name.geek);
        System.out.println("Default value for int is " + name.i);
        System.out.println("Default value for Integer is: " + name.I);
    }
}
```

**Output**
```
Geek name is: Sweta Dash
Default value for int is 0
Default value for Integer is: null
```

---

### 3. Static Variables

- Dùng `static` để khai báo trong class.
- Chỉ có một bản sao duy nhất trên toàn class.
- Tồn tại từ khi chương trình bắt đầu đến khi kết thúc.
- Có thể truy cập mà không cần tạo object.

#### 🧪 Example

```java
class Geeks {
    public static String geek = "Sweta Dash";

    public static void main(String[] args) {
        System.out.println("Geek Name is: " + Geeks.geek);
    }
}
```

**Output**
```
Geek Name is: Sweta Dash
```

---

## ⚖️ Instance Variables vs Static Variables

| Aspect                      | Instance Variables            | Static Variables             |
|----------------------------|-------------------------------|------------------------------|
| Number of Copies           | Mỗi object có một bản         | Duy nhất trên class          |
| Ảnh hưởng giữa các object  | Tách biệt                      | Ảnh hưởng đến tất cả         |
| Truy cập                   | Qua object                    | Qua tên class                |
| Vòng đời                   | Theo object                   | Theo chương trình            |

```java
class Geeks {
    static int a;  // Static variable
    int b;         // Instance variable
}
```

---

## ⚠️ Common Mistakes to Avoid

- ❌ Dùng biến local chưa khởi tạo.
- ❌ Dùng `==` thay vì `.equals()` để so sánh chuỗi.
- ⚠️ Dùng biến `static` không đúng cách trong môi trường đa luồng.

---
