## 1.REST là gì?

| Khái niệm      | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Vai trò chính                                               | So sánh / Lưu ý quan trọng / Best practice 2025                                                                                         |
|----------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **REST (REpresentational State Transfer)** | “Phong cách kiến trúc xây dựng API web dựa trên HTTP, dùng tài nguyên (resource) và các method chuẩn” | • Xây dựng API cho web/mobile (Spring Boot, Node.js, Go…)<br>• Microservices giao tiếp với nhau<br>• Hầu hết API public (Shopee, Tiki, ngân hàng, Google, Facebook API…) | Kiến trúc **chuẩn mực** cho API HTTP hiện đại               | Không phải protocol mà là **architectural style**<br>Được Roy Fielding định nghĩa năm 2000<br>2025 vẫn là chuẩn vàng cho API (cùng với GraphQL cho trường hợp phức tạp) |

### 6 nguyên tắc cốt lõi của REST

| Nguyên tắc                          | Ý nghĩa 1 câu dễ nhớ                                           | Ví dụ thực tế 2025 (Spring Boot)                                                                 |
|-------------------------------------|----------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| **1. Client-Server**                | Client và Server tách biệt                                     | Frontend React/Vue gọi API Spring Boot backend                                                   |
| **2. Stateless**                    | Mỗi request phải chứa đầy đủ thông tin – server không lưu session | Dùng JWT token trong header Authorization thay vì session server-side                            |
| **3. Cacheable**                    | Response phải nói rõ có thể cache hay không                    | Header `Cache-Control`, `@Cacheable` với Caffeine/Redis                                          |
| **4. Uniform Interface**            | Giao diện thống nhất (resource URI, HTTP methods, HATEOAS…)    | `/api/users/123` (GET = lấy, PUT = cập nhật, DELETE = xóa)                                       |
| **5. Layered System**               | Hệ thống có thể có nhiều layer (load balancer, cache, gateway) | API Gateway → Microservice → DB                                                                  |
| **6. Code on Demand** (optional)    | Server có thể gửi code chạy trên client (JS)                   | Hiếm dùng – ví dụ gửi widget JS                                                                   |

### HTTP Method vs CRUD trong REST (bảng kinh điển)

| HTTP Method | CRUD       | Idempotent? | Safe? | Dùng cho gì (thực tế)                              |
|-------------|------------|-------------|-------|---------------------------------------------------|
| **GET**     | Read       | Yes         | Yes   | Lấy dữ liệu (list hoặc chi tiết)                  |
| **POST**    | Create     | No          | No    | Tạo mới (đăng ký user, đặt hàng)                  |
| **PUT**     | Update/Replace | Yes     | No    | Cập nhật toàn bộ resource (thay thế hoàn toàn)    |
| **PATCH**   | Update/Partial | No      | No    | Cập nhật một phần (chỉ thay đổi vài field)        |
| **DELETE**  | Delete     | Yes         | No    | Xóa resource                                      |

### Ví dụ REST API chuẩn 2025 (Spring Boot)

```java
@RestController
@RequestMapping("/api/users")
@RequiredArgsConstructor
public class UserController {

    private final UserService userService;

    @GetMapping                   // Read list
    public List<UserDTO> getAll() { ... }

    @GetMapping("/{id}")          // Read one
    public UserDTO getById(@PathVariable Long id) { ... }

    @PostMapping                  // Create
    public UserDTO create(@RequestBody @Valid CreateUserRequest req) { ... }

    @PutMapping("/{id}")          // Replace
    public UserDTO update(@PathVariable Long id, @RequestBody @Valid UpdateUserRequest req) { ... }

    @PatchMapping("/{id}")        // Partial update
    public UserDTO partialUpdate(@PathVariable Long id, @RequestBody Map<String, Object> updates) { ... }

    @DeleteMapping("/{id}")       // Delete
    public void delete(@PathVariable Long id) { ... }
}
```

### REST vs SOAP

| Tiêu chí             | REST (2025)                                  | SOAP (cũ)                                      |
|----------------------|----------------------------------------------|------------------------------------------------|
| Giao thức            | HTTP                                         | XML over HTTP/SMTP…                            |
| Format               | JSON (99%), XML                                      | XML nghiêm ngặt                                |
| Stateful/Stateless   | Stateless                                    | Có thể stateful                                |
| Tốc độ               | Nhanh, nhẹ                                   | Chậm, nặng                                     |
| Dùng hiện nay        | **99% API mới**                              | Chỉ còn hệ thống ngân hàng cũ, enterprise legacy |


“REST là architectural style xây dựng API dựa trên tài nguyên và HTTP methods chuẩn (GET, POST, PUT, DELETE…).  
Nó tuân thủ 6 nguyên tắc: stateless, cacheable, uniform interface…  
Trong Spring Boot hiện nay, hầu hết API đều là RESTful với JSON, JWT stateless, và HATEOAS khi cần.  
REST vẫn là chuẩn vàng cho API web/microservices – chỉ nhường chỗ cho GraphQL khi query phức tạp.”

**Câu thần chú dễ nhớ:**

> **“REST = Resource + HTTP method + Stateless + JSON”**  
> **“URI là danh từ, method là động từ!”**

## 2.Stateful và Stateless

| Khái niệm       | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Vai trò chính                                               | So sánh / Lưu ý quan trọng / Best practice 2025                                                                                         |
|-----------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **Stateful**    | “Server lưu trạng thái (state) của client giữa các request”    | • Ứng dụng cũ dùng HTTP Session (Java Servlet)<br>• WebSocket, chat realtime<br>• Một số legacy banking system còn dùng session<br>• Stateful microservices (sticky session) | Server **nhớ** thông tin client từ request trước            | Khó scale ngang (cần sticky session/load balancer affinity)<br>Tốn RAM server<br>Khó recover khi server crash<br>Không khuyến khích cho REST API mới |
| **Stateless**   | “Mỗi request độc lập, server không lưu trạng thái client”     | • **99% REST API hiện đại** (Spring Boot, microservices)<br>• JWT authentication<br>• OAuth2, OpenID Connect<br>• Serverless (AWS Lambda)<br>• Hầu hết hệ thống ngân hàng/Shopee/Tiki/VPBank 2025 | Mỗi request chứa đầy đủ thông tin cần thiết (token, data)   | **Chuẩn vàng** cho API web/microservices<br>Dễ scale ngang (request nào cũng như nhau)<br>Dễ recover, fault-tolerant<br>Tuân thủ nguyên tắc REST |

### So sánh trực quan siêu dễ nhớ 

| Tiêu chí                       | Stateful                                             | Stateless (chuẩn 2025)                                      |
|--------------------------------|------------------------------------------------------|-------------------------------------------------------------|
| Server nhớ gì?                 | Nhớ session, trạng thái client                       | Không nhớ gì – mọi thông tin nằm trong request              |
| Authentication phổ biến        | HTTP Session + Cookie                                | JWT token trong header Authorization                        |
| Scale ngang                    | Khó (cần sticky session)                             | Dễ (các server giống hệt nhau)                              |
| Tốn tài nguyên server          | Cao (lưu session RAM/redis)                          | Thấp                                                        |
| Fault tolerance                | Thấp (server crash → mất session)                    | Cao                                                         |
| Ví dụ thực tế 2025             | WebSocket chat, legacy JSP/Servlet                   | REST API Spring Boot, microservices, mobile backend         |
| Độ phức tạp                    | Cao hơn                                              | Thấp hơn                                                    |
| Khuyến cáo hiện nay            | Chỉ dùng khi thật sự cần (realtime, long-lived connection) | **Bắt buộc** cho mọi API mới                                |

### Ví dụ thực tế 2025 (Spring Boot)

```java
// Stateful (CŨ – KHÔNG NÊN DÙNG CHO API)
@Controller
@SessionAttributes("cart")   // server lưu cart trong session
public class OldCartController {
    @ModelAttribute("cart")
    public Cart cart() { return new Cart(); }   // lưu trong session
}

// Stateless (CHUẨN – BẮT BUỘC DÙNG)
@RestController
public class CartController {

    @PostMapping("/cart/add")
    public Cart addItem(@RequestHeader("Authorization") String token,
                        @RequestBody AddItemRequest req) {
        Long userId = jwtUtil.extractUserId(token);   // lấy từ token, không lưu server
        return cartService.addItem(userId, req);
    }
}
```


