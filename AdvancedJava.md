## 1.Java Memory Leak là gì?  
→ **Không phải rò rỉ bộ nhớ kiểu C/C++** (Java có GC mà).  
→ **Memory Leak trong Java = object vẫn còn được tham chiếu (reference) → GC không dọn được → Heap đầy dần → OutOfMemoryError**, dù bạn nghĩ nó đã “hết vòng đời”.

Dễ nhớ: **“Vẫn còn ai đó giữ tham chiếu → GC không dám vứt → bộ nhớ phình to mãi mãi”**

### Top 8 nguyên nhân Memory Leak phổ biến nhất (99% thực tế là do mấy cái này)

| STT | Nguyên nhân                                      | Ví dụ thực tế siêu hay gặp                                                                 | Cách phát hiện & sửa |
|---|--------------------------------------------------|---------------------------------------------------------------------------------------------|----------------------|
| 1 | **Static field giữ object lâu dài**              | `private static List<User> cache = new ArrayList<>();` → thêm mãi không xóa                | Không dùng static nếu không cần, hoặc dùng WeakHashMap |
| 2 | **Thread/ThreadLocal không được dọn**            | Tạo Thread mới liên tục (Executor không shutdown), hoặc quên `threadLocal.remove()`         | Luôn `executor.shutdown()`, luôn `threadLocal.remove()` sau khi dùng |
| 3 | **Listener/Observer không unregister**          | Swing: `button.addActionListener(listener)` nhưng không remove khi đóng form               | Luôn unregister trong `dispose()` / `onDestroy()` |
| 4 | **Collection (List, Map, Set) thêm mãi không xóa** | Cache tự viết: `map.put(key, bigObject)` nhưng không có TTL hoặc không remove khi hết hạn | Dùng Guava Cache, Caffeine, hoặc WeakHashMap |
| 5 | **Unclosed resource giữ native memory**          | `new BufferedReader(... )` quên `close()`, Connection, Stream, Cursor (Android)            | Dùng try-with-resources (tự close) |
| 6 | **ClassLoader leak** (webapp hot deploy)        | Tomcat/JBoss deploy lại WAR nhiều lần → old ClassLoader + static field không bị GC         | Dùng tool như VisualVM + plugin tìm “classloader leak” |
| 7 | **String.intern() quá nhiều**                    | Đưa hàng triệu String vào native String table (trước Java 7 ở PermGen, Java 8+ ở native memory) | Tránh intern() với dữ liệu người dùng |
| 8 | **Object finalize() có bug → resurrection**     | Trong `finalize()` lại gán `static field = this` → object sống lại sau khi đã được GC chọn | Không override finalize() nữa (Java 9+ đã deprecated) |

### Ví dụ thực tế “điển hình chết người” (hay gặp nhất)

#### Ví dụ 1 – Static List (99% công ty Việt Nam từng bị)
```java
public class BadCache {
    private static final List<BigObject> cache = new ArrayList<>(); // ← static!!!

    public static void add(BigObject obj) {
        cache.add(obj);    // thêm mãi mãi
    }
}
// → 1 tháng sau: OutOfMemoryError: Java heap space
```

#### Ví dụ 2 – ThreadLocal trong Web (Spring Boot)
```java
public class UserContext {
    private static final ThreadLocal<User> holder = new ThreadLocal<>();

    public static void set(User user) { holder.set(user); }
    public static User get() { return holder.get(); }
    // QUÊN: public static void remove() { holder.remove(); }
}
// → Mỗi request 1 thread trong pool → User object cũ vẫn sống mãi
// → Tomcat thread pool 200 thread → 200 User object leak
```

Sửa:
```java
@RequestScoped hoặc dùng Filter:
try {
    UserContext.set(currentUser);
    chain.doFilter(...);
} finally {
    UserContext.remove();   // ← BẮT BUỘC
}
```

### Cách phát hiện Memory Leak khi chạy thực tế

| Công cụ                  | Dùng để làm gì?                                      |
|--------------------------|-------------------------------------------------------|
| VisualVM / JConsole     | Xem Heap dump, thấy object nào tăng dần mãi           |
| Eclipse MAT              | Mở file .hprof → tìm “Leak Suspects” tự động          |
| `jmap -dump` + MAT       | Lấy heap dump khi OOM                                 |
| YourKit, JProfiler      | Công cụ trả phí, cực mạnh, báo leak ngay lập tức      |
| Spring Boot Actuator + `/heapdump` | Tự động download heap dump mà không cần restart     |

### Tóm tắt siêu ngắn – Nguyên tắc vàng tránh leak

| Quy tắc                     | Ghi nhớ 1 câu                                      |
|-----------------------------|----------------------------------------------------|
| Không để static giữ object không cần thiết | “Static = sống mãi mãi”                           |
| Luôn remove ThreadLocal     | “Request xong → remove()”                         |
| Luôn unregister listener   | “Mở thì phải đóng”                                |
| Collection cache phải có TTL/eviction | “Thêm thì phải có lúc xóa”                       |
| Luôn dùng try-with-resources | “Resource phải close”                             |

**Chỉ cần tránh 5 cái trên → 99% bạn sẽ không bao giờ bị memory leak trong Java nữa!**


## 2. SoftReference, WeakReference, PhantomReference – So sánh dễ nhớ nhất (2025)

| Loại Reference       | GC dọn khi nào?                              | Dùng để làm gì? (thực tế)                                   | Ví dụ điển hình & thư viện dùng nó                  | Có lấy được object không? |
|----------------------|-----------------------------------------------|------------------------------------------------------------|-----------------------------------------------------|----------------------------|
| **Strong Reference** (mặc định) | Chỉ khi không còn tham chiếu nào             | Bình thường, 99% code bạn viết                             | `User user = new User();`                           | Có                        |
| **SoftReference**    | Khi JVM **sắp hết bộ nhớ** (trước OOM)       | **Cache thông minh** – giữ được lâu nhất có thể            | Guava Cache (size-based), Caffeine, Spring Cache   | Có (nếu chưa bị dọn)      |
| **WeakReference**    | Ngay khi **không còn strong reference**      | Tránh memory leak + biết khi object bị GC                  | WeakHashMap, ThreadLocal (nội bộ), Canonicalizing  | Có (nhưng thường null)    |
| **PhantomReference** | Ngay sau khi object bị **finalize** và GC     | Biết chính xác object đã chết để dọn tài nguyên ngoài Heap (file handle, native memory…) | Cleaner (Java 9+ thay finalize), Netty ByteBuf, DB connection pool | Không (luôn null)         |

### Bảng “1 câu nhớ trọn đời”

| Loại                | GC dọn lúc nào?                     | Câu thần chú dễ nhớ nhất                              |
|---------------------|-------------------------------------|-------------------------------------------------------|
| SoftReference       | Khi JVM **gần chết** (trước OOM)    | “Cache – sống lâu nhất có thể”                        |
| WeakReference       | Ngay khi **không còn strong ref**   | “Biết object chết ngay lập tức”                       |
| PhantomReference    | Ngay sau khi object **chết thật**   | “Người đưa tang – dọn xác”                            |

### Ví dụ thực tế từng loại

#### 1. SoftReference – Cache thông minh (hay gặp nhất)

```java
// Cache ảnh: chỉ xóa khi sắp OOM
Map<String, SoftReference<BufferedImage>> imageCache = new ConcurrentHashMap<>();

public BufferedImage getImage(String path) {
    SoftReference<BufferedImage> ref = imageCache.get(path);
    BufferedImage img = ref != null ? ref.get() : null;  // có thể null nếu bị GC
    if (img == null) {
        img = ImageIO.read(new File(path));
        imageCache.put(path, new SoftReference<>(img));
    }
    return img;
}
```
→ Dùng trong: Caffeine, Guava Cache (`softValues()`), Spring Cache mặc định.

#### 2. WeakReference – Tránh leak + WeakHashMap

```java
// WeakHashMap tự động xóa entry khi key không còn được dùng ở nơi khác
Map<User, String> map = new WeakHashMap<>();
User key = new User("A");
map.put(key, "data");
// key = null; → lần GC sau key + value tự động biến mất khỏi map
```

ThreadLocal nội bộ cũng dùng WeakReference cho key → nên bạn **phải gọi `threadLocal.remove()`**.

#### 3. PhantomReference – “Người đưa tang” (cao cấp)

```java
PhantomReference<Object> phantom = new PhantomReference<>(obj, referenceQueue);

Reference<? extends Object> ref;
while ((ref = referenceQueue.poll()) != null) {
    // Object đã chết chắc chắn → dọn file, native memory…
    cleanUp(ref);
}
```
→ Java 9+ thay thế `finalize()` bằng `Cleaner` (dùng PhantomReference bên trong).

### So sánh trực quan cực dễ nhớ

| Bạn muốn…                              | Dùng loại nào?       | Vì sao? |
|----------------------------------------|----------------------|---------|
| Cache lớn, không muốn OOM              | SoftReference        | Sống lâu nhất có thể |
| Map tự động xóa khi key không còn dùng | WeakReference + WeakHashMap | Tự động dọn |
| Biết chính xác object chết để dọn file/native | PhantomReference + ReferenceQueue | Chỉ nó báo chính xác |
| Bình thường, không cần đặc biệt        | Strong (mặc định)    | Đơn giản nhất |

### Tóm lại

1. **SoftReference** → Cache (Caffeine, Guava, Spring dùng)
2. **WeakReference** → WeakHashMap, ThreadLocal (phải remove!)
3. **PhantomReference** → Dọn tài nguyên ngoài Heap (Cleaner, Netty, DB pool)

## 3. ExecutorService là gì? 

**ExecutorService = “Ông quản lý thợ”**  
Bạn chỉ đưa việc (task) cho ông ấy, còn việc tạo thread, tái sử dụng thread, giới hạn số thread, tắt an toàn… → ông ấy lo hết!

