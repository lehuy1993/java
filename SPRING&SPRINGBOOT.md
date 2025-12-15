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

## 3. @Component, @Service, @Repository khác gì nhau?

| Annotation       | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Vai trò chính                                               | So sánh / Lưu ý quan trọng / Best practice 2025                                                                                         |
|------------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **@Component**   | “Thằng cha chung – đánh dấu class này là bean do Spring quản lý” | • Class hỗ trợ chung (util, helper, converter, formatter)<br>• Custom bean không thuộc layer nào rõ ràng<br>• Base cho các annotation khác | Bean **generic** – tầng thấp nhất                           | Là **annotation mẹ** của @Service, @Repository, @Controller<br>Ít dùng trực tiếp vì thiếu semantic                               |
| **@Service**     | “Bean thuộc tầng business logic / service layer”                | • TransferService, PaymentService, UserService, OrderService…<br>• Chứa logic nghiệp vụ, gọi repository, gọi external API          | Bean **business layer**                                     | Dùng **99%** cho service – semantic rõ ràng<br>Spring không xử lý đặc biệt (giống @Component) nhưng dễ đọc code                   |
| **@Repository**  | “Bean truy cập dữ liệu – thường là DAO/Repository”              | • JpaRepository interface, custom RepositoryImpl<br>• Class gọi JDBC, MyBatis, MongoTemplate…                                  | Bean **data access layer** + **tự động translate exception** | **Điểm khác biệt duy nhất**: Spring tự translate PersistenceException (SQLException → DataAccessException)<br>Phải dùng cho tầng data |

### Bảng so sánh siêu dễ nhớ 

| Tiêu chí                  | @Component                               | @Service                                  | @Repository                               |
|---------------------------|------------------------------------------|-------------------------------------------|-------------------------------------------|
| Layer                     | Generic / Util                           | Business logic                            | Data access                               |
| Semantic (ý nghĩa)        | Không rõ                                 | Rõ – service layer                        | Rõ – data layer                           |
| Xử lý exception đặc biệt?| Không                                    | Không                                     | Có (translate JDBC/SQL exception)         |
| Dùng trực tiếp bao nhiêu?| Ít (chỉ cho util)                        | Nhiều nhất (99% service)                  | Dùng cho Repository hoặc DAO custom       |
| Kế thừa từ                | Chính nó                                 | @Component                                | @Component                                |
| Ví dụ thực tế 2025        | `PasswordUtil`, `DateConverter`          | `TransferService`, `PaymentService`       | `AccountRepository`, `CustomJdbcDao`      |
| Tech lead reaction        | “Ừ, được thôi”                           | “Chuẩn!”                                  | “Chuẩn + có exception translation”        |

### Ví dụ code thực tế 2025 (ngân hàng/Shopee)

```java
@Component                  // util chung
public class BankCodeConverter { … }

@Service                    // business logic – dùng nhiều nhất
@RequiredArgsConstructor
public class TransferService {
    private final AccountRepository accountRepo;
    // logic chuyển tiền
}

@Repository                 // data access – có exception translation
public interface AccountRepository extends JpaRepository<Account, Long> { }

@Repository                 // custom repository impl
public class CustomReportDao {
    private final JdbcTemplate jdbc;
    // query phức tạp
}
```


“@Component là annotation chung để đánh dấu bean.  
@Service là @Component chuyên cho business layer – dùng nhiều nhất.  
@Repository cũng là @Component nhưng chuyên cho data access và có thêm tính năng tự translate exception từ JDBC/SQL sang Spring DataAccessException.  
Về kỹ thuật thì cả 3 giống nhau, chỉ khác semantic và @Repository có xử lý exception đặc biệt.”

**Câu thần chú dễ nhớ:**

> **“@Component = cha chung  
> @Service = con trai làm business  
> @Repository = con trai làm data + biết dịch lỗi SQL”**

## 4. @Autowired hoạt động như thế nào?

