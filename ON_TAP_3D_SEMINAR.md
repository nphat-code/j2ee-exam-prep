# Tổng hợp 6 Chủ đề Seminar — Trọng tâm ~3 điểm

> **Yêu cầu của giảng viên:** Với mỗi công nghệ, nắm chắc **4 câu hỏi** (không cần chi tiết đến code):
> 1. **Nó là gì?**
> 2. **Điểm mạnh và điểm yếu của nó?**
> 3. **Khi nào sử dụng?**
> 4. **So sánh giữa các công nghệ.**

---

## 1. Spring AI

### 1.1. Nó là gì?
- **Spring AI** là một dự án trong hệ sinh thái Spring giúp các lập trình viên Java/Spring Boot **tích hợp các mô hình AI tạo sinh (Generative AI / LLM)** như OpenAI (GPT), Google Gemini, Anthropic Claude, Ollama... vào ứng dụng một cách **thống nhất và dễ dàng** theo đúng phong cách Spring (DI, Auto-Configuration, Abstraction).
- Cung cấp các khái niệm cốt lõi: `ChatClient` / `ChatModel`, `Prompt Template`, `Structured Output` (ánh xạ kết quả AI sang POJO), `Embedding` & `VectorStore` (hỗ trợ **RAG** — Retrieval-Augmented Generation), và `Tool/Function Calling`.

### 1.2. Điểm mạnh & Điểm yếu
- **Điểm mạnh:**
  - **Tính trừu tượng cao (Portable API):** Viết 1 lần, dễ dàng chuyển đổi giữa OpenAI, Gemini, Ollama mà không phải viết lại logic gọi API.
  - **Tích hợp mượt với hệ sinh thái Spring Boot:** Dùng Starter, `application.properties`, DI như mọi module Spring khác.
  - **Hỗ trợ sẵn RAG & Vector DB:** Kết nối dễ dàng với PGVector, Pinecone, Chroma, Redis...
  - **Hỗ trợ Structured Output:** Tự động chuyển câu trả lời AI thành đối tượng Java.
- **Điểm yếu:**
  - **Còn khá mới:** API có thể thay đổi nhanh giữa các phiên bản; tài liệu/cộng đồng chưa lớn bằng Python (LangChain/LlamaIndex).
  - **Phụ thuộc bên thứ 3 & chi phí:** Gọi LLM cloud tốn chi phí token, độ trễ mạng cao và có rủi ro bảo mật dữ liệu nếu không tự host (như Ollama).
  - **Không dùng để huấn luyện (train) mô hình AI:** Chỉ dùng để tích hợp/gọi mô hình đã huấn luyện sẵn.

### 1.3. Khi nào sử dụng?
- Khi hệ thống backend đang viết bằng **Java / Spring Boot** và cần tích hợp nhanh tính năng AI: Chatbot chăm sóc khách hàng, hỏi đáp tài liệu nội bộ (**RAG**), tóm tắt văn bản, phân tích cảm xúc, sinh nội dung, hoặc AI Agent gọi hàm nghiệp vụ (*Tool Calling*).

---

## 2. Spring RabbitMQ (Rabbit Message Queue)

### 2.1. Nó là gì?
- **Spring AMQP / Spring RabbitMQ** là module của Spring hỗ trợ tích hợp với **RabbitMQ** — một **Message Broker** mã nguồn mở hoạt động theo giao thức chuẩn **AMQP** (*Advanced Message Queuing Protocol*).
- Hoạt động theo mô hình **Producer → Exchange → Queue → Consumer** (Smart Broker, Dumb Consumer): Producer gửi tin nhắn vào Exchange, Exchange định tuyến (Direct, Topic, Fanout, Headers) vào các Queue phù hợp để Consumer nhận và xử lý bất đồng bộ.

