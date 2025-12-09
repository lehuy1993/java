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

## 5. Race condition là gì?

### Race Condition là gì? 

**Race Condition** = **Tình trạng 2 hoặc nhiều thread cùng truy cập dữ liệu chung và ít nhất 1 thread thay đổi dữ liệu → kết quả cuối cùng phụ thuộc vào thread nào chạy nhanh hơn (đua nhau – “race”).**

→ Kết quả **không đoán trước được**, thường **sai** và **rất khó debug**.

### Ví dụ kinh điển: Rút tiền ngân hàng 

```java
public class Account {
    private BigDecimal balance = new BigDecimal("1000");  // 1 triệu

    // KHÔNG có synchronized → có race condition
    public void withdraw(BigDecimal amount) {
        BigDecimal current = balance;           // Thread-1 đọc: 1000
                                                // Thread-2 đọc: 1000 ← cùng lúc
        BigDecimal after = current.subtract(amount);
        balance = after;                        // Thread-1 ghi: 500
                                                // Thread-2 ghi: 500 ← đè lên nhau!
    }
}
```

Hai người cùng rút 700 → đáng lẽ phải báo “không đủ tiền”  
Nhưng do race condition → tài khoản còn **500** (thay vì -400 hoặc lỗi), mất 900k của ngân hàng!

### Bảng minh hoạ race condition

| Thời gian | Thread-1 (rút 700)               | Thread-2 (rút 700)               | Biến `balance` |
|-----------|-----------------------------------|-----------------------------------|----------------|
| T1        | Đọc balance = 1000                |                                   | 1000           |
| T2        |                                   | Đọc balance = 1000                | 1000           |
| T3        | Tính 1000 - 700 = 300             |                                   | 1000           |
| T4        |                                   | Tính 1000 - 700 = 300             | 1000           |
| T5        | Ghi balance = 300                 |                                   | 300            |
| T6        |                                   | Ghi balance = 300 ← đè lên!       | 300            |

Kết quả cuối: chỉ còn 300 thay vì phải từ chối ít nhất 1 người → **mất tiền thật!**

### Các trường hợp race condition thường gặp trong dự án thật

| Tình huống                                | Hậu quả thực tế đã từng xảy ra |
|-------------------------------------------|---------------------------------|
| Tăng counter (số lượt truy cập, ID…)      | Thiếu request, số bị trùng      |
| Cập nhật số dư tài khoản                  | Mất tiền khách                  |
| `i++` trong vòng lặp đa luồng             | Kết quả sai                     |
| Cập nhật `ConcurrentHashMap` không đúng   | Mất dữ liệu                     |
| Đặt hàng đồng thời (cùng 1 sản phẩm cuối cùng) | Bán quá số lượng tồn kho        |
| Gửi email double (xác nhận đơn hàng)      | Khách nhận 2 email              |

### Cách khắc phục race condition (best practice 2025)

| Cách                                      | Dùng khi nào? |
|-------------------------------------------|---------------|
| `synchronized` block/method               | Code cũ, đơn giản |
| `ReentrantLock`                           | Cần lock công bằng, tryLock |
| `AtomicInteger`, `AtomicLong`, `LongAdder`| Tăng/giảm counter |
| `ConcurrentHashMap`                       | Map đa luồng |
| `volatile` + check-then-act pattern      | Chỉ đọc-ghi đơn giản |
| Immutable object + Copy-on-write          | Không muốn lock |
| Virtual Thread (Java 21+) + structured concurrency | Code mới, hiện đại nhất |

### Tóm lại 1 câu dễ nhớ nhất 

> **Race condition = 2+ thread “đua nhau” đọc-ghi chung 1 biến → ai ghi sau đè ai → kết quả sai và không đoán trước được.**

#

## 6. volatile dùng khi nào?

**`volatile` trong Java – Dùng khi nào & KHÔNG dùng khi nào?**  

