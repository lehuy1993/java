## 1.Authentication vs Authorization

### Authentication vs Authorization – So sánh rõ ràng (2025)

| Tiêu chí                  | **Authentication (Xác thực)**                          | **Authorization (Phân quyền)**                          |
|---------------------------|--------------------------------------------------------|---------------------------------------------------------|
| **Ý nghĩa**               | “Bạn là ai?” – Kiểm tra danh tính người dùng           | “Bạn được làm gì?” – Kiểm tra quyền hạn sau khi xác thực |
| **Câu hỏi cốt lõi**       | “Người này có phải là John không?”                     | “John có quyền xóa user không?”                         |
| **Thời điểm xảy ra**      | Trước tiên – khi login/register                        | Sau authentication – khi gọi API/action                 |
| **Ví dụ thực tế**         | Nhập username/password → trả JWT token                 | User có token → gọi `/users/123/delete` → check role ADMIN |
| **Công cụ phổ biến 2025** | JWT, OAuth2, OpenID Connect, Session/Cookie            | Role-based (RBAC), Permission-based (ABAC), Spring Security @PreAuthorize |
| **Lỗi thường gặp**        | 401 Unauthorized (thiếu token, sai pass)               | 403 Forbidden (có token nhưng không đủ quyền)           |
| **Spring Boot implement** | `AuthenticationManager`, `JwtAuthenticationFilter`     | `@PreAuthorize("hasRole('ADMIN')")`, `AccessDeniedHandler` |
| **Tương tự đời thực**     | Kiểm tra CMND/passport tại cửa (bạn là ai)             | Kiểm tra vé VIP mới cho vào khu VIP (bạn được làm gì)   |

### Ví dụ minh hoạ thực tế 2025 (Spring Boot REST API)

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    @GetMapping("/{id}")
    @PreAuthorize("hasRole('USER') or hasRole('ADMIN')")   // Authorization
    public UserDTO getUser(@PathVariable Long id) {
        return userService.findById(id);
    }

    @DeleteMapping("/{id}")
    @PreAuthorize("hasRole('ADMIN')")                      // Authorization – chỉ ADMIN mới xóa
    public void delete(@PathVariable Long id) {
        userService.delete(id);
    }
}

// Authentication: Filter kiểm tra JWT token
@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain chain)
            throws ServletException, IOException {
        // Kiểm tra token → nếu hợp lệ → set Authentication vào SecurityContext
        // Nếu sai → 401 Unauthorized
    }
}
```

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (15 giây)

“Authentication là quá trình xác minh danh tính người dùng (login, token), trả 401 nếu sai.  
Authorization là kiểm tra quyền hạn sau khi xác thực, trả 403 nếu không đủ quyền.  
Trong Spring Boot hiện nay, authentication dùng JWT/OAuth2, authorization dùng @PreAuthorize hoặc method security.”

**Câu thần chú dễ nhớ:**

> **“Authentication = ‘Bạn là ai?’ → 401 nếu sai**  
> **Authorization = ‘Bạn được làm gì?’ → 403 nếu không đủ quyền”**

## 2.Filter Chain trong Spring Security 6.

| Khái niệm                  | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Vai trò chính                                               | So sánh / Lưu ý quan trọng / Best practice 2025                                                                                         |
|----------------------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **Filter Chain trong Spring Security 6** | “Chuỗi các filter (lớp lọc) được Spring Security gọi theo thứ tự để xử lý mọi request HTTP” | • Mọi ứng dụng Spring Boot có Security (REST API, MVC, OAuth2…)<br>• Xử lý authentication, authorization, CORS, CSRF, logging, rate limiting… | **Bộ lọc bảo mật** – kiểm tra và xử lý request trước khi đến controller | Là **chuỗi filter** (FilterChainProxy) – mỗi filter làm 1 việc, có thể tùy chỉnh thứ tự<br>Spring Security 6 (từ 2022) dùng **SecurityFilterChain** bean |

### Filter Chain trong Spring Security 6 hoạt động thế nào? (2025)

Spring Security 6 (từ Spring Boot 3) dùng **SecurityFilterChain** – không còn **HttpSecurity** trực tiếp như trước.

#### 1. Cấu trúc Filter Chain

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/public/**").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .oauth2Login(Customizer.withDefaults())   // OAuth2
            .csrf(csrf -> csrf.disable())             // disable CSRF cho REST API
            .cors(Customizer.withDefaults())          // CORS
            .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS)); // stateless JWT

        return http.build();   // Trả về SecurityFilterChain
    }
}
```

