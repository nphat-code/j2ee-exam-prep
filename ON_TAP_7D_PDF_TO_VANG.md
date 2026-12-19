# Tổng hợp 58 Câu hỏi Tô vàng trong PDF — Trọng tâm ~7 điểm

> **Nguồn:** `updated_2023_Ch6_7_8_10_12_Interview_Guide...pdf`
> **Lưu ý:** Trong file PDF, 5 chương được tô vàng là **Chapter 6 (Spring Framework), Chapter 7 (Spring Boot), Chapter 8 (Microservice), Chapter 10 (REST), và Chapter 12 (Hibernate-JPA)** *(không có câu tô vàng ở Chapter 5 Java 8)*.
> Các câu trả lời dưới đây được tóm gọn theo đúng ý chính để dễ học thuộc khi thi **đóng tài liệu**.

---

## Chương 6: Spring Framework (19 câu — tr. 173–196)

### 1. Dependency Injection (DI) là gì? *(tr. 173)*
- **Dependency Injection (DI)** là design pattern hiện thực hóa nguyên lý **IoC (Inversion of Control)**: thay vì đối tượng tự tạo phụ thuộc bằng `new`, **Spring IoC Container** sẽ tạo và tiêm (*inject*) các phụ thuộc đó từ bên ngoài vào.

### 2. Có những loại Dependency Injection nào và lợi ích khi sử dụng là gì? *(tr. 173)*
- **3 loại DI:**
  1. **Constructor Injection:** Tiêm qua tham số constructor.
  2. **Setter Injection:** Tiêm qua hàm setter (`@Autowired`).
  3. **Field Injection:** Tiêm trực tiếp vào thuộc tính (`@Autowired` trên field).
- **Lợi ích:** Giảm sự phụ thuộc chặt (*loose coupling*), dễ viết Unit Test (mock phụ thuộc), dễ bảo trì, mở rộng và tái sử dụng code.

### 3. Bạn ưu tiên sử dụng loại Dependency Injection nào? Vì sao? *(tr. 175)*
- Ưu tiên **Constructor Injection** vì:
  - Đảm bảo phụ thuộc bắt buộc luôn có giá trị khi tạo đối tượng (tránh `NullPointerException`).
  - Hỗ trợ `final` (tính bất biến — *immutability*).
  - Dễ viết Unit Test không cần Spring Container.
  - Phát hiện sớm lỗi *cyclic dependency* lúc khởi động.

### 4. Inversion of Control (IoC) hoạt động như thế nào bên trong Spring Container? *(tr. 176)*
1. Đọc metadata cấu hình (Annotations `@Component`/`@Bean`, Java Config hoặc XML).
2. Khởi tạo các Bean (Instantiation).
3. Quản lý và tiêm các phụ thuộc giữa các Bean (DI).
4. Quản lý toàn bộ vòng đời Bean (Lifecycle) từ khởi tạo đến hủy.

### 5. Sự khác nhau giữa `BeanFactory` và `ApplicationContext` là gì? *(tr. 177)*
| Tiêu chí | `BeanFactory` | `ApplicationContext` |
|---|---|---|
| **Bản chất** | Container cơ bản, nhẹ (*lightweight*). | Kế thừa `BeanFactory`, đầy đủ tính năng enterprise. |
| **Khởi tạo Bean** | **Lazy loading** (chỉ tạo khi gọi `getBean()`). | **Eager loading** (tạo sẵn singleton bean lúc khởi động). |
| **Tính năng nâng cao** | Không hỗ trợ i18n, Event, AOP tích hợp. | Hỗ trợ **Internationalization (i18n)**, **Event propagation**, **AOP**, Web context. |

### 6. Sự khác nhau giữa `ApplicationContext` và `BeanContext` là gì? *(tr. 178)*
- **`ApplicationContext`**: Context cấp cao nhất (*top-level*), quản lý vòng đời toàn bộ các Bean trong ứng dụng và cung cấp các dịch vụ enterprise (i18n, events, AOP).
- **`BeanContext`**: Context con (*child context*) cục bộ, quản lý một nhóm Bean cụ thể; phạm vi hẹp hơn và không có đầy đủ tính năng cấp ứng dụng như `ApplicationContext`.

### 7. Vòng đời của một Bean (Spring Bean Lifecycle) là gì? *(tr. 179)*
Gồm 3 giai đoạn lớn (8 bước chi tiết):
1. **Instantiation (Khởi tạo):** Tạo instance của Bean.
2. **Configuration / Initialization (Cấu hình & Khởi tạo):**
   - Tiêm phụ thuộc (Populate Properties / DI).
   - Gọi `Aware` interfaces (`BeanNameAware`, `ApplicationContextAware`).
   - `BeanPostProcessor.postProcessBeforeInitialization()`.
   - Gọi `@PostConstruct` → `InitializingBean.afterPropertiesSet()` → `init-method`.
   - `BeanPostProcessor.postProcessAfterInitialization()`.