“Stateful là server lưu trạng thái client giữa các request (như HTTP Session), khó scale và fault-tolerant.  
Stateless là mỗi request độc lập, chứa đầy đủ thông tin (thường qua JWT) – đây là **nguyên tắc bắt buộc** của REST API và microservices hiện đại.  
Từ 2020–2025, **99% API mới đều stateless** để dễ scale ngang, dễ deploy Kubernetes và serverless.”

**Câu thần chú dễ nhớ:**

> **“Stateful = server nhớ → khó scale → cũ**  
> **Stateless = request tự mang thông tin → dễ scale → chuẩn 2025!”**

## 3.Các phương thức HTTP? Ý nghĩa?

### Các phương thức HTTP phổ biến nhất (2025 – dùng trong REST API Spring Boot)

| Phương thức | Ý nghĩa (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Vai trò chính (theo chuẩn RFC)                                               | Idempotent? (gọi nhiều lần cho kết quả giống nhau) | Safe? (không thay đổi trạng thái server) | Best practice 2025 |
|-------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|----------------------------------------------------|------------------------------------------|--------------------|
| **GET**     | “Lấy dữ liệu từ server”                                         | Lấy danh sách user, chi tiết đơn hàng, tìm kiếm sản phẩm                                                                 | Read – lấy resource                                                          | Yes                                                | Yes                                      | Dùng cho mọi read operation, hỗ trợ cache |
| **POST**    | “Tạo mới resource hoặc gửi data phức tạp”                       | Đăng ký user, đặt hàng, upload file, gửi form                                                                                   | Create hoặc thực hiện hành động không idempotent                            | No                                                 | No                                       | Dùng cho create, hoặc action không idempotent |
| **PUT**     | “Thay thế toàn bộ resource (update toàn bộ)”                    | Cập nhật toàn bộ thông tin user (gửi đầy đủ field)                                                                              | Replace toàn bộ resource                                                    | Yes                                                | No                                       | Nếu gọi lại → ghi đè giống hệt |
| **PATCH**   | “Cập nhật một phần resource (partial update)”                   | Chỉ thay đổi email hoặc số điện thoại của user                                                                                  | Update một phần resource                                                    | No (thường)                                        | No                                       | Dùng nhiều nhất cho update (tiết kiệm bandwidth) |
| **DELETE**  | “Xóa resource”                                                  | Xóa user, hủy đơn hàng                                                                                                          | Delete resource                                                             | Yes                                                | No                                       | Gọi nhiều lần → vẫn là đã xóa |
| **HEAD**    | “Giống GET nhưng chỉ lấy header (không lấy body)”               | Kiểm tra resource tồn tại, lấy metadata (content-length, last-modified)                                                         | Lấy header của GET                                                          | Yes                                                | Yes                                      | Dùng kiểm tra file tồn tại trước download |
| **OPTIONS** | “Hỏi server hỗ trợ những method nào”                            | Preflight CORS request (browser tự gửi)                                                                                        | Lấy thông tin hỗ trợ method/header cho CORS                                 | Yes                                                | Yes                                      | Browser tự dùng cho CORS |
| **TRACE**   | “Test loop-back request (diagnostic)”                            | Hiếm dùng – kiểm tra proxy thay đổi request                                                                                     | Echo request lại cho client                                                 | Yes                                                | Yes                                      | Hiếm dùng, thường disable vì bảo mật |
| **CONNECT** | “Mở tunnel (thường cho HTTPS qua proxy)”                        | Proxy HTTPS                                                                                                                     | Thiết lập tunnel                                                            | N/A                                                | N/A                                      | Không dùng trong API thường |

### Bảng mapping HTTP Method ↔ CRUD (RESTful chuẩn)

| HTTP Method | CRUD Operation | Mô tả thực tế trong Spring Boot                                                                 |
|-------------|----------------|-------------------------------------------------------------------------------------------------|
| GET         | Read           | `@GetMapping("/users/{id}")` → lấy user                                                         |
| POST        | Create         | `@PostMapping("/users")` → tạo user mới                                                         |
| PUT         | Update (replace) | `@PutMapping("/users/{id}")` → thay thế toàn bộ user                                             |
| PATCH       | Update (partial) | `@PatchMapping("/users/{id}")` → chỉ cập nhật vài field                                         |
| DELETE      | Delete         | `@DeleteMapping("/users/{id}")` → xóa user                                                      |

### Best practice HTTP Method 2025 (Spring Boot REST API)

| Quy tắc vàng                               | Lý do                                                                 |
|--------------------------------------------|-----------------------------------------------------------------------|
| **GET và HEAD** không có body              | Safe method – browser/proxy có thể prefetch                                   |
| **POST, PUT, PATCH** có body (JSON)        | Truyền data cần thiết                                                         |
| **PUT và DELETE** phải idempotent          | Gọi lại không gây side-effect khác                                            |
| Trả status code đúng                       | 200 OK, 201 Created, 204 No Content, 400 Bad Request, 404 Not Found…          |
| Dùng **PATCH** thay PUT cho update partial | Tiết kiệm bandwidth, linh hoạt hơn                                            |


“Các phương thức HTTP phổ biến nhất trong REST là GET (read), POST (create), PUT (replace), PATCH (partial update), DELETE (delete).  
GET và HEAD là safe + idempotent, PUT và DELETE là idempotent.  
Trong Spring Boot hiện nay, dùng đúng method + status code là bắt buộc để API chuẩn RESTful, dễ cache và bảo mật.”

**Câu thần chú dễ nhớ:**


## 4. Idempotent là gì?

| Khái niệm       | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Vai trò chính                                               | So sánh / Lưu ý quan trọng / Best practice 2025                                                                                         |
|-----------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **Idempotent**  | “Gọi một lần hay nhiều lần đều cho kết quả giống nhau (không gây side-effect khác)” | • HTTP method trong REST API (GET, PUT, DELETE)<br>• Retry request khi network lỗi<br>• Xử lý message queue (Kafka, RabbitMQ) để tránh duplicate<br>• Payment gateway call (tránh trừ tiền 2 lần) | Đảm bảo **an toàn khi retry** mà không thay đổi trạng thái thêm | Không đồng nghĩa với “safe” (GET là safe + idempotent, POST thường không idempotent)                                                    |

### Các HTTP method và tính Idempotent (bảng kinh điển – phải nhớ)

| HTTP Method | Idempotent? | Lý do dễ hiểu                                                                 | Ví dụ thực tế 2025 (Spring Boot REST API)                                                                 |
|-------------|-------------|-------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| **GET**     | Yes         | Lấy dữ liệu → gọi 100 lần vẫn chỉ lấy 1 lần                                   | `@GetMapping("/users/{id}")` – gọi lại vẫn trả cùng user                                  |
| **HEAD**    | Yes         | Chỉ lấy header → không thay đổi gì                                            | Kiểm tra file tồn tại                                                                     |
| **OPTIONS** | Yes         | Hỏi server hỗ trợ gì → không thay đổi                                         | Preflight CORS                                                                            |
| **PUT**     | Yes         | Thay thế toàn bộ resource → gọi lại vẫn là thay thế bằng cùng data            | `@PutMapping("/users/{id}")` – gửi cùng payload 2 lần → user giống hệt                    |
| **DELETE**  | Yes         | Xóa resource → gọi lại vẫn là “đã xóa” (không xóa thêm)                        | `@DeleteMapping("/users/{id}")` – gọi 2 lần → lần 2 trả 404 (vẫn an toàn)                  |
| **PATCH**   | No (thường) | Cập nhật một phần → gọi lại có thể thay đổi thêm (ví dụ tăng counter +1 mỗi lần)| `@PatchMapping` tăng balance +100 → gọi 2 lần → tăng 200 (nếu không thiết kế idempotent) |
| **POST**    | No          | Tạo mới → gọi 2 lần có thể tạo 2 resource (hoặc lỗi duplicate)                | `@PostMapping("/orders")` – gọi 2 lần → 2 đơn hàng (trừ khi tự thiết kế idempotency key)  |

### Idempotent trong thực tế production 2025

| Tình huống                              | Tại sao cần idempotent?                                                          | Cách đảm bảo 2025 |
|-----------------------------------------|----------------------------------------------------------------------------------|-------------------|
| Retry call payment gateway              | Network lỗi → retry → không trừ tiền khách 2 lần                                 | Dùng idempotency key (uuid trong header) |
| Xử lý message Kafka/RabbitMQ            | Consumer crash → re-consume message → không xử lý duplicate                      | Lưu messageId + check trước khi xử lý |
| API public (Shopee, Tiki, ngân hàng)    | Client retry khi timeout → không tạo 2 đơn hàng                                  | Trả 200 với cùng response nếu đã xử lý |
| DELETE user                             | Gọi lại → vẫn là đã xóa, không lỗi                                                | Trả 200 hoặc 404 đều OK |

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (15 giây)

“Idempotent nghĩa là gọi method một lần hay nhiều lần đều cho kết quả giống nhau, không gây side-effect khác.  
Trong REST API, GET, PUT, DELETE, HEAD, OPTIONS là idempotent; POST và PATCH thường không.  
Trong production hiện nay, idempotent cực kỳ quan trọng cho retry an toàn – ví dụ dùng idempotency key để tránh trừ tiền 2 lần khi call payment gateway.”

**Câu thần chú dễ nhớ:**

> **“Idempotent = gọi lại vẫn y chang, không thêm bớt”**  
> **“GET/PUT/DELETE = idempotent, POST = thường không!”**

## 5.@RestController vs @Controller.

| Annotation         | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Vai trò chính                                               | So sánh / Lưu ý quan trọng / Best practice 2025                                                                                         |
|--------------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **@RestController**| “@Controller chuyên cho REST API – tự động trả JSON/XML”       | • **99% API hiện đại** (Spring Boot REST, microservices)<br>• Trả dữ liệu JSON cho frontend (React, Vue, mobile)<br>• API nội bộ giữa microservices | Kết hợp @Controller + @ResponseBody trên toàn class         | Là **composite annotation** (@Controller + @ResponseBody)<br>Không cần @ResponseBody trên từng method<br>**Dùng bắt buộc cho REST API** |
| **@Controller**    | “Controller truyền thống – trả về view name (HTML template)”  | • Ứng dụng web MVC cũ (Thymeleaf, JSP, Freemarker)<br>• Server-side rendering HTML<br>• Dự án legacy hoặc admin page                | Đánh dấu class xử lý request và trả view name               | Cần @ResponseBody nếu muốn trả JSON<br>Thường dùng cho web page truyền thống (ít dùng trong API mới)                                    |

### So sánh siêu dễ nhớ (phỏng vấn 15 giây là xong)

| Tiêu chí                       | @RestController                                      | @Controller                                          |
|--------------------------------|------------------------------------------------------|------------------------------------------------------|
| Trả về gì mặc định?            | **Data (JSON/XML)** – @ResponseBody tự động          | **View name** (String → template HTML)               |
| Cần @ResponseBody không?       | Không cần                                            | Cần nếu muốn trả JSON                                |
| Dùng cho                        | REST API (mobile, SPA, microservices)                | Web MVC truyền thống (server render HTML)            |
| Annotation bên trong           | @Controller + @ResponseBody                          | Chỉ @Controller                                      |
| Ví dụ method                   | `@GetMapping("/users") public List<User> get()`      | `@GetMapping("/users") public String get(Model model)` |
| Dự án 2025 dùng bao nhiêu?     | **99%**                                              | **1%** (chỉ admin page hoặc legacy)                  |
| Tech lead reaction             | “Chuẩn cho API!”                                     | “Dùng cho view HTML thôi, API thì dùng @RestController” |

### Ví dụ thực tế 2025 (Spring Boot 3)

```java
// @RestController – CHUẨN CHO API (99% trường hợp)
@RestController
@RequestMapping("/api/users")
@RequiredArgsConstructor
public class UserRestController {

    private final UserService userService;

    @GetMapping("/{id}")
    public UserDTO getUser(@PathVariable Long id) {       // tự động to JSON
        return userService.findById(id);
    }

    @PostMapping
    public UserDTO create(@RequestBody UserDTO dto) {     // nhận JSON → to object
        return userService.create(dto);
    }
}

// @Controller – chỉ dùng cho web page truyền thống
@Controller
public class UserWebController {

    @GetMapping("/users/{id}")
    public String getUser(@PathVariable Long id, Model model) {
        model.addAttribute("user", userService.findById(id));
        return "user-detail";   // → render user-detail.html (Thymeleaf)
    }
}
```

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (15 giây)

“@RestController là @Controller kết hợp @ResponseBody – tự động trả data dưới dạng JSON/XML, dùng cho **99% REST API hiện đại**.  
@Controller truyền thống chỉ trả view name để render HTML template, cần thêm @ResponseBody nếu muốn trả JSON.  
Trong Spring Boot 2025, **API thì bắt buộc dùng @RestController**, còn @Controller chỉ dùng cho admin page hoặc ứng dụng web cũ.”

**Câu thần chú dễ nhớ:**

> **“@RestController = API trả JSON**  
> **@Controller = web page trả HTML”**

## 6.  @RequestParam vs @PathVariable.

| Annotation         | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Vai trò chính                                               | So sánh / Lưu ý quan trọng / Best practice 2025                                                                                         |
|--------------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **@RequestParam**  | “Lấy tham số từ query string (?key=value)”                     | • Tìm kiếm, lọc danh sách (`?page=2&size=20&status=ACTIVE`)<br>• Search keyword (`?q=iphone`)<br>• Filter (`?category=book&minPrice=100`)<br>• Pagination, sorting | Lấy **query parameters** (optional hoặc required)           | Mặc định **required = true**<br>Có thể set `required = false` + defaultValue<br>Hỗ trợ List/Map nếu param trùng tên                      |
| **@PathVariable**  | “Lấy tham số từ đường dẫn URL (/users/{id})”                   | • Chi tiết resource (`/users/123`)<br>• Cập nhật/xóa (`/orders/456/cancel`)<br>• Hierarchical resource (`/departments/10/employees/5`) | Lấy **phần của URL path** – bắt buộc phải có                | Luôn **required** (nếu thiếu → 404)<br>Hỗ trợ nhiều biến trong path<br>Phù hợp RESTful style (resource identifier)                     |

### So sánh siêu dễ nhớ (phỏng vấn 15 giây là xong)

| Tiêu chí                       | @RequestParam                                        | @PathVariable                                        |
|--------------------------------|------------------------------------------------------|------------------------------------------------------|
| Vị trí trong URL               | Query string (`?name=John&age=25`)                   | Path segment (`/users/123`)                          |
| Bắt buộc hay optional?         | Có thể optional (`required = false`)                 | Luôn bắt buộc (thiếu → 404)                          |
| Dùng cho                       | Filter, search, pagination, optional param           | Resource ID, hierarchical URL                        |
| Ví dụ URL                      | `/users?name=John&page=2`                            | `/users/123` hoặc `/orders/456/items/7`              |
| Code ví dụ                     | `@GetMapping("/users") public List<User> search(@RequestParam String name, @RequestParam(defaultValue = "1") int page) { ... }` | `@GetMapping("/users/{id}") public User get(@PathVariable Long id) { ... }` |
| RESTful style                  | Ít RESTful hơn (param lộn xộn)                       | **Rất RESTful** – resource rõ ràng                   |
| Dùng trong thực tế 2025        | Pagination, filter, search                           | **99% chi tiết resource**                            |
| Tech lead reaction             | “Dùng cho filter/pagination thôi”                    | “Chuẩn cho REST API!”                                |

### Ví dụ thực tế 2025 (Spring Boot REST API)

```java
@RestController
@RequestMapping("/api/users")
@RequiredArgsConstructor
public class UserController {

    private final UserService userService;

    // @RequestParam – dùng cho search/filter/pagination
    @GetMapping
    public Page<UserDTO> search(
            @RequestParam(required = false) String name,                  // optional
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size,
            @RequestParam(defaultValue = "id,desc") String sort) {
        return userService.search(name, page, size, sort);
    }

    // @PathVariable – dùng cho chi tiết resource (RESTful chuẩn)
    @GetMapping("/{id}")
    public UserDTO getById(@PathVariable Long id) {
        return userService.findById(id);
    }

    @DeleteMapping("/{id}")
    public void delete(@PathVariable Long id) {
        userService.delete(id);
    }

    // Kết hợp cả 2 (hiếm nhưng hợp lý)
    @GetMapping("/{id}/orders")
    public List<OrderDTO> getOrders(
            @PathVariable Long id,                                       // user id từ path
            @RequestParam(defaultValue = "0") int page) {                 // pagination từ query
        return orderService.getByUserId(id, page);
    }
}
```

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (15 giây)

“@RequestParam lấy tham số từ query string – dùng cho filter, search, pagination, có thể optional.  
@PathVariable lấy tham số từ path URL – dùng cho resource ID, luôn required và phù hợp RESTful style hơn.  
Trong Spring Boot hiện nay, **chi tiết resource thì bắt buộc dùng @PathVariable**, còn filter/pagination thì dùng @RequestParam.”

**Câu thần chú dễ nhớ:**

> **“@RequestParam = ?key=value → filter/search”**  
> **“@PathVariable = /id → chi tiết resource – RESTful chuẩn!”**

## 7.@RequestBody hoạt động thế nào?

| Khái niệm          | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Vai trò chính                                               | So sánh / Lưu ý quan trọng / Best practice 2025                                                                                         |
|--------------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **@RequestBody**   | “Spring tự động đọc body của request (thường là JSON) và convert thành object Java” | • POST, PUT, PATCH để tạo/cập nhật dữ liệu (`@PostMapping`, `@PutMapping`, `@PatchMapping`)<br>• Nhận JSON từ frontend (React, Vue, mobile)<br>• Gửi object phức tạp (UserDTO, OrderRequest…) | Deserialize **HTTP request body** thành Java object          | Chỉ dùng với method có body (POST, PUT, PATCH)<br>Yêu cầu `Content-Type: application/json` (mặc định)<br>Spring dùng **HttpMessageConverter** (Jackson là chính) để convert |

### @RequestBody hoạt động thế nào? – 5 bước chi tiết (2025)

| Bước | Spring Boot làm gì?                                                                 | Chi tiết kỹ thuật                                                                 |
|------|-------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| 1    | **Kiểm tra method annotation** (@PostMapping, @PutMapping…)                        | Chỉ hoạt động khi HTTP method có body (POST, PUT, PATCH)                          |
| 2    | **Kiểm tra Content-Type header**                                                    | Mặc định cần `application/json` → nếu khác → 415 Unsupported Media Type           |
| 3    | **Chọn HttpMessageConverter phù hợp**                                               | Jackson2HttpMessageConverter (nếu có Jackson trên classpath – Spring Boot có sẵn) |
| 4    | **Read body từ InputStream**                                                        | Đọc toàn bộ request body (chỉ đọc được 1 lần → không đọc lại được)                |
| 5    | **Deserialize (convert) JSON → Java object**                                        | Dùng Jackson ObjectMapper → map field JSON vào field object (theo tên hoặc @JsonProperty) |

### Ví dụ thực tế 2025 (Spring Boot REST API)

```java
@RestController
@RequestMapping("/api/users")
@RequiredArgsConstructor
public class UserController {

    private final UserService userService;

    // @RequestBody – nhận JSON từ body
    @PostMapping
    public UserDTO create(@RequestBody @Valid CreateUserRequest request) {
        // request là object Java đã được convert từ JSON
        return userService.create(request);
    }

    @PutMapping("/{id}")
    public UserDTO update(@PathVariable Long id,
                          @RequestBody @Valid UpdateUserRequest request) {
        return userService.update(id, request);
    }

    @PatchMapping("/{id}")
    public UserDTO partialUpdate(@PathVariable Long id,
                                 @RequestBody Map<String, Object> updates) {
        return userService.patch(id, updates);
    }
}
```

Request mẫu (Postman/curl):

```json
POST /api/users
Content-Type: application/json

{
    "username": "john",
    "email": "john@example.com",
    "password": "secret123"
}
```

→ @RequestBody tự convert thành object `CreateUserRequest`.

### So sánh với @RequestParam và @PathVariable

| Annotation         | Nguồn dữ liệu                  | Content-Type yêu cầu | Dùng cho method nào?          | Ví dụ URL                              |
|--------------------|--------------------------------|----------------------|-------------------------------|----------------------------------------|
| **@RequestBody**   | Body (JSON/XML…)               | application/json     | POST, PUT, PATCH              | Body JSON                              |
| **@RequestParam**  | Query string (?key=value)      | Bất kỳ               | GET, POST…                    | `/users?name=john`                     |
| **@PathVariable**  | Path URL (/users/{id})         | Bất kỳ               | Bất kỳ                        | `/users/123`                           |

### Lưu ý quan trọng & best practice 2025

| Lưu ý                                      | Hậu quả nếu sai                                                                 | Best practice |
|--------------------------------------------|---------------------------------------------------------------------------------|---------------|
| Luôn dùng **@Valid** hoặc **@Validated**   | Không validate → dữ liệu bậy vào DB                                             | Bắt buộc với @RequestBody |
| Body chỉ đọc được **1 lần**                | Nếu đọc 2 lần → lỗi                                                             | Dùng `ContentCachingRequestWrapper` nếu cần đọc lại |
| Không dùng @RequestBody với GET            | Spring cho phép nhưng **vi phạm REST** → không có ý nghĩa                        | Cấm dùng với GET |
| Custom deserialize (LocalDate, BigDecimal) | Jackson không convert đúng → lỗi                                                | Dùng `@JsonFormat` hoặc custom deserializer |

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (15 giây)

“@RequestBody yêu cầu Spring đọc body request (thường JSON) và dùng HttpMessageConverter (Jackson) để deserialize thành object Java.  
Nó chỉ dùng cho POST/PUT/PATCH khi cần gửi data phức tạp.  
Trong Spring Boot hiện nay, luôn kết hợp @Valid để validate và dùng DTO riêng cho request để tránh expose entity trực tiếp.”

**Câu thần chú dễ nhớ:**

> **“@RequestBody = đọc body JSON → thành object Java”**  
> **“POST/PUT/PATCH + @Valid + DTO = chuẩn REST API 2025!”**

## 8. DTO dùng để làm gì?

| Khái niệm      | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Vai trò chính                                               | So sánh / Lưu ý quan trọng / Best practice 2025                                                                                         |
|----------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **DTO (Data Transfer Object)** | “Object chuyên dùng để chuyển dữ liệu giữa các layer hoặc qua mạng, không chứa business logic” | • Trả dữ liệu từ API cho frontend/mobile (`UserDTO`, `OrderResponse`)<br>• Nhận dữ liệu từ request (`CreateUserRequest`, `UpdateOrderRequest`)<br>• Giao tiếp giữa microservices<br>• Map từ Entity → DTO để ẩn field nhạy cảm | **Chỉ chứa data + getter/setter** (hoặc record immutable)   | Không phải Entity, không chứa logic, không có annotation JPA<br>Giúp tách biệt layer, bảo mật, tối ưu payload                           |

### Khi nào **bắt buộc** phải dùng DTO? (2025 – chuẩn ngân hàng/Shopee/VPBank)

| Tình huống thực tế                              | Nếu không dùng DTO → hậu quả                                   | Dùng DTO → lợi ích                              |
|-------------------------------------------------|----------------------------------------------------------------|-------------------------------------------------|
| Trả API cho frontend/mobile                     | Trả thẳng Entity → expose field nhạy cảm (password, salary, internalId) | DTO chỉ trả field cần thiết → bảo mật cao       |
| Nhận request từ client                          | Bind thẳng vào Entity → dễ bị over-posting (client gửi field không mong muốn) | Request DTO riêng → chỉ nhận field cho phép     |
| Entity có quan hệ phức tạp (@OneToMany, lazy)   | Trả Entity → N+1 query hoặc Infinite recursion khi serialize JSON | DTO flat → kiểm soát chính xác data trả về      |
| API version khác nhau (v1, v2)                  | Thay đổi Entity → phá vỡ tất cả API cũ                         | DTO riêng cho từng version → Entity thay đổi không ảnh hưởng API |
| Microservices giao tiếp                         | Gửi Entity → coupling chặt giữa services                       | DTO chung (contract) → services độc lập         |

### Ví dụ thực tế chuẩn 2025 (Spring Boot 3 + Java 21)

```java
// Entity – chỉ dùng trong layer data (JPA)
@Entity
@Table(name = "users")
@Getter @Setter
public class User {
    @Id @GeneratedValue
    private Long id;
    private String username;
    private String password;       // nhạy cảm
    private BigDecimal salary;     // nhạy cảm
    private String internalCode;   // nội bộ
    // relations...
}

// Request DTO – nhận từ client
public record CreateUserRequest(
    @NotBlank String username,
    @NotBlank @Email String email,
    @NotBlank String password
) { }

// Request DTO cho update (partial)
public record UpdateUserRequest(
    @Email String email,           // optional fields
    String phone
) { }

// Response DTO – trả cho client
public record UserResponse(
    Long id,
    String username,
    String email,
    String phone
    // KHÔNG có password, salary, internalCode
) { }

// Service dùng DTO
@Service
@RequiredArgsConstructor
public class UserService {

    private final UserRepository userRepo;
    private final ModelMapper mapper;   // hoặc MapStruct

    public UserResponse create(CreateUserRequest req) {
        User entity = mapper.map(req, User.class);
        entity.setPassword(passwordEncoder.encode(req.password()));
        User saved = userRepo.save(entity);
        return mapper.map(saved, UserResponse.class);
    }
}
```

### Best practice DTO 2025

| Quy tắc vàng                               | Lý do                                                                 |
|--------------------------------------------|-----------------------------------------------------------------------|
| Dùng **record** (Java 21) cho DTO          | Immutable, ngắn gọn, không cần getter/setter/boilerplate              |
| **Request DTO** và **Response DTO** riêng  | Request có validation, Response có field khác                         |
| Dùng **MapStruct** hoặc **ModelMapper**    | Tự động map Entity ↔ DTO, tránh viết tay                                      |
| Không để **Entity** trong @RequestBody hoặc return API | Bảo mật + tránh N+1 query + over-posting                              |
| Đặt DTO trong package riêng (`dto`, `request`, `response`) | Code sạch, dễ tìm                                                     |

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (15 giây)

“DTO là object chỉ chứa data dùng để chuyển giữa các layer hoặc qua mạng, không có business logic.  
Mục đích chính là tách biệt layer, bảo mật (ẩn field nhạy cảm), tránh over-posting và kiểm soát chính xác payload API.  
Trong Spring Boot hiện nay, **bắt buộc dùng DTO cho request/response**, không trả Entity trực tiếp, và ưu tiên dùng record + MapStruct để map.”

**Câu thần chú dễ nhớ:**

> **“Entity ở trong nhà (DB), DTO ra ngoài đường (API)”**  
> **“Không DTO = expose password + N+1 query + over-posting = sai nặng!”**

## 9.Validation: @Valid, @NotNull…

| Khái niệm                  | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Vai trò chính                                               | So sánh / Lưu ý quan trọng / Best practice 2025                                                                                         |
|----------------------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **Validation trong Spring Boot** (Bean Validation – Jakarta Validation) | “Tự động kiểm tra dữ liệu đầu vào (request, DTO, entity…) theo các rule định nghĩa bằng annotation” | • Validate @RequestBody trong REST API<br>• Validate form submit<br>• Validate @ConfigurationProperties<br>• Validate entity trước save (JPA)<br>• Validate method parameter trong service | Kiểm tra dữ liệu **tại runtime** trước khi xử lý logic      | Dùng **Jakarta Validation 3.0** (trước là Hibernate Validator)<br>Cần `spring-boot-starter-validation` trên classpath               |

### Các annotation validation phổ biến nhất 2025 (phải nhớ)

| Annotation (jakarta.validation.constraints) | Ý nghĩa (1 câu dễ nhớ)                                           | Dùng khi nào? (ví dụ thực tế)                                                                 | Message mặc định / Custom message |
|---------------------------------------------|------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|-----------------------------------|
| **@NotNull**                                | “Không được null”                                               | id, username, email…                                                                          | "{javax.validation.constraints.NotNull.message}" |
| **@NotBlank**                               | “Không null, không empty, không chỉ space”                      | username, password, name (String)                                                             | "{javax.validation.constraints.NotBlank.message}" |
| **@NotEmpty**                               | “Không null và không empty (List, String, Array…)”              | List<OrderItem>, tags…                                                                        | "{javax.validation.constraints.NotEmpty.message}" |
| **@Size(min=, max=)**                       | “Độ dài trong khoảng”                                           | password (min=8, max=50), username (max=30)                                                    | "size must be between {min} and {max}" |
| **@Min / @Max**                             | “Giá trị min/max”                                               | age (@Min(18)), price (@Max(1000000))                                                         | "must be greater than or equal to {value}" |
| **@Positive / @PositiveOrZero**             | “>0 hoặc >=0”                                                   | amount (@Positive), quantity (@PositiveOrZero)                                                | "must be greater than 0" |
| **@Email**                                  | “Phải đúng định dạng email”                                     | email field                                                                                   | "must be a well-formed email address" |
| **@Pattern(regexp=)**                       | “Phải match regex”                                              | phone ("^\\d{10}$"), code ("^[A-Z0-9]{6}$")                                                    | "must match {regexp}" |
| **@Valid**                                  | “Validate cả object nested”                                     | DTO có field là object khác (Address trong User)                                              | Kích hoạt validation cascade |

### Cách dùng chuẩn 2025 (Spring Boot 3 + Java 21)

```java
// Request DTO – validate đầu vào API
public record CreateUserRequest(

    @NotBlank(message = "Tên không được để trống")
    String name,

    @Email(message = "Email không hợp lệ")
    @NotBlank(message = "Email bắt buộc")
    String email,

    @Size(min = 8, max = 50, message = "Mật khẩu phải từ 8-50 ký tự")
    @NotBlank
    String password,

    @Min(value = 18, message = "Tuổi phải >= 18")
    int age,

    @Valid                      // validate nested object
    AddressDTO address          // AddressDTO cũng có các annotation validate
) { }

public record AddressDTO(
    @NotBlank String street,
    @NotBlank String city
) { }
```

```java
@RestController
@RequestMapping("/api/users")
@RequiredArgsConstructor
public class UserController {

    private final UserService userService;

    @PostMapping
    public UserResponse create(@RequestBody @Valid CreateUserRequest request) {
        // Nếu validate fail → Spring tự throw MethodArgumentNotValidException → 400 Bad Request
        return userService.create(request);
    }
}
```

### Xử lý lỗi validation (best practice 2025)

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(MethodArgumentNotValidException ex) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(error ->
            errors.put(error.getField(), error.getDefaultMessage()));

        return ResponseEntity.badRequest().body(new ErrorResponse("VALIDATION_ERROR", errors));
    }
}
```

→ Trả JSON đẹp:
```json
{
  "code": "VALIDATION_ERROR",
  "errors": {
    "email": "Email không hợp lệ",
    "password": "Mật khẩu phải từ 8-50 ký tự"
  }
}
```

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (15 giây)

“Validation trong Spring Boot dùng Bean Validation (Jakarta Validation) với các annotation như @NotNull, @NotBlank, @Size, @Email…  
Bắt buộc dùng @Valid trên @RequestBody để tự động validate DTO đầu vào.  
Nếu validate fail → Spring throw MethodArgumentNotValidException → xử lý tập trung bằng @ControllerAdvice để trả lỗi 400 đẹp cho client.”

**Câu thần chú dễ nhớ:**

> **“@Valid + @NotBlank/@Email/@Size trên DTO = validate tự động, sạch, chuẩn REST API 2025!”**  
> **“Không validate = dữ liệu bậy vào DB = sai nặng!”**

## 10.@ExceptionHandler và @ControllerAdvice.

| Khái niệm                  | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Vai trò chính                                               | So sánh / Lưu ý quan trọng / Best practice 2025                                                                                         |
|----------------------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **@ExceptionHandler**      | “Annotation đánh dấu method sẽ xử lý một hoặc nhiều loại exception trong controller” | • Xử lý exception cục bộ trong một @Controller/@RestController<br>• Exception chỉ xảy ra trong controller đó                     | Xử lý exception **cục bộ** (local)                          | Chỉ hoạt động trong controller chứa nó<br>Ít dùng vì không DRY (lặp code) → ưu tiên @ControllerAdvice                                 |
| **@ControllerAdvice**      | “Class đặc biệt chứa các @ExceptionHandler để xử lý exception toàn cục (global)” | • **99% dự án** – xử lý exception tập trung (validation error, business exception, 404, 500…)<br>• Trả JSON lỗi đẹp cho REST API<br>• Log exception, convert exception | Xử lý exception **toàn cục** cho mọi controller             | Là **global exception handler** – chuẩn cho REST API<br>Có thể kết hợp @Order để ưu tiên<br>Hoạt động nhờ AOP proxy                   |

### So sánh siêu dễ nhớ (phỏng vấn 15 giây là xong)

| Tiêu chí                       | @ExceptionHandler (cục bộ)                          | @ControllerAdvice + @ExceptionHandler (toàn cục)    |
|--------------------------------|------------------------------------------------------|-----------------------------------------------------|
| Phạm vi                        | Chỉ trong controller chứa nó                         | Toàn bộ ứng dụng (mọi controller)                   |
| DRY (Don't Repeat Yourself)    | Không – phải lặp code ở nhiều controller             | Có – viết 1 lần dùng khắp nơi                       |
| Dùng trong thực tế 2025        | Hiếm (chỉ controller đặc biệt)                       | **Bắt buộc** cho mọi REST API                       |
| Trả response đẹp (JSON)        | Có thể nhưng lặp code                                | Dễ dàng + tập trung                                 |
| Log + convert exception        | Khó quản lý                                          | Dễ quản lý                                          |
| Tech lead reaction             | “Dùng tạm được”                                      | “Chuẩn! Đây là cách đúng”                           |

### Ví dụ thực tế chuẩn 2025 (Spring Boot 3 + REST API)

```java
// Global exception handler – BẮT BUỘC có trong mọi dự án
@RestControllerAdvice   // ← kết hợp @ControllerAdvice + @ResponseBody (trả JSON)
@Order(Ordered.HIGHEST_PRECEDENCE)   // ưu tiên cao nhất nếu có nhiều Advice
public class GlobalExceptionHandler {

