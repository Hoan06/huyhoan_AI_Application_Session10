I. Thiết kế luồng nghiệp vụ (Input / Output / Sơ đồ ASCII)
Tên tính năng: Gợi ý sản phẩm thông minh (AI Product Recommendation)

Mô tả: Hệ thống tự động hiển thị danh sách các sản phẩm liên quan khi người dùng đang xem một sản phẩm cụ thể, kết hợp với lịch sử mua hàng trước đó của họ để cá nhân hóa kết quả.

Dữ liệu đầu vào (Input):

current_product_id (Sản phẩm đang xem)

current_category_id (Danh mục của sản phẩm hiện tại)

user_id (Định danh người dùng nếu đã đăng nhập)

purchase_history (Danh sách các product_id đã mua trong 30 ngày gần nhất)

Dữ liệu đầu ra (Output):

Danh sách gồm tối đa 6 đối tượng sản phẩm gợi ý (recommended_products), mỗi đối tượng bao gồm: id, name, thumbnail, price, sale_price, score (điểm gợi ý).

Sơ đồ luồng xử lý dữ liệu (ASCII Diagram)
Plaintext
[Người dùng xem Sản phẩm]
│
▼
┌──────────────┐ Đọc ┌────────────────────┐
│ Guai-api │ ─────────────> │ - Lịch sử mua hàng │
└──────────────┘ │ - Danh mục sản phẩm│
│ └────────────────────┘
│ Gửi Input (Product_id, User_id, Category_id)
▼
┌──────────────┐
│ Recommendation│ ──> [Thuật toán lọc cộng tác & Liên quan]
│ Engine │
└──────────────┘
│
▼ Phản hồi danh sách (Max 6 Products)
┌──────────────┐
│ Giao diện UI │ ──> hiển thị khối "Sản phẩm dành cho bạn"
└──────────────┘
II. Thiết kế Workflow/Mega-Prompt đã sử dụng
Plaintext
Role: Bạn là một Chuyên viên Phân tích Hệ thống (System Analyst) cấp cao phục vụ cho dự án thương mại điện tử Shop AI.

Context: Khách hàng đưa ra một yêu cầu thô sơ bằng lời nói như sau: "Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."

Task: Hãy chuyển đổi yêu cầu thô trên thành một tài liệu đặc tả hệ thống SRS hoàn chỉnh và chuyên nghiệp.

Constraints: Tài liệu cấu trúc bằng Markdown phải bao gồm đầy đủ 3 phần sau:

1. Use Case Description (Mô tả ca sử dụng): Tên use case, Actor, Pre-conditions, Post-conditions, Main flow (Luồng chính), và Alternative flow (Luồng thay thế khi người dùng chưa đăng nhập/không có lịch sử mua hàng).
2. Functional Requirements (Yêu cầu chức năng): Liệt kê các yêu cầu chi tiết đối với hệ thống khi xử lý, tính toán điểm gợi ý và hiển thị dữ liệu lên giao diện UI.
3. Data Dictionary sơ bộ (Từ điển dữ liệu): Liệt kê các trường thông tin đầu vào (Input) và đầu ra (Output) của API gợi ý này kèm kiểu dữ liệu và mô tả chi tiết.
   III. Minh chứng thực tế (Text log kết quả từ AI)
   Markdown

# TÀI LIỆU ĐẶC TẢ YÊU CẦU (SRS) - MODULE: GỢI Ý SẢN PHẨM THÔNG MINH

## 1. Use Case Description: Xem gợi ý sản phẩm cá nhân hóa

- **Mã định danh:** UC-RECOMMEND-01
- **Tác nhân (Actor):** Người dùng (Khách vãng lai hoặc Thành viên đã đăng nhập).
- **Tiền điều kiện (Pre-conditions):** Người dùng đang truy cập vào trang chi tiết của một sản phẩm bất kỳ (`Product Detail Page`).
- **Hậu điều kiện (Post-conditions):** Khối "Sản phẩm liên quan dành cho bạn" được hiển thị ở phía dưới thông tin sản phẩm chính.
- **Luồng xử lý chính (Main Flow - Người dùng đã đăng nhập):**
  1. Người dùng nhấn xem chi tiết sản phẩm A.
  2. Hệ thống nhận diện `user_id` và truy vấn dữ liệu lịch sử mua hàng (`purchase_history`) trong 30 ngày qua của người dùng đó.
  3. Hệ thống gửi `product_id` hiện tại, `category_id` và `purchase_history` vào Engine gợi ý.
  4. Engine tính toán trọng số: Ưu tiên sản phẩm cùng danh mục nhưng chưa mua > sản phẩm hay mua kèm với sản phẩm A > sản phẩm dựa trên hành vi người dùng tương đồng.
  5. Hệ thống trả về danh sách 6 sản phẩm có điểm gợi ý cao nhất và render lên giao diện UI.
- **Luồng thay thế (Alternative Flow - Người dùng chưa đăng nhập hoặc không có lịch sử mua hàng):**
  - Tại bước 2, nếu hệ thống không tìm thấy `user_id` hoặc mảng dữ liệu lịch sử mua hàng rỗng: Hệ thống sẽ tự động chuyển sang chế độ gợi ý mặc định: Lọc các sản phẩm bán chạy nhất (Best Sellers) thuộc cùng danh mục (`category_id`) với sản phẩm đang xem.

## 2. Functional Requirements (Yêu cầu chức năng)

- **FR-REC-001:** Hệ thống bắt buộc phải ẩn/loại bỏ các sản phẩm đã hết hàng trong kho (`Inventory Qty = 0`) ra khỏi danh sách gợi ý.
- **FR-REC-002:** Không được phép gợi ý lại chính sản phẩm người dùng đang xem (`recommended_product_id != current_product_id`).
- **FR-REC-003:** Thời gian xử lý tính toán và trả về kết quả của API gợi ý sản phẩm không được vượt quá 250ms để tránh làm chậm tốc độ tải trang chi tiết sản phẩm.
- **FR-REC-004:** Giao diện hiển thị danh sách gợi ý phải hỗ trợ thanh trượt (carousel hoặc slider) mượt mà trên cả thiết bị di động (Mobile) và máy tính (Desktop).

## 3. Data Dictionary sơ bộ (Từ điển dữ liệu API)

### Dữ liệu đầu vào (Request Payload)

| Trường dữ liệu       | Kiểu dữ liệu | Bắt buộc | Mô tả                                          |
| :------------------- | :----------- | :------- | :--------------------------------------------- |
| `current_product_id` | Long         | Có       | ID của sản phẩm người dùng đang xem            |
| `category_id`        | Long         | Có       | ID danh mục của sản phẩm hiện tại              |
| `user_id`            | Long         | Không    | ID của người dùng (nếu đã thực hiện đăng nhập) |

### Dữ liệu đầu ra (Response Body)

| Trường dữ liệu         | Kiểu dữ liệu   | Mô tả                                              |
| :--------------------- | :------------- | :------------------------------------------------- |
| `recommended_products` | Array [Object] | Danh sách mảng chứa tối đa 6 sản phẩm được đề xuất |
| ├─ `product_id`        | Long           | ID của sản phẩm được gợi ý                         |
| ├─ `product_name`      | String         | Tên sản phẩm hiển thị                              |
| ├─ `price`             | Double         | Giá gốc của sản phẩm                               |
| ├─ `sale_price`        | Double         | Giá khuyến mãi sau giảm (nếu có)                   |
| ├─ `image_url`         | String         | Đường dẫn ảnh đại diện sản phẩm                    |
| ├─ `recommend_score`   | Float          | Điểm số đánh giá mức độ                            |