- **SecurityFilterChain** là bean – Spring Boot tự động đăng ký vào **FilterChainProxy**.
- **FilterChainProxy** là filter duy nhất trong servlet chain → nó gọi **chuỗi filter nội bộ** của Spring Security.

#### 2. Các filter phổ biến trong chuỗi (thứ tự mặc định – 2025)

| Thứ tự | Filter (tên class)                          | Vai trò chính                                                                 |
|--------|---------------------------------------------|-------------------------------------------------------------------------------|
| 1      | **SecurityContextPersistenceFilter**        | Load/save SecurityContext (authentication) từ request/session                |
| 2      | **LogoutFilter**                            | Xử lý logout (/logout)                                                        |
| 3      | **CsrfFilter**                              | Kiểm tra CSRF token (nếu bật)                                                 |
| 4      | **CorsFilter**                              | Xử lý CORS (nếu config)                                                       |
| 5      | **AuthenticationFilter** (ví dụ: UsernamePasswordAuthenticationFilter) | Xử lý login form (username/password)                                          |
| 6      | **OAuth2LoginAuthenticationFilter**         | Xử lý OAuth2 login (Google, GitHub…)                                          |
| 7      | **AuthorizationFilter** (mới từ Spring Security 6) | Kiểm tra quyền (@PreAuthorize, hasRole…)                                      |
| 8      | **ExceptionTranslationFilter**              | Catch exception → chuyển thành 401/403 response                               |
| 9      | **FilterSecurityInterceptor**               | Cuối cùng – thực thi authorization                                            |

#### 3. Thứ tự filter quan trọng nhất (2025)

- **SecurityContextPersistenceFilter** → đầu tiên (lấy auth từ trước)
- **Authentication** filters (login, OAuth2, JWT…) → giữa
- **Authorization** filters → cuối (kiểm tra quyền)

### Best practice SecurityFilterChain 2025 (Spring Boot 3)

```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    http
        // 1. Disable CSRF cho REST API stateless
        .csrf(csrf -> csrf.disable())

        // 2. CORS – dùng CorsConfigurationSource bean
        .cors(Customizer.withDefaults())

        // 3. Authorization rules
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/api/public/**", "/actuator/health").permitAll()
            .requestMatchers("/api/admin/**").hasRole("ADMIN")
            .anyRequest().authenticated()
        )

        // 4. JWT hoặc OAuth2
        .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()))

        // 5. Stateless session (JWT)
        .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))

        // 6. Exception handling
        .exceptionHandling(ex -> ex.authenticationEntryPoint(jwtAuthEntryPoint));

    return http.build();
}
```

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (20 giây)

“Filter Chain trong Spring Security 6 là chuỗi các filter được gọi theo thứ tự để xử lý request HTTP – SecurityFilterChain là bean chính định nghĩa chuỗi này.  
Các filter quan trọng: SecurityContextPersistenceFilter (lưu auth), Authentication filters (login/JWT/OAuth2), AuthorizationFilter (kiểm tra quyền), ExceptionTranslationFilter (xử lý lỗi).  
Trong Spring Boot 3, dùng HttpSecurity để config chain – stateless cho REST API, CORS, CSRF disable, và authorization bằng hasRole/hasAuthority.”

**Câu thần chú dễ nhớ:**

> **“SecurityFilterChain = chuỗi filter bảo mật**  
> **Authentication trước → Authorization sau → Exception cuối”**

## 3.BCrypt dùng để làm gì?