### `@Autowired` hoạt động như thế nào? – Giải thích chi tiết từ cơ chế bên trong Spring (2025)

**@Autowired** là annotation để Spring **tự động tìm và inject một bean phù hợp vào vị trí bạn đánh dấu**.

Nó có thể đặt trên:
- Field (cấm dùng mới)
- Constructor (khuyến khích gián tiếp qua Lombok)
- Setter/method parameter

### Cơ chế hoạt động bên trong Spring (từng bước)

| Bước | Spring làm gì?                                                                 | Chi tiết kỹ thuật (Reflection + Proxy)                                                                 |
|------|--------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| 1    | **Application Context khởi động** → scan tất cả class có `@Component`, `@Service`, `@Repository`, `@Configuration`… → tạo bean | Dùng `AnnotationConfigApplicationContext` hoặc `SpringBootApplication` scan package                  |
| 2    | **Tạo bean** → gọi constructor (constructor injection) hoặc tạo object trước | Nếu dùng field injection → tạo object trước, để các field còn null                                   |
| 3    | **Dependency Resolution** → Spring nhìn thấy `@Autowired` → tìm bean phù hợp trong container | • Theo **type** trước (UserService)<br>• Nếu có nhiều → dùng **name** hoặc `@Qualifier`<br>• Nếu không tìm thấy → throw `NoSuchBeanDefinitionException` (hoặc optional với `@Autowired(required = false)`) |
| 4    | **Injection** → Spring nhét bean vào vị trí `@Autowired`                        | • Với **constructor**: truyền trực tiếp vào tham số constructor<br>• Với **field**: dùng **Reflection** (setAccessible(true)) để phá private và gán giá trị<br>• Với setter: gọi method setter |
| 5    | **Hoàn tất** → bean sẵn sàng sử dụng                                           | Sau injection → gọi `@PostConstruct` nếu có                                                             |

### Ví dụ minh hoạ cơ chế (field vs constructor)

```java
// Field injection (CẤM – nhưng để minh hoạ cơ chế)
@Service
public class PaymentService {

    @Autowired                  // ← Spring dùng Reflection gán sau khi tạo object
    private BankGateway gateway;

    // Spring làm:
    // 1. new PaymentService()
    // 2. reflection: field.set(paymentService, bankGatewayBean)
}

// Constructor injection (CHUẨN)
@Service
@RequiredArgsConstructor
public class PaymentService {

    private final BankGateway gateway;   // ← Spring truyền trực tiếp vào constructor

    // Spring làm:
    // new PaymentService(bankGatewayBean)  // inject ngay từ đầu
}
```

### Các kiểu matching khi @Autowired

| Trường hợp                           | Spring làm gì?                                                                 | Ví dụ thực tế |
|--------------------------------------|--------------------------------------------------------------------------------|---------------|
| Chỉ có 1 bean đúng type              | Inject ngay                                                                    | OK            |
| Có nhiều bean cùng type              | • Ưu tiên bean có **@Primary**<br>• Hoặc bean có tên khớp với tên field/parameter<br>• Nếu không → lỗi | Dùng `@Primary` hoặc `@Qualifier("vcbGateway")` |
| Không tìm thấy bean                  | Throw `NoUniqueBeanDefinitionException` hoặc `NoSuchBeanDefinitionException`   | Thiếu @Bean hoặc @Service |
| Optional                             | `@Autowired(required = false)` → nếu không có → null                            | Hiếm dùng     |

### Lưu ý quan trọng 2025

| Lưu ý                                | Lý do                                                                                 |
|--------------------------------------|---------------------------------------------------------------------------------------|
| **Field injection dùng Reflection**  | Phá private → chậm hơn, ẩn dependency, khó test → bị cấm                              |
| **Constructor injection không dùng Reflection** | Truyền trực tiếp → nhanh, rõ ràng, immutable → bắt buộc                               |
| Spring Boot 3+ in **WARNING** nếu dùng field injection | Log đỏ: "Field injection is not recommended"                                          |
| `@Autowired` trên constructor là thừa (từ Spring 4.3+) | Spring tự inject nếu chỉ có 1 constructor → có thể bỏ `@Autowired`                    |


