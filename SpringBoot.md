## 1.Spring Boot Starter là gì?

| Khái niệm                  | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Vai trò chính                                               | So sánh / Lưu ý quan trọng / Best practice 2025                                                                                         |
|----------------------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **Spring Boot Starter**    | “Gói dependency ‘có sẵn’ chứa tất cả thư viện cần thiết để bật một tính năng trong Spring Boot” | • Thêm Web (`starter-web`)<br>• Thêm Data JPA (`starter-data-jpa`)<br>• Thêm Security (`starter-security`)<br>• Thêm Actuator, Test, Validation, Cache, Mail, Kafka, Redis… | **Auto-configuration** + **dependency management** cho một tính năng cụ thể | Là **cách nhanh nhất** để thêm tính năng mà không phải tự chọn version thư viện → tránh “dependency hell”                             |

### Spring Boot Starter hoạt động thế nào?

Khi bạn thêm một starter vào `pom.xml` hoặc `build.gradle`:

1. **Dependency management**: Starter kéo theo tất cả các thư viện cần thiết với **version tương thích** (BOM – Bill of Materials).
2. **Auto-configuration**: Spring Boot tự động scan và bật các `@Configuration` class tương ứng (nếu thấy class liên quan trên classpath).
3. **Bean tự động tạo**: Ví dụ `starter-web` → tự tạo `DispatcherServlet`, `Tomcat embedded`, `ObjectMapper`…

### Các Starter phổ biến nhất 2025 (phải nhớ)

| Starter                                | Tính năng bật                                                                 | Thư viện chính kéo theo                                                                 | Dùng khi nào (thực tế) |
|----------------------------------------|-------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|-----------------------|
| `spring-boot-starter-web`              | Web MVC + Tomcat embedded                                                     | spring-web, spring-webmvc, jackson, tomcat                                       | REST API, MVC         |
| `spring-boot-starter-webflux`          | Reactive web (Netty)                                                          | spring-webflux, reactor-netty                                                    | Reactive API          |
| `spring-boot-starter-data-jpa`         | JPA + Hibernate                                                               | spring-data-jpa, hibernate, spring-orm                                           | Database relational   |
| `spring-boot-starter-data-mongodb`     | MongoDB                                                                       | spring-data-mongodb                                                              | NoSQL Mongo           |
| `spring-boot-starter-security`         | Spring Security                                                               | spring-security-core, spring-security-web                                        | Authentication/Authorization |
| `spring-boot-starter-actuator`         | Monitoring (health, metrics, info…)                                           | micrometer, actuator                                                             | Production monitoring |
| `spring-boot-starter-test`             | JUnit 5, Mockito, AssertJ, Spring Test                                        | junit-jupiter, mockito, spring-test                                              | Unit/Integration test |
| `spring-boot-starter-validation`      | Bean Validation (Jakarta Validation)                                          | hibernate-validator                                                              | Validate @Valid       |
| `spring-boot-starter-cache`            | Cache abstraction (Caffeine mặc định)                                         | spring-cache, caffeine                                                           | Cache local           |
| `spring-boot-starter-mail`             | Gửi email                                                                     | spring-email, jakarta-mail                                                       | Gửi mail              |
| `spring-boot-starter-thymeleaf`        | Template engine Thymeleaf                                                     | thymeleaf                                                                        | Server-side HTML      |

### Ví dụ thực tế pom.xml 2025 (Spring Boot 3)

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>        <!-- Web + Tomcat + Jackson -->
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>   <!-- JPA + Hibernate -->
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>   <!-- Security -->
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-actuator</artifactId>   <!-- Monitoring -->
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

→ Chỉ cần thêm 5 starter này là bạn có một REST API đầy đủ với DB, security, monitoring!


“Spring Boot Starter là gói dependency chứa tất cả thư viện cần thiết + auto-configuration cho một tính năng cụ thể.  
Khi thêm starter vào classpath, Spring Boot tự động cấu hình các bean cần thiết (ví dụ starter-web tự tạo Tomcat, DispatcherServlet).  
Đây là lý do Spring Boot ‘convention over configuration’ – chỉ cần thêm starter là có ngay tính năng mà không cần viết config dài dòng.”

**Câu thần chú dễ nhớ:**

> **“Starter = Dependency đúng version + Auto-configuration tự động”**  
> **“Thêm starter-web → có web app ngay, không cần config Tomcat!”**

## 2.@SpringBootApplication gồm những gì?

