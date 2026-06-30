# Hướng Dẫn Chi Tiết Về Vòng Lặp Trong Java (A Guide to Java Loops)

## 1. Tổng Quan
Vòng lặp (**Loops**) là một trong những khái niệm cốt lõi của lập trình. Chúng cho phép chúng ta **thực thi lặp lại** một khối lệnh nhiều lần cho đến khi một điều kiện nào đó không còn đúng nữa.

Java hỗ trợ **4 loại vòng lặp** chính:
- `for` loop
- Enhanced `for-each` loop
- `while` loop
- `do-while` loop

---

## 2. For Loop (Vòng lặp for truyền thống)

Đây là loại vòng lặp phổ biến nhất khi chúng ta biết trước số lần lặp hoặc muốn kiểm soát bộ đếm.

```java
// Ví dụ 1: Tính tổng từ 1 đến 100
int sum = 0;
for (int i = 1; i <= 100; i++) {
    sum += i;
}
System.out.println("Tổng = " + sum); // 5050

// Ví dụ 2: Duyệt mảng và tìm phần tử lớn nhất
int[] numbers = {45, 78, 23, 91, 67};
int max = numbers[0];
for (int i = 1; i < numbers.length; i++) {
    if (numbers[i] > max) {
        max = numbers[i];
    }
}
System.out.println("Số lớn nhất: " + max);
```

**Cấu trúc**:
- **Initialization**: Khởi tạo biến đếm (`int i = 0`)
- **Condition**: Điều kiện để tiếp tục lặp (`i < 10`)
- **Update**: Thay đổi biến đếm sau mỗi lần lặp (`i++`)

**Khi nào dùng?**  
Khi biết rõ số lần lặp hoặc cần truy cập theo chỉ số (index).

---

## 3. Enhanced For Loop (For-Each)

Được giới thiệu từ Java 5, rất tiện lợi khi duyệt qua mảng hoặc Collection.

```java
List<String> students = Arrays.asList("An", "Bình", "Cường", "Dung");

for (String student : students) {
    System.out.println("Chào bạn: " + student);
}

// Ví dụ thực tế hơn: Tính tổng giá trị đơn hàng
List<Double> prices = Arrays.asList(125000.0, 45000.0, 320000.0, 89000.0);
double total = 0;

for (Double price : prices) {
    total += price;
}
System.out.println("Tổng tiền: " + total + " VND");
```

**Ưu điểm**:
- Code sạch, ngắn gọn
- Không lo IndexOutOfBounds

**Nhược điểm**:
- Không có chỉ số (index)
- Không thể sửa phần tử khi duyệt List (vì là copy value)

---

## 4. While Loop

Vòng lặp kiểm tra điều kiện **trước** khi thực thi.

```java
// Ví dụ: Kiểm tra mật khẩu (tối đa 3 lần)
Scanner scanner = new Scanner(System.in);
String password = "123456";
int attempts = 0;

while (attempts < 3) {
    System.out.print("Nhập mật khẩu: ");
    String input = scanner.nextLine();
    
    if (input.equals(password)) {
        System.out.println("Đăng nhập thành công!");
        break;
    }
    attempts++;
    System.out.println("Sai mật khẩu. Còn " + (3 - attempts) + " lần thử.");
}

if (attempts == 3) {
    System.out.println("Đã hết số lần thử. Tài khoản bị khóa tạm thời.");
}
```

**Khi nào dùng?**  
Khi **không biết trước** số lần lặp, chỉ biết điều kiện dừng.

---

## 5. Do-While Loop

Khác với `while`, `do-while` **thực thi trước** rồi mới kiểm tra điều kiện.

```java
Scanner scanner = new Scanner(System.in);
int choice;

do {
    System.out.println("\n=== MENU QUẢN LÝ SINH VIÊN ===");
    System.out.println("1. Thêm sinh viên");
    System.out.println("2. Xem danh sách");
    System.out.println("3. Tìm kiếm");
    System.out.println("0. Thoát");
    System.out.print("Nhập lựa chọn: ");
    
    choice = scanner.nextInt();
    
    switch (choice) {
        case 1 -> System.out.println("→ Chức năng thêm sinh viên");
        case 2 -> System.out.println("→ Hiển thị danh sách sinh viên");
        case 3 -> System.out.println("→ Tìm kiếm sinh viên");
        case 0 -> System.out.println("→ Đang thoát chương trình...");
        default -> System.out.println("Lựa chọn không hợp lệ!");
    }
} while (choice != 0);

System.out.println("Cảm ơn bạn đã sử dụng chương trình!");
```

**Khi nào dùng?**  
Khi bạn muốn khối lệnh **chạy ít nhất một lần**, ví dụ: menu, nhập liệu, retry logic.

---

## Bổ Sung Kiến Thức Từ Chuyên Gia Java

### So sánh nhanh các loại vòng lặp

| Loại              | Kiểm tra điều kiện | Chạy ít nhất 1 lần? | Có index? | Phù hợp nhất với                  |
|-------------------|--------------------|---------------------|-----------|-----------------------------------|
| `for`             | Trước              | Không               | Có        | Biết trước số lần, truy cập index |
| `for-each`        | Trước              | Không               | Không     | Duyệt Collection/Mảng             |
| `while`           | Trước              | Không               | Tùy       | Điều kiện phức tạp                |
| `do-while`        | Sau                | **Có**              | Tùy       | Nhập liệu, menu, retry            |

### Best Practices (Khuyến nghị)

1. **Ưu tiên `for-each`** khi chỉ cần duyệt và đọc dữ liệu.
2. Tránh thay đổi Collection trong lúc duyệt bằng `for-each` → dễ gây `ConcurrentModificationException`.
3. Dùng `for` khi cần index hoặc muốn sửa phần tử theo vị trí.
4. Giới hạn scope của biến đếm trong `for` loop:
   ```java
   for (int i = 0; i < 10; i++) { ... } // i chỉ tồn tại trong vòng lặp
   ```
5. **Tránh vòng lặp vô hạn** bằng cách đảm bảo điều kiện dừng luôn có thể đạt được.
6. Với Java 8+, cân nhắc dùng **Stream API** thay vòng lặp khi làm các thao tác filter, map, collect (nhưng không phải lúc nào cũng thay thế được, đặc biệt với performance-critical code).

### Các tính năng mới hơn
- **Java 14+**: `switch` expression có thể dùng thay thế một số trường hợp lặp phức tạp.
- **Parallel Streams** và `parallel()` cho xử lý song song trên dữ liệu lớn.
- **Iterator** hoặc `ListIterator` khi cần xóa/sửa phần tử trong lúc duyệt.

---