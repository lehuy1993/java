# Cấu Trúc Điều Khiển Trong Java (Control Structures)

## Tổng Quan
**Control Structures** (Cấu trúc điều khiển) là các khối lệnh giúp thay đổi **luồng thực thi** của chương trình. Thay vì chạy tuần tự từ trên xuống dưới, chương trình có thể đưa ra quyết định, lặp lại hoặc thay đổi hướng chạy.

Java có **3 loại cấu trúc điều khiển chính**:

- **Conditional Branches** (Nhánh điều kiện): Chọn giữa nhiều đường đi.
- **Loops** (Vòng lặp): Lặp lại một khối code nhiều lần.
- **Branching Statements**: Thay đổi luồng bên trong vòng lặp (`break` và `continue`).

---

## 1. If / Else / Else If

Cấu trúc điều kiện cơ bản nhất.

```java
if (count > 2) {
    System.out.println("Count is higher than 2");
} else {
    System.out.println("Count is lower or equal than 2");
}
```

**Lưu ý**: Tránh lồng quá nhiều `if-else` vì sẽ làm code khó đọc.

---

## 2. Ternary Operator (Toán tử ba ngôi)

Cách viết tắt của `if-else`.

```java
System.out.println(count > 2 
    ? "Count is higher than 2" 
    : "Count is lower or equal than 2");
```

**Ưu điểm**: Code ngắn gọn.  
**Nhược điểm**: Không nên dùng với logic phức tạp.

---

## 3. Switch

Dùng khi cần so sánh **nhiều trường hợp**.

```java
int count = 3;
switch (count) {
    case 0:
        System.out.println("Count is equal to 0");
        break;
    case 1:
        System.out.println("Count is equal to 1");
        break;
    default:
        System.out.println("Count is either negative, or higher than 1");
        break;
}
```

**Lưu ý**: Nên dùng `break` để tránh fall-through.

---

## 4. Vòng Lặp (Loops)

### for loop
```java
for (int i = 1; i <= 50; i++) {
    methodToRepeat();
}
```

### while loop
```java
int counter = 1;
while (counter <= 50) {
    methodToRepeat();
    counter++;
}
```

### do-while loop
(Chạy ít nhất 1 lần trước khi kiểm tra điều kiện)

---

## 5. Break và Continue

### Break (Thoát vòng lặp)
```java
for (int i = 0; i < names.length; i++) {
    if (names[i].equals(targetName)) {
        break;        // Dừng ngay khi tìm thấy
    }
}
```

### Continue (Bỏ qua lần lặp hiện tại)
```java
for (int i = 0; i < names.length; i++) {
    if (names[i].equals(skipName)) {
        continue;     // Bỏ qua, chuyển sang phần tử tiếp theo
    }
    // code khác
}
```

---

## Kết Luận

Bài viết đã giới thiệu đầy đủ các **cấu trúc điều khiển** cơ bản trong Java. Đây là nền tảng quan trọng để viết code logic rõ ràng và hiệu quả.
