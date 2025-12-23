## 1.Microservices là gì?

### Microservices là gì?

**Microservices** (hay còn gọi là kiến trúc vi dịch vụ) là một **kiến trúc phần mềm** trong đó ứng dụng được xây dựng dưới dạng **một tập hợp các dịch vụ nhỏ, độc lập** (microservices), mỗi dịch vụ:

- **Chạy riêng biệt** (có database riêng, deploy riêng)
- **Tập trung vào một chức năng kinh doanh cụ thể** (single responsibility)
- **Giao tiếp với nhau qua API nhẹ** (thường là REST, gRPC, hoặc message queue như Kafka/RabbitMQ)

**So sánh đơn giản**:
- **Monolithic** (kiến trúc truyền thống): Một ứng dụng lớn duy nhất, tất cả code nằm chung, deploy chung.
- **Microservices**: Nhiều ứng dụng nhỏ, mỗi cái làm một việc (User Service, Order Service, Payment Service…), deploy độc lập.

### Đặc điểm chính của Microservices (2025)

| Đặc điểm                  | Ý nghĩa                                                                 | Lợi ích thực tế |
|---------------------------|-------------------------------------------------------------------------|---------------|
| **Độc lập**               | Mỗi service có codebase, database, deploy riêng                        | Deploy một service không ảnh hưởng service khác |
| **Decentralized**         | Mỗi team tự chọn công nghệ (Java, Go, Python, Node.js…)                | Linh hoạt, phù hợp team lớn |
| **Giao tiếp**             | Qua API (REST/gRPC) hoặc message queue (Kafka/RabbitMQ)                | Asynchronous, fault-tolerant |
| **Database per service**  | Mỗi service có DB riêng (polyglot persistence)                         | Tránh bottleneck, dễ scale |
| **Deployment độc lập**    | CI/CD riêng cho từng service (Kubernetes, Docker)                      | Release nhanh, zero-downtime |

### Khi nào nên dùng Microservices? (2025)

| Dùng Microservices khi… | Dùng Monolith khi… |
|-------------------------|---------------------|
| Dự án lớn, team nhiều (> 10–20 người) | Dự án nhỏ, team nhỏ (< 10 người) |
| Cần scale riêng (Payment service chịu tải cao) | Tất cả chức năng tải tương đương |
| Muốn dùng nhiều công nghệ (Java + Go + Python) | Muốn phát triển nhanh, đơn giản |
| Độ tin cậy cao (một service crash không ảnh hưởng toàn hệ thống) | Dự án startup nhanh, MVP |
| Hệ thống ngân hàng, Shopee, Tiki, Netflix, Amazon… | Ứng dụng nội bộ đơn giản |

### Ví dụ thực tế 2025 (hệ thống ngân hàng)

| Service                  | Công nghệ                     | Database riêng | Giao tiếp |
|--------------------------|-------------------------------|----------------|-----------|
| User Service             | Spring Boot + Java 21         | PostgreSQL     | REST + Kafka |
| Account Service          | Spring Boot + Java 21         | PostgreSQL     | Kafka (event) |
| Payment Service          | Go (Gin)                      | MongoDB        | gRPC |
| Notification Service     | Node.js (NestJS)              | Redis + Kafka  | Kafka |

### Ưu & nhược điểm Microservices 2025

| Ưu điểm                                      | Nhược điểm                                      |
|----------------------------------------------|-------------------------------------------------|
| Scale độc lập (Payment scale 10x, User scale 2x) | Phức tạp hơn (distributed system) |
| Deploy nhanh, zero-downtime                  | Network latency, tracing khó (distributed tracing) |
| Team tự chủ (microservice team)              | Data consistency (sử dụng Saga/Eventual Consistency) |
| Fault isolation (một service crash không ảnh hưởng toàn hệ thống) | Monitoring + observability phức tạp (Prometheus, Grafana, Jaeger) |

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (20 giây)

