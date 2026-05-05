## Phần 1 - Phân tích logic

Dựa vào quy tắc nghiệp vụ đã cho, phương thức `findByCategoryAndPriceLessThan` hiện tại của hệ thống mắc phải **2 sai sót logic nghiêm trọng**:

### 1. Sai điều kiện về Giá (Price)
- **Yêu cầu nghiệp vụ:** Lấy sản phẩm có giá bán "nhỏ hơn hoặc bằng mức giá khách hàng nhập" (`price <= maxPrice`).
- **Thực tế code hiện tại:** Từ khóa `LessThan` trong Spring Data JPA chỉ tương đương với phép toán nhỏ hơn (strictly `<`).
- **Hậu quả:** Hệ thống sẽ loại trừ sai những sản phẩm có giá bán bằng chính xác với mức `maxPrice` mà khách hàng nhập.

### 2. Thiếu điều kiện về Số lượng tồn kho (Stock Quantity)
- **Yêu cầu nghiệp vụ:** Sản phẩm bắt buộc phải "còn hàng trong kho" (`stockQuantity > 0`).
- **Thực tế code hiện tại:** Không có từ khóa nào trong tên hàm kiểm tra thuộc tính tồn kho.
- **Hậu quả:** JPA tự động truy vấn mọi sản phẩm thỏa mãn điều kiện về giá và danh mục, dẫn đến việc hiển thị cả những sản phẩm đã hết hàng (`stockQuantity = 0` hoặc thậm chí bị âm).

---

### Ví dụ dữ liệu chứng minh (Test Case)

Giả sử trong Database có 2 mẫu sản phẩm sau:
1. **Điện thoại A:** `category` = "Điện thoại", `price` = 10.000.000, `stockQuantity` = 5
2. **Điện thoại B:** `category` = "Điện thoại", `price` = 8.000.000, `stockQuantity` = 0

**Kịch bản test:** Người dùng thực hiện bộ lọc với `category` = "Điện thoại" và `maxPrice` = 10.000.000.

**Kết quả từ code cũ:** Hệ thống chỉ trả về **Điện thoại B** (do thỏa mãn `8.000.000 < 10.000.000`).

**Kết luận:** Code cũ trả về kết quả **SAI** hoàn toàn so với nghiệp vụ vì:
- **Bỏ sót Điện thoại A:** Lẽ ra phải được hiển thị vì giá tiền thỏa mãn `10.000.000 <= 10.000.000` và trạng thái đang còn hàng.
- **Hiển thị sai Điện thoại B:** Mặc dù sản phẩm này thỏa mãn mức giá nhưng thực tế đã hết hàng, vi phạm quy tắc bắt buộc của hệ thống.