## 1.IOC/DI là gì?

| Khái niệm                  | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Vai trò chính                                               | So sánh / Lưu ý quan trọng / Best practice 2025                                                                                         |
|----------------------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **IoC (Inversion of Control)** | “Không phải code của mình tạo object, mà để Spring tạo và đưa cho mình” | Mọi dự án Spring Boot nào cũng dùng IoC                                                                                         | Spring làm “người quản lý” toàn bộ bean                     | IoC là **nguyên lý thiết kế** tổng quát<br>→ được hiện thực hóa bằng **DI**                                                             |
| **DI (Dependency Injection)** | “Spring tự động nhét (inject) các dependency vào bean thay vì mình new” | • `@Service`, `@Repository`, `@Component`<br>• `@Autowired`, `@Inject`<br>• `@Configuration` + `@Bean`<br>• Constructor injection | Cơ chế **thực thi** IoC trong Spring                        | DI là **cách cụ thể** Spring làm IoC<br>→ 99% người ta nói “IoC/DI” là nói chung cả 2                                               |

### So sánh dễ nhớ nhất (câu chuyện đời thực)

| Không dùng Spring (trước đây)                              | Dùng Spring IoC/DI (2025)                                          |
|------------------------------------------------------------|--------------------------------------------------------------------|
| Bạn tự đi chợ mua nguyên liệu → tự nấu ăn → tự rửa bát     | Bạn đặt GrabFood → đồ ăn được **giao tận nơi** → không cần biết bếp ở đâu |
| `UserService userService = new UserServiceImpl();`         | `@Autowired private UserService userService;` ← Spring giao tận tay |
| `MailService mailService = new MailServiceImpl();`         | Spring tự inject MailService vào UserService                       |

### 3 cách DI phổ biến nhất 2025 (xếp theo độ ưu tiên)

| Thứ tự ưu tiên | Cách DI                     | Code ví dụ 2025 (chuẩn tech lead)                                                                 | Lý do ưu tiên                                                                 |
|----------------|-----------------------------|---------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| 1 (BẮT BUỘC)   | **Constructor Injection**   | ```java
| 2              | **Field Injection**         | `@Autowired private MailService mailService;`                                             | Ngắn nhưng **cấm dùng trong code mới** (khó test, ẩn dependency)             |
| 3              | **Setter Injection**        | Dùng khi cần optional hoặc circular dependency                                            | Hiếm dùng                                                                     |

### Spring Boot 3 + Java 21 làm IoC/DI như thế nào (chuẩn 2025)

```java
// 1. Bean được Spring quản lý
@Service
@RequiredArgsConstructor   // Lombok tự tạo constructor injection
public class PaymentService {
    private final BankGateway bankGateway;      // DI kiểu constructor (tốt nhất)
    private final CacheManager cacheManager;
}

// 2. Bean có scope đặc biệt
@Scope("prototype")
@Component
public class PaymentRequest { ... }