### 2.2. Điểm mạnh & Điểm yếu
- **Điểm mạnh:**
  - **Định tuyến tin nhắn cực kỳ linh hoạt:** Hỗ trợ nhiều kiểu Exchange (`Direct`, `Topic`, `Fanout`, `Headers`).
  - **Độ tin cậy cao:** Hỗ trợ xác nhận tin nhắn (`ACK/NACK`), lưu trữ bền vững (*persistence*), **Dead Letter Queue (DLQ)** và cơ chế Retry khi lỗi.
  - **Độ trễ rất thấp** với lưu lượng vừa và nhỏ; cài đặt đơn giản, có giao diện Web UI quản trị trực quan.
  - Hỗ trợ **Priority Queue** (ưu tiên tin nhắn quan trọng).
- **Điểm yếu:**
  - **Thông lượng (throughput) thấp hơn Kafka** khi xử lý dữ liệu siêu lớn (hàng triệu message/giây).
  - **Tin nhắn bị xóa ngay sau khi Consumer xác nhận (`ACK`)**, không hỗ trợ đọc lại lịch sử (*replay*) tự nhiên như Kafka.
  - Khó mở rộng ngang (*horizontal scaling*) hơn Kafka khi dữ liệu phình to.

### 2.3. Khi nào sử dụng?
- Khi cần **xử lý tác vụ bất đồng bộ (background jobs)** có yêu cầu định tuyến phức tạp: gửi email/SMS, xử lý đơn hàng, tạo hóa đơn, thanh toán, thông báo.
- Khi cần đảm bảo **giao nhận tin nhắn tin cậy từng message**, có độ ưu tiên và xử lý lỗi bằng Dead Letter Queue.

---

## 3. Spring Kafka

### 3.1. Nó là gì?
- **Spring for Apache Kafka (Spring Kafka)** là module tích hợp **Apache Kafka** — một nền tảng **phát trực tuyến sự kiện phân tán (*Distributed Event Streaming Platform*)** hiệu năng cực cao — vào ứng dụng Spring Boot.
- Hoạt động theo mô hình **Publish–Subscribe dựa trên Distributed Commit Log**: Producer ghi sự kiện vào **Topic** (được chia thành nhiều **Partition** để xử lý song song), các **Consumer Group** tự quản lý vị trí đọc (**Offset**) và kéo (*pull*) dữ liệu về.

### 3.2. Điểm mạnh & Điểm yếu
- **Điểm mạnh:**
  - **Thông lượng cực cao & Mở rộng ngang mạnh mẽ:** Xử lý hàng trăm nghìn đến hàng triệu sự kiện/giây nhờ kiến trúc phân vùng (*Partition*) và ghi tuần tự đĩa (*sequential I/O*).
  - **Lưu trữ bền vững & Đọc lại được (*Replay*):** Dữ liệu được giữ lại theo thời gian cấu hình (retention policy), nhiều Consumer Group có thể đọc cùng 1 dữ liệu độc lập hoặc tua lại offset để xử lý lại.
  - **Độ chịu lỗi cao (Fault Tolerance):** Nhân bản (*Replication*) dữ liệu qua nhiều Broker.
- **Điểm yếu:**
  - **Kiến trúc & vận hành phức tạp:** Khó cấu hình và bảo trì hơn RabbitMQ (quản lý cluster, partition, rebalance, KRaft/ZooKeeper).
  - **Không hỗ trợ định tuyến phức tạp** (chỉ định tuyến đơn giản theo Topic/Partition key) và không có Priority Queue sẵn.
  - Tốn tài nguyên phần cứng (RAM/Disk), dư thừa cho các ứng dụng nhỏ.

### 3.3. Khi nào sử dụng?
- Hệ thống **Event-Driven Microservices** quy mô lớn (lưu lượng sự kiện khổng lồ).
- **Log Aggregation / Monitoring / Real-time Analytics:** Thu thập log, hành vi người dùng (clickstream), dữ liệu IoT thời gian thực.
- Khi cần **lưu trữ lịch sử sự kiện** để nhiều hệ thống khác nhau cùng tiêu thụ hoặc cần **replay** lại dữ liệu khi có lỗi/triển khai dịch vụ mới.

---

## 4. Spring GraphQL