| Khái niệm                  | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Vai trò chính                                               | So sánh / Lưu ý quan trọng / Best practice 2025                                                                                         |
|----------------------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **@SpringBootApplication** | “Annotation thần thánh – bật toàn bộ tính năng Spring Boot chỉ bằng 1 dòng” | • Mọi class main của dự án Spring Boot (99.9% dự án)<br>• Class khởi động ứng dụng                                                                 | Là **composite annotation** gồm 3 annotation chính          | Kế thừa và bật **@Configuration + @EnableAutoConfiguration + @ComponentScan**<br>Đặt trên class có method main                       |

### @SpringBootApplication gồm những annotation nào?

@SpringBootApplication là **meta-annotation** (annotation gộp) gồm đúng **3 annotation chính** sau:

| Annotation trong @SpringBootApplication | Ý nghĩa chi tiết (1 câu dễ nhớ)                                                                 | Tác dụng thực tế 2025                                                                 |
|-----------------------------------------|-------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| **@Configuration**                      | “Class này chứa @Bean method”                                                                   | Cho phép định nghĩa bean bằng @Bean trong class này                                   |
| **@EnableAutoConfiguration**            | “Spring Boot ơi, tự động cấu hình dựa trên các starter trong classpath”                         | **Quan trọng nhất** – tự động bật Tomcat, JPA, Security, Actuator… dựa trên dependency |
| **@ComponentScan**                      | “Scan các package để tìm @Component, @Service, @Repository, @Controller…”                       | Tự động đăng ký bean từ các package con (mặc định scan từ package của class này)     |

### Code minh hoạ thực tế 2025

```java
@SpringBootApplication   // ← 1 dòng này thay thế 3 dòng dưới
// equivalent to:
// @Configuration
// @EnableAutoConfiguration
// @ComponentScan
public class MyApplication {

    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}
```

Nếu không dùng @SpringBootApplication → phải viết dài thế này (không ai làm):

```java
@Configuration
@EnableAutoConfiguration
@ComponentScan(basePackages = "com.example.myapp")
public class MyApplication { ... }
```

### Lưu ý quan trọng khi dùng @SpringBootApplication 2025

| Lưu ý                                      | Hậu quả nếu sai                                                                 | Best practice 2025 |
|--------------------------------------------|---------------------------------------------------------------------------------|--------------------|
| Đặt trên class có **method main**          | Không chạy được                                                                 | Bắt buộc           |
| Package của class này là **root package**  | Bean ở package con không được scan                                              | Đặt ở package gốc (com.example) |
| Có thể custom **@ComponentScan**           | Ví dụ: `@SpringBootApplication(scanBasePackages = {"com.example.service", "com.external"})` | Dùng khi có nhiều module |
| Có thể exclude auto-configuration          | `@SpringBootApplication(exclude = {DataSourceAutoConfiguration.class})`        | Dùng khi không muốn bật DB tự động |

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (15 giây)

“@SpringBootApplication là composite annotation gồm 3 thứ chính:  
1. @Configuration – cho phép định nghĩa @Bean  
2. @EnableAutoConfiguration – bật auto-configuration dựa trên starter trong classpath (Tomcat, JPA, Security…)  
3. @ComponentScan – tự động scan và đăng ký bean từ package hiện tại và các package con.  

Đây là annotation bắt buộc đặt trên class main – chỉ 1 dòng mà bật toàn bộ magic của Spring Boot.”

**Câu thần chú dễ nhớ:**

> **“@SpringBootApplication = @Configuration + @EnableAutoConfiguration + @ComponentScan”**  
> **“1 annotation thay 3 – bật Spring Boot chỉ trong 1 giây!”**

## 3.AutoConfiguration hoạt động thế nào?

| Khái niệm                  | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Vai trò chính                                               | So sánh / Lưu ý quan trọng / Best practice 2025                                                                                         |
|----------------------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **AutoConfiguration**      | “Spring Boot tự động cấu hình các bean dựa trên những gì có trong classpath và properties” | • Khi thêm bất kỳ `spring-boot-starter-*` nào<br>• Khi chạy `@SpringBootApplication`<br>• Khi không muốn viết config dài dòng (Tomcat, DataSource, ObjectMapper, Security…) | **Magic lớn nhất** của Spring Boot – “convention over configuration” | Được bật bởi `@EnableAutoConfiguration` (nằm trong `@SpringBootApplication`)<br>Hàng trăm class `@Configuration` có `@Conditional...` |