3. **Destruction (Hủy):** Khi đóng Container, gọi `@PreDestroy` → `DisposableBean.destroy()` → `destroy-method`.

### 8. Phạm vi của Bean (Bean Scopes) là gì? Phạm vi `prototype` và `request` là gì? *(tr. 180)*
- **Bean Scope** quy định vòng đời và số lượng instance của một Bean được Spring Container tạo ra.
- Các scope: `singleton` (mặc định), `prototype`, `request`, `session`, `application`, `websocket`.
- **`prototype`:** Tạo **một instance mới hoàn toàn** mỗi khi Bean được yêu cầu (`getBean()` hoặc inject). Spring không quản lý giai đoạn hủy của prototype bean.
- **`request`:** *(Web)* Tạo **một instance mới cho mỗi HTTP request**; khi request kết thúc, Bean bị hủy.

### 9. Bean được tiêm (inject) vào trong Spring bằng những cách nào? *(tr. 181)*
Thông qua 3 cách: **Constructor Injection**, **Setter Injection**, và **Field Injection** (sử dụng `@Autowired`, `@Inject`, `@Resource`, hoặc khai báo trong `@Configuration` + `@Bean`).

### 10. Làm thế nào để xử lý phụ thuộc vòng (Cyclic Dependency) giữa các Bean? *(tr. 183)*
*(Khi Bean A phụ thuộc Bean B và Bean B phụ thuộc ngược lại Bean A)*:
1. **Thiết kế lại kiến trúc** (tốt nhất): Tách phần logic chung ra Bean C để phá vòng lặp.
2. **Dùng `@Lazy`** trên một trong hai phụ thuộc (trì hoãn khởi tạo bằng Proxy).
3. **Chuyển từ Constructor Injection sang Setter/Field Injection.**
4. Dùng `@PostConstruct` hoặc `ApplicationContextAware` để lấy bean sau khi khởi tạo.

### 11. Phương thức/cơ chế nào được gọi trước hoặc ngay khi khởi động ứng dụng Spring Boot? *(tr. 184–185)*
- `main()` method (trước khi gọi `SpringApplication.run(...)`).
- `@PostConstruct`: Chạy ngay sau khi Bean được tạo và tiêm phụ thuộc xong.
- Implement `CommandLineRunner` hoặc `ApplicationRunner`: Chạy code khởi tạo ngay sau khi `ApplicationContext` được nạp xong.
- Lắng nghe `ApplicationStartingEvent` / `ApplicationReadyEvent`.

### 12. Cách xử lý ngoại lệ (Exception Handling) trong Spring Framework? *(tr. 185)*
1. `@ExceptionHandler`: Bắt ngoại lệ cục bộ trong một Controller.
2. `@ControllerAdvice` / `@RestControllerAdvice`: Bắt ngoại lệ **toàn cục** cho cả ứng dụng.
3. `@ResponseStatus` / `ResponseStatusException`: Gắn trực tiếp HTTP status code cho ngoại lệ.
4. `HandlerExceptionResolver` / kế thừa `ResponseEntityExceptionHandler`.

### 13. `Filter` hoạt động như thế nào trong Spring? *(tr. 186–187)*
- `Filter` hoạt động ở tầng **Servlet Container** (chặn request **trước khi** vào `DispatcherServlet` và chặn response **trước khi** trả về client) — thường dùng cho logging, authentication, CORS, nén dữ liệu.
- Triển khai interface `javax.servlet.Filter` (hoặc `jakarta.servlet.Filter`) với 3 method: `init()`, `doFilter()`, `destroy()`.
- Đăng ký bằng `FilterRegistrationBean`, `@WebFilter`, hoặc `@Component`.

### 14. Luồng xử lý của Spring MVC (Spring MVC Flow) diễn ra như thế nào? *(tr. 187)*
1. Client gửi HTTP Request → **`DispatcherServlet`** (Front Controller).
2. `DispatcherServlet` hỏi **`HandlerMapping`** để tìm Controller phù hợp.
3. `DispatcherServlet` gọi **`HandlerAdapter`** thực thi phương thức trong **Controller**.
4. Controller xử lý logic (gọi Service/Repository) và trả về **`ModelAndView`** (tên View + dữ liệu Model).
5. `DispatcherServlet` chuyển tên View cho **`ViewResolver`** để tìm file View thực tế (JSP/Thymeleaf).
6. Render View với dữ liệu Model và trả **HTTP Response** về cho Client.