    // 1. Validation error (@Valid fail)
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(MethodArgumentNotValidException ex) {
        Map<String, String> errors = ex.getBindingResult().getFieldErrors()
            .stream()
            .collect(Collectors.toMap(
                FieldError::getField,
                FieldError::getDefaultMessage,
                (a, b) -> a));   // merge nếu trùng field

        ErrorResponse resp = new ErrorResponse("VALIDATION_ERROR", errors);
        return ResponseEntity.badRequest().body(resp);
    }

    // 2. Business exception tự định nghĩa
    @ExceptionHandler(BusinessException.class)
    public ResponseEntity<ErrorResponse> handleBusiness(BusinessException ex) {
        ErrorResponse resp = new ErrorResponse(ex.getCode(), ex.getMessage());
        return ResponseEntity.status(ex.getStatus()).body(resp);
    }

    // 3. Not found
    @ExceptionHandler(EntityNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(EntityNotFoundException ex) {
        ErrorResponse resp = new ErrorResponse("NOT_FOUND", ex.getMessage());
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(resp);
    }

    // 4. Fallback cuối cùng (500)
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleAll(Exception ex) {
        log.error("Lỗi không mong muốn", ex);   // log full stack trace
        ErrorResponse resp = new ErrorResponse("SYSTEM_ERROR", "Đã có lỗi xảy ra");
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(resp);
    }
}
```

Response JSON đẹp (client dễ xử lý):

```json
{
  "code": "VALIDATION_ERROR",
  "errors": {
    "email": "Email không hợp lệ",
    "password": "Mật khẩu phải từ 8 ký tự"
  }
}
```

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (15 giây)

“@ExceptionHandler đánh dấu method xử lý exception.  
Khi kết hợp với @ControllerAdvice (hoặc @RestControllerAdvice) thì trở thành global exception handler – xử lý exception tập trung cho toàn ứng dụng.  
Trong Spring Boot REST API hiện nay, **bắt buộc có @RestControllerAdvice** để xử lý validation error, business exception, 404/500 và trả JSON lỗi đẹp cho client.”

**Câu thần chú dễ nhớ:**

> **“@ExceptionHandler cục bộ = ít dùng**  
> **@ControllerAdvice + @ExceptionHandler = global, chuẩn REST API 2025!”**

## 11. Các status code phổ biến.

### Các HTTP Status Code phổ biến nhất trong REST API (2025)

Dưới đây là bảng các status code **hay dùng nhất** trong Spring Boot REST API hiện đại, xếp theo nhóm (1xx–5xx).  
Bạn nên nhớ ít nhất 15–20 cái trong bảng này để phỏng vấn/pass code review dễ dàng.

| Nhóm | Status Code | Ý nghĩa (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Ví dụ Spring Boot (@ResponseStatus hoặc ResponseEntity) |
|------|-------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|
| **2xx – Success** | **200 OK**                  | “Thành công, trả data bình thường”                              | GET chi tiết, POST thành công nhưng trả data (không chuẩn REST lắm)                                                                | `ResponseEntity.ok(user)`                               |
|      | **201 Created**             | “Tạo mới thành công, thường kèm Location header”                | POST tạo resource mới (user, order)                                                                                        | `ResponseEntity.created(uri).body(dto)`                 |
|      | **202 Accepted**            | “Request đã được chấp nhận nhưng xử lý async (chưa xong)”       | Gửi job nặng (batch, gửi email hàng loạt)                                                                                  | Async task                                              |
|      | **204 No Content**          | “Thành công nhưng không trả body”                               | DELETE thành công, PUT/PATCH thành công nhưng không cần trả data                                                                   | `ResponseEntity.noContent().build()`                    |
| **3xx – Redirection** | **301 Moved Permanently**    | “Resource chuyển URL vĩnh viễn”                                 | Ít dùng trong API                                                                                                          |                                                         |
|      | **302 Found**               | “Tạm thời redirect”                                             | Ít dùng trong API                                                                                                          |                                                         |
|      | **304 Not Modified**        | “Data không thay đổi – dùng cache”                              | GET với If-Modified-Since hoặc ETag                                                                                        | Cache                                           |
| **4xx – Client Error** | **400 Bad Request**         | “Request sai cú pháp hoặc validate fail”                        | @Valid fail, param sai, JSON malformed                                                                                     | Validation error, wrong param                           |
|      | **401 Unauthorized**        | “Chưa authenticate (thiếu token)”                               | JWT missing hoặc invalid                                                                                                   | Security config                                         |
|      | **403 Forbidden**           | “Đã authenticate nhưng không có quyền”                          | User không có role ADMIN                                                                                                   | @PreAuthorize                                           |
|      | **404 Not Found**           | “Resource không tồn tại”                                        | GET /users/999 (id không có)                                                                                               | EntityNotFoundException                                 |
|      | **405 Method Not Allowed**  | “Method không hỗ trợ cho URL này”                               | POST vào endpoint chỉ cho GET                                                                                              | Spring tự trả                                           |
|      | **409 Conflict**            | “Trạng thái hiện tại xung đột (ví dụ duplicate)”                 | Tạo user với username đã tồn tại                                                                                           | Business validation                                     |
|      | **415 Unsupported Media Type** | “Content-Type không hỗ trợ”                                  | Gửi XML thay vì JSON                                                                                                       |                                                         |
|      | **422 Unprocessable Entity** | “Validate fail nhưng cú pháp đúng” (WebDAV)                     | Validate business phức tạp (số dư không đủ)                                                                                | Popular cho validation error                            |
| **5xx – Server Error** | **500 Internal Server Error**| “Lỗi server không mong muốn”                                    | Exception không bắt được, bug code                                                                                         | Fallback cuối cùng                                      |
|      | **502 Bad Gateway**         | “Gateway/proxy lỗi”                                             | API gọi backend khác bị lỗi                                                                                                |                                                         |
|      | **503 Service Unavailable** | “Server tạm thời quá tải hoặc maintenance”                      | Circuit breaker open, rate limit                                                                                           | Resilience4j                                            |

### Best practice status code REST API 2025 (Spring Boot)

| Quy tắc vàng                               | Lý do                                                                 |
|--------------------------------------------|-----------------------------------------------------------------------|
| **POST thành công → 201 Created**          | Chuẩn REST + kèm Location header                                      |
| **DELETE thành công → 204 No Content**     | Không trả body                                                        |
| **Validation error → 400 hoặc 422**        | 400 cho syntax, 422 cho semantic (popular hơn)                        |
| **Business error → 409 Conflict hoặc 400** | 409 cho duplicate/conflict                                            |
| **Not found → 404**                        | Bắt buộc                                                              |
| **Lỗi server → 500**                       | Chỉ fallback cuối cùng                                                |

### Ví dụ thực tế Spring Boot 2025

```java
@PostMapping
public ResponseEntity<UserDTO> create(@RequestBody @Valid CreateUserRequest req) {
    UserDTO dto = userService.create(req);
    URI location = URI.create("/api/users/" + dto.id());
    return ResponseEntity.created(location).body(dto);   // 201 + Location
}

@DeleteMapping("/{id}")
public ResponseEntity<Void> delete(@PathVariable Long id) {
    userService.delete(id);
    return ResponseEntity.noContent().build();            // 204
}
```

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (15 giây)

“Các status code phổ biến nhất trong REST API:  
200 OK cho GET thành công, 201 Created cho POST, 204 No Content cho DELETE,  
400 Bad Request hoặc 422 cho validation error, 404 Not Found, 401/403 cho security,  
409 Conflict cho business conflict, 500 cho server error.  
Trong Spring Boot hiện nay, luôn trả đúng status code + JSON error body để client xử lý dễ dàng.”

**Câu thần chú dễ nhớ:**

> **“2xx = thành công (201 create, 204 delete)**  
> **4xx = lỗi client (400 validate, 404 not found, 401/403 auth)**  
> **5xx = lỗi server (500 fallback)”**

## 12.Pagination chuẩn nên implement thế nào?

| Khái niệm                  | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Vai trò chính                                               | Best practice / Lưu ý quan trọng 2025                                                                                         |
|----------------------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **Pagination chuẩn**       | “Chia dữ liệu lớn thành các trang nhỏ, trả về kèm thông tin metadata để client điều hướng” | • API list user, order, product, transaction… (kết quả > 20–50 item)<br>• Mobile/web grid/table<br>• Export báo cáo (không paginate thì chậm) | Trả dữ liệu **hiệu quả, nhanh**, tránh tải hết 1 lúc        | **Page-based** (page + size) là chuẩn nhất REST API<br>HATEOAS (link next/prev) là lý tưởng nhưng ít dùng thực tế<br>Luôn trả metadata |

### Cách implement chuẩn nhất 2025 (Spring Boot 3 + Spring Data JPA)

**Cách khuyến nghị 99% dự án (ngân hàng/Shopee/VPBank):** Dùng **Spring Data Page<T>**

#### 1. Repository (siêu đơn giản)

```java
public interface UserRepository extends JpaRepository<User, Long> {

