## 1. Checked vs Unchecked exception

| Đặc điểm                  | Checked Exception (Ngoại lệ có kiểm tra)                  | Unchecked Exception (Ngoại lệ không kiểm tra)                  |
|---------------------------|------------------------------------------------------------|-----------------------------------------------------------------|
| Lớp cha                   | Kế thừa từ `Exception` (nhưng **không** phải `RuntimeException`) | Kế thừa từ `RuntimeException` hoặc `Error`                    |
| Ví dụ phổ biến            | `IOException`, `SQLException`, `FileNotFoundException`, `ClassNotFoundException`, `ParseException` | `NullPointerException`, `ArrayIndexOutOfBoundsException`, `ArithmeticException`, `IllegalArgumentException`, `NoSuchElementException` |
| Trình biên dịch có bắt buộc xử lý không? | **Bắt buộc** – Nếu không bắt (`try-catch`) thì phải khai báo `throws` | **Không bắt buộc** – Muốn bắt thì bắt, không muốn thì thôi |
| Cách xử lý bắt buộc       | Phải làm một trong hai:<br>1. Dùng `try-catch`<br>2. Thêm `throws` vào chữ ký phương thức | Không cần làm gì cả, code vẫn biên dịch bình thường |
| Khi nào nên dùng          | Dùng cho các lỗi **có thể dự đoán trước** và **có thể khôi phục**<br>Ví dụ: file không tồn tại, mất kết nối mạng, người dùng nhập sai định dạng | Dùng cho **lỗi lập trình** (bug) hoặc tình huống gần như không thể khôi phục<br>Ví dụ: chia cho 0, truy cập mảng vượt giới hạn, truyền null vào nơi không được phép |
| Triết lý                  | “Người gọi phương thức phải biết có thể xảy ra lỗi và phải xử lý” | “Đây là lỗi sai của lập trình viên → sửa code cho đúng, đừng bắt mọi nơi phải try-catch” |
| Ảnh hưởng đến code        | Code dễ bị dài dòng vì phải try-catch hoặc throws khắp nơi | Code sạch hơn, ít boilerplate hơn |

### Ví dụ minh họa

```java
// Checked Exception → bắt buộc phải xử lý
public void docFile() throws IOException {  // phải khai báo throws
    FileReader fr = new FileReader("data.txt"); // lỗi nếu không xử lý
}

// Người gọi phải xử lý
public void goiDocFile() {
    try {
        docFile();
    } catch (IOException e) {
        System.out.println("File không tồn tại, hỏi người dùng chọn file khác...");
    }
}

// Unchecked Exception → không bắt buộc xử lý
public void chia(int a, int b) {
    if (b == 0) {
        throw new ArithmeticException("Không thể chia cho 0"); // RuntimeException
    }
    System.out.println(a / b);
}

// Người gọi có thể không cần try-catch gì cả
public void goiChia() {
    chia(10, 0); // Code vẫn biên dịch OK, nhưng chạy thì crash
}
```

### Nên dùng cái nào?

| Trường hợp                                      | Nên dùng                          |
|-------------------------------------------------|-----------------------------------|
| File không tồn tại, mạng mất kết nối, người dùng nhập sai | Checked exception                |
| Lỗi lập trình viên (null pointer, index vượt mảng, tham số sai) | Unchecked exception (RuntimeException) |
| Muốn API sạch, không bắt người dùng phải try-catch lung tung | Unchecked                        |
| Muốn ép người dùng phải xử lý lỗi một cách có ý thức     | Checked                          |

### Xu hướng hiện nay (2025)
- Các framework lớn (Spring, Hibernate, Vert.x, Kotlin, v.v.) hầu như **chỉ dùng Unchecked Exception**.
- Checked Exception ngày càng ít được dùng trong dự án mới vì nó làm code rối và không mang lại nhiều lợi ích thực tế.
- Nhiều lập trình viên Java hiện đại coi việc lạm dụng checked exception là “mùi code xấu” (code smell).