### AutoConfiguration hoạt động thế nào? – 5 bước chi tiết (2025)

| Bước | Spring Boot làm gì?                                                                 | Chi tiết kỹ thuật                                                                 |
|------|-------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| 1    | **Scan classpath** khi khởi động                                                   | Kiểm tra có những thư viện nào trên classpath (tomcat, hibernate, jackson, redis…) |
| 2    | **Load file META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports** (Spring Boot 3+) hoặc `spring.factories` (cũ) | File này liệt kê tất cả các class AutoConfiguration có sẵn (khoảng 200–300 class) |
| 3    | **Sort theo @AutoConfiguration(after/before)**                              | Đảm bảo thứ tự đúng (ví dụ DataSourceAutoConfiguration chạy trước JpaAutoConfiguration) |
| 4    | **Kiểm tra @Conditional**                                                          | Chỉ tạo bean nếu điều kiện đúng:<br>• `@ConditionalOnClass` (có class X không?)<br>• `@ConditionalOnMissingBean` (chưa có bean Y nào chưa?)<br>• `@ConditionalOnProperty` (property Z = true?)<br>• `@ConditionalOnWebApplication`, `@ConditionalOnSingleCandidate`… |
| 5    | **Tạo bean** nếu điều kiện thỏa mãn                                                | Ví dụ: thấy Tomcat trên classpath → tạo embedded Tomcat bean                      |

### Ví dụ thực tế 100% (DataSourceAutoConfiguration)

Khi bạn thêm `spring-boot-starter-data-jpa`:

1. Classpath có `javax.sql.DataSource` hoặc `jakarta.sql.DataSource` → `@ConditionalOnClass` thỏa mãn
2. Có `spring.datasource.url` trong `application.yml` → `@ConditionalOnProperty` thỏa mãn
3. Chưa có bean `DataSource` nào → `@ConditionalOnMissingBean` thỏa mãn
4. → Spring Boot tự tạo bean `DataSource` (HikariCP mặc định) + `EntityManagerFactory` + `TransactionManager`

→ Bạn **không cần viết 1 dòng config nào** mà vẫn có DB connection pool!

### Các @Conditional phổ biến nhất 2025

| @Conditional…                  | Kiểm tra gì?                                          | Ví dụ thực tế |
|--------------------------------|-------------------------------------------------------|---------------|
| `@ConditionalOnClass`          | Có class X trên classpath không?                      | Tomcat → bật web server |
| `@ConditionalOnMissingClass`   | Không có class X                                       | Không có Redis → không tạo RedisTemplate |
| `@ConditionalOnBean`           | Đã có bean type X chưa?                               | Có DataSource → tạo JdbcTemplate |
| `@ConditionalOnMissingBean`    | Chưa có bean type X                                   | Chưa có DataSource → tự tạo Hikari |
| `@ConditionalOnProperty`       | Property có giá trị đúng không?                       | `spring.cache.type=caffeine` → bật Caffeine |
| `@ConditionalOnWebApplication` | Là web app (MVC hay Reactive)?                        | Bật DispatcherServlet |

### Cách override/tắt AutoConfiguration

| Cách                                   | Ví dụ thực tế                                                                 |
|----------------------------------------|-------------------------------------------------------------------------------|
| **Exclude trong @SpringBootApplication** | `@SpringBootApplication(exclude = {DataSourceAutoConfiguration.class})`       |
| **Property tắt**                       | `spring.autoconfigure.exclude=org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration` |
| **Tự tạo bean**                        | Tạo bean `DataSource` thủ công → `@ConditionalOnMissingBean` không thỏa mãn → auto config bị bỏ qua |

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (20 giây)

“AutoConfiguration là cơ chế Spring Boot tự động tạo các bean dựa trên classpath và properties, nhờ hàng trăm class `@Configuration` có `@Conditional...`.  
Khi chạy `@SpringBootApplication`, Spring Boot scan file `AutoConfiguration.imports`, sort và chỉ tạo bean nếu điều kiện đúng (ví dụ có Tomcat → tạo embedded server, có Hikari → tạo DataSource).  
Đây là lý do chỉ cần thêm starter là có ngay tính năng mà không cần config thủ công.”

**Câu thần chú dễ nhớ:**

> **“AutoConfiguration = Nếu thấy thư viện X trên classpath + property đúng → tự tạo bean Y”**  
> **“Không cần viết config – Spring Boot tự làm hết!”**

## 4.Actuator dùng để làm gì?

