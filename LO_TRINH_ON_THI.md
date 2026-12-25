# Lộ trình Ôn thi Trọng tâm 10 điểm — Chuyên đề J2EE (841468)

## 1. Cấu trúc đề thi chính thức (theo định hướng giảng viên)

- **Hình thức:** Tự luận **KHÔNG sử dụng tài liệu** (75 phút).
- **Phân bổ điểm số trọng tâm:**
  1. **~7,0 điểm — 58 câu hỏi tô vàng trong PDF** (5 chương: **Ch6 Spring Framework**, **Ch7 Spring Boot**, **Ch8 Microservice**, **Ch10 REST**, **Ch12 Hibernate-JPA**).
     👉 Tài liệu học: **[ON_TAP_7D_PDF_TO_VANG.md](./ON_TAP_7D_PDF_TO_VANG.md)**
  2. **~3,0 điểm — 6 chủ đề Seminar** (**Spring AI, Spring RabbitMQ, Spring Kafka, Spring GraphQL, Spring Jasper Report, Spring Microservice**), tập trung đúng 4 câu hỏi: *Nó là gì? Điểm mạnh/yếu? Khi nào dùng? So sánh giữa các công nghệ* (không cần chi tiết code).
     👉 Tài liệu học: **[ON_TAP_3D_SEMINAR.md](./ON_TAP_3D_SEMINAR.md)**

---

## 2. Lộ trình ôn thi tập trung (5 ngày — có bản nén 2 ngày)

> **Nguyên tắc học để thi đóng tài liệu:** Đọc hiểu → Gấp file lại → Tự nhẩm/viết ra giấy các từ khóa chính (**Active Recall**). Đừng học vẹt từng chữ, hãy nhớ **3–5 gạch đầu dòng cốt lõi** cho mỗi câu.

### ✅ Ngày 1: Ch6 Spring Framework (19 câu tô vàng — tr. 173–196) *(Đã hoàn thành)*
- **Trọng tâm ăn điểm chắc:**
  - IoC & DI (định nghĩa, 3 loại DI, ưu tiên Constructor Injection, lợi ích).
  - `BeanFactory` vs `ApplicationContext` vs `BeanContext`.
  - Spring Bean Lifecycle (3 giai đoạn chính) & Bean Scopes (`singleton`, `prototype`, `request`...).
  - `singleton` có xử lý song song & thread-safe không? Cách xử lý `cyclic dependency`.
  - Spring MVC Flow (6 bước qua `DispatcherServlet`), `Filter`, Exception Handling, Design Patterns trong Spring, Spring vs Spring Boot.
- **Tự kiểm:** Trả lời lại Câu 1 đề [HK1 2024–2025](./DeThi/HK1_2024-2025/de_thi.md) không nhìn tài liệu.

### ✅ Ngày 2: Ch7 Spring Boot (16 câu tô vàng) + Câu 2 đề HK1 2024–2025 *(Đã hoàn thành)*
- **Trọng tâm Ch7 trong [ON_TAP_7D_PDF_TO_VANG.md](./ON_TAP_7D_PDF_TO_VANG.md) (câu 20–35):**
  - `@SpringBootApplication` (3 annotation thành phần), `@ComponentScan`, phân biệt `@Component / @Service / @Repository / @Controller`, `@Controller` vs `@RestController`, `@ResponseBody`.
  - Auto-configuration & cách `exclude` cấu hình.
  - Spring Boot Profile & cấu hình Dev/QA/PROD.
  - Làm `POST` idempotent (dùng Idempotency Key).
  - **AOP** (Aspect, Join Point, Pointcut `execution(...)`, Advice `@Before/@After/@Around`).
  - **Transaction** (`@Transactional`, ACID, rollback).
  - **Security & JWT** (cấu trúc `Header.Payload.Signature`, Filter đọc `Authorization: Bearer`) và Custom Exception Handler (`@RestControllerAdvice`).
- **Đọc thêm Câu 2 trong [loi_giai.md (HK1 2024–2025)](./DeThi/HK1_2024-2025/loi_giai.md) (~5 phút):**
  - Spring Boot là gì & mục tiêu chính, các chức năng quan trọng, **Embedded Server** (mặc định **Apache Tomcat**), **Starter Project** (thuộc 3 starter phổ biến).
- **Tự kiểm:** Gộp kiểm tra Ch7 PDF + Câu 2 đề HK1 2024–2025.

### ⬜ Ngày 3: Ch10 REST (6 câu) + Ch12 Hibernate-JPA (7 câu) + Câu 3 & 4 đề HK1 2024–2025
- **Ch10 REST (câu 46–51):**
  - HTTP methods (`GET, POST, PUT, PATCH, DELETE`), **Idempotent methods**, **POST vs PUT**, chuẩn thiết kế REST, bảo mật REST API, truyền tham số qua URL (`@PathVariable`/`@RequestParam`) vs JSON Body (`@RequestBody`).
