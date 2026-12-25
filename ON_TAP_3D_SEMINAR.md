# Tổng hợp 6 Chủ đề Seminar — Trọng tâm ~3 điểm (Bản rút gọn)

> **Khung trả lời chuẩn cho mỗi công nghệ (không cần chi tiết code):**
> **1. Nó là gì?** → **2. Điểm mạnh / Điểm yếu** → **3. Khi nào sử dụng?** → **4. So sánh giữa các công nghệ.**

---

## 1. Spring AI
- **Nó là gì?** Module của Spring giúp tích hợp các mô hình **AI tạo sinh (LLM)** như OpenAI, Gemini, Claude, Ollama vào ứng dụng Spring Boot theo phong cách Spring (DI, Auto-Configuration). Hỗ trợ `ChatClient`, `Prompt Template`, `Structured Output`, **RAG** (Vector DB) và `Tool Calling`.
- **Điểm mạnh:**
  - **Portable API:** Viết 1 lần, dễ đổi nhà cung cấp AI (OpenAI ↔ Gemini ↔ Ollama) mà không sửa logic.
  - Tích hợp mượt với Spring Boot (Starter, `application.properties`).
  - Hỗ trợ sẵn **RAG**, Vector DB và chuyển kết quả AI sang đối tượng Java (*Structured Output*).
- **Điểm yếu:**
  - Còn mới, cộng đồng/tài liệu chưa lớn bằng Python (LangChain).
  - Phụ thuộc API bên thứ 3 (tốn chi phí token, độ trễ mạng, rủi ro bảo mật dữ liệu).
  - Chỉ dùng để **tích hợp/gọi** model có sẵn, không dùng để huấn luyện (*train*) AI.
- **Khi nào dùng?** Hệ thống backend viết bằng Java/Spring Boot cần tích hợp nhanh Chatbot, hỏi đáp tài liệu nội bộ (**RAG**), tóm tắt/sinh nội dung hoặc AI Agent.

---

## 2. Spring RabbitMQ (Rabbit Message Queue)
- **Nó là gì?** Module của Spring tích hợp **RabbitMQ** — một **Message Broker** theo chuẩn **AMQP** giúp trao đổi tin nhắn bất đồng bộ theo mô hình **Producer → Exchange → Queue → Consumer**.
- **Điểm mạnh:**
  - **Định tuyến (Routing) rất linh hoạt** nhờ các kiểu Exchange (`Direct`, `Topic`, `Fanout`, `Headers`).
  - **Độ tin cậy cao:** Hỗ trợ xác nhận (`ACK/NACK`), **Dead Letter Queue (DLQ)**, Retry và hàng đợi ưu tiên (*Priority Queue*).
  - Độ trễ thấp, dễ cài đặt, có Web UI quản trị trực quan.
- **Điểm yếu:**
  - **Thông lượng (throughput) thấp hơn Kafka** khi xử lý dữ liệu siêu lớn.
  - Tin nhắn bị **xóa sau khi Consumer `ACK`** → không đọc lại (*replay*) lịch sử được.
  - Mở rộng ngang kém hơn Kafka.
- **Khi nào dùng?** Xử lý tác vụ nền bất đồng bộ cần định tuyến phức tạp và độ tin cậy từng tin nhắn (gửi email/SMS, xử lý đơn hàng, thanh toán, thông báo).

---

## 3. Spring Kafka
- **Nó là gì?** Module của Spring tích hợp **Apache Kafka** — nền tảng **phát trực tuyến sự kiện phân tán (*Event Streaming Platform*)** hiệu năng cao, hoạt động theo mô hình **Producer → Topic (Partition) → Consumer Group (Offset)**.
- **Điểm mạnh:**
  - **Thông lượng cực cao & mở rộng ngang mạnh** (xử lý hàng trăm nghìn – hàng triệu sự kiện/giây nhờ chia Partition).
  - **Lưu trữ bền vững & đọc lại được (*Replay*):** Giữ dữ liệu theo thời gian cấu hình, nhiều Consumer Group đọc độc lập hoặc tua lại `offset`.
  - **Chịu lỗi cao** nhờ nhân bản (*Replication*) qua nhiều Broker.
