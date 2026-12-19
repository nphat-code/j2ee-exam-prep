# Đề thi Kết thúc học phần — Chuyên đề J2EE (HK1 2023–2024)

- **Trường:** Trường Đại học Sài Gòn
- **Đề thi số:** I
- **Học phần:** Chuyên đề J2EE — **Mã học phần:** `841468`
- **Học kỳ:** 1 — **Năm học:** 2023–2024
- **Trình độ / Hình thức đào tạo:** Đại học / Chính quy
- **Thời gian làm bài:** 90 phút (không kể thời gian phát đề)
- **Sử dụng tài liệu:** KHÔNG
- **Ảnh gốc:** [trang_1.jpg](./trang_1.jpg) | [trang_2.jpg](./trang_2.jpg)

---

## Câu 1. (2,0 điểm)

a. JSP (JavaServer Pages) là gì?

b. API nào cho phép gửi và nhận mail trong J2EE?

---

## Câu 2. (3,0 điểm)

Viết chương trình sử dụng JSP tính thuế thu nhập đối với các khoản thu nhập hàng năm khác nhau.

a. `login.jsp` gọi `dataCapture.jsp` thực hiện xử lý tính thuế, mô tả của `dataCapture.jsp` như sau:
- Tên người dùng với nhãn `Name`.
- Công ty đang làm `Place of Work` (dropdown chọn công ty, ví dụ: `Company A`).
- Giới tính `Male` hoặc `Female` (radio button / chọn giới tính).
- Thu nhập hàng năm với nhãn `Annual Income`.
- Nút xử lý tính thuế `Calculate Tax`.

> *Lưu ý:* `login.jsp` chỉ chứa nút `submit` để gọi đến `dataCapture.jsp`.

b. Khi submit nút `Calculate Tax` trong `dataCapture.jsp` sẽ gọi `CalculateTax.jsp`. Mô tả `CalculateTax.jsp`:
- Nếu thu nhập $\le 1.000.000$ VND thì thuế thu nhập $= 0\%$.
- Nếu $1.000.000$ VND $<$ thu nhập $< 5.000.000$ VND thì thuế thu nhập $= 15\%$.
- Nếu thu nhập $\ge 5.000.000$ VND thì thuế thu nhập $= 20\%$.

> *Lưu ý:* Chỉ yêu cầu xử lý các điều kiện trên, không yêu cầu hiển thị.

---

## Câu 3. (5,0 điểm)

a. Sinh viên tự đề xuất các hoạt động cần thiết của giỏ hàng và xây dựng interface `ShoppingCart`.

b. Hiển thị các sản phẩm lên trang web (`localhost:8080/item/index`) như mô tả dưới đây:
- Samsung (10.0) :: `[Add To Cart]`
- Nokia 2021 (20.5) :: `[Add To Cart]`
- iPhone 20 (90.49) :: `[Add To Cart]`
- Motorola (15.55) :: `[Add To Cart]`
- Seamen (8.99) :: `[Add To Cart]`

Khi click vào sự kiện `[Add To Cart]` thì sản phẩm được thêm vào giỏ hàng.

c. Hiển thị giỏ hàng lên trang web (`localhost:8080/cart/view`) dạng bảng như hình dưới đây:

| Id | Name | Price | Quantity | Amount | |
|---|---|---|---|---|---|
| 3 | iPhone 20 | 90.49 | 1 | 90.49 | `Remove` |
| 4 | Motorola | 15.55 | 4 | 62.2 | `Remove` |
| 5 | Seamen | 8.99 | 1 | 8.99 | `Remove` |

- Cột `Id` mô tả mã sản phẩm, cột `Name` mô tả tên sản phẩm, cột `Price` hiển thị giá tiền của mỗi sản phẩm, cột `Quantity` mô tả số lượng sản phẩm, cột `Amount` hiển thị thành tiền.
- Xử lý sự kiện `Remove` (sẽ xóa dòng thông tin sản phẩm tương ứng đó khi nhấp vào `Remove`).

d. Thêm 2 sự kiện `Clear Cart` và `Add more` (bên dưới bảng giỏ hàng tại `localhost:8080/cart/view`):
- Sự kiện `Clear Cart` để xóa toàn bộ sản phẩm trong giỏ hàng.
- Sự kiện `Add more` quay về trang như câu b (đề ghi *câu a*) để thêm sản phẩm.

> *Lưu ý cuối đề:* Sinh viên có thể sử dụng những dữ kiện cần thiết và chỉ cần viết mã vào phần `body` của `html` trong trang `jsp`, mặc định các mô tả ngoài phần `body` đã có sẵn, đã có Apache Tomcat (hoặc Glassfish) và `web.xml` được cấu hình sẵn.

