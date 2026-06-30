1. Nội dung Prompt thiết kế để đưa vào Antigravity (Phần nộp thứ nhất)
   Plaintext
   Role: Bạn là một Chuyên viên Phân tích Hệ thống (System Analyst) chịu trách nhiệm thẩm định và tối ưu hóa tài liệu đặc tả hệ thống dựa trên mã nguồn thực tế.

Context: Hệ thống đã index file `CartService.java` của module Giỏ hàng (Cart) trong repository `Guai-api`.

Task: Hãy phân tích đoạn code hàm `addToCart(Long userId, Long productId, int quantity)` hiện tại để thực hiện đồng thời 2 nhiệm vụ sau:

1. Chỉ ra chi tiết các lỗ hổng logic nghiệp vụ (Business Logic Flaws) và lỗ hổng bảo mật/dữ liệu có thể xảy ra trong đoạn code này (Đặc biệt chú ý đến tính hợp lệ của tham số `quantity` như số âm, số bằng 0, và việc thiếu kiểm tra số lượng tồn kho thực tế của sản phẩm từ Inventory/ProductRepository).
2. Tái cấu trúc và xuất ra danh sách "Quy tắc nghiệp vụ (Business Rules)" chuẩn hóa theo định dạng SRS để bộ phận Phát triển (Dev) có căn cứ thực hiện bản vá (Hotfix) cho module này.

Constraints: Các quy tắc nghiệp vụ phải được viết rõ ràng, có mã định danh (Rule ID) cụ thể, phân tách điều kiện biên rõ ràng và có thông báo lỗi (Error Message) tương ứng cho từng trường hợp thất bại. Định dạng kết quả bằng Markdown. 2. Danh sách Business Rules tích hợp vá lỗi logic (Phần nộp thứ hai)
Markdown

## KẾT QUẢ PHÂN TÍCH CODE & DANH SÁCH QUY TẮC NGHIỆP VỤ (BUSINESS RULES) - MODULE CART

### I. Các lỗ hổng logic phát hiện trong code hiện tại

1. **Thiếu kiểm tra số lượng hợp lệ (Validation Bypassed):** Tham số `quantity` nhận vào kiểu `int` nhưng không kiểm tra điều kiện lớn hơn 0. Người dùng có thể truyền vào số âm (ví dụ: `-5`), dẫn đến việc giảm số lượng giỏ hàng bất hợp pháp hoặc lỗi logic hiển thị.
2. **Thiếu kiểm tra tồn kho (Inventory Over-ordering):** Code chỉ kiểm tra sản phẩm có tồn tại hay không (`productRepository.findById`), hoàn toàn bỏ qua việc kiểm tra xem số lượng yêu cầu thêm (`quantity`) + số lượng đã có trong giỏ (`item.getQuantity()`) có vượt quá số lượng hàng tồn kho thực tế trong kho hay không. Điều này dẫn đến nguy cơ bán quá mức (Overselling).

---

### II. Danh sách Quy tắc nghiệp vụ (Business Rules) chuẩn SRS

| Rule ID         | Tên quy tắc                            | Mô tả chi tiết / Điều kiện kiểm tra                                                                                                                                                       | Hành động hệ thống & Mã lỗi (nếu có)                                                                                                                                                                             |
| :-------------- | :------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **BR-CART-001** | Kiểm tra tính tồn tại của Sản phẩm     | Trước khi thực hiện bất kỳ thao tác nào với giỏ hàng, hệ thống phải xác thực `productId` có tồn tại và đang ở trạng thái kích hoạt (Active) trong hệ thống hay không.                     | Nếu không tồn tại: Trả về lỗi `404 Not Found`. <br>Thông báo: _"Sản phẩm không tồn tại hoặc đã ngừng kinh doanh."_                                                                                               |
| **BR-CART-002** | Xác thực số lượng đầu vào              | Tham số số lượng yêu cầu thêm (`quantity`) bắt buộc phải là một số nguyên dương lớn hơn 0 (`quantity > 0`).                                                                               | Nếu `quantity <= 0`: Chặn request, trả về mã lỗi `400 Bad Request`. <br>Thông báo: _"Số lượng sản phẩm thêm vào giỏ hàng phải lớn hơn 0."_                                                                       |
| **BR-CART-003** | Kiểm tra giới hạn Tồn kho (Inventory)  | Tổng số lượng sản phẩm sau khi thêm trong giỏ hàng (`Current_Cart_Qty` + `Requested_Qty`) không được vượt quá số lượng tồn kho khả dụng hiện tại của sản phẩm đó (`Available_Inventory`). | Nếu vượt quá tồn kho: Chặn request, trả về lỗi `400 Bad Request` (Mã: `INSUFFICIENT_INVENTORY`). <br>Thông báo: _"Số lượng yêu cầu vượt quá số lượng hàng còn lại trong kho (Tối đa khả dụng: [Số_lượng_tồn])."_ |
| **BR-CART-004** | Giới hạn số lượng tối đa trên mỗi Item | Để tránh hành vi phá hoại hoặc spam, tổng số lượng của một mặt hàng cụ thể trong giỏ hàng của một người dùng không được phép vượt quá 99 sản phẩm (hoặc cấu hình Max_Qty quy định).       | Nếu vượt ngưỡng: Trả về lỗi `400 Bad Request`. <br>Thông báo: _"Bạn chỉ được phép mua tối đa 99 sản phẩm cho mỗi mặt hàng trong giỏ."_                                                                           |
| **BR-CART-005** | Tính nhất quán của Dữ liệu (Atomicity) | Toàn bộ                                                                                                                                                                                   |