| Trường hợp                                 | Nên dùng `volatile`? | Lý do & ví dụ thực tế (rất hay gặp)                                                                                 | Cách viết chuẩn |
|--------------------------------------------|-----------------------|----------------------------------------------------------------------------------------------------------------------|-----------------|
| 1. **Biến flag để dừng thread**           | CÓ (trường hợp kinh điển) | Dùng để báo hiệu thread dừng lại mà không cần lock<br>`private volatile boolean stopped = false;`                  | ```java
| 2. **One-time safe publication** (xuất bản an toàn một lần) | CÓ | Đăng ký listener, khởi tạo Singleton (double-checked locking), publish object sau khi tạo xong<br>`private volatile MySingleton instance;` | ```java<br>if (instance == null) {<br>    synchronized(lock) {<br>        if (instance == null)<br>            instance = new MySingleton();  // volatile đảm bảo thấy đầy đủ field<br>    }<br>} ``` |
| 3. **Biến trạng thái đơn giản chỉ đọc-ghi (status, config)** | CÓ | `volatile boolean cacheEnabled`, `volatile String currentEnv`, `volatile int serverStatus`<br>Chỉ có 1 thread ghi, nhiều thread đọc | ```java<br>private volatile boolean maintenanceMode = false;<br>public void enableMaintenance() { maintenanceMode = true; } ``` |
| 4. **Tăng/giảm counter, tính tổng, balance** | KHÔNG | `volatile int count++` → vẫn bị race condition! Vì `count++` không atomic | Dùng `AtomicInteger` thay thế |
| 5. **Cập nhật nhiều biến cùng lúc**        | KHÔNG | `volatile int x, y;` → không đảm bảo thấy cả 2 thay đổi cùng lúc | Dùng `synchronized`, `AtomicReference`, hoặc class immutable |
| 6. **Thay thế hoàn toàn cho synchronized** | KHÔNG | `volatile` chỉ đảm bảo visibility, KHÔNG đảm bảo atomicity | Cần atomic → dùng lock/atomic |
| 7. **Biến primitive lớn (long, double)**   | CÓ (bắt buộc nếu cần visibility) | Vì JVM có thể đọc/ghi non-atomic 64-bit → phải `volatile` | ```java<br>private volatile long timestamp;<br>private volatile double balance; ``` |

### Tóm tắt siêu ngắn – 3 trường hợp duy nhất nên dùng `volatile` 

| STT | Trường hợp                              | Ví dụ thực tế trong dự án ngân hàng/Spring Boot |
|-----|-----------------------------------------|--------------------------------------------------|
| 1   | Flag để dừng thread                     | `volatile boolean shutdownRequested = false;`   |
| 2   | Double-checked locking Singleton        | Lazy init bean, config, cache…                  |
| 3   | Biến trạng thái chỉ 1 writer, nhiều reader | `volatile boolean maintenanceMode`, `volatile String activeProfile` |

### Mẹo nhớ nhanh nhất 

> **“Chỉ dùng `volatile` khi:**  
> - Có đúng **1 thread ghi**  
> - Nhiều thread **chỉ đọc**  
> - Hoặc là **flag dừng** / **publish object một lần**  
> Còn lại → dùng `Atomic*`, `synchronized`, hoặc immutable!”

### Ví dụ thực tế hiện nay

```java
@Service
public class PaymentService {
    private volatile boolean circuitBreakerOpen = false;   // 1 writer (hystrix), nhiều reader
    private final AtomicInteger failedCount = new AtomicInteger(); // counter → dùng Atomic, không dùng volatile

    public void markFailure() {
        if (failedCount.incrementAndGet() > 10) {
            circuitBreakerOpen = true;   // volatile đủ vì chỉ 1 thread cập nhật
        }
    }

    public boolean isOpen() {
        return circuitBreakerOpen;      // nhiều thread đọc → thấy ngay giá trị mới
    }
}
```
#

## 7.ExecutorService là gì?

### ExecutorService là gì? – Giải thích siêu dễ hiểu + thực tế 2025

**ExecutorService = “Quản lý bãi đỗ xe cho thread”**  
Thay vì tự `new Thread(...).start()` lung tung (dễ quá tải, khó kiểm soát), bạn đưa task cho ExecutorService → nó tự quyết định tạo bao nhiêu thread, tái sử dụng, giới hạn, tắt mở ra sao.

### Bảng so sánh “trước và sau khi có ExecutorService”

| Cách làm                              | Trước (cùi bắp)                     | Sau (chuẩn 2025) – ExecutorService                             |
|---------------------------------------|-------------------------------------|-----------------------------------------------------------------|
| Tạo thread                            | `new Thread(task).start()` mỗi lần | `executor.submit(task)` hoặc `executor.execute(task)`          |
| Số lượng thread                       | Không giới hạn → dễ OOM(OutOfMemoryError)             | Giới hạn (thread pool) → an toàn                                |
| Tái sử dụng thread                    | Không → tạo mới liên tục            | Có → thread được tái sử dụng                                    |
| Dừng tất cả thread khi tắt ứng dụng   | Phải tự loop + interrupt            | Chỉ cần `executor.shutdownNow()`                                |
| Chờ tất cả task hoàn thành            | Phải tự join từng cái               | `executor.awaitTermination(...)`                                |
| Dùng trong Spring Boot                | Viết tay → dễ sai                   | `@Async` + `TaskExecutor` tự động dùng ExecutorService         |

### Các loại ExecutorService phổ biến nhất (phải nhớ tên)

| Loại                                 | Cách tạo                                             | Dùng khi nào (thực tế 2025)                                                                 |
|--------------------------------------|------------------------------------------------------|----------------------------------------------------------------------------------------------|
| `newFixedThreadPool(n)`              | `Executors.newFixedThreadPool(10)`                  | Web server, xử lý request (Tomcat mặc định dùng kiểu này)                                   |
| `newCachedThreadPool()`              | `Executors.newCachedThreadPool()`                   | Nhiều task ngắn, không đoán trước được (cẩn thận OOM nếu task dài)                          |
| `newSingleThreadExecutor()`          | `Executors.newSingleThreadExecutor()`               | Task phải chạy tuần tự (ví dụ: ghi log, audit)                                               |
| `newScheduledThreadPool(n)`          | `Executors.newScheduledThreadPool(5)`               | Lên lịch: `@Scheduled`, delay task, retry định kỳ                                            |
| **Virtual Thread (Java 21+)**        | `Executors.newVirtualThreadPerTaskExecutor()`       | Tốt nhất 2025: hàng triệu task đồng thời, nhẹ như lông → dùng cho WebClient, REST API call   |

### Ví dụ thực tế chuẩn Spring Boot 3 + Java 21 (2025)

```java
@Service
@RequiredArgsConstructor
public class PaymentService {

    // Cách 2025: Virtual Thread – nhẹ hơn 1000 lần
    private final ExecutorService executor = 
        Executors.newVirtualThreadPerTaskExecutor();   // hàng triệu task cũng OK

    public CompletableFuture<BigDecimal> calculateInterestAsync(Long accountId) {
        return CompletableFuture.supplyAsync(() -> {
            // task nặng 2 giây – nhưng không block thread thật
            Thread.sleep(2000);
            return BigDecimal.valueOf(123_456);
        }, executor);   // chỉ định executor
    }

    // Khi tắt ứng dụng – Spring sẽ tự shutdown hộ
    @PreDestroy
    public void shutdown() {
        executor.shutdownNow();
    }
}
```

### Spring Boot tự động dùng ExecutorService ở đâu?

| Tính năng Spring Boot               | Dùng ExecutorService nào?                     |
|-------------------------------------|-----------------------------------------------|
| `@Async`                            | `TaskExecutor` (mặc định là SimpleAsyncTaskExecutor → không tốt) → nên config thành ThreadPoolTaskExecutor hoặc Virtual Thread |
| `@Scheduled`                        | `ScheduledThreadPool`                         |
| WebClient, RestTemplate (non-blocking) | Virtual Thread executor (Java 21+)            |
| Tomcat/NETTY worker threads         | FixedThreadPool (Tomcat mặc định 200 thread)  |


“ExecutorService là framework quản lý thread pool thay vì tự tạo `new Thread()` mỗi lần.  
Nó giúp giới hạn số thread, tái sử dụng, shutdown an toàn và hỗ trợ Future/CompletableFuture.  
Từ Java 21 mình dùng `newVirtualThreadPerTaskExecutor()` để chạy hàng triệu task đồng thời mà không lo OOM – đây là best practice 2025.”

## 8.Future và CompletableFuture khác nhau thế nào?

**Future vs CompletableFuture**

| Tiêu chí                         | `Future<V>` (Java 5)                                 | `CompletableFuture<V>` (Java 8+)                          |
|----------------------------------|-------------------------------------------------------|------------------------------------------------------------|
| Từ Java nào?                     | Java 5                                                | Java 8                                                     |
| Có thể chain (thenApply, thenCompose…)? | Không                                         | Có (hơn 50 method chain siêu mạnh)                         |
| Có thể kết hợp nhiều Future?     | Không                                                 | Có: `thenCombine`, `allOf`, `anyOf`                        |
| Có thể xử lý exception trong chain? | Không                                              | Có: `exceptionally`, `handle`, `whenComplete`              |
| Blocking hay non-blocking?       | `future.get()` → **blocking** luôn                    | Có thể non-blocking (dùng `thenAccept`, `thenRun`…)        |
| Có thể hoàn thành thủ công?      | Không (chỉ Executor tự hoàn thành)                    | Có: `complete(value)`, `completeExceptionally(ex)`         |
| Async method có sẵn?             | Không                                                 | Có: `thenApplyAsync`, `thenComposeAsync`, `supplyAsync`   |
| Dùng trong thực tế 2025          | Gần như **không ai dùng trực tiếp** nữa               | Dùng 99% trong Spring Boot, WebClient, @Async              |
| Ví dụ ngắn nhất                  | `Future<String> f = executor.submit(task); f.get();` | `CompletableFuture.supplyAsync(() -> task).thenApply(...);` |

### Ví dụ thực tế – Gọi 3 API song song (rất hay gặp)

```java
// Cách cũ – Future (đệ quy, blocking, khó đọc)
Future<User> f1 = userService.findUser(id);
Future<Account> f2 = accountService.findAccount(id);
Future<Order> f3 = orderService.findLastOrder(id);

User user = f1.get();           // block
Account acc = f2.get();         // block lại
Order order = f3.get();         // block tiếp → chậm kinh khủng

// Cách mới 2025 – CompletableFuture (non-blocking, đẹp như JS Promise)
CompletableFuture<UserResponse> result = CompletableFuture.supplyAsync(() -> userService.findUser(id))
    .thenCombine(CompletableFuture.supplyAsync(() -> accountService.findAccount(id)), 
        (user, account) -> buildResponse(user, account))
    .thenCombineAsync(CompletableFuture.supplyAsync(() -> orderService.findLastOrder(id)), 
        (resp, order) -> enrichWithOrder(resp, order))
    .exceptionally(ex -> {                          // bắt lỗi ở bất kỳ bước nào
        log.error("Lỗi lấy dữ liệu user", ex);
        return fallbackResponse();
    });

// Dùng trong controller (Spring Boot 3 + Java 21)
@GetMapping("/user/{id}")
public CompletableFuture<UserResponse> getUser(@PathVariable Long id) {
    return userResponseService.buildFullResponse(id);    // trả luôn CompletableFuture
}
```

### Bảng tóm tắt 1 dòng dễ nhớ nhất

| Future                                    | CompletableFuture                                 |
|-------------------------------------------|----------------------------------------------------|
| “Tao làm xong rồi mày tự get() mà chờ”    | “Tao làm xong sẽ tự gọi tiếp hàm khác, không cần mày block” |

### Spring Boot + WebFlux hiện nay (2025)

| Tình huống                             | Dùng cái nào?            | Ghi chú |
|----------------------------------------|--------------------------|-------|
| `@Async` trả về giá trị                | CompletableFuture        | `@Async CompletableFuture<X>` |
| WebClient (reactive)                   | Mono/Flux (Project Reactor) → nhưng vẫn có thể convert sang CompletableFuture |
| Gọi nhiều microservices song song      | CompletableFuture.allOf()| Chuẩn pattern 2025 |
| Legacy code còn dùng Future            | Nên refactor sang CompletableFuture | Dễ bảo trì hơn |


“`Future` chỉ là hộp đựng kết quả, phải `get()` blocking.  
`CompletableFuture` là Future trên steroid: chain được, combine được, xử lý lỗi được, chạy async thật sự.  
Từ Java 8 trở đi, đặc biệt Spring Boot + Java 21 hiện nay, 99% mình dùng `CompletableFuture`, `Future` cũ gần như không còn dùng trực tiếp nữa.”

## 9.ThreadPoolExecutor có bao nhiêu loại pool?

### ThreadPoolExecutor trong Java có **5 loại pool phổ biến nhất** 


| # | Tên pool (cách tạo)                                   | Loại ThreadPoolExecutor bên trong | Dùng khi nào (thực tế 2025)                                                                 | Ưu điểm                                                                 | Nhược điểm / Cảnh báo |
|---|-------------------------------------------------------|------------------------------------|----------------------------------------------------------------------------------------------|--------------------------------------------------------------------------|------------------------|
| 1 | `Executors.newFixedThreadPool(n)`                    | Fixed (số thread cố định)          | Tomcat worker threads, xử lý request web, xử lý job có giới hạn rõ ràng                     | Ổn định, dễ kiểm soát, không OOM                                        | Tốn RAM nếu n lớn |
| 2 | `Executors.newCachedThreadPool()`                     | Core=0, max=Integer.MAX_VALUE      | Nhiều task ngắn, không đoán trước được (ví dụ: gửi thông báo, gọi API nhanh)                | Tái sử dụng thread tốt, tự scale                                        | Dễ OOM nếu task chậm (tạo hàng triệu thread) → **cấm dùng production** |
| 3 | `Executors.newSingleThreadExecutor()`                | Fixed(1) + queue vô hạn            | Task phải chạy tuần tự: ghi log, audit, cập nhật counter, gửi email quan trọng               | Đảm bảo thứ tự, đơn giản                                                | Chậm nếu task chậm → block toàn bộ |
| 4 | `Executors.newScheduledThreadPool(n)`                 | Fixed + DelayedQueue               | `@Scheduled`, delay task, retry định kỳ, heartbeat, cron job                               | Hỗ trợ schedule, delay, periodic                                        | Không dùng cho task không có lịch |
| 5 | **`Executors.newVirtualThreadPerTaskExecutor()`** (Java 21+) | **Virtual Thread** (không phải ThreadPoolExecutor thật) | **TỐT NHẤT 2025**: WebClient, REST call, @Async, gọi hàng triệu API song song               | Nhẹ như lông (~1MB stack), tạo hàng triệu cũng OK, không block           | Chỉ dùng từ Java 21+, không dùng cho task block I/O lâu |

### Bảng “Dự án thật 2025 dùng loại nào?”

| Dự án / Tính năng                                | Loại pool được dùng nhiều nhất (2025)                              | Lý do |
|--------------------------------------------------|---------------------------------------------------------------------|-------|
| Spring Boot MVC + Tomcat                         | FixedThreadPool (200 thread mặc định) hoặc Virtual Thread          | Ổn định |
| Gọi API ngân hàng, Momo, NAPAS, VNPay…           | Virtual Thread hoặc Fixed(50–200)                                   | Không block |
| `@Async` gửi email, push noti, ghi log          | Virtual Thread (Java 21+) hoặc Fixed(10–50)                         | Nhẹ + an toàn |
| Batch job tính lãi, đối soát                     | Fixed(10–100) hoặc ScheduledThreadPool                              | Giới hạn CPU |
| Retry logic, circuit breaker                     | ScheduledThreadPool hoặc Virtual Thread                            | Delay retry |
| **Cấm tuyệt đối** trong production              | `newCachedThreadPool()`                                             | Dễ OOM chết app |


“ThreadPoolExecutor có 5 loại chính từ Executors:
1. Fixed – ổn định, dùng cho web server
2. Cached – **cấm dùng production** vì dễ tạo hàng triệu thread → OOM
3. Single – chạy tuần tự
4. Scheduled – cho task có lịch
5. Virtual Thread (Java 21+) – hiện là best practice 2025, thay thế gần hết các loại cũ khi làm non-blocking task.

Hiện tại mình dùng Virtual Thread cho 95% @Async và WebClient call, chỉ còn dùng Fixed cho Tomcat worker và batch nặng.”

### Tóm lại 1 câu dễ nhớ nhất

| Loại pool                 | Câu thần chú nhớ nhanh |
|---------------------------|------------------------|
| Fixed                     | “Nhà có sẵn 50 nhân viên” |
| Cached                    | “Tuyển thoải mái, không giới hạn” → **cấm** |
| Single                    | “Chỉ 1 nhân viên làm tuần tự” |
| Scheduled                 | “Nhân viên có đồng hồ hẹn giờ” |
| Virtual Thread (Java 21)  | “Triệu nhân viên ảo, nhẹ như không” → **dùng thay hết** |

## 10. Semaphore vs CountDownLatch

**Semaphore vs CountDownLatch **  

| Tiêu chí                      | **Semaphore**                                  | **CountDownLatch**                              |
|-------------------------------|------------------------------------------------|-------------------------------------------------|
| Mục đích chính                | Giới hạn số thread cùng truy cập tài nguyên   | Chờ cho một nhóm thread hoàn thành xong        |
| Câu nói dễ nhớ nhất           | “Chỉ cho tối đa N đứa vào phòng cùng lúc”      | “Chờ cho đúng N đứa làm xong mới mở cửa”        |
| Có thể tái sử dụng không?     | Có (acquire → release → acquire lại được)     | Không (countDown về 0 là hết, không reset được) |
| Ai gọi `release()`?           | Thread nào cũng được (thường là thread dùng xong) | Chỉ thread hoàn thành công việc mới gọi `countDown()` |
| Ai gọi `acquire()` / `await()`| Thread muốn vào tài nguyên                    | Thread chính (main) hoặc coordinator            |
| Có thể tăng count lên không?  | Có (`semaphore.release()` tăng permit)         | Không (chỉ giảm từ N → 0)                       |
| Dùng khi nào (thực tế 2025)   | - Giới hạn kết nối DB (max 20)<br>- Rate limit API (100 req/s)<br>- Giới hạn download song song | - Chờ 10 API song song xong rồi mới tổng hợp<br>- Parallel test (chờ 50 thread test xong)<br>- Batch job chờ tất cả sub-task |
| Ví dụ thực tế                 | ```java
| Có thể timeout không?         | `acquire(timeout)` Có                         | `await(timeout)` Có                             |
| Có thể dùng thay thế nhau?    | Không nên                                      | Không nên                                       |
| Java từ phiên bản nào         | Java 5                                         | Java 5                                          |

### Ví dụ thực tế 

```java
// 1. Semaphore – giới hạn 10 kết nối DB cùng lúc
private static final Semaphore DB_SEMAPHORE = new Semaphore(10);

public User getUser(Long id) throws InterruptedException {
    DB_SEMAPHORE.acquire();           // nếu đang có 10 thread → chờ
    try {
        return jdbcTemplate.query(...);
    } finally {
        DB_SEMAPHORE.release();       // trả lại permit
    }
}

// 2. CountDownLatch – gọi 5 API song song rồi mới build response
public Dashboard getDashboard(Long userId) throws Exception {
    CountDownLatch latch = new CountDownLatch(5);

    CompletableFuture<User> f1 = CompletableFuture.supplyAsync(() -> { 
        User u = userService.get(userId); latch.countDown(); return u; 
    });
    // ... 4 future khác, mỗi cái countDown() khi xong

    latch.await(5, TimeUnit.SECONDS);   // chờ tối đa 5s
    // tất cả xong → mới build response
}
```

### Mẹo nhớ nhanh nhất (2 câu thần chú)

| Semaphore                     | CountDownLatch                             |
|-------------------------------|--------------------------------------------|
| “Tao là bảo vệ, chỉ cho 20 đứa vào hồ bơi” | “Tao là huấn luyện viên, chờ 20 đứa bơi xong mới cho về” |


“Semaphore dùng để giới hạn số lượng thread truy cập tài nguyên cùng lúc, có thể tái sử dụng.  
CountDownLatch dùng để chờ một nhóm thread hoàn thành xong (countDown về 0), chỉ dùng 1 lần.  
Trong dự án mình dùng Semaphore để giới hạn connection pool, dùng CountDownLatch để chờ nhiều API song song xong rồi mới trả response.”

## 11. ThreadLocal dùng khi nào?

| Khái niệm         | Là gì? (1 câu dễ nhớ)                                      | Dùng khi nào? (tình huống thực tế 100% – 2025)                                                                                 | Vai trò chính (trong hệ thống)                                      | So sánh / Thay thế / Lưu ý quan trọng                                                                                         |
|-------------------|-----------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| **ThreadLocal**   | “Mỗi thread có một bản sao riêng của biến, không chia sẻ” | 1. Lưu **User context** (userId, username, token, traceId) trong request<br>2. Lưu **Request scope bean** trong Spring<br>3. Lưu **Transaction context** (Hibernate Session cũ)<br>4. Lưu **MDC logging context** (logback traceId)<br>5. DateFormat, SimpleDateFormat (trước Java 8) | Giữ thông tin riêng cho từng request/thread mà không cần truyền tham số lung tung | • Không dùng để truyền tham số (dễ leak)<br>• Phải luôn `remove()` trong filter hoặc `@Bean(scope = REQUEST)`<br>• Java 21+ ít dùng hơn vì có Virtual Thread + StructuredTaskScope |

### Ví dụ thực tế 

```java
// 1. Cách chuẩn nhất hiện nay – Spring Request Scope
@Scope("request")
@Component
public class RequestContext {
    private Long userId;
    private String traceId;
    // getter + setter
}

// 2. Cách thủ công vẫn thấy rất nhiều (dùng ThreadLocal)
public class UserContextHolder {
    private static final ThreadLocal<RequestContext> context = new ThreadLocal<>();

    public static void set(RequestContext ctx) { context.set(ctx); }
    public static RequestContext get() { return context.get(); }
    public static void clear() { context.remove(); }   // BẮT BUỘC gọi ở filter cuối
}

// Filter bắt buộc có (nếu dùng ThreadLocal)
@WebFilter(urlPatterns = "/*")
public class UserContextFilter implements Filter {
    @Override
    public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain) 
            throws IOException, ServletException {
        try {
            RequestContext ctx = new RequestContext();
            ctx.setUserId(getUserIdFromJwt());
            ctx.setTraceId(UUID.randomUUID().toString());
            UserContextHolder.set(ctx);
            MDC.put("traceId", ctx.getTraceId());   // logback
            chain.doFilter(req, res);
        } finally {
            MDC.clear();
            UserContextHolder.clear();   // QUAN TRỌNG NHẤT – tránh memory leak
        }
    }
}
```

### Khi nào KHÔNG được dùng ThreadLocal?

| Trường hợp                           | Hậu quả nếu vẫn dùng                                   | Giải pháp thay thế 2025                     |
|--------------------------------------|--------------------------------------------------------|---------------------------------------------|
| Trong thread pool (Tomcat, @Async)   | Memory leak → OOM sau vài ngày                         | Dùng `@Scope("request")` hoặc truyền tham số |
| Java 21+ Virtual Thread              | Mỗi request 1 Virtual Thread → ThreadLocal thành global | Dùng StructuredTaskScope hoặc record local |
| Truyền tham số giữa các method       | Code rối, khó test                                     | Truyền tham số bình thường hoặc DTO         |


“ThreadLocal dùng để lưu thông tin riêng cho từng request/thread như userId, traceId, MDC.  
Trước đây dùng rất nhiều, nhưng từ Spring 5 + Java 21 mình ưu tiên `@Scope("request")` hoặc truyền tham số trực tiếp, chỉ còn dùng ThreadLocal khi cần tương thích legacy hoặc tích hợp MDC logging.  
Quan trọng nhất là **luôn luôn `remove()` trong filter finally** để tránh memory leak trong thread pool.”

Nhớ 1 câu thần chú:  
**“ThreadLocal = biến riêng của thread, nhưng trong thread pool thì nó thành biến chung → dễ leak → phải remove!”**

