# Lời giải Đề thi Chuyên đề J2EE — HK1 2024–2025 (Bản ngắn gọn)

> Đề gốc: [de_thi.md](./de_thi.md) | Ảnh đề: [trang_1.jpg](./trang_1.jpg)

---

## Câu 1. (3,0 điểm) — Spring Framework 6.x

### a. Dependency Injection (DI) là gì? Các loại DI? Lợi ích?
- **Khái niệm:** DI là design pattern hiện thực hóa **IoC** — thay vì đối tượng tự tạo phụ thuộc bằng `new`, **Spring IoC Container** sẽ tạo và tiêm (*inject*) phụ thuộc từ bên ngoài vào.
- **3 loại DI:**
  1. **Constructor Injection** *(khuyến nghị)*: Tiêm qua tham số constructor.
  2. **Setter Injection**: Tiêm qua hàm setter (`@Autowired`).
  3. **Field Injection**: Tiêm trực tiếp vào thuộc tính (`@Autowired`).
- **Lợi ích:** Giảm phụ thuộc chặt (*loose coupling*), dễ viết Unit Test (mock), dễ bảo trì/mở rộng và tái sử dụng code.

### b. Vòng đời Bean (Bean Lifecycle)? Phạm vi Bean (Bean Scope) & các phạm vi hỗ trợ?
- **Spring Bean Lifecycle:** Chuỗi giai đoạn từ lúc Bean được tạo đến khi bị hủy (gồm **3 giai đoạn chính**):
  1. **Instantiation (Khởi tạo):** Container tạo instance của Bean.
  2. **Configuration / Initialization (Cấu hình & Khởi tạo):**
     - Tiêm phụ thuộc (Populate Properties / DI).
     - Gọi các `Aware` interfaces (`BeanNameAware`, `ApplicationContextAware`).
     - `BeanPostProcessor` xử lý trước khởi tạo.
     - Gọi `@PostConstruct` / `init-method`.
     - `BeanPostProcessor` xử lý sau khởi tạo → **Bean sẵn sàng sử dụng (Ready)**.
  3. **Destruction (Hủy):** Khi đóng Container, gọi `@PreDestroy` / `destroy-method`.
- **Bean Scope:** Quy định vòng đời và số lượng instance của một Bean trong Container (dùng `@Scope`).
- **6 phạm vi Spring hỗ trợ:**
  1. `singleton` *(mặc định)*: 1 instance duy nhất cho mỗi IoC Container.
  2. `prototype`: Tạo 1 instance mới mỗi lần yêu cầu.
  3. `request` *(Web)*: 1 instance cho mỗi HTTP request.
  4. `session` *(Web)*: 1 instance cho mỗi HTTP session.
  5. `application` *(Web)*: 1 instance cho toàn bộ `ServletContext`.
  6. `websocket` *(Web)*: 1 instance cho mỗi phiên WebSocket.

### c. Cách xử lý ngoại lệ trong Spring Framework?
1. **`@ExceptionHandler`:** Bắt ngoại lệ cục bộ trong 1 Controller.
2. **`@ControllerAdvice` / `@RestControllerAdvice`:** Kết hợp `@ExceptionHandler` để bắt ngoại lệ **toàn cục** cho cả ứng dụng.
3. **`@ResponseStatus` / `ResponseStatusException`:** Gắn trực tiếp HTTP status code cho ngoại lệ.

---

## Câu 2. (2,0 điểm) — Spring Boot 3.x

### a. Spring Boot là gì? Mục tiêu chính?
- **Khái niệm:** Framework xây dựng trên Spring giúp tạo nhanh ứng dụng độc lập (*stand-alone*), sẵn sàng chạy *production* với cấu hình tối thiểu.
- **Mục tiêu chính:** Giảm cấu hình XML & *boilerplate code* (*Convention over Configuration*), rút ngắn thời gian phát triển, đóng gói gọn nhẹ (`.jar` kèm server nhúng), hỗ trợ sẵn giám sát vận hành.

### b. Những chức năng quan trọng của Spring Boot?
1. **Auto-Configuration** (`@EnableAutoConfiguration`): Tự động cấu hình Bean theo classpath.
2. **Starter Dependencies**: Gói thư viện sẵn theo chức năng, tránh xung đột phiên bản.
3. **Embedded Servers**: Tích hợp sẵn server, chạy trực tiếp bằng `java -jar`.
4. **Spring Boot Actuator**: Giám sát ứng dụng (`/actuator/health`, `/metrics`, `/info`).
5. **Externalized Configuration & Profiles**: Cấu hình linh hoạt theo môi trường (`dev`, `qa`, `prod`).
6. **Spring Boot DevTools**: Hỗ trợ hot reload khi phát triển.

### c. Embedded Server là gì? Mặc định trong Spring Boot là gì?
- **Embedded Server:** Web Server / Servlet Container được nhúng thẳng vào ứng dụng (`.jar`), không cần cài server rời để deploy `.war`.
- **Mặc định:** **Apache Tomcat** *(có thể đổi sang Jetty hoặc Undertow)*.

### d. Starter Project là gì? Liệt kê 3 Starter Project?
- **Starter Project:** Gói dependency đóng gói sẵn toàn bộ thư viện tương thích cho một chức năng, chỉ cần khai báo 1 dependency duy nhất.
- **3 Starter phổ biến:**
  1. `spring-boot-starter-web` (Web MVC, REST API, Tomcat, Jackson).
  2. `spring-boot-starter-data-jpa` (Spring Data JPA + Hibernate).
  3. `spring-boot-starter-security` (Xác thực & phân quyền với Spring Security).