| Cách làm                          | Tạo thread thủ công                              | Dùng ExecutorService (chuẩn hiện đại)                     |
|-----------------------------------|--------------------------------------------------|------------------------------------------------------------|
| Code ví dụ                        | ```java
| Tạo bao nhiêu thread?             | Mỗi task = 1 thread mới → dễ lên hàng nghìn     | Giới hạn cố định (ví dụ 10 thread) → an toàn, nhanh       |
| Tái sử dụng thread?               | Không → tạo mới → hủy → tạo mới (rất tốn)       | Có → thread pool, dùng lại mãi mãi                        |
| Giới hạn số thread đồng thời      | Không kiểm soát được → dễ quá tải server        | Có (-fixed, cached, single…)                              |
| Tắt chương trình có an toàn?      | Không → JVM có thể treo nếu thread còn chạy     | Có → `shutdown()` + `awaitTermination()` → tắt sạch      |
| Xử lý exception trong task        | Phải tự try-catch trong run()                   | Có `Future` hoặc `CompletableFuture` → bắt lỗi dễ hơn     |
| Trả kết quả từ task               | Khó, phải dùng callback tự viết                 | Dễ → `Future<T>` hoặc `CompletableFuture<T>`              |
| Được dùng trong thực tế 2025      | Không ai dùng nữa (chỉ để học)                  | 100% dự án dùng (Spring Boot, microservice, Android…)    |

### Các loại ExecutorService phổ biến nhất (phải thuộc)

| Loại                              | Cú pháp tạo                                             | Khi nào dùng? (thực tế)                                 |
|-----------------------------------|----------------------------------------------------------|----------------------------------------------------------|
| **FixedThreadPool** (hay nhất)    | `Executors.newFixedThreadPool(10)`                      | Web server, API, xử lý request → giới hạn cố định       |
| **CachedThreadPool**              | `Executors.newCachedThreadPool()`                       | Nhiều task ngắn, đến rồi đi nhanh (ví dụ gửi email)     |
| **SingleThreadExecutor**          | `Executors.newSingleThreadExecutor()`                   | Task phải chạy tuần tự (ví dụ ghi log, background job) |
| **ScheduledThreadPool**           | `Executors.newScheduledThreadPool(4)`                   | Lên lịch chạy định kỳ (cron job, heartbeat)            |
| **ForkJoinPool** (Java 8+)       | `ForkJoinPool.commonPool()` hoặc new riêng              | Parallel Stream, xử lý đệ quy lớn (divide & conquer)    |

### Ví dụ thực tế – Trước vs Sau khi dùng ExecutorService

#### Trước (sai – đừng bao giờ làm thế này)
```java
for (int i = 0; i < 10000; i++) {
    new Thread(() -> {
        processOrder();   // 10.000 thread cùng lúc → server chết!
    }).start();
}
```

#### Sau (đúng – chuẩn mọi dự án)
```java
ExecutorService executor = Executors.newFixedThreadPool(20); // chỉ tối đa 20 thread

for (int i = 0; i < 10000; i++) {
    executor.submit(() -> processOrder());   // tự động xếp hàng, tái sử dụng thread
}

// Khi tắt ứng dụng (rất quan trọng!)
executor.shutdown();                        // không nhận task mới
executor.awaitTermination(10, TimeUnit.SECONDS); // đợi tối đa 10s
```

### Spring Boot thì dùng thế nào? (99% bạn sẽ dùng cái này)

```java
@Configuration
public class ThreadConfig {
    
    @Bean
    public ExecutorService taskExecutor() {
        return Executors.newFixedThreadPool(20);
    }
    
    // Hoặc tốt hơn nữa (từ Spring Boot 2.1+)
    @Bean
    public TaskExecutor asyncExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(10);
        executor.setMaxPoolSize(50);
        executor.setQueueCapacity(1000);
        executor.setThreadNamePrefix("MyAsync-");
        executor.initialize();
        return executor;
    }
}

// Dùng chỉ cần @Async
@Service
public class EmailService {
    @Async
    public void sendEmail(User user) { ... }
}
```

### Tóm tắt siêu ngắn – 1 bảng để nhớ mãi mãi

| Bạn muốn…                        | Tạo Thread thủ công | ExecutorService         | Kết luận                 |
|----------------------------------|---------------------|--------------------------|---------------------------|
| Kiểm soát số thread              | Không               | Có                       | Dùng Executor             |
| Tái sử dụng thread               | Không               | Có                       | Dùng Executor             |
| Tắt ứng dụng an toàn             | Không               | Có                       | Dùng Executor             |
| Trả kết quả từ task              | Khó                 | Dễ (Future)              | Dùng Executor             |
| Viết code hiện đại, sạch         | Không               | Có                       | Dùng Executor             |
| Được phỏng vấn senior chấp nhận | Không               | Có                       | Dùng Executor             |

### Câu thần chú của lập trình viên Java chuyên nghiệp

> “Từ Java 5 (2004) trở đi, **không ai tạo `new Thread()` trực tiếp nữa**  
> **Tạo thread thủ công = red flag trong code review**  
> **Luôn luôn dùng ExecutorService hoặc `@Async`**

Từ nay thấy `new Thread(...).start()` → lập tức sửa thành `executor.submit(...)` là đúng chuẩn 100% dự án thực tế!


## 4. Các Design Pattern “hay ra đề + phỏng vấn + dùng thật” nhất trong Java/Spring Boot  
Xếp theo tần suất gặp thực tế (2025)

| STT | Pattern                | Mục đích chính (1 câu nhớ luôn)                              | Dùng ở đâu thực tế (rất hay gặp)                                                                 | Ví dụ ngắn gọn / Spring có sẵn chưa? |
|-----|------------------------|-------------------------------------------------------------|--------------------------------------------------------------------------------------------------|---------------------------------------|
| 1   | **Singleton**          | Chỉ có đúng **1 instance** trong toàn ứng dụng               | Config, Cache, Connection pool, Logger                                                             | `@Bean` (scope singleton mặc định), `@Service`, `@Configuration` |
| 2   | **Factory / Factory Method** | Tạo object mà không cần biết class cụ thể nào                | `BeanFactory`, `ObjectMapper`, `RestTemplateBuilder`, tạo payment gateway (Momo, VNPay…)        | Spring: `BeanFactory`, `ApplicationContext` |
| 3   | **Abstract Factory**   | Tạo họ (family) các object liên quan                          | Tạo bộ UI (WindowsButton + WindowsTextbox), tạo bộ payment (VNPayFactory → VNPayWeb + VNPayQR)   | Ít dùng thuần, nhưng Spring Boot auto-config là kiểu này |
| 4   | **Builder**            | Tạo object phức tạp có nhiều tham số optional                | `StringBuilder`, `RestTemplateBuilder`, `Mockito.mock()`, tạo DTO request lớn                  | Lombok `@Builder`, `Immutable.Builder` (Immutables) |
| 5   | **Strategy**           | Đổi thuật toán tại runtime                                   | Chọn payment gateway, chọn thuật toán sort, chọn chiến lược tính phí ship                     | Rất hay dùng: `PaymentStrategy`, `PricingStrategy` |
| 6   | **Template Method**    | Định nghĩa khung (template) → subclass chỉ override bước cần | Spring: `JdbcTemplate`, `RestTemplate`, `TransactionTemplate`                                     | Spring cung cấp sẵn rất nhiều |
| 7   | **Decorator**          | Thêm tính năng mới mà không sửa class gốc                    | Spring Security filter chain, InputStream (BufferedInputStream), `@Transactional` proxy        | Spring AOP + Proxy chính là Decorator |
| 8   | **Proxy**              | Kiểm soát truy cập vào object thật                           | Spring AOP (`@Transactional`, `@Cacheable`), Hibernate lazy loading, Mock object               | Spring dùng khắp nơi |
| 9   | **Adapter**            | Chuyển interface A → interface B                             | Chuyển từ cũ sang mới (legacy → new API), Spring `HandlerAdapter` trong MVC                     | Spring MVC có rất nhiều Adapter |
|10   | **Observer**           | 1 thay đổi → nhiều đối tượng tự động được thông báo          | `@EventListener`, Guava EventBus, WebSocket, Spring ApplicationEvent                           | Spring có sẵn `@EventListener` |
|11   | **Command**            | Đóng gói request thành object → có thể undo, queue, log     | `@Transactional` (command), Job queue, CQRS Command                                             | Spring Data + Transaction là Command |
|12   | **Chain of Responsibility** | Nhiều handler nối tiếp nhau xử lý request                | Spring Security filter chain, Servlet Filter, ExceptionHandler chain                            | Spring Security = ví dụ điển hình nhất |

### Top 6 pattern “phải biết + dùng hàng ngày” trong Spring Boot

| Pattern          | Spring Boot dùng ở đâu?                                          | Code ví dụ ngắn |
|------------------|------------------------------------------------------------------|-----------------|
| Singleton        | Mọi `@Service`, `@Repository`, `@Component`, `@Configuration`   | mặc định        |
| Factory          | `ApplicationContext.getBean()`, các Builder                      | `RestTemplate.builder().build()` |
| Builder          | `WebClient.builder()`, `MockMvcBuilders`, Lombok `@Builder`      | `@Builder`      |
| Strategy         | Chọn payment, chọn shipping calculator, chọn discount strategy  | `@Qualifier("momoPayment")` |
| Template Method  | `JdbcTemplate`, `RedisTemplate`, `JmsTemplate`                  | `jdbcTemplate.query(...)` |
| Decorator + Proxy| `@Transactional`, `@Cacheable`, `@Secured`                       | Spring AOP      |

### Ví dụ thực tế 100% dự án Việt Nam đang dùng

```java
// 1. Singleton + Factory (Spring lo hết)
@Service
public class PaymentService { ... }

// 2. Strategy + @Qualifier
interface PaymentGateway {
    void pay(BigDecimal amount);
}
@Service("momo") class MomoGateway implements PaymentGateway { ... }
@Service("vnpay") class VnpayGateway implements PaymentGateway { ... }

@Service
public class PaymentService {
    private final PaymentGateway gateway;   // Strategy

    public PaymentService(@Qualifier("momo") PaymentGateway gateway) {
        this.gateway = gateway;
    }
}

