# Lời giải Đề thi Chuyên đề J2EE — HK1 2023–2024

> Đề gốc: [de_thi.md](./de_thi.md) | Ảnh đề: [trang_1.jpg](./trang_1.jpg), [trang_2.jpg](./trang_2.jpg)

---

## Câu 1. (2,0 điểm)

### a. JSP (JavaServer Pages) là gì?

- **JSP (JavaServer Pages)** là một công nghệ phía máy chủ (*server-side*) thuộc nền tảng J2EE/Jakarta EE dùng để xây dựng các trang web động.
- JSP cho phép nhúng trực tiếp mã nguồn Java (thông qua các thẻ scriptlet `<% ... %>`, expression `<%= ... %>`, declaration `<%! ... %>`, JSTL, EL) vào bên trong tài liệu HTML/XML tĩnh.
- **Cơ chế hoạt động:** Khi người dùng gửi request lần đầu đến trang `.jsp`, Web Container (như Apache Tomcat, GlassFish) sẽ tự động **dịch trang JSP thành một Java Servlet**, biên dịch sang bytecode (`.class`) và thực thi để sinh ra mã HTML trả về cho trình duyệt.
- **Ưu điểm:** Tách biệt tốt hơn giữa phần giao diện (HTML) và logic xử lý so với viết HTML trong Servlet thuần; kế thừa toàn bộ sức mạnh và tính độc lập nền tảng của Java.

### b. API nào cho phép gửi và nhận mail trong J2EE?

- API cho phép gửi và nhận email trong J2EE là **JavaMail API** (trong các phiên bản mới thuộc Jakarta EE được đổi tên thành **Jakarta Mail API**, package `javax.mail` / `jakarta.mail`).
- API này hỗ trợ các giao thức chuẩn như **SMTP** (gửi mail), **POP3** và **IMAP** (nhận và quản lý mail).

---

## Câu 2. (3,0 điểm) — Chương trình JSP tính thuế thu nhập

> *Lưu ý đề bài:* Chỉ cần viết mã vào phần `<body>` của trang JSP.

### a. Xây dựng `login.jsp` và `dataCapture.jsp`

**1. Trang `login.jsp`** *(chỉ chứa nút submit để gọi đến `dataCapture.jsp`)*:

```jsp
<form action="dataCapture.jsp" method="post">
    <input type="submit" value="Login" />
</form>
```

**2. Trang `dataCapture.jsp`**:

```jsp
<form action="CalculateTax.jsp" method="post">
    <table>
        <tr>
            <td>Name:</td>
            <td><input type="text" name="name" required /></td>
        </tr>
        <tr>
            <td>Place of Work:</td>
            <td>
                <select name="placeOfWork">
                    <option value="Company A">Company A</option>
                    <option value="Company B">Company B</option>
                    <option value="Company C">Company C</option>
                </select>
            </td>
        </tr>
        <tr>
            <td>Gender:</td>
            <td>
                <input type="radio" name="gender" value="Male" checked /> Male
                <input type="radio" name="gender" value="Female" /> Female
            </td>
        </tr>
        <tr>
            <td>Annual Income:</td>
            <td><input type="number" name="annualIncome" step="any" required /></td>
        </tr>
        <tr>
            <td colspan="2">
                <input type="submit" value="Calculate Tax" />
            </td>
        </tr>
    </table>
</form>
```

---

### b. Xử lý tính thuế trong `CalculateTax.jsp`

> *Lưu ý đề bài:* Chỉ yêu cầu xử lý các điều kiện tính thuế, không yêu cầu hiển thị.

```jsp
<%
    String incomeStr = request.getParameter("annualIncome");
    double income = 0;
    double taxRate = 0;
    double taxAmount = 0;

    if (incomeStr != null && !incomeStr.trim().isEmpty()) {
        income = Double.parseDouble(incomeStr);

        if (income <= 1000000) {
            taxRate = 0.0;       // 0%
        } else if (income < 5000000) {
            taxRate = 0.15;      // 15% (1.000.000 < thu nhập < 5.000.000)
        } else {
            taxRate = 0.20;      // 20% (thu nhập >= 5.000.000)
        }

        taxAmount = income * taxRate;
    }
%>
```