“Microservices là kiến trúc chia ứng dụng thành nhiều dịch vụ nhỏ, độc lập, mỗi dịch vụ làm một chức năng kinh doanh cụ thể, deploy riêng và giao tiếp qua API/message queue.  
Lợi ích: scale độc lập, deploy nhanh, team tự chủ.  
Nhược điểm: phức tạp hơn, latency mạng, data consistency.  
Trong 2025, microservices dùng cho hệ thống lớn, high-traffic (ngân hàng, e-commerce), còn dự án nhỏ vẫn dùng monolith.”

**Câu thần chú dễ nhớ:**

> **“Microservices = nhiều service nhỏ, độc lập, giao tiếp API → scale dễ, deploy nhanh”**  
> **“Monolith = một ứng dụng lớn → đơn giản, nhanh phát triển ban đầu”**

## 2.API Gateway là gì?

### API Gateway là gì? (Giải thích dễ hiểu, thực tế 2025)

**API Gateway** là một **cổng vào** (gateway) duy nhất cho tất cả các API trong hệ thống microservices. Nó đóng vai trò như **“người gác cổng”** – nhận request từ client (mobile, web, partner), rồi **chuyển tiếp** request đến đúng microservice, đồng thời xử lý các chức năng chung như authentication, rate limiting, logging…

Nói đơn giản:  
Thay vì client phải biết và gọi trực tiếp từng microservice (User Service, Order Service, Payment Service…), client chỉ cần gọi **một endpoint duy nhất** trên API Gateway → Gateway sẽ lo phần còn lại.

### API Gateway hoạt động như thế nào?

| Bước | API Gateway làm gì?                                                                 | Ví dụ thực tế 2025 |
|------|-------------------------------------------------------------------------------------|---------------------|
| 1    | **Nhận request** từ client (mobile, web, partner)                                   | Client gọi `https://api.mybank.com/users/123` |
| 2    | **Authentication & Authorization** – kiểm tra token, role, quyền truy cập           | Kiểm tra JWT, OAuth2 → nếu sai → 401/403 |
| 3    | **Routing** – chuyển request đến microservice đúng                                  | `/users/*` → User Service<br>`/orders/*` → Order Service |
| 4    | **Load balancing** – phân tải đến nhiều instance của service                        | Round-robin hoặc least connection |
| 5    | **Rate limiting / Throttling** – giới hạn số request/giây                           | Giới hạn 1000 request/phút/user → chống DDoS |
| 6    | **Caching** – cache response để giảm tải backend                                    | Cache GET /users/123 trong 5 phút |
| 7    | **Logging & Monitoring** – ghi log, metrics (Prometheus)                            | Theo dõi latency, error rate |
| 8    | **Response transformation** – thêm header, format lại response                      | Thêm correlation ID cho tracing |
| 9    | **Trả response** về client                                                          | Client nhận JSON từ User Service |

### Các API Gateway phổ biến 2025

| Gateway                  | Đặc điểm chính                                                                 | Dùng trong thực tế |
|--------------------------|--------------------------------------------------------------------------------|--------------------|
| **Spring Cloud Gateway** | Dùng Spring Boot, reactive (WebFlux), tích hợp Netflix, resilience4j | Dự án Java/Spring Boot (ngân hàng, e-commerce Việt Nam) |
| **Kong**                 | Open-source, plugin phong phú (auth, rate-limit, caching)                      | Nhiều công ty Việt (Shopee, Tiki) |
| **AWS API Gateway**      | Serverless, tích hợp AWS Lambda, Cognito, CloudWatch                           | Dự án AWS |
| **Apigee (Google)**      | Doanh nghiệp lớn, analytics mạnh                                               | Ngân hàng lớn |
| **Zuul** (Netflix)       | Cũ, ít dùng (bị deprecated)                                                    | Dự án cũ |
| **Traefik / Nginx**      | Proxy đơn giản, dùng như API Gateway                                           | Kubernetes |

### Ưu & nhược điểm API Gateway

