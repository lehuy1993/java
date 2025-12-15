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