### Actuator trong Spring Boot dùng để làm gì?  
→ **Actuator = “Bộ giám sát + điều khiển” ứng dụng Spring Boot khi đang chạy trong production**  
Nó giúp bạn **nhìn thấy bên trong** ứng dụng đang sống thế nào và **can thiệp** khi cần mà không phải restart.

| Nhóm tính năng                | Endpoint phổ biến nhất (2025)         | Dùng để làm gì (thực tế production)                                                                 |
|--------------------------------|----------------------------------------|------------------------------------------------------------------------------------------------------|
| **Health check**               | `/actuator/health`                     | Kubernetes, Docker, Load balancer kiểm tra app còn sống không (liveness + readiness probe)         |
| **Metrics**                    | `/actuator/metrics`                    | Prometheus + Grafana → vẽ biểu đồ CPU, RAM, thread, HTTP requests, DB connection pool…              |
| **Info**                       | `/actuator/info`                       | Hiển thị version, git commit, build time → biết đang chạy bản nào                                   |
| **Env & Config**               | `/actuator/env`, `/actuator/configprops`| Debug config, xem property nào đang được dùng, override từ đâu (application.yml, env var…)         |
| **Loggers**                    | `/actuator/loggers`                    | **Thay đổi log level runtime** mà không restart (debug production an toàn)                         |
| **Thread dump**                | `/actuator/threaddump`                 | Xem thread nào đang block, deadlock → debug performance                                             |
| **Heap dump**                  | `/actuator/heapdump`                   | Download file .hprof → mở Eclipse MAT tìm memory leak                                               |
| **Shutdown** (cần bật riêng)   | `/actuator/shutdown`                   | Graceful shutdown từ xa (thường dùng trong Kubernetes rolling update)                              |
| **Custom endpoint**            | Bạn tự viết                            | Ví dụ: `/actuator/business-metrics`, `/actuator/feature-toggle`                                     |

### Cấu hình tối thiểu để bật Actuator 2025 (Spring Boot 3)

```yaml
# application.yml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,loggers,threaddump,heapdump,prometheus   # bật những cái cần
  endpoint:
    health:
      show-details: always          # hiển thị DB, disk, redis status
    shutdown:
      enabled: true                 # bật shutdown (cẩn thận production!)
```

### Các endpoint “phải bật” trong production 2025

| Endpoint            | Bật không? | Lý do bắt buộc |
|---------------------|------------|----------------|
| `/actuator/health`  | Yes        | Kubernetes liveness/readiness probe |
| `/actuator/prometheus` | Yes     | Prometheus scrape metrics |
| `/actuator/info`    | Yes        | Biết version đang chạy |
| `/actuator/loggers` | Yes        | Debug production an toàn |
| `/actuator/metrics` | Yes        | Grafana dashboard |

### Ví dụ thực tế production 2025

```yaml
# application-prod.yml
management:
  endpoint:
    health:
      show-details: always
      probes:
        enabled: true                     # Kubernetes liveness/readiness
  endpoints:
    web:
      exposure:
        include: health,info,prometheus,loggers,threaddump,metrics
  metrics:
    export:
      prometheus:
        enabled: true
  info:
    git:
      mode: full                        # hiển thị git commit, branch
```

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (15 giây)

“Actuator là bộ giám sát và điều khiển runtime của Spring Boot.  
Nó cung cấp các endpoint như health, metrics (Prometheus), loggers (đổi log level không restart), threaddump, heapdump…  
Trong production 2025, bắt buộc bật health + prometheus + loggers để monitor bằng Grafana và debug nhanh mà không cần SSH vào server.”

**Câu thần chú dễ nhớ:**

> **“Actuator = con mắt + tay điều khiển của Spring Boot trong production”**

## 5.Cách cấu hình profile dev/test/prod.

### Cách cấu hình profile dev / test / prod trong Spring Boot (chuẩn 2025)

Spring Boot dùng **profile** để thay đổi cấu hình theo môi trường mà **không cần thay đổi code**.

| Khái niệm                  | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Vai trò chính                                               | Best practice / Lưu ý quan trọng 2025                                                                                         |
|----------------------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **Profile trong Spring Boot** | “Nhóm cấu hình riêng cho từng môi trường (dev, test, prod…)”   | • DB khác nhau (H2 dev, PostgreSQL prod)<br>• Log level (DEBUG dev, INFO prod)<br>• External API url (mock dev, real prod)<br>• Feature toggle | Tách biệt config theo môi trường                            | Dùng `application-{profile}.yml` + `spring.profiles.active` để bật                                                                 |

