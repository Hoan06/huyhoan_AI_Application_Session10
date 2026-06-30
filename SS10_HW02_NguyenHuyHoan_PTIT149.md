1. Nội dung Prompt tối ưu (Nộp vào phần khối code block thứ nhất)
   Plaintext
   Role: Bạn là một Chuyên viên Phân tích Hệ thống (System Analyst) dày dặn kinh nghiệm, chuyên thiết kế tài liệu đặc tả yêu cầu phần mềm (SRS).

Objective: Hãy viết lại tài liệu Yêu cầu chức năng (Functional Requirements) chi tiết cho module "Đăng nhập" của dự án hệ thống thương mại điện tử Shop AI.

Context: Hệ thống sử dụng chuẩn bảo mật JWT (JSON Web Token) để xác thực và áp dụng phân quyền dựa trên vai trò RBAC (Role-Based Access Control).

Constraints: Tài liệu phải đặc tả rõ ràng luồng xử lý chính (Main flow) và bắt buộc phải xử lý triệt để 3 trường hợp ngoại lệ (Edge Cases) sau:

1. Người dùng nhập sai mật khẩu quá 5 lần: Hệ thống phải tự động khóa tài khoản tạm thời trong 15 phút, ghi nhận log và gửi email cảnh báo bảo mật.
2. Token JWT hết hạn (expired) trong lúc phiên làm việc đang diễn ra: Hệ thống không được gây gián đoạn trải nghiệm đột ngột, cần mô tả cơ chế sử dụng Refresh Token để lấy Access Token mới một cách tự động (Silent Refresh). Nếu Refresh Token cũng hết hạn, điều hướng về trang Login kèm thông báo.
3. Tài khoản người dùng ở trạng thái khóa (Inactive) nhưng cố tình thực hiện đăng nhập: Hệ thống từ chối xác thực ngay từ bước kiểm tra trạng thái, trả về mã lỗi thích hợp kèm thông báo "Tài khoản của bạn đã bị khóa, vui lòng liên hệ quản trị viên".

Formatting: Kết quả xuất ra định dạng Markdown rõ ràng, phân chia bố cục gồm: 1. Tổng quan chức năng, 2. Luồng xử lý chính (Main Flow), 3. Xử lý ngoại lệ (Alternative/Exception Flows) cho 3 trường hợp trên. 2. Tài liệu Functional Requirements do AI sinh ra (Nộp vào phần khối code block thứ hai)
Markdown

# ĐẶC TẢ YÊU CẦU CHỨC NĂNG: MODULE ĐĂNG NHẬP (SHOP AI)

## 1. Tổng quan chức năng

Module Đăng nhập hệ thống Shop AI cho phép người dùng xác thực danh tính vào hệ thống bằng Email/Số điện thoại và Mật khẩu. Hệ thống áp dụng cơ chế bảo mật JWT để quản lý phiên làm việc và RBAC để phân quyền truy cập tài nguyên dựa trên vai trò (Admin, Vendor, Customer).

## 2. Luồng xử lý chính (Main Flow)

- **Bước 1:** Người dùng truy cập trang Đăng nhập và điền thông tin (Email/Mật khẩu).
- **Bước 2:** Người dùng nhấn nút "Đăng nhập". Hệ thống gửi request chứa thông tin đăng nhập lên server qua giao thức HTTPS bảo mật.
- **Bước 3:** Hệ thống kiểm tra tài khoản, mã hóa mật khẩu để đối chiếu với cơ sở dữ liệu.
- **Bước 4:** Xác thực thành công. Hệ thống kiểm tra vai trò (Role) của người dùng để gán quyền (RBAC).
- **Bước 5:** Server sinh ra cặp mã token gồm `Access Token` (thời hạn ngắn) và `Refresh Token` (thời hạn dài), lưu trữ an toàn và trả về phía Client.
- **Bước 6:** Hệ thống điều hướng người dùng vào trang Dashboard tương ứng với vai trò của họ.

## 3. Xử lý ngoại lệ (Exception Flows)

### Ngoại lệ 1: Người dùng nhập sai mật khẩu quá 5 lần liên tiếp

- **Điều kiện kích hoạt:** Hệ thống ghi nhận số lần đăng nhập thất bại liên tiếp của một tài khoản đạt mức 5 lần.
- **Luồng xử lý:**
  1. Hệ thống ngay lập tức chuyển trạng thái tài khoản sang "Tạm khóa" trong vòng 15 phút.
  2. Từ chối mọi yêu cầu đăng nhập tiếp theo từ tài khoản này trong thời gian khóa, hiển thị thông báo: _"Tài khoản của bạn tạm thời bị khóa 15 phút do nhập sai mật khẩu quá số lần quy định."_
  3. Hệ thống tạo mã Log bảo mật (Security Log) ghi nhận IP và thời gian thực hiện.
  4. Tự động gửi một email cảnh báo bảo mật đến email đăng ký của người dùng để thông báo về hoạt động bất thường.

### Ngoại lệ 2: Token JWT hết hạn khi phiên làm việc đang diễn ra

- **Điều kiện kích hoạt:** `Access Token` đính kèm trong header của API request gửi lên Server được xác định là đã hết hạn (Expired Token).
- **Luồng xử lý:**
  1. Server trả về mã lỗi xác thực hệ thống (ví dụ: `401 Unauthorized` kèm mã lỗi cụ thể `TOKEN_EXPIRED`).
  2. Phía Client (Frontend) bắt được mã lỗi này, lập tức kích hoạt cơ chế chạy ngầm (Silent Refresh): gửi một request chứa `Refresh Token` lên endpoint cấp lại token.
  3. **Trường hợp Refresh Token hợp lệ:** Server sinh một `Access Token` mới gửi về Client. Client lưu token mới và tự động thực hiện lại request API bị lỗi trước đó. Trải nghiệm người dùng không bị gián đoạn.
  4. **Trường hợp Refresh Token cũng hết hạn/không hợp lệ:** Hệ thống xóa toàn bộ token cũ lưu ở Client, điều hướng người dùng về trang Đăng nhập và hiển thị thông báo: _"Phiên làm việc đã hết hạn, vui lòng đăng nhập lại."_

### Ngoại lệ 3: Tài khoản ở trạng thái khóa (Inactive) cố tình đăng nhập

- **Điều kiện kích hoạt:** Tài khoản tồn tại trong hệ thống nhưng đang có cờ trạng thái là `Status = Inactive` hoặc `Suspended`.
- **Luồng xử lý:**
  1. Sau khi người dùng điền đúng thông tin đăng nhập, hệ thống thực hiện bước kiểm tra trạng thái tài khoản trước khi sinh JWT Token.
  2. Hệ thống phát hiện tài khoản đang bị khóa, lập tức chặn quy trình đăng nhập và từ chối cấp Token.
  3. Trả về Response chứa mã lỗi và hiển thị thông báo