    Page<User> findByStatus(String status, Pageable pageable);   // tự động paginate

    // hoặc query phức tạp
    @Query("SELECT u FROM User u WHERE u.name LIKE %:name%")
    Page<User> search(@Param("name") String name, Pageable pageable);
}
```

#### 2. Service

```java
@Service
@RequiredArgsConstructor
public class UserService {

    private final UserRepository userRepo;

    public Page<UserDTO> getUsers(String status, int page, int size, String sort) {
        Sort sortObj = Sort.by(Sort.Direction.fromString(sortDirection), sortField);
        Pageable pageable = PageRequest.of(page, size, sortObj);

        Page<User> entityPage = userRepo.findByStatus(status, pageable);
        return entityPage.map(user -> mapper.map(user, UserDTO.class));
    }
}
```

#### 3. Controller – trả metadata đầy đủ

```java
@GetMapping("/users")
public ResponseEntity<PageResponse<UserDTO>> getUsers(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "20") int size,
        @RequestParam(defaultValue = "id,desc") String sort,
        @RequestParam(required = false) String status) {

    Page<UserDTO> userPage = userService.getUsers(status, page, size, sort);

    PageResponse<UserDTO> response = new PageResponse<>(
        userPage.getContent(),
        userPage.getNumber(),
        userPage.getSize(),
        userPage.getTotalElements(),
        userPage.getTotalPages(),
        userPage.isLast()
    );

    return ResponseEntity.ok(response);
}
```

#### 4. Response DTO (metadata đầy đủ – client dễ paginate)

```java
public record PageResponse<T>(
    List<T> content,          // dữ liệu trang hiện tại
    int page,                 // trang hiện tại (0-based)
    int size,                 // số item/trang
    long totalElements,       // tổng số item
    int totalPages,           // tổng số trang
    boolean last              // có phải trang cuối không
) { }
```

Response JSON đẹp:

```json
{
  "content": [ { "id": 1, "name": "John" }, ... ],
  "page": 0,
  "size": 20,
  "totalElements": 156,
  "totalPages": 8,
  "last": false
}
```

### Các cách pagination khác (ít dùng hơn nhưng cần biết)

| Cách                  | Ưu điểm                                      | Nhược điểm                                      | Dùng khi nào 2025 |
|-----------------------|----------------------------------------------|-------------------------------------------------|-------------------|
| **Cursor-based** (keyset) | Ổn định khi data thay đổi (insert/delete)    | Phức tạp hơn, không hỗ trợ jump to page        | Feed infinite scroll (Facebook, Twitter) |
| **Offset-based** (offset + limit) | Dễ implement                                 | Không ổn định khi data thay đổi, chậm với offset lớn | Ít dùng           |

### Best practice pagination 2025

| Quy tắc vàng                               | Lý do                                                                 |
|--------------------------------------------|-----------------------------------------------------------------------|
| Mặc định **page=0, size=20**               | Frontend dễ dùng (0-based)                                            |
| Max size **100–200**                       | Tránh client request quá lớn → chậm server                             |
| Luôn trả **totalElements + totalPages**    | Client tính pagination UI dễ                                          |
| Sort mặc định **id,desc** hoặc **createdAt,desc** | Kết quả ổn định                                                       |
| Dùng **Page<T>** của Spring Data           | Tự động xử lý count query + metadata                                  |

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (15 giây)

“Pagination chuẩn trong Spring Boot dùng Spring Data Page<T> – trả list kèm metadata (page, size, totalElements, totalPages).  
Cách implement: Pageable trong repository → map sang DTO → trả PageResponse với metadata đầy đủ.  
2025 bắt buộc trả totalPages để client render pagination UI, mặc định page=0 size=20, và limit max size để tránh load nặng.”

**Câu thần chú dễ nhớ:**

> **“Page<User> từ repository → map DTO → trả PageResponse với totalPages!”**  
> **“Không pagination = API chậm, client chết!”**

## 12. CORS là gì? Khi nào lỗi? (Frontend rất hay bị)

| Khái niệm      | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Vai trò chính                                               | So sánh / Lưu ý quan trọng / Best practice 2025                                                                                         |
|----------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **CORS (Cross-Origin Resource Sharing)** | “Cơ chế bảo mật của browser – chỉ cho phép website A gọi API của website B nếu B **cho phép**” | • Frontend (React, Vue, Angular) chạy ở domain/port khác backend (Spring Boot API)<br>• Ví dụ: frontend `http://localhost:3000` gọi API `http://localhost:8080`<br>• Production: frontend `https://myapp.com` gọi API `https://api.myapp.com` hoặc subdomain khác | Browser **block** request cross-origin nếu backend không bật CORS | Không phải lỗi server mà là **lỗi browser bảo vệ người dùng**<br>Lỗi nổi tiếng: “has been blocked by CORS policy” trong console frontend |

