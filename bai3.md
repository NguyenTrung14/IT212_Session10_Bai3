# Bài 3: Đọc Hiểu Code & Cập Nhật Đặc Tả Hệ Thống

## Prompt thiết kế cho Antigravity

```text
=== VAI TRÒ ===
System Analyst cao cấp – chuyên gia review code Java Spring Boot và soạn thảo tài liệu SRS.

=== NGỮ CẢNH ===
Tôi đã index toàn bộ mã nguồn module Cart trong Guai-api (CartService.java, CartRepository.java, ProductRepository.java, Product.java, CartItem.java, Inventory.java). Dưới đây là code của CartService hiện tại:

```java
@Service
public class CartService {
    @Autowired
    private CartRepository cartRepository;
    @Autowired
    private ProductRepository productRepository;

    public void addToCart(Long userId, Long productId, int quantity) {
        Product product = productRepository.findById(productId)
            .orElseThrow(() -> new ResourceNotFoundException("Product not found"));
        
        CartItem item = cartRepository.findByUserIdAndProductId(userId, productId);
        if (item != null) {
            item.setQuantity(item.getQuantity() + quantity);
        } else {
            item = new CartItem(userId, productId, quantity);
        }
        cartRepository.save(item);
    }
}
```

=== YÊU CẦU ===
Thực hiện đồng thời HAI tác vụ sau:

**Tác vụ 1 — Phân tích lỗ hổng logic:**
- Xác định tất cả các lỗ hổng logic trong phương thức addToCart().
- Đặc biệt chú ý đến: (a) biến quantity có thể nhận giá trị âm hoặc bằng 0, (b) không kiểm tra tồn kho (inventory/stock) trước khi thêm, (c) không có ràng buộc số lượng tối đa cho một mặt hàng trong giỏ, (d) không kiểm tra sản phẩm có còn hoạt động (active) không, (e) không kiểm tra userId có hợp lệ không.
- Với mỗi lỗ hổng, chỉ ra dòng code bị ảnh hưởng và mức độ nghiêm trọng (Critical/Major/Minor).

**Tác vụ 2 — Sinh danh sách Business Rules (SRS format):**
- Từ các lỗ hổng đã xác định, xuất ra danh sách "Quy tắc nghiệp vụ (Business Rules)" theo chuẩn SRS.
- Mỗi Business Rule phải có: Mã số (BR-CART-XX), Mô tả quy tắc, Logic xử lý chi tiết, Hành vi khi vi phạm.
- Các quy tắc phải đủ chi tiết để bộ phận Dev có căn cứ thực hiện bản vá code.

=== ĐỊNH DẠNG ĐẦU RA ===
Phần 1: "KẾT QUẢ PHÂN TÍCH LỖ HỔNG" — dạng bảng với các cột: STT, Lỗ hổng, Dòng code, Mức độ, Giải thích.
Phần 2: "BUSINESS RULES (SRS)" — dạng bảng với các cột: Mã BR, Tên quy tắc, Mô tả, Logic xử lý, Hành vi vi phạm.
```

---

## Danh sách Business Rules (do AI trả về)

### Phần 1: KẾT QUẢ PHÂN TÍCH LỖ HỔNG

| STT | Lỗ hổng | Dòng code | Mức độ | Giải thích |
|-----|---------|-----------|--------|------------|
| 1 | quantity có thể <= 0 | `addToCart(..., int quantity)` — tham số đầu vào | Critical | Người dùng có thể truyền quantity = 0 hoặc âm, dẫn đến giỏ hàng có số lượng vô lý hoặc âm. Với quantity âm, có thể khai thác để giảm số lượng xuống dưới 0. |
| 2 | Không kiểm tra tồn kho | Không có dòng kiểm tra `product.getStock() >= quantity` | Critical | Khi quantity > stock hiện có, cho phép đặt hàng vượt quá khả năng cung ứng (overselling). |
| 3 | Không kiểm tra sản phẩm active/inactive | Chỉ kiểm tra `productRepository.findById(productId)` | Major | Cho phép thêm sản phẩm đã bị vô hiệu hóa (deleted/disabled) vào giỏ hàng. |
| 4 | Không kiểm tra userId hợp lệ | Không có validation cho userId | Major | userId có thể null hoặc không tồn tại trong hệ thống, dẫn đến lỗi referential integrity hoặc dữ liệu rác. |
| 5 | Không có ràng buộc số lượng tối đa/item | `item.getQuantity() + quantity` — không có upper bound | Minor | Người dùng có thể thêm số lượng không giới hạn cho một mặt hàng, gây bất tiện khi xử lý đơn hàng. |

### Phần 2: BUSINESS RULES (SRS)

| Mã BR | Tên quy tắc | Mô tả | Logic xử lý | Hành vi vi phạm |
|-------|------------|-------|-------------|----------------|
| BR-CART-01 | Validation số lượng > 0 | Số lượng sản phẩm thêm vào giỏ phải là số nguyên dương (>= 1). | `if (quantity <= 0) { throw new InvalidQuantityException("Quantity must be greater than 0"); }` | Trả về HTTP 400 Bad Request kèm message lỗi. |
| BR-CART-02 | Kiểm tra tồn kho (Stock Validation) | Số lượng sản phẩm trong giỏ (sau khi thêm) không được vượt quá tồn kho hiện tại. | `int currentInCart = (item != null) ? item.getQuantity() : 0; if (currentInCart + quantity > product.getStock()) { throw new InsufficientStockException("Insufficient stock. Available: " + product.getStock()); }` | Trả về HTTP 409 Conflict kèm thông tin tồn kho hiện có. |
| BR-CART-03 | Kiểm tra trạng thái sản phẩm | Chỉ cho phép thêm sản phẩm đang ở trạng thái ACTIVE vào giỏ hàng. | `if (product.getStatus() != ProductStatus.ACTIVE) { throw new ProductInactiveException("Product is no longer available"); }` | Trả về HTTP 410 Gone kèm message "Sản phẩm không còn khả dụng." |
| BR-CART-04 | Validation userId hợp lệ | userId phải tồn tại trong hệ thống và không được null. | `if (userId == null || !userRepository.existsById(userId)) { throw new IllegalArgumentException("Invalid user ID"); }` | Trả về HTTP 400 Bad Request. |
| BR-CART-05 | Ràng buộc số lượng tối đa/item | Mỗi mặt hàng trong giỏ không được vượt quá 99 sản phẩm. | `if (currentInCart + quantity > MAX_QUANTITY_PER_ITEM) { throw new CartLimitException("Maximum " + MAX_QUANTITY_PER_ITEM + " items per product"); }` | Trả về HTTP 400 Bad Request kèm message giới hạn số lượng. |
| BR-CART-06 | Ngăn chặn số lượng âm qua con đường tích lũy | Đảm bảo không thể lợi dụng quantity âm trong request để giảm số lượng giỏ hàng xuống dưới 0. | `if (item != null && item.getQuantity() + quantity < 0) { throw new InvalidQuantityException("Resulting quantity cannot be negative"); }` | Trả về HTTP 400 Bad Request. |
