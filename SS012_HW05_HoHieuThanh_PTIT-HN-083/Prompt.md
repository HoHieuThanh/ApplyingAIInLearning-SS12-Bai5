### PROMPT 1: Đánh giá Code Smell & Thực hiện Refactor mã nguồn

```markdown
Đóng vai một Principal Engineer / Chuyên gia Review Code có 12 năm kinh nghiệm trong các dự án Ngân hàng số quy mô lớn. Bạn là người theo chủ nghĩa hoàn hảo về Clean Code, Design Patterns và các nguyên lý SOLID.

Dựa trên cấu trúc API "Đăng ký mở tài khoản cơ bản" từ Bài 03, hãy thực hiện hai nhiệm vụ sau:

Nhiệm vụ 1: Phân tích Code Smell & Technical Debt
Hãy chỉ ra ít nhất 3 điểm hạn chế (Code Smell, Vi phạm SOLID, thiếu Logging, hoặc xử lý ngoại lệ rải rác) của kiến trúc cũ khiến hệ thống khó mở rộng hoặc vận hành trên Production.

Nhiệm vụ 2: Tiến hành Refactor mã nguồn nâng cao
Hãy viết lại mã nguồn chi tiết cho các thành phần sau (Yêu cầu viết code chạy được, KHÔNG viết mã giả/placeholder):

1. `com.abcbank.ekyc.exception.ErrorResponse`: DTO chuẩn hóa cấu trúc lỗi trả về cho Client (gồm: timestamp, status, error_code, message, details).
2. `com.abcbank.ekyc.exception.GlobalExceptionHandler`: Sử dụng `@RestControllerAdvice` để bắt và xử lý tập trung tất cả các ngoại lệ:
   - `MethodArgumentNotValidException` (Lỗi validation đầu vào từ `@Valid`).
   - Các Custom Business Exception (ví dụ: `DuplicateResourceException`).
   - `Exception` chung (Lỗi hệ thống 500).
3. `com.abcbank.ekyc.exception.DuplicateResourceException`: Custom Runtime Exception cho trường hợp trùng Email/CCCD.
4. `com.abcbank.ekyc.service.impl.AccountServiceImpl`: Phiên bản refactor đã được tích hợp:
   - Annotation `@Slf4j` (SLF4J) để ghi log rõ ràng tại các điểm: [INFO] Bắt đầu xử lý request, [WARN] Khi phát hiện trùng lặp dữ liệu, [INFO] Khi lưu DB thành công và cấp số tài khoản.
   - Tuân thủ nguyên lý Single Responsibility Principle (SRP) - đẩy toàn bộ việc validate định dạng cho Jakarta Validation xử lý, Service chỉ tập trung vào Logic nghiệp vụ ngân hàng.

Yêu cầu kỹ thuật: Code sạch, áp dụng đúng cấu trúc Spring Boot hiện đại, có comment tiếng Việt ở những đoạn xử lý nâng cao.

```

---

### PROMPT 2: Lập bảng đối chiếu "Trước vs Sau Refactor"


```markdown
Với vai trò là Tech Lead, hãy lập một bảng tóm tắt chi tiết so sánh "Mã nguồn trước Refactor (Bài 03) vs Sau Refactor (Bài 05)" để tôi đưa vào báo cáo nghiệm thu nộp cho Ban Giám Đốc/Giảng viên.

Bảng so sánh cần phân tích dựa trên các tiêu chí sau:
1. Cơ chế quản lý lỗi (Exception Handling)
2. Việc phân tách trách nhiệm (SOLID - Single Responsibility)
3. Khả năng truy vết hệ thống (Logging & Traceability)
4. Cấu trúc dữ liệu trả về khi lỗi (API Response Uniformity)

Mỗi tiêu chí cần chỉ rõ: Trạng thái trước khi refactor bị vấn đề gì, trạng thái sau khi refactor đã được giải quyết ra sao, và lợi ích thực tế đem lại cho dự án là gì. Hãy trình bày dưới dạng bảng Markdown trực quan, ngắn gọn nhưng mang đậm tư duy kiến trúc phần mềm.

```