// 3. Builder (Lombok)
@Builder
public class CreateOrderRequest {
    private String customerName;
    private BigDecimal amount;
    // 20 field nữa...
}

// 4. Template Method
jdbcTemplate.update("INSERT INTO ...");

// 5. Observer / Event
publishEvent(new OrderCreatedEvent(order));
@EventListener
public void handle(OrderCreatedEvent event) { ... }
```

### Tóm tắt nhanh 

| Pattern       | 1 câu trả lời phỏng vấn chuẩn                                                                 |
|---------------|-----------------------------------------------------------------------------------------------|
| Singleton     | “Spring bean mặc định là singleton, chỉ có 1 instance trong container”                       |
| Factory       | “Spring ApplicationContext chính là 1 Factory khổng lồ”                                      |
| Builder       | “Dùng khi object có > 5–7 tham số, hoặc dùng Lombok @Builder”                                 |
| Strategy      | “Dùng để đổi thuật toán runtime, ví dụ chọn Momo hay VNPay”                                   |
| Template      | “Spring cung cấp sẵn JdbcTemplate, RestTemplate → chúng ta chỉ override bước cần”            |
| Decorator/Proxy| “@Transactional là Proxy, bọc thêm commit/rollback quanh method”                             |


## 5. SOLID là gì? – 5 nguyên tắc thiết kế lớp (OOP) “phải thuộc lòng”  
Dùng để viết code **sạch, dễ mở rộng, dễ bảo trì, ít bug** – phỏng vấn senior nào cũng hỏi!

| Chữ | Tên nguyên tắc                         | Ý nghĩa 1 câu siêu dễ nhớ                                      | Ví dụ thực tế (rất hay sai) → sửa theo SOLID |
|-----|----------------------------------------|----------------------------------------------------------------|-----------------------------------------------|
| **S**   | **Single Responsibility** (Trách nhiệm đơn nhất) | **1 class chỉ nên có 1 lý do để thay đổi**                     | Sai: `UserService` vừa lưu DB, vừa gửi mail, vừa sinh PDF → tách riêng `EmailService`, `PdfGenerator` |
| **O**   | **Open/Closed** (Mở cho mở rộng – Đóng cho sửa đổi) | **Thêm tính năng mới = không sửa code cũ**                     | Sai: `if (type == "momo") ... else if (type == "vnpay")` → dùng Strategy Pattern hoặc `@Qualifier` |
| **L**   | **Liskov Substitution** (Thay thế Liskov) | **Class con phải thay thế được 100% cho class cha mà không lỗi** | Sai: `Square extends Rectangle` nhưng override `setWidth()` làm hỏng logic → không nên kế thừa |
| **I**   | **Interface Segregation** (Phân tách interface) | **Không ép client implement method nó không dùng**            | Sai: interface `Worker` có cả `work()` và `eat()` → `Robot` implements `Worker` nhưng không ăn được → tách thành `Workable`, `Eatable` |
| **D**   | **Dependency Inversion** (Đảo ngược phụ thuộc) | **Module cấp cao không phụ thuộc module cấp thấp → cả hai phụ thuộc abstraction (interface)** | Sai: `OrderService` new `MySqlConnection()` → đúng: inject `DatabaseConnection` interface (Spring làm hộ) |

### Bảng ví dụ thực tế + code Spring Boot (dân đi làm dùng hàng ngày)

| Nguyên tắc | Code SAI (chết yểu)                                    | Code ĐÚNG (sống lâu) – Spring Boot chuẩn |
|------------|--------------------------------------------------------|-------------------------------------------|
| **S**      | ```java:disable-run
| **O**      | ```java if (paymentType.equals("MOMO")) { new Momo().pay(); } else if ...``` | Dùng Strategy + `@Qualifier("momo") PaymentGateway gateway` |
| **L**      | ```java class Square extends Rectangle { public void setWidth(int w) { width = height = w; } }``` → phá logic cha | Không dùng kế thừa, dùng composition thay vì inheritance |
| **I**      | ```java interface CrudRepo { void add(); void delete(); void eat(); } class Robot implements CrudRepo { void eat() {} }``` | Tách: `CrudRepo` và `Eatable` riêng |
| **D**      | ```java class OrderService { private MySqlConnection db = new MySqlConnection(); }``` | ```java @Service class OrderService { private final DatabaseConnection db; @Autowired public OrderService(DatabaseConnection db) { this.db = db; } }``` → Spring inject PostgreSql hay Mongo đều được |

### Câu trả lời phỏng vấn “SOLID là gì?”

> “SOLID là 5 nguyên tắc thiết kế lớp giúp code dễ bảo trì và mở rộng:  
> - **S** – mỗi class chỉ làm 1 việc  
> - **O** – thêm tính năng mới không sửa code cũ (dùng interface + strategy)  
> - **L** – class con phải thay thế được cha hoàn toàn  
> - **I** – không ép client implement method thừa  
> - **D** – phụ thuộc interface chứ không phụ thuộc class cụ thể (Spring DI làm hộ)”

### Cheat-sheet 1 dòng nhớ mãi mãi

| Chữ | Câu thần chú dân pro hay nói                              |
|-----|-----------------------------------------------------------|
| S   | “Một class một việc – đừng làm osin đa năng”              |
| O   | “Thêm tính năng mới = thêm class mới, không sửa cũ”       |
| L   | “Con thay bố được hoàn toàn, không được phá luật bố”      |
| I   | “Interface mỏng, đừng bắt Robot phải ăn cơm”              |
| D   | “Chỉ inject interface – Spring làm hộ rồi”               |


## 6. List, Set, Map khác nhau thế nào?
Dưới đây là bảng so sánh chi tiết sự khác nhau giữa **List**, **Set** và **Map** trong Java (vì đây là ngôn ngữ phổ biến nhất khi nói về 3 khái niệm này). 

| Tiêu chí                  | **List**                          | **Set**                              | **Map** (Dictionary/HashMap)          |
|---------------------------|-----------------------------------|--------------------------------------|---------------------------------------|
| **Thuộc Collection?**     | Có (java.util.List)               | Có (java.util.Set)                   | Không, thuộc java.util.Map            |
| **Lưu trữ phần tử**       | Lưu các phần tử riêng lẻ          | Lưu các phần tử riêng lẻ             | Lưu cặp key → value                   |
| **Trình tự (order)**      | Có thứ tự (theo vị trí chèn)      | Không thứ tự (trừ LinkedHashSet, SortedSet) | Không thứ tự (trừ LinkedHashMap, TreeMap) |
| **Cho phép trùng lặp?**   | Cho phép (có thể có nhiều phần tử giống nhau) | Không cho phép trùng (phần tử duy nhất) | Key không trùng, value có thể trùng   |
| **Index (chỉ số)**        | Có (truy cập bằng index 0, 1, 2…) | Không có index                       | Không có index, truy cập bằng key     |
| **Ví dụ triển khai phổ biến** | ArrayList, LinkedList, Vector    | HashSet, LinkedHashSet, TreeSet      | HashMap, LinkedHashMap, TreeMap, Hashtable |
| **Hiệu suất thêm/xóa/tìm** | Thêm cuối nhanh (ArrayList)<br>Thêm đầu/giữa chậm nếu phải dịch chuyển | Thêm/tìm/xóa rất nhanh O(1) với HashSet | Tìm/Thêm/Xóa theo key rất nhanh O(1) với HashMap |
| **Dùng khi nào?**         | Cần danh sách có thứ tự, cho phép trùng, truy cập bằng index | Cần tập hợp các giá trị duy nhất (loại bỏ trùng lặp) | Cần ánh xạ key → value (tìm kiếm theo khóa) |
| **Ví dụ thực tế**         | Danh sách sinh viên trong lớp, giỏ hàng (có thể mua 2 cái cùng loại) | Danh sách mã số sinh viên (không ai trùng), tập hợp các từ khóa unique | Từ điển (từ → nghĩa), thông tin người dùng (username → User object), cache |

### Tóm tắt ngắn gọn bằng 1 câu mỗi cái:
- **List**: là mảng động, có thứ tự, cho phép trùng, truy cập bằng chỉ số → giống như danh sách bình thường.
- **Set**: là tập hợp không cho phép phần tử trùng, không quan tâm thứ tự (trừ vài loại đặc biệt) → dùng để lưu các giá trị unique.
- **Map**: là bảng băm lưu cặp key-value, key phải duy nhất, dùng để tra cứu nhanh theo khóa → giống như từ điển.

### So sánh nhanh bằng code Java:

```java
List<String> list = new ArrayList<>();
list.add("A");
list.add("A");        // được phép → size = 2

Set<String> set = new HashSet<>();
set.add("A");
set.add("A");         // không thêm được lần 2 → size = 1

Map<String, Integer> map = new HashMap<>();
map.put("A", 100);
map.put("A", 200);    // key "A" bị ghi đè → chỉ còn 1 entry, value = 200
```

## 7. ArrayList vs LinkedList → khi nào dùng cái nào?
Dưới đây là bảng so sánh cực kỳ rõ ràng giữa **ArrayList** và **LinkedList** trong Java để bạn biết **khi nào nên dùng cái nào** (99% trường hợp bạn sẽ chọn đúng sau khi đọc xong).