“`@Autowired` yêu cầu Spring tự động tìm bean phù hợp theo type (và name nếu cần) rồi inject vào.  
Với constructor injection – Spring truyền trực tiếp vào tham số constructor.  
Với field injection – Spring dùng Reflection để gán sau khi tạo object (nhưng cách này đã bị deprecated và cấm dùng).  
Từ Spring Boot 3 + Java 21 hiện nay, bắt buộc dùng constructor injection để code sạch, dễ test và không warning.”

**Câu thần chú:**

> **“@Autowired trên field = Reflection + ẩn dependency = bad smell nặng  
> @Autowired (hoặc bỏ) trên constructor = truyền trực tiếp = chuẩn senior!”**

## 5.Constructor injection vs Field injection.

| Tiêu chí                          | **Constructor Injection** (BẮT BUỘC 2025)                                                                 | **Field Injection** (@Autowired trên field – CẤM DÙNG MỚI)                                      |
|-----------------------------------|------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| Là gì? (1 câu dễ nhớ)             | “Spring truyền dependency qua constructor – rõ ràng từ đầu”                                               | “Spring dùng Reflection nhét dependency vào field sau khi tạo object”                           |
| Dùng khi nào? (thực tế 2025)      | 99% bean trong mọi dự án Spring Boot (Service, Repository, Controller, Configuration…)                   | Chỉ còn thấy trong code cũ/legacy – code mới bị reject PR ngay                                  |
| Vai trò chính                     | Đảm bảo dependency **bắt buộc**, immutable, dễ test, fail-fast                                            | Cách viết ngắn nhưng ẩn dependency                                                              |
| Code ví dụ chuẩn                  | ```java
| Cách Spring inject                | Truyền trực tiếp vào tham số constructor                                                                   | Dùng **Reflection** (setAccessible(true)) để gán vào private field                              |
| Immutable?                        | Có (dùng `final`)                                                                                          | Không                                                                                           |
| Dễ test unit?                     | Siêu dễ: `new PaymentService(mockGateway, mockNoti)`                                                       | Không: phải dùng Spring context hoặc Reflection                                                 |
| Null safety                       | 100% an toàn – thiếu bean → lỗi ngay khi khởi động                                                         | Có thể null → NPE runtime                                                                       |
| Rõ ràng dependency?               | Rất rõ – nhìn constructor là biết cần gì                                                                   | Ẩn – phải đọc hết class mới biết dùng gì                                                        |
| Performance                       | Nhanh hơn (không Reflection)                                                                               | Chậm hơn tí (Reflection)                                                                        |
| Spring Boot 3 log                 | Không warning                                                                                              | **WARNING đỏ**: "Field injection is not recommended"                                            |
| Spring Team khuyến cáo            | **Khuyến khích mạnh** từ Spring 4.3+                                                                       | **Deprecated** và không khuyến khích từ Spring 5                                                |
| Tech lead reaction 2025           | “Chuẩn senior! Merge ngay”                                                                                 | “Refactor immediately – field injection is not allowed”                                         |
| Đánh giá tổng 2025                | **10/10 – BẮT BUỘC**                                                                                       | **0/10 – CẤM DÙNG TRONG CODE MỚI**                                                              |

### Ví dụ thực tế 2025 (ngân hàng/Shopee)

```java
// CHUẨN – Constructor Injection (dùng Lombok)
@Service
@RequiredArgsConstructor
public class TransferService {

    private final AccountRepository accountRepo;           // bắt buộc
    private final BankGateway bankGateway;                 // bắt buộc
    private final NotificationService notificationService; // bắt buộc

    // Spring gọi: new TransferService(accountRepo, bankGateway, notificationService)
}

// CẤM – Field Injection
@Service
public class TransferService {

    @Autowired // ← Tech lead sẽ nổi giận
    private AccountRepository accountRepo;