### 15. Bean phạm vi `singleton` có thể xử lý nhiều request song song không? *(tr. 189)*
- **Có.** Nhiều thread (request song song) có thể dùng chung 1 instance singleton bean cùng lúc.
- **Điều kiện an toàn:** Bean phải là **stateless** (không lưu trạng thái thay đổi được trong biến instance). Nếu có trạng thái dùng chung (*stateful*), phải đồng bộ hóa (`synchronized`, `Atomic...`, `ThreadLocal`) để tránh race condition.

### 16. Kể tên các Design Pattern được sử dụng bên trong Spring Framework? *(tr. 190–191)*
1. **IoC / Dependency Injection:** Quản lý phụ thuộc.
2. **Singleton:** Mặc định cho Spring Bean.
3. **Factory:** `BeanFactory`, `ApplicationContext` tạo Bean.
4. **Proxy:** Spring AOP, `@Transactional`, `@Lazy`.
5. **Front Controller:** `DispatcherServlet` trong Spring MVC.
6. **Template Method:** `JdbcTemplate`, `RestTemplate`.
7. **Observer:** `ApplicationEvent` và `ApplicationListener`.
8. **Command & Façade:** Đóng gói tác vụ và đơn giản hóa giao diện hệ thống phức tạp.

### 17. Bean phạm vi `singleton` có an toàn đa luồng (thread-safe) không? *(tr. 191)*
- **Bản chất: KHÔNG tự động thread-safe nếu Bean có trạng thái thay đổi (*mutable shared state*).**
- Tuy nhiên, nếu Bean được thiết kế **stateless** (chỉ chứa các phụ thuộc bất biến `final` và biến cục bộ trong method — chuẩn mặc định của Controller/Service/Repository) thì **an toàn đa luồng (*thread-safe*)**.

### 18. Sự khác nhau giữa Spring Boot và Spring Framework là gì? *(tr. 196)*
| Tiêu chí | Spring Framework | Spring Boot |
|---|---|---|
| **Cấu hình** | Nhiều cấu hình thủ công (XML / Java Config). | **Auto-configuration** (cấu hình tự động tối thiểu). |
| **Server** | Phải cài server ngoài (Tomcat) và deploy `.war`. | Tích hợp **Embedded Server** (Tomcat mặc định), chạy `.jar`. |
| **Dependencies** | Khai báo từng thư viện và tự lo xung đột phiên bản. | Dùng **Starter Projects** đóng gói sẵn. |
| **Mục tiêu** | Nền tảng cốt lõi (IoC, DI, AOP, MVC). | Tăng tốc phát triển ứng dụng production-ready nhanh chóng. |

### 19. Làm thế nào để tạo một `prototype` bean? *(tr. 196)*
- Gắn annotation `@Scope("prototype")` (hoặc `@Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE)`) lên class `@Component` hoặc method `@Bean`.

---

## Chương 7: Spring Boot (16 câu — tr. 199–235)

### 20. Điểm khởi chạy (Entry Point) của Spring Boot và cơ chế hoạt động của `@SpringBootApplication`? *(tr. 199)*
- **Entry point:** Class chứa hàm `public static void main(String[] args)` gọi `SpringApplication.run(App.class, args)` và gắn `@SpringBootApplication`.
- **`@SpringBootApplication`** là tổ hợp của 3 annotation:
  1. `@SpringBootConfiguration` (tương đương `@Configuration`): Đánh dấu lớp cấu hình Bean.
  2. `@EnableAutoConfiguration`: Tự động cấu hình Spring dựa trên các jar có trong classpath.
  3. `@ComponentScan`: Quét các component trong package hiện tại và các package con.

### 21. Giải thích các annotation cơ bản trong Spring Boot *(tr. 200–208)*
- `@Component`: Đánh dấu lớp là Spring-managed Bean tổng quát.
- `@Autowired`: Tự động tiêm (inject) Bean phụ thuộc.
- `@GetMapping`: Ánh xạ HTTP GET request tới handler method.
- `@PostMapping`: Ánh xạ HTTP POST request tới handler method.
- `@Repository`: Đánh dấu lớp tầng DAO/truy cập CSDL (tự động chuyển đổi ngoại lệ CSDL sang `DataAccessException`).
- `@Service`: Đánh dấu lớp tầng xử lý nghiệp vụ (*business logic*).
- `@Controller`: Đánh dấu lớp Controller trong Spring MVC (trả về View).

### 22. Sự khác nhau giữa `@Component`, `@Service`, `@Repository` và `@Controller`? *(tr. 209)*
- Đều là stereotype annotation để Spring tự phát hiện và đăng ký làm Bean, nhưng khác nhau về **vai trò kiến trúc**:
  - `@Component`: Tổng quát (dùng cho mọi component chung).
  - `@Controller`: Tầng Presentation (nhận HTTP request, điều hướng View).
  - `@Service`: Tầng Business Logic (xử lý nghiệp vụ).
  - `@Repository`: Tầng Persistence/DAO (giao tiếp DB + dịch ngoại lệ DB tự động).

