## 1.JVM memory structure gồm những vùng nào?

| Vùng bộ nhớ JVM              | Là gì? (1 câu dễ nhớ)                                      | Dùng khi nào? (thực tế 2025)                                                                                   | Vai trò chính                                      | So sánh / Lưu ý quan trọng / Rủi ro OOM                                                                                         |
|-------------------------------|------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|----------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| **PC Register**               | “Con trỏ lệnh hiện tại của thread”                        | Mỗi thread có 1 cái, rất nhỏ                                                                                   | Lưu địa chỉ lệnh bytecode đang chạy                | Không bao giờ OOM, không cần quan tâm                                                                                         |
| **JVM Stacks**                | “Ngăn xếp riêng của mỗi thread”                           | Lưu local variables, method call, partial results                                                              | Lưu frame của mỗi method call                      | Quá sâu (đệ quy vô hạn) → `StackOverflowError`<br>Config: `-Xss1m`                                                          |
| **Native Method Stacks**      | “Ngăn xếp cho code native (C/C++)”                        | Khi gọi JNI (rất hiếm trong Spring Boot)                                                                      | Dùng cho thư viện native                           | Ít gặp, có thể gây crash JVM                                                                                                  |
| **Heap**                      | “Kho chung lớn nhất – nơi sống của tất cả object”         | 99% mọi thứ bạn new ra đều nằm đây (String, List, Entity, DTO…)                                               | Lưu tất cả object và array                         | Dễ OOM nhất → `OutOfMemoryError: Java heap space`<br>Config: `-Xms4g -Xmx4g`                                                  |
| **Metaspace** (Java 8+)       | “Nơi lưu metadata của class (trước là PermGen)”           | Khi load nhiều class (Spring Boot DevTools reload, CGLIB proxy, dynamic proxy)                                 | Lưu class definition, method info, constant pool   | OOM → `OutOfMemoryError: Metaspace`<br>Config: `-XX:MaxMetaspaceSize=512m`                                                    |
| **Direct Memory** (Off-heap)  | “Bộ nhớ ngoài heap – dùng bởi NIO ByteBuffer.allocateDirect()” | WebClient, Netty, Kafka client, upload/download file lớn, high-performance server                           | Tránh GC, tăng tốc I/O                              | OOM → `OutOfMemoryError: Direct buffer memory`<br>Config: `-XX:MaxDirectMemorySize=1g`                                        |
| **CodeCache**                 | “Nơi lưu compiled native code của JIT”                    | Khi JIT compile hotspot method (sau ~10k lần gọi)                                                             | Lưu mã máy đã được compile                         | Hiếm khi đầy, nhưng có thể → `CodeCache is full`                                                                              |

### Sơ đồ dễ nhớ nhất

```
+──────────────────────+       ← 1 thread
│ PC Register          │
│ JVM Stack            │ ← StackOverflowError
│ Native Method Stack  │
+──────────────────────+
                        \
                         \← N threads → N stack riêng
+──────────────────────────────────────────────+ ← chung cho toàn JVM
│ Heap                                         │ ← OOM phổ biến nhất
│   ├─ Young Generation (Eden + S0 + S1)       │
│   └─ Old Generation                          │
+──────────────────────────────────────────────+
│ Metaspace                                    │ ← OOM khi reload nhiều
+──────────────────────────────────────────────+
│ Direct Memory (Off-heap)                     │ ← WebClient, Netty
+──────────────────────────────────────────────+
│ CodeCache                                    │ ← JIT compiled code
+──────────────────────────────────────────────+
```


“JVM memory gồm 5 vùng chính cần quan tâm:
1. **Heap** – lớn nhất, dễ OOM nhất → `-Xmx`
2. **Stack** – mỗi thread 1 cái → đệ quy sâu → `StackOverflowError`
3. **Metaspace** – lưu class metadata → DevTools reload nhiều → OOM Metaspace
4. **Direct Memory** – ByteBuffer direct, WebClient, Netty → `-XX:MaxDirectMemorySize`
5. **CodeCache** – JIT compiled code (hiếm khi đầy)