    @Autowired // ← Lại nữa
    private BankGateway bankGateway;
}
```


“Constructor injection là cách Spring truyền dependency qua constructor – đây là cách **duy nhất được chấp nhận** hiện nay vì rõ ràng, immutable, dễ test, fail-fast và không dùng Reflection.  
Field injection dùng Reflection để gán vào field – ngắn nhưng ẩn dependency, khó test, có thể null và đã bị Spring Team đánh dấu không khuyến khích từ lâu.  
Từ Spring Boot 3 + Java 21, **ai còn dùng field injection là bad smell nặng, phải refactor ngay lập tức**.”

**Câu thần chú để đời 2025:**

> **“Constructor injection = rõ ràng + an toàn + chuẩn senior**  
> **Field injection = ẩn + nguy hiểm + bị cấm”**

## 6.ApplicationContext là gì?

| Khái niệm                  | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Vai trò chính                                               | So sánh / Lưu ý quan trọng / Best practice 2025                                                                                         |
|----------------------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **ApplicationContext**     | “Kho chứa + quản lý tất cả các bean trong ứng dụng Spring”     | • Mọi dự án Spring Boot đều dùng (tự động tạo khi chạy)<br>• Cần lấy bean thủ công (`context.getBean(...)`)<br>• Test integration (`@SpringBootTest`)<br>• Plugin/hot-deploy<br>• Custom startup logic | Là **Spring Container** – trái tim của IoC/DI               | Là **sub-interface** của BeanFactory<br>Có thêm tính năng: i18n, event publishing, resource loading, lifecycle management             |

### ApplicationContext vs BeanFactory 

| Tiêu chí                       | **BeanFactory**                                      | **ApplicationContext** (chuẩn 2025)                                                                 |
|--------------------------------|------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| Là gì?                         | Interface cơ bản nhất – chỉ tạo và quản lý bean      | Interface nâng cao – kế thừa BeanFactory + nhiều tính năng hơn                                      |
| Tính năng                      | Lazy loading (bean chỉ tạo khi getBean)              | Eager loading (tạo hầu hết singleton bean ngay khi khởi động)                                       |
| Thêm gì?                       | Không có                                             | • Internationalization (MessageSource)<br>• Event publishing (@EventListener)<br>• Resource loading (classpath:, file:)<br>• Environment abstraction (profiles, properties)<br>• Lifecycle callbacks |
| Dùng trong thực tế 2025        | Hiếm (chỉ trong embedded hoặc resource-constrained)  | **99.9%** – Spring Boot tự tạo `AnnotationConfigApplicationContext`                                |
| Khi nào chọn BeanFactory       | Ứng dụng cực nhẹ, cần lazy loading toàn bộ           | Không bao giờ trong Spring Boot                                                                     |

### Các loại ApplicationContext phổ biến nhất 2025

| Loại                                 | Cách tạo / Khi nào xuất hiện                                    | Đặc điểm chính                              |
|--------------------------------------|-----------------------------------------------------------------|---------------------------------------------|
| **AnnotationConfigApplicationContext** | Spring Boot tự tạo khi chạy `@SpringBootApplication`            | Dùng annotation (@Component, @Bean…) – phổ biến nhất |
| **ClassPathXmlApplicationContext**   | Dự án cũ dùng XML config (gần tuyệt chủng)                      | Đọc file XML beans.xml                      |
| **WebApplicationContext**            | Trong web app (Servlet) – Spring MVC                            | Có thêm servlet-related bean                |
| **ReactiveWebApplicationContext**    | Spring WebFlux                                                          | Cho reactive (Mono/Flux)                    |

### Ví dụ thực tế 2025 (Spring Boot 3 + Java 21)

```java
@SpringBootApplication   // ← Tự động tạo ApplicationContext
public class MyApp {
    public static void main(String[] args) {
        // SpringApplication.run() trả về ApplicationContext
        ApplicationContext context = SpringApplication.run(MyApp.class, args);

        // Lấy bean thủ công (hiếm dùng, chỉ khi cần)
        UserService userService = context.getBean(UserService.class);
        userService.doSomething();
    }
}