### 23. Công dụng của `@ComponentScan` là gì? *(tr. 210)*
- Chỉ định các package để Spring tự động quét tìm các lớp gắn `@Component`, `@Service`, `@Repository`, `@Controller`, `@Configuration` và đăng ký chúng thành Bean trong IoC Container.

### 24. Sự khác nhau giữa hai annotation `@Controller` và `@RestController`? *(tr. 212)*
- `@Controller`: Dùng cho Spring MVC, trả về **tên View** (HTML/JSP/Thymeleaf); muốn trả JSON phải thêm `@ResponseBody`.
- `@RestController`: Bằng **`@Controller` + `@ResponseBody`**, mặc định trả về **dữ liệu trực tiếp** (JSON/XML) vào HTTP Response Body — dùng cho REST API.

### 25. Annotation `@ResponseBody` có ý nghĩa gì? *(tr. 213)*
- Báo cho Spring biết giá trị trả về của method **không phải tên View**, mà cần được chuyển đổi (*serialize* qua `HttpMessageConverter`, ví dụ Jackson → JSON) và ghi trực tiếp vào **HTTP Response Body**.

### 26. Làm thế nào để loại trừ (exclude) một cấu hình tự động (auto-configuration)? *(tr. 214)*
1. Dùng thuộc tính `exclude` trên `@SpringBootApplication`:
   `@SpringBootApplication(exclude = { SecurityAutoConfiguration.class })`
2. Hoặc cấu hình trong `application.properties`:
   `spring.autoconfigure.exclude=org.springframework.boot.autoconfigure.security.servlet.SecurityAutoConfiguration`

### 27. Làm thế nào để phương thức `POST` có tính lũy đẳng (idempotent) trong Spring Boot? *(tr. 215)*
- Mặc định `POST` **không idempotent** (gọi nhiều lần tạo nhiều bản ghi).
- **Cách làm idempotent:** Client gửi kèm một **Idempotency Key** (UUID duy nhất trong Header, ví dụ `Idempotency-Key`). Server kiểm tra key này trong DB/Redis: nếu đã xử lý rồi thì **trả lại kết quả cũ** thay vì tạo bản ghi mới.

### 28. Spring Boot Profile là gì? *(tr. 216)*
- Cơ chế nhóm các cấu hình và Bean theo từng môi trường chạy khác nhau như `dev`, `qa`/`test`, `prod` (dùng `@Profile("dev")` hoặc file `application-{profile}.properties`).

### 29. Làm thế nào để cấu hình properties cho các môi trường khác nhau như Dev, QA và PROD? *(tr. 217)*
1. Tạo các file riêng: `application-dev.properties`, `application-qa.properties`, `application-prod.properties`.
2. Kích hoạt profile mong muốn bằng:
   - `spring.profiles.active=prod` trong `application.properties`, hoặc
   - Biến môi trường `SPRING_PROFILES_ACTIVE=prod`, hoặc
   - Tham số dòng lệnh `--spring.profiles.active=prod`.

### 30. Trình bày khái niệm AOP, các annotation thường dùng và cách định nghĩa Pointcut? *(tr. 218)*
- **AOP (Aspect-Oriented Programming):** Lập trình hướng khía cạnh giúp tách biệt các logic cắt ngang (*cross-cutting concerns* như logging, security, transaction) khỏi logic nghiệp vụ chính.
- **Khái niệm & Annotation chính:**
  - **Aspect (`@Aspect`):** Module chứa cross-cutting concern.
  - **Join Point:** Điểm thực thi (ví dụ: lời gọi method).
  - **Pointcut (`@Pointcut`):** Biểu thức xác định những Join Point nào được áp dụng.
  - **Advice:** Hành động thực thi tại Pointcut: `@Before`, `@After`, `@AfterReturning`, `@AfterThrowing`, `@Around`.
- **Cách định nghĩa Pointcut:** Dùng biểu thức `execution(...)`, ví dụ:
  `@Pointcut("execution(* com.example.service.*.*(..))")`

### 31. Cách sử dụng quản lý giao dịch (Transaction Management) trong Spring Boot? *(tr. 220)*
- Dùng annotation **`@Transactional`** trên class hoặc method (thường ở tầng `@Service`).
- Đảm bảo tính **ACID**: nếu mọi thao tác DB thành công thì **commit**, nếu xảy ra `RuntimeException` (hoặc ngoại lệ chỉ định trong `rollbackFor`) thì tự động **rollback**.
- Hỗ trợ tùy chỉnh `propagation` (lan truyền) và `isolation` (mức cô lập).

