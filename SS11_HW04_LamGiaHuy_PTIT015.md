# Bài 4: Chiến Lược Sinh Dữ Liệu Giả Lập & Test Case

## 1. Mega-Prompt đã sử dụng

```text
[Vai trò] Hãy đóng vai một Senior QA Engineer chuyên nghiệp, am hiểu sâu sắc về kiểm thử tự động với Java.

[Mục tiêu] 
1. Sinh một bộ dữ liệu giả lập (Mock Data) chuẩn JSON gồm 5 kịch bản người dùng cho tính năng login: 
   (1) Thông tin đúng, 
   (2) Sai mật khẩu, 
   (3) Tài khoản bị khóa, 
   (4) Chuỗi chứa SQL Injection độc hại, 
   (5) Mật khẩu rỗng.
2. Viết mã nguồn JUnit 5 Test Case bằng Java để test phương thức `login(String username, String password)` của class `UserAuthentication`.

[Ngữ cảnh]
- Giả định class `UserAuthentication` có phương thức `login` nhận vào username và password, trả về boolean hoặc ném ra các loại Exception tương ứng.
- Cần mô phỏng việc đọc bộ dữ liệu JSON và nạp vào các test case.

[Ràng buộc]
- Code JUnit 5 phải sạch, sử dụng các annotation như @Test, @ParameterizedTest, @MethodSource.
- Tuân thủ nghiêm ngặt mô hình AAA (Arrange - Act - Assert).
- Mỗi test case phải có comment chú thích bằng tiếng Việt giải thích mục đích kiểm thử.

[Định dạng]
- Xuất dữ liệu giả lập trong 1 code block định dạng JSON.
- Xuất mã nguồn Unit Test trong 1 code block định dạng Java.
```

## 2. Mock Data (JSON)

```json
[
  {
    "scenario": "Đăng nhập thành công với thông tin hợp lệ",
    "username": "john_doe",
    "password": "ValidPassword123!",
    "expectedResult": "SUCCESS",
    "expectedException": null
  },
  {
    "scenario": "Đăng nhập thất bại do sai mật khẩu",
    "username": "john_doe",
    "password": "WrongPassword456!",
    "expectedResult": "FAILURE",
    "expectedException": "InvalidCredentialsException"
  },
  {
    "scenario": "Đăng nhập thất bại do tài khoản đã bị khóa",
    "username": "locked_user",
    "password": "ValidPassword123!",
    "expectedResult": "FAILURE",
    "expectedException": "AccountLockedException"
  },
  {
    "scenario": "Đăng nhập thất bại và phòng chống tấn công SQL Injection",
    "username": "admin' OR '1'='1",
    "password": "password",
    "expectedResult": "FAILURE",
    "expectedException": "InvalidCredentialsException"
  },
  {
    "scenario": "Đăng nhập thất bại do để trống mật khẩu",
    "username": "john_doe",
    "password": "",
    "expectedResult": "FAILURE",
    "expectedException": "IllegalArgumentException"
  }
]
```

## 3. Mã nguồn JUnit 5 (Java)