### 4.1. Nó là gì?
- **Spring for GraphQL** là framework chính thức của Spring giúp xây dựng API theo chuẩn **GraphQL** (ngôn ngữ truy vấn API do Meta/Facebook phát triển).
- Khác với REST (nhiều endpoint cố định), GraphQL chỉ dùng **1 endpoint duy nhất** (thường là `/graphql`) với **Schema định kiểu chặt chẽ** (Query để đọc, Mutation để ghi, Subscription để nhận dữ liệu real-time), cho phép **Client tự quyết định chính xác những trường dữ liệu cần lấy**.

### 4.2. Điểm mạnh & Điểm yếu
- **Điểm mạnh:**
  - **Khắc phục triệt để Over-fetching & Under-fetching:** Client chỉ nhận đúng dữ liệu mình yêu cầu trong 1 request duy nhất.
  - **Giảm số lượng lời gọi mạng:** Gom nhiều tài nguyên liên quan vào 1 truy vấn (rất tốt cho Mobile/SPA).
  - **Schema rõ ràng & tự tạo tài liệu (Introspection):** Frontend và Backend dễ làm việc song song nhờ hợp đồng kiểu dữ liệu mạnh.
- **Điểm yếu:**
  - **Khó tận dụng HTTP Caching:** Vì hầu hết request đều gửi bằng `POST` tới 1 URL `/graphql`.
  - **Nguy cơ hiệu năng & bảo mật truy vấn:** Client có thể gửi truy vấn lồng nhau quá sâu gây quá tải server (và dễ gặp lỗi **N+1 query** nếu không dùng `DataLoader`).
  - **Phức tạp khi upload file** và đường cong học tập cao hơn REST cơ bản.

### 4.3. Khi nào sử dụng?
- Ứng dụng có **dữ liệu quan hệ phức tạp, nhiều tầng lồng nhau** (mạng xã hội, thương mại điện tử).
- Hệ thống phục vụ **nhiều loại Client khác nhau** (Web, Mobile iOS/Android, Smart TV) với nhu cầu hiển thị dữ liệu khác nhau trên từng màn hình.
- Làm lớp **API Aggregation (BFF — Backend for Frontend)** tổng hợp dữ liệu từ nhiều Microservices.

---

## 5. Spring Jasper Report (JasperReports)

### 5.1. Nó là gì?
- **JasperReports** là thư viện báo cáo (*reporting engine*) mã nguồn mở hàng đầu bằng Java, tích hợp dễ dàng với **Spring Boot** để thiết kế mẫu và xuất báo cáo động từ dữ liệu (CSDL/Java Collection/JSON) ra nhiều định dạng như **PDF, Excel (XLSX), HTML, Word (DOCX), CSV**.
- Quy trình cơ bản: Thiết kế mẫu báo cáo bằng công cụ trực quan **Jaspersoft Studio** (file `.jrxml`) → biên dịch sang `.jasper` → nạp dữ liệu (`JRDataSource` / JDBC) → xuất file báo cáo trả về cho người dùng.

### 5.2. Điểm mạnh & Điểm yếu
- **Điểm mạnh:**
  - **Thiết kế trực quan (Drag & Drop):** Tách biệt giao diện báo cáo (`.jrxml`) khỏi code Java, hỗ trợ layout phức tạp (biểu đồ, bảng, nhóm dữ liệu, header/footer, sub-report, barcode/QR).
  - **Đa dạng định dạng xuất:** Từ 1 mẫu thiết kế duy nhất có thể xuất ra PDF, Excel, Word, HTML, CSV.
  - **Phù hợp báo cáo doanh nghiệp (Enterprise):** Hỗ trợ phân trang, tính tổng theo nhóm, đa ngôn ngữ.
- **Điểm yếu:**
  - **Tốn RAM và CPU** khi xuất báo cáo có khối lượng dữ liệu rất lớn (hàng trăm nghìn dòng).
  - **Đường cong học tập công cụ:** Phải biết dùng Jaspersoft Studio; khó chỉnh sửa thủ công file XML phức tạp, hay gặp lỗi font tiếng Việt (UTF-8) nếu không cấu hình kỹ font extension.
  - Nặng nề nếu chỉ cần xuất bảng Excel/CSV đơn giản.