Trong production mình luôn set rõ `-Xmx`, `-Xss`, `-XX:MaxMetaspaceSize`, `-XX:MaxDirectMemorySize` và bật heap dump tự động để khi OOM còn biết debug.”

## 2.Heap vs Stack.

| Khái niệm         | Là gì? (1 câu dễ nhớ)                                      | Dùng khi nào? (tình huống thực tế 100% – 2025)                                                                                 | Vai trò chính                                      | So sánh / Lưu ý quan trọng / Rủi ro                                                                                         |
|-------------------|------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| **Heap**          | “Kho chung khổng lồ của toàn JVM – mọi object đều sống ở đây” | • Tất cả `new` ra (String, List, Entity, DTO, bean Spring…)<br>• Cache, session, connection pool<br>• Upload file lớn → byte[] | Nơi lưu **object và mảng**                         | • Chung cho tất cả thread<br>• Được GC quản lý<br>• Dễ OOM nhất → `OutOfMemoryError: Java heap space`<br>• Config: `-Xms`, `-Xmx` |
| **Stack**         | “Ngăn xếp riêng, siêu nhanh của từng thread”              | • Biến local (int, long, boolean, Object reference)<br>• Method call frame<br>• Tham số truyền vào method | Lưu **biến local + method frame**                  | • Mỗi thread có 1 stack riêng<br>• Tốc độ cực nhanh (CPU cache)<br>• Không có GC<br>• Đệ quy sâu → `StackOverflowError`<br>• Config: `-Xss1m` |

### Bảng ví dụ thực tế 1 dòng code

```java
public void transfer(Long fromId, Long toId, BigDecimal amount) {
    BigDecimal newBalance = account.getBalance().subtract(amount);   // reference ở stack
    Account target = accountRepo.findById(toId);                     // reference ở stack
    String transactionId = UUID.randomUUID().toString();             // object ở heap
    // → newBalance, target là reference ở stack
    // → Account object, BigDecimal object, String object đều ở heap
}
```

| Nội dung                          | Nằm ở đâu?       | Ai quản lý? | Khi nào chết?                                 |
|-----------------------------------|------------------|-------------|-----------------------------------------------|
| Biến `newBalance`, `target`       | Stack            | Tự động     | Khi method kết thúc                           |
| Object `BigDecimal`, `Account`    | Heap             | GC          | Khi không còn reference nào trỏ tới           |
| `transactionId` reference         | Stack            | Tự động     | Method kết thúc                               |
| String object `"uuid-..."`        | Heap (String pool nếu intern) | GC          | Khi không còn reference                       |

### So sánh trực quan siêu dễ nhớ

| Tiêu chí                  | Heap                                   | Stack                                  |
|---------------------------|----------------------------------------|----------------------------------------|
| Chung hay riêng?          | Chung toàn JVM                         | Riêng từng thread                      |
| Tốc độ                    | Chậm hơn                               | Siêu nhanh (CPU cache)                 |
| Kích thước mặc định       | Vài GB (`-Xmx`)                        | 1MB/thread (`-Xss`)                    |
| Lỗi thường gặp            | `OutOfMemoryError: Java heap space`   | `StackOverflowError` (đệ quy sâu)      |
| Được GC không?            | Có                                     | Không                                  |
| Dùng để lưu gì?           | Object, mảng, String, bean             | Biến local, reference, method frame    |
| Ví dụ thực tế 2025        | Cache Caffeine, List<User>, byte[]     | userId, amount, loop counter i         |


“Heap là vùng nhớ chung, lưu tất cả object → được GC dọn → dễ OOM → set `-Xmx`.  
Stack là vùng nhớ riêng mỗi thread, siêu nhanh, lưu biến local và method frame → không GC → đệ quy sâu thì `StackOverflowError` → set `-Xss`.  
Trong Spring Boot, 99% OOM là do Heap, còn StackOverflow thường do đệ quy hoặc vòng lặp tạo quá nhiều frame.”