| Ưu điểm                                      | Nhược điểm                                      |
|----------------------------------------------|-------------------------------------------------|
| **Single entry point** – client chỉ gọi 1 domain | **Single point of failure** – cần HA (high availability) |
| **Decouple client & backend** – client không biết service nào | **Thêm latency** (1 hop nữa) |
| **Security tập trung** (auth, rate-limit)    | **Complexity** – config phức tạp |
| **Monitoring & logging tập trung**           | **Bottleneck** nếu không scale tốt |

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (15 giây)

“API Gateway là cổng vào duy nhất cho hệ thống microservices – nhận request từ client, routing đến service đúng, xử lý authentication, rate limiting, caching, logging…  
Trong Spring Boot 2025, dùng **Spring Cloud Gateway** (reactive) để implement.  
Lợi ích: client chỉ gọi 1 endpoint, security tập trung; nhược điểm: thêm latency và single point of failure (cần HA).”

**Câu thần chú dễ nhớ:**

> **“API Gateway = ‘người gác cổng’ – client chỉ gọi 1 domain, Gateway lo routing, auth, limit…”**

## 3.Service Discovery (Eureka/Consul).

### Service Discovery (Eureka/Consul) là gì? – Giải thích rõ ràng (2025)

**Service Discovery** là cơ chế cho phép các microservices **tự động tìm và kết nối** với nhau mà **không cần hard-code địa chỉ IP/port** (vì IP/port có thể thay đổi khi scale, restart, deploy…).

Nó giải quyết vấn đề: “Service A muốn gọi Service B → làm sao biết B đang chạy ở đâu, port nào, có bao nhiêu instance?”

Hai giải pháp phổ biến nhất: **Eureka** (Netflix OSS) và **Consul** (HashiCorp).

### So sánh Eureka vs Consul (2025)

| Tiêu chí                       | **Eureka** (Netflix OSS)                                 | **Consul** (HashiCorp)                                      |
|--------------------------------|----------------------------------------------------------|-------------------------------------------------------------|
| **Nguồn gốc**                  | Netflix, open-source                                     | HashiCorp, open-source                                      |
| **Mô hình**                    | **Client-side discovery** (client tự hỏi registry)       | **Server-side discovery** (Consul proxy hoặc client query)  |
| **Cách hoạt động**             | Client đăng ký → Eureka server lưu → client poll định kỳ | Client đăng ký → Consul lưu → client query hoặc proxy       |
| **Tích hợp Spring Boot**       | **Spring Cloud Netflix Eureka** (dễ dùng nhất)           | **Spring Cloud Consul**                                     |
| **Health check**               | Client tự report heartbeat (30s)                         | Consul chủ động check (HTTP/TCP/script)                     |
| **Load balancing**             | Ribbon (client-side LB)                                  | Consul Connect (service mesh) hoặc client-side LB           |
| **Tính năng nổi bật**          | Tích hợp Netflix OSS (Ribbon, Hystrix, Zuul)             | Service Mesh (Connect), KV store, DNS, ACL, multi-DC        |
| **Dùng phổ biến 2025**         | **Dự án Spring Boot thuần** (ngân hàng, e-commerce VN)   | Dự án multi-cloud, Kubernetes, cần service mesh             |
| **Ưu điểm**                    | Dễ config, tích hợp tốt Spring Cloud                     | Health check mạnh, multi-DC, DNS, service mesh              |
| **Nhược điểm**                 | Không còn active develop (Netflix dừng 2020), ít tính năng | Config phức tạp hơn, cần agent trên mỗi node                |

### Eureka trong Spring Boot (chuẩn 2025)

#### 1. Eureka Server (Registry)

```java
@SpringBootApplication
@EnableEurekaServer
public class EurekaServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(EurekaServerApplication.class, args);
    }
}
```

#### 2. Eureka Client (microservice)

```yaml
# application.yml
eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
    register-with-eureka: true
    fetch-registry: true
```

#### 3. Gọi service bằng Eureka + Ribbon

```java
@LoadBalanced
@Bean
public RestTemplate restTemplate() {
    return new RestTemplate();
}

// Gọi service
restTemplate.getForObject("http://user-service/users/123", User.class);
```