// Trong test integration
@SpringBootTest
class MyIntegrationTest {
    @Autowired
    ApplicationContext context;   // ← inject trực tiếp

    @Test
    void testBeanExists() {
        assertNotNull(context.getBean(UserService.class));
    }
}
```


“ApplicationContext là Spring Container – kho chứa và quản lý toàn bộ bean trong ứng dụng.  
Nó kế thừa BeanFactory nhưng thêm nhiều tính năng: event publishing, internationalization, resource loading, environment profiles…  
Trong Spring Boot hiện nay, nó được tạo tự động khi chạy ứng dụng và hầu như tất cả bean singleton đều được tạo ngay lúc khởi động (eager loading).  
99% chúng ta không cần tương tác trực tiếp với nó – chỉ dùng khi viết test integration hoặc lấy bean thủ công.”

**Câu thần chú dễ nhớ:**

> **“ApplicationContext = Kho bean + Quản lý vòng đời + IoC Container + Event bus + i18n + profiles…  
> = Trái tim của mọi ứng dụng Spring!”**

## 7.Bean lifecycle (init, destroy).

| Khái niệm                  | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Vai trò chính                                               | So sánh / Lưu ý quan trọng / Best practice 2025                                                                                         |
|----------------------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **Bean Lifecycle**         | “Vòng đời của một bean từ lúc sinh ra đến lúc chết trong Spring Container” | • Mọi bean trong Spring Boot (singleton, prototype, request…)<br>• Cần khởi tạo tài nguyên (DB connection, cache, thread pool)<br>• Cần dọn dẹp khi tắt app (close connection, clear cache) | Spring quản lý toàn bộ quá trình tạo → sử dụng → hủy bean   | Có **11 bước chính** (singleton) – prototype thì ngắn hơn (không có destroy)                                                    |

### Vòng đời Bean chi tiết (singleton – phổ biến nhất 2025)

| Bước | Tên bước / Annotation / Interface                          | Spring làm gì?                                                                 | Ví dụ thực tế 2025 (ngân hàng/Shopee)                                                                 |
|------|------------------------------------------------------------|--------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| 1    | **Instantiate**                                            | Spring gọi constructor (constructor injection)                                 | `new TransferService(accountRepo, gateway)`                                                   |
| 2    | **Populate properties**                                    | Inject các dependency còn lại (@Value, setter injection nếu có)                | Gán `@Value("${app.timeout}")`                                                                 |
| 3    | **BeanNameAware.setBeanName()**                            | Nếu bean implement BeanNameAware → set tên bean                                | Hiếm dùng                                                                                     |
| 4    | **BeanFactoryAware.setBeanFactory()**                      | Set BeanFactory                                                                | Hiếm dùng                                                                                     |
| 5    | **ApplicationContextAware.setApplicationContext()**        | Set ApplicationContext                                                         | Thường dùng để lấy bean thủ công (không khuyến khích)                                          |
| 6    | **@PostConstruct** hoặc **InitializingBean.afterPropertiesSet()** | Gọi method init sau khi inject xong                                            | **Dùng nhiều nhất**: khởi tạo cache, load config, warm-up connection                          |
| 7    | **Custom init-method** (xml cũ hoặc @Bean(initMethod = ""))| Gọi method init được chỉ định                                                  | Ít dùng                                                                                       |
| 8    | **Bean sẵn sàng sử dụng**                                  | Bean được đưa vào container → có thể inject cho bean khác                      | Bình thường dùng service                                                                      |
| 9    | **@PreDestroy** hoặc **DisposableBean.destroy()**          | Khi shutdown app → gọi method destroy trước khi hủy bean                        | **Dùng nhiều nhất**: close DB connection, clear cache, shutdown thread pool                   |
| 10   | **Custom destroy-method** (@Bean(destroyMethod = ""))      | Gọi method destroy được chỉ định                                               | Ít dùng                                                                                       |
| 11   | **Destroy**                                                | Hủy bean hoàn toàn                                                              | Spring dọn rác                                                                                |

### Ví dụ thực tế 2025 

```java
@Service
@RequiredArgsConstructor
public class PaymentGatewayService {