// 3. Bean cấu hình phức tạp
@Configuration
class GatewayConfig {
    @Bean
    @LoadBalanced
    RestTemplate restTemplate() {
        return new RestTemplate();
    }
}
```

“IoC là nguyên lý: mình không tự tạo object nữa mà để Spring quản lý và đưa cho mình.  
DI là cách Spring thực hiện IoC – phổ biến nhất là **constructor injection**.  
Từ Spring Boot 2.6+ và đặc biệt 3.x, **constructor injection là bắt buộc**, field injection `@Autowired` trên field bị coi là bad smell.Dùng Lombok(RequiredArgsConstructor)  
@Service
@RequiredArgsConstructor   // Lombok tự tạo constructor DI
public class PaymentService {

    private final BankGateway gateway;           // rõ ràng, immutable
    private final NotificationService notiService;

    // Không cần viết constructor tay → Lombok làm hết
}

Dùng đúng IoC/DI → code dễ test, dễ maintain, dễ thay đổi implementation mà không sửa code gọi.”

**1 câu thần chú để đời:**

> **“Không bao giờ được `new` trong @Service/@Repository trong code (trừ unit test).  
> Nếu thấy `new UserService()` trong dự án Spring Boot 2025 → sai nặng, phải refactor ngay!”**

## 2.Bean trong Spring là gì?

| Khái niệm       | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Vai trò chính                                               | So sánh / Lưu ý quan trọng / Best practice 2025                                                                                         |
|-----------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **Bean trong Spring** | “Object do Spring Container tạo ra, quản lý vòng đời và inject cho nhau” | • Mọi `@Component`, `@Service`, `@Repository`, `@Controller`, `@RestController`<br>• `@Bean` trong `@Configuration`<br>• `@ConfigurationProperties`<br>• Các bean của Spring Boot Auto-configuration (DataSource, WebClient, RedisTemplate…) | Là **đơn vị nhỏ nhất** mà Spring quản lý theo nguyên tắc IoC/DI | • Bean = instance + metadata + vòng đời<br>• Một class có thể tạo được bean hay không phụ thuộc vào annotation hoặc `@Bean` |

### Các cách tạo Bean phổ biến nhất 2025 (xếp theo tần suất sử dụng)

| Thứ tự | Cách tạo Bean                                    | Code ví dụ thực tế 2025                                                                                             | Khi nào dùng                                                                                     |
|--------|--------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| 1      | Annotation `@Component` và các chuyên biệt      | ```java
| 2      | `@Bean` trong class`                             | ```java<br>@Configuration<br>public class GatewayConfig {<br>    @Bean<br>    public BankGateway vcbGateway() { … }<br>}``` | Tạo bean từ thư viện bên ngoài hoặc cấu hình phức tạp                                            |
| 3      | `@ConfigurationProperties`                      | ```java<br>@ConfigurationProperties(prefix = "app.bank.vcb")<br>@ConstructorBinding<br>public class VcbConfig { … }``` | Đọc cấu hình từ application.yml → thành bean                                                     |
| 4      | Auto-configuration của Spring Boot               | Bạn chỉ cần thêm dependency `spring-boot-starter-data-jpa` → Spring tự tạo `EntityManagerFactory`, `DataSource`…    | Không cần viết gì mà vẫn có hàng trăm bean sẵn                                                   |
| 5      | `@Import`, `@ComponentScan` custom               | Khi tách module, hoặc dùng thư viện bên thứ 3                                                        | Ít dùng hơn                                                                                      |

### Vòng đời Bean trong Spring Boot (quan trọng phỏng vấn)

| Giai đoạn                   | Làm gì?                                                                 | Annotation/method hay dùng                          |
|-----------------------------|--------------------------------------------------------------------------|-----------------------------------------------------|
| 1. Khởi tạo object          | `new YourClass()` hoặc reflection                                       | Constructor (constructor injection diễn ra ở đây)   |
| 2. Inject dependency       | Spring nhét các bean khác vào                                           | Constructor injection / @Autowired (cấm field)      |
| 3. @PostConstruct / InitializingBean | Chạy code khởi tạo (mở connection, load cache…)                        | `@PostConstruct` hoặc `afterPropertiesSet()`       |
| 4. Sẵn sàng sử dụng         | Bean đã sẵn sàng để inject cho bean khác                                | —                                                   |
| 5. @PreDestroy / DisposableBean | Dọn dẹp trước khi tắt app (đóng connection, clear cache…)            | `@PreDestroy` hoặc `destroy()`                      |

### Ví dụ thực tế 100% dự án ngân hàng 2025

```java
@Service                    // → đây là 1 bean
@RequiredArgsConstructor
public class TransferService {

    private final AccountRepository accountRepo;      // bean khác được inject
    private final BankGateway bankGateway;            // bean khác
    private final RedisTemplate<String, Object> redis; // bean auto-config

    @PostConstruct
    public void init() {
        log.info("TransferService đã sẵn sàng");
    }

    @PreDestroy
    public void destroy() {
        log.info("TransferService đang tắt – dọn dẹp...");
    }
}
```


“Bean trong Spring là object mà Spring Container tạo ra, quản lý vòng đời và tự động inject cho nhau theo nguyên tắc IoC/DI.  
Cách tạo phổ biến nhất là dùng các annotation `@Component`, `@Service`, `@Repository`, `@Controller` hoặc khai báo `@Bean` trong `@Configuration`.  
Từ Spring Boot 2.6+ đến nay, mọi bean đều phải dùng **constructor injection** để rõ ràng và dễ test.”

**Câu thần chú để đời:**

> **“Thấy class nào có @Component / @Service / @Repository / @Controller / @Bean → đó chính là Bean của Spring!”**