Tóm lại một câu dễ nhớ:
- **Checked** → lỗi môi trường, có thể xử lý được → bắt buộc try-catch hoặc throws  
- **Unchecked** → lỗi do lập trình viên → sửa code là xong, không cần bắt mọi nơi

## 2.Error vs Exception.

| Đặc điểm                  | **Error** (Lỗi nghiêm trọng)                              | **Exception** (Ngoại lệ)                                      |
|---------------------------|-----------------------------------------------------------|---------------------------------------------------------------|
| Lớp cha                   | `java.lang.Error`                                         | `java.lang.Exception`                                         |
| Thuộc loại                | **Unchecked** (không bắt buộc xử lý)                      | Có 2 loại: **Checked** và **Unchecked**                       |
| Đại diện cho điều gì?     | **Vấn đề nghiêm trọng của JVM hoặc hệ thống**, gần như không thể phục hồi | **Lỗi trong chương trình** – thường có thể xử lý hoặc khắc phục |
| Có nên bắt (try-catch) không? | **Không nên bắt**, vì bắt cũng không cứu được chương trình | **Nên bắt** (đặc biệt với checked exception) hoặc ít nhất là ghi log |
| Có thể phục hồi không?    | Gần như **không thể** (chương trình nên chết luôn)        | **Có thể** phục hồi (đó là mục đích của Exception)            |
| Ví dụ phổ biến            | - `OutOfMemoryError`<br>- `StackOverflowError`<br>- `VirtualMachineError`<br>- `NoClassDefFoundError`<br>- `AssertionError` | - `NullPointerException`<br>- `IOException`<br>- `SQLException`<br>- `ArrayIndexOutOfBoundsException`<br>- `IllegalArgumentException` |
| Khi xảy ra thì sao?       | Chương trình thường **crash**, JVM có thể dừng hoàn toàn | Chương trình **vẫn có thể tiếp tục** nếu xử lý tốt exception  |
| Triết lý                  | “Máy ảo hoặc hệ thống đã hỏng nặng rồi, đừng cố cứu”      | “Chương trình gặp vấn đề, nhưng vẫn có cách xử lý hợp lý”     |

### Sơ đồ phân cấp trong Java

```
Throwable
├── Error                              ← Không nên bắt
│   ├── VirtualMachineError
│   │   ├── OutOfMemoryError
│   │   └── StackOverflowError
│   ├── LinkageError
│   │   └── NoClassDefFoundError
│   └── AssertionError
│
└── Exception                          ← Nên xử lý
    ├── RuntimeException               ← Unchecked (lỗi lập trình)
    │   ├── NullPointerException
    │   ├── ArrayIndexOutOfBoundsException
    │   └── IllegalArgumentException
    │
    └── Các exception khác             ← Checked (bắt buộc xử lý)
        ├── IOException
        ├── SQLException
        ├── ParseException
        └── ClassNotFoundException
```

### Quy tắc thực tế khi lập trình Java

| Tình huống                              | Nên làm gì?                                                                 |
|-----------------------------------------|------------------------------------------------------------------------------|
| Bắt `OutOfMemoryError`                 | Không nên bắt (vô nghĩa). Nếu bắt thì chỉ để log rồi thoát chương trình     |
| Bắt `StackOverflowError`                | Không nên bắt (đệ quy vô hạn → sửa code ngay)                               |
| Bắt `NullPointerException`             | Không nên bắt ở mức cao, hãy sửa bug ở chỗ gây ra NPE                       |
| Bắt `IOException`, `SQLException`      | Bắt và xử lý hợp lý (thử lại, thông báo người dùng, fallback, v.v.)        |
| Bắt `IllegalArgumentException`         | Thường không cần bắt ở nơi gọi, vì đây là lỗi do truyền sai tham số → sửa caller |

### Tóm tắt một câu dễ nhớ

- **Error** → Máy ảo hoặc hệ thống “chết thật rồi” → đừng cố bắt, để chương trình chết cho sạch.  
- **Exception** → Chương trình gặp vấn đề nhưng vẫn cứu được → hãy xử lý nó một cách có ý thức.