## 3.ClassLoader là gì?

| Khái niệm          | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? (tình huống thực tế 100% – 2025)                                                                                           | Vai trò chính                                               | So sánh / Lưu ý quan trọng / Rủi ro thực tế                                                                                              |
|--------------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **ClassLoader**    | “Thằng tải class (.class) từ disk/JAR vào JVM để chạy”          | • Khi JVM khởi động → load class `main`<br>• Spring Boot load 10.000+ bean/class<br>• Plugin/hot-deploy<br>• Microservices riêng JAR | Đọc file .class → định nghĩa class trong JVM → link → dùng | • Có 3 loại chính (Bootstrap → Extension → Application)<br>• Parent-First là mặc định<br>• **Memory leak chết người** nếu tự viết sai |

### 3 loại ClassLoader chính (phải nhớ tên + thứ tự)

| Tên                     | Load cái gì?                                             | Ai tạo ra?            | Có thấy class của nhau không?                  | Ví dụ thực tế 2025                                  |
|-------------------------|----------------------------------------------------------|-----------------------|------------------------------------------------|-----------------------------------------------------|
| **Bootstrap**           | Các class core Java (`java.lang.*`, `String`, `Object`…) | JVM (viết bằng C)     | Không thấy class của con                       | Không bao giờ bạn chạm vào                         |
| **Extension** (Platform) | Class trong `jre/lib/ext` hoặc `java.ext.dirs`           | JVM                   | Không thấy Application                         | Đã chết từ Java 9+                                  |
| **Application** (AppClassLoader) | Class trong `classpath` của ứng dụng (JAR, target/classes…) | JVM tạo từ `main`     | Thấy Bootstrap, không thấy ngược lại           | Spring Boot, Tomcat, JAR bạn deploy                 |

### Các tình huống thực tế 2025 hay gặp nhất

| Tình huống                                  | ClassLoader nào hoạt động?               | Hậu quả nếu sai / lưu ý quan trọng                                                                 |
|---------------------------------------------|------------------------------------------|----------------------------------------------------------------------------------------------------|
| Spring Boot chạy từ JAR                     | Application ClassLoader                  | OK – bình thường                                                                                   |
| Hot reload DevTools                         | Tạo mới Application ClassLoader mỗi lần  | Dễ OOM Metaspace + memory leak (old class không được GC)                                           |
| Plugin hệ thống (upload JAR runtime)        | Tự viết `URLClassLoader`                 | Bắt buộc phải **close()** và **null** reference → không thì memory leak vĩnh viễn                  |
| Tomcat/JBoss deploy nhiều WAR               | Mỗi WAR có WebappClassLoader riêng       | Class trùng tên → version conflict (log4j hell)                                                    |
| OSGi, Modular app                           | Nhiều ClassLoader song song              | Rất phức tạp, ít dùng                                                                              |
| Microservices + shared library              | Mỗi service có ClassLoader riêng         | Tránh “JAR hell”, mỗi service có thể dùng version khác nhau của cùng thư viện                      |

### Lỗi chết người khi tự viết ClassLoader 

```java
// SAI 100% – memory leak kinh điển
URLClassLoader loader = new URLClassLoader(new URL[]{pluginJar});
Class<?> clazz = loader.loadClass("com.plugin.X");
Object plugin = clazz.getDeclaredConstructor().newInstance();
// DÙNG XONG KHÔNG ĐÓNG → class + JAR vẫn nằm trong memory mãi mãi
// → 100 plugin → OOM Metaspace + PermGen (Java 7)

Correct way 2025 (Java 17+):
try (URLClassLoader loader = new URLClassLoader(...)) {
    Class<?> clazz = loader.loadClass("com.plugin.X");
    // dùng xong → tự close → class được GC
}
```


