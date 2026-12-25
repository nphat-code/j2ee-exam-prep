# Lời giải Đề thi Chuyên đề J2EE — HK1 2025–2026 (Bản ngắn gọn)

> Đề gốc: [de_thi.md](./de_thi.md) | Ảnh đề: [trang_1.jpg](./trang_1.jpg)

---

## Câu 1. (3,0 điểm) — Spring Framework 6.x & Spring Boot 3.x

### a. Dependency Injection (DI), các loại DI và lợi ích?
- **Khái niệm:** DI là design pattern hiện thực hóa **IoC** — thay vì đối tượng tự tạo phụ thuộc bằng `new`, **Spring IoC Container** sẽ tạo và tiêm (*inject*) phụ thuộc từ bên ngoài vào.
- **3 loại DI:**
  1. **Constructor Injection** *(khuyến nghị)*: Tiêm qua tham số constructor.
  2. **Setter Injection**: Tiêm qua hàm setter (`@Autowired`).
  3. **Field Injection**: Tiêm trực tiếp vào thuộc tính (`@Autowired`).
- **Lợi ích:** Giảm phụ thuộc chặt (*loose coupling*), dễ viết Unit Test (mock), dễ bảo trì/mở rộng và tái sử dụng code.

### b. Các mẫu thiết kế (Design Patterns) trong Spring Framework & ví dụ áp dụng?
1. **IoC / Dependency Injection:** Quản lý và tiêm phụ thuộc (`ApplicationContext`).
2. **Singleton:** Phạm vi mặc định của Spring Bean (1 instance duy nhất/Container).
3. **Factory:** `BeanFactory`, `ApplicationContext` tạo và quản lý Bean.
4. **Proxy:** Spring AOP, `@Transactional`, `@Lazy`.
5. **Front Controller:** `DispatcherServlet` trong Spring MVC tiếp nhận mọi HTTP request.
6. **Template Method:** `JdbcTemplate`, `RestTemplate` (đóng khung quy trình lặp lại).
7. **Observer:** `ApplicationEvent` và `ApplicationListener`.
8. **Command & Façade:** Đóng gói tác vụ và đơn giản hóa giao diện hệ thống phức tạp (ví dụ `JdbcTemplate` che giấu JDBC).

### c. Embedded Server? Mặc định trong Spring Boot? Spring Boot Actuator là gì?
- **Embedded Server:** Web Server / Servlet Container được nhúng thẳng vào ứng dụng (`.jar`), không cần cài server rời để deploy `.war`.
- **Mặc định trong Spring Boot:** **Apache Tomcat** *(có thể đổi sang Jetty hoặc Undertow)*.
- **Spring Boot Actuator:** Là module hỗ trợ **giám sát và quản trị ứng dụng ở môi trường production** thông qua các HTTP endpoint sẵn có như `/actuator/health` (kiểm tra sức khỏe), `/actuator/metrics` (thông số hiệu năng), `/actuator/info` (thông tin ứng dụng), `/actuator/env`.

---

## Câu 2. (2,0 điểm) — Spring Web & Spring REST

### a. Khác nhau giữa `@Controller` và `@RestController`?
| Tiêu chí | `@Controller` | `@RestController` |
|---|---|---|
| **Mục đích** | Spring MVC (trả về trang web HTML). | REST API (trả về dữ liệu JSON/XML). |
| **Bản chất** | Chuyên biệt từ `@Component`. | **`@Controller` + `@ResponseBody`**. |
| **Giá trị trả về** | Tên View (JSP/Thymeleaf) qua `ViewResolver`. | Ghi thẳng dữ liệu vào HTTP Response Body. |

### b. Những tiêu chuẩn nên tuân thủ khi xây dựng một REST Service?
1. Dùng **danh từ số nhiều** cho URI (ví dụ `/api/v1/users`, không dùng động từ `/getUsers`).
2. Dùng đúng **HTTP Methods** (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`).
3. Trả về đúng **HTTP Status Codes** (`200 OK`, `201 Created`, `400 Bad Request`, `401/403`, `404 Not Found`, `500`).
4. Thiết kế **Stateless** (không lưu session trên server).
5. Hỗ trợ **Versioning** (`/api/v1/...`), **Pagination/Filtering/Sorting**, định dạng JSON nhất quán và bảo mật bằng **HTTPS**.

---

## Câu 3. (3,0 điểm) — JPA & Spring Data JPA

### a. Điểm mạnh của JPA? 2 ORM Framework? JPQL & chức năng?
- **Điểm mạnh của JPA:** Đặc tả chuẩn (độc lập nhà cung cấp ORM/DBMS), giảm code JDBC lặp lại, hỗ trợ quan hệ hướng đối tượng (`@OneToMany`, `@ManyToOne`...), caching và transaction.
- **2 ORM Framework:** **Hibernate**, **EclipseLink** *(hoặc OpenJPA)*.
- **JPQL (Java Persistence Query Language):** Ngôn ngữ truy vấn hướng đối tượng, truy vấn dựa trên **tên lớp Entity và thuộc tính Java** thay vì tên bảng/cột SQL.
- **Chức năng trong JPQL:** `SELECT`, `UPDATE`, `DELETE`; `WHERE`, `ORDER BY`, `DISTINCT`; `JOIN` / `JOIN FETCH`; `GROUP BY`, `HAVING`, hàm tổng hợp (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`); tham số hóa (`:name`, `?1`).