→ `user-service` là tên service đăng ký với Eureka → Ribbon tự load balance.

### Consul trong Spring Boot (nếu dùng)

```yaml
spring:
  cloud:
    consul:
      host: localhost
      port: 8500
      discovery:
        register: true
        enabled: true
```

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (20 giây)

“Service Discovery là cơ chế microservices tự động tìm và kết nối với nhau mà không hard-code IP/port.  
Eureka (Netflix) dùng client-side discovery – client poll registry để lấy danh sách instance, tích hợp tốt Spring Boot.  
Consul (HashiCorp) dùng server-side discovery, health check mạnh, hỗ trợ service mesh.  
Trong Spring Boot 2025, **Eureka vẫn phổ biến nhất** cho hệ thống Java thuần, Consul dùng khi cần multi-DC hoặc service mesh.”

**Câu thần chú dễ nhớ:**

> **“Service Discovery = ‘Địa chỉ nhà bạn thay đổi, nhưng tôi vẫn tìm được bạn’”**  
> **“Eureka = client tự hỏi ‘Service B ở đâu?’”**

## 4.Distributed tracing là gì?

**Distributed Tracing là gì?**  
**Distributed Tracing** (hay còn gọi là **phân tán tracing**) là kỹ thuật theo dõi và ghi lại toàn bộ **luồng xử lý** của một request khi nó đi qua nhiều microservices trong hệ thống phân tán.

Nói đơn giản:  
Khi một request từ client đi qua 10 microservices (User Service → Order Service → Payment Service → Notification Service…), Distributed Tracing giúp bạn **nhìn thấy rõ**:
- Request bắt đầu từ đâu?
- Mất bao lâu ở mỗi service?
- Service nào chậm, lỗi ở đâu?
- Có bottleneck hay lỗi nào xảy ra không?

### Tại sao cần Distributed Tracing? (thực tế 2025)

| Vấn đề trong microservices | Hậu quả nếu không có tracing | Distributed Tracing giải quyết |
|----------------------------|------------------------------|---------------------------------|
| Request đi qua nhiều service | Không biết lỗi ở service nào | Trace ID xuyên suốt → thấy toàn bộ đường đi |
| Latency cao ở một service | Khó tìm nguyên nhân (API chậm, DB chậm, queue chậm…) | Span thời gian từng service → pinpoint bottleneck |
| Debug production khó | Log rải rác, không liên kết | Trace ID + Span ID → xem log liên quan chỉ bằng 1 click |
| Monitor performance | Không thấy tổng latency end-to-end | Flame graph, timeline → thấy rõ path chậm nhất |

### Các khái niệm cốt lõi trong Distributed Tracing

| Khái niệm | Ý nghĩa (1 câu dễ nhớ) | Ví dụ |
|-----------|------------------------|-------|
| **Trace** | Toàn bộ hành trình của 1 request (từ client → tất cả service) | Một trace cho request “đặt hàng” |
| **Span**  | Một phần nhỏ của trace (thời gian xử lý ở 1 service hoặc 1 operation) | Span “gọi DB” trong Payment Service |
| **Trace ID** | ID duy nhất cho toàn bộ trace (xuyên suốt) | `traceId: 123e4567-e89b-12d3-a456-426614174000` |
| **Span ID** | ID cho từng span (liên kết với parent span) | Span “call DB” có parent là span “Payment Service” |
| **Parent Span** | Span cha – span con kế thừa trace ID và parent ID | Span “Order Service” → span con “call Payment Service” |

### Công cụ Distributed Tracing phổ biến 2025