“ClassLoader là cơ chế tải file .class vào JVM.  
Có 3 loại chính: Bootstrap → Extension (chết rồi) → Application.  
Spring Boot dùng Application ClassLoader.  
Quan trọng nhất: **nếu tự tạo URLClassLoader (plugin, hot-deploy) thì bắt buộc phải close() trong try-with-resources, không thì memory leak vĩnh viễn → OOM Metaspace sau vài ngày**.”

## 4.Garbage Collector hoạt động thế nào?

| Khái niệm              | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? (tình huống thực tế 100% – 2025)                                                                                   | Vai trò chính                                               | So sánh / Lưu ý quan trọng / GC tốt nhất 2025                                                                                              |
|-------------------------|------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **Garbage Collector**   | “Thằng dọn rác tự động của JVM – tìm và thu hồi object không còn được dùng” | • 99% ứng dụng Java/Spring Boot (không cần viết code dọn rác)<br>• Web server, microservices, batch, game server…            | Thu hồi bộ nhớ heap → tránh OOM                             | • Mặc định Java 21: **G1** (trước Java 9 là Parallel)<br>• Low-latency hệ thống: **ZGC** hoặc **Shenandoah**                         |

### Cách GC hoạt động – 4 bước cơ bản

| Bước                  | Tên gọi                     | Làm gì?                                                                                 | Có dừng app không?          |
|-----------------------|-----------------------------|------------------------------------------------------------------------------------------|-----------------------------|
| 1                     | **Mark**                    | Đánh dấu tất cả object còn sống (từ root: stack, static, ThreadLocal, JNI…)            | STW (Stop-The-World) ngắn   |
| 2                     | **Sweep** (G1 thì khác)     | Xóa những object không được đánh dấu                                                    | Không STW                   |
| 3                     | **Compact** (tùy GC)        | Dồn các object sống lại gần nhau → giảm fragmentation                                   | STW dài (Parallel Old)      |
| 4                     | **Copy** (Young Gen)        | Copy object sống từ Eden → Survivor, Survivor → Old                                      | STW cực ngắn                |

### Các loại GC chính năm 2025

| GC                | Từ Java nào? | Stop-The-World pause điển hình | Dùng khi nào (2025)                                                                 | Cấu hình đề xuất (Spring Boot 3 + Java 21)                                 |
|-------------------|--------------|--------------------------------|-------------------------------------------------------------------------------------|----------------------------------------------------------------------------|
| **G1** (default)  | Java 9+      | 50–200ms                       | 99% ứng dụng: web, microservices, heap < 64GB                                       | Không cần set gì → mặc định tốt                                            |
| **ZGC**           | Java 15+     | < 1ms (thường 0.3–0.9ms)        | Hệ thống ngân hàng, trading, game online, cần latency cực thấp, heap > 8GB          | `-XX:+UseZGC -Xmx32g`                                                      |
| **Shenandoah**    | Java 12+     | < 10ms                         | Tương tự ZGC, Red Hat ưa dùng                                                       | `-XX:+UseShenandoahGC`                                                     |
| **Parallel GC**   | Java cũ      | 500ms – vài giây               | Batch nặng, throughput cao, chấp nhận pause dài                                     | `-XX:+UseParallelGC` (chỉ dùng nếu batch > 24h)                            |
| **Serial GC**     | Java cũ      | Rất lâu                        | Máy nhỏ, 1 core                                                                     | Không dùng production                                                      |

### Sơ đồ Heap + GC hoạt động

```
Heap
├─ Young Generation
│   ├─ Eden          ← new object → 95% chết ở đây → Minor GC siêu nhanh
│   ├─ Survivor S0
│   └─ Survivor S1   ← object sống sót sau 15 lần Minor GC → lên Old
└─ Old Generation    ← object sống lâu → Full GC (STW dài → tránh!)
```


