## NHIỆM VỤ 1: PHÂN TÍCH CODE SMELL & TECHNICAL DEBT

### 1. Lạm dụng Ngoại lệ Chung (`IllegalArgumentException`)

* **Hạn chế:** Lớp `AccountServiceImpl` cũ đang sử dụng trực tiếp ngoại lệ mặc định của Java là `IllegalArgumentException` để báo lỗi trùng lặp CCCD hoặc Email.
* **Hệ quả:** Vi phạm nguyên lý **Clean Code** về tính tường minh. Tầng Controller hoặc hệ thống Monitoring không thể phân biệt được đâu là lỗi do Client truyền sai cấu trúc dữ liệu thô (HTTP 400), đâu là lỗi do xung đột dữ liệu nghiệp vụ trong cơ sở dữ liệu (HTTP 409).



### 2. Thiếu Hạ tầng Giám sát Vận hành (No Logging)

* **Hạn chế:** Hệ thống xử lý luồng đăng ký tiền tệ nhưng hoàn toàn không ghi nhận vết log (System Logs).
* **Hệ quả:** Khi hệ thống Production xảy ra lỗi (như va chạm số tài khoản, lỗi kết nối DB, hoặc có dấu hiệu tấn công thử dò CCCD), đội ngũ DevOps và SRE sẽ hoàn toàn "mù thông tin" (Blind Spot), không có manh mối để tra soát (Audit Trail) và xử lý sự cố.

### 3. Xử lý Lỗi Phân tán và Sai lệch Định dạng Trả về

* **Hạn chế:** Mã nguồn cũ chưa có cơ chế kiểm soát lỗi tập trung (`@RestControllerAdvice`). Lỗi từ thư viện Validation sẽ trả về cấu trúc thô của Spring Boot (đầy rẫy thông tin kỹ thuật dư thừa), trong khi lỗi nghiệp vụ lại ném ra chuỗi văn bản đơn thuần.
* **Hệ quả:** Vi phạm nguyên lý nhất quán (Consistency) trong thiết kế FinTech API. Đối tác Frontend hoặc Mobile App không thể xây dựng một bộ Parser chuẩn hóa để bắt lỗi, dẫn đến trải nghiệm người dùng (UX) kém khi gặp sự cố kỹ thuật.

---

## NHIỆM VỤ 2: TIẾN HÀNH REFACTOR MÃ NGUỒN NÂNG CAO

Tôi tiến hành tái cấu trúc hệ thống bằng cách áp dụng **Global Exception Handling** và tích hợp bộ ghi log **SLF4J (@Slf4j)** theo kiến trúc Spring Boot hiện đại.

### 1. `com.abcbank.ekyc.exception.DuplicateResourceException`

```java
package com.abcbank.ekyc.exception;

/**
 * Ngoại lệ tùy chỉnh biểu diễn lỗi xung đột/trùng lặp tài nguyên tài chính (Email, Số CCCD).
 * Giúp phân tách rõ ràng lỗi nghiệp vụ với lỗi định dạng đầu vào.
 */
public class DuplicateResourceException extends RuntimeException {
    
    private final String errorCode;

    public DuplicateResourceException(String message, String errorCode) {
        super(message);
        this.errorCode = errorCode;
    }

    public String getErrorCode() {
        return errorCode;
    }
}

```

### 2. `com.abcbank.ekyc.exception.ErrorResponse`

```java
package com.abcbank.ekyc.exception;

import com.fasterxml.jackson.annotation.JsonProperty;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;
import java.time.LocalDateTime;
import java.util.Map;

/**
 * DTO chuẩn hóa cấu trúc phản hồi lỗi toàn hệ thống của ABC Bank.
 * Đảm bảo Frontend luôn nhận được một cấu trúc JSON nhất quán khi có sự cố phát sinh.
 */
@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class ErrorResponse {

    @JsonProperty("timestamp")
    private LocalDateTime timestamp;

    @JsonProperty("status")
    private int status;

    @JsonProperty("error_code")
    private String errorCode;

    @JsonProperty("message")
    private String message;

    /**
     * Chứa chi tiết các lỗi (đặc biệt hữu ích khi dùng cho lỗi Validation nhiều trường cùng lúc).
     */
    @JsonProperty("details")
    private Map<String, String> details;
}

```

### 3. `com.abcbank.ekyc.exception.GlobalExceptionHandler`

