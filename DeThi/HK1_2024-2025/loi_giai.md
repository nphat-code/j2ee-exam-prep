# Lời giải Đề thi Chuyên đề J2EE — HK1 2024–2025

> Đề gốc: [de_thi.md](./de_thi.md) | Ảnh đề: [trang_1.jpg](./trang_1.jpg)

---

## Câu 1. (3,0 điểm) — Spring Framework 6.x

### a. Dependency Injection (DI) là gì? Có những loại DI gì? Lợi ích sử dụng DI là gì?

- **Khái niệm:**
  **Dependency Injection (DI)** là một mẫu thiết kế (*design pattern*) hiện thực hóa nguyên lý **IoC (Inversion of Control)**. Thay vì một đối tượng tự khởi tạo các phụ thuộc (*dependencies*) mà nó cần bằng từ khóa `new`, **Spring IoC Container** sẽ chịu trách nhiệm tạo và tiêm (*inject*) các phụ thuộc đó vào đối tượng từ bên ngoài.

- **Các loại DI trong Spring:**
  1. **Constructor Injection (Tiêm qua hàm khởi tạo — khuyến nghị):** Truyền các phụ thuộc qua tham số của constructor. Đảm bảo tính bất biến (`final`) và các phụ thuộc bắt buộc luôn tồn tại.
     ```java
     @Service
     public class OrderService {
         private final PaymentService paymentService;
         public OrderService(PaymentService paymentService) {
             this.paymentService = paymentService;
         }
     }
     ```
  2. **Setter Injection (Tiêm qua phương thức setter):** Tiêm phụ thuộc qua hàm `set...()` có gắn `@Autowired`. Phù hợp với các phụ thuộc tùy chọn (*optional*).
  3. **Field Injection (Tiêm trực tiếp vào thuộc tính):** Gắn `@Autowired` trực tiếp lên biến thành viên. Ngắn gọn nhưng khó viết Unit Test và che giấu phụ thuộc (không khuyến nghị trong thực tế).

- **Lợi ích của DI:**
  - **Giảm sự phụ thuộc chặt (*Loose Coupling*):** Các lớp giao tiếp qua interface thay vì phụ thuộc vào lớp cụ thể.
  - **Dễ kiểm thử (*Testability*):** Dễ dàng thay thế phụ thuộc thật bằng đối tượng giả lập (*Mock/Stub*) khi viết Unit Test.
  - **Dễ bảo trì và mở rộng:** Thay đổi cách triển khai của một thành phần mà không phải sửa code ở nơi sử dụng.
  - **Tăng tính tái sử dụng và mã nguồn sạch hơn:** Loại bỏ code khởi tạo lặp lại.

---

### b. Vòng đời của một Bean (Spring Bean Lifecycle) là gì? Phạm vi của Bean là gì? Spring hỗ trợ những phạm vi nào?

- **Vòng đời của một Bean (Spring Bean Lifecycle):**
  Là chuỗi các giai đoạn mà một Spring Bean trải qua dưới sự quản lý của Spring IoC Container, từ lúc được khởi tạo cho đến khi bị hủy:
  1. **Instantiation (Khởi tạo):** Container tạo instance của Bean (dựa trên định nghĩa `@Component`, `@Bean`, XML...).
  2. **Populate Properties (Tiêm phụ thuộc):** Container inject các thuộc tính và dependencies (DI).
  3. **Aware Interfaces:** Nếu Bean triển khai các interface như `BeanNameAware`, `BeanFactoryAware`, `ApplicationContextAware`, Spring sẽ gọi các phương thức tương ứng.
  4. **Pre-Initialization (`BeanPostProcessor.postProcessBeforeInitialization`):** Xử lý trước khi khởi tạo.
  5. **Initialization (Khởi tạo tùy chỉnh):** Gọi lần lượt phương thức gắn `@PostConstruct`, `InitializingBean.afterPropertiesSet()`, và `init-method` tùy chỉnh.
  6. **Post-Initialization (`BeanPostProcessor.postProcessAfterInitialization`):** Xử lý sau khởi tạo (ví dụ: tạo Proxy cho AOP).
  7. **Ready (Sẵn sàng sử dụng):** Bean hoạt động và phục vụ ứng dụng.
  8. **Destruction (Hủy Bean):** Khi Container đóng lại (với `singleton`), gọi lần lượt `@PreDestroy`, `DisposableBean.destroy()`, và `destroy-method`.