- **Ch12 Hibernate-JPA (câu 52–58):**
  - Kiến trúc Hibernate–JPA (`EntityManagerFactory`, `EntityManager`, `PersistenceContext`).
  - Native SQL (`@SqlResultSetMapping`, `@Query(..., nativeQuery = true)`).
  - Entity & annotations (`@Entity`, `@Table`, `@Id`, `@GeneratedValue`, `@Column`, `@Transient`).
  - Composite Key (`@IdClass` vs `@EmbeddedId`) & Composite Attribute (`@Embeddable` + `@Embedded`).
  - Relationships (`@OneToOne`, `@OneToMany`, `@ManyToOne`, `@ManyToMany`, `@JoinColumn`, `@JoinTable`, `FetchType`, `CascadeType`, tránh N+1).
- **Đọc thêm Câu 3 & 4 trong [loi_giai.md (HK1 2024–2025)](./DeThi/HK1_2024-2025/loi_giai.md) (~10 phút):**
  - Điểm mạnh JPA, 2 ORM Framework (Hibernate, EclipseLink), **JPQL** & chức năng, **4 loại Collection trong JPA** (`Collection`, `List`, `Set`, `Map`), **Spring Data vs Spring Data JPA**.
  - Phân biệt `@PathVariable`, `@ModelAttribute`, `@SessionAttribute`; **HATEOAS** & 3 bước cài đặt trong Spring.
- **Tự kiểm:** Gộp kiểm tra Ch10, Ch12 PDF + Câu 3 & 4 đề HK1 2024–2025.

### ⬜ Ngày 4: Ch8 Microservice (10 câu tô vàng) + Toàn bộ 6 chủ đề Seminar (~3 điểm)
- **Ch8 Microservice:**
  - Khái niệm, ưu/nhược điểm so với Monolith, nguyên tắc thiết kế, **12-Factor App**, vì sao Microservice **stateless**, chia sẻ DB giữa các service, kết nối Internal/External (API Gateway, Discovery, REST/gRPC/Broker), **SAGA pattern** (Choreography vs Orchestration), **CQRS**.
- **6 chủ đề Seminar** trong [ON_TAP_3D_SEMINAR.md](./ON_TAP_3D_SEMINAR.md):
  - Học thuộc khung 4 ý cho từng công nghệ: **Spring AI**, **Spring RabbitMQ**, **Spring Kafka**, **Spring GraphQL**, **Spring Jasper Report**, **Spring Microservice**.
  - **Học kỹ 5 bảng so sánh:**
    1. **RabbitMQ vs Kafka** *(xác suất ra thi rất cao)*
    2. **GraphQL vs REST** *(xác suất ra thi rất cao)*
    3. **Microservice vs Monolith**
    4. **JasperReports vs Apache POI / iText**
    5. **Spring AI vs gọi trực tiếp REST API LLM**

### ⬜ Ngày 5: Tổng ôn & Bấm giờ thi thử (75 phút)
- Mở [de_thi.md (HK1 2024–2025)](./DeThi/HK1_2024-2025/de_thi.md) tự làm bấm giờ 75 phút đóng tài liệu, sau đó tự chấm với [loi_giai.md](./DeThi/HK1_2024-2025/loi_giai.md).
- Rà soát nhanh 1 lượt danh sách 58 câu hỏi trong [ON_TAP_7D_PDF_TO_VANG.md](./ON_TAP_7D_PDF_TO_VANG.md) và 5 bảng so sánh trong [ON_TAP_3D_SEMINAR.md](./ON_TAP_3D_SEMINAR.md) — câu nào đọc tiêu đề chưa bật ra được ít nhất 3 ý chính thì đánh dấu đọc lại ngay.

---

### Bản lộ trình nén cấp tốc (nếu chỉ còn 2 ngày)
- **Ngày 1 (Phần 7 điểm):** Sáng học **Ch6 + Ch7** (35 câu); Chiều/Tối học **Ch8 + Ch10 + Ch12** (23 câu).
- **Ngày 2 (Phần 3 điểm + Tổng ôn):** Sáng học kỹ **6 chủ đề Seminar + 5 bảng so sánh**; Chiều bấm giờ giải lại đề **HK1 2024–2025** và rà lại các câu hay quên (Bean Lifecycle, 12-Factor, SAGA/CQRS, Composite Key, RabbitMQ vs Kafka, GraphQL vs REST).

---

## 3. Mẹo viết bài tự luận ăn trọn điểm (75 phút)

1. **Chia thời gian:** ~7 phút / 1 điểm. Dành ~50 phút cho phần Spring/Microservice/REST/JPA (7đ), ~20 phút cho phần Seminar (3đ), 5 phút cuối soát bài.
2. **Trình bày dạng cấu trúc:** *Định nghĩa ngắn (1–2 câu) → Gạch đầu dòng các ý chính / Bảng so sánh → Ghi kèm tên Annotation / Từ khóa tiếng Anh* (ví dụ `@RestControllerAdvice`, `@EmbeddedId`, `Idempotency-Key`, `Exchange/Queue`, `Topic/Partition/Offset`, `Over-fetching`).
3. **Phần Seminar (3đ):** Thầy đã dặn **không cần chi tiết đến code**, nên hãy tập trung viết thật rõ và đủ 4 vế: *Khái niệm — Ưu/Nhược — Khi nào dùng — So sánh (kẻ bảng càng tốt)*.