### 3 cách cấu hình profile phổ biến nhất 2025 (xếp theo độ dùng nhiều)

| Cách                                   | Cách thiết lập                                                                 | Ưu điểm                                                                 | Nhược điểm / Khi nào dùng |
|----------------------------------------|--------------------------------------------------------------------------------|-------------------------------------------------------------------------|--------------------------------|
| **1. File riêng (phổ biến nhất)**      | • `application.yml` (chung)<br>• `application-dev.yml`<br>• `application-test.yml`<br>• `application-prod.yml` | Dễ đọc, dễ quản lý bằng Git<br>IDE tự highlight profile đang active     | Nhiều file → dễ nhầm nếu không đặt tên chuẩn |
| **2. Property trong file chung**       | Trong `application.yml`:<br>```yaml
| **3. Environment variable / command line** | • `--spring.profiles.active=prod`<br>• `SPRING_PROFILES_ACTIVE=prod` (env var) | Linh hoạt nhất trong Docker/Kubernetes                          | Dễ override nhầm nếu không kiểm soát |

### Cấu trúc file chuẩn 2025 (ngân hàng/Shopee/VPBank)

```
src/main/resources/
├── application.yml              # config chung (log level, server port...)
├── application-dev.yml          # DB H2, log DEBUG, mock API
├── application-test.yml         # DB H2, test properties
└── application-prod.yml         # DB PostgreSQL/Oracle, log INFO, real API, security chặt
```

### Ví dụ thực tế application.yml + profile

```yaml
# application.yml (chung cho mọi môi trường)
server:
  port: 8080

logging:
  level:
    com.example: INFO   # sẽ bị override bởi profile

app:
  feature:
    new-payment: false  # default off
```

```yaml
# application-dev.yml
spring:
  datasource:
    url: jdbc:h2:mem:testdb
    driver-class-name: org.h2.Driver
  jpa:
    show-sql: true
    hibernate:
      ddl-auto: create-drop

logging:
  level:
    com.example: DEBUG
    org.springframework: DEBUG

app:
  feature:
    new-payment: true   # bật feature mới chỉ ở dev
```

```yaml
# application-prod.yml
spring:
  datasource:
    url: jdbc:postgresql://prod-db:5432/myapp
    username: ${DB_USER}
    password: ${DB_PASS}
    hikari:
      maximum-pool-size: 50

logging:
  level:
    root: INFO
    com.example: WARN

app:
  feature:
    new-payment: true   # bật ở prod sau khi test ổn