“GC tự động dọn object không còn reference trong heap.  
Có 2 giai đoạn chính: Minor GC (Young Gen – cực nhanh) và Full GC (Old Gen – pause dài).  
Java 21 mặc định G1 là tốt cho 99% ứng dụng.  
Với hệ thống ngân hàng/trading cần latency < 1ms thì mình dùng ZGC – pause chỉ 0.3–0.9ms dù heap 64GB.  
Quan trọng nhất: tránh Full GC bằng cách giảm object sống lâu + tune heap size hợp lý.”

### Cấu hình GC thực tế mình đang dùng ở ngân hàng/Shopee 2025

```yaml
# application.yml hoặc JVM options
JAVA_OPTS: >-
  -XX:+UseZGC
  -Xms16g -Xmx16g
  -XX:MaxDirectMemorySize=2g
  -XX:+HeapDumpOnOutOfMemoryError
  -XX:HeapDumpPath=/data/dump
  -XX:+UnlockExperimentalVMOptions
  -XX:ZCollectionInterval=30   # ZGC thu gom mỗi 30s
```

## 5. Khi nào xảy ra OutOfMemoryError: Heap Space?
| Khái niệm                                 | Là gì? (1 câu dễ nhớ)                                      | Dùng khi nào? / Khi nào xảy ra 100% (thực tế 2025)                                                                                   | Vai trò chính (nguyên nhân gốc rễ)                                      | So sánh / Lưu ý quan trọng / Cách fix nhanh 2025                                                                                         |
|-------------------------------------------|------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **OutOfMemoryError: Java heap space**    | “Heap đầy cứng, không còn chỗ để `new` thêm object nào nữa” | • Cache không giới hạn (Caffeine, Redis cache, static Map/List)<br>• Memory leak (List static, ThreadLocal quên remove)<br>• Đọc file lớn vào byte[]<br>• Tạo quá nhiều object trong vòng lặp (batch 10 triệu bản ghi)<br>• Heap size đặt quá nhỏ so với traffic thật | JVM hết sạch vùng nhớ Heap → crash ngay nếu không bắt được             | Đây là **OOM phổ biến nhất** (90% trường hợp production) → phải fix ngay                                                                 |

### Top 10 nguyên nhân thực tế gây `OutOfMemoryError: Heap space` 2025 (xếp hạng từ hay gặp nhất)

| # | Nguyên nhân thực tế đã từng làm crash ngân hàng/Shopee/Tiki                                                                 | Dấu hiệu trong heap dump (Eclipse MAT)                               | Cách fix chuẩn 2025                                                                 |
|---|-------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| 1 | **Static List/Map tích lũy dữ liệu mãi mãi** (log, audit, cache thủ công)                                                    | `java.util.ArrayList` hoặc `HashMap` chiếm 70–90% heap                | Xóa static → dùng Redis/Caffeine bounded cache                                     |
| 2 | **Caffeine/Guava cache không set maximumSize hoặc TTL**                                                                      | `com.github.benmanes.caffeine.cache.LocalCache` chiếm 80%             | `.maximumSize(10_000)` + `.expireAfterWrite(30, MINUTES)`                           |
| 3 | **ThreadLocal + thread pool (Tomcat, @Async) quên remove()**                                                                 | `java.lang.ThreadLocal$ThreadLocalMap$Entry[]` rất nhiều              | `ThreadLocal.remove()` trong filter finally hoặc dùng `@Scope("request")`          |
| 4 | **Đọc file lớn vào memory** (`Files.readAllBytes`, `new byte[inputStream.available()]`)                                     | `byte[]` khổng lồ                                                     | Dùng streaming: `InputStream`, `BufferedReader`, `Files.lines()`                   |
| 5 | **Batch xử lý hàng triệu bản ghi** → tạo List chứa toàn bộ trước khi xử lý                                                    | `ArrayList<User>` hoặc `ArrayList<Transaction>` chiếm hết heap       | Stream xử lý từng dòng, không lưu toàn bộ vào List                                  |
| 6 | **Spring DevTools + hot reload liên tục** (dev mode)                                                                         | Hàng nghìn class loader cũ không được GC                              | Tắt DevTools ở production hoặc dùng Spring Loaded/JRebel                            |
| 7 | **Hibernate/JPA query trả về quá nhiều entity**                                                                               | `com.entity.User` chiếm hàng GB                                       | Dùng DTO projection, pagination, hoặc read-only + `@QueryHints(HINT_READONLY)`     |
| 8 | **Tạo quá nhiều CompletableFuture/Future không await**                                                                        | `java.util.concurrent.CompletableFuture` rất nhiều                   | `CompletableFuture.allOf(...).join()` hoặc dùng Virtual Thread                     |
| 9 | **Log object lớn** (`log.info("User = {}", user)`) → toString() tạo String khổng lồ                                          | `java.lang.String` + `StringBuilder` chiếm tỷ lệ cao                  | Log từng field cần thiết, không log toàn bộ entity                                  |
|10| **Heap size đặt quá nhỏ** (ví dụ `-Xmx512m` cho hệ thống 5000 RPS)                                                            | Heap full ngay khi khởi động                                          | Tăng `-Xmx` hợp lý (8–32GB tùy traffic) + bật heap dump                             |