### Khi nào bị lỗi CORS? (Frontend hay gặp nhất)

| Tình huống thực tế 2025 (frontend dev hay khóc)                  | Lỗi console hiện gì?                                                                 | Nguyên nhân gốc rễ |
|------------------------------------------------------------------|--------------------------------------------------------------------------------------|---------------------|
| Frontend `localhost:3000` gọi API `localhost:8080`               | `Access to fetch at 'http://localhost:8080/api/users' from origin 'http://localhost:3000' has been blocked by CORS policy` | Backend chưa bật CORS |
| Frontend `https://myapp.com` gọi API `https://api.myapp.com`     | `No 'Access-Control-Allow-Origin' header is present on the requested resource`       | Backend không trả header `Access-Control-Allow-Origin` |
| Gửi request có header custom (Authorization, Content-Type…)     | Preflight request (OPTIONS) bị block                                                 | Backend không trả `Access-Control-Allow-Headers` |
| Gửi cookie/credential (withCredentials = true)                  | `Credentials flag is true but Access-Control-Allow-Credentials is not 'true'`        | Backend không bật `Access-Control-Allow-Credentials: true` |
| Production frontend gọi API dev hoặc ngược lại                   | Lỗi tương tự trên                                                                    | Origin khác nhau (domain, subdomain, port, protocol http/https) |