| Công cụ                  | Đặc điểm chính                                                                 | Dùng trong thực tế |
|--------------------------|--------------------------------------------------------------------------------|--------------------|
| **OpenTelemetry** (OTel) | **Chuẩn mở** (kết hợp Jaeger + Zipkin + Prometheus) – được Google, Microsoft, CNCF hỗ trợ | **Chuẩn 2025** – Spring Boot 3 tích hợp OTel |
| **Jaeger**               | UI đẹp, tracing + metrics + alerting                                           | Dùng với OTel hoặc Zipkin |
| **Zipkin**               | Đơn giản, nhẹ, UI dễ dùng                                                      | Dùng cho hệ thống nhỏ |
| **Elastic APM**          | Tích hợp ELK stack (Elasticsearch, Logstash, Kibana)                           | Dự án dùng ELK |
| **Datadog APM**          | Cloud-based, trả phí, dễ dùng                                                  | Công ty lớn (Shopee, Tiki) |
| **New Relic**            | Cloud-based, mạnh về analytics                                                 | Doanh nghiệp lớn |

### Ví dụ Spring Boot + OpenTelemetry (2025)

```yaml
# application.yml
management:
  tracing:
    sampling:
      probability: 1.0  # 100% trace (dev), 0.1 production
spring:
  sleuth:
    otlp:
      endpoint: http://localhost:4317  # OTEL collector
```

→ Mỗi request → tự động tạo trace ID → span cho mỗi service → gửi đến Jaeger/Zipkin để xem timeline.

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (20 giây)

“Distributed Tracing là kỹ thuật theo dõi request xuyên suốt nhiều microservices bằng trace ID và span.  
Nó giúp debug latency, lỗi, bottleneck trong hệ thống phân tán.  
Trong Spring Boot 2025, dùng **OpenTelemetry** (OTel) – chuẩn mở, tích hợp với Jaeger/Zipkin để trace + metrics + log.  
Trace ID được truyền qua header (X-B3-TraceId) để liên kết toàn bộ luồng.”

**Câu thần chú dễ nhớ:**

> **“Distributed Tracing = ‘đi theo dấu vết’ request qua hàng chục service”**  
> **“Trace ID = ‘số hộ chiếu’ xuyên suốt hệ thống”**

## 5. Message Queue (Kafka/RabbitMQ) dùng khi nào?

### Message Queue (Kafka / RabbitMQ) dùng khi nào? – Giải thích rõ ràng & thực tế 2025

Message Queue là hệ thống trung gian lưu trữ và truyền **tin nhắn** (messages) giữa các ứng dụng, giúp **tách rời** (decouple) và **đồng bộ bất đồng bộ** (asynchronous) các service.

**Kafka** và **RabbitMQ** là 2 Message Queue phổ biến nhất hiện nay, nhưng **dùng cho mục đích khác nhau**.

| Đặc điểm / Tiêu chí            | **RabbitMQ** (AMQP)                                   | **Kafka** (Pub/Sub + Log)                                  |
|--------------------------------|-------------------------------------------------------|------------------------------------------------------------|
| **Mục đích chính**             | **Task Queue** – gửi task để xử lý bất đồng bộ        | **Event Streaming / Data Pipeline** – lưu trữ và xử lý luồng sự kiện lớn |
| **Khi nào dùng?**              | • Gửi email, push noti<br>• Xử lý order async<br>• Background job (resize ảnh, convert file) | • Event sourcing<br>• Log aggregation<br>• Real-time analytics<br>• Data pipeline (ETL) |
| **Tính chất**                  | Message-oriented (queue) – tin nhắn có thể bị xóa sau consume | Log-oriented (topic) – tin nhắn lưu trữ lâu dài, replay được |
| **Throughput**                 | Cao (hàng nghìn msg/s)                                | **Cực cao** (hàng triệu msg/s)                             |
| **Độ bền**                     | Tin nhắn xóa sau consume (trừ durable queue)          | Lưu trữ lâu dài (retention time)                           |
| **Order guarantee**            | Có (trong queue)                                      | Có (trong partition)                                       |
| **Consumer**                   | 1 message chỉ 1 consumer consume                      | Nhiều consumer group consume cùng message                  |
| **Retry / Dead Letter**        | Có built-in Dead Letter Exchange                      | Không built-in – phải tự implement retry + DLQ             |
| **Spring Boot hỗ trợ**         | `spring-boot-starter-amqp`                            | `spring-kafka`                                             |
| **Dùng phổ biến 2025**         | Task queue, microservices async                       | Event-driven architecture, big data, real-time             |