| Tiêu chí                     | **ArrayList** (thắng tuyệt đối)                  | **LinkedList** (chỉ dùng khi thật cần)                     |
|------------------------------|----------------------------------------------------|-----------------------------------------------------------|
| **Cấu trúc bên trong**       | Mảng động (dynamic array)                          | Danh sách liên kết đôi (doubly linked list)               |
| **Truy cập ngẫu nhiên (get(i))** | Rất nhanh → **O(1)**                              | Chậm → **O(n)** (phải duyệt từ đầu hoặc cuối)             |
| **Thêm cuối (add(E))**       | Rất nhanh (amortized O(1))                         | Rất nhanh O(1)                                            |
| **Thêm đầu (add(0, E))**     | Rất chậm → **O(n)** (phải dịch hết mảng)           | Rất nhanh → **O(1)**                                      |
| **Thêm/xóa giữa danh sách**  | Rất chậm → **O(n)** (phải dịch mảng)               | Nhanh hơn nếu đã có node → **O(1)** (nhưng tìm node vẫn O(n)) |
| **Xóa phần tử**              | Chậm nếu xóa đầu/giữa → **O(n)**                   | Nhanh nếu đã có tham chiếu node → **O(1)**                |
| **Bộ nhớ**                   | Tiết kiệm hơn (chỉ lưu dữ liệu + kích thước)       | Tốn bộ nhớ hơn rất nhiều (mỗi node cần 2 con trỏ next/prev) |
| **Iterator fail-fast**       | Có (ném ConcurrentModificationException nhanh)    | Có                                                                |
| **Dùng làm Queue/Deque**     | Không tốt                                          | Rất tốt (LinkedList implements Deque)                    |
| **Tốc độ tổng thể thực tế**  | Nhanh hơn 3-10 lần trong hầu hết các trường hợp thực tế | Chỉ nhanh hơn khi thêm/xóa đầu rất nhiều lần             |

### Khi nào dùng ArrayList? (99% các trường hợp)
```java
// Dùng ArrayList trong các trường hợp sau:
- Đọc dữ liệu nhiều (get(i), for loop thông thường)
- Thêm cuối là chính (đọc file, nhận dữ liệu từ DB, API...)
- Duyệt bằng for thông thường hoặc for-each
- Danh sách không thay đổi kích thước quá thường xuyên ở đầu/giữa
- Muốn tiết kiệm RAM
Ví dụ thực tế: danh sách sản phẩm, danh sách bài viết, danh sách user từ DB, cache, v.v.
```

### Khi nào mới dùng LinkedList? (chỉ ~1% trường hợp)
```java
// Chỉ dùng LinkedList khi bạn rơi vào 1 trong các trường hợp sau:
1. Thêm/xóa ở đầu danh sách cực kỳ thường xuyên (hàng chục nghìn lần/giây)
2. Cần implement Queue hoặc Deque mà dùng thêm/xóa ở cả 2 đầu rất nhiều
   → Ví dụ: LRU Cache thủ công, thuật toán cần dequeue nhanh cả 2 đầu
3. Bạn cần chèn/xóa phần tử ở giữa danh sách cực kỳ nhiều và đã có tham chiếu đến node đó

LinkedList list = new LinkedList<>();
list.addFirst(...);   // O(1)
list.addLast(...);    // O(1)
list.removeFirst();   // O(1)
```

### Tóm tắt 1 câu để đời (nhớ mãi không quên):
> **"Mở miệng ra là dùng ArrayList, trừ khi bạn thêm/xóa ở đầu hàng triệu lần thì mới lôi LinkedList ra"**

### Thực tế benchmark (Java 17+)
```java
// Thêm 1 triệu phần tử vào cuối
ArrayList:  ~50-80ms
LinkedList: ~90-120ms (chậm hơn chút)

// get(500000) 1 triệu lần
ArrayList:  ~30-50ms
LinkedList: ~6-8 GIÂY (chậm hơn 200 lần!)

// Thêm đầu 100.000 lần
ArrayList:  ~3-5 giây
LinkedList: ~8-15ms (nhanh hơn hàng trăm lần)
```

**Kết luận cuối cùng của dân dev kinh nghiệm 10+ năm:**
- 95% lập trình viên không bao giờ cần dùng LinkedList.
- Nếu bạn đang phân vân → cứ dùng **ArrayList** là đúng.
- Chỉ chuyển sang LinkedList khi profiler chứng minh bạn đang bottleneck vì thêm/xóa đầu quá nhiều.

## 8. HashSet vs TreeSet?

Đây là bảng so sánh cực kỳ thực tế giữa **HashSet** và **TreeSet** trong Java – giúp bạn biết **khi nào dùng cái nào** chỉ trong 10 giây.

| Tiêu chí                    | **HashSet** (99% trường hợp dùng cái này)                  | **TreeSet** (chỉ dùng khi thật sự cần)                     |
|-----------------------------|-------------------------------------------------------------|------------------------------------------------------------|
| **Cấu trúc bên trong**      | Hashtable (bảng băm)                                        | Red-Black Tree (cây cân bằng)                              |
| **Thứ tự phần tử**          | Không có thứ tự gì cả (ngẫu nhiên)                          | Luôn luôn được sắp xếp (sorted) theo thứ tự tự nhiên hoặc Comparator |
| **Tốc độ thêm**             | Siêu nhanh → **O(1)**                                       | Chậm hơn → **O(log n)**                                    |
| **Tốc độ chứa (contains)**  | Siêu nhanh → **O(1)**                                       | Chậm hơn → **O(log n)**                                    |
| **Tốc độ xóa**              | Siêu nhanh → **O(1)**                                       | **O(log n)**                                               |
| **Cho phép null?**          | Có (cho phép 1 phần tử null)                                | Không cho phép null (ném NullPointerException)             |
| **Bộ nhớ**                  | Tiết kiệm hơn                                               | Tốn bộ nhớ hơn (mỗi node có left/right/parent + color)     |
| **Duy trì thứ tự chèn?**    | Không                                                       | Không (chỉ duy trì thứ tự sorted)                          |
| **Có thể lấy min/max nhanh?**| Không (phải duyệt hết)                                      | Rất nhanh: first(), last(), lower(), higher(), ceiling()... |
| **Duyệt theo thứ tự sorted**| Không thể (phải copy sang TreeSet hoặc sort lại)            | Có sẵn, duyệt tự động theo thứ tự                          |
| **Triển khai thêm**         | Không implements SortedSet hay NavigableSet                 | Implements SortedSet + NavigableSet → có nhiều method hay  |

### Khi nào dùng HashSet? (99.9% trường hợp)
```java
// Dùng HashSet khi bạn chỉ cần:
// - Loại bỏ trùng lặp
// - Kiểm tra contains(...) siêu nhanh
// - Không quan tâm thứ tự

Set<String> tags = new HashSet<>();           // tag cloud
Set<Long> seenUserIds = new HashSet<>();      // tránh xử lý trùng user
Set<String> blacklist = new HashSet<>();      // kiểm tra nhanh có bị block không
```

### Khi nào mới dùng TreeSet? (chỉ những trường hợp sau)
| Trường hợp cụ thể                                | Ví dụ thực tế                                  | Method hay dùng                  |
|--------------------------------------------------|------------------------------------------------|----------------------------------|
| Cần danh sách unique + luôn luôn sắp xếp         | Top 10 người dùng giàu nhất, danh sách từ vựng | treeSet.first(), last()          |
| Cần tìm phần tử lớn nhất/nhỏ nhất nhanh          | Game leaderboard (không trùng tên)             | first(), last()                  |
| Cần tìm "sàn" hoặc "trần" của một giá trị        | Tìm đơn hàng gần nhất nhỏ hơn 1000đ            | floor(), ceiling(), lower()      |
| Cần duyệt theo thứ tự tăng/giảm dần tự nhiên     | In ra tất cả các từ unique theo thứ tự alphabet| for(String s : treeSet)          |
| Cần subSet, headSet, tailSet                     | Lấy tất cả điểm từ 80 đến 100                  | subSet(80, true, 100, true)      |

### Tóm tắt 1 câu để đời:
> **"Chỉ cần unique → HashSet.  
> Cần unique + sorted hoặc min/max nhanh → mới dùng TreeSet."**

### Benchmark thực tế (1 triệu phần tử)
| Thao tác               | HashSet        | TreeSet         | Chênh lệch         |
|------------------------|----------------|-----------------|--------------------|
| add() 1 triệu phần tử  | ~180ms         | ~620ms          | chậm ~3.5 lần      |
| contains() 1 triệu lần | ~90ms          | ~380ms          | chậm ~4 lần        |
| Duyệt hết              | ~45ms          | ~75ms           | chậm chút          |

### Kết luận cuối cùng của dev senior:
- **99% dự án thực tế → dùng HashSet là đủ, nhanh hơn rất nhiều**
- Chỉ chuyển sang TreeSet khi bạn thực sự cần các tính năng sorted hoặc first()/last()/floor()/ceiling()
- Nếu cần vừa nhanh, vừa sorted → hãy dùng **HashMap + Stream.sorted().distinct()** khi cần, chứ đừng dùng TreeSet làm mặc định

## 9. HashMap vs TreeMap?

Đây là bảng so sánh **HashMap vs TreeMap** cực kỳ thực tế – đọc xong 15 giây là biết chính xác nên dùng cái nào trong mọi tình huống!

| Tiêu chí                     | **HashMap** (99% trường hợp dùng cái này)                     | **TreeMap** (chỉ dùng khi thật sự cần)                          |
|------------------------------|----------------------------------------------------------------|------------------------------------------------------------------|
| **Cấu trúc bên trong**       | Hashtable (mảng + danh sách liên kết / cây từ Java 8)          | Red-Black Tree (cây tự cân bằng)                                 |
| **Thứ tự key**               | Không có thứ tự gì cả (ngẫu nhiên)                             | Luôn luôn được sắp xếp theo key (tự nhiên hoặc Comparator)      |
| **Tốc độ get/put/remove**    | Siêu nhanh → **O(1)** trung bình                               | Chậm hơn → **O(log n)**                                          |
| **Cho phép null key?**       | Có (chỉ 1 null key)                                            | Không cho phép null key (ném NullPointerException)              |
| **Cho phép null value?**     | Có (nhiều null value được)                                     | Có                                                               |
| **Bộ nhớ**                   | Tiết kiệm                                                      | Tốn hơn ~2-3 lần (mỗi node có left/right/parent + color)        |
| **Duy trì thứ tự chèn?**     | Không                                                          | Không (chỉ duy trì thứ tự sorted theo key)                       |
| **Có thể lấy min/max key nhanh?** | Không (phải duyệt hết)                                    | Rất nhanh: firstKey(), lastKey(), pollFirstEntry()...            |
| **Lấy các key nhỏ hơn/lớn hơn X?** | Không có method sẵn                                       | Có: headMap(X), tailMap(X), subMap(from, to)                     |
| **Duyệt theo thứ tự key tăng dần** | Không (phải sort lại)                                      | Có sẵn, duyệt tự nhiên là đã sorted                              |
| **Triển khai thêm**          | Không implements SortedMap / NavigableMap                      | Implements SortedMap + NavigableMap → cực nhiều method hay       |