### 5.3. Khi nào sử dụng?
- Khi cần xuất các **chứng từ, hóa đơn (Invoice), phiếu lương, bảng điểm, báo cáo thống kê/tài chính có định dạng đẹp, cố định, có biểu đồ và in ấn chuyên nghiệp** (đặc biệt là PDF).
- *(Nếu chỉ xuất bảng dữ liệu thô ra Excel/CSV đơn giản, dùng Apache POI hoặc OpenCSV sẽ nhẹ hơn.)*

---

## 6. Spring Microservice (Spring Cloud & Spring Boot)

### 6.1. Nó là gì?
- **Spring Microservice** là việc áp dụng kiến trúc Microservices trên nền tảng **Spring Boot** (tạo từng dịch vụ độc lập) kết hợp với **Spring Cloud** (cung cấp các công cụ cho hệ thống phân tán: **Spring Cloud Gateway**, **Eureka Service Discovery**, **Spring Cloud Config**, **OpenFeign**, **Resilience4j Circuit Breaker**, **Distributed Tracing**).

### 6.2. Điểm mạnh & Điểm yếu
- **Điểm mạnh:**
  - **Mở rộng độc lập** từng dịch vụ theo nhu cầu tải thực tế.
  - **Triển khai nhanh, độc lập**, dễ áp dụng CI/CD; lỗi ở 1 service không làm sập toàn hệ thống (*Fault Isolation*).
  - **Hệ sinh thái Spring Cloud hoàn chỉnh:** Giải quyết sẵn các bài toán phân tán (Gateway, Discovery, Config tập trung, Circuit Breaker).
- **Điểm yếu:**
  - **Độ phức tạp vận hành cao:** Quản lý nhiều service, mạng, log/tracing phân tán, bảo mật liên dịch vụ.
  - **Khó xử lý giao dịch phân tán** (phải dùng SAGA / Eventual Consistency thay vì ACID đơn giản).
  - **Tốn chi phí hạ tầng & nhân lực:** Không phù hợp cho dự án nhỏ hoặc team ít người.

### 6.3. Khi nào sử dụng?
- Hệ thống **quy mô vừa và lớn**, nghiệp vụ phức tạp, có **nhiều team phát triển song song**.
- Các phân hệ có **mức tải chênh lệch lớn** cần scale độc lập (ví dụ: dịch vụ tìm kiếm/đặt hàng chịu tải gấp 10 lần dịch vụ quản trị).
- Khi hệ thống cần **phát hành liên tục** từng tính năng mà không ảnh hưởng toàn bộ ứng dụng.

---

## 7. Bảng So sánh giữa các công nghệ (Rất hay ra thi!)

### 7.1. So sánh RabbitMQ vs Apache Kafka

| Tiêu chí | RabbitMQ (Spring RabbitMQ) | Apache Kafka (Spring Kafka) |
|---|---|---|
| **Kiến trúc** | Message Broker (Smart Broker, Dumb Consumer) theo giao thức AMQP. | Distributed Event Streaming / Commit Log (Dumb Broker, Smart Consumer). |
| **Mô hình nhận tin** | Broker **đẩy (Push)** tin tới Consumer. | Consumer tự **kéo (Pull)** tin theo `offset`. |
| **Lưu trữ & Replay** | Xóa tin sau khi Consumer `ACK` (không replay). | Lưu trữ theo thời gian (*retention*), **đọc lại (replay) được**. |
| **Định tuyến (Routing)** | **Rất linh hoạt** (Direct, Topic, Fanout, Headers). | Đơn giản (theo Topic & Partition Key). |
| **Thông lượng (Throughput)** | Trung bình – Cao (~vài chục nghìn msg/s). | **Cực cao** (hàng trăm nghìn – hàng triệu msg/s). |
| **Khi nào chọn** | Tác vụ nền (email, đơn hàng), cần routing phức tạp, ưu tiên độ tin cậy từng message. | Big Data, log streaming, Event-Driven quy mô lớn, cần lưu trữ & replay sự kiện. |

### 7.2. So sánh GraphQL (Spring GraphQL) vs REST (Spring Web/REST)