```java
package com.abcbank.ekyc.exception;

import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.validation.FieldError;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

import java.time.LocalDateTime;
import java.util.HashMap;
import java.util.Map;

/**
 * Bộ xử lý ngoại lệ tập trung (AOP) cho toàn bộ phân hệ eKYC.
 * Đóng vai trò bộ lọc cuối cùng chặn và chuyển đổi các lỗi kỹ thuật thành ErrorResponse DTO chuẩn hóa.
 */
@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {

    /**
     * Bắt lỗi Validation đầu vào từ các annotation @Valid (@NotBlank, @Email, @Pattern)[cite: 1].
     */
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidationExceptions(MethodArgumentNotValidException ex) {
        Map<String, String> errors = new HashMap<>();
        
        // Trích xuất chi tiết từng trường bị lỗi định dạng
        ex.getBindingResult().getAllErrors().forEach((error) -> {
            String fieldName = ((FieldError) error).getField();
            String errorMessage = error.getDefaultMessage();
            errors.put(fieldName, errorMessage);
        });

        log.warn("[VALIDATION_FAILED] Phát hiện dữ liệu đầu vào không hợp lệ từ Client: {}", errors);

        ErrorResponse errorResponse = ErrorResponse.builder()
                .timestamp(LocalDateTime.now())
                .status(HttpStatus.BAD_MB_REQUEST.value()) // HTTP 400
                .errorCode("ERR_VAL_001")
                .message("Dữ liệu yêu cầu không vượt qua được bộ lọc định dạng thô.")
                .details(errors)
                .build();

        return new ResponseEntity<>(errorResponse, HttpStatus.BAD_REQUEST);
    }

    /**
     * Bắt lỗi trùng lặp dữ liệu nghiệp vụ (CCCD/Email) đã tồn tại trong Database[cite: 1].
     */
    @ExceptionHandler(DuplicateResourceException.class)
    public ResponseEntity<ErrorResponse> handleDuplicateResourceException(DuplicateResourceException ex) {
        log.warn("[DUPLICATE_CONFLICT] Vi phạm ràng buộc độc bản nghiệp vụ: Code={}, Message={}", ex.getErrorCode(), ex.getMessage());

        ErrorResponse errorResponse = ErrorResponse.builder()
                .timestamp(LocalDateTime.now())
                .status(HttpStatus.CONFLICT.value()) // HTTP 409 chuẩn FinTech[cite: 1]
                .errorCode(ex.getErrorCode())
                .message(ex.getMessage())
                .details(null)
                .build();

        return new ResponseEntity<>(errorResponse, HttpStatus.CONFLICT);
    }

    /**
     * Bắt tất cả các lỗi hệ thống không lường trước được (Lỗi NullPointer, lỗi kết nối DB, sập hạ tầng).
     * Ngăn chặn việc lộ thông tin nhạy cảm của hệ thống (Stacktrace) ra ngoài.
     */
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGlobalException(Exception ex) {
        // Ghi log mức độ ERROR kèm đầy đủ Stacktrace phục vụ điều tra, tra soát sâu
        log.error("[SYSTEM_CRITICAL_ERROR] Sự cố nghiêm trọng chưa được phân loại phát sinh trên hệ thống: ", ex);

        ErrorResponse errorResponse = ErrorResponse.builder()
                .timestamp(LocalDateTime.now())
                .status(HttpStatus.INTERNAL_SERVER_ERROR.value()) // HTTP 500
                .errorCode("ERR_SYS_500")
                .message("Hệ thống ngân hàng đang gặp sự cố gián đoạn tạm thời. Vui lòng thử lại sau.")
                .details(null)
                .build();

        return new ResponseEntity<>(errorResponse, HttpStatus.INTERNAL_SERVER_ERROR);
    }
}

```

### 4. `com.abcbank.ekyc.service.impl.AccountServiceImpl` (Refactored)

