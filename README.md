# BÀI 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa

## 1. Đáp án lựa chọn
**Đáp án: Phương án B**

---

## 2. Phân tích lý do chọn Phương án B

Phương án B là tối ưu nhất vì tận dụng được sức mạnh đặc trưng của Antigravity (version 1.23+) trong session này:

- **Hiểu toàn bộ ngữ cảnh cùng lúc (Holistic Context):** Antigravity với khả năng index toàn bộ codebase, đọc được đồng thời Controller, Service, Repository và JWT Security Filter mà không bị mất kết nối logic giữa các thành phần. Toàn bộ luồng xử lý từ API `/api/v1/checkout` đến lớp bảo mật đều được AI phân tích trong một lần duy nhất.
- **Prompt được thiết kế chuẩn 5 thành phần:**
  - *Vai trò:* `Act as a System Analyst`
  - *Mục tiêu:* Tổng hợp logic nghiệp vụ thành bản đặc tả Use Case
  - *Ngữ cảnh:* Đọc toàn bộ luồng từ API endpoint `/api/v1/checkout` qua các service và filter bảo mật
  - *Ràng buộc:* Đầu ra phải theo chuẩn SRS format
  - *Định dạng:* Gồm Pre-conditions, Main flow, và Exceptions
- **Không bị mất ngữ cảnh (No Context Loss):** Antigravity duy trì toàn bộ workspace đã index, không cần copy-paste thủ công, không bị giới hạn cửa sổ ngữ cảnh.

---

## 3. Phân tích lỗ hổng của các phương án còn lại

### Phương án A — Nhược điểm nghiêm trọng về Context Loss
- Copilot Chat trong VSCode chỉ hiểu **đoạn code đang được bôi đen**, không có khả năng theo dõi luồng xử lý chạy xuyên suốt nhiều file.
- Khi chuyển sang file thứ hai, Copilot mất hoàn toàn ngữ cảnh của file thứ nhất. Người dùng phải tự tổng hợp thủ công, rủi ro bỏ sót logic nghiệp vụ quan trọng ở các lớp bảo mật (JWT Filter) là rất cao.
- Việc "tự tổng hợp lại thành tài liệu SRS" đòi hỏi hiểu biết chuyên sâu, loại bỏ lợi thế tự động hóa của AI.

### Phương án C — Rủi ro kỹ thuật và bảo mật
- **Giới hạn cửa sổ ngữ cảnh:** Nội dung 5 file Java copy thủ công có thể vượt quá token limit của ChatGPT/Gemini, khiến AI phân tích thiếu sót hoặc hallucinate ra logic không có trong code.
- **Rủi ro bảo mật:** Copy-paste mã nguồn có chứa thông tin cấu hình bảo mật (JWT secret key, config DB) lên giao diện web bên thứ ba vi phạm chính sách bảo mật nội bộ của nhiều tổ chức.
- **Mất ngữ cảnh liên kết:** ChatGPT không biết sự kết nối giữa các file (ví dụ: CartService gọi ProductRepository nào, JwtFilter áp dụng cho endpoint nào). Kết quả SRS sẽ thiếu tính liên kết và không chính xác.