### Khi nào dùng HashMap? (99%+ dự án thực tế)
```java
// Dùng HashMap trong hầu hết mọi trường hợp:
Map<String, User> userCache = new HashMap<>();           // cache user
Map<Long, Order> orders = new HashMap<>();               // tra cứu order theo id
Map<String, String> config = new HashMap<>();            // cấu hình app
Map<String, Object> jsonObject = new HashMap<>();        // parse JSON
```

### Khi nào mới dùng TreeMap? (chỉ những trường hợp đặc biệt sau)

| Tình huống thực tế                                    | Ví dụ cụ thể                                   | Method hay dùng                          |
|-------------------------------------------------------|------------------------------------------------|------------------------------------------|
| Cần các key luôn luôn được sắp xếp                    | In ra báo cáo theo tên khách hàng A→Z          | for (String key : treeMap.keySet())      |
| Cần lấy key lớn nhất / nhỏ nhất nhanh                 | Người giàu nhất, điểm cao nhất                 | treeMap.lastKey(), treeMap.firstKey()    |
| Cần lấy tất cả key ≤ X hoặc ≥ X                       | Tìm tất cả đơn hàng trước ngày 2024-01-01      | treeMap.headMap(date), tailMap(date)     |
| Cần floorKey, ceilingKey, lowerKey, higherKey         | Tìm giá gần nhất ≤ 1000                        | floorKey(1000), ceilingKey(1000)         |
| Làm leaderboard có thứ hạng tự động                   | Top 100 người chơi theo điểm                   | treeMap.descendingMap()                  |
| Cần range query (từ key A đến key B)                  | Lấy tất cả user có username từ "a" đến "m"     | subMap("a", true, "n", false)            |

### Tóm tắt 1 câu để đời:
> **"Chỉ cần tra cứu nhanh theo key → HashMap.  
> Cần tra cứu nhanh + key luôn sorted hoặc cần min/max/floor/ceiling → mới dùng TreeMap."**

### Benchmark thực tế (Java 17+, 1 triệu phần tử)

| Thao tác                    | HashMap        | TreeMap         | Chênh lệch          |
|-----------------------------|----------------|-----------------|---------------------|
| put() 1 triệu phần tử       | ~220ms         | ~780ms          | chậm ~3.5 lần       |
| get() 1 triệu lần           | ~110ms         | ~520ms          | chậm ~5 lần         |
| Duyệt hết (keySet)          | ~60ms          | ~95ms           | chậm chút           |

### Bonus: Có thằng thứ 3 ngon hơn cả hai trong nhiều trường hợp
```java
// Từ Java 8 trở đi, nếu bạn cần thứ tự chèn → dùng LinkedHashMap
Map<String, String> map = new LinkedHashMap<>();   // vừa nhanh O(1), vừa giữ thứ tự chèn

// Nếu cần vừa nhanh, vừa sorted khi cần → dùng HashMap bình thường + Stream khi cần
map.entrySet().stream()
   .sorted(Map.Entry.comparingByKey())
   .forEach(...);
```

### Kết luận cuối cùng của dev 15+ năm kinh nghiệm:
- **99.9% trường hợp → dùng HashMap là đúng và nhanh nhất**
- TreeMap chỉ dùng khi bạn thực sự cần các tính năng SortedMap / NavigableMap
- Nếu cần giữ thứ tự chèn → dùng LinkedHashMap
- Đừng bao giờ dùng TreeMap làm map mặc định

## 10. Iterator là gì?

### Iterator là gì? 
**Iterator là “cái remote” để bạn duyệt từng phần tử trong một Collection (List, Set, Queue…) một cách an toàn và thống nhất.**

Nó giống như bạn cầm remote TV bấm nút “next” để chuyển kênh, chứ không cần biết bên trong TV hoạt động thế nào.

### Tại sao cần Iterator mà không dùng for bình thường?
| Trường hợp                              | Dùng for i++ hoặc for-each                  | Dùng Iterator                                   |
|-----------------------------------------|---------------------------------------------|-------------------------------------------------|
| List (ArrayList, LinkedList)            | Dùng được cả hai                            | Cũng được, nhưng ít dùng                        |
| Set (HashSet, TreeSet)                  | Không có index → không dùng for i++ được    | Bắt buộc phải dùng Iterator hoặc for-each       |
| Trong lúc duyệt mà muốn xóa phần tử     | for-each sẽ ném **ConcurrentModificationException** | Iterator cho phép xóa an toàn bằng `it.remove()` |
| Muốn duyệt từ cuối về đầu (ListIterator) | Phải viết tay                               | ListIterator có previous() sẵn                  |

### 3 method quan trọng nhất của Iterator
```java
Iterator<String> it = list.iterator();

it.hasNext()  // còn phần tử để duyệt không? → true/false
it.next()     // lấy phần tử kế tiếp (và di chuyển con trỏ)
it.remove()   // xóa phần tử vừa next() một cách an toàn
```

### Ví dụ thực tế – 99% dev dùng thế này
```java
// 1. Duyệt bình thường
Iterator<String> it = set.iterator();
while (it.hasNext()) {
    String s = it.next();
    System.out.println(s);
}

// 2. Xóa trong khi duyệt (rất hay gặp!)
Iterator<User> it = users.iterator();
while (it.hasNext()) {
    User u = it.next();
    if (u.getAge() < 18) {
        it.remove();        // an toàn, không lỗi
    }
}

// Không được làm thế này (sai, ném lỗi):
for (User u : users) {
    if (u.getAge() < 18) {
        users.remove(u);    // ConcurrentModificationException!
    }
}
```

### Có mấy loại Iterator?
| Loại                | Dùng cho           | Method đặc biệt                          |
|---------------------|--------------------|------------------------------------------|
| **Iterator**        | Tất cả Collection  | hasNext(), next(), remove()              |
| **ListIterator**    | Chỉ List           | + previous(), hasPrevious(), add(), set()|
| **Spliterator**     | Java 8+ (parallel) | dùng cho Stream.parallel(), thử chia nhỏ |

### Tóm tắt 1 câu để đời:
> **“Dùng for-each khi chỉ đọc.  
> Dùng Iterator khi cần xóa (hoặc sửa) phần tử trong lúc duyệt.”**

### Mẹo nhớ nhanh
- `for-each` → chỉ để **xem**
- `Iterator` → để **xóa an toàn**
- `ListIterator` → để đi **tới và lùi** (chỉ List mới có)

## 11. Fail-fast vs Fail-safe iterator.


| Đặc điểm               | **Fail-fast Iterator**                           | **Fail-safe Iterator**                              |
|------------------------|--------------------------------------------------|-----------------------------------------------------|
| Ném lỗi khi modify?    | Có → ném **ConcurrentModificationException** ngay lập tức | Không ném lỗi, tiếp tục chạy bình thường            |
| Collection nào dùng?   | ArrayList, HashMap, HashSet, … (hầu hết Collection thông thường) | CopyOnWriteArrayList, ConcurrentHashMap, CopyOnWriteArraySet |
| Cách hoạt động         | Dùng **modCount** (số lần cấu trúc bị thay đổi) để kiểm tra | Làm việc trên **bản sao (clone)** của dữ liệu gốc   |
| An toàn đa luồng?      | Không an toàn                                    | An toàn đa luồng (thread-safe)                      |
| Hiệu suất              | Rất nhanh                                        | Chậm hơn (vì copy mảng mỗi lần thay đổi hoặc iterator tạo) |


> “Fail-fast iterator là iterator của các Collection thông thường như ArrayList, HashMap, HashSet. Nó kiểm tra biến modCount – mỗi lần Collection bị thay đổi cấu trúc (add, remove, clear), modCount tăng lên. Nếu trong lúc duyệt mà modCount thay đổi → ném ngay ConcurrentModificationException.  
> Ngược lại, Fail-safe iterator là của các class concurrent như CopyOnWriteArrayList và ConcurrentHashMap. Chúng hoạt động trên một bản sao (snapshot) của dữ liệu tại thời điểm tạo iterator, nên dù có thread khác thêm/xóa thì iterator vẫn duyệt bình thường, không ném lỗi. Đổi lại là tốn bộ nhớ và chậm hơn khi ghi.”

### Ví dụ thực tế (phải nhớ để đưa ra)

```java
// Fail-fast → nổ ngay
List<String> list = new ArrayList<>();
list.add("A"); list.add("B"); list.add("C");

for (String s : list) {           // hoặc Iterator
    if ("B".equals(s)) {
        list.remove(s);           // ConcurrentModificationException!
    }
}

// Fail-safe → chạy ngon lành
List<String> safeList = new CopyOnWriteArrayList<>();
safeList.add("A"); safeList.add("B"); safeList.add("C");

for (String s : safeList) {
    if ("B".equals(s)) {
        safeList.remove(s);       // OK, không lỗi, nhưng "B" vẫn được in vì iterator dùng bản sao cũ
    }
}
```

### Câu hỏi interviewer 99% sẽ hỏi tiếp + trả lời chuẩn

1. **“ConcurrentHashMap iterator fail-fast hay fail-safe?”**  
   → **Fail-safe** (weakly consistent). Có thể thấy một số thay đổi của thread khác, nhưng không bao giờ ném ConcurrentModificationException.

2. **“Tại sao CopyOnWriteArrayList lại chậm khi thêm phần tử?”**  
   → Vì mỗi lần add/remove đều phải **copy toàn bộ mảng** → O(n). Nên chỉ dùng khi **đọc cực nhiều, ghi cực ít** (ví dụ: danh sách listener, blacklist ít thay đổi).