| Khái niệm      | Là gì? (1 câu dễ nhớ)                                           | Dùng khi nào? / Tình huống thực tế 100% (2025)                                                                                   | Vai trò chính                                               | So sánh / Lưu ý quan trọng / Best practice 2025                                                                                         |
|----------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **BCrypt**     | “Thuật toán mã hóa mật khẩu một chiều, có salt và work factor để chống brute-force” | • **Lưu mật khẩu người dùng** trong DB (login, đăng ký)<br>• Xác thực khi login (so sánh hash)<br>• Bất kỳ hệ thống nào cần bảo mật mật khẩu (Spring Security, Node.js, Django…) | **Hash mật khẩu an toàn** – không thể reverse để lấy pass gốc | Là **best practice chuẩn** cho hashing mật khẩu từ 2000 đến nay<br>Được Spring Security dùng mặc định trong `BCryptPasswordEncoder`        |

### BCrypt hoạt động thế nào? (giải thích đơn giản)

1. **Salt tự động**: Mỗi lần hash, BCrypt tự tạo salt ngẫu nhiên → ngay cả cùng 1 password cũng ra hash khác nhau.
2. **Work factor (cost)**: Tham số “cost” (mặc định 10–12) → càng cao càng tốn CPU/time để hash → chống brute-force.
   - Cost 10: ~0.1 giây/hash
   - Cost 12: ~0.4 giây/hash (mặc định Spring)
   - Cost 14: ~1.6 giây/hash (dùng khi cần bảo mật cực cao)
3. **Kết quả hash**: Dạng `$2a$10$...` (bao gồm version, cost, salt, hash)

Ví dụ hash:
```text
$2a$12$abcdefghijklmnopqrstuvwx.yz1234567890abcdefghi
```

Khi login:
- User nhập pass → BCrypt hash với **cùng salt + cost** từ DB → so sánh hash.
- Nếu khớp → login OK.

### Ví dụ thực tế 2025 (Spring Boot + Spring Security)

```java
// 1. Config BCryptPasswordEncoder (mặc định Spring Boot)
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder(12);  // cost 12 – cân bằng tốc độ & bảo mật
}

// 2. Khi đăng ký
@Service
@RequiredArgsConstructor
public class UserService {

    private final UserRepository userRepo;
    private final PasswordEncoder passwordEncoder;

    public User register(RegisterRequest req) {
        User user = new User();
        user.setUsername(req.username());
        user.setPassword(passwordEncoder.encode(req.password()));  // hash mật khẩu
        return userRepo.save(user);
    }
}

// 3. Khi login – Spring Security tự so sánh
// UserDetailsService + BCryptPasswordEncoder tự động khớp
```

### So sánh BCrypt vs các thuật toán hash mật khẩu khác (2025)

| Thuật toán       | Bảo mật (2025) | Tốc độ hash | Chống brute-force | Dùng trong Spring Boot mặc định |
|------------------|----------------|-------------|-------------------|---------------------------------|
| **BCrypt**       | Cao            | Chậm (có cost) | Rất tốt (work factor) | **Có** (mặc định)               |
| Argon2           | Cao nhất       | Chậm        | Tốt nhất          | Không mặc định (cần thêm lib)   |
| PBKDF2           | Trung bình     | Trung bình  | Trung bình        | Không mặc định                  |
| SHA-256          | Thấp           | Nhanh       | Rất kém           | **Không dùng** cho mật khẩu     |

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (15 giây)

“BCrypt là thuật toán hash mật khẩu một chiều, tự động thêm salt và work factor để chống brute-force.  
Nó được Spring Security dùng mặc định trong `BCryptPasswordEncoder` với cost 10–12.  
Trong production 2025, **bắt buộc dùng BCrypt (hoặc Argon2) để lưu mật khẩu**, không bao giờ lưu plain text hay hash nhanh như SHA.”

**Câu thần chú dễ nhớ:**

> **“Mật khẩu = BCrypt.encode() khi đăng ký**  
> **Login = passwordEncoder.matches(rawPass, hashedPass)”**