### Khi bị OOM: Heap space → làm gì đầu tiên? (quy trình 5 phút)

1. **Bật ngay heap dump** (nếu chưa có):
   ```bash
   -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/data/dump
   ```
2. Tải file `.hprof` → mở bằng **Eclipse MAT** hoặc **VisualVM**
3. Nhìn **Dominator Tree** → top 1–3 class chiếm nhiều nhất → 99% là 1 trong 10 nguyên nhân trên
4. Fix + deploy hotfix trong ngày


“OOM: Heap space xảy ra khi heap đầy cứng, không còn chỗ `new` object.  
90% trường hợp production là do cache không giới hạn, static collection leak, hoặc ThreadLocal quên remove trong thread pool.  
Fix nhanh nhất: set giới hạn cache, dùng `@Scope("request")`, bật heap dump, và dùng Virtual Thread Java 21+ để giảm số lượng object tạo ra.”

## 6. Khi nào xảy ra OutOfMemoryError: Metaspace?

| Khái niệm                                 | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Khi nào xảy ra 100% (thực tế 2025)                                                                                   | Vai trò chính (nguyên nhân gốc rễ)                                      | So sánh / Lưu ý quan trọng / Cách fix nhanh 2025                                                                                         |
|-------------------------------------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **OutOfMemoryError: Metaspace**           | “Nơi chứa metadata của class (definition, method, constant pool…) bị đầy cứng” | • Spring Boot DevTools + hot reload liên tục (dev mode)<br>• CGLIB proxy, Spring AOP, Hibernate proxy tạo hàng chục nghìn class<br>• Dynamic class generation (Groovy, Kotlin script, JasperReport, JavaAgent)<br>• Plugin/hot-deploy JAR (upload JAR runtime)<br>• Test JUnit chạy hàng chục nghìn test class | JVM hết chỗ lưu thông tin class → crash ngay                           | Không liên quan đến object trong heap → GC heap không cứu được                                                                          |

### Top 7 nguyên nhân thực tế gây `OutOfMemoryError: Metaspace` năm 2025 (xếp hạng từ hay gặp nhất)