### 32. Cách xử lý bảo mật (Security) trong Spring Boot? *(tr. 224)*
1. Thêm `spring-boot-starter-security`.
2. Cấu hình `SecurityFilterChain` bean (tắt/bật CSRF, phân quyền URL qua `requestMatchers`, chọn stateless session cho REST).
3. Cấu hình `UserDetailsService` và `PasswordEncoder` (`BCryptPasswordEncoder`).
4. Dùng JWT / OAuth2 cho xác thực API và `@PreAuthorize` cho phân quyền mức method.

### 33. JWT Token là gì và Spring Boot lấy thông tin token đó bằng cách nào? *(tr. 225)*
- **JWT (JSON Web Token):** Chuỗi token gọn nhẹ, tự chứa thông tin (*stateless*) dùng để truyền thông tin xác thực an toàn giữa Client và Server.
- **Cách Spring Boot lấy JWT:** Client gửi token trong HTTP Header `Authorization: Bearer <token>`. Spring Boot dùng một **OncePerRequestFilter** để đọc header `Authorization`, cắt bỏ tiền tố `"Bearer "`, xác thực chữ ký và nạp thông tin user vào `SecurityContextHolder`.

### 34. JWT Token hoạt động bên trong như thế nào? *(tr. 227)*
- Cấu trúc JWT gồm **3 phần** ngăn cách bởi dấu chấm (`Header.Payload.Signature`):
  1. **Header:** Loại token (`JWT`) và thuật toán ký (`HS256`, `RS256`).
  2. **Payload:** Chứa các *claims* (userId, username, roles, thời gian hết hạn `exp`).
  3. **Signature:** Chữ ký số tạo từ `Base64(Header) + "." + Base64(Payload)` băm cùng **Secret Key** (hoặc Private Key).
- **Quy trình:** User đăng nhập thành công → Server tạo và ký JWT trả về → Client lưu và gửi kèm JWT trong mọi request → Server xác minh chữ ký và `exp` mà không cần lưu session trên server.

### 35. Cách xây dựng trình xử lý ngoại lệ tùy chỉnh (Custom Exception Handler) trong Spring Boot? *(tr. 235)*
1. Tạo class ngoại lệ tùy chỉnh (kế thừa `RuntimeException`).
2. Tạo class xử lý toàn cục gắn `@RestControllerAdvice` (hoặc `@ControllerAdvice`).
3. Viết các method gắn `@ExceptionHandler(MyCustomException.class)` trả về `ResponseEntity` chứa mã lỗi HTTP và thông điệp chuẩn hóa.

---

## Chương 8: Microservice (10 câu — tr. 239–251)

### 36. Microservice là gì? Các đặc điểm chính của Microservice? *(tr. 239)*
- **Khái niệm:** Kiến trúc phân tách một ứng dụng lớn thành tập hợp các **dịch vụ nhỏ, độc lập**, mỗi dịch vụ đảm nhận một nghiệp vụ cụ thể và giao tiếp qua API nhẹ (REST, gRPC, Message Queue).
- **Đặc điểm:** Độc lập phát triển & triển khai, tổ chức xoay quanh nghiệp vụ (*business capability*), cơ sở dữ liệu phi tập trung, cô lập lỗi (*fault isolation*), dễ mở rộng từng phần.

### 37. Ưu điểm của kiến trúc Microservice so với kiến trúc Monolithic là gì? *(tr. 240)*
- **Khả năng mở rộng độc lập:** Chỉ scale dịch vụ chịu tải cao thay vì scale cả hệ thống.
- **Triển khai nhanh và độc lập:** Sửa 1 service không cần build/deploy lại toàn bộ ứng dụng.
- **Cô lập lỗi (*Fault Isolation*):** Một service lỗi không làm sập cả hệ thống.
- **Linh hoạt công nghệ (*Polyglot*):** Mỗi service có thể chọn ngôn ngữ/DB phù hợp nhất.
- **Dễ bảo trì & tổ chức team nhỏ** theo từng domain.

### 38. Nhược điểm của kiến trúc Microservice là gì? *(tr. 240)*
- **Phức tạp về vận hành & hạ tầng:** Cần quản lý nhiều service, CI/CD, Service Discovery, API Gateway, Monitoring/Tracing phân tán.
- **Độ trễ mạng & lỗi truyền thông:** Giao tiếp qua mạng chậm và kém ổn định hơn gọi hàm nội bộ.
- **Khó đảm bảo toàn vẹn dữ liệu (Distributed Transactions):** Khó dùng ACID xuyên suốt nhiều DB (phải dùng SAGA / Eventual Consistency).
- **Khó kiểm thử tích hợp và debug.**

