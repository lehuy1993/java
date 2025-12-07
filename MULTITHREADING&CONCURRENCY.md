## 1.Process vs Thread khác nhau như thế nào?
**Process vs Thread – So sánh siêu ngắn gọn, dễ nhớ nhất (dùng để trả lời phỏng vấn 30 giây là xong)**

| Tiêu chí                  | Process (Tiến trình)                     | Thread (Luồng)                              |
|---------------------------|-------------------------------------------|---------------------------------------------|
| Là gì?                    | Một chương trình đang chạy độc lập       | Một “đường chạy” nhỏ bên trong 1 process   |
| Bộ nhớ                    | Riêng hoàn toàn (heap, stack riêng)      | Chia sẻ chung heap, chỉ stack riêng         |
| Tạo mới tốn bao nhiêu?    | Rất nặng (vài chục–vài trăm MB)          | Rất nhẹ (vài KB – 1 MB)                     |
| Tốc độ tạo                | Chậm                                     | Siêu nhanh                                  |
| Nếu chết                  | Không ảnh hưởng process khác             | Có thể làm cả process chết                  |
| Giao tiếp                 | Phải dùng IPC (socket, pipe, message queue…) | Dùng trực tiếp biến chung (phải lock)      |
| Ví dụ thực tế             | Mở Chrome, mở IntelliJ, mở Spring Boot = 3 process | Trong 1 Spring Boot app có 50–200 thread (Tomcat worker, @Async, scheduler…) |
| Dùng khi nào              | Cần cách ly hoàn toàn (microservices, sandbox) | Cần xử lý song song nhanh (web server, batch) |
| Context switch            | Nặng (đổi cả address space)              | Nhẹ (chỉ đổi stack + registers)             |

### Mẹo nhớ nhanh nhất (2 câu thần chú)

1. **Process = nhà riêng có tường ngăn**  
   → Mỗi nhà có bếp, tủ lạnh riêng → an toàn nhưng tốn đất, tốn tiền.

2. **Thread = anh em ở chung một nhà**  
   → Chung bếp, chung tủ lạnh → tiết kiệm nhưng phải nhường nhau, dễ đánh nhau nếu không khóa tủ lạnh (đồng bộ).

### Trong Java/Spring Boot thực tế

| Trường hợp                                | Dùng cái nào? | Lý do |
|-------------------------------------------|---------------|-------|
| 1000 người truy cập web cùng lúc          | Thread        | Dùng Tomcat thread pool (mặc định 200 thread) |
| Chạy 10 microservices riêng biệt          | Process       | Mỗi service chạy JVM riêng |
| Gọi 50 API bên ngoài song song            | Thread pool   | `@Async` hoặc `CompletableFuture` |
| Chạy lệnh `ffmpeg`, python script         | Process       | `ProcessBuilder` |
| Chạy batch xử lý 1 triệu bản ghi          | Thread pool   | Virtual Thread (Java 21+) siêu nhẹ |

### Câu trả lời phỏng vấn chuẩn senior 

“Process là đơn vị độc lập có vùng nhớ riêng, tạo nặng và cách ly tốt.  
Thread là đơn vị thực thi nhỏ bên trong process, chia sẻ bộ nhớ nên nhẹ và nhanh hơn 100–1000 lần.  
Trong web application mình dùng thread để xử lý request đồng thời, còn microservices thì mỗi service chạy một process riêng để đảm bảo ổn định và bảo mật.”

## 2.Thread lifecycle gồm các trạng thái nào?

### Thread Lifecycle trong Java – 6 trạng thái chính 