Ví dụ thực tế:

```java
try {
    // code bình thường
} catch (IOException e) {          // Đúng – nên bắt
    System.out.println("Không đọc được file, thử file khác...");
} catch (NullPointerException e) { // Không nên – đây là bug
    // Đừng bắt ở đây, hãy sửa chỗ truyền null
} catch (OutOfMemoryError e) {     // Càng không nên
    // Bắt cũng vô dụng, JVM đã cạn bộ nhớ rồi
    System.out.println("Hết RAM rồi..."); // in ra rồi vẫn chết
}
```

## 3. try–catch–finally hoạt động thế nào?


### 1. Cú pháp cơ bản
```java
try {
    // Đoạn code có thể ném ra ngoại lệ
} catch (ExceptionType1 e) {
    // Xử lý khi xảy ra ExceptionType1
} catch (ExceptionType2 e) {
    // Xử lý khi xảy ra ExceptionType2
} finally {
    // Luôn luôn chạy, bất kể có ngoại lệ hay không
}
```

### 2. Thứ tự thực thi chính xác (quan trọng!)

| Trường hợp xảy ra                                      | Thứ tự thực thi                                      | Ghi chú |
|-------------------------------------------------------|-------------------------------------------------------|--------|
| Không có ngoại lệ nào trong try                       | try → finally                                        | catch bị bỏ qua |
| Có ngoại lệ trong try và được một catch bắt           | try → catch (phù hợp) → finally                     | finally vẫn chạy |
| Có ngoại lệ trong try nhưng không catch nào bắt được | try → finally → ngoại lệ bay ra ngoài (crash nếu không xử lý tiếp) | finally vẫn chạy trước khi crash |
| Có `return` trong try                                 | try → finally → mới thực sự return                   | finally chạy trước khi return |
| Có `return` trong catch                               | catch → finally → mới thực sự return                 | finally vẫn chạy trước |
| Có `System.exit(0)` hoặc JVM crash trong try/catch    | finally KHÔNG chạy                                   | Đây là 2 trường hợp hiếm hoi finally không chạy |
| Có ngoại lệ trong finally                             | Ngoại lệ trong finally sẽ ghi đè ngoại lệ ban đầu   | Rất nguy hiểm! |

### 3. Các ví dụ minh hoạ thực tế

#### Ví dụ 1: Bình thường
```java
try {
    System.out.println("1. Trong try");
    int x = 10 / 2;
} catch (ArithmeticException e) {
    System.out.println("2. Không bao giờ in");
} finally {
    System.out.println("3. Luôn in finally");
}
// Kết quả: 1 → 3
```

#### Ví dụ 2: Có ngoại lệ + catch bắt được
```java
try {
    System.out.println("1");
    int x = 10 / 0;               // ném ArithmeticException
} catch (ArithmeticException e) {
    System.out.println("2. Bắt được lỗi chia 0");
} finally {
    System.out.println("3. Vẫn chạy finally");
}
// Kết quả: 1 → 2 → 3
```

#### Ví dụ 3: return trong try → finally vẫn chạy trước!
```java
public static int getNumber() {
    try {
        System.out.println("try");
        return 100;               // chưa return ngay đâu!
    } finally {
        System.out.println("finally chạy trước khi return thật sự");
    }
}
// Khi gọi getNumber() → in ra:
// try
// finally chạy trước khi return thật sự
// → trả về 100
```

#### Ví dụ 4: Ngoại lệ trong finally → ghi đè ngoại lệ cũ (nguy hiểm!)
```java
try {
    throw new IOException("Lỗi file");  // ngoại lệ gốc
} catch (IOException e) {
    System.out.println("Bắt được IOException");
    throw new RuntimeException("Lỗi mới"); // sẽ bị ghi đè dưới đây
} finally {
    throw new NullPointerException("Lỗi trong finally"); // ngoại lệ này sẽ "nuốt" 2 cái kia!
}
```
→ Chương trình chỉ thấy `NullPointerException`, 2 ngoại lệ trước bị mất hoàn toàn!