- **Phạm vi của Bean (Bean Scope):**
  Là quy định về **vòng đời và số lượng instance** của một Bean được Spring Container tạo ra và chia sẻ trong ứng dụng (cấu hình bằng annotation `@Scope`).

- **Các phạm vi Bean mà Spring Framework hỗ trợ (6 loại):**
  1. **`singleton`** *(mặc định)*: Chỉ tạo **duy nhất 1 instance** cho mỗi Spring IoC Container.
  2. **`prototype`**: Tạo **1 instance mới** mỗi lần Bean được yêu cầu (*inject* hoặc `getBean()`).
  3. **`request`** *(Web)*: Tạo 1 instance cho mỗi HTTP request.
  4. **`session`** *(Web)*: Tạo 1 instance cho mỗi HTTP session của người dùng.
  5. **`application`** *(Web)*: Tạo 1 instance duy nhất cho toàn bộ vòng đời của `ServletContext`.
  6. **`websocket`** *(Web)*: Tạo 1 instance cho mỗi phiên kết nối WebSocket.

---

### c. Cách xử lý ngoại lệ trong Spring Framework?

Spring cung cấp nhiều cơ chế linh hoạt để xử lý ngoại lệ tập trung và rõ ràng:

1. **Xử lý cục bộ trong Controller bằng `@ExceptionHandler`:**
   Khai báo phương thức xử lý ngoại lệ ngay trong một Controller cụ thể.
2. **Xử lý toàn cục bằng `@ControllerAdvice` / `@RestControllerAdvice`:**
   Kết hợp với `@ExceptionHandler` để bắt và xử lý ngoại lệ cho **toàn bộ ứng dụng** tại một nơi duy nhất (trả về View hoặc JSON chuẩn hóa kèm `ResponseEntity`).
   ```java
   @RestControllerAdvice
   public class GlobalExceptionHandler {
       @ExceptionHandler(ResourceNotFoundException.class)
       public ResponseEntity<String> handleNotFound(ResourceNotFoundException ex) {
           return ResponseEntity.status(HttpStatus.NOT_FOUND).body(ex.getMessage());
       }
   }
   ```
3. **Dùng `@ResponseStatus` hoặc `ResponseStatusException`:**
   - Gắn `@ResponseStatus(HttpStatus.NOT_FOUND)` trực tiếp lên class Exception tùy chỉnh.
   - Hoặc ném `throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "Dữ liệu không hợp lệ")` ngay trong logic xử lý.
4. **Tùy biến mức thấp với `HandlerExceptionResolver` / `ResponseEntityExceptionHandler`:**
   Kế thừa `ResponseEntityExceptionHandler` để ghi đè cách xử lý các ngoại lệ mặc định của Spring MVC (như lỗi validation `MethodArgumentNotValidException`).

---

## Câu 2. (2,0 điểm) — Spring Boot 3.x

### a. Spring Boot là gì? Mục tiêu chính của Spring Boot là gì?

- **Spring Boot là gì?**
  Là một framework mã nguồn mở xây dựng trên nền tảng **Spring Framework**, giúp lập trình viên tạo nhanh các ứng dụng Spring độc lập (*stand-alone*) và sẵn sàng triển khai thực tế (*production-ready*) với cấu hình tối thiểu.

- **Mục tiêu chính:**
  - Giảm thiểu cấu hình XML và mã nguồn lặp lại (*boilerplate code*) theo triết lý **Convention over Configuration** (ưu tiên quy ước mặc định).
  - Rút ngắn thời gian phát triển và khởi tạo dự án.
  - Đóng gói ứng dụng gọn nhẹ (file `.jar` tự chạy kèm server nhúng), dễ triển khai lên Cloud / Microservices.
  - Cung cấp sẵn các tính năng vận hành (giám sát, health check, metrics) mà không cần cấu hình phức tạp.

---

### b. Liệt kê những chức năng quan trọng của Spring Boot?

1. **Auto-Configuration (Cấu hình tự động):** Tự động cấu hình Bean dựa trên các thư viện có sẵn trong classpath (`@EnableAutoConfiguration`).
2. **Starter Dependencies:** Cung cấp các bộ thư viện đóng gói sẵn theo chức năng, tự quản lý phiên bản tương thích.
3. **Embedded Servers (Server nhúng):** Tích hợp sẵn Tomcat/Jetty/Undertow, chạy trực tiếp bằng `java -jar`.
4. **Spring Boot Actuator:** Hỗ trợ giám sát và quản trị ứng dụng ở môi trường production (`/actuator/health`, `/actuator/metrics`, `/actuator/info`).
5. **Externalized Configuration & Profiles:** Quản lý cấu hình linh hoạt qua `application.properties` / `application.yml`, biến môi trường, và tách môi trường (`dev`, `test`, `prod`).
6. **Spring Boot DevTools:** Hỗ trợ tự động khởi động lại (*hot reload*) giúp tăng tốc độ lập trình.