```

### Cách bật profile thực tế 2025

| Môi trường          | Cách bật profile                                                                 |
|---------------------|----------------------------------------------------------------------------------|
| **Local dev**       | IDE: Run Configuration → `--spring.profiles.active=dev`                          |
| **Test**            | `@SpringBootTest` hoặc `mvn test -Dspring.profiles.active=test`                   |
| **Docker**          | `ENV SPRING_PROFILES_ACTIVE=prod` trong Dockerfile                               |
| **Kubernetes**      | ```yaml<br>env:<br>  - name: SPRING_PROFILES_ACTIVE<br>    value: prod<br>```    |
| **Command line**    | `java -jar myapp.jar --spring.profiles.active=prod`                              |

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (15 giây)

“Spring Boot dùng profile để tách config theo môi trường bằng file `application-{profile}.yml` hoặc property `spring.profiles.active`.  
Cách chuẩn nhất là tạo file riêng cho dev/test/prod, config chung trong `application.yml`.  
Bật profile bằng env var hoặc command line – đặc biệt quan trọng trong Docker/Kubernetes để không commit config prod vào code.”

**Câu thần chú dễ nhớ:**

> **“Một code base – nhiều môi trường: dev file riêng, prod env var!”**

## 6.@ConfigurationProperties dùng khi nào?

| Khái niệm                        | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Vai trò chính                                               | So sánh / Lưu ý quan trọng / Best practice 2025                                                                                         |
|----------------------------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **@ConfigurationProperties**     | “Tự động map toàn bộ các property có prefix chung trong application.yml vào một POJO” | • Config DB, Redis, Kafka, external API url/key<br>• Feature toggle<br>• Thread pool size, timeout, retry<br>• Tất cả config có prefix (ví dụ `app.payment.vietcombank.`, `spring.datasource.hikari.`) | Bind **nhóm** property vào một object Java                  | Là cách **chuẩn nhất và duy nhất** để quản lý config có cấu trúc trong Spring Boot 3 + Java 21                                           |

### Khi nào **bắt buộc** phải dùng @ConfigurationProperties?

| Tình huống thực tế 2025 (ngân hàng/Shopee/VPBank)                 | Nếu không dùng @ConfigurationProperties → hậu quả                                   | Dùng @ConfigurationProperties → lợi ích                              |
|-------------------------------------------------------------------|-------------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| Config nhiều ngân hàng (VCB, TCB, BIDV…)                          | `@Value("${app.vcb.url}")`, `@Value("${app.tcb.url}")`… → 50 dòng lộn xộn           | Một class `BankProperties` chứa Map<String, GatewayConfig>           |
| Cấu hình connection pool, timeout, retry                         | Rải rác `@Value` khắp nơi → khó đọc, khó validate                                   | `HikariConfig`, `RetryConfig` → type-safe, có validation              |
| Feature toggle phức tạp                                           | `@Value("${feature.new-payment:false}")` → boolean rải rác                         | `FeatureToggleProperties` → gom hết, dễ bật/tắt tập trung             |
| Config external service (Kafka, Redis, SMTP, OAuth2…)            | `@Value` lung tung → dễ sai tên property                                            | `KafkaProperties`, `RedisProperties` → có sẵn của Spring Boot         |
| Muốn validate config (không null, positive, pattern…)            | Không có validation → sai config mới biết khi runtime                               | Dùng với `jakarta.validation` hoặc `hibernate-validator`             |

### Ví dụ thực tế chuẩn 2025 (ngân hàng)

```java
// 1. File config
@ConfigurationProperties(prefix = "app.bank")
@Validated                                 // bật validation
public record BankProperties(              // record Java 21 – immutable + ngắn gọn

    @NotBlank String defaultGateway,

    Map<String, GatewayConfig> gateways,

    RetryConfig retry,

    TimeoutConfig timeout

) { }

public record GatewayConfig(
    @NotBlank String url,
    @NotBlank String username,
    String password,                       // có thể null
    boolean enabled = true
) { }

public record RetryConfig(
    @Min(1) int maxAttempts,
    @Positive long backoffMs
) { }
```

```yaml
# application-prod.yml
app:
  bank:
    default-gateway: vcb
    retry:
      max-attempts: 5
      backoff-ms: 1000
    timeout:
      connect: 5000
      read: 10000
    gateways:
      vcb:
        url: https://api.vietcombank.com.vn
        username: prod_user
        password: ${VCB_PASS}
        enabled: true
      tcb:
        url: https://api.techcombank.com.vn
        username: prod_user
        enabled: false
```

```java
// 2. Sử dụng – cực sạch
@Service
@RequiredArgsConstructor
public class PaymentService {

    private final BankProperties bankProps;   // toàn bộ config ngân hàng ở đây

    public void pay() {
        GatewayConfig gateway = bankProps.gateways()
            .getOrDefault(bankProps.defaultGateway(), fallback);
        // dùng gateway.url(), gateway.username()…
    }
}
```

### So sánh @ConfigurationProperties vs @Value

| Tiêu chí                          | @Value                                          | @ConfigurationProperties                          |
|-----------------------------------|-------------------------------------------------|---------------------------------------------------|
| Map nhóm property                 | Không – chỉ từng cái                            | Có – cả prefix                                    |
| Type-safe                         | Không (String → phải parse tay)                 | Có (record/class)                                 |
| Validation (@NotNull, @Positive…) | Không                                           | Có                                                |
| Immutable                         | Không                                           | Có (dùng record)                                  |
| Reload runtime (Actuator + @RefreshScope) | Không dễ                                        | Có                                                |
| Đánh giá 2025                     | Chỉ dùng cho config đơn lẻ, ít quan trọng       | **BẮT BUỘC** dùng cho mọi config có prefix        |

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (15 giây)

“@ConfigurationProperties dùng để bind toàn bộ nhóm property có prefix chung vào một POJO/record – là cách **duy nhất chuẩn** để quản lý config có cấu trúc trong Spring Boot hiện đại.  
Nó type-safe, hỗ trợ validation, immutable và dễ reload runtime.  
Từ Spring Boot 3 + Java 21, **ai còn dùng @Value cho config phức tạp là bad smell nặng, phải refactor ngay sang @ConfigurationProperties**.”

**Câu thần chú 2025:**

> **“Có prefix → phải dùng @ConfigurationProperties (record + @Validated)”**

## 7.CORS là gì? Cách enable?

### CORS là gì? – Giải thích siêu dễ hiểu (2025)

**CORS (Cross-Origin Resource Sharing)** = “Cơ chế bảo mật của browser – chỉ cho phép website A gọi API của website B nếu B **cho phép**”.

**Ví dụ thực tế dễ hiểu nhất:**
- Frontend của bạn chạy ở `https://myapp.com` (origin A)
- Backend API chạy ở `https://api.myapp.com` (origin B khác port/subdomain)
- Browser sẽ **block** request từ frontend đến backend nếu backend **không bật CORS**.