### 4. Những quy tắc vàng khi dùng finally

| Quy tắc                                    | Giải thích |
|-------------------------------------------|----------|
| finally luôn chạy (trừ `System.exit()` hoặc JVM chết) | Dùng để dọn dẹp tài nguyên: đóng file, đóng kết nối DB, giải phóng lock… |
| Không nên `return` trong finally          | Sẽ ghi đè giá trị return từ try/catch → bug khó hiểu |
| Không nên `throw` ngoại lệ mới trong finally | Sẽ nuốt mất ngoại lệ gốc → mất thông tin lỗi thật sự |
| Không nên có logic phức tạp trong finally | Chỉ nên làm việc dọn dẹp đơn giản |

### 5. Cách hiện đại (Java 7+) – try-with-resources (tốt hơn finally)

Thay vì viết thủ công:
```java
FileInputStream fis = null;
try {
    fis = new FileInputStream("file.txt");
    // dùng fis
} finally {
    if (fis != null) fis.close();   // dễ quên, dễ lỗi
}
```

Hãy dùng try-with-resources → finally tự động, an toàn 100%:
```java
try (FileInputStream fis = new FileInputStream("file.txt")) {
    // dùng fis thoải mái
    // → fis.close() tự động gọi trong finally ẩn, dù có lỗi hay không
} catch (IOException e) {
    // xử lý lỗi
}
```

### Tóm tắt một câu dễ nhớ nhất:
> **finally luôn chạy trước khi thoát khỏi khối try–catch**, dù có return, có throw, hay có catch được hay không (trừ khi JVM chết hẳn).

## 4. throws vs throw khác nhau?

| Đặc điểm                  | **throws** (viết ở chữ ký phương thức)                  | **throw** (viết trong thân phương thức)                  |
|---------------------------|----------------------------------------------------------|----------------------------------------------------------|
| Ý nghĩa                   | “Phương thức này **có thể** ném ra các ngoại lệ sau”     | “Ngay tại đây, tôi **chủ động ném** một ngoại lệ”        |
| Viết ở đâu                | Luôn ở **đầu phương thức**, sau dấu ngoặc `()`           | Ở **bên trong** bất kỳ phương thức nào                   |
| Dùng với                  | Một hoặc nhiều **loại ngoại lệ** (class)                 | Chỉ **một đối tượng ngoại lệ cụ thể**                   |
| Từ khóa đi kèm            | Tên lớp ngoại lệ (`IOException`, `SQLException`, …)     | `new` + constructor (`new IOException("Lỗi file")`)      |
| Bắt buộc khi nào          | Chỉ bắt buộc với **checked exception**                   | Không bắt buộc, muốn ném lúc nào thì ném                 |
| Ví dụ thực tế             | ```java
| Ai phải xử lý             | **Người gọi** phương thức phải xử lý (hoặc tiếp tục throws) | Người viết code tại chỗ này quyết định ném ngay lập tức |

### Ví dụ minh hoạ cụ thể

```java
// throws: khai báo phương thức CÓ THỂ ném ra IOException
public void readFile(String path) throws IOException {   // ← throws ở đây
    FileReader fr = new FileReader(path);
    
    if (path.isEmpty()) {
        // throw: chủ động ném một ngoại lệ cụ thể tại đây
        throw new IOException("Đường dẫn file rỗng!");   // ← throw ở đây
    }
}