## 4. JWT là gì? Hoạt động thế nào?

### JWT là gì?

**JWT** (JSON Web Token) là một **chuẩn mở** (RFC 7519) để truyền thông tin an toàn giữa các bên dưới dạng **chuỗi JSON** đã được mã hóa (signed) và có thể mã hóa (encrypted).

- **Cấu trúc cơ bản**: JWT gồm **3 phần** nối với nhau bằng dấu chấm (`.`):  
  `header.payload.signature`

  - **Header**: Thông tin về thuật toán mã hóa (thường là `HS256`, `RS256`) và loại token (`JWT`).
  - **Payload**: Dữ liệu thực tế (claims) – ví dụ: user ID, role, thời gian hết hạn (`exp`).
  - **Signature**: Phần chữ ký số – đảm bảo token không bị thay đổi.

Ví dụ JWT:  
`eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c`

### JWT hoạt động thế nào? (Quy trình thực tế 2025)

1. **User login**:
   - Client gửi username + password đến server.
   - Server kiểm tra đúng → tạo JWT:
     - Header: `{ "alg": "HS256", "typ": "JWT" }`
     - Payload: `{ "sub": "user123", "name": "John", "role": "ADMIN", "exp": 1698765432 }`
     - Signature: mã hóa header + payload + secret key (HS256) hoặc private key (RS256).

2. **Server trả token**:
   - Trả JWT trong response (thường trong header `Authorization: Bearer <token>` hoặc cookie).

3. **Client lưu token**:
   - Lưu vào `localStorage`, `sessionStorage`, hoặc `HttpOnly cookie` (tùy security).

4. **Mỗi request sau**:
   - Client gửi token trong header:  
     `Authorization: Bearer eyJhbGciOiJIUzI1Ni...`
   - Server **không cần tra DB** → chỉ cần:
     - Kiểm tra chữ ký (signature) → đảm bảo token không bị sửa.
     - Kiểm tra `exp` (expiration) → chưa hết hạn.
     - Kiểm tra `iat`, `nbf` (nếu có) → thời gian hợp lệ.
     - Kiểm tra claims (role, sub…) → phân quyền.

5. **Logout** (không cần logout thật):
   - Client xóa token → server không lưu session → stateless.

### JWT có 2 loại chính (2025)

| Loại                | Mô tả                                                                 | Bảo mật | Dùng khi nào? |
|---------------------|-----------------------------------------------------------------------|---------|---------------|
| **Symmetric (HS256)** | Dùng **1 secret key** (server và client biết chung)                   | Thấp hơn | API nội bộ, đơn giản |
| **Asymmetric (RS256)** | Server dùng **private key** ký, client dùng **public key** verify     | Cao hơn | API public, OAuth2, OpenID Connect |

### Best practice JWT 2025 (Spring Boot + Security)

| Quy tắc vàng                               | Lý do                                                                 |
|--------------------------------------------|-----------------------------------------------------------------------|
| **Không lưu data nhạy cảm** (password, SSN…) trong payload | Payload chỉ base64 → ai cũng đọc được (dù không sửa được)             |
| **Thời gian hết hạn ngắn** (15–60 phút)    | Giảm rủi ro khi token bị lộ                                               |
| **Refresh token** (long-lived)             | Để client refresh access token mà không login lại                        |
| **Dùng RS256** cho production              | Public key có thể public → không sợ lộ secret key                        |
| **Validate `iss`, `aud`, `exp`**           | Ngăn token giả mạo từ service khác                                        |
| **Lưu token ở HttpOnly cookie** (nếu web)  | Chống XSS (không đọc được từ JS)                                          |
| **Không dùng session**                     | Stateless → dễ scale                                                      |

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (20 giây)

“JWT là JSON Web Token – chuẩn truyền thông tin an toàn giữa client-server, gồm header, payload, signature.  
Hoạt động: server tạo token khi login → client gửi token mỗi request → server verify chữ ký + claims mà không cần tra DB (stateless).  
Trong Spring Boot hiện nay, dùng `spring-boot-starter-security` + `jwt` để auth stateless, với RS256 cho production và refresh token để session dài.”