### Cách fix lỗi CORS chuẩn 2025 (Spring Boot backend)

**Cách tốt nhất (global – dùng 99%)**:

```java
@Configuration
public class CorsConfig {

    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOriginPatterns(List.of("http://localhost:3000", "https://myapp.com", "https://*.myapp.com")); // tốt hơn *
        config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE", "OPTIONS"));
        config.setAllowedHeaders(List.of("*"));
        config.setAllowCredentials(true);   // nếu cần gửi cookie/JWT

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", config);
        return source;
    }
}
```

**Cách nhanh dev (không dùng production)**:

```java
@CrossOrigin(origins = "*")   // trên @RestController hoặc method cụ thể
```

### Best practice CORS production 2025

| Quy tắc vàng                               | Lý do                                                                 |
|--------------------------------------------|-----------------------------------------------------------------------|
| Dùng **allowedOriginPatterns** thay `*`    | Bảo mật hơn, hỗ trợ subdomain                                         |
| Nếu cần cookie → `allowCredentials(true)` + origin cụ thể | Không dùng `*` với credentials                                        |
| Bật **maxAge(3600)** để cache preflight    | Giảm OPTIONS request                                                  |
| Production **không dùng @CrossOrigin("*")**| Rủi ro bảo mật cao                                                    |

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (15 giây)