// Người gọi bắt buộc phải xử lý vì có "throws IOException"
public void caller() {
    try {
        readFile("");                 // có thể sinh ra IOException
    } catch (IOException e) {
        System.out.println("Lỗi: " + e.getMessage());
    }
}
```

### So sánh nhanh bằng 1 câu

| throws                                      | throw                                          |
|---------------------------------------------|------------------------------------------------|
| “Tôi **cảnh báo** có thể xảy ra lỗi này”    | “Tôi **dứt khoát ném** lỗi ngay bây giờ”       |

### Mẹo nhớ siêu nhanh (cực hay dùng trong phỏng vấn)

| Từ khóa   | Số chữ “s” | Ý nghĩa nhớ mẹo                     |
|-----------|------------|-------------------------------------|
| throw     | 0 cái s    | Chỉ ném **1** ngoại lệ cụ thể       |
| throws    | 1 cái s    | Ném **nhiều** loại (có thể liệt kê) |

### Tóm lại bằng 1 dòng dễ nhớ nhất

- **throws** = khai báo ở đầu phương thức → “cảnh báo” cho người gọi  
- **throw** = dùng bên trong code → “tung” ngoại lệ ra ngay lập tức

## 5.Custom exception dùng khi nào?

### Khi nào nên tạo **Custom Exception** (ngoại lệ tự định nghĩa) trong Java?

Dùng **Custom Exception** khi các ngoại lệ có sẵn của Java **không diễn tả đủ rõ** ý nghĩa nghiệp vụ (business logic) của lỗi trong dự án của bạn.

Dưới đây là các trường hợp **nên tạo** và **không nên tạo** (rất thực tế, hay gặp trong dự án thật):

| Trường hợp thực tế                                      | Nên tạo Custom Exception? | Tên gợi ý (rất phổ biến)                          | Lý do |
|----------------------------------------------------------|----------------------------|----------------------------------------------------|-------|
| Người dùng nhập số tài khoản không tồn tại              | Có                        | `AccountNotFoundException`                        | Rõ nghĩa hơn `NoSuchElementException` |
| Số dư tài khoản không đủ để rút tiền                    | Có                        | `InsufficientBalanceException`                    | Rõ nghiệp vụ ngân hàng |
| Mật khẩu không đúng định dạng (thiếu ký tự đặc biệt…)   | Có                        | `InvalidPasswordFormatException`                  | Dễ phân biệt với `IllegalArgumentException` |
| Đơn hàng đã ở trạng thái “Đã giao” → không thể hủy      | Có                        | `OrderAlreadyDeliveredException`                  | Rõ ràng trạng thái đơn hàng |
| Người dùng chưa xác thực email → không được đặt hàng    | Có                        | `EmailNotVerifiedException`                       | Rõ flow nghiệp vụ |
| Token hết hạn                                           | Có                        | `JwtExpiredException`, `TokenExpiredException`    | Phổ biến trong Spring Security |
| Refresh token không hợp lệ                              | Có                        | `InvalidRefreshTokenException`                    | Dễ debug hơn `AuthenticationException` chung chung |
| Upload file quá dung lượng cho phép                     | Có                        | `FileSizeLimitExceededException`                  | Rõ ràng hơn `IllegalArgumentException` |
| Khách hàng bị khóa tài khoản                            | Có                        | `AccountLockedException`                          | Rõ trạng thái tài khoản |
| Lỗi chung chung, không có ý nghĩa nghiệp vụ             | Không cần                 | Dùng `IllegalArgumentException`, `RuntimeException` | Không cần tạo custom |

### 2 quy tắc vàng để quyết định có nên tạo Custom Exception

1. **Lỗi đó có mang ý nghĩa nghiệp vụ rõ ràng không?**  
   → Có → tạo custom  
   → Không (chỉ là lỗi lập trình) → dùng `IllegalArgumentException`, `NullPointerException`, v.v.

2. **Bạn có muốn xử lý riêng lỗi đó ở nơi khác không?**  
   Ví dụ:
   ```java
   catch (AccountNotFoundException e) { 
       return ResponseEntity.notFound().build(); 
   }
   catch (InsufficientBalanceException e) { 
       return ResponseEntity.badRequest().body("Số dư không đủ");
   }
   ```
   → Nếu muốn trả về HTTP status hoặc message khác nhau → nên tạo custom.

### Cách viết Custom Exception chuẩn (2 kiểu phổ biến)

```java
// Kiểu 1: Unchecked (RuntimeException) – được dùng nhiều nhất hiện nay
public class InsufficientBalanceException extends RuntimeException {
    public InsufficientBalanceException(String message) {
        super(message);
    }
}