### Khi nào dùng RabbitMQ? (Task Queue – 70% trường hợp)

| Tình huống thực tế 2025                          | Lý do dùng RabbitMQ |
|--------------------------------------------------|---------------------|
| Gửi email/SMS sau khi order thành công           | Async, không block request chính |
| Resize ảnh sản phẩm, convert file PDF            | Task nặng, chạy background |
| Xử lý thanh toán async (Webhook từ VNPAY)        | Retry nếu fail |
| Queue job cho worker (video encoding, report)    | Phân tải dễ dàng |
| Microservices gọi nhau async                     | Decouple service |

### Khi nào dùng Kafka? (Event Streaming – 30% trường hợp)

| Tình huống thực tế 2025                          | Lý do dùng Kafka |
|--------------------------------------------------|------------------|
| Log aggregation từ nhiều microservices           | Lưu trữ lâu dài, replay log |
| Real-time analytics (dashboard doanh thu)        | Consume message theo thời gian thực |
| Event sourcing (lưu lịch sử thay đổi)            | Replay event để rebuild state |
| Data pipeline (ETL – extract, transform, load)   | Kafka Connect + KSQL |
| Audit trail, transaction log                     | Lưu trữ immutable, replayable |

### Tóm tắt khi nào dùng cái nào (2025)

| Tình huống                                      | Nên dùng               |
|-------------------------------------------------|-------------------------|
| Task background, gửi email, xử lý file          | **RabbitMQ** (Task Queue) |
| Event-driven, real-time, replayable, big data   | **Kafka** (Streaming) |
| Cần cả 2 (nhiều dự án lớn)                      | RabbitMQ cho task + Kafka cho event/log |

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (20 giây)

“RabbitMQ dùng cho **task queue** – gửi task async như email, resize file, xử lý order background.  
Kafka dùng cho **event streaming** – lưu trữ sự kiện lâu dài, real-time analytics, data pipeline, log aggregation.  
RabbitMQ message-oriented, xóa sau consume; Kafka log-oriented, replay được.  
Trong Spring Boot 2025, dùng RabbitMQ cho microservices async, Kafka cho event-driven architecture.”

**Câu thần chú dễ nhớ:**

> **“RabbitMQ = gửi task async, xóa sau khi xử lý”**  
> **“Kafka = lưu sự kiện, replay khi cần”**


## 6. SQL vs NoSQL → khi nào chọn cái nào?

### SQL vs NoSQL – Khi nào chọn cái nào? (So sánh thực tế 2025)

SQL (Relational Database) và NoSQL (Non-Relational Database) là hai loại cơ sở dữ liệu chính, mỗi loại có ưu nhược điểm riêng. Không có cái nào "tốt hơn" tuyệt đối – **chọn dựa trên nhu cầu cụ thể của dự án**.

| Tiêu chí                  | **SQL** (Relational DB)                                      | **NoSQL** (Document, Key-Value, Column, Graph)              |
|---------------------------|--------------------------------------------------------------|-------------------------------------------------------------|
| **Mô hình dữ liệu**       | Bảng (table), cột (column), dòng (row), quan hệ (relation)   | Linh hoạt: Document (JSON-like), Key-Value, Wide-Column, Graph |
| **Schema**                | **Cứng** (fixed schema, phải định nghĩa trước)              | **Lỏng** (dynamic schema, thêm field dễ dàng)               |
| **ACID**                  | **Có** (Atomicity, Consistency, Isolation, Durability)       | **Một phần** (thường eventual consistency, BASE)            |
| **Query**                 | SQL – mạnh mẽ, join, transaction phức tạp                    | Query tùy loại (MongoDB: aggregation, Cassandra: CQL)       |
| **Scale**                 | Scale dọc (vertical) – tăng CPU/RAM server                   | Scale ngang (horizontal) – thêm server dễ dàng              |
| **Performance**           | Tốt cho read/write phức tạp, join nhiều bảng                 | Tốt cho read/write lớn, dữ liệu không cấu trúc              |
| **Ví dụ phổ biến 2025**   | PostgreSQL, MySQL, Oracle, SQL Server                        | MongoDB, Cassandra, Redis, DynamoDB, Neo4j (Graph)          |
| **Dùng trong Spring Boot**| `spring-boot-starter-data-jpa` + Hibernate                   | `spring-boot-starter-data-mongodb`, `spring-data-redis`…    |