```java
package com.abcbank.ekyc.service.impl;

import com.abcbank.ekyc.dto.RegisterRequest;
import com.abcbank.ekyc.dto.RegisterResponse;
import com.abcbank.ekyc.entity.CustomerAccount;
import com.abcbank.ekyc.enums.AccountStatus;
import com.abcbank.ekyc.exception.DuplicateResourceException;
import com.abcbank.ekyc.repository.CustomerAccountRepository;
import com.abcbank.ekyc.service.AccountService;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.security.SecureRandom;

/**
 * Phiên bản hoàn chỉnh của dịch vụ quản lý tài khoản eKYC.
 * Đã refactor tuân thủ nguyên lý Single Responsibility Principle (SRP) và bổ sung truy vết logs nâng cao.
 */
@Service
@Slf4j
public class AccountServiceImpl implements AccountService {

    private final CustomerAccountRepository accountRepository;
    private final SecureRandom secureRandom = new SecureRandom();

    public AccountServiceImpl(CustomerAccountRepository accountRepository) {
        this.accountRepository = accountRepository;
    }

    @Override
    @Transactional
    public RegisterResponse registerBasicAccount(RegisterRequest request) {
        // [INFO] Đánh dấu điểm bắt đầu tiếp nhận xử lý yêu cầu, ghi log an toàn (Ẩn các chữ số giữa của CCCD/Phone nếu cần bảo mật)
        log.info("[ACCOUNT_REG_START] Tiếp nhận yêu cầu mở tài khoản cơ bản cho khách hàng: [{}], Email: [{}]", 
                request.getFullName().toUpperCase(), request.getEmail());

        // Tuân thủ SRP: Việc kiểm tra chuỗi rỗng, cấu trúc Regex Email/Phone/CCCD đã được đẩy toàn bộ 
        // cho bộ lọc Jakarta Validation ở Controller đảm nhận[cite: 1]. Service chỉ tập trung đối soát logic DB.

        // Kiểm tra độc bản Số CCCD
        if (accountRepository.existsByCitizenId(request.getCitizenId())) {
            throw new DuplicateResourceException(
                    "Số CCCD đã tồn tại trên hệ thống ngân hàng.", 
                    "ERR_EKYC_DUPLICATE_CITIZEN_ID"
            );
        }

        // Kiểm tra độc bản Địa chỉ Email
        if (accountRepository.existsByEmail(request.getEmail())) {
            throw new DuplicateResourceException(
                    "Địa chỉ Email đã được sử dụng bởi một tài khoản khác.", 
                    "ERR_EKYC_DUPLICATE_EMAIL"
            );
        }

        // Thực thi thuật toán cấp số tài khoản ngẫu nhiên độc bản
        String uniqueAccountNumber = generateUniqueAccountNumber();

        // Ánh xạ dữ liệu sang Entity chuẩn bị ghi nhận vào lõi Core Banking
        CustomerAccount customerAccount = CustomerAccount.builder()
                .fullName(request.getFullName().toUpperCase().trim())
                .phone(request.getPhone())
                .email(request.getEmail().toLowerCase().trim())
                .citizenId(request.getCitizenId())
                .accountNumber(uniqueAccountNumber)
                .status(AccountStatus.PENDING_EKYC)
                .build();

        CustomerAccount savedAccount = accountRepository.save(customerAccount);
        
        // [INFO] Đánh dấu hoàn tất tác vụ ghi dữ liệu bền vững, phục vụ việc giám sát hiệu năng và đối soát
        log.info("[ACCOUNT_REG_SUCCESS] Khởi tạo tài khoản thành công. AccountId: [{}], Số TK: [{}], Trạng thái: [{}]", 
                savedAccount.getAccountId(), savedAccount.getAccountNumber(), savedAccount.getStatus());

        return RegisterResponse.builder()
                .accountId(savedAccount.getAccountId())
                .accountNumber(savedAccount.getAccountNumber())
                .status(savedAccount.getStatus())
                .build();
    }

    /**
     * Thuật toán sinh số tài khoản ngẫu nhiên gồm 10 chữ số bảo mật cao.
     */
    private String generateUniqueAccountNumber() {
        String accountNumber;
        boolean isDuplicate;
        int collisionCount = 0; // Đếm số lần va chạm mã số để giám sát tài nguyên hệ thống
        
        do {
            StringBuilder sb = new StringBuilder(10);
            sb.append(secureRandom.nextInt(9) + 1); 
            for (int i = 1; i < 10; i++) {
                sb.append(secureRandom.nextInt(10));
            }
            accountNumber = sb.toString();
            isDuplicate = accountRepository.existsByAccountNumber(accountNumber);
            
            if (isDuplicate) {
                collisionCount++;
                log.warn("[ACCOUNT_COLLISION] Số tài khoản [{}] bị trùng lặp hệ thống. Tiến hành sinh lại. Số lần va chạm trong phiên: {}", accountNumber, collisionCount);
            }
        } while (isDuplicate);

        return accountNumber;
    }
}

```

---