3. **“Khi nào nên dùng fail-safe?”**  
   → Khi cần duyệt collection trong môi trường đa luồng mà không muốn lock toàn bộ, và chấp nhận dữ liệu có thể hơi cũ (event listeners, configuration list, immutable cache key list…).

### Mẹo ghi điểm 10/10
Kết thúc bằng 1 câu:
> “Tóm lại: Fail-fast = nhanh, phát hiện lỗi sớm, dùng trong single-thread hoặc khi đã đồng bộ bên ngoài. Fail-safe = thread-safe, không ném lỗi, dùng cho đọc nhiều – ghi ít trong môi trường đa luồng.”

## 12. String immutable

**Trả lời trong 15 giây**  
“String là immutable nghĩa là khi tạo ra thì không thể thay đổi nội dung. Mọi method như concat(), replace() đều trả về String mới. Điều này giúp String an toàn đa luồng, tiết kiệm bộ nhớ nhờ String pool, và có thể dùng làm key trong HashMap.”

**Trả lời đầy đủ **  
> “String được thiết kế immutable vì 3 lý do chính:  
> 1. Thread-safe: nhiều thread cùng dùng 1 String mà không sợ bị thay đổi.  
> 2. Tiết kiệm bộ nhớ nhờ String Pool: các String giống nhau chỉ lưu 1 lần trong pool (ví dụ: "hello" ở mọi nơi đều trỏ cùng 1 object).  
> 3. Bảo mật & hiệu suất: dùng làm key trong HashMap an toàn vì hashCode không đổi.  
> Khi gọi s = s.concat(" world"), Java không sửa String cũ mà tạo String mới → String cũ vẫn giữ nguyên.  
> Nhược điểm: nếu nối chuỗi nhiều lần trong vòng lặp → sinh nhiều object tạm → chậm và tốn RAM → nên dùng StringBuilder.”

**Ví dụ thực tế**  
```java
String a = "hello";
String b = "hello";
System.out.println(a == b); // true → cùng 1 object nhờ String pool

String c = a.concat(" world");
System.out.println(a); // vẫn là "hello" → không đổi
```

**Câu hỏi interviewer hay hỏi tiếp + trả lời chuẩn**  
- “Nối chuỗi nhiều lần thì làm sao?” → Dùng StringBuilder hoặc String.join().  
- “String trong pool lưu ở đâu?” → Heap, khu vực riêng gọi là String Pool (Java 7 trở đi).  
- “Làm sao đưa String vào pool?” → Dùng intern() → ví dụ: str.intern().

**Mẹo ghi điểm 10/10**  
Kết thúc bằng câu thực tế:  
“Trong dự án mình, mình luôn dùng String làm key cache, token, config key vì immutable. Còn log, build message thì dùng StringBuilder để tránh tạo rác.”

### Tổng kết nhanh để bạn nhớ mãi
- ConcurrentHashMap → dùng khi cần Map thread-safe + hiệu suất cao (luôn chọn nó!).  
- String immutable → an toàn, tiết kiệm, dùng làm key → nhưng nối nhiều thì dùng StringBuilder.

## 13. Type erasure là gì? Ảnh hưởng gì?
### Type Erasure là gì? (Giải thích cực dễ hiểu)

**Type Erasure** (Xóa kiểu generic) là cách mà **JVM (máy ảo Java)** xử lý **generic** (`<T>`, `<E>`, `List<String>`, `Map<K,V>`, …) khi **biên dịch và chạy**.

**Câu chuyện đơn giản như thế này:**

- Khi bạn **viết code**: `List<String> list = new ArrayList<>();` → bạn thấy rõ là danh sách chỉ chứa String.
- Khi **biên dịch** (javac): Java vẫn giữ generic để **kiểm tra type-safety** (bắt lỗi nếu bạn add int vào List<String>).
- Khi **chạy trên JVM** (runtime): Java **xóa hết mọi thông tin generic** → tất cả `List<String>`, `List<Integer>`, `List<Cat>` đều trở thành **chỉ là `List` (raw type)** mà thôi!

→ Đây chính là **Type Erasure**.

### Minh họa trực quan

```java
List<String> strings = new ArrayList<>();
List<Integer> numbers = new ArrayList<>();
List<Cat> cats = new ArrayList<>();

System.out.println(strings.getClass() == numbers.getClass()); // true
System.out.println(strings.getClass() == cats.getClass());    // true
System.out.println(strings.getClass().getName());             // java.util.ArrayList
```

→ Dù bạn viết `<String>`, `<Integer>`, hay `<Cat>`, thì **trên JVM chúng đều là cùng một class: `ArrayList`**.

### Type Erasure làm gì khi biên dịch?

| Trước biên dịch                          | Sau khi Type Erasure (bytecode)                     |
|-------------------------------------------|-----------------------------------------------------|
| `List<String> list = new ArrayList<>();`  | `List list = new ArrayList();`                      |
| `list.add("hello");`                      | `list.add((Object)"hello");` → ép kiểu ngầm         |
| `String s = list.get(0);`                 | `String s = (String) list.get(0);` → cần cast       |
| `public void print(List<String> list)`    | `public void print(List list)` (signature bị xóa)   |

### Ảnh hưởng thực tế của Type Erasure (rất quan trọng)

| Hậu quả                                           | Ví dụ cụ thể                                                                                 | Có nghiêm trọng không? |
|---------------------------------------------------|-----------------------------------------------------------------------------------------------|-----------------------|
| 1. Không thể kiểm tra generic ở runtime           | ```java
| 2. Không tạo được generic array                  | ```java<br>List<String>[] arrays = new List<String>[10]; // LỖI biên dịch<br>```              | Phải dùng wildcard    |
| 3. Một số reflection bị hạn chế                   | `method.getGenericParameterTypes()` vẫn lấy được (vì giữ trong metadata), nhưng instance thì mất | Trung bình            |
| 4. Dễ bị lỗi khi dùng raw type + cast            | ```java<br>List list = new ArrayList();<br>list.add(123);<br>List<String> bad = (List<String>) list; // Không báo lỗi, runtime ClassCastException khi get<br>``` | Dễ gây bug khó tìm    |
| 5. Không thể overload phương thức chỉ khác generic| ```java<br>void process(List<String> list) { }<br>void process(List<Integer> list) { } // LỖI: trùng signature sau erasure<br>``` | Bắt buộc phải đổi tên |

### Những thứ "may mắn" KHÔNG bị xóa (vẫn dùng được ở runtime)

| Giữ lại ở runtime                             | Cách dùng thực tế                                     |
|-----------------------------------------------|-------------------------------------------------------|
| Generic trong **signature của method/class** (dưới dạng metadata) | Reflection: `method.getGenericParameterTypes()`       |
| Generic trong **exception throws**            | `catch (MyException<String> e)` → vẫn hoạt động       |
| `Class<T>` (ParameterizedType)               | Dùng thư viện như Jackson, Gson, Spring               |

### Cách "lách luật" Type Erasure (khi thật sự cần)

```java
// Cách 1: Truyền Class<T> vào (phổ biến nhất)
public <T> T fromJson(String json, Class<T> clazz) {
    return gson.fromJson(json, clazz);
}

// Cách 2: Dùng abstract class + anonymous class (Jackson, Retrofit dùng cách này)
JsonAdapter<List<String>> adapter = new JsonAdapter<List<String>>() {}.getType();
// → lấy được TypeToken ở runtime
```

### Tóm tắt siêu ngắn – nhớ mãi không quên

| Câu hỏi                          | Trả lời                                                                 |
|----------------------------------|-------------------------------------------------------------------------|
| Type Erasure là gì?              | JVM xóa hết thông tin generic (`<T>`) khi chạy → chỉ còn raw type      |
| Tại sao phải xóa?                | Vì Java phải tương thích ngược với code cũ trước Java 5 (2004)          |
| Mất gì ở runtime?                | Mất hết `<T>` → `List<String>` và `List<Integer>` là cùng một class     |
| Có kiểm tra `instanceof List<String>` được không? | Không → lỗi biên dịch                                                   |
| Có tạo `new T()` hoặc `T[]` được không? | Không được                                                              |
| Làm sao biết kiểu generic ở runtime? | Phải truyền `Class<T>` hoặc dùng trick reflection (TypeToken)           |

**Kết luận cuối cùng:**

> **Type Erasure là cái giá Java phải trả để giữ backward compatibility từ năm 2004.**  
> Nó gây phiền phức thật, nhưng nhờ có các pattern (Class<T>, TypeToken, reflection) nên hầu hết thư viện lớn (Spring, Hibernate, Gson, Jackson, Retrofit…) vẫn xử lý generic ngon lành.

Bạn chỉ cần nhớ 1 câu:  
**"Ở compile-time: generic có, an toàn tuyệt đối. Ở runtime: generic mất sạch!"**

## 14. Wildcard: ?, ? extends, ? super khác gì nhau?
### Wildcard trong Java Generics – Giải thích thật đơn giản, dễ hiểu nhất

Có 3 loại wildcard chính:

1. `?` thôi  
2. `? extends …`  
3. `? super …`

Mình sẽ giải thích từng loại bằng cách trả lời 2 câu hỏi quan trọng nhất mà compiler luôn hỏi khi bạn dùng List:

- Mình có được **lấy phần tử ra** không? Nếu được thì lấy ra dưới dạng kiểu gì?  
- Mình có được **thêm phần tử vào** không? Nếu được thì thêm kiểu gì?

| Wildcard                    | Lấy ra (get) được không? → kiểu gì?          | Thêm vào (add) được không? → kiểu gì?                  | Ví dụ dễ hình dung nhất                                      |
|-----------------------------|------------------------------------------------|---------------------------------------------------------|-------------------------------------------------------------|
| `List<?>`                   | Được, nhưng chỉ coi là **Object**            | Không được (chỉ được add null)                          | “Tôi chỉ biết đây là 1 cái List gì đó, tôi chỉ dám đọc thôi” |
| `List<? extends Animal>`    | Được, an toàn coi là **Animal**              | Không được (chỉ null)                                   | “Tôi biết chắc bên trong toàn là Animal hoặc con của nó (Dog, Cat…), nên lấy ra tôi dám ép về Animal. Nhưng thêm vào thì chịu, lỡ nó là List<Cat> thì thêm Dog vào là chết!” |
| `List<? super Dog>`         | Được, nhưng chỉ coi là **Object**            | Được thêm **Dog** và **con của Dog**                    | “Tôi biết cái List này có thể chứa được Dog (có thể là List<Dog>, List<Animal>, hoặc thậm chí List<Object>). Nên tôi dám thêm Dog vào. Còn lấy ra thì tôi không dám hứa là Dog, chỉ biết chắc là Object thôi” |