| Trạng thái (Enum)       | Tên tiếng Anh       | Mô tả chi tiết + Khi nào vào trạng thái này?                                                                 | Cách chuyển sang trạng thái khác |
|-------------------------|---------------------|---------------------------------------------------------------------------------------------------------------|----------------------------------|
| 1. **NEW**              | New                 | Thread vừa được tạo bằng `new Thread(...)` nhưng **chưa gọi .start()**                                        | → gọi `start()` → RUNNABLE       |
| 2. **RUNNABLE**         | Runnable            | Thread đã sẵn sàng chạy hoặc đang chạy trên CPU. Bao gồm cả 2 trường hợp:<br>• Đang chạy thật<br>• Đang chờ CPU (ready) | → CPU cấp quyền → đang chạy<br>→ `wait()`, `sleep()`, `join()`, `LockSupport.park()` → WAITING/BLOCKED/TIMED_WAITING |
| 3. **BLOCKED**          | Blocked             | Thread đang **chờ monitor lock** (đang cố vào `synchronized` block/method mà có thread khác đang giữ lock)    | → lock được giải phóng → RUNNABLE |
| 4. **WAITING**          | Waiting             | Thread đang **chờ vô thời hạn** vì gọi một trong 3 phương thức sau:<br>• `Object.wait()` (không timeout)<br>• `Thread.join()` (không timeout)<br>• `LockSupport.park()` | → `notify()`, `notifyAll()`, hoặc thread kia chết → RUNNABLE |
| 5. **TIMED_WAITING**    | Timed Waiting       | Thread đang **chờ có thời hạn** vì gọi:<br>• `Thread.sleep(1000)`<br>• `Object.wait(1000)`<br>• `Thread.join(1000)`<br>• `LockSupport.parkNanos()` / `parkUntil()` | → hết thời gian hoặc bị đánh thức → RUNNABLE |
| 6. **TERMINATED**       | Terminated          | Thread đã **chết hẳn** (run() method kết thúc bình thường hoặc có exception chưa bắt)                          | Không chuyển đi đâu nữa          |

### Sơ đồ chuyển trạng thái 

```
NEW → start() → RUNNABLE ←────────────────────────────────────┐
      ↑           │     │                                      │
      │           │     ↓                                      │
      │           │  sleep(n), wait(n), join(n), parkNanos()   │
      │           └→ TIMED_WAITING ──(hết thời gian)──────────┘
      │                 │   ↑
      │                 │   ↓
      │              wait(), join(), park() → WAITING ← notify()/interrupt
      │                 │
      │                 ↓
      │             BLOCKED (chờ synchronized lock) → lock free → RUNNABLE
      │
      └─────────────→ TERMINATED (run() kết thúc)
```

### Cách xem trạng thái thread thực tế 

```java
Thread thread = new Thread(...);
System.out.println(thread.getState());  // NEW

thread.start();
System.out.println(thread.getState());  // RUNNABLE

Thread.sleep(1000);
System.out.println(Thread.currentThread().getState()); // TIMED_WAITING
```

### Công cụ thực tế để xem thread state trong production

| Công cụ               | Cách dùng                                   |
|-----------------------|---------------------------------------------|
| `jstack <pid>`        | Xem tất cả thread + state (BLOCKED, WAITING…) |
| VisualVM / JConsole   | Giao diện đồ họa, thấy ngay thread nào BLOCKED |
| `/actuator/threads`   | Spring Boot Actuator (Java 21+ có Virtual Thread) |
| `ThreadMXBean`        | Code Java lấy danh sách + state             |

### Mẹo nhớ nhanh 6 trạng thái

**“NEW → RUN → BLOCK → WAIT → TIME_WAIT → DEAD”**  
(Nhớ 6 từ: New – Run – Block – Wait – TimeWait – Dead)

Hoặc nhớ theo bài hát quen thuộc:  
**“New → Run → Block → Wait → Time-Wait → Terminated”**  
(đếm đúng 6 nhịp là nhớ hết)

## 3. Runnable vs Callable?

**Runnable vs Callable – Bảng so sánh**