| Tiêu chí | REST API | GraphQL |
|---|---|---|
| **Số lượng Endpoint** | Nhiều endpoint theo tài nguyên (`/users`, `/orders/{id}`). | **1 endpoint duy nhất** (`/graphql`). |
| **Dữ liệu trả về** | Server quyết định cấu trúc → dễ bị **Over-fetching** hoặc **Under-fetching**. | **Client quyết định** chính xác trường cần lấy → tránh over/under-fetching. |
| **HTTP Caching** | Dễ dàng tận dụng chuẩn HTTP Cache (`GET`, ETag). | Khó tận dụng HTTP Cache (chủ yếu dùng `POST`). |
| **Upload file / Đơn giản** | Rất dễ, chuẩn hóa tốt, dễ học. | Phức tạp hơn, cần quản lý query depth & lỗi N+1. |
| **Khi nào chọn** | API CRUD chuẩn, dịch vụ công khai, cần caching tốt, team nhỏ. | Dữ liệu quan hệ phức tạp, nhiều loại client (Web/Mobile), BFF tổng hợp nhiều microservice. |

### 7.3. So sánh Microservice (Spring Cloud) vs Monolith

| Tiêu chí | Monolithic Architecture | Microservice Architecture |
|---|---|---|
| **Cấu trúc** | 1 khối duy nhất (1 codebase, 1 DB, 1 file deploy). | Nhiều service nhỏ độc lập, mỗi service có DB riêng. |
| **Phát triển & Triển khai** | Đơn giản ban đầu; chậm và rủi ro khi dự án phình to. | Phức tạp ban đầu; triển khai độc lập từng phần nhanh khi hệ thống lớn. |
| **Khả năng mở rộng** | Phải scale toàn bộ ứng dụng. | **Scale độc lập** từng service cần thiết. |
| **Cô lập lỗi** | 1 lỗi nghiêm trọng có thể làm sập cả hệ thống. | Lỗi cô lập trong 1 service (nhờ Circuit Breaker). |
| **Giao dịch (Transaction)** | Dễ dàng đảm bảo ACID trong 1 DB. | Phức tạp (cần SAGA, Eventual Consistency). |
| **Khi nào chọn** | Dự án nhỏ/vừa, MVP, startup, team ít người. | Hệ thống lớn, tải cao, nhiều team phát triển song song. |

### 7.4. So sánh JasperReports vs Apache POI / iText (Tạo báo cáo)

| Tiêu chí | JasperReports | Apache POI / iText |
|---|---|---|
| **Cách tạo báo cáo** | Thiết kế trực quan kéo-thả (`.jrxml` trên Jaspersoft Studio). | Viết code Java thủ công vẽ từng ô/dòng/bảng. |
| **Định dạng hỗ trợ** | Đa định dạng từ 1 mẫu (PDF, Excel, Word, HTML, CSV). | Chuyên biệt (Apache POI cho Excel/Word; iText cho PDF). |
| **Độ linh hoạt giao diện** | Rất mạnh cho mẫu báo cáo phức tạp, hóa đơn, biểu đồ. | Tốt cho xuất bảng dữ liệu thuần đơn giản, nhẹ tài nguyên. |
| **Hiệu năng với file lớn** | Nặng hơn (tốn RAM hơn khi xuất hàng trăm nghìn dòng). | Nhẹ hơn (đặc biệt `SXSSF` streaming của Apache POI). |

### 7.5. So sánh Spring AI vs Gọi trực tiếp REST API của LLM (OpenAI/Gemini)

| Tiêu chí | Spring AI | Gọi REST API trực tiếp (`WebClient`/`RestTemplate`) |
|---|---|---|
| **Khả năng đổi nhà cung cấp AI** | **Rất dễ** (đổi dependency & config, giữ nguyên code). | Phải viết lại code parse request/response cho từng hãng. |
| **Tính năng AI nâng cao** | Tích hợp sẵn **RAG, VectorStore, Prompt Template, Structured Output, Tool Calling**. | Phải tự lập trình thủ công toàn bộ. |
| **Kiểm soát chi tiết** | Phụ thuộc mức độ hỗ trợ của phiên bản Spring AI. | Kiểm soát 100% tính năng mới nhất ngay khi hãng ra mắt. |