    private final AppConfig appConfig;
    private CloseableHttpClient httpClient;   // cần init + destroy

    @PostConstruct                    // ← Bước 6 – init sau khi inject
    private void init() {
        httpClient = HttpClients.custom()
            .setConnectionManager(PoolingHttpClientConnectionManagerBuilder.create()
                .setMaxConnTotal(100)
                .build())
            .build();
        log.info("HTTP Client initialized with pool 100");
    }

    @PreDestroy                       // ← Bước 9 – destroy khi tắt app
    private void destroy() {
        if (httpClient != null) {
            try {
                httpClient.close();       // đóng connection pool
                log.info("HTTP Client closed gracefully");
            } catch (IOException e) {
                log.error("Error closing HTTP Client", e);
            }
        }
    }
}
```

### So sánh các cách init/destroy phổ biến 2025

| Cách                              | Ưu điểm                                                                 | Nhược điểm                                      | Đánh giá 2025 |
|-----------------------------------|-------------------------------------------------------------------------|-------------------------------------------------|---------------|
| **@PostConstruct / @PreDestroy**  | Chuẩn nhất, dễ đọc, Spring Boot khuyến khích mạnh                       | Không có                                            | 10/10 – BẮT BUỘC dùng |
| **InitializingBean / DisposableBean** | Cũ, vẫn chạy                                                             | Làm bean phụ thuộc Spring interface → khó test   | 0/10 – CẤM dùng |
| **@Bean(initMethod/destroyMethod)** | Linh hoạt cho bean bên thứ 3                                            | Dài dòng                                        | 5/10 – dùng khi cần |


“Bean lifecycle trong Spring có 11 bước chính với singleton: từ instantiate → inject dependency → @PostConstruct → sẵn sàng sử dụng → @PreDestroy khi shutdown → destroy.  
Hiện nay 2025, **chỉ dùng @PostConstruct và @PreDestroy** để init/destroy – dùng để khởi tạo connection pool, cache, hoặc dọn dẹp tài nguyên khi tắt app.  
InitializingBean và DisposableBean đã lỗi thời và không nên dùng vì làm bean phụ thuộc Spring.”

**Câu thần chú dễ nhớ:**

> **“Sinh bean: constructor → inject → @PostConstruct**  
> **Chết bean: @PreDestroy → destroy”**

## 8.@Configuration và @Bean khác gì nhau?

| Annotation       | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Vai trò chính                                               | So sánh / Lưu ý quan trọng / Best practice 2025                                                                                         |
|------------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **@Configuration** | “Đánh dấu class này chứa các @Bean method – Spring sẽ quản lý bean từ đây” | • Cấu hình bean phức tạp hoặc bean của bên thứ 3 (RestTemplate, DataSource, ObjectMapper, PasswordEncoder, KafkaTemplate…)<br>• Cấu hình conditional (@Profile, @Conditional)<br>• Cấu hình nhiều bean cùng loại | Class chứa **factory method** tạo bean                      | • Là **@Component** chuyên biệt<br>• Spring dùng **CGLIB proxy** class này để hỗ trợ **@Bean method call nhau** (không tạo bean mới mỗi lần) |
| **@Bean**        | “Method này trả về một object – Spring sẽ biến object đó thành bean” | • Trong @Configuration class<br>• Tạo bean thủ công (cấu hình phức tạp, cần logic khởi tạo)                                   | **Factory method** tạo và trả về bean                       | • Chỉ có tác dụng đầy đủ khi nằm trong @Configuration<br>• Nếu để trong @Component thông thường → mỗi lần gọi method → object mới (không phải singleton) |

### So sánh siêu dễ nhớ 

| Tiêu chí                       | @Configuration                                   | @Bean                                             |
|--------------------------------|--------------------------------------------------|---------------------------------------------------|
| Là annotation đánh dấu ở đâu?  | Trên **class**                                   | Trên **method**                                   |
| Mục đích                       | Nói với Spring: “Class này chứa các factory method tạo bean” | Nói với Spring: “Object mà method này trả về là một bean” |
| Có phải là bean không?         | Có (vì kế thừa @Component)                       | Không – chỉ method trả về bean                    |
| Proxy (CGLIB)                  | Có – để hỗ trợ @Bean method call nhau            | Không                                             |
| Method call nhau trong class   | Trả về **cùng 1 bean singleton**                 | Nếu không có @Configuration → **tạo mới mỗi lần** |
| Dùng trong thực tế 2025        | Luôn dùng khi cần nhiều @Bean                    | Luôn dùng trong @Configuration                    |

### Ví dụ thực tế 2025 – minh hoạ sự khác biệt quan trọng nhất

```java
// CÓ @Configuration → CHUẨN (được proxy)
@Configuration
@RequiredArgsConstructor
public class AppConfig {