- **Điểm yếu:**
  - **Cài đặt & vận hành phức tạp**, tốn tài nguyên (RAM/Disk), dư thừa cho hệ thống nhỏ.
  - **Không hỗ trợ định tuyến phức tạp** hay Priority Queue sẵn như RabbitMQ.
- **Khi nào dùng?** Hệ thống **Event-Driven Microservices** quy mô lớn, thu thập log, phân tích dữ liệu thời gian thực (IoT, hành vi người dùng), hoặc cần lưu trữ & **replay** lại lịch sử sự kiện.

---

## 4. Spring GraphQL
- **Nó là gì?** Framework của Spring xây dựng API theo chuẩn **GraphQL** — dùng **1 endpoint duy nhất** (`/graphql`) với **Schema định kiểu chặt** (`Query` đọc, `Mutation` ghi, `Subscription` real-time), cho phép **Client tự chọn chính xác các trường dữ liệu cần lấy**.
- **Điểm mạnh:**
  - **Tránh Over-fetching & Under-fetching:** Lấy đúng dữ liệu cần trong 1 request duy nhất.
  - Giảm số lượng lời gọi mạng (rất tốt cho Mobile/SPA).
  - Schema rõ ràng, Frontend & Backend dễ làm việc song song.
- **Điểm yếu:**
  - **Khó tận dụng HTTP Caching** (vì chủ yếu gửi bằng `POST` tới 1 URL).
  - Dễ gặp lỗi hiệu năng nếu Client gửi truy vấn lồng quá sâu hoặc lỗi **N+1 query**.
  - Phức tạp hơn REST khi upload file và khó học hơn.
- **Khi nào dùng?** Dữ liệu quan hệ phức tạp nhiều tầng, có nhiều loại Client (Web/Mobile) cần cấu trúc dữ liệu khác nhau, hoặc làm lớp **BFF** tổng hợp dữ liệu từ nhiều Microservices.

---

## 5. Spring Jasper Report (JasperReports)
- **Nó là gì?** Thư viện Java mã nguồn mở tích hợp với Spring Boot để thiết kế mẫu (file `.jrxml` bằng **Jaspersoft Studio**) và xuất báo cáo động ra nhiều định dạng (**PDF, Excel, Word, HTML, CSV**).
- **Điểm mạnh:**
  - **Thiết kế trực quan kéo–thả**, tách biệt giao diện báo cáo khỏi code Java.
  - Hỗ trợ layout phức tạp (biểu đồ, nhóm dữ liệu, sub-report, QR/barcode).
  - **Từ 1 mẫu xuất được nhiều định dạng** (PDF, Excel, Word, HTML, CSV).
- **Điểm yếu:**
  - **Tốn RAM/CPU** khi xuất dữ liệu rất lớn (hàng trăm nghìn dòng).
  - Phải học dùng Jaspersoft Studio, dễ lỗi font tiếng Việt (UTF-8) nếu cấu hình thiếu.
  - Nặng nề nếu chỉ xuất bảng Excel/CSV đơn giản.
- **Khi nào dùng?** Cần xuất hóa đơn, phiếu lương, chứng từ, bảng điểm, báo cáo thống kê/tài chính có bố cục đẹp và biểu đồ (đặc biệt là PDF).

---

## 6. Spring Microservice (Spring Boot + Spring Cloud)
- **Nó là gì?** Xây dựng kiến trúc Microservices bằng **Spring Boot** (tạo từng dịch vụ độc lập) kết hợp **Spring Cloud** (cung cấp **API Gateway**, **Eureka Service Discovery**, **Config Server**, **OpenFeign**, **Circuit Breaker**).
- **Điểm mạnh:**
  - **Scale độc lập** từng service chịu tải cao.
  - **Triển khai độc lập, nhanh**, cô lập lỗi (*Fault Isolation*) — 1 service lỗi không làm sập toàn hệ thống.
  - Hệ sinh thái Spring Cloud hỗ trợ sẵn các bài toán phân tán.
- **Điểm yếu:**
  - **Vận hành phức tạp** (nhiều service, mạng, giám sát/tracing phân tán).
  - **Khó quản lý giao dịch phân tán** (phải dùng SAGA / Eventual Consistency thay vì ACID).
  - Tốn chi phí hạ tầng & nhân lực, không hợp dự án nhỏ.