Nếu không bật CORS → browser console hiện lỗi kinh điển:
```
Access to XMLHttpRequest at 'https://api.myapp.com/...' from origin 'https://myapp.com' has been blocked by CORS policy
```

### Các thành phần chính của CORS

| Thành phần                  | Ý nghĩa                                                                 | Ví dụ thực tế |
|-----------------------------|-------------------------------------------------------------------------|---------------|
| **Origin**                  | Nguồn gửi request (protocol + host + port)                              | `https://myapp.com:3000` |
| **Preflight request**       | Browser gửi OPTIONS trước để hỏi “có được phép không?”                  | Khi dùng method POST/PUT/DELETE hoặc header custom |
| **Access-Control-Allow-Origin** | Backend trả về: cho phép origin nào                                    | `*` hoặc `https://myapp.com` |
| **Access-Control-Allow-Methods** | Cho phép method nào (GET, POST, PUT…)                                  | `GET, POST, PUT, DELETE` |
| **Access-Control-Allow-Headers** | Cho phép header nào (Authorization, Content-Type…)                     | `Authorization, Content-Type` |
| **Access-Control-Allow-Credentials** | Cho phép gửi cookie/credential                                         | `true` (nếu cần login) |

### Cách enable CORS trong Spring Boot (chuẩn 2025)

Có **3 cách** từ đơn giản đến chi tiết (xếp theo độ dùng nhiều):