### 39. Các nguyên tắc thiết kế (Design Principles) của Microservice là gì? *(tr. 241)*
1. **Single Responsibility / High Cohesion:** Mỗi service làm tốt một nhiệm vụ nghiệp vụ.
2. **Loose Coupling:** Ít phụ thuộc lẫn nhau, giao tiếp qua hợp đồng API rõ ràng.
3. **Database per Service:** Mỗi service sở hữu dữ liệu riêng.
4. **Design for Failure:** Luôn có cơ chế chịu lỗi (Circuit Breaker, Retry, Timeout, Fallback).
5. **Decentralized Governance & Automation:** Tự động hóa build/test/deploy (CI/CD).

### 40. Phương pháp 12-Factor (12-Factor Methodology) để xây dựng Microservice là gì? *(tr. 242)*
Bộ 12 nguyên tắc xây dựng ứng dụng SaaS/Cloud-native dễ mở rộng và triển khai:
1. **Codebase** (1 codebase theo dõi bằng Git, nhiều môi trường deploy)
2. **Dependencies** (khai báo và cô lập phụ thuộc rõ ràng)
3. **Config** (lưu cấu hình ở biến môi trường, không hard-code)
4. **Backing services** (xem DB, queue như tài nguyên gắn ngoài)
5. **Build, release, run** (tách bạch 3 giai đoạn)
6. **Processes** (chạy như các tiến trình **stateless**)
7. **Port binding** (tự expose dịch vụ qua port)
8. **Concurrency** (mở rộng theo chiều ngang bằng nhân bản process)
9. **Disposability** (khởi động nhanh, tắt êm — *graceful shutdown*)
10. **Dev/Prod parity** (giữ môi trường dev và prod giống nhau nhất có thể)
11. **Logs** (xem log là luồng sự kiện stdout)
12. **Admin processes** (chạy tác vụ quản trị/migration như tiến trình 1 lần)

### 41. Tại sao Microservice được thiết kế không trạng thái (Stateless)? *(tr. 243)*
- **Dễ mở rộng ngang (*Horizontal Scaling*):** Bất kỳ instance nào cũng xử lý được mọi request mà không cần sticky session.
- **Chịu lỗi cao (*Fault Tolerance*):** Một instance chết thì Load Balancer chuyển sang instance khác ngay lập tức không mất trạng thái.
- **Đơn giản hóa cân bằng tải và triển khai** (dễ khởi động/tắt instance trên Docker/Kubernetes).

### 42. Làm thế nào để chia sẻ cơ sở dữ liệu giữa nhiều Microservice? *(tr. 245)*
- *(Lưu ý: Best practice là Database per Service, nhưng khi bắt buộc chia sẻ dữ liệu giữa nhiều service)*:
  1. **API Composition / Service-to-Service API:** Service A gọi API của Service B để lấy dữ liệu (khuyến nghị).
  2. **Shared Database (CSDL dùng chung):** Nhiều service kết nối cùng 1 DB (đơn giản ban đầu nhưng tạo *tight coupling*, khó scale).
  3. **Event-Driven Data Replication:** Service phát sự kiện qua Kafka/RabbitMQ để các service khác đồng bộ bản sao dữ liệu cục bộ (CQRS).

### 43. Làm thế nào để kết nối giữa các dịch vụ nội bộ (internal) và bên ngoài (external) trong Microservice? *(tr. 248)*
- **Giao tiếp ngoài (External → Internal):** Đi qua **API Gateway** (định tuyến, xác thực, rate limiting, SSL termination) và **Load Balancer**.
- **Giao tiếp nội bộ (Internal ↔ Internal):**
  - **Đồng bộ (*Synchronous*):** REST (`RestTemplate`, `WebClient`, `OpenFeign`), gRPC kết hợp **Service Discovery** (Eureka/Consul).
  - **Bất đồng bộ (*Asynchronous*):** Message Broker (**RabbitMQ**, **Apache Kafka**).

### 44. Mẫu thiết kế SAGA (SAGA Microservice Pattern) là gì? *(tr. 250)*
- **SAGA** là mẫu thiết kế quản lý **giao dịch phân tán (*distributed transactions*)** xuyên suốt nhiều microservices mà không dùng 2-Phase Commit.
- Một giao dịch lớn được chia thành chuỗi các **giao dịch cục bộ (*local transactions*)** ở từng service. Nếu một bước thất bại, SAGA sẽ thực thi các **giao dịch bù trừ (*compensating transactions*)** để hoàn tác các bước trước đó.
- **2 cách triển khai:**
  1. **Choreography (Vũ đạo):** Các service tự giao tiếp qua sự kiện (Event Broker), không có bộ điều phối trung tâm.
  2. **Orchestration (Nhạc trưởng):** Có một **Saga Orchestrator** trung tâm điều khiển thứ tự các bước và gọi bù trừ khi lỗi.