- **Khi nào dùng?** Hệ thống quy mô vừa–lớn, nhiều team phát triển song song, các phân hệ có mức tải chênh lệch cần scale và phát hành độc lập.

---

## 7. 5 Bảng So sánh trọng tâm (Rất hay ra thi!)

### 7.1. RabbitMQ vs Apache Kafka
| Tiêu chí | RabbitMQ | Apache Kafka |
|---|---|---|
| **Kiến trúc** | Message Broker (AMQP: Exchange → Queue). | Event Streaming / Commit Log (Topic → Partition). |
| **Cách nhận tin** | Broker **đẩy (Push)** tới Consumer. | Consumer **kéo (Pull)** theo `offset`. |
| **Lưu trữ & Replay** | Xóa sau khi `ACK` (**không** replay). | Giữ theo thời gian (**replay được**). |
| **Định tuyến** | **Rất linh hoạt** (Direct, Topic, Fanout, Headers). | Đơn giản (Topic / Partition Key). |
| **Thông lượng** | Trung bình – Cao. | **Cực cao** (hàng triệu msg/s). |
| **Khi nào chọn** | Tác vụ nền (email, đơn hàng), cần routing phức tạp. | Event-driven lớn, log/IoT real-time, cần replay. |

### 7.2. GraphQL vs REST
| Tiêu chí | REST | GraphQL |
|---|---|---|
| **Endpoint** | Nhiều endpoint (`/users`, `/orders`). | **1 endpoint duy nhất** (`/graphql`). |
| **Dữ liệu trả về** | Server quyết định → dễ **Over/Under-fetching**. | **Client quyết định** → lấy đúng trường cần. |
| **HTTP Caching** | Dễ tận dụng HTTP Cache (`GET`). | Khó cache (dùng `POST`). |
| **Độ đơn giản** | Dễ học, upload file đơn giản. | Phức tạp hơn, dễ gặp lỗi N+1 / truy vấn sâu. |
| **Khi nào chọn** | CRUD chuẩn, cần cache tốt, dự án vừa/nhỏ. | Dữ liệu lồng nhiều tầng, nhiều loại client (Web/Mobile), BFF. |

### 7.3. Microservice vs Monolith
| Tiêu chí | Monolith | Microservice |
|---|---|---|
| **Cấu trúc** | 1 khối duy nhất (1 codebase, 1 DB). | Nhiều service nhỏ độc lập, DB riêng. |
| **Mở rộng (Scale)** | Scale toàn bộ ứng dụng. | **Scale độc lập** từng service. |
| **Cô lập lỗi** | 1 lỗi có thể sập cả hệ thống. | Lỗi cô lập trong 1 service. |
| **Giao dịch** | ACID đơn giản trên 1 DB. | Phức tạp (SAGA, Eventual Consistency). |
| **Khi nào chọn** | Dự án nhỏ/vừa, MVP, team ít người. | Hệ thống lớn, tải cao, nhiều team. |

### 7.4. JasperReports vs Apache POI / iText
| Tiêu chí | JasperReports | Apache POI / iText |
|---|---|---|
| **Cách thiết kế** | Kéo–thả trực quan (`.jrxml`). | Viết code Java vẽ thủ công. |
| **Định dạng** | Đa định dạng từ 1 mẫu (PDF, Excel, Word...). | Chuyên biệt (POI: Excel/Word; iText: PDF). |
| **Phù hợp** | Hóa đơn, báo cáo đẹp có biểu đồ. | Xuất bảng dữ liệu thô, file lớn nhẹ RAM. |

### 7.5. Spring AI vs Gọi trực tiếp REST API LLM
| Tiêu chí | Spring AI | Gọi REST API trực tiếp |
|---|---|---|
| **Đổi nhà cung cấp AI** | **Rất dễ** (đổi config, giữ nguyên code). | Phải viết lại code cho từng hãng. |
| **Tính năng AI** | Có sẵn **RAG, Vector DB, Structured Output, Tool Calling**. | Tự lập trình thủ công. |
| **Kiểm soát mới nhất** | Chờ Spring AI cập nhật hỗ trợ. | Dùng ngay tính năng mới nhất của hãng. |