    private final AppProperties props;   // từ @ConfigurationProperties

    @Bean
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }

    @Bean
    public PaymentGateway paymentGateway() {
        return new PaymentGateway(restTemplate(), props.getGatewayUrl()); 
        // ← gọi restTemplate() → Spring trả về CÙNG 1 bean singleton
    }
}

// KHÔNG có @Configuration → SAI (không được proxy)
@Component   // ← chỉ là @Component thường
public class BadConfig {

    @Bean
    public RestTemplate restTemplate() { return new RestTemplate(); }

    @Bean
    public PaymentGateway paymentGateway() {
        return new PaymentGateway(restTemplate(), "url");
        // ← gọi restTemplate() → tạo object MỚI mỗi lần → không phải singleton → lãng phí + bug
    }
}
```


“@Configuration đánh dấu class chứa các @Bean method và được Spring proxy bằng CGLIB để khi các @Bean method gọi lẫn nhau thì vẫn trả về cùng một singleton bean.  
@Bean đánh dấu method trả về một object mà Spring sẽ quản lý làm bean.  
Quan trọng nhất: **@Bean phải nằm trong @Configuration**, nếu để trong @Component thông thường thì mỗi lần gọi method sẽ tạo object mới – vi phạm singleton và gây lãng phí tài nguyên.”

**Câu thần chú dễ nhớ:**

> **“@Configuration = nhà máy có proxy**  
> **@Bean = công nhân sản xuất bean**  
> **Không có nhà máy proxy → công nhân làm việc riêng lẻ, mỗi lần gọi là sản xuất mới!”**


## 9. AOP là gì? JoinPoint, Advice, PointCut?

| Khái niệm       | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Vai trò chính                                               | So sánh / Lưu ý quan trọng / Best practice 2025                                                                                         |
|-----------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **AOP (Aspect-Oriented Programming)** | “Lập trình theo khía cạnh – tách riêng các concern ngang (cross-cutting) như logging, security, transaction ra khỏi business logic” | • Logging mọi method call<br>• @Transactional<br>• Security (@PreAuthorize, @Secured)<br>• Auditing, caching, retry, metrics<br>• Exception handling tập trung | Tách biệt code **ngang** (không thuộc business) để code chính sạch hơn | Không thay thế OOP mà **bổ sung** cho OOP<br>Spring AOP dùng **proxy** (CGLIB/JDK dynamic) → chỉ hoạt động trên bean Spring            |
| **JoinPoint**   | “Điểm có thể chèn code AOP – thường là một method execution”    | Mọi nơi bạn muốn “chen ngang” (method call, field get/set, constructor…) – nhưng Spring AOP chủ yếu dùng method execution         | Là **vị trí cụ thể** mà Advice có thể được áp dụng          | Spring AOP chỉ hỗ trợ **method execution** JoinPoint<br>AspectJ hỗ trợ nhiều hơn (field, constructor…)                                |
| **Pointcut**    | “Biểu thức chọn ra những JoinPoint nào sẽ được áp dụng Advice” | • `@Pointcut("execution(* com.example.service.*.*(..))")`<br>• `@Pointcut("@annotation(Transactional)")`                          | Là **bộ lọc** chọn JoinPoint                               | Dùng biểu thức AspectJ: execution, @annotation, within, args, this, target…<br>Đặt trong @Pointcut để tái sử dụng                   |
| **Advice**      | “Code sẽ được chèn vào JoinPoint – hành động thực thi”          | • @Before, @After, @AfterReturning, @AfterThrowing, @Around<br>• Logging, security check, transaction commit/rollback             | Là **hành động** (code) được thực thi tại Pointcut          | 5 loại chính: Before, After, AfterReturning, AfterThrowing, Around (@Around mạnh nhất, dùng nhiều nhất)                             |

### 5 loại Advice phổ biến nhất 2025

| Loại Advice            | Khi nào chạy?                                           | Dùng khi nào (thực tế)                                                                 | Ví dụ thực tế 2025                           |
|------------------------|---------------------------------------------------------|----------------------------------------------------------------------------------------|---------------------------------------------|
| **@Before**            | Trước khi method chạy                                   | Kiểm tra security, logging input                                                       | `@PreAuthorize`, log request                |
| **@After**             | Sau khi method chạy (dù thành công hay exception)       | Cleanup tài nguyên                                                                     | Ít dùng                                     |
| **@AfterReturning**    | Sau khi method chạy thành công                          | Log kết quả, audit thành công                                                          | Audit log                                   |
| **@AfterThrowing**     | Khi method throw exception                              | Xử lý exception tập trung, convert exception                                           | Global exception handling                   |
| **@Around**            | Bao quanh method (trước + sau + control flow)           | **Dùng nhiều nhất**: transaction, caching, retry, metrics, logging thời gian chạy    | `@Transactional`, Caffeine cache, Resilience4j retry |

### Ví dụ thực tế AOP 2025 (ngân hàng/Shopee)

```java
@Aspect
@Component
@RequiredArgsConstructor
public class LoggingAspect {