### Khi nào chọn SQL (Relational DB)? (80% trường hợp 2025)

| Tình huống thực tế                                   | Lý do chọn SQL |
|------------------------------------------------------|----------------|
| Dữ liệu có **cấu trúc rõ ràng** (user, order, product) | Schema cố định, dễ validate |
| Cần **transaction ACID** (ngân hàng, e-commerce)     | Đảm bảo nhất quán (chuyển tiền: trừ tài khoản A → cộng B) |
| Cần **join phức tạp**, report, analytics             | SQL mạnh join, group by, subquery |
| Quan hệ nhiều (1-n, n-n)                             | Foreign key, index dễ quản lý |
| Dự án nhỏ/vừa, team quen SQL                         | Dễ develop, tool tốt (pgAdmin, DBeaver) |
| Ví dụ: Hệ thống ngân hàng, ERP, CRM                  | ACID + transaction là bắt buộc |

### Khi nào chọn NoSQL? (20% trường hợp, nhưng tăng nhanh)

| Tình huống thực tế                                   | Lý do chọn NoSQL |
|------------------------------------------------------|------------------|
| Dữ liệu **không cấu trúc** hoặc thay đổi thường xuyên | Schema linh hoạt (JSON document) |
| **Scale cực lớn** (hàng tỷ record, petabyte data)    | Scale ngang dễ, partition tốt |
| **High write throughput** (log, sensor data, IoT)    | Write nhanh, không cần transaction toàn cục |
| **Real-time analytics**, big data                    | Cassandra, MongoDB + Spark/Flink |
| Dữ liệu dạng **graph** (social network, recommendation) | Neo4j mạnh graph traversal |
| Cache, session, leaderboard                          | Redis (key-value) siêu nhanh |
| Ví dụ: Log aggregation, real-time feed, product catalog lớn | Lưu log không cần ACID |

### Bảng quyết định nhanh 2025 (cách chọn)

| Yêu cầu của dự án                                      | Nên chọn          |
|--------------------------------------------------------|-------------------|
| Cần transaction ACID, join phức tạp, dữ liệu cấu trúc | **SQL** (PostgreSQL/MySQL) |
| Dữ liệu lớn, scale ngang, write-heavy, schema linh hoạt | **NoSQL** (MongoDB/Cassandra) |
| Cache, session, leaderboard                            | **Redis** (key-value) |
| Social network, recommendation engine                  | **Neo4j** (Graph) |
| Log aggregation, event streaming                       | **Kafka** (không phải DB) |
| Hybrid (cần cả ACID + scale)                           | **PostgreSQL + Citus** hoặc **CockroachDB** (distributed SQL) |

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (20 giây)

“SQL (Relational DB) dùng khi cần **transaction ACID**, dữ liệu cấu trúc, join phức tạp – ví dụ hệ thống ngân hàng, ERP.  
NoSQL dùng khi cần **scale ngang**, dữ liệu không cấu trúc, write-heavy – ví dụ log aggregation, real-time analytics, big data.  
2025, hầu hết dự án vẫn dùng SQL (PostgreSQL), NoSQL chỉ dùng cho use-case đặc thù (MongoDB cho document, Cassandra cho scale lớn, Redis cho cache).”

**Câu thần chú dễ nhớ:**

> **“SQL = ACID, join, cấu trúc → ngân hàng, ERP”**  
> **“NoSQL = scale lớn, linh hoạt → log, big data, real-time”**