```java
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.MethodSource;

import java.util.stream.Stream;

import static org.junit.jupiter.api.Assertions.*;

public class UserAuthenticationTest {

    private UserAuthentication userAuthentication;

    @BeforeEach
    void setUp() {
        // Arrange (Chung): Khởi tạo đối tượng cần test trước mỗi test case
        userAuthentication = new UserAuthentication();
    }

    static Stream<LoginTestCase> provideLoginTestData() {
        return Stream.of(
            new LoginTestCase("Đăng nhập thành công với thông tin hợp lệ", "john_doe", "ValidPassword123!", "SUCCESS", null),
            new LoginTestCase("Đăng nhập thất bại do sai mật khẩu", "john_doe", "WrongPassword456!", "FAILURE", InvalidCredentialsException.class),
            new LoginTestCase("Đăng nhập thất bại do tài khoản đã bị khóa", "locked_user", "ValidPassword123!", "FAILURE", AccountLockedException.class),
            new LoginTestCase("Đăng nhập thất bại và phòng chống tấn công SQL Injection", "admin' OR '1'='1", "password", "FAILURE", InvalidCredentialsException.class),
            new LoginTestCase("Đăng nhập thất bại do để trống mật khẩu", "john_doe", "", "FAILURE", IllegalArgumentException.class)
        );
    }

    @Test
    @DisplayName("Nên trả về TRUE khi đăng nhập với username và password đúng")
    void testLogin_WithValidCredentials_ShouldReturnTrue() {
        // Arrange: Chuẩn bị dữ liệu đầu vào hợp lệ
        String username = "john_doe";
        String password = "ValidPassword123!";

        // Act: Gọi phương thức cần test
        boolean result = userAuthentication.login(username, password);

        // Assert: Xác minh kết quả trả về đúng như mong đợi (thành công)
        assertTrue(result, "Đăng nhập phải thành công với thông tin hợp lệ.");
    }

    @ParameterizedTest(name = "{index} - {0}")
    @MethodSource("provideLoginTestData")
    @DisplayName("Kiểm thử tính năng đăng nhập với nhiều kịch bản (Data-Driven)")
    void testLogin_WithMultipleScenarios(LoginTestCase testCase) {
        // Arrange: Dữ liệu đã được cung cấp qua tham số testCase từ MethodSource
        String username = testCase.getUsername();
        String password = testCase.getPassword();

        if ("SUCCESS".equals(testCase.getExpectedResult())) {
            // Act
            boolean result = userAuthentication.login(username, password);
            // Assert
            assertTrue(result, "Kịch bản mong đợi đăng nhập thành công nhưng lại thất bại.");
        } else {
            // Act & Assert kết hợp để bắt Exception cho các luồng rẽ nhánh Negative
            Exception exception = assertThrows(Exception.class, () -> {
                userAuthentication.login(username, password);
            }, "Kịch bản mong đợi ném ra Exception khi đăng nhập thất bại nhưng không có Exception nào được ném.");

            // Assert: Xác minh xem loại Exception ném ra có đúng như định nghĩa trong Mock Data JSON không
            assertEquals(testCase.getExpectedExceptionType(), exception.getClass(),
                    "Loại Exception ném ra không khớp với thiết kế kịch bản.");
        }
    }

    static class UserAuthentication {
        public boolean login(String username, String password) {
            if (username == null || username.isEmpty() || password == null || password.isEmpty()) {
                throw new IllegalArgumentException("Username và Password không được để trống.");
            }
            if ("locked_user".equals(username)) {
                throw new AccountLockedException("Tài khoản của bạn đã bị khóa.");
            }
            if ("john_doe".equals(username) && "ValidPassword123!".equals(password)) {
                return true;
            }
            throw new InvalidCredentialsException("Sai tên đăng nhập hoặc mật khẩu.");
        }
    }

    static class InvalidCredentialsException extends RuntimeException {
        public InvalidCredentialsException(String message) { super(message); }
    }

    static class AccountLockedException extends RuntimeException {
        public AccountLockedException(String message) { super(message); }
    }

    static class LoginTestCase {
        private String scenario;
        private String username;
        private String password;
        private String expectedResult;
        private Class<? extends Exception> expectedExceptionType;

        public LoginTestCase(String scenario, String username, String password, String expectedResult, Class<? extends Exception> expectedExceptionType) {
            this.scenario = scenario;
            this.username = username;
            this.password = password;
            this.expectedResult = expectedResult;
            this.expectedExceptionType = expectedExceptionType;
        }

        public String getUsername() { return username; }
        public String getPassword() { return password; }
        public String getExpectedResult() { return expectedResult; }
        public Class<? extends Exception> getExpectedExceptionType() { return expectedExceptionType; }

        @Override
        public String toString() { return scenario; }
    }
}
```