---

## Câu 3. (5,0 điểm) — Ứng dụng Giỏ hàng (Shopping Cart)

> *Nhận xét:* Các đường dẫn trong hình đề thi là `localhost:8080/item/index` và `localhost:8080/cart/view` — đây là cấu trúc chuẩn của **Spring MVC + JSP** (có sử dụng JSTL/EL). Dưới đây là lời giải đầy đủ, mạch lạc cho cả 4 ý a, b, c, d.

### a. Đề xuất các hoạt động của giỏ hàng và xây dựng interface `ShoppingCart`

**Các hoạt động cần thiết của giỏ hàng:**
1. **Thêm sản phẩm vào giỏ (`add`):** Nếu sản phẩm chưa có trong giỏ thì thêm mới với số lượng = 1; nếu đã có thì tăng số lượng lên 1.
2. **Xóa một sản phẩm khỏi giỏ (`remove`):** Xóa mặt hàng theo mã sản phẩm (`id`).
3. **Cập nhật số lượng (`update`):** Thay đổi số lượng của sản phẩm theo `id`.
4. **Xóa toàn bộ giỏ hàng (`clear`):** Làm rỗng giỏ hàng.
5. **Lấy danh sách sản phẩm trong giỏ (`getItems`):** Trả về tập hợp các mặt hàng đang có trong giỏ.
6. **Tính tổng số lượng (`getCount`) và tổng thành tiền (`getAmount`).**

**Lớp Model `Item.java`:**

```java
public class Item {
    private Integer id;
    private String name;
    private double price;
    private int qty = 1;

    public Item() {}

    public Item(Integer id, String name, double price, int qty) {
        this.id = id;
        this.name = name;
        this.price = price;
        this.qty = qty;
    }

    // Getter & Setter cho id, name, price, qty
    public Integer getId() { return id; }
    public void setId(Integer id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public double getPrice() { return price; }
    public void setPrice(double price) { this.price = price; }
    public int getQty() { return qty; }
    public void setQty(int qty) { this.qty = qty; }
}
```

**Interface `ShoppingCart.java`:**

```java
import java.util.Collection;

public interface ShoppingCart {
    Item add(Integer id);                  // Thêm sản phẩm vào giỏ (hoặc tăng số lượng)
    void remove(Integer id);               // Xóa sản phẩm theo id
    Item update(Integer id, int qty);      // Cập nhật số lượng sản phẩm
    void clear();                          // Xóa sạch giỏ hàng
    Collection<Item> getItems();           // Lấy tất cả sản phẩm trong giỏ
    int getCount();                        // Tổng số lượng sản phẩm
    double getAmount();                    // Tổng thành tiền của giỏ hàng
}
```

**Lớp triển khai `ShoppingCartImpl.java` (lưu theo Session):**