| # | Nguyên nhân thực tế (đã từng chết thật ở ngân hàng/Shopee)                                                                 | Dấu hiệu trong log / jcmd                                   | Cách fix chuẩn 2025                                                                                             |
|---|----------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| 1 | **Spring Boot DevTools bật trong production** (ai đó quên tắt)                                                            | `org.springframework.boot.devtools.restart.ClassLoader`    | Tắt DevTools hoặc set `spring.devtools.restart.enabled=false` ở production                                      |
| 2 | **Tự viết URLClassLoader load plugin JAR nhưng quên close()**                                                             | Hàng nghìn `sun.misc.URLClassLoader` cũ                     | Dùng try-with-resources hoặc `loader.close()`                                                                  |
| 3 | **Spring AOP + @Transactional + CGLIB proxy trên quá nhiều class**                                                         | `com.entity.User$$EnhancerBySpringCGLIB$$1234abcd`          | Dùng AspectJ compile-time weaving hoặc Java 17+ record + interface-based proxy                                 |
| 4 | **Hibernate/JPA entity có @EntityListeners, @DynamicUpdate, @DynamicInsert**                                               | `net.sf.cglib.proxy.Enhancer`                               | Giảm số lượng entity dùng CGLIB, hoặc chuyển sang JDK dynamic proxy                                            |
| 5 | **Groovy / Kotlin script engine** (rule engine, drools, script tính phí)                                                  | `groovy.lang.GroovyClassLoader`                             | Giới hạn cache script hoặc dùng GraalVM native script                                                          |
| 6 | **JasperReport compile JRXML runtime**                                                                                     | `net.sf.jasperreports.engine.JRDefaultScriptlet$xxx`        | Compile trước → lưu .jasper, không compile mỗi lần                                                             |
| 7 | **JUnit 5 + @SpringBootTest + chạy 10.000+ test case trong 1 JVM**                                                         | Hàng chục nghìn class test cũ                               | Chạy test với forkMode=perthread hoặc dùng Maven Surefire forkCount                                           |

### Log điển hình khi bị Metaspace OOM

```log
java.lang.OutOfMemoryError: Metaspace
    at java.lang.ClassLoader.defineClass1(Native Method)
    at java.lang.ClassLoader.defineClass(ClassLoader.java:763)
    ... 
Dump file: /data/dump/java_pid123.hprof
```

### Cách fix & phòng tránh chuẩn 2025

| Cách phòng tránh                               | Cấu hình / code thực tế                                                                                     |
|------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| Tắt DevTools ở production                      | `spring.devtools.restart.enabled=false`                                                                     |
| Giới hạn Metaspace                             | `-XX:MaxMetaspaceSize=512m` (thường đủ cho 99% app)                                                         |
| Bắt dump khi OOM                               | `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/data/dump`                                               |
| Plugin → luôn close ClassLoader                | `try (URLClassLoader cl = new URLClassLoader(...)) { ... }`                                                 |
| Giảm CGLIB proxy                               | Dùng interface-based bean hoặc `@Configuration(proxyBeanMethods = false)`                                  |
| Monitor Metaspace realtime                     | Prometheus + JVM Micrometer → alert khi > 400MB                                                             |


“OOM Metaspace xảy ra khi JVM tạo quá nhiều class (DevTools, CGLIB proxy, plugin JAR không close).  
90% trường hợp production là do DevTools bật nhầm hoặc tự viết URLClassLoader quên close.  
Fix nhanh: tắt DevTools + set `-XX:MaxMetaspaceSize=512m` + luôn close ClassLoader trong try-with-resources.”

## 7. Memory leak là gì?
| Khái niệm              | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Khi nào xảy ra 100% (thực tế 2025)                                                                                   | Vai trò chính (nguyên nhân gốc rễ)                                      | So sánh / Lưu ý quan trọng / Cách fix nhanh 2025                                                                                         |
|-------------------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **Memory Leak**         | “Bộ nhớ được cấp phát nhưng không bao giờ được giải phóng → dần dần đầy heap” | • Static List/Map tích lũy mãi mãi<br>• ThreadLocal + thread pool quên remove()<br>• URLClassLoader/plugin JAR không close()<br>• Cache không giới hạn/evict<br>• Listener/observer không unregister<br>• CompletableFuture/ForkJoinTask không join<br>• ByteBuffer direct không clear | Object vẫn còn reference (dù không dùng nữa) → GC không dọn được → heap đầy → OOM sau vài giờ/ngày/tuần | Không crash ngay mà “chết từ từ” → khó phát hiện nhất trong production                                                                          |