    private final ObjectMapper mapper;   // log JSON đẹp

    @Around("@annotation(Loggable)")   // Pointcut: method có @Loggable
    public Object logAround(ProceedingJoinPoint joinPoint) throws Throwable {   // Advice @Around
        String methodName = joinPoint.getSignature().toShortString();
        Object[] args = joinPoint.getArgs();

        log.info(">>> START {} - args: {}", methodName, mapper.writeValueAsString(args));

        long start = System.nanoTime();
        try {
            Object result = joinPoint.proceed();   // thực thi method thật (JoinPoint)
            long time = System.nanoTime() - start;
            log.info("<<< END {} - time: {}ms - result: {}", methodName, time/1_000_000, mapper.writeValueAsString(result));
            return result;
        } catch (Throwable ex) {
            log.error("!!! ERROR {} - exception: {}", methodName, ex.getMessage());
            throw ex;
        }
    }
}

// Dùng trên method cần log
@Loggable
public void transfer(...) { ... }
```


“AOP là lập trình theo khía cạnh – tách các concern ngang như logging, transaction, security ra khỏi business logic.  
JoinPoint là vị trí có thể chèn code (thường là method execution).  
Pointcut là biểu thức chọn ra những JoinPoint nào sẽ áp dụng.  
Advice là code thực thi tại Pointcut – có 5 loại, phổ biến nhất là @Around dùng cho transaction, caching, logging thời gian.  
Spring AOP dùng proxy nên chỉ hoạt động trên bean và method public.”

**Câu thần chú dễ nhớ:**

> **“AOP = Pointcut chọn JoinPoint + Advice chèn code”**  
> **“@Around = vua của Advice – bao quanh method, control hết”**