// Kiểu 2: Checked (nếu muốn ép người gọi phải xử lý – ít dùng hiện nay)
public class AccountNotFoundException extends Exception {
    public AccountNotFoundException(String message) {
        super(message);
    }
}
```

Spring, Hibernate, hầu hết framework hiện đại đều dùng **Unchecked custom exception**.

### Ví dụ thực tế trong dự án ngân hàng

```java
// Custom exceptions
public class AccountNotFoundException extends RuntimeException { ... }
public class InsufficientBalanceException extends RuntimeException { ... }
public class AccountLockedException extends RuntimeException { ... }

// Service
public void withdraw(Long accountId, BigDecimal amount) {
    Account account = accountRepo.findById(accountId)
        .orElseThrow(() -> new AccountNotFoundException("Tài khoản không tồn tại"));

    if (account.isLocked()) 
        throw new AccountLockedException("Tài khoản đang bị khóa");

    if (account.getBalance().compareTo(amount) < 0)
        throw new InsufficientBalanceException("Số dư không đủ");
        
    // xử lý rút tiền...
}
```

Controller xử lý riêng từng lỗi → trả về message và HTTP status chính xác.

### Tóm tắt 1 câu dễ nhớ nhất

> “Tạo Custom Exception khi lỗi đó **có tên riêng trong nghiệp vụ** và bạn muốn **xử lý riêng** nó ở controller/service.”

Không tạo thì code chung chung, khó bảo trì.  
Tạo đúng thì code sạch, dễ đọc, dễ debug, dễ trả lỗi cho frontend!

## 6. Best practice khi xử lý exception.
Dưới đây là **bản tóm tắt thực tế nhất 2025** – chỉ 15 best practices **được dùng nhiều nhất** ở các công ty lớn tại Việt Nam (VPBank, Techcombank, Shopee, Tiki, Axon, FPT, VNG, Axon Active, NashTech…) và trên thế giới.  
Áp dụng đúng 15 cái này là code của bạn đã đạt **mức senior / lead**.

| # | Best Practice (được dùng hàng ngày) | Cách viết chuẩn 2025 | Ghi chú quan trọng |
|---|--------------------------------------|----------------------|---------------------|
| 1 | Chỉ dùng **Unchecked Exception** (RuntimeException) | `extends RuntimeException` | Checked exception gần như tuyệt chủng |
| 2 | Tạo **custom exception có tên nghiệp vụ** | `UserNotFoundException`, `InsufficientBalanceException`, `OrderAlreadyShippedException` | Không dùng `MyException123` |
| 3 | Dùng **1 lớp base** cho lỗi nghiệp vụ | ```java
| 4 | Throw sớm (fail-fast) | Kiểm tra ngay đầu method | ```java if (amount.compareTo(balance) > 0) throw new InsufficientBalanceException(...); ``` |
| 5 | Dùng **Optional + orElseThrow** | ```java accountRepo.findById(id).orElseThrow(() -> new AccountNotFoundException(id)); ``` | Rất phổ biến |
| 6 | Xử lý tập trung bằng **@ControllerAdvice** | ```java @ExceptionHandler(InsufficientBalanceException.class) public ResponseEntity<ErrorResponse> handle(...) ``` | Không try-catch lung tung trong controller |
| 7 | Trả về **HTTP status đúng** | 400 Bad Request, 404 Not Found, 409 Conflict, 422 Unprocessable Entity | Không trả 200 khi có lỗi |
| 8 | Luôn trả **error code + message** | ```java { "errorCode": "BALANCE_NOT_ENOUGH", "message": "Số dư không đủ" } ``` | Frontend xử lý dễ |
| 9 | **Không bao giờ** để try-catch trống | Anti-pattern nặng nhất | ```java // ĐỪNG: catch (Exception e) {} ``` |
|10 | **Không in** `e.printStackTrace()` trong production | Dùng logger đúng level | ```java log.error("Rút tiền thất bại userId={}", userId, e); ``` |
|11 | Dùng **try-with-resources** 100% | ```java try (InputStream is = ...) { ... } ``` | Không viết finally đóng tài nguyên |
|12 | Không throw `NullPointerException` thủ công | Dùng `IllegalArgumentException` hoặc `requireNonNull` | ```java throw new IllegalArgumentException("user must not be null"); ``` |
|13 | Validate bằng **Bean Validation** (@Valid, @NotNull…) | Thay vì throw tay trong service | Giảm 50% exception thủ công |
|14 | Global exception handler có **thứ tự bắt đúng** | Bắt cụ thể trước → chung chung sau | ```java @Order(Ordered.HIGHEST_PRECEDENCE) ``` nếu cần |
|15 | **Không leak stack trace** ra frontend ở production | Spring Boot config: `server.error.include-stacktrace=never` | Bảo mật |