| Tiêu chí                  | **Runnable**                              | **Callable<V>**                              |
|---------------------------|--------------------------------------------|----------------------------------------------|
| Được giới thiệu từ        | Java 1.0                                   | Java 5 (cùng Generics)                       |
| Phương thức chính         | `void run()`                               | `V call() throws Exception`                  |
| Có trả về giá trị không?  | Không trả về gì                           | Có trả về giá trị (kiểu V)                   |
| Có được ném checked exception? | Không (chỉ RuntimeException)             | Có (có thể throws Exception)                |
| Dùng với Thread trực tiếp?| Có: `new Thread(runnable).start()`         | Không – phải dùng ExecutorService            |
| Dùng với ExecutorService? | Có                                        | Có (tốt hơn)                                 |
| Lấy kết quả thế nào?      | Không có cách                              | Dùng `Future<V> future = executor.submit(callable)` |
| Có thể cancel không?      | Không                                      | Có: `future.cancel(true)`                   |
| Dùng khi nào?             | Công việc fire-and-forget (log, audit…)   | Cần kết quả: gọi API, tính toán nặng, batch |
| Ví dụ thực tế             | `@Async void sendEmail()`                  | `@Async Future<BigDecimal> calculateInterest()` |
| Tương đương trong Kotlin  | `() -> Unit`                               | `() -> V`                                    |

### Ví dụ code minh hoạ (rất hay gặp trong Spring Boot)

```java
// Runnable – không trả về, không ném checked exception
Runnable runnable = () -> {
    System.out.println("Đang gửi email...");
    // không return, không throws IOException được
};

// Callable – có trả về + ném được exception
Callable<BigDecimal> callable = () -> {
    // giả lập tính lãi suất
    Thread.sleep(2000);
    if (Math.random() > 0.9) throw new IOException("Lỗi mạng");
    return balance.multiply(BigDecimal.valueOf(0.05));
};

// Cách dùng đúng 2025
ExecutorService executor = Executors.newFixedThreadPool(10);

// Runnable
executor.submit(runnable);                    // không lấy được kết quả

// Callable
Future<BigDecimal> future = executor.submit(callable);
BigDecimal interest = future.get();            // block chờ kết quả
// hoặc future.get(5, TimeUnit.SECONDS) + timeout
```

### Bảng tóm tắt 1 dòng dễ nhớ nhất

| Runnable                            | Callable                                 |
|-------------------------------------|------------------------------------------|
| “Làm rồi thôi, không cần báo cáo”   | “Làm xong phải nộp báo cáo + có thể la lỗi” |
| Dùng cho background task nhẹ        | Dùng cho task cần kết quả hoặc retry     |

### Trong Spring Boot hiện nay (2025)

| Cách dùng phổ biến                  | Viết thế nào?                                 |
|-------------------------------------|-----------------------------------------------|
| `@Async void`                       | Dùng Runnable (không trả về)                  |
| `@Async CompletableFuture<V>`       | Dùng Callable (trả về) – được dùng nhiều hơn |
| `TaskExecutor.submit(Callable)`     | Chuẩn trong service                           |

### Câu trả lời

“Runnable là void run(), không trả về, không ném checked exception → dùng cho fire-and-forget.  
Callable là V call() throws Exception, có trả về kết quả qua Future → dùng khi cần lấy kết quả hoặc xử lý exception đúng cách.  
Trong Spring Boot hiện nay mình hầu như luôn dùng Callable + CompletableFuture thay vì Runnable để linh hoạt hơn.”

## 4.synchronized là gì? synchronized block vs method?

**`synchronized` trong Java = Khóa (lock) để chỉ 1 thread được chạy đoạn code đó cùng lúc**  
→ Tránh race condition khi nhiều thread truy cập chung dữ liệu.

### 1. Hai cách dùng synchronized