### Ví dụ thực tế cực dễ nhớ

```java
List<Dog> dogs       = new ArrayList<>();
List<Animal> animals = new ArrayList<>();
List<Object> objs    = new ArrayList<>();
List<Cat> cats       = new ArrayList<>();
```

#### 1. `? extends Animal` → chỉ đọc được

```java
void print(List<? extends Animal> list) {
    for (Animal a : list) {          // OK – lấy ra kiểu Animal
        System.out.println(a);
    }
    // list.add(new Dog());          // SAI! Compiler không cho
    // list.add(new Animal());      // SAI!
    // list.add(null);               // OK (ngoại lệ duy nhất)
}

print(dogs);      // OK
print(cats);      // OK
print(animals);   // OK
// print(objs);   // SAI – Object không phải con của Animal
```

#### 2. `? super Dog` → chỉ thêm được Dog

```java
void addMoreDogs(List<? super Dog> list) {
    list.add(new Dog("Laika"));     // OK
    list.add(new Puppy());         // OK (Puppy extends Dog)
    // list.add(new Animal());     // SAI
    // list.add(new Cat());        // SAI

    Object o = list.get(0);         // chỉ dám lấy ra Object thôi
}

addMoreDogs(dogs);      // OK
addMoreDogs(animals);   // OK
addMoreDogs(objs);      // OK
// addMoreDogs(cats);   // SAI – List<Cat> không chứa được Dog
```

#### 3. `?` đơn thuần → chỉ đọc, không thêm gì

```java
void count(List<?> list) {
    System.out.println(list.size());   // OK
    // list.add("anything");           // SAI hoàn toàn
    list.add(null);                    // OK – ngoại lệ duy nhất
}
```

### Quy tắc siêu ngắn để nhớ mãi mãi

| Muốn làm gì?                  | Dùng cái nào?            | Lý do ngắn gọn                                  |
|-------------------------------|--------------------------|-------------------------------------------------|
| Chỉ đọc, lấy ra kiểu T        | `? extends T`            | Compiler biết chắc là T hoặc con của T          |
| Chỉ thêm, ghi vào kiểu T      | `? super T`              | Compiler biết chắc List này chứa được T         |
| Chỉ đọc chung chung, không care kiểu | `?`                | Không biết gì hết, chỉ dám đọc kiểu Object     |
| Vừa đọc vừa ghi bình thường   | Không dùng wildcard → dùng `<T>` trực tiếp |                                                 |

### Câu “thần chú” nổi tiếng nhất (PECS)

**P**roducer **E**xtends  
**C**onsumer **S**uper

- Tham số là nguồn dữ liệu (chỉ đọc ra) → `? extends`
- Tham số là nơi nhận dữ liệu (chỉ ghi vào) → `? super`

Ví dụ kinh điển trong JDK:

```java
public static <T> void copy(
    List<? super T> dest,    // nơi nhận → super
    List<? extends T> src    // nguồn dữ liệu → extends
) {
    for (T t : src) {
        dest.add(t);
    }
}
```

### Tóm lại chỉ cần nhớ 3 dòng này là đủ dùng cả đời

1. `List<? extends Animal>` → lấy ra Animal OK, thêm vào thì chết.
2. `List<? super Dog>`       → thêm Dog OK, lấy ra chỉ dám coi là Object.
3. `List<?>`                 → chỉ đọc thôi, không thêm gì được.

## 15. Tại sao ArrayList không thread-safe?

### Tại sao ArrayList không thread-safe?  
Giải thích siêu dễ hiểu, không lý thuyết suông

**Câu trả lời ngắn nhất:**  
Vì **ArrayList được thiết kế để nhanh và nhẹ**, nên nó **không thêm bất kỳ khóa (lock) nào** khi đọc/ghi → nhiều thread cùng chạy thì **dễ hỏng dữ liệu**.

### Điều gì thực sự xảy ra khi 2 thread cùng thao tác ArrayList?

Hãy nhìn vào 2 phương thức nguy hiểm nhất: `add()` và `remove()`

```java
// Bên trong ArrayList.add(E element) – rút gọn
public boolean add(E e) {
    modCount++;                          // 1. tăng số lần sửa đổi
    ensureCapacityInternal(size + 1);    // 2. kiểm tra và mở rộng mảng nếu cần
    elementData[size++] = e;             // 3. gán giá trị vào vị trí mới
    return true;
}
```

Giả sử 2 thread cùng gọi `list.add("X")` và `list.add("Y")` cùng lúc → có thể xảy ra thứ tự như này:

| Thời điểm | Thread 1                  | Thread 2                  | Kết quả cuối cùng?                  |
|-----------|---------------------------|---------------------------|-------------------------------------|
| 1         | modCount++ → 100          |                           |                                     |
| 2         |                           | modCount++ → 101          |                                     |
| 3         | size vẫn là 5             | size vẫn là 5             |                                     |
| 4         |                           | elementData[5] = "Y"      |                                     |
| 5         | elementData[5] = "X"      |                           | → "Y" bị ghi đè, mất luôn!          |
| 6         | size++ → 6                |                           |                                     |
| 7         |                           | size++ → 6                |                                     |
|           | → List chỉ có 6 phần tử thay vì 7, và mất 1 giá trị |

Tệ hơn nữa: khi mở rộng mảng (`ensureCapacityInternal`) cũng có thể bị 2 thread cùng làm → tạo ra mảng mới 2 lần → một trong hai bị bỏ → dữ liệu cũ mất sạch!

### Các lỗi thực tế bạn sẽ gặp khi dùng ArrayList trong đa luồng

| Lỗi                               | Mô tả                                                                 | Có thể xảy ra khi nào?                           |
|-----------------------------------|-----------------------------------------------------------------------|--------------------------------------------------|
| Mất dữ liệu (lost update)         | Như ví dụ trên – một giá trị bị ghi đè                         | 2+ thread cùng add()                             |
| ArrayIndexOutOfBoundsException    | size và mảng không đồng bộ                                            | add() + remove() đồng thời                       |
| Infinite loop trong Iterator      | modCount bị thay đổi trong khi đang duyệt → fail-fast                 | 1 thread duyệt, 1 thread sửa                     |
| Dữ liệu bị hỏng, sai thứ tự       | Nhiều thread cùng sửa elementData                                     | add(), remove(), set() đồng thời                 |

### So sánh với các lựa chọn thread-safe

| Class                              | Thread-safe? | Cách hoạt động                                   | Hiệu suất                  | Nên dùng khi nào?                              |
|------------------------------------|--------------|--------------------------------------------------|----------------------------|------------------------------------------------|
| **ArrayList**                      | Không        | Không lock gì cả                                 | Rất nhanh                  | Chỉ 1 thread hoặc đọc nhiều – ghi ít           |
| **Vector**                         | Có           | Mọi method đều `synchronized`                    | Chậm (lock từng method)    | Code cũ, ít dùng hiện nay                      |
| **Collections.synchronizedList()** | Có           | Bọc 1 mutex chung cho tất cả method             | Trung bình                 | Cần đơn giản, không yêu cầu hiệu suất cao      |
| **CopyOnWriteArrayList**           | Có           | Ghi = tạo bản sao mới → cực an toàn khi đọc nhiều| Ghi rất chậm, đọc siêu nhanh| Đọc cực nhiều, ghi rất ít (ví dụ: danh sách config, blacklist…) |

### Khi nào thì ArrayList vẫn an toàn trong đa luồng?

Chỉ khi rơi vào 1 trong các trường hợp sau:

1. Chỉ có **một thread** ghi, các thread khác chỉ đọc.
2. List nằm trong một đối tượng **chỉ được dùng trong 1 thread** (ví dụ: biến local, request scope…).
3. Bạn **tự khóa bên ngoài** khi dùng:

```java
private final List<String> list = new ArrayList<>();
private final Object lock = new Object();

public void addSafely(String s) {
    synchronized(lock) {      // tự khóa bên ngoài
        list.add(s);
    }
}

public void readSafely() {
    synchronized(lock) {
        list.forEach(System.out::println);
    }
}
```

### Tóm lại 

1. **ArrayList không thread-safe** vì nó không có bất kỳ `synchronized` hay lock nào bên trong.
2. Nhiều thread cùng `add()`, `remove()` → dễ **mất dữ liệu**, **ném exception**, hoặc **Iterator fail-fast**.
3. Muốn an toàn thì:
   - Dùng `CopyOnWriteArrayList` nếu đọc nhiều – ghi ít
   - Dùng `Collections.synchronizedList()` nếu đơn giản
   - Hoặc **tự khóa bên ngoài** (khuyên dùng nhất vì kiểm soát được)


## 16. Comparable vs Comparator?
### Comparable vs Comparator – So sánh siêu dễ hiểu 

| Tiêu chí                  | **Comparable**                                   | **Comparator**                                      |
|---------------------------|--------------------------------------------------|-----------------------------------------------------|
| **Gói nằm ở đâu?**        | `java.lang.Comparable`                           | `java.util.Comparator`                              |
| **Là interface gì?**     | Có 1 method: `int compareTo(T o)`                | Có 1 method chính: `int compare(T o1, T o2)`        |
| **Ai triển khai?**        | **Chính class đó tự triển khai**                 | **Class bên ngoài** triển khai (có thể nhiều cách)  |
| **Sắp xếp ở đâu?**        | Tự nhiên (natural order)                         | Tùy chỉnh (custom order)                            |
| **Dùng như thế nào?**     | `Collections.sort(list)`  <br>hoặc `list.sort(null)` | `Collections.sort(list, comparator)`  <br>hoặc `list.sort(comparator)` |
| **Có thể có nhiều cách sắp xếp không?** | Không – chỉ 1 cách (natural)            | Có – tạo bao nhiêu Comparator cũng được             |
| **Có thay đổi được class gốc không?** | Phải sửa class gốc → xâm lấn            | Không cần sửa class gốc → sạch sẽ                   |
| **Ví dụ thực tế**         | `String`, `Integer`, `LocalDate`, `BigDecimal`… đã implement sẵn | Sắp xếp List<User> theo tên, tuổi, lương, ngày vào công ty… theo ý mình |