**Câu thần chú dễ nhớ:**

> **“JWT = token chứa claims + chữ ký, server verify mà không lưu session”**  
> **“Stateless, scalable, bảo mật với RS256 + exp ngắn”**

## 5.OAuth2 là gì?

### OAuth 2.0 là gì?

**OAuth 2.0** (Open Authorization 2.0) là **chuẩn ủy quyền mở** (authorization framework) cho phép ứng dụng bên thứ ba (client) truy cập tài nguyên của người dùng trên một dịch vụ (resource server) **mà không cần biết mật khẩu** của người dùng.

Nói đơn giản:  
“Bạn cho phép ứng dụng X (như Spotify) truy cập danh bạ Google của bạn, mà không cần đưa mật khẩu Google cho Spotify.”

### Các thành phần chính của OAuth 2.0

| Thành phần                  | Vai trò (1 câu dễ nhớ)                                           | Ví dụ thực tế 2025                                                                 |
|-----------------------------|------------------------------------------------------------------|------------------------------------------------------------------------------------|
| **Resource Owner**          | Người sở hữu dữ liệu (bạn)                                       | Bạn – người dùng Google, Facebook, GitHub…                                         |
| **Client**                  | Ứng dụng muốn truy cập dữ liệu                                   | App Spotify, Trello, Notion, hoặc app nội bộ của công ty                           |
| **Authorization Server**    | Server xác thực người dùng và cấp token                          | Google OAuth Server, Facebook Login, GitHub OAuth, Keycloak, Auth0, Okta           |
| **Resource Server**         | Server chứa dữ liệu cần bảo vệ                                   | Google Drive API, Facebook Graph API, GitHub API                                   |
| **Access Token**            | “Vé vào cửa” – token để truy cập resource                        | Chuỗi JWT hoặc opaque token, thường hết hạn sau 1 giờ                              |
| **Refresh Token**           | Token dài hạn để lấy access token mới khi hết hạn                | Dùng để refresh mà không cần login lại                                             |

### Các Flow (Grant Types) phổ biến nhất 2025

| Flow (Grant Type)           | Dùng khi nào? (tình huống thực tế)                               | Độ bảo mật | Ví dụ 2025 |
|-----------------------------|------------------------------------------------------------------|------------|------------|
| **Authorization Code Flow** (có PKCE) | Web app (React + Spring Boot backend), mobile app (Android/iOS) | Cao nhất   | Spotify login bằng Google, Trello login bằng GitHub |
| **PKCE** (Proof Key for Code Exchange) | Mobile app hoặc public client (không có client secret)           | Bắt buộc cho mobile/web SPA | App React SPA + Spring Boot API |
| **Client Credentials Flow** | Machine-to-machine (microservices, cron job)                     | Trung bình | Service A gọi API service B bằng client ID + secret |
| **Implicit Flow**           | **Không dùng nữa** (deprecated từ OAuth 2.1)                     | Thấp       | Cũ – không an toàn, không dùng 2025 |
| **Resource Owner Password Credentials** | **Không khuyến khích** (legacy)                                  | Thấp       | Hệ thống cũ – client biết username/password |
| **Device Code Flow**        | Thiết bị không có trình duyệt (TV, IoT)                          | Cao        | Login Netflix trên smart TV bằng điện thoại |

### Quy trình Authorization Code Flow + PKCE (chuẩn 2025 cho web/mobile)

1. User click “Login with Google” trên app.
2. Client redirect đến Authorization Server (Google) với:
   - `client_id`
   - `redirect_uri`
   - `scope` (email, profile…)
   - `code_challenge` (PKCE)
3. User login + đồng ý → Google redirect về `redirect_uri` kèm `code`.
4. Client gửi `code` + `code_verifier` (PKCE) đến Google → nhận `access_token` + `refresh_token`.
5. Client dùng `access_token` gọi API Google.

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (20 giây)