| Cách dùng                    | Cú pháp                                                                 | Khóa (lock) trên cái gì?                  | Phạm vi khóa                              | Hiệu năng | Dùng khi nào? |
|------------------------------|-------------------------------------------------------------------------|--------------------------------------------|--------------------------------------------|-----------|---------------------------------------------|
| **synchronized method**      | `public synchronized void withdraw(BigDecimal amount) { ... }`         | `this` (toàn bộ object)                    | Toàn bộ method                             | Thấp hơn  | Method ngắn, không cần khóa chi tiết        |
|                              | `public static synchronized void transfer(...) { ... }`                 | Class object (`Account.class`)             | Toàn bộ static method                      |           |                                                     |
| **synchronized block**       | ```java

### Bảng so sánh siêu dễ nhớ

| Tiêu chí                       | synchronized method                         | synchronized block                                |
|--------------------------------|----------------------------------------------|----------------------------------------------------|
| Cú pháp                        | Đơn giản, chỉ thêm từ khóa                   | Dài hơn, phải chỉ rõ object khóa                  |
| Khóa trên gì?                  | Luôn là `this` hoặc `Class`                  | Bạn tự chọn (có thể là `balanceLock`, `map`, `accountId.intern()`…) |
| Phạm vi khóa                   | Toàn bộ method (thường quá rộng)            | Chỉ đoạn code bạn muốn (fine-grained lock)        |
| Hiệu năng                      | Kém hơn (khóa rộng)                          | Tốt hơn (khóa hẹp) → throughput cao hơn          |
| Linh hoạt                      | Thấp                                         | Rất cao                                           |
| Dùng trong dự án thật 2025     | Gần như không dùng (trừ method rất ngắn)     | Dùng 90% trường hợp cần lock                      |
| Ví dụ thực tế                  | ```java<br>public synchronized BigDecimal getBalance() ``` | ```java<br>synchronized (balanceLock) { balance = ... } ``` |

### Ví dụ thực tế – Rút tiền

```java
public class Account {
    private BigDecimal balance = BigDecimal.ZERO;
    // Cách 1: synchronized method → khóa cả object (quá rộng!)
    public synchronized void withdrawBad(BigDecimal amount) {
        if (balance.compareTo(amount) >= 0) {
            Thread.sleep(100);                 // giả lập chậm
            balance = balance.subtract(amount);
        }
    }

    // Cách 2: synchronized block → chỉ khóa phần thay đổi balance
    private final Object balanceLock = new Object();   // lock object riêng

    public void withdrawGood(BigDecimal amount) {
        // phần kiểm tra có thể chạy song song giữa các thread
        if (balance.compareTo(amount) < 0) {
            throw new InsufficientBalanceException();
        }

        // chỉ phần này mới cần khóa
        synchronized (balanceLock) {
            balance = balance.subtract(amount);   // critical section nhỏ nhất
        }
    }
}
```

→ Cách 2 nhanh hơn rất nhiều khi có 1000 thread cùng rút tiền.

### Mẹo nhớ nhanh + best practice 2025

| Quy tắc vàng hiện nay (2025)                              | Giải thích |
|-----------------------------------------------------------|----------|
| Không dùng `synchronized method` (trừ method < 5 dòng)   | Vì khóa quá rộng |
| Luôn dùng `synchronized block` với **private final Object lock = new Object();** | Lock object riêng, không dùng `this` |
| Không bao giờ `synchronized(String)`                      | Vì String có thể bị intern → khóa toàn cục |
| Ưu tiên các cấu trúc cao cấp hơn nếu được                 | `ReentrantLock`, `ConcurrentHashMap`, `Atomic*`, `StampedLock`, `Virtual Thread` (Java 21+) |
| `synchronized` vẫn dùng được trong các dự án cũ hoặc đoạn code nhỏ | Vẫn ổn, dễ đọc |

### Tóm lại 1 câu dễ nhớ nhất

> **synchronized method = khóa cả cái nhà**  
> **synchronized block = chỉ khóa cái tủ tiền** → nhanh hơn, an toàn hơn, được dùng 99% trong dự án thật.