### Ví dụ hoàn chỉnh chuẩn 2025 (Spring Boot 3)

```java
// 1. Base exception
@Getter
public class BusinessException extends RuntimeException {
    private final String errorCode;
    public BusinessException(String errorCode, String message) {
        super(message);
        this.errorCode = errorCode;
    }
}

// 2. Custom exception
public class InsufficientBalanceException extends BusinessException {
    public InsufficientBalanceException() {
        super("BALANCE_NOT_ENOUGH", "Số dư không đủ để thực hiện giao dịch");
    }
}

// 3. Service
@Service
@RequiredArgsConstructor
public class TransferService {
    private final AccountRepository accountRepo;

    public void transfer(Long fromId, Long toId, BigDecimal amount) {
        var from = accountRepo.findById(fromId)
                .orElseThrow(() -> new AccountNotFoundException(fromId));

        if (from.getBalance().compareTo(amount) < 0) {
            throw new InsufficientBalanceException();   // throw sớm
        }
        // ... logic chuyển tiền
    }
}

// 4. Global handler
@RestControllerAdvice
@RequiredArgsConstructor
public class GlobalExceptionHandler {

    @ExceptionHandler(BusinessException.class)
    public ResponseEntity<ErrorResponse> handleBusiness(BusinessException ex) {
        var error = new ErrorResponse(ex.getErrorCode(), ex.getMessage());
        return ResponseEntity.status(getStatus(ex)).body(error);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleAll(Exception ex) {
        log.error("Lỗi hệ thống không mong muốn", ex);
        var error = new ErrorResponse("SYSTEM_ERROR", "Đã có lỗi xảy ra");
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(error);
    }

    private HttpStatus getStatus(BusinessException ex) {
        // map tự động theo exception nếu muốn
        return ex instanceof InsufficientBalanceException ? HttpStatus.UNPROCESSABLE_ENTITY : HttpStatus.BAD_REQUEST;
    }
}
```

Áp dụng đúng 15 điều trên → code sạch, dễ bảo trì, dễ test, frontend hạnh phúc, leader và tech lead sẽ rất hài lòng!

Bạn chỉ cần nhớ 3 từ khóa:  
**Custom + Unchecked + ControllerAdvice**  
= Xử lý exception chuẩn senior .

## 7.Tại sao nên tránh catch(Exception e)?

### Tại sao **KHÔNG NÊN** viết `catch (Exception e)` (hoặc `catch (Throwable e)`) trong code sản phẩm?

Đây là một trong những **anti-pattern nặng nhất** mà các tech lead/review code sẽ reject ngay lập tức. Dưới đây là 10 lý do thực tế, kèm ví dụ dễ hiểu:

