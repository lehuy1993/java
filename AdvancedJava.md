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