---

### c. Embedded Server là gì? Embedded Server mặc định trong Spring Boot là gì?

- **Embedded Server (Máy chủ nhúng):** Là một Web Server / Servlet Container được **nhúng trực tiếp vào bên trong ứng dụng** (thư viện dependency) thay vì phải cài đặt server riêng bên ngoài rồi deploy file `.war`. Khi chạy file `.jar` của ứng dụng, server sẽ tự động khởi động cùng ứng dụng.
- **Embedded Server mặc định trong Spring Boot:** **Apache Tomcat** (ngoài ra Spring Boot cũng hỗ trợ chuyển đổi sang **Jetty** hoặc **Undertow**).

---

### d. Starter Project là gì? Liệt kê ba Starter Project mà bạn biết?

- **Starter Project (Spring Boot Starter):** Là một gói mô tả dependency (*dependency descriptor*) tập hợp sẵn toàn bộ các thư viện cần thiết và tương thích phiên bản cho một tính năng cụ thể, giúp người dùng chỉ cần khai báo **1 dependency duy nhất** trong `pom.xml` hoặc `build.gradle`.
- **Ví dụ 3 Starter Project phổ biến:**
  1. `spring-boot-starter-web`: Xây dựng ứng dụng Web MVC và RESTful API (kèm Spring MVC, Jackson, Tomcat).
  2. `spring-boot-starter-data-jpa`: Làm việc với CSDL quan hệ thông qua Spring Data JPA và Hibernate.
  3. `spring-boot-starter-security`: Tích hợp bảo mật (xác thực & phân quyền) với Spring Security.
  *(Có thể nêu thêm: `spring-boot-starter-test`, `spring-boot-starter-thymeleaf`, `spring-boot-starter-hateoas`.)*

---

## Câu 3. (3,0 điểm) — Java Persistence API (JPA) & Spring Data JPA

### a. Điểm mạnh của JPA? Kể tên 2 ORM Framework? JPQL là gì? Một số chức năng có trong JPQL?

- **Điểm mạnh của JPA:**
  - **Chuẩn hóa và độc lập nhà cung cấp:** Là đặc tả (*specification*) chuẩn của Java/Jakarta EE, dễ dàng thay đổi ORM triển khai mà không sửa nhiều code.
  - **Giảm mã JDBC lặp lại:** Tự động ánh xạ giữa đối tượng Java và bảng CSDL (CRUD, quản lý kết nối, ResultSet).
  - **Hỗ trợ mô hình hướng đối tượng:** Quản lý tốt các quan hệ (`@OneToOne`, `@OneToMany`, `@ManyToMany`), kế thừa, lazy/eager loading và caching.
  - **Độc lập hệ quản trị CSDL:** Dùng JPQL giúp dễ chuyển đổi giữa MySQL, PostgreSQL, SQL Server, Oracle...

- **2 ORM Framework phổ biến:**
  1. **Hibernate** *(phổ biến nhất, mặc định trong Spring Data JPA)*
  2. **EclipseLink** *(hoặc **OpenJPA**)*

- **JPQL (Java Persistence Query Language):**
  Là ngôn ngữ truy vấn hướng đối tượng của JPA, cú pháp tương tự SQL nhưng truy vấn dựa trên **tên lớp Entity và thuộc tính Java** thay vì tên bảng và tên cột trong CSDL.

- **Một số chức năng có trong JPQL:**
  - Truy vấn và thao tác dữ liệu: `SELECT`, `UPDATE`, `DELETE`.
  - Lọc và sắp xếp: `WHERE`, `ORDER BY`, `DISTINCT`.
  - Liên kết quan hệ giữa các Entity: `JOIN`, `LEFT JOIN`, `JOIN FETCH`.
  - Nhóm và tổng hợp dữ liệu: `GROUP BY`, `HAVING`, cùng các hàm `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`.
  - Truyền tham số an toàn chống SQL Injection: Named parameters (`:name`) và Positional parameters (`?1`).
  - Các hàm xử lý chuỗi, số, ngày giờ (`LOWER`, `UPPER`, `CONCAT`, `LENGTH`, `SUBSTRING`, `CURRENT_DATE`...).