| # | Lý do cực kỳ quan trọng | Hậu quả nếu vẫn catch(Exception e) | Ví dụ thực tế |
|---|--------------------------|-------------------------------------|----------------|
| 1 | **Bắt nhầm cả lỗi lập trình (bug)** | `NullPointerException`, `IndexOutOfBoundsException`, `IllegalStateException`… sẽ bị “nuốt” → bug bị che giấu, rất khó debug | Người dùng báo “không chuyển tiền được” nhưng log không có gì → thực ra là NPE bị catch im lặng |
| 2 | **Bắt nhầm cả Error nghiêm trọng** | `OutOfMemoryError`, `StackOverflowError` cũng bị bắt → chương trình cố sống trong tình trạng đã chết → hành vi không đoán trước được | JVM hết RAM nhưng vẫn cố chạy tiếp → chậm kinh khủng, dữ liệu hỏng |
| 3 | **Mất cơ hội fail-fast** | Lỗi cần phải crash ngay để phát hiện sớm lại bị “bắt và bỏ qua” → bug chạy vào production | Code sai logic nhưng không crash → tiền khách bị trừ 2 lần |
| 4 | **Vi phạm nguyên tắc Liskov Substitution** | Các subclass exception có ý nghĩa riêng, bắt chung thì mất hết ý nghĩa đó | `catch (Exception e)` = coi `FileNotFoundException` và `NullPointerException` như nhau |
| 5 | **Không thể trả HTTP status đúng** | Không phân biệt được 400, 404, 422, 500 → frontend không biết xử lý thế nào | Tất cả lỗi đều trả 200 hoặc 500 → app mobile hiện “Đã có lỗi” chung chung |
| 6 | **Không thể xử lý riêng từng trường hợp** | Không thể trả message thân thiện, retry, fallback… | Người dùng nhập sai mật khẩu và hết tiền đều nhận cùng một message |
| 7 | **Code review sẽ bị reject 100%** | Tech lead/senior sẽ comment đỏ ngay: “Refactor immediately – never catch Exception” | Đã từng thấy PR 200 dòng bị block chỉ vì 1 cái catch(Exception e) |
| 8 | **Công cụ phân tích code báo lỗi ngay** | SonarQube, CodeQL, ErrorProne đều đánh dấu rule **Squid:S1186**, **S00106** → điểm chất lượng code giảm mạnh | Dự án enterprise không cho merge nếu còn rule này |
| 9 | **Khó test exception** | Khi test `assertThrows(...)` sẽ fail vì exception bị bắt ở đâu đó phía trên | Unit test không thể verify được hành vi lỗi |
|10| **Là dấu hiệu của junior/dev thiếu kinh nghiệm** | Senior nhìn phát biết ngay người viết chưa từng maintain hệ thống lớn | Trong phỏng vấn: hỏi “Tại sao không catch Exception?” → trả lời sai = trượt |

### Những kiểu viết **cực kỳ xấu** mà bạn sẽ thấy bị mắng ngay

```java
// ĐỪNG BAO GIỜ viết thế này trong production
try {
    // 100 dòng code
} catch (Exception e) {           // ← Bắt hết mọi thứ
    log.error("Có lỗi", e);
    // hoặc tệ hơn: gì cũng không làm!
}

// Hoặc tệ hơn nữa
try {
    userService.withdraw(...);
} catch (Exception ignored) { }   // ← Nuốt hết, không log gì cả → ác mộng debug
```

### Cách viết đúng 2025 (được chấp nhận ở mọi công ty lớn)

```java
// 1. Bắt cụ thể trước
try {
    // code
} catch (AccountNotFoundException e) {
    return ResponseEntity.notFound().build();
} catch (InsufficientBalanceException e) {
    return ResponseEntity.unprocessableEntity().body(...);
} catch (DataIntegrityViolationException e) {
    log.warn("Vi phạm ràng buộc DB", e);
    return ResponseEntity.badRequest().body(...);
}

// 2. Cuối cùng mới bắt RuntimeException hoặc Exception (chỉ để log + 500)
catch (RuntimeException e) {
    log.error("Lỗi không mong muốn - userId={}", userId, e);
    return ResponseEntity.status(500).body(internalError());
}
```

### Tóm lại một câu dễ nhớ nhất

> “`catch (Exception e)` = nói với cả thế giới rằng:  
> Tôi không biết mình đang bắt cái gì, và tôi cũng không quan tâm.”  
> → Đây là cách nhanh nhất để bị coi là junior mãi mãi.

Luật bất thành văn trong mọi team Java chuyên nghiệp hiện nay:  
**Ai viết `catch (Exception e)` mà không có lý do cực kỳ đặc biệt → phải refactor ngay, không thương lượng!**