“CORS là cơ chế bảo mật của browser block request cross-origin nếu backend không trả header Access-Control-Allow-Origin.  
Lỗi hay gặp nhất khi frontend và backend khác domain/port/protocol.  
Trong Spring Boot, fix bằng global CorsConfigurationSource bean với allowedOriginPatterns và allowCredentials(true) nếu cần cookie.  
Production tuyệt đối không dùng `*` để tránh rủi ro bảo mật.”

**Câu thần chú dễ nhớ:**

> **“CORS = Browser block vì backend chưa cho phép origin”**  
> **“Fix: global config + origin patterns + credentials cẩn thận!”**

## 13. GRAPHQL trong java

| Khái niệm                  | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Vai trò chính                                               | So sánh / Lưu ý quan trọng / Best practice 2025                                                                                         |
|----------------------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **GraphQL trong Java**     | “API query language cho client tự quyết định lấy đúng data cần, thay vì REST fixed response” | • Frontend phức tạp (React, Vue, mobile) cần data linh hoạt<br>• Mobile app tiết kiệm bandwidth (lấy ít field)<br>• Microservices cần aggregate data từ nhiều service<br>• Dashboard, admin page có nhiều view khác nhau<br>• Dự án lớn thay thế dần REST (Shopee, Tiki, VPBank đang dùng) | Client **tự query** chính xác data cần → over-fetching/under-fetching = 0 | So với REST: linh hoạt hơn, ít endpoint hơn, nhưng phức tạp server hơn<br>Spring Boot có hỗ trợ chính thức từ 2020 (Spring GraphQL)     |