### Bảng ví dụ thực tế cực dễ hình dung

Giả sử có class:

```java
class Person {
    String name;
    int age;
    // getter, constructor...
}
```

| Cách dùng                  | Code mẫu                                                                                 | Kết quả sắp xếp                          |
|----------------------------|------------------------------------------------------------------------------------------|------------------------------------------|
| **Dùng Comparable** (natural order) | ```java:disable-run
| **Dùng Comparator** (tùy chỉnh) | ```java<br>// Cách 1: anonymous class<br>list.sort(new Comparator<Person>() {<br>    public int compare(Person p1, Person p2) {<br>        return p1.getName().compareTo(p2.getName());<br>    }<br>});<br><br>// Cách 2: Lambda (Java 8+) – đẹp nhất<br>list.sort(Comparator.comparing(Person::getName));                          // theo tên<br>list.sort(Comparator.comparingInt(Person::getAge));                        // theo tuổi<br>list.sort(Comparator.comparing(Person::getName).thenComparing(Person::getAge)); // tên → tuổi<br>``` | Có thể sắp xếp theo bất kỳ tiêu chí nào, bất kỳ lúc nào |

### Khi nào dùng cái nào? (Quy tắc vàng)

| Trường hợp                                      | Dùng cái nào?      | Lý do                                                                 |
|-------------------------------------------------|--------------------|-----------------------------------------------------------------------|
| Class do bạn tự viết, muốn có thứ tự mặc định  | **Comparable**     | Tự nhiên, dùng `sort()` không cần truyền gì                           |
| Class của người khác (String, Integer, LocalDate…) | **Comparable** (đã có sẵn) | Không cần làm gì, cứ sort là xong                                     |
| Cần nhiều cách sắp xếp khác nhau                | **Comparator**    | Không muốn sửa class gốc, hoặc cần sắp xếp linh hoạt                  |
| Sắp xếp tạm thời, chỉ 1 lần                     | **Comparator**    | Dùng lambda ngay tại chỗ, code cực ngắn và sạch                       |
| Dùng trong Stream                               | **Comparator**    | `.sorted(Comparator.comparing(...))`                                 |
| Sắp xếp theo nhiều tiêu chí (tên → tuổi → lương) | **Comparator**    | `thenComparing()` cực mạnh                                            |

### Tóm tắt 1 bảng “cheat sheet” để dán trước mặt

| Câu hỏi                          | Comparable                            | Comparator                              |
|----------------------------------|---------------------------------------|-----------------------------------------|
| Nằm ở package nào?               | java.lang                             | java.util                               |
| Method chính?                    | compareTo(T o)                        | compare(T o1, T o2)                      |
| Ai implement?                    | Chính class đó                        | Class bên ngoài hoặc lambda             |
| Sửa class gốc không?             | Có                                    | Không                                   |
| Có bao nhiêu cách sắp xếp?       | Chỉ 1 (natural)                       | Không giới hạn                          |
| Dùng khi nào?                    | Thứ tự mặc định                       | Linh hoạt, nhiều cách, không muốn sửa class gốc |
| Cú pháp ngắn gọn Java 8+         | Không cần (list.sort(null))           | `Comparator.comparing(...)`             |

### Nhớ 2 câu thần chú là đủ dùng cả đời

1. **Comparable** = “Tôi tự biết sắp xếp theo cách mặc định của tôi”  
2. **Comparator** = “Người khác quyết định sắp xếp tôi theo cách nào cũng được”

Dùng đúng 2 câu này → bạn sẽ không bao giờ nhầm lẫn giữa Comparable và Comparator nữa!
```

## 17.OOP

# OOP trong Java – Tổng hợp siêu dễ hiểu (cập nhật 2025)

Dưới đây là toàn bộ kiến thức OOP (Object-Oriented Programming) trong Java được trình bày theo kiểu **phỏng vấn + thực tế dự án** – từ junior đến senior đều dùng.

### 4 Trụ cột chính của OOP (bắt buộc phải nhớ)

| Trụ cột                | Tên tiếng Anh             | Ý nghĩa thực tế trong Java                                                                                   | Từ khóa trong Java             | Ví dụ thực tế (Spring Boot) |
|------------------------|---------------------------|---------------------------------------------------------------------------------------------------------------|--------------------------------|-----------------------------|
| 1. Tính đóng gói       | Encapsulation             | Ẩn dữ liệu bên trong, chỉ cho truy cập qua getter/setter                                                     | `private`, `protected`, getter/setter, record (Java 14+) | `private BigDecimal balance;` + `getBalance()` |
| 2. Tính kế thừa        | Inheritance               | Class con tái sử dụng code của class cha                                                                      | `extends`                      | `class SavingsAccount extends Account` |
| 3. Tính đa hình        | Polymorphism              | Cùng một phương thức nhưng hành vi khác nhau tùy đối tượng                                                    | Overriding + Overloading       | `paymentService.pay(order)` → có thể là Momo, Visa, Banking… |
| 4. Tính trừu tượng     | Abstraction               | Chỉ hiện những gì cần thiết, ẩn chi tiết triển khai                                                           | `abstract class`, `interface`  | `interface PaymentGateway` → Momo, VNPay implement khác nhau |

### Các khái niệm quan trọng khác (thường bị hỏi phỏng vấn)

| Khái niệm                     | Giải thích ngắn + ví dụ thực tế                                                                                     | Từ khóa / ghi chú |
|-------------------------------|----------------------------------------------------------------------------------------------------------------------|-------------------|
| Class vs Object               | Class = bản thiết kế, Object = cái được tạo ra từ bản thiết kế                                                      | `Account acc = new Account();` |
| Constructor                   | Hàm chạy khi tạo object                                                                                             | `public Account(...) {}` |
| `this`                        | Trỏ đến chính instance hiện tại                                                                                     | `this.balance = balance;` |
| `static`                      | Thuộc về class, không cần tạo object                                                                                | `static int count;` |
| `final`                       | - Với biến: không thay đổi giá trị<br>- Với method: không override<br>- Với class: không được kế thừa            | `final double PI = 3.14;` |
| `super`                       | Gọi constructor/method của class cha                                                                               | `super(name);` |
| Interface                     | Hợp đồng 100% abstract (trước Java 8), từ Java 8 có `default`, `static` method                                      | `interface Payable` |
| Abstract class                | Có thể có method abstract + method có thân, không tạo được object trực tiếp                                         | `abstract class Animal` |
| Overloading                   | Cùng tên method, khác tham số (compile-time polymorphism)                                                          | `withdraw(amount)` và `withdraw(amount, fee)` |
| Overriding                    | Class con ghi đè method của class cha (runtime polymorphism)                                                        | `@Override public void pay()` |
| `@Override`                   | Annotation bắt buộc khi override → giúp phát hiện lỗi sớm                                                           | Luôn luôn dùng! |
| `instanceof`                  | Kiểm tra một object thuộc class/interface nào                                                                      | `if (acc instanceof SavingsAccount)` |
| Upcasting / Downcasting       | Up: an toàn, Down: cần ép kiểu và kiểm tra                                                                         | `(SavingsAccount) account` |

### Bảng ví dụ thực tế trong dự án ngân hàng (rất hay gặp)

```java
// 1. Encapsulation
@Entity
public class Account {
    @Id private Long id;
    private String accountNumber;
    private BigDecimal balance;           // private → đóng gói

    public BigDecimal getBalance() {      // chỉ đọc được
        return balance;
    }
    // không có setBalance() → bất biến từ bên ngoài
}

// 2. Inheritance + Polymorphism
abstract class Account {                 // Abstraction
    abstract void applyInterest();       // mỗi loại tài khoản tính lãi khác nhau
}

class SavingsAccount extends Account {   // Inheritance
    @Override
    void applyInterest() {               // Polymorphism
        balance = balance.multiply(BigDecimal.valueOf(1.05));
    }
}

class FixedDepositAccount extends Account {
    @Override
    void applyInterest() {
        balance = balance.multiply(BigDecimal.valueOf(1.07));
    }
}

// 3. Interface + Multiple Inheritance
interface Transferable { void transfer(Account to, BigDecimal amount); }
interface Withdrawable { void withdraw(BigDecimal amount); }

class CurrentAccount extends Account 
    implements Transferable, Withdrawable { ... }   // Java cho phép implement nhiều interface
```

### Những quy tắc vàng OOP trong dự án thật (2025)

| Quy tắc                          | Được chấp nhận ở mọi công ty lớn |
|----------------------------------|----------------------------------|
| Luôn dùng `private` cho field    | Không bao giờ `public` field     |
| Luôn dùng `@Override`            | Tránh lỗi sai tên method         |
| Ưu tiên **composition** hơn inheritance (từ Java 8+) | Dùng `has-a` thay vì `is-a` khi có thể |
| Ưu tiên **interface** hơn abstract class | Interface linh hoạt hơn, hỗ trợ default method |
| Không để class có quá 10–15 field/method | Nếu quá → tách ra (Single Responsibility) |
| Dùng `record` (Java 16+) cho DTO | Immutable, ngắn gọn |
| Dùng Lombok `@Getter @Builder @AllArgsConstructor` | Giảm boilerplate |

### Tóm lại 1 câu dễ nhớ nhất

> “OOP trong Java = 4 trụ cột:  
> Đóng gói (private + getter),  
> Kế thừa (extends),  
> Đa hình (@Override),  
> Trừu tượng (interface/abstract).”  