### b. Các loại Collection trong JPA? Criteria API là gì?
- **4 loại Collection trong JPA:**
  1. `Collection<T>`: Tập hợp chung, không thứ tự, cho phép trùng.
  2. `List<T>`: Có thứ tự, cho phép trùng (`@OrderBy`, `@OrderColumn`).
  3. `Set<T>`: Không cho phép phần tử trùng lặp.
  4. `Map<K, V>`: Lưu theo cặp key–value (`@MapKey`).
- **Criteria API là gì?**
  - Là API của JPA cho phép xây dựng **câu truy vấn động (*dynamic query*) hoàn toàn bằng code Java** thay vì viết chuỗi JPQL/SQL.
  - **Ưu điểm:** Kiểm tra lỗi kiểu dữ liệu ngay lúc biên dịch (**type-safe**), dễ xây dựng điều kiện lọc phức tạp tùy biến (tìm kiếm nhiều tiêu chí).

### c. Spring Data là gì? Spring Data JPA là gì?
- **Spring Data:** Dự án tổng (*umbrella project*) cung cấp mô hình lập trình thống nhất để truy cập nhiều loại CSDL (SQL, MongoDB, Redis...).
- **Spring Data JPA:** Module của Spring Data cho CSDL quan hệ dựa trên JPA — tự động sinh implementation cho Repository (`CrudRepository`, `PagingAndSortingRepository`, `JpaRepository`), hỗ trợ **Derived Query Methods** (`findBy...`), phân trang (`Pageable`), sắp xếp (`Sort`).

---

## Câu 4. (2,0 điểm) — Phần Seminar

### a. Spring AI là gì? Các chức năng chính?
- **Khái niệm:** Dự án trong hệ sinh thái Spring giúp lập trình viên Java/Spring Boot **tích hợp các mô hình AI tạo sinh (LLM)** như OpenAI, Gemini, Claude, Ollama vào ứng dụng một cách thống nhất theo phong cách Spring (DI, Auto-Configuration).
- **Các chức năng chính:**
  1. **Portable API (`ChatClient` / `ChatModel`):** Gọi nhiều nhà cung cấp AI qua 1 giao diện chung, dễ chuyển đổi model.
  2. **Prompt Engineering (`Prompt Template`):** Quản lý và truyền tham số động vào câu lệnh prompt.
  3. **Structured Output:** Tự động chuyển đổi câu trả lời của AI sang đối tượng Java (POJO).
  4. **Embedding & VectorStore (RAG):** Hỗ trợ truy xuất dữ liệu nội bộ kết hợp AI (*Retrieval-Augmented Generation*).
  5. **Tool / Function Calling:** Cho phép AI gọi các hàm nghiệp vụ trong ứng dụng Spring.

### b. Spring Cloud Gateway là gì? Các chức năng chính?
- **Khái niệm:** Là một **API Gateway** thuộc hệ sinh thái **Spring Cloud** (xây dựng trên nền tảng non-blocking/reactive **Spring WebFlux**), đóng vai trò **cổng vào duy nhất (Single Entry Point)** cho toàn bộ hệ thống Microservices.
- **Các chức năng chính:**
  1. **Định tuyến (Routing):** Chuyển tiếp request từ client đến đúng Microservice tương ứng dựa trên **Predicates** (URL path, header, method...).
  2. **Bộ lọc (Filters):** Chỉnh sửa request/response trước và sau khi chuyển tiếp (thêm header, ghi log, rewrite URL).
  3. **Bảo mật & Xác thực tập trung:** Kiểm tra JWT / OAuth2 ngay tại cổng vào trước khi cho vào service nội bộ.
  4. **Cân bằng tải (Load Balancing) & Service Discovery:** Kết hợp với Eureka để phân phối tải giữa nhiều instance của service.
  5. **Chịu lỗi & Giới hạn lưu lượng:** Hỗ trợ **Rate Limiting** (chống quá tải/DDoS) và **Circuit Breaker** (ngắt mạch khi service con lỗi).