“OAuth 2.0 là framework ủy quyền mở, cho phép client truy cập tài nguyên của user mà không cần mật khẩu.  
Các flow chính: Authorization Code + PKCE cho web/mobile (an toàn nhất), Client Credentials cho machine-to-machine.  
Trong Spring Boot hiện nay, dùng `spring-security-oauth2-client` hoặc `spring-boot-starter-oauth2-resource-server` để implement OAuth2 – stateless với JWT, refresh token cho session dài.”

**Câu thần chú dễ nhớ:**

> **“OAuth 2.0 = ‘Cho phép app X lấy data của bạn từ Google/Facebook mà không cần mật khẩu’”**  
> **“Authorization Code + PKCE = flow an toàn nhất cho web/mobile 2025”**

## 6.CSRF là gì?

### CSRF là gì?

**CSRF** (Cross-Site Request Forgery – Tấn công giả mạo yêu cầu chéo site) là một loại tấn công bảo mật web, trong đó kẻ tấn công lừa người dùng thực hiện các hành động không mong muốn trên một trang web mà họ đã đăng nhập (authenticated).

**Nói đơn giản**:  
Kẻ xấu gửi một yêu cầu giả mạo (như chuyển tiền, đổi mật khẩu, xóa tài khoản) từ trình duyệt của nạn nhân, tận dụng việc trình duyệt **tự động gửi cookie** (session, auth token) đến server.

### Tại sao CSRF nguy hiểm?

| Tình huống thực tế (2025)                  | Hậu quả nếu không bảo vệ CSRF |
|--------------------------------------------|-------------------------------|
| User đăng nhập ngân hàng → mở link độc hại (email, chat) | Tiền bị chuyển đi mà không biết |
| User đăng nhập admin dashboard → click link spam | Xóa user, thay đổi config hệ thống |
| User đăng nhập Shopee/Tiki → click quảng cáo độc | Đặt hàng, thanh toán giả mạo |

### Cách CSRF hoạt động (ví dụ)

1. User đăng nhập vào `bank.com` → browser lưu cookie session.
2. Kẻ tấn công gửi email chứa link:  
   `<img src="https://bank.com/transfer?amount=1000&to=attacker_account">`
3. User mở email → browser tự gửi request đến `bank.com` kèm cookie → server nghĩ đây là yêu cầu hợp lệ → chuyển tiền.

### Cách bảo vệ CSRF trong Spring Boot 2025

Spring Security 6 bật CSRF mặc định cho non-GET request.

| Cách bảo vệ                                | Cách hoạt động                                                                 | Dùng khi nào? |
|--------------------------------------------|--------------------------------------------------------------------------------|---------------|
| **CSRF Token** (mặc định Spring)           | Server tạo token ngẫu nhiên → gửi kèm form (hidden field) hoặc header (X-XSRF-TOKEN) → client gửi lại token khi POST/PUT/DELETE | **Bắt buộc** cho form HTML (Thymeleaf, JSP) |
| **Disable CSRF** (cho REST API stateless)  | `.csrf(csrf -> csrf.disable())` trong SecurityFilterChain                      | **REST API** dùng JWT/OAuth2 (không cookie) |
| **SameSite Cookie** (bổ sung)              | Set cookie `SameSite=Strict` hoặc `Lax` → browser không gửi cookie cross-site | Bổ sung cho CSRF token |

### Ví dụ config Spring Security 6 (2025)

```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    http
        // Bật CSRF cho form (mặc định)
        .csrf(Customizer.withDefaults())   // CSRF token tự động cho POST/PUT/DELETE

        // Hoặc disable cho REST API stateless (JWT)
        .csrf(csrf -> csrf.disable())

        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/api/**").authenticated()
            .anyRequest().permitAll()
        );

    return http.build();
}
```

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (15 giây)

“CSRF là tấn công giả mạo yêu cầu chéo site – kẻ xấu lừa browser gửi request đến server bằng cookie của nạn nhân.  
Spring Security 6 bật CSRF token mặc định cho non-GET request.  
Với REST API stateless (JWT), disable CSRF; với form HTML, bật token để bảo vệ.”