```java
import java.util.*;
import org.springframework.stereotype.Service;
import org.springframework.web.context.annotation.SessionScope;

@SessionScope
@Service
public class ShoppingCartImpl implements ShoppingCart {
    private Map<Integer, Item> map = new HashMap<>();

    // Danh sách sản phẩm mẫu (có thể tách ra lớp DB.java)
    public static final Map<Integer, Item> DB = new LinkedHashMap<>();
    static {
        DB.put(1, new Item(1, "Samsung", 10.0, 0));
        DB.put(2, new Item(2, "Nokia 2021", 20.5, 0));
        DB.put(3, new Item(3, "iPhone 20", 90.49, 0));
        DB.put(4, new Item(4, "Motorola", 15.55, 0));
        DB.put(5, new Item(5, "Seamen", 8.99, 0));
    }

    @Override
    public Item add(Integer id) {
        Item item = map.get(id);
        if (item == null) {
            Item source = DB.get(id);
            item = new Item(source.getId(), source.getName(), source.getPrice(), 1);
            map.put(id, item);
        } else {
            item.setQty(item.getQty() + 1);
        }
        return item;
    }

    @Override
    public void remove(Integer id) {
        map.remove(id);
    }

    @Override
    public Item update(Integer id, int qty) {
        Item item = map.get(id);
        if (item != null) {
            item.setQty(qty);
        }
        return item;
    }

    @Override
    public void clear() {
        map.clear();
    }

    @Override
    public Collection<Item> getItems() {
        return map.values();
    }

    @Override
    public int getCount() {
        return map.values().stream().mapToInt(Item::getQty).sum();
    }

    @Override
    public double getAmount() {
        return map.values().stream().mapToDouble(i -> i.getPrice() * i.getQty()).sum();
    }
}
```

---

### b. Hiển thị danh sách sản phẩm (`localhost:8080/item/index`) và sự kiện `[Add To Cart]`

**Controller `ItemController.java`:**

```java
@Controller
public class ItemController {
    @RequestMapping("/item/index")
    public String list(Model model) {
        model.addAttribute("items", ShoppingCartImpl.DB.values());
        return "item/index";
    }
}
```

**Trang JSP `item/index.jsp`** *(phần `<body>`)*:

```jsp
<ul>
    <c:forEach var="item" items="${items}">
        <li>
            ${item.name} (${item.price}) ::
            [<a href="/cart/add/${item.id}">Add To Cart</a>]
        </li>
    </c:forEach>
</ul>
```

---

### c. Hiển thị giỏ hàng (`localhost:8080/cart/view`) và sự kiện `Remove`

**Controller `CartController.java`** *(gồm cả `view`, `add`, `remove` và `clear` cho câu d)*:

```java
@Controller
public class CartController {
    @Autowired
    ShoppingCart cart;

    @RequestMapping("/cart/view")
    public String view(Model model) {
        model.addAttribute("cart", cart);
        return "cart/view";
    }

    @RequestMapping("/cart/add/{id}")
    public String add(@PathVariable("id") Integer id) {
        cart.add(id);
        return "redirect:/cart/view";
    }

    @RequestMapping("/cart/remove/{id}")
    public String remove(@PathVariable("id") Integer id) {
        cart.remove(id);
        return "redirect:/cart/view";
    }

    @RequestMapping("/cart/clear")
    public String clear() {
        cart.clear();
        return "redirect:/cart/view";
    }
}
```

**Trang JSP `cart/view.jsp`** *(phần `<body>` — phiên bản cho câu c)*:

```jsp
<table border="1" style="width:100%">
    <tr>
        <th>Id</th>
        <th>Name</th>
        <th>Price</th>
        <th>Quantity</th>
        <th>Amount</th>
        <th></th>
    </tr>
    <c:forEach var="item" items="${cart.items}">
        <tr>
            <td>${item.id}</td>
            <td>${item.name}</td>
            <td>${item.price}</td>
            <td>${item.qty}</td>
            <td>${item.price * item.qty}</td>
            <td><a href="/cart/remove/${item.id}">Remove</a></td>
        </tr>
    </c:forEach>
</table>
```

---

### d. Thêm 2 sự kiện `Clear Cart` và `Add more`

Bổ sung ngay bên dưới thẻ `</table>` trong trang `cart/view.jsp`:

```jsp
<a href="/cart/clear">Clear Cart</a>
<a href="/item/index">Add more</a>
```

- Khi bấm **`Clear Cart`**: Gọi `/cart/clear` → gọi `cart.clear()` để xóa toàn bộ sản phẩm trong giỏ hàng rồi chuyển hướng lại `/cart/view`.
- Khi bấm **`Add more`**: Chuyển hướng về `/item/index` (trang danh sách sản phẩm ở câu b) để tiếp tục chọn mua thêm.