---

## Câu 3. (3,0 điểm) — JPA & Spring Data JPA

### a. Điểm mạnh của JPA? 2 ORM Framework? JPQL là gì & các chức năng?
- **Điểm mạnh của JPA:** Đặc tả chuẩn (độc lập nhà cung cấp ORM/DBMS), giảm code JDBC lặp lại, hỗ trợ quan hệ hướng đối tượng (`@OneToMany`, `@ManyToOne`...), caching và transaction.
- **2 ORM Framework:** **Hibernate**, **EclipseLink** *(hoặc OpenJPA)*.
- **JPQL (Java Persistence Query Language):** Ngôn ngữ truy vấn hướng đối tượng, truy vấn dựa trên **tên lớp Entity và thuộc tính Java** thay vì tên bảng/cột SQL.
- **Chức năng trong JPQL:** `SELECT`, `UPDATE`, `DELETE`; `WHERE`, `ORDER BY`, `DISTINCT`; `JOIN` / `JOIN FETCH`; `GROUP BY`, `HAVING`, hàm tổng hợp (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`); tham số hóa (`:name`, `?1`); hàm xử lý chuỗi/ngày giờ.

### b. Các loại Collection trong JPA? Native Query là gì & khi nào dùng?
- **4 loại Collection trong JPA:**
  1. `Collection<T>`: Tập hợp chung, không thứ tự, cho phép trùng.
  2. `List<T>`: Có thứ tự, cho phép trùng (`@OrderBy`, `@OrderColumn`).
  3. `Set<T>`: Không cho phép phần tử trùng lặp.
  4. `Map<K, V>`: Lưu theo cặp key–value (`@MapKey`).
- **Native Query:** Câu lệnh **SQL thuần** của hệ quản trị CSDL cụ thể (`createNativeQuery(...)` hoặc `@Query(value = "...", nativeQuery = true)`).
- **Khi nào dùng:** Truy vấn phức tạp JPQL không hỗ trợ (CTE, Window Functions, đệ quy), cần dùng hàm/tính năng đặc thù của DBMS, gọi Stored Procedure, hoặc tối ưu hiệu năng truy vấn nặng.

### c. Spring Data là gì? Spring Data JPA là gì?
- **Spring Data:** Dự án tổng (*umbrella project*) cung cấp mô hình lập trình thống nhất để truy cập nhiều loại CSDL (SQL, MongoDB, Redis...).
- **Spring Data JPA:** Module của Spring Data cho CSDL quan hệ dựa trên JPA — tự động sinh implementation cho Repository (`CrudRepository`, `PagingAndSortingRepository`, `JpaRepository`), hỗ trợ **Derived Query Methods** (`findBy...`), phân trang (`Pageable`), sắp xếp (`Sort`).

---

## Câu 4. (2,0 điểm) — Spring Web và Spring REST

### a. Khác nhau giữa `@Controller` và `@RestController`?
| Tiêu chí | `@Controller` | `@RestController` |
|---|---|---|
| **Mục đích** | Spring MVC (trả về trang web HTML). | REST API (trả về dữ liệu JSON/XML). |
| **Bản chất** | Chuyên biệt từ `@Component`. | **`@Controller` + `@ResponseBody`**. |
| **Giá trị trả về** | Tên View (JSP/Thymeleaf) qua `ViewResolver`. | Ghi thẳng dữ liệu vào HTTP Response Body. |

### b. Path Variable, Model Attribute và Session Attribute?
- **Path Variable (`@PathVariable`):** Lấy giá trị động ngay trên đường dẫn URL (ví dụ `/users/{id}`).
- **Model Attribute (`@ModelAttribute`):** Gắn/lấy dữ liệu giữa form request và đối tượng Model truyền cho View (hoặc nạp dữ liệu chung vào Model).
- **Session Attribute (`@SessionAttributes` / `@SessionAttribute`):** Lưu trữ và truy xuất dữ liệu trong **HTTP Session** xuyên suốt nhiều request (ví dụ: giỏ hàng, thông tin đăng nhập).

### c. Cách bảo mật REST API?
1. Dùng **HTTPS (TLS/SSL)** mã hóa đường truyền.
2. Xác thực stateless bằng **Spring Security + JWT** hoặc **OAuth 2.0 / API Key**.
3. Phân quyền theo vai trò (**RBAC**: `@PreAuthorize`, `hasRole`).
4. Validate dữ liệu đầu vào (`@Valid`), chống SQL Injection/XSS.
5. Cấu hình **CORS** chặt chẽ, áp dụng **Rate Limiting**, không lộ stack trace lỗi nội bộ.

### d. HATEOAS là gì? Cách cài đặt trong Spring?
- **HATEOAS** (*Hypermedia As The Engine Of Application State*): Nguyên tắc REST trong đó response trả về kèm theo các **siêu liên kết (`_links`)** chỉ dẫn hành động tiếp theo (`self`, `update`, `delete`...) để client tự điều hướng mà không cần hard-code URL.
- **Cách cài đặt trong Spring (3 bước):**
  1. Thêm dependency `spring-boot-starter-hateoas`.
  2. Bọc dữ liệu trả về bằng `EntityModel<T>` / `CollectionModel<T>` (hoặc kế thừa `RepresentationModel`).
  3. Dùng `WebMvcLinkBuilder.linkTo(methodOn(Controller.class).method(...)).withSelfRel()` để gắn link vào response.