| Cách                               | Code ví dụ 2025 (chuẩn tech lead)                                                                 | Khi nào dùng?                                                                 | Đánh giá |
|------------------------------------|---------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|----------|
| **1. Global (toàn ứng dụng – dùng nhiều nhất)** | ```java:disable-run
| **2. @CrossOrigin trên Controller** | ```java<br>@RestController<br>@CrossOrigin(origins = "https://myapp.com", allowCredentials = "true")<br>public class UserController { ... }<br>```<br>Hoặc trên method cụ thể | Dev hoặc API nhỏ                                                              | 8/10 – nhanh nhưng không linh hoạt |
| **3. WebMvcConfigurer (cũ hơn)**   | ```java<br>@Configuration<br>public class WebConfig implements WebMvcConfigurer {<br>    @Override<br>    public void addCorsMappings(CorsRegistry registry) {<br>        registry.addMapping("/**")<br>                .allowedOriginPatterns("*")<br>                .allowedMethods("*")<br>                .allowCredentials(true);<br>    }<br>}<br>``` | Dự án cũ hoặc cần tùy chỉnh theo path                                          | 7/10 – ít dùng hơn cách 1 |

### Best practice CORS production 2025

| Quy tắc vàng                               | Lý do                                                                 |
|--------------------------------------------|-----------------------------------------------------------------------|
| **Không dùng `allowedOrigins("*")`**       | Bảo mật – dễ bị CSRF nếu kết hợp credentials                          |
| Dùng **allowedOriginPatterns("https://*.myapp.com")** | Linh hoạt subdomain                                                   |
| Nếu cần cookie → `allowCredentials(true)` + origin cụ thể          | Không dùng * với credentials                                          |
| Bật **preflight cache** bằng `maxAge(3600)` | Giảm OPTIONS request                                                  |

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (15 giây)

“CORS là cơ chế browser block request cross-origin nếu backend không cho phép.  
Trong Spring Boot, cách chuẩn nhất là global config bằng `CorsConfigurationSource` bean – dùng `allowedOriginPatterns` thay vì `*` và `allowCredentials(true)` nếu cần cookie.  
Không dùng `@CrossOrigin("*")` trong production vì rủi ro bảo mật.”

**Câu thần chú dễ nhớ:**

> **“CORS = Browser bảo vệ, backend phải bật bằng Access-Control-Allow-* headers”**  
> **“Production: global config + origin patterns + credentials cẩn thận!”**

## 8. application.properties và application.yml khác nhau thế nào?

| Khái niệm                          | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Vai trò chính                                               | So sánh / Lưu ý quan trọng / Best practice 2025                                                                                         |
|------------------------------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **application.properties**         | “File config dạng key=value cổ điển, đơn giản”                 | • Dự án cũ/legacy<br>• Config ít, đơn giản<br>• Team quen Java Properties<br>• Config Spring Boot mặc định (nếu không có yml)      | File config **mặc định** của Spring Boot                    | Dễ đọc với config phẳng, không hỗ trợ cấu trúc lồng nhau tốt                                                                   |
| **application.yml** (YAML)         | “File config dạng cấu trúc cây, dễ đọc, hỗ trợ list/map”       | • 99% dự án mới Spring Boot 3 + Java 21<br>• Config phức tạp, nhiều tầng lồng (DB, cache, external API, feature toggle)<br>• Multi-profile | File config **được dùng nhiều nhất** hiện nay               | YAML dễ đọc hơn, hỗ trợ list, map, multi-line, comment tốt hơn<br>Nhược điểm: nhạy cảm với khoảng trắng (indent)                     |

### So sánh trực quan siêu dễ nhớ (phỏng vấn 15 giây là xong)

| Tiêu chí                          | application.properties                                      | application.yml                                              |
|-----------------------------------|-------------------------------------------------------------|--------------------------------------------------------------|
| Cú pháp                           | `key=value`                                                 | Cấu trúc cây với indent (2 spaces)                           |
| Hỗ trợ cấu trúc lồng nhau         | Khó (dùng dấu chấm: `app.bank.vcb.url=...`)                 | Dễ dàng, rõ ràng                                             |
| Hỗ trợ list/map                   | Khó đọc (`app.users[0].name=...`)                           | Rất đẹp (`users: - name: A`)                                 |
| Multi-line string                 | Không hỗ trợ tốt                                            | Hỗ trợ `|` hoặc `>`                                          |
| Comment                           | `# comment`                                                 | `# comment` (tương tự)                                       |
| Nhạy cảm với format               | Không – rất tha thứ                                         | Có – **indent sai → lỗi parse**                              |
| IDE support                       | Tốt                                                         | Xuất sắc (highlight, autocomplete, validation)               |
| Dùng trong thực tế 2025           | Chỉ còn dự án cũ hoặc config rất đơn giản                   | **99% dự án mới** – chuẩn senior/tech lead                   |
| Spring Boot ưu tiên               | Nếu có cả 2 file → **yml thắng**                            | Được ưu tiên cao hơn                                          |

### Ví dụ cùng một config – bạn thấy cái nào đẹp hơn?

| Config                               | application.properties (cùi)                                                                 | application.yml (đẹp 2025)                                                                 |
|--------------------------------------|----------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| DB + Cache + External API            | ```properties:disable-run

→ **yml đẹp hơn, dễ đọc hơn, dễ maintain hơn** rất nhiều!

### Best practice 2025 (ngân hàng/Shopee/VPBank)

| Quy tắc vàng                               | Lý do                                                                 |
|--------------------------------------------|-----------------------------------------------------------------------|
| **Luôn dùng application.yml**              | Dễ đọc, hỗ trợ cấu trúc phức tạp, IDE hỗ trợ tốt hơn                   |
| Dùng **application-{profile}.yml**         | Tách dev/test/prod rõ ràng                                            |
| Không mix properties + yml lung tung       | Spring Boot ưu tiên yml → properties có thể bị ignore                 |
| Indent đúng 2 spaces                       | Sai indent → lỗi parse khi khởi động                                  |
| Dùng **@ConfigurationProperties** với yml  | Bind config có prefix vào record/class → type-safe + validation       |

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (15 giây)

“application.properties và application.yml đều là file config của Spring Boot, khác nhau chủ yếu ở cú pháp: properties dạng key=value phẳng, yml dạng cấu trúc cây dễ đọc hơn.  
Từ Spring Boot hiện đại (2023–2025), **99% dự án dùng yml** vì hỗ trợ lồng nhau, list, map đẹp và dễ maintain hơn.  
Nếu có cả 2 file, yml sẽ override properties.”

**Câu thần chú dễ nhớ:**

> **“Properties = cũ, phẳng, đơn giản**  
> **YML = mới, đẹp, cấu trúc – dùng 99% dự án 2025!”**

```