**Câu thần chú dễ nhớ:**

> **“CSRF = kẻ xấu mượn cookie của bạn để làm việc xấu”**  
> **“Bảo vệ: CSRF token cho form, disable cho REST + JWT”**

## 7.Basic Auth vs Bearer Token.

| Tiêu chí                  | **Basic Auth**                                      | **Bearer Token** (JWT/OAuth2 – chuẩn 2025)                          |
|---------------------------|-----------------------------------------------------|---------------------------------------------------------------------|
| **Là gì?**                | Username:password mã hóa Base64 gửi mỗi request     | Token (JWT) gửi trong header `Authorization: Bearer <token>`        |
| **Cú pháp**               | `Authorization: Basic dXNlcjpwYXNz` (user:pass base64)| `Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...` |
| **Stateless/Stateful**    | Stateless (không lưu server)                        | Stateless (server không lưu session)                                |
| **Dùng khi nào?**         | API nội bộ đơn giản, không public<br>Legacy system  | **99% REST API hiện đại** (Spring Boot, microservices, mobile app)  |
| **Bảo mật**               | Thấp – base64 chỉ encode, không encrypt<br>Phải HTTPS | Cao – chữ ký số (HS256/RS256), exp, claims (role, iss…)             |
| **Token có hạn?**         | Không hết hạn (gửi mãi mãi)                         | Có exp (15–60 phút) + refresh token                                 |
| **Scale**                 | Dễ (không lưu session)                              | Dễ (stateless, verify nhanh)                                        |
| **Lưu mật khẩu**          | Gửi username:password mỗi request                   | Không gửi mật khẩu – chỉ token sau login                            |
| **Spring Boot config**    | `http.httpBasic(Customizer.withDefaults())`         | `http.oauth2ResourceServer(oauth2 -> oauth2.jwt(...))`              |
| **Ví dụ header**          | `curl -u user:pass http://api/users`                | `curl -H "Authorization: Bearer <jwt>" http://api/users`            |
| **Frontend**              | Khó (base64 user/pass mỗi lần)                      | Dễ (lưu token localStorage, gửi header)                             |
| **Rủi ro**                | Lộ user/pass → toàn quyền vĩnh viễn                 | Lộ token → quyền tạm thời (exp ngắn)                                |
| **Dùng 2025**             | Chỉ API nội bộ, không public                        | **Bắt buộc** cho public API, mobile, SPA                            |

### Ví dụ code Spring Boot 2025

#### 1. Basic Auth (đơn giản nhưng không khuyến khích public API)

```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    http
        .httpBasic(Customizer.withDefaults())  // bật Basic Auth
        .authorizeHttpRequests(auth -> auth
            .anyRequest().authenticated()
        );
    return http.build();
}
```

Client gọi:
```bash
curl -u admin:secret http://localhost:8080/api/users  # base64(admin:secret)
```

#### 2. Bearer Token (JWT – chuẩn REST API)

```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    http
        .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()))  // verify JWT
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/api/public/**").permitAll()
            .requestMatchers("/api/admin/**").hasRole("ADMIN")
            .anyRequest().authenticated()
        );
    return http.build();
}
```

Client gọi:
```bash
curl -H "Authorization: Bearer eyJhbGciOiJIUzI1Ni..." http://localhost:8080/api/users
```

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (15 giây)

“Basic Auth gửi username:password base64 mỗi request – đơn giản nhưng kém bảo mật vì lộ pass liên tục, chỉ dùng nội bộ.  
Bearer Token (JWT) gửi token sau login – stateless, có exp, verify nhanh bằng chữ ký, chuẩn cho REST API hiện đại.  
2025, **Bearer Token bắt buộc cho public API**, Basic Auth chỉ legacy/internal.”

**Câu thần chú dễ nhớ:**

> **“Basic Auth = gửi pass mỗi lần → kém an toàn**  
> **Bearer Token = gửi token 1 lần → stateless, scale tốt!”**