---

### b. Các loại Collection được sử dụng trong JPA? Native Query là gì? Khi nào sử dụng Native Query?

- **Các loại Collection được sử dụng trong JPA** (thường dùng với `@OneToMany`, `@ManyToMany`, hoặc `@ElementCollection`):
  1. **`Collection<T>`**: Tập hợp tổng quát không đảm bảo thứ tự và cho phép trùng lặp.
  2. **`List<T>`**: Tập hợp có thứ tự theo chỉ mục, cho phép phần tử trùng lặp (hỗ trợ `@OrderBy`, `@OrderColumn`).
  3. **`Set<T>`**: Tập hợp **không chứa phần tử trùng lặp**.
  4. **`Map<K, V>`**: Lưu trữ dữ liệu theo cặp khóa – giá trị (hỗ trợ `@MapKey`, `@MapKeyColumn`).

- **Native Query là gì?**
  Là cơ chế trong JPA cho phép thực thi **câu lệnh SQL thuần** theo đúng cú pháp của hệ quản trị CSDL cụ thể (sử dụng `entityManager.createNativeQuery(...)` hoặc `@Query(value = "SELECT * FROM ...", nativeQuery = true)`).

- **Khi nào nên sử dụng Native Query?**
  - Khi câu truy vấn quá phức tạp mà JPQL không hỗ trợ (ví dụ: CTE `WITH`, Window Functions, truy vấn đệ quy, `UNION` phức tạp).
  - Khi cần dùng các hàm hoặc tính năng đặc thù của riêng một DBMS (như kiểu `JSONB` của PostgreSQL, Full-Text Search của MySQL).
  - Khi cần gọi **Stored Procedure** hoặc tối ưu hiệu năng cho các truy vấn báo cáo dữ liệu lớn.

---

### c. Spring Data là gì? Spring Data JPA là gì?

- **Spring Data là gì?**
  Là một dự án tổng (*umbrella project*) trong hệ sinh thái Spring nhằm cung cấp một **mô hình lập trình nhất quán, thống nhất** để truy cập nhiều loại nguồn dữ liệu khác nhau (CSDL quan hệ SQL, NoSQL như MongoDB, Redis, Elasticsearch...) mà vẫn giữ được đặc trưng của từng loại CSDL.

- **Spring Data JPA là gì?**
  Là một module con của Spring Data chuyên làm việc với **CSDL quan hệ dựa trên JPA**. Nó giúp loại bỏ gần như toàn bộ mã nguồn tầng DAO/Repository lặp lại bằng cách:
  - Cung cấp sẵn các interface như `CrudRepository`, `PagingAndSortingRepository`, `JpaRepository` — Spring sẽ tự động sinh lớp triển khai lúc chạy (*runtime*).
  - Hỗ trợ **Derived Query Methods** (tự sinh câu truy vấn từ tên hàm, ví dụ `findByEmailAndStatus(...)`).
  - Tích hợp sẵn phân trang (`Pageable`), sắp xếp (`Sort`), `@Query` (JPQL & Native Query) và Auditing.

---

## Câu 4. (2,0 điểm) — Spring Web và Spring REST

### a. Sự khác nhau giữa hai annotation `@Controller` và `@RestController`?

| Tiêu chí | `@Controller` | `@RestController` |
|---|---|---|
| **Mục đích** | Xây dựng ứng dụng **Spring MVC** truyền thống (trả về trang web HTML). | Xây dựng **RESTful Web Services / REST API**. |
| **Bản chất** | Chuyên biệt hóa từ `@Component`. | Là tổ hợp **`@Controller` + `@ResponseBody`**. |
| **Giá trị trả về** | Thường trả về **tên View** (JSP, Thymeleaf) để `ViewResolver` render thành HTML. | Trả về **dữ liệu trực tiếp** (JSON/XML) ghi vào HTTP Response Body thông qua `HttpMessageConverter`. |
| **Muốn trả JSON** | Phải gắn thêm `@ResponseBody` lên từng method. | Tự động áp dụng `@ResponseBody` cho mọi method trong class. |

---

### b. Path Variable là gì? Model Attribute là gì? Session Attribute là gì?