### 45. Giải thích khái niệm CQRS? *(tr. 251)*
- **CQRS (Command Query Responsibility Segregation):** Tách biệt hoàn toàn mô hình xử lý **Ghi dữ liệu (*Command*: Create, Update, Delete)** và mô hình **Đọc dữ liệu (*Query*: Read)**.
- **Lợi ích:** Tối ưu hóa riêng hiệu năng đọc và ghi (có thể dùng 2 DB riêng: DB chuẩn hóa cho ghi, DB tối ưu tìm kiếm như Elasticsearch/Read Replica cho đọc), mở rộng độc lập luồng đọc và ghi.

---

## Chương 10: REST (6 câu — tr. 266–270)

### 46. Các phương thức HTTP (HTTP Methods) trong REST là gì? *(tr. 266)*
1. **`GET`**: Lấy/đọc tài nguyên.
2. **`POST`**: Tạo mới tài nguyên.
3. **`PUT`**: Cập nhật **toàn bộ** tài nguyên (hoặc tạo mới nếu chưa có tại URI đó).
4. **`PATCH`**: Cập nhật **một phần** tài nguyên.
5. **`DELETE`**: Xóa tài nguyên.
*(Ngoài ra có `HEAD`, `OPTIONS`.)*

### 47. Các phương thức lũy đẳng (Idempotent Methods) trong REST là gì? *(tr. 267)*
- **Idempotent (Tính lũy đẳng):** Gọi một request giống hệt nhau **1 lần hay nhiều lần** đều tạo ra **cùng một trạng thái tài nguyên** trên server.
- **Các phương thức Idempotent:** `GET`, `PUT`, `DELETE`, `HEAD`, `OPTIONS`.
- **Không Idempotent:** `POST` (gọi nhiều lần tạo nhiều bản ghi), `PATCH` (tùy cách thiết kế, mặc định không đảm bảo idempotent).

### 48. Các tiêu chuẩn cần tuân theo khi xây dựng một REST service là gì? *(tr. 267)*
1. Dùng **danh từ số nhiều** cho URI (ví dụ `/api/v1/users`, không dùng động từ `/getUsers`).
2. Dùng đúng **HTTP Methods** (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`).
3. Trả về đúng **HTTP Status Codes** (`200 OK`, `201 Created`, `204 No Content`, `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `500 Internal Server Error`).
4. Thiết kế **Stateless** (không lưu session server).
5. Hỗ trợ **Versioning** (`/api/v1/...`), **Pagination/Filtering/Sorting**, định dạng JSON nhất quán và bảo mật HTTPS.

### 49. Sự khác nhau giữa hai phương thức `POST` và `PUT` là gì? *(tr. 268)*
| Tiêu chí | `POST` | `PUT` |
|---|---|---|
| **Mục đích** | Tạo mới tài nguyên. | Cập nhật toàn bộ (thay thế) tài nguyên đã biết URI. |
| **Idempotent** | **Không** (gọi N lần tạo N bản ghi). | **Có** (gọi N lần kết quả trạng thái vẫn như 1 lần). |
| **URI** | Gửi lên collection (`/users`), server tự sinh ID. | Gửi lên tài nguyên cụ thể (`/users/123`). |

### 50. Cách để bảo mật REST API? *(tr. 269)*
- Dùng **HTTPS (TLS)** mã hóa truyền tải.
- Xác thực stateless bằng **JWT** hoặc **OAuth 2.0 / API Key** (Spring Security).
- Phân quyền theo vai trò (**RBAC**).
- Kiểm tra dữ liệu đầu vào (**Input Validation**), cấu hình **CORS**, áp dụng **Rate Limiting**, không lộ stack trace lỗi.

### 51. Nên truyền tham số trong request qua URL hay qua JSON Object? *(tr. 270)*
Tùy mục đích sử dụng:
- **Qua URL (`@PathVariable` / `@RequestParam`):** Dùng cho `GET`/`DELETE`, xác định ID tài nguyên (`/users/5`), lọc, tìm kiếm, phân trang (`?page=1&size=10`). **Không** truyền dữ liệu nhạy cảm (mật khẩu, token) qua URL vì dễ lộ trong log/lịch sử trình duyệt.
- **Qua JSON Request Body (`@RequestBody`):** Dùng cho `POST`/`PUT`/`PATCH` khi truyền dữ liệu phức tạp, nhiều trường, dữ liệu lớn hoặc dữ liệu nhạy cảm.

---

## Chương 12: Hibernate – JPA (7 câu — tr. 295–302)

