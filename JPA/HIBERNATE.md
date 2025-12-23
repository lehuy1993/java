## 1.ORM là gì?

### ORM là gì?

**ORM** (Object-Relational Mapping – Ánh xạ quan hệ đối tượng) là một kỹ thuật lập trình cho phép **đại diện dữ liệu trong cơ sở dữ liệu quan hệ (như MySQL, PostgreSQL, Oracle) dưới dạng các đối tượng (object) trong ngôn ngữ lập trình hướng đối tượng** (như Java, Python, C#...).

Nói đơn giản:  
**ORM giúp bạn làm việc với database bằng cách sử dụng object Java thay vì viết SQL thủ công.**

### ORM hoạt động như thế nào?

| Bước | ORM làm gì? | Ví dụ trong Spring Boot (Hibernate/JPA) |
|------|-------------|-----------------------------------------|
| 1    | Ánh xạ class Java → table DB | `@Entity` class `User` → table `users` |
| 2    | Ánh xạ field → column | `private String name;` → cột `name` |
| 3    | Tạo query SQL tự động | `userRepository.findById(1L)` → `SELECT * FROM users WHERE id = 1` |
| 4    | Thực thi query → trả object | Trả `User` object thay vì ResultSet |

### Các ORM phổ biến trong Java 2025

| ORM                  | Đặc điểm chính                                                                 | Dùng trong Spring Boot | Độ phổ biến 2025 |
|----------------------|--------------------------------------------------------------------------------|------------------------|------------------|
| **Hibernate**        | ORM mạnh nhất Java, hỗ trợ JPA, HQL, caching, lazy loading                     | Mặc định Spring Boot (qua `spring-boot-starter-data-jpa`) | **99%** |
| **Spring Data JPA**  | Wrapper quanh Hibernate – giảm boilerplate (repository interface)              | `JpaRepository<User, Long>` | Bắt buộc |
| **MyBatis**          | SQL mapping – bạn viết SQL, ORM chỉ map kết quả → linh hoạt hơn                | `spring-boot-starter-mybatis` | 20–30% (dự án cần SQL phức tạp) |
| **EclipseLink**      | JPA reference implementation – ít dùng hơn Hibernate                           | Có thể thay Hibernate | Ít dùng |
| **jOOQ**             | SQL builder type-safe – gần với SQL nhưng an toàn kiểu                        | `spring-boot-starter-jooq` | Dự án cần SQL phức tạp + type-safe |

### Lợi ích của ORM (Hibernate/JPA)

| Lợi ích                          | Giải thích |
|----------------------------------|------------|
| **Không cần viết SQL thủ công**  | Tự động generate query → nhanh, ít lỗi |
| **Type-safe**                    | Lỗi kiểu phát hiện lúc compile |
| **Lazy loading**                 | Không load quan hệ (@OneToMany) ngay → tiết kiệm tài nguyên |
| **Caching**                      | Level 1/2 cache → giảm query DB |
| **Transaction management**       | `@Transactional` tự động commit/rollback |
| **Migration**                    | Flyway/Liquibase tích hợp dễ dàng |

### Nhược điểm của ORM (và cách khắc phục)

| Nhược điểm                       | Cách khắc phục 2025 |
|----------------------------------|---------------------|
| **N+1 query problem**            | `@EntityGraph`, `JOIN FETCH`, DTO projection |
| **Overhead performance**         | Cache + batch insert/update, dùng MyBatis cho query phức tạp |
| **Magic** (khó debug)            | Bật `spring.jpa.show-sql=true` + log level DEBUG |
| **Học curve cao**                | Dùng Spring Data JPA + Lombok để giảm boilerplate |

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (15 giây)

“ORM là kỹ thuật ánh xạ object Java sang bảng quan hệ DB, giúp làm việc với DB bằng object thay vì SQL thủ công.  
Trong Spring Boot 2025, **Hibernate + Spring Data JPA** là chuẩn (mặc định), tự động generate query, lazy loading, caching.  
Lợi ích: nhanh phát triển, type-safe; nhược điểm: N+1 query, overhead – khắc phục bằng EntityGraph, DTO projection.”

**Câu thần chú dễ nhớ:**

> **“ORM = ‘Làm việc với DB bằng object Java, không cần viết SQL tay’”**  
> **“Spring Boot 2025 = Hibernate + Spring Data JPA = chuẩn ORM”**

 ## 2.JPA vs Hibernate

 | Khái niệm                  | JPA (Java Persistence API)                                      | Hibernate (ORM Framework)                                      |
|----------------------------|-----------------------------------------------------------------|----------------------------------------------------------------|
| **Là gì?**                 | **Tiêu chuẩn** (specification) của Java cho ORM (từ Java EE 5, nay là Jakarta EE) | **Triển khai** (implementation) cụ thể của JPA (có từ 2001)     |
| **Tên gọi**                | **API + Specification** (giống interface)                      | **Framework** (giống class implement interface)                |
| **Tính chất**              | Chỉ định nghĩa **các interface, annotation, quy tắc** (không có code thực thi) | **Có code thực thi**, hỗ trợ tất cả JPA + nhiều tính năng mở rộng |
| **Ví dụ**                  | `@Entity`, `@Id`, `@OneToMany`, `EntityManager`                 | Hibernate là một trong các JPA provider (cùng EclipseLink, OpenJPA) |
| **Dùng trong Spring Boot** | **Spring Data JPA** dựa trên JPA specification                  | **Hibernate** là JPA provider mặc định của Spring Boot (từ 2.0+) |
| **Tính năng**              | Chỉ có những gì chuẩn JPA quy định                              | JPA + HQL, Criteria API nâng cao, caching (1st/2nd level), batching, dirty checking… |
| **Phụ thuộc**              | Không phụ thuộc framework cụ thể                                | Phụ thuộc Hibernate (nhưng tuân thủ JPA)                        |
| **Thay đổi provider**      | Có thể thay Hibernate bằng EclipseLink dễ dàng                 | Nếu dùng tính năng riêng Hibernate → khó thay provider         |
| **Dùng khi nào?**          | Muốn code **portable** giữa các JPA provider                    | Muốn dùng tính năng **mạnh mẽ** của Hibernate (cache, HQL…)    |
| **Dự án 2025**             | **Bắt buộc** – Spring Data JPA dùng JPA                        | **Mặc định** – Spring Boot dùng Hibernate làm JPA provider     |

### Minh họa thực tế 2025 (Spring Boot 3)

```java
// JPA Specification – chuẩn chung
@Entity
public class User {
    @Id @GeneratedValue
    private Long id;
    private String name;
    // getter/setter
}

// Hibernate – provider cụ thể (mặc định Spring Boot)
spring.jpa.hibernate.ddl-auto=update  // Tính năng riêng của Hibernate
spring.jpa.properties.hibernate.cache.use_second_level_cache=true
```

Nếu thay provider (EclipseLink):
```xml
<dependency>
    <groupId>org.eclipse.persistence</groupId>
    <artifactId>org.eclipse.persistence.jpa</artifactId>
    <version>4.0.2</version>
</dependency>
```

→ Code JPA vẫn chạy, nhưng mất một số tính năng Hibernate riêng (như HQL nâng cao).

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (15 giây)

“JPA là **specification** (tiêu chuẩn) của Java cho ORM, định nghĩa interface và annotation để ánh xạ object-DB.  
Hibernate là **triển khai** cụ thể của JPA, cung cấp code thực thi + nhiều tính năng mở rộng (HQL, cache, batching…).  
Trong Spring Boot hiện nay, **Spring Data JPA** dùng JPA specification, còn **Hibernate** là provider mặc định – bạn viết code JPA, nhưng dùng tính năng Hibernate.”

**Câu thần chú dễ nhớ:**

> **“JPA = quy tắc (interface)**  
> **Hibernate = người thực hiện quy tắc (class)**  
> **Spring Boot 2025 = JPA + Hibernate (mặc định)”**

## 3.Entity là gì?

### Entity trong Java (và Spring Boot) là gì?

**Entity** là một **class Java** được đánh dấu bằng annotation `@Entity` (thuộc JPA – Java Persistence API), đại diện cho **một bảng trong cơ sở dữ liệu quan hệ** (như MySQL, PostgreSQL, Oracle…).

Nói đơn giản:  
**Entity = Object Java ánh xạ trực tiếp với một bảng DB.**  
Khi bạn lưu entity, JPA/Hibernate sẽ tự động tạo/sửa/xóa bản ghi trong bảng tương ứng.

### Đặc điểm chính của Entity

| Đặc điểm                  | Giải thích                                                                 |
|---------------------------|----------------------------------------------------------------------------|
| **Annotation bắt buộc**   | `@Entity` (bắt buộc) + `@Id` (primary key)                                 |
| **Tên class → tên bảng**  | Class `User` → bảng `user` (có thể đổi bằng `@Table(name = "users")`)      |
| **Field → column**        | Mỗi field (private) ánh xạ thành cột DB (có thể tùy chỉnh bằng `@Column`)  |
| **Vòng đời**              | Entity được quản lý bởi **EntityManager** (persist, merge, remove, find…) |
| **Trạng thái**            | Managed (được EntityManager theo dõi) hoặc Detached (không theo dõi)       |

### Ví dụ Entity chuẩn 2025 (Spring Boot + JPA)

```java
import jakarta.persistence.*;
import lombok.*;

@Entity                  // ← Bắt buộc – đánh dấu đây là entity
@Table(name = "users")   // Tên bảng DB (tùy chọn, mặc định là tên class)
@Getter
@Setter
@ToString
@NoArgsConstructor
@AllArgsConstructor
public class User {

    @Id                  // Primary key
    @GeneratedValue(strategy = GenerationType.IDENTITY)  // Auto tăng
    private Long id;

    @Column(nullable = false, unique = true, length = 50)
    private String username;

    @Column(nullable = false)
    private String password;  // Lưu hash (BCrypt)

    @Column(unique = true)
    private String email;

    @Enumerated(EnumType.STRING)
    private Role role;  // Enum → cột varchar

    @ManyToOne
    @JoinColumn(name = "department_id")
    private Department department;  // Quan hệ

    @OneToMany(mappedBy = "user")
    private List<Order> orders;     // Quan hệ
}
```

### So sánh Entity vs DTO (hay bị nhầm)

| Tiêu chí                  | **Entity**                                      | **DTO (Data Transfer Object)**                  |
|---------------------------|-------------------------------------------------|-------------------------------------------------|
| **Mục đích**              | Ánh xạ với bảng DB (JPA)                        | Chuyển dữ liệu giữa layer/API                   |
| **Annotation JPA**        | Có (@Entity, @Id, @Column, @OneToMany…)         | Không                                           |
| **Trả về API**            | **Không nên** (expose password, lazy load)      | **Bắt buộc** (UserDTO chỉ có field cần thiết)   |
| **Business logic**        | Có thể có (nhưng nên tách ra service)           | Không – chỉ data + getter/setter                |
| **Ví dụ 2025**            | `User` trong repository                         | `UserResponse` trong controller                 |

### Best practice Entity 2025 (Spring Boot 3 + Java 21)

| Quy tắc vàng                               | Lý do                                                                 |
|--------------------------------------------|-----------------------------------------------------------------------|
| Dùng **record** cho DTO, **class** cho Entity | Entity cần setter + JPA lifecycle                                     |
| **Không trả Entity trực tiếp qua API**     | Bảo mật (expose password) + tránh N+1 query + lazy loading error      |
| Dùng **Lombok** + `@Data` hoặc `@Getter @Setter`** | Giảm boilerplate, nhưng cẩn thận với `@ToString` (tránh infinite loop) |
| **@Id** + **@GeneratedValue**              | Tự động tăng ID (IDENTITY hoặc SEQUENCE)                              |
| **@Transactional** trên service            | Đảm bảo transaction khi save/merge                                    |
| **Validation** trên DTO                        | `@Valid` + `@NotBlank` trong controller                               |

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (15 giây)

“Entity là class Java được đánh dấu `@Entity`, ánh xạ trực tiếp với một bảng DB trong JPA/Hibernate.  
Nó chứa các field ánh xạ column, quan hệ (@OneToMany, @ManyToOne…), và được quản lý bởi EntityManager.  
Trong Spring Boot 2025, **bắt buộc dùng Entity cho layer data**, nhưng **không trả Entity trực tiếp qua API** – phải map sang DTO để bảo mật và tránh N+1 query.”

**Câu thần chú dễ nhớ:**

> **“Entity = ‘bản sao Java của bảng DB’”**  
> **“Entity cho DB, DTO cho API – đừng mix!”**

## 4.@OneToOne, @OneToMany, @ManyToMany.

### Các quan hệ JPA/Hibernate: @OneToOne, @OneToMany, @ManyToMany

Dưới đây là bảng so sánh rõ ràng giữa 3 annotation quan hệ phổ biến nhất trong JPA (Hibernate) – dùng trong Spring Boot 2025.

| Annotation          | Quan hệ 1:1 (One-to-One)                          | Quan hệ 1:N (One-to-Many)                          | Quan hệ N:N (Many-to-Many)                          |
|---------------------|---------------------------------------------------|----------------------------------------------------|-----------------------------------------------------|
| **Ý nghĩa**         | Một entity A liên kết với **chính xác 1** entity B (và ngược lại) | Một entity A liên kết với **nhiều** entity B (nhưng B chỉ thuộc về 1 A) | Nhiều entity A liên kết với **nhiều** entity B (nhiều-nhiều) |
| **Ví dụ thực tế**   | User ↔ Profile (mỗi user có 1 profile duy nhất)   | User ↔ Order (1 user có nhiều đơn hàng)            | Student ↔ Course (1 học sinh học nhiều môn, 1 môn có nhiều học sinh) |
| **Bảng DB**         | Thường dùng **foreign key** ở 1 bên (hoặc bảng trung gian) | **Foreign key** ở bên Many (Order có user_id)      | **Bảng trung gian** (join table) với 2 foreign key   |
| **Mapping**         | - **Owning side**: bên có foreign key<br>- **MappedBy**: bên kia | - **Owning side**: bên Many (Order có @ManyToOne)<br>- **MappedBy**: bên One (User có @OneToMany) | - **Owning side**: 1 trong 2 bên<br>- **MappedBy**: bên kia<br>- Bảng trung gian `@JoinTable` |
| **Fetch type mặc định** | **EAGER** (load ngay)                             | **LAZY** (load khi cần)                            | **LAZY** (load khi cần)                             |
| **Cascade phổ biến** | `CascadeType.ALL` (xóa user → xóa profile)       | `CascadeType.ALL` hoặc `PERSIST, MERGE`            | `CascadeType.ALL` (xóa student → xóa liên kết course) |
| **Code ví dụ**      | ```java

### Ví dụ thực tế 2025 (Spring Boot + JPA)

```java
@Entity
@Table(name = "users")
public class User {

    @Id @GeneratedValue
    private Long id;

    @OneToOne(cascade = CascadeType.ALL, orphanRemoval = true)
    @JoinColumn(name = "profile_id")
    private Profile profile;  // 1 user - 1 profile

    @OneToMany(mappedBy = "user", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Order> orders = new ArrayList<>();  // 1 user - nhiều order

    @ManyToMany(cascade = {CascadeType.PERSIST, CascadeType.MERGE})
    @JoinTable(
        name = "user_roles",
        joinColumns = @JoinColumn(name = "user_id"),
        inverseJoinColumns = @JoinColumn(name = "role_id")
    )
    private Set<Role> roles = new HashSet<>();  // 1 user - nhiều role
}
```

### Best practice 2025

| Quy tắc vàng                               | Lý do                                                                 |
|--------------------------------------------|-----------------------------------------------------------------------|
| **Luôn dùng mappedBy**                     | Tránh tạo bảng trung gian thừa (nhất là OneToMany)                    |
| **CascadeType.ALL** cho quan hệ "chủ sở hữu" | Xóa user → xóa profile/order tự động                                  |
| **orphanRemoval = true**                   | Xóa item khỏi collection → xóa bản ghi DB (nhất là OneToMany)         |
| **Fetch LAZY** cho OneToMany/ManyToMany    | Tránh load thừa data → N+1 query                                      |
| **Fetch EAGER** cho OneToOne (nếu cần)     | Thường load ngay (profile nhỏ)                                        |
| **Không dùng bidirectional** nếu không cần | Dễ gây infinite recursion khi toString() hoặc JSON serialize          |
| **Dùng DTO** cho API                       | Không trả Entity trực tiếp → tránh expose relation + N+1 query        |

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (20 giây)

“Trong JPA/Hibernate:  
- **@OneToOne**: 1-1, thường dùng foreign key ở 1 bên (profile_id trong user).  
- **@OneToMany**: 1-nhiều, foreign key ở bên Many (user_id trong order), mappedBy ở bên One.  
- **@ManyToMany**: nhiều-nhiều, dùng bảng trung gian (@JoinTable).  

Best practice: dùng **mappedBy** để tránh bảng trung gian thừa, **LAZY fetch** cho OneToMany/ManyToMany, **CascadeType.ALL** cho quan hệ chủ sở hữu, và **DTO** khi trả API để tránh N+1 query.”

**Câu thần chú dễ nhớ:**

> **“OneToOne: 1-1, foreign key 1 bên**  
> **OneToMany: 1-nhiều, mappedBy bên One**  
> **ManyToMany: nhiều-nhiều, bảng trung gian JoinTable”**

## 5.FetchType LAZY vs EAGER

### FetchType.LAZY vs FetchType.EAGER trong JPA/Hibernate

| Khái niệm                  | FetchType.LAZY (mặc định cho @OneToMany, @ManyToMany) | FetchType.EAGER (mặc định cho @OneToOne, @ManyToOne) |
|----------------------------|-------------------------------------------------------|------------------------------------------------------|
| **Ý nghĩa**                | “Chỉ load dữ liệu quan hệ khi thực sự cần (lazy loading)” | “Load ngay lập tức toàn bộ dữ liệu quan hệ khi load entity cha” |
| **Khi nào load?**          | Khi bạn **truy cập** collection/relation (ví dụ: user.getOrders()) | **Ngay khi load entity cha** (user = repo.findById(1L)) |
| **Ví dụ code**             | `@OneToMany(fetch = FetchType.LAZY)`                  | `@OneToOne(fetch = FetchType.EAGER)`                 |
| **Hiệu suất**              | Tốt hơn – tránh load thừa, giảm query ban đầu         | Xấu hơn – load hết ngay → N+1 query hoặc query lớn   |
| **Rủi ro**                 | **LazyInitializationException** nếu truy cập ngoài session | **N+1 query** hoặc tải quá nhiều dữ liệu không cần   |
| **Dùng khi nào?**          | Quan hệ **OneToMany**, **ManyToMany** (thường nhiều item) | Quan hệ **OneToOne**, **ManyToOne** (thường ít item, cần luôn) |
| **Spring Boot 2025 khuyến nghị** | **Ưu tiên LAZY** cho hầu hết quan hệ → tránh tải thừa | Chỉ dùng EAGER khi **luôn cần** relation ngay lập tức |

### Minh họa thực tế

```java
@Entity
public class User {
    @Id
    private Long id;

    @OneToMany(mappedBy = "user", fetch = FetchType.LAZY)   // LAZY
    private List<Order> orders = new ArrayList<>();

    @ManyToOne(fetch = FetchType.EAGER)                     // EAGER
    private Department department;
}
```

- Khi `User user = repo.findById(1L);`  
  - **LAZY**: `user.getOrders()` → query thêm `SELECT * FROM orders WHERE user_id=1` (nếu truy cập)  
  - **EAGER**: `user.getDepartment()` → đã load ngay từ query ban đầu (JOIN hoặc separate query)

### N+1 query problem (rất hay gặp khi EAGER/LAZY sai)

| FetchType | Query ban đầu | Khi truy cập orders | Tổng query |
|-----------|---------------|---------------------|------------|
| **LAZY**  | 1 query lấy user | 1 query lấy orders (nếu truy cập) | 2 query |
| **EAGER** | 1 query lấy user + JOIN orders | Không query thêm | 1 query (nhưng nặng) |
| **N+1** (sai) | 1 query lấy 10 user | 10 query lấy orders cho từng user | 11 query → chậm |

**Cách fix N+1** (2025 best practice):
- **JOIN FETCH** trong query: `SELECT u FROM User u JOIN FETCH u.orders`
- **@EntityGraph**: `@EntityGraph(attributePaths = "orders")`
- **DTO projection**: `SELECT new UserDTO(u.id, u.name, o.amount) FROM User u JOIN u.orders o`

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (15 giây)

“FetchType.LAZY chỉ load quan hệ khi truy cập (mặc định cho OneToMany/ManyToMany) – tiết kiệm tài nguyên nhưng dễ LazyInitializationException nếu ngoài session.  
FetchType.EAGER load ngay khi load entity cha (mặc định cho OneToOne/ManyToOne) – tiện nhưng dễ gây N+1 query hoặc tải thừa.  
Trong Spring Boot 2025, **ưu tiên LAZY cho hầu hết quan hệ**, dùng JOIN FETCH hoặc EntityGraph để fix N+1 khi cần.”

**Câu thần chú dễ nhớ:**

> **“LAZY = lười, load khi cần – tiết kiệm**  
> **EAGER = ham, load ngay – dễ N+1”**

## 6. N+1 query là gì?

### N+1 query là gì? (Vấn đề phổ biến nhất trong JPA/Hibernate)

**N+1 query** là một vấn đề hiệu suất kinh điển trong ORM (như Hibernate/JPA), xảy ra khi ứng dụng thực hiện **1 query ban đầu** để lấy danh sách các entity, rồi **thêm N query phụ** để lấy dữ liệu quan hệ (relation) của từng entity – dẫn đến tổng cộng **N+1 query**.

**Ví dụ đơn giản nhất (2025 – Spring Boot + JPA)**:

Giả sử bạn có entity `User` và `Order` (1 User có nhiều Order – @OneToMany):

```java
@Entity
public class User {
    @Id
    private Long id;
    
    @OneToMany(mappedBy = "user", fetch = FetchType.LAZY)
    private List<Order> orders;
}
```

Code sai (gây N+1):

```java
List<User> users = userRepository.findAll();  // Query 1: SELECT * FROM users

for (User user : users) {
    user.getOrders().size();  // Query 2, 3, ..., N+1: SELECT * FROM orders WHERE user_id = ?
}
```

→ **1 query lấy users** + **N query lấy orders** cho từng user → **N+1 query**  
→ Nếu có 100 user → **101 query** → chậm kinh khủng!

### Tại sao N+1 xảy ra?

- **FetchType.LAZY** (mặc định cho @OneToMany, @ManyToMany): Quan hệ không load ngay → chỉ load khi truy cập (như `user.getOrders()`).
- **FetchType.EAGER** (mặc định cho @OneToOne, @ManyToOne): Load ngay → nhưng vẫn có thể gây N+1 nếu quan hệ lồng nhau.

### Cách fix N+1 query (best practice 2025)

| Cách fix                           | Code ví dụ                                                                 | Khi nào dùng? |
|------------------------------------|----------------------------------------------------------------------------|---------------|
| **JOIN FETCH** (tốt nhất)          | `SELECT u FROM User u JOIN FETCH u.orders`                                 | Query cần load relation ngay |
| **@EntityGraph**                   | `@EntityGraph(attributePaths = "orders")` trên method repository           | Load quan hệ cụ thể, tái sử dụng |
| **DTO projection**                 | `SELECT new UserDTO(u.id, u.name, o.amount) FROM User u JOIN u.orders o`   | API trả DTO → tối ưu nhất (không load entity đầy đủ) |
| **Batch fetch**                    | `spring.jpa.properties.hibernate.default_batch_fetch_size=100`             | Giảm N+1 thành 1+N/100 query |
| **Eager fetching**                 | `fetch = FetchType.EAGER` (nhưng cẩn thận)                                 | Quan hệ nhỏ, luôn cần load |

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (20 giây)

“N+1 query là vấn đề JPA/Hibernate thực hiện 1 query lấy danh sách entity, rồi N query phụ để load quan hệ khi truy cập (do FetchType.LAZY).  
Ví dụ: lấy 100 user → 1 query + 100 query lấy orders → tổng 101 query → chậm.  
Fix bằng JOIN FETCH, @EntityGraph, DTO projection, hoặc batch fetch.  
Trong Spring Boot 2025, **bắt buộc dùng DTO + JOIN FETCH** cho API list để tránh N+1.”

**Câu thần chú dễ nhớ:**

> **“N+1 query = 1 query lấy list + N query load relation → chậm”**  
> **“Fix: JOIN FETCH, EntityGraph, DTO projection – chuẩn 2025!”**

## 7.Cách tránh N+1 (JOIN FETCH, @EntityGraph…).

### Cách tránh N+1 query trong JPA/Hibernate (Spring Boot 2025)

**N+1 query** xảy ra khi bạn load một danh sách entity (1 query), rồi truy cập quan hệ lazy → Hibernate tạo thêm N query phụ để load quan hệ cho từng entity → tổng cộng **N+1 query**, rất chậm.

Dưới đây là các cách tránh N+1 **chuẩn và hiệu quả nhất** trong Spring Boot 3 + JPA/Hibernate (xếp theo mức độ khuyến nghị 2025).

| Cách tránh N+1                  | Mô tả chi tiết                                                                 | Khi nào dùng? (thực tế 2025) | Code ví dụ (Spring Boot 3) |
|---------------------------------|--------------------------------------------------------------------------------|--------------------------------|--------------------------------|
| **1. JOIN FETCH (tốt nhất, ưu tiên)** | Thêm `JOIN FETCH` vào JPQL để load quan hệ ngay trong query ban đầu | Load list + quan hệ cần thiết (OneToMany, ManyToOne) | ```java:disable-run
| **2. @EntityGraph (tái sử dụng, dễ đọc)** | Annotation chỉ định quan hệ cần load trong repository | Load quan hệ cụ thể, không cần viết JPQL dài | ```java<br>@EntityGraph(attributePaths = {"orders", "department"})<br>List<User> findAll();<br>``` |
| **3. DTO projection (tối ưu nhất cho API)** | Chỉ select field cần, không load entity đầy đủ | API trả list (tránh expose entity) | ```java<br>@Query("SELECT new com.example.UserDTO(u.id, u.name, o.amount) FROM User u JOIN u.orders o")<br>List<UserDTO> findUsersWithOrderAmount();<br>``` |
| **4. Batch fetch (giảm N+1 thành ít query hơn)** | Hibernate gom nhiều query phụ thành 1 batch | Quan hệ nhỏ, không cần load hết | `spring.jpa.properties.hibernate.default_batch_fetch_size=100` (application.yml) |
| **5. FetchType.EAGER** (cẩn thận) | Load quan hệ ngay khi load entity cha | Quan hệ nhỏ, luôn cần (OneToOne) | `@OneToOne(fetch = FetchType.EAGER)` – dễ gây tải thừa |
| **6. @NamedEntityGraph** (nâng cao) | Định nghĩa graph tái sử dụng trong entity | Dự án lớn, nhiều query dùng graph giống nhau | ```java<br>@NamedEntityGraph(name = "User.withOrders", attributeNodes = @NamedAttributeNode("orders"))<br>@Entity<br>public class User { ... }<br>``` |

### Best practice tránh N+1 2025 (Spring Boot 3 + Java 21)

| Quy tắc vàng                               | Lý do                                                                 |
|--------------------------------------------|-----------------------------------------------------------------------|
| **Ưu tiên 1: DTO projection + JOIN FETCH** | Tối ưu nhất cho API → chỉ load field cần, không entity → nhanh, an toàn |
| **Ưu tiên 2: @EntityGraph**                | Dễ đọc, tái sử dụng, không cần viết JPQL dài                             |
| **Không dùng FetchType.EAGER** cho OneToMany/ManyToMany | Dễ gây tải thừa, N+1 nếu quan hệ lồng nhau |
| **Bật show-sql + p6spy**                   | Debug N+1: `spring.jpa.show-sql=true`, p6spy log query + time |
| **Không trả Entity trực tiếp qua API**     | Luôn map sang DTO → tránh N+1 + bảo mật (expose password) |
| **Batch fetch size 100**                   | Giảm query phụ từ N → N/100 (hiệu quả cho quan hệ nhỏ) |

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (20 giây)

“N+1 query là vấn đề JPA load 1 query danh sách entity, rồi N query phụ load quan hệ khi truy cập (do FetchType.LAZY).  
Cách fix tốt nhất:  
1. **JOIN FETCH** trong JPQL  
2. **@EntityGraph** để load quan hệ  
3. **DTO projection** (select field cần) – tối ưu cho API  
Ngoài ra, batch fetch size hoặc EAGER cho quan hệ nhỏ.  
Trong Spring Boot 2025, **bắt buộc dùng DTO + JOIN FETCH** cho list API để tránh N+1.”

**Câu thần chú dễ nhớ:**

> **“N+1 = 1 query list + N query load relation → chậm”**  
> **“Fix: JOIN FETCH, EntityGraph, DTO projection – chuẩn 2025!”**

## 8.@Transactional hoạt động thế nào?

### @Transactional trong Spring hoạt động như thế nào?

**@Transactional** là annotation của Spring giúp **tự động quản lý transaction** (giao dịch) cho method hoặc class.  
Nó đảm bảo **tất cả hoặc không gì** (Atomicity) – nếu có lỗi → rollback toàn bộ thay đổi.

#### 1. @Transactional hoạt động thế nào? (quy trình chi tiết)

| Bước | Spring làm gì?                                                                 | Chi tiết kỹ thuật |
|------|--------------------------------------------------------------------------------|--------------------|
| 1    | **Proxy method** (AOP) – Spring tạo proxy quanh method có @Transactional | Dùng CGLIB/JDK dynamic proxy (tùy class có interface hay không) |
| 2    | **Bắt đầu transaction** – trước khi method chạy thật | Mở transaction (JTA hoặc JDBC) – dùng `PlatformTransactionManager` (DataSourceTransactionManager mặc định) |
| 3    | **Thực thi method** – code business chạy bình thường | Method chạy trong transaction → tất cả DB operation (save, update…) đều trong cùng transaction |
| 4    | **Commit hoặc rollback** | - Method chạy OK → commit (lưu thay đổi)<br>- Có exception (RuntimeException hoặc checked nếu rollbackFor) → rollback (hủy thay đổi) |
| 5    | **Đóng transaction** | Đóng connection (trả về pool) – transaction kết thúc |

#### 2. Các thuộc tính quan trọng của @Transactional

| Thuộc tính            | Giá trị mặc định | Ý nghĩa & ví dụ thực tế 2025 |
|-----------------------|------------------|------------------------------|
| `propagation`         | `REQUIRED`       | Nếu đã có transaction → dùng chung; chưa có → tạo mới (phổ biến nhất) |
| `isolation`           | `DEFAULT` (thường READ_COMMITTED) | Mức độ cô lập (READ_UNCOMMITTED, READ_COMMITTED, REPEATABLE_READ, SERIALIZABLE) |
| `timeout`             | -1 (không giới hạn) | Giới hạn thời gian transaction (giây) – tránh deadlock lâu |
| `rollbackFor`         | RuntimeException + Error | Exception nào gây rollback (mặc định không rollback checked exception) |
| `rollbackForClassName` | - | Dùng cho checked exception (ví dụ `SQLException`) |
| `noRollbackFor`       | - | Exception nào không rollback (ví dụ `BusinessException`) |

### Ví dụ thực tế 2025 (Spring Boot)

```java
@Service
@RequiredArgsConstructor
public class TransferService {

    private final AccountRepository accountRepo;

    @Transactional
    public void transfer(Long fromId, Long toId, BigDecimal amount) {
        Account from = accountRepo.findById(fromId).orElseThrow();
        Account to = accountRepo.findById(toId).orElseThrow();

        if (from.getBalance().compareTo(amount) < 0) {
            throw new InsufficientBalanceException();  // → rollback
        }

        from.setBalance(from.getBalance().subtract(amount));
        to.setBalance(to.getBalance().add(amount));

        accountRepo.save(from);  // save trong transaction
        accountRepo.save(to);    // save trong transaction

        // Nếu exception xảy ra ở đây → rollback cả 2 save
    }
}
```

- Nếu exception → rollback → balance không thay đổi.
- Nếu OK → commit → balance cập nhật.

### Các mức propagation phổ biến

| Propagation            | Ý nghĩa (1 câu dễ nhớ)                                           | Dùng khi nào? |
|------------------------|------------------------------------------------------------------|---------------|
| `REQUIRED` (default)   | Dùng transaction hiện tại, nếu không có → tạo mới               | Hầu hết trường hợp |
| `REQUIRES_NEW`         | Luôn tạo transaction mới (tách biệt)                             | Log audit độc lập với transaction chính |
| `NESTED`               | Tạo nested transaction (savepoint)                               | Cần rollback một phần |
| `MANDATORY`            | Bắt buộc phải có transaction hiện tại (nếu không → lỗi)         | Đảm bảo method chỉ chạy trong transaction |
| `NEVER`                | Không được có transaction (nếu có → lỗi)                        | Method không được trong transaction |

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (20 giây)

“@Transactional dùng AOP proxy để tự động quản lý transaction: mở transaction trước method, commit nếu OK, rollback nếu có exception.  
Propagation mặc định là REQUIRED – dùng transaction hiện tại hoặc tạo mới.  
Rollback mặc định cho RuntimeException, rollbackFor để chỉ định checked exception.  
Trong Spring Boot 2025, **bắt buộc dùng @Transactional trên service** cho các method thay đổi DB, kết hợp với @Transactional(readOnly = true) cho read-only để tối ưu.”

**Câu thần chú dễ nhớ:**

> **“@Transactional = Spring tự mở transaction → chạy method → commit hoặc rollback”**  
> **“REQUIRED = dùng chung hoặc tạo mới, rollback RuntimeException”**

## 9. CascadeType dùng khi nào?

### CascadeType trong JPA/Hibernate là gì? Dùng khi nào?

**CascadeType** là một thuộc tính trong các annotation quan hệ JPA (`@OneToOne`, `@OneToMany`, `@ManyToOne`, `@ManyToMany`) để **tự động lan truyền (cascade)** các thao tác từ entity cha sang entity con khi thực hiện các operation như persist, merge, remove, refresh…

Nói đơn giản:  
**CascadeType quyết định khi bạn thao tác trên entity cha (save, delete…), entity con có được tự động thao tác theo không.**

### Các giá trị CascadeType phổ biến

| CascadeType                  | Ý nghĩa (1 câu dễ nhớ)                                           | Dùng khi nào? (tình huống thực tế 2025)                                                                 | Ví dụ thực tế |
|------------------------------|------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|---------------|
| **CascadeType.ALL**          | Lan truyền **tất cả** operation (persist, merge, remove, refresh, detach) | Quan hệ **chủ sở hữu** (cha-con chặt chẽ): xóa user → xóa profile/order tự động | User ↔ Profile, User ↔ Order (1 user nhiều order) |
| **CascadeType.PERSIST**      | Chỉ lan truyền khi **persist** (save new entity)                 | Tạo mới entity con khi tạo entity cha (thường kết hợp ALL)                                             | Tạo user mới → tự động tạo profile mới |
| **CascadeType.MERGE**        | Chỉ lan truyền khi **merge** (update entity)                     | Cập nhật entity cha → cập nhật entity con tự động                                                      | Update user → update order liên quan |
| **CascadeType.REMOVE**       | Chỉ lan truyền khi **remove** (delete entity)                    | Xóa entity cha → xóa entity con tự động (kết hợp orphanRemoval)                                        | Xóa user → xóa order liên quan |
| **CascadeType.REFRESH**      | Lan truyền khi **refresh** (reload từ DB)                        | Hiếm dùng (thường không cần)                                                                           | Reload entity cha → reload entity con |
| **CascadeType.DETACH**       | Lan truyền khi **detach** (tách entity khỏi session)             | Hiếm dùng                                                                                              | Detach user → detach order |

### Ví dụ thực tế 2025 (Spring Boot + JPA)

```java
@Entity
public class User {

    @Id @GeneratedValue
    private Long id;

    @OneToMany(mappedBy = "user", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Order> orders = new ArrayList<>();

    @OneToOne(cascade = CascadeType.ALL, orphanRemoval = true)
    private Profile profile;
}
```

- **CascadeType.ALL**:  
  - `userRepository.save(user)` → tự động save `profile` và `orders`  
  - `userRepository.delete(user)` → tự động delete `profile` và `orders`

- **orphanRemoval = true**:  
  - `user.getOrders().remove(order)` → tự động delete order khỏi DB (không cần save)

### Best practice CascadeType 2025

| Quy tắc vàng                               | Lý do                                                                 |
|--------------------------------------------|-----------------------------------------------------------------------|
| **CascadeType.ALL** cho quan hệ **chủ sở hữu** (cha-con chặt chẽ) | Xóa user → xóa profile/order tự động, tiện lợi |
| **CascadeType.PERSIST + MERGE** cho quan hệ **con độc lập** | Tránh xóa nhầm (ví dụ: xóa user không xóa order) |
| **orphanRemoval = true** cho OneToMany     | Xóa item khỏi collection → xóa bản ghi DB tự động |
| **Không dùng CascadeType.ALL** cho ManyToMany | Dễ xóa nhầm liên kết (xóa user → xóa role) |
| **Kết hợp với @Transactional**             | Đảm bảo rollback nếu có lỗi |

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (15 giây)

“CascadeType là thuộc tính JPA để tự động lan truyền thao tác từ entity cha sang entity con (persist, merge, remove…).  
CascadeType.ALL dùng cho quan hệ chủ sở hữu (xóa user → xóa profile/order).  
Trong Spring Boot 2025, **CascadeType.ALL + orphanRemoval = true** là chuẩn cho OneToMany, nhưng cẩn thận với ManyToMany để tránh xóa nhầm.”

**Câu thần chú dễ nhớ:**

> **“CascadeType.ALL = thao tác cha → con theo luôn”**  
> **“orphanRemoval = xóa con khỏi list → xóa DB”**

## 10. Tại sao không nên return Entity ra API?

### Tại sao không nên return Entity trực tiếp ra API?

Việc return **Entity** (class được đánh dấu `@Entity` trong JPA/Hibernate) trực tiếp trong response của REST API là một **anti-pattern** nghiêm trọng trong Spring Boot (và các framework ORM khác).  
Dưới đây là 7 lý do chính (thực tế 2025 – ngân hàng, Shopee, Tiki, VPBank… đều cấm):

| # | Lý do chính | Hậu quả thực tế nếu vi phạm | Mức độ nghiêm trọng |
|---|-------------|-----------------------------|----------------------|
| 1 | **Expose field nhạy cảm** (bảo mật) | Trả về `password`, `salary`, `internalCode`, `createdBy`… → hacker đọc được | **Rất nghiêm trọng** – rò rỉ dữ liệu cá nhân, vi phạm GDPR/PDPA |
| 2 | **LazyInitializationException** | Quan hệ `@OneToMany`/`@ManyToMany` dùng `FetchType.LAZY` → khi serialize JSON (Jackson) sẽ cố load → lỗi nếu ngoài transaction | **Thường gặp** – API crash runtime |
| 3 | **N+1 query problem** | Serialize Entity → Jackson truy cập getter → load lazy relation → N+1 query → chậm kinh khủng | **Hiệu suất chết người** – API chậm 10–100x |
| 4 | **Infinite recursion / StackOverflowError** | Quan hệ bidirectional (User ↔ Order) → Jackson serialize vòng lặp vô hạn | **Crash API** – 500 Internal Server Error |
| 5 | **Over-posting / Mass Assignment** (khi nhận request) | Client gửi JSON → bind thẳng vào Entity → client có thể gửi field nhạy cảm (role=ADMIN, isActive=true) | **Bảo mật nghiêm trọng** – tấn công privilege escalation |
| 6 | **Phụ thuộc chặt chẽ giữa layer** | API trả Entity → thay đổi Entity (thêm field, đổi tên) → phá vỡ API contract → frontend phải sửa | **Khó maintain**, vi phạm Open/Closed Principle |
| 7 | **Khó version API** | API v1 trả Entity cũ → v2 cần thêm field → phải thay đổi Entity → ảnh hưởng tất cả client | **Không linh hoạt** – khó backward compatible |

### Cách đúng 2025: Luôn dùng DTO (Data Transfer Object)

```java
// Entity – chỉ dùng trong layer data
@Entity
public class User {
    @Id private Long id;
    private String username;
    private String password; // nhạy cảm
    @OneToMany private List<Order> orders;
}

// Response DTO – trả cho client
public record UserResponse(
    Long id,
    String username,
    String email
    // KHÔNG có password, orders
) { }

// Request DTO – nhận từ client
public record CreateUserRequest(
    @NotBlank String username,
    @Email String email,
    @Size(min=8) String password
) { }

// Controller
@PostMapping("/users")
public ResponseEntity<UserResponse> create(@RequestBody @Valid CreateUserRequest req) {
    User user = mapper.map(req, User.class); // MapStruct hoặc ModelMapper
    user.setPassword(passwordEncoder.encode(req.password()));
    User saved = userRepo.save(user);
    return ResponseEntity.created(...).body(mapper.map(saved, UserResponse.class));
}
```

### Câu trả lời phỏng vấn chuẩn tech lead 2025 (20 giây)

“Không nên return Entity ra API vì:  
1. Expose field nhạy cảm (password, internal data) → rủi ro bảo mật  
2. Dễ gây LazyInitializationException và N+1 query khi serialize  
3. Infinite recursion với quan hệ bidirectional  
4. Over-posting khi nhận request  
5. Khó maintain/version API khi Entity thay đổi  

**Best practice 2025**: luôn dùng **DTO riêng** cho request/response, map Entity ↔ DTO bằng MapStruct hoặc ModelMapper, kết hợp `@Valid` để validate.”

**Câu thần chú:**

> **“Entity ở trong nhà (DB), DTO ra ngoài đường (API)”**  
> **“Trả Entity = lộ mật khẩu + N+1 query + crash – sai nặng!”**