### Top 8 Memory Leak thực tế hay gặp nhất 2025 (đã từng làm crash ngân hàng/Shopee)

| # | Nguyên nhân “kinh điển” (99% team đều từng dính)                                                                 | Dấu hiệu trong heap dump (Eclipse MAT)                               | Cách fix chuẩn 2025                                                                 |
|---|------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| 1 | **Static Collection** (List, Map, Set) tích lũy dữ liệu mãi mãi                                                 | `java.util.HashMap` hoặc `ArrayList` static chiếm 80–90% heap        | Xóa static → dùng Redis/Caffeine bounded cache                                     |
| 2 | **ThreadLocal + Tomcat/@Async thread pool** quên `remove()`                                                     | `ThreadLocalMap$Entry[]` rất nhiều                                    | `ThreadLocal.remove()` trong filter finally hoặc dùng `@Scope("request")`          |
| 3 | **URLClassLoader / plugin JAR** không close()                                                                   | Hàng nghìn `URLClassLoader` cũ                                        | `try (URLClassLoader cl = ...) { ... }`                                             |
| 4 | **Caffeine/Guava/Ehcache không set maximumSize hoặc TTL**                                                       | `com.github.benmanes.caffeine.cache.BoundedLocalCache` chiếm hết      | `.maximumSize(10_000)` + `.expireAfterWrite(...)`                                   |
| 5 | **Event listener / observer** không unregister (ServletContextListener, Spring @EventListener, Kafka listener) | `java.util.WeakHashMap` hoặc listener array không được GC             | `context.removeListener(this)` hoặc `@PreDestroy`                                   |
| 6 | **ByteBuffer.allocateDirect()** không clear()                                                                    | `java.nio.DirectByteBuffer` chiếm hàng GB                             | `((DirectBuffer) buffer).cleaner().clean()` hoặc dùng try-with-resources            |
| 7 | **ForkJoinPool / CompletableFuture** không join/await                                                           | `java.util.concurrent.ForkJoinTask` rất nhiều                         | `CompletableFuture.allOf(...).join()` hoặc Virtual Thread                           |
| 8 | **Spring DevTools bật trong production**                                                                        | Hàng chục nghìn class loader cũ                                       | `spring.devtools.restart.enabled=false`                                            |

### Memory Leak vs OOM – sự khác biệt quan trọng

| Memory Leak                              | OutOfMemoryError: Heap space                     |
|------------------------------------------|--------------------------------------------------|
| Chết từ từ (sau vài giờ → vài tuần)      | Crash ngay lập tức khi heap đầy cứng             |
| Heap tăng dần đều → GC càng ngày càng lâu| Heap full 100% → JVM ném lỗi                     |
| Khó phát hiện nhất                       | Dễ thấy (log + alert)                            |
| Nguyên nhân gốc: **reference vẫn còn**   | Nguyên nhân: **tạo quá nhiều object + không dọn**|

### Cách phát hiện & fix nhanh trong 10 phút (production)

1. **Monitor heap realtime** → thấy heap tăng đều không giảm → chắc chắn leak
2. **Trigger heap dump** → mở Eclipse MAT
3. Nhìn **Leak Suspects** → 99% sẽ báo ngay 1 trong 8 nguyên nhân trên
4. Fix + deploy hotfix trong ngày


“Memory leak là object vẫn còn reference dù không dùng nữa → GC không dọn được → heap đầy dần → cuối cùng OOM.  
90% trường hợp production là static collection, ThreadLocal quên remove, hoặc plugin ClassLoader không close.  
Từ Java 21 mình dùng Virtual Thread + bounded cache + try-with-resources là gần như không còn leak nữa.”

