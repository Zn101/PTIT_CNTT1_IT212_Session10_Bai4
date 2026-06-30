---

# BÀI 4: Xây Dựng Yêu Cầu Phi Chức Năng - NFR (Dạng Tối ưu)

### 1. Nội dung Prompt thiết kế cho Antigravity

Dưới đây là prompt được thiết kế theo cấu trúc 5 thành phần nhằm định hướng AI sinh ra các NFR sát với thực tế kỹ thuật và bối cảnh tải cao (High Traffic):

> **[Role]** Hãy đóng vai trò là một System Architect và Performance Engineer.
> **[Goal]** Nhiệm vụ của bạn là soạn thảo tài liệu Đặc tả Yêu cầu Phi chức năng (Non-Functional Requirements - NFR) cho hệ thống `Guai-api` của dự án Shop AI.
> **[Context]** Hệ thống đang chuẩn bị hạ tầng để đáp ứng các sự kiện Mega Sale (traffic tăng đột biến). Các nút thắt cổ chai (bottleneck) thường nằm ở việc tìm kiếm sản phẩm, tải cơ sở dữ liệu và quá trình xác thực.
> **[Constraints]** Bỏ qua các NFR chung chung. Hãy tập trung phân tích sâu và đưa ra chỉ tiêu kỹ thuật rõ ràng (dựa trên con số thực tế) cho 3 khía cạnh cốt lõi sau:
> 1. **Thời gian phản hồi (Response Time):** Đặt ra giới hạn tối đa cho các endpoint tra cứu/tìm kiếm sản phẩm (P95 hoặc P99).
> 2. **Hiệu suất cơ sở dữ liệu MySQL:** Đặt tiêu chuẩn cho thời gian thực thi truy vấn (Query Latency) dưới tải cao và BẮT BUỘC đề xuất một chiến lược Indexing (chỉ mục) cụ thể để đạt được hiệu suất đó.
> 3. **Độ trễ và an toàn bảo mật JWT:** Giới hạn thời gian (ms) trễ tối đa do màng lọc JWT Filter gây ra trên mỗi request. Xác định các ràng buộc an toàn về thuật toán mã hóa và chiến lược vòng đời Token (Access/Refresh Token).
> **[Format]** Trình bày kết quả duy nhất dưới dạng một Bảng Markdown (Markdown Table) với các cột: Mã NFR, Khía cạnh, Yêu cầu đo lường cụ thể, và Giải pháp kiến trúc đề xuất.

---

### 2. Bảng tài liệu NFR do AI sinh ra (Kết quả chạy thực tế)

Dưới đây là bảng Yêu cầu Phi chức năng được AI sinh ra dựa trên các ràng buộc kỹ thuật khắt khe từ Prompt:

| Mã NFR | Khía cạnh | Yêu cầu đo lường cụ thể (Metrics) | Giải pháp kiến trúc đề xuất (Architecture Strategy) |
| :--- | :--- | :--- | :--- |
| **NFR-PERF-01** | **Thời gian phản hồi (Product Search)** | - 95% (P95) các request tra cứu danh mục và chi tiết sản phẩm phải trả về kết quả dưới **200ms**.<br>- 99% (P99) không vượt quá **500ms** dưới mức tải 10,000 Concurrent Users. | - Ứng dụng Redis Cache In-memory để lưu trữ thông tin sản phẩm "Hot".<br>- Phân trang (Pagination) bắt buộc ở mọi API list.<br>- Tích hợp Elasticsearch cho các câu truy vấn text phức tạp thay vì dùng lệnh `LIKE` trong SQL. |
| **NFR-DB-01** | **Hiệu suất MySQL & Indexing** | - Thời gian thực thi (Query Execution Time) của các tác vụ Read/Select phải dưới **50ms**.<br>- Tỷ lệ Cache Hit Rate của DB Engine > 80%.<br>- Không có truy vấn nào khóa bảng (Table Lock) vượt quá 1 giây. | **Chiến lược Indexing:**<br>1. *B-Tree Index:* Đánh chỉ mục đơn trên cột `product_id`, `category_id`.<br>2. *Composite Index (Chỉ mục kết hợp):* Tạo index trên `(status, created_at)` để tối ưu các bộ lọc lấy sản phẩm mới đang active.<br>3. *Covering Index:* Chọn các cột Index bao phủ luôn kết quả SELECT để giảm I/O disk. |
| **NFR-SEC-01** | **Bảo mật JWT (Security)** | - Sử dụng thuật toán ký phi đối xứng **RS256** (RSA Signature) thay vì HS256 để tăng tính an toàn giữa Auth Service và Resource Service.<br>- **Access Token** có tuổi thọ tối đa **15 phút**.<br>- **Refresh Token** phải được lưu trữ trong HttpOnly Cookie để chống tấn công XSS. | - Thiết lập cơ chế xoay vòng khóa (Key Rotation) tự động mỗi 30 ngày.<br>- Sử dụng Redis làm *Blacklist* để vô hiệu hóa Token ngay lập tức khi người dùng Log-out hoặc bị khóa tài khoản trước khi Token tự hết hạn. |
| **NFR-SEC-02** | **Độ trễ xác thực (JWT Latency)** | - Màng lọc bảo mật (JWT Authentication Filter) không được làm tăng quá **20ms** độ trễ trên mỗi HTTP Request. | - Cache Public Key trên RAM của các Gateway/Service nội bộ để verify Token (không gọi DB hay API cấp key cho mỗi request).<br>- Tối ưu hóa logic phân tích chuỗi Base64 của Token. |