1. **Path Variable (`@PathVariable`):**
   Dùng để trích xuất giá trị động nằm ngay trong đường dẫn URL (URI template) và gán vào tham số của phương thức Controller.
   - *Ví dụ:* `@GetMapping("/users/{id}")` → `public User getUser(@PathVariable Long id)`

2. **Model Attribute (`@ModelAttribute`):**
   Dùng để liên kết (*data binding*) dữ liệu từ HTTP request (thường là form HTML) vào một đối tượng Java (Model) và tự động đưa đối tượng đó vào `Model` để hiển thị ra View; hoặc gắn trên phương thức để nạp dữ liệu dùng chung cho mọi View trong Controller.
   - *Ví dụ:* `public String save(@ModelAttribute("user") User user)`

3. **Session Attribute (`@SessionAttributes` / `@SessionAttribute`):**
   Dùng để lưu trữ và truy xuất dữ liệu trong **HTTP Session**, giúp giữ trạng thái của người dùng xuyên suốt nhiều request liên tiếp (ví dụ: giỏ hàng, thông tin tài khoản đang đăng nhập, form nhiều bước).
   - `@SessionAttributes("cart")`: Chỉ định attribute trong Model sẽ được lưu vào Session.
   - `@SessionAttribute("cart")`: Lấy trực tiếp attribute đã có sẵn trong Session đưa vào tham số hàm xử lý.

---

### c. Cách để bảo mật REST API?

Để bảo mật REST API trong thực tế (đặc biệt với Spring Boot), cần áp dụng đồng bộ các biện pháp:
1. **Mã hóa đường truyền bằng HTTPS (TLS/SSL):** Chống nghe lén và sửa đổi dữ liệu trên mạng.
2. **Xác thực (*Authentication*) không trạng thái (*Stateless*):** Sử dụng **Spring Security** kết hợp **JWT (JSON Web Token)** hoặc **OAuth 2.0 / OpenID Connect** (truyền qua header `Authorization: Bearer <token>`).
3. **Phân quyền (*Authorization* — RBAC):** Kiểm soát quyền truy cập theo vai trò/quyền hạn bằng `@PreAuthorize`, `@Secured`, `requestMatchers(...).hasRole(...)`.
4. **Kiểm tra dữ liệu đầu vào (*Input Validation*):** Dùng Jakarta Validation (`@Valid`, `@NotBlank`, `@Email`...) để chống SQL Injection, XSS, dữ liệu sai định dạng.
5. **Cấu hình CORS chặt chẽ:** Chỉ cho phép các domain (*origin*) tin cậy gọi API.
6. **Giới hạn tần suất (*Rate Limiting*) & ẩn thông tin lỗi nội bộ:** Chống tấn công Brute-force/DDoS và không trả stack trace của server ra JSON response.

---

### d. HATEOAS là gì? Cách cài đặt HATEOAS trong Spring?

- **HATEOAS là gì?**
  **HATEOAS** (*Hypermedia As The Engine Of Application State*) là một nguyên tắc/ràng buộc của kiến trúc REST. Theo đó, dữ liệu server trả về cho client **không chỉ gồm dữ liệu tài nguyên**, mà còn đính kèm **các siêu liên kết (`_links`)** chỉ dẫn những hành động tiếp theo mà client có thể thực hiện (như `self`, `update`, `delete`, `all-users`), giúp client tự điều hướng mà không cần hard-code URL.

- **Cách cài đặt HATEOAS trong Spring Boot (3 bước):**
  1. **Thêm dependency** `spring-boot-starter-hateoas` vào `pom.xml` (hoặc `build.gradle`).
  2. **Bọc đối tượng trả về** bằng `EntityModel<T>` (cho 1 đối tượng), `CollectionModel<T>` (cho danh sách), hoặc cho lớp DTO kế thừa `RepresentationModel<T>`.
  3. **Tạo và gắn liên kết** bằng `WebMvcLinkBuilder` (`linkTo` và `methodOn`):
     ```java
     @GetMapping("/users/{id}")
     public EntityModel<User> getUser(@PathVariable Long id) {
         User user = userService.findById(id);
         EntityModel<User> resource = EntityModel.of(user);
         resource.add(WebMvcLinkBuilder.linkTo(
                 WebMvcLinkBuilder.methodOn(UserController.class).getUser(id)).withSelfRel());
         resource.add(WebMvcLinkBuilder.linkTo(
                 WebMvcLinkBuilder.methodOn(UserController.class).getAllUsers()).withRel("all-users"));
         return resource;
     }
     ```