## 8.Tùy chỉnh UserDetailsService thế nào?

### Tùy chỉnh UserDetailsService trong Spring Security (2025)

**UserDetailsService** là interface cốt lõi trong Spring Security để **tải thông tin người dùng** (username, password, authorities) khi authenticate.  
Spring Security mặc định không biết lấy user từ đâu, nên bạn **phải implement** nó để kết nối với DB (hoặc LDAP, in-memory, custom source).

#### Các bước tùy chỉnh UserDetailsService chuẩn 2025 (Spring Boot 3 + Spring Security 6)

1. **Tạo class implement UserDetailsService**

```java
@Service
@RequiredArgsConstructor
public class CustomUserDetailsService implements UserDetailsService {

    private final UserRepository userRepository;

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        // Tìm user trong DB (thường theo username hoặc email)
        User user = userRepository.findByUsername(username)
                .orElseThrow(() -> new UsernameNotFoundException("User not found: " + username));

        // Trả về UserDetails (Spring cung cấp class User)
        return org.springframework.security.core.userdetails.User
                .withUsername(user.getUsername())
                .password(user.getPassword())               // password đã hash (BCrypt)
                .authorities(user.getRoles())               // Collection<? extends GrantedAuthority>
                .accountExpired(false)
                .accountLocked(false)
                .credentialsExpired(false)
                .disabled(!user.isEnabled())
                .build();
    }
}
```

2. **Đăng ký vào SecurityConfig**

```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(auth -> auth
            .anyRequest().authenticated()
        )
        .formLogin(Customizer.withDefaults())
        .httpBasic(Customizer.withDefaults());

    return http.build();
}

// Đăng ký UserDetailsService – Spring Security sẽ tự dùng
@Bean
public UserDetailsService userDetailsService() {
    return new CustomUserDetailsService(userRepository);
}
```

3. **Nếu dùng JWT (stateless) – thường kết hợp**

```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(auth -> auth
            .anyRequest().authenticated()
        )
        .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()));

    return http.build();
}
```

### Các cách tùy chỉnh UserDetailsService phổ biến 2025

| Cách                          | Khi nào dùng?                                                                 | Ví dụ code |
|-------------------------------|-------------------------------------------------------------------------------|------------|
| **1. JPA Repository (chuẩn nhất)** | Lấy user từ DB (PostgreSQL, MySQL…)                                           | Như ví dụ trên |
| **2. In-Memory** (dùng cho test/dev) | Test nhanh, demo                                                              | ```java:disable-run
| **3. LDAP**                   | Doanh nghiệp dùng LDAP/Active Directory                                       | `ldapAuthentication()` trong SecurityConfig |
| **4. OAuth2/OIDC User**       | Login bằng Google, GitHub, Facebook…                                          | `oauth2Login()` + `OidcUserService` |

### Best practice 2025

- **Dùng record hoặc DTO** cho User entity → tránh lộ field nhạy cảm.
- **Password phải hash** bằng `BCryptPasswordEncoder` (mặc định Spring).
- **Không lưu plain password** trong DB.
- **Validate username/email** trước khi save.
- **Trả UserDetails với authorities** (roles/permissions) để authorization (@PreAuthorize).

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (20 giây)

“UserDetailsService là interface để Spring Security tải thông tin user (username, password, authorities) khi authenticate.  
Tùy chỉnh bằng cách implement `loadUserByUsername()` và trả UserDetails (thường dùng `User.withUsername(...).password(...).authorities(...)`).  
Trong Spring Boot 2025, **bắt buộc implement UserDetailsService** để lấy user từ DB, dùng `BCryptPasswordEncoder` hash mật khẩu, và đăng ký bean trong SecurityConfig.”

**Câu thần chú dễ nhớ:**

> **“UserDetailsService = nơi Spring hỏi ‘user này ở đâu?’ → implement để lấy từ DB”**  
> **“loadUserByUsername → trả UserDetails với password hash + roles”**