### GraphQL vs REST – So sánh siêu dễ nhớ (phỏng vấn hay hỏi)

| Tiêu chí                       | REST (cổ điển)                                       | GraphQL (hiện đại 2025)                                     |
|--------------------------------|------------------------------------------------------|-------------------------------------------------------------|
| Endpoint                       | Nhiều endpoint (/users, /users/123/orders…)          | **Chỉ 1 endpoint** (/graphql)                               |
| Response                       | Fixed – server quyết định trả gì                     | Client quyết định trả gì (query chính xác field cần)        |
| Over-fetching/under-fetching   | Có (trả thừa hoặc thiếu field)                       | Không có                                                    |
| Versioning                     | /v1/users, /v2/users…                                | Không cần version (client tự chọn field)                    |
| HTTP method                    | GET, POST, PUT, DELETE…                              | Chủ yếu POST (query trong body)                             |
| Cache                          | Dễ cache (HTTP cache, CDN)                           | Khó cache hơn (cần persisted query, Apollo cache)           |
| Error handling                 | Status code 4xx/5xx                                  | Luôn 200 OK + errors trong JSON                              |
| Tooling                        | Swagger/OpenAPI                                      | GraphiQL, GraphQL Playground, Apollo Studio                 |
| Dùng trong thực tế 2025        | Vẫn 80% API                                          | 20% và tăng nhanh (frontend phức tạp, mobile, aggregation)  |

### Cách implement GraphQL trong Spring Boot chuẩn 2025

Spring Boot 3 + **Spring for GraphQL** (từ Spring Boot 2.7, chính thức từ 3.0)

#### 1. Dependency (pom.xml)

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-graphql</artifactId>
</dependency>
<!-- Nếu dùng testing -->
<dependency>
    <groupId>org.springframework.graphql</groupId>
    <artifactId>spring-graphql-test</artifactId>
    <scope>test</scope>
</dependency>
```

#### 2. Schema (resources/graphql/schema.graphqls)

```graphql
type Query {
    user(id: ID!): User
    users(page: Int, size: Int): [User!]
}

type User {
    id: ID!
    username: String!
    email: String!
    orders: [Order!]        # nested
}

type Order {
    id: ID!
    amount: Float!
    status: String!
}
```

#### 3. Controller (GraphQL Java)

```java
@GraphQlController   // thay @RestController
@RequiredArgsConstructor
public class UserGraphQlController {

    private final UserService userService;
    private final OrderService orderService;

    @QueryMapping        // map với Query.user
    public User user(@Argument Long id) {
        return userService.findById(id);
    }

    @QueryMapping
    public List<User> users(@Argument Integer page, @Argument Integer size) {
        return userService.findAll(page, size);
    }

    // Nested resolver – tự động gọi khi client query orders
    @SchemaMapping(typeName = "User", field = "orders")
    public List<Order> orders(User user) {
        return orderService.findByUserId(user.getId());
    }
}
```

#### 4. Client query ví dụ

```graphql
# Client chỉ lấy những field cần → không over-fetching
{
  user(id: "123") {
    username
    email
    orders {
      amount
      status
    }
  }
}
```

→ Server chỉ trả đúng những field này, không thừa.

### Tooling hỗ trợ 2025

- **GraphiQL** hoặc **GraphQL Playground** tự động bật tại `/graphiql` hoặc `/playground`
- **Altair**, **Insomnia**, **Postman** hỗ trợ GraphQL tốt
- **Apollo Studio** cho monitoring production

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (15 giây)

“GraphQL là query language cho API – client tự quyết định lấy đúng field cần, giải quyết over-fetching/under-fetching của REST.  
Trong Java/Spring Boot hiện nay dùng Spring for GraphQL – chỉ 1 endpoint /graphql, schema.graphqls + @GraphQlController.  
Dùng GraphQL khi frontend phức tạp cần data linh hoạt hoặc mobile tiết kiệm bandwidth – còn REST vẫn dùng cho API đơn giản.”

**Câu thần chú dễ nhớ:**

> **“REST = nhiều endpoint, fixed response**  
> **GraphQL = 1 endpoint, client tự query field cần → không thừa không thiếu!”**