### 52. Giải thích kiến trúc Hibernate – JPA? *(tr. 295)*
- **JPA (Java/Jakarta Persistence API)** là bộ **đặc tả chuẩn (interface/specification)** cho ORM trong Java.
- **Hibernate** là một **ORM Framework** triển khai (*implementation*) đặc tả JPA.
- **Các thành phần kiến trúc cốt lõi:**
  - `EntityManagerFactory` (Hibernate: `SessionFactory`): Nặng, tạo 1 lần cho cả ứng dụng, quản lý cấu hình & connection pool.
  - `EntityManager` (Hibernate: `Session`): Nhẹ, làm việc trực tiếp với Entity (CRUD, persist, merge, remove, find, createQuery).
  - `PersistenceContext` (First-level cache): Quản lý trạng thái các Entity (`Transient`, `Managed`, `Detached`, `Removed`).
  - `EntityTransaction`: Quản lý giao dịch CSDL.

### 53. Annotation/cấu hình nào cần dùng để bật Native SQL trong JPA? *(tr. 296)*
- Trong JPA thuần: Dùng `entityManager.createNativeQuery("SELECT * FROM ...")`, kết hợp **`@SqlResultSetMapping`** hoặc **`@NamedNativeQuery`** để ánh xạ kết quả sang Entity/DTO.
- Trong Spring Data JPA: Dùng **`@Query(value = "SELECT * FROM users WHERE ...", nativeQuery = true)`**.

### 54. Giải thích Entity trong JPA và các annotation dùng để tạo lớp Entity? *(tr. 297)*
- **Entity** là một lớp Java (POJO) đại diện cho **một bảng trong CSDL quan hệ**, mỗi đối tượng Entity tương ứng với một dòng (row).
- **Các annotation chính:**
  - `@Entity`: Đánh dấu lớp là JPA Entity (bắt buộc có constructor không tham số).
  - `@Table(name = "...")`: Chỉ định tên bảng trong DB.
  - `@Id`: Đánh dấu khóa chính (*Primary Key*).
  - `@GeneratedValue(strategy = ...)`: Chiến lược tự sinh khóa chính (`IDENTITY`, `SEQUENCE`, `AUTO`, `TABLE`).
  - `@Column(name = "...", nullable = false, unique = true)`: Ánh xạ và ràng buộc cột.
  - `@Transient`: Đánh dấu thuộc tính **không lưu** xuống DB.

### 55. Làm thế nào để định nghĩa khóa chính kết hợp (Composite Key) trong lớp Entity? *(tr. 298)*
**Composite Key** (khóa chính kết hợp từ 2 cột trở lên) được định nghĩa bằng 2 cách:
1. **`@IdClass`:** Tạo lớp khóa phụ (implements `Serializable`, có `equals`/`hashCode`), gắn `@IdClass(MyKey.class)` lên Entity và gắn `@Id` lên từng thuộc tính khóa trong Entity.
2. **`@EmbeddedId`:** Tạo lớp khóa gắn `@Embeddable` (implements `Serializable`), sau đó nhúng nó làm 1 thuộc tính trong Entity với annotation `@EmbeddedId`.

### 56. Annotation JPA nào dùng cho thuộc tính phức hợp (Composite Attribute)? *(tr. 300)*
- Dùng **`@Embeddable`** trên lớp giá trị nhúng (ví dụ `Address` gồm `street`, `city`, `zipCode`) và **`@Embedded`** trên thuộc tính tương ứng trong lớp Entity (như `User`). Các cột của `Address` sẽ được gộp chung vào bảng của `User`.

### 57. Annotation nào dùng để xử lý liên kết (join) giữa nhiều bảng ở mức lớp Entity? *(tr. 301)*
- Các annotation ánh xạ quan hệ:
  - **`@OneToOne`** (1–1)
  - **`@OneToMany`** (1–nhiều)
  - **`@ManyToOne`** (nhiều–1)
  - **`@ManyToMany`** (nhiều–nhiều)
- Kết hợp với **`@JoinColumn`** (chỉ định cột khóa ngoại) hoặc **`@JoinTable`** (chỉ định bảng trung gian cho quan hệ nhiều–nhiều).

### 58. Cách xử lý các mối quan hệ (Relationships) trong Spring Data JPA? *(tr. 302)*
1. Khai báo quan hệ trên Entity bằng `@OneToOne`, `@OneToMany`, `@ManyToOne`, `@ManyToMany` kèm `@JoinColumn` / `@JoinTable` và `mappedBy` (cho quan hệ 2 chiều).
2. Cấu hình **`FetchType`** (`LAZY` ưu tiên cho `@OneToMany`/`@ManyToMany` để tránh tải dư dữ liệu, `EAGER` cho `@ManyToOne`/`@OneToOne`).
3. Cấu hình **`CascadeType`** (`ALL`, `PERSIST`, `MERGE`, `REMOVE`) để tự động lan truyền thao tác từ cha sang con.
4. Truy vấn tối ưu bằng `JOIN FETCH` hoặc `@EntityGraph` trong Spring Data JPA Repository để tránh lỗi **N+1 query**.

