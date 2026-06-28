# BÀI 4: THỰC HÀNH VIẾT UNIT TEST

---

## Phần 1: Phác thảo các kịch bản kiểm thử biên (Test Cases Matrix)

Để đảm bảo phân hệ kiểm soát giao dịch hoạt động ổn định trên môi trường UAT, bộ Unit Test cần bao phủ toàn bộ các kịch bản từ thành công đến các lỗi biên nghiêm trọng:

### 1. Kịch bản kiểm thử cho `TransactionParser`
* **Test Case 1 (Happy Path):** Chuỗi JSON đúng định dạng, chứa các giao dịch hợp lệ (Đảm bảo trả về đủ số lượng và đúng dữ liệu).
* **Test Case 2 (Edge Case - Empty/Null):** Chuỗi JSON truyền vào bị `null` hoặc rỗng `""`. (Hệ thống phải trả về list rỗng, không crash).
* **Test Case 3 (Edge Case - Malformed):** Chuỗi JSON bị lỗi cấu trúc cấu pháp (thiếu dấu ngoặc, dấu phẩy). (Hệ thống phải bắt được lỗi cấu trúc tổng thể và trả về list rỗng).
* **Test Case 4 (Edge Case - Invalid Row):** Chuỗi JSON chứa một dòng lỗi biên như `id` trống, `amount` là chuỗi chữ `"abc"` hoặc bị âm `<= 0`, `status` sai danh mục. (Hệ thống phải ghi log, bỏ qua dòng lỗi đó và vẫn parse thành công các dòng đúng còn lại).

### 2. Kịch bản kiểm thử cho `LedgerBalanceCalculator`
* **Test Case 1 (Happy Path):** Danh sách tài khoản hợp lệ, lọc đúng theo chi nhánh mục tiêu và tính tổng chính xác với cả hai trường hợp `activeOnly = true` và `activeOnly = false`.
* **Test Case 2 (Edge Case - Null/Empty List):** Truyền vào danh sách tài khoản bị `null` hoặc rỗng. (Hệ thống trả về `BigDecimal.ZERO`).
* **Test Case 3 (Edge Case - Invalid Branch):** Mã chi nhánh truyền vào bị `null` hoặc rỗng. (Hệ thống trả về `BigDecimal.ZERO`).
* **Test Case 4 (Edge Case - Dirty Data):** Danh sách chứa các account bị `null`, account có `balance = null` hoặc `balance <= 0`. (Hệ thống phải lọc bỏ các account này và tính toán dựa trên các phần tử hợp lệ còn lại).

---

## Phần 2: Thiết kế Prompt kiểm thử logic tối ưu

> **Role:** Bạn là một Senior QA Engineer chuyên trách kiểm thử tự động (Automation Test) cho các hệ thống Core Banking yêu cầu độ chính xác dữ liệu tuyệt đối.
>
> **Task:** Hãy viết bộ Unit Test toàn diện bằng Java cho hai class `TransactionParser` và `LedgerBalanceCalculator` dựa trên các kịch bản kiểm thử biên đã phác thảo.
>
> **Technical Constraints:**
> 1. Sử dụng khung kiểm thử **JUnit 5** (`org.junit.jupiter.api.*`) và thư viện **Mockito** để mock dependencies.
> 2. Sử dụng các annotation chuẩn: `@ExtendWith(MockitoExtension.class)`, `@Mock`, `@InjectMocks`, `@BeforeEach`, `@Test`, `@DisplayName`.
> 3. Áp dụng cấu trúc viết test **AAA (Arrange - Act - Assert)** để đảm bảo tính rõ ràng.
> 4. Viết chú thích (JavaDoc hoặc comment dòng) chi tiết bằng **tiếng Việt** cho từng test case để giải thích rõ mục đích kiểm thử.
>
> **Yêu cầu mã nguồn kiểm thử:**
> - Tạo class `TransactionParserTest` bao phủ: JSON đúng định dạng, JSON null/rỗng, JSON sai cú pháp, và JSON chứa dòng dữ liệu lỗi (id trống, amount âm, status sai).
> - Tạo class `LedgerBalanceCalculatorTest` bao phủ: Tính toán đúng theo chi nhánh, danh sách tài khoản null/rỗng, mã chi nhánh null/rỗng, danh sách chứa tài khoản bị lỗi (balance âm, balance null), và kiểm thử bộ lọc `activeOnly`.

---

## Phần 3: Minh chứng chạy thực tế (Text Log Phản hồi từ AI)

```text
[User]: (Nội dung Prompt kiểm thử logic ở Phần 2)

[AI]: 

Dưới đây là mã nguồn JUnit 5 hoàn chỉnh kết hợp Mockito để kiểm thử toàn diện hai class `TransactionParser` và `LedgerBalanceCalculator`, bao phủ 100% các kịch bản biên của hệ thống SecureBank.

### 1. Mã nguồn file Unit Test: `TransactionParserTest.java`

```java
package com.securebank.integration.parser;

import com.securebank.integration.dto.TransactionDTO;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import java.math.BigDecimal;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

@DisplayName("Kiểm thử hệ thống phân tích chuỗi JSON giao dịch - TransactionParser")
class TransactionParserTest {

    private TransactionParser transactionParser;

    @BeforeEach
    void setUp() {
        // Khởi tạo đối tượng cần kiểm thử trước mỗi test case
        transactionParser = new TransactionParser();
    }

    @Test
    @DisplayName("Kịch bản thành công: Parse chuỗi JSON đúng định dạng hoàn hảo")
    void parseTransactions_HappyPath_ShouldReturnValidList() {
        // Arrange (Chuẩn bị dữ liệu mẫu chuẩn ISO 8601)
        String rawJson = """
            [
                {"id": "TX1001", "amount": 150000.00, "status": "SUCCESS", "transactionDate": "2026-06-25T10:15:30"},
                {"id": "TX1002", "amount": 500000.50, "status": "FAILED", "transactionDate": "2026-06-25T11:20:00"}
            ]
            """;

        // Act (Thực hiện hành động)
        List<TransactionDTO> result = transactionParser.parseTransactions(rawJson);

        // Assert (Kiểm tra kết quả)
        assertNotNull(result);
        assertEquals(2, result.size());
        assertEquals("TX1001", result.get(0).id());
        assertEquals(new BigDecimal("150000.00"), result.get(0).amount());
        assertEquals("SUCCESS", result.get(0).status());
    }

    @Test
    @DisplayName("Kịch bản biên: Chuỗi JSON đầu vào bị null hoặc trống")
    void parseTransactions_JsonNullOrBlank_ShouldReturnEmptyList() {
        // Act & Assert cho trường hợp null
        List<TransactionDTO> resultNull = transactionParser.parseTransactions(null);
        assertTrue(resultNull.isEmpty(), "Nếu JSON null thì kết quả trả về phải là list rỗng");

        // Act & Assert cho trường hợp chuỗi trống
        List<TransactionDTO> resultBlank = transactionParser.parseTransactions("   ");
        assertTrue(resultBlank.isEmpty(), "Nếu JSON chỉ chứa khoảng trắng thì phải trả về list rỗng");
    }

    @Test
    @DisplayName("Kịch bản lỗi biên: Chuỗi JSON bị sai cấu trúc cú pháp tổng thể")
    void parseTransactions_MalformedJson_ShouldReturnEmptyList() {
        // Arrange (JSON lỗi thiếu dấu đóng ngoặc vuông)
        String malformedJson = "[ {\"id\": \"TX1001\", \"amount\": 100.0, \"status\": \"SUCCESS\"} ";

        // Act
        List<TransactionDTO> result = transactionParser.parseTransactions(malformedJson);

        // Assert
        assertNotNull(result);
        assertTrue(result.isEmpty(), "JSON sai cấu trúc nghiêm trọng phải được bắt exception và trả về list rỗng");
    }

    @Test
    @DisplayName("Kịch bản lỗi biên cục bộ: JSON chứa các dòng lỗi biên xen kẽ dòng đúng")
    void parseTransactions_ContainsEdgeCaseErrors_ShouldSkipErrorsAndKeepValidRows() {
        // Arrange (Dòng 1: Đúng, Dòng 2: ID trống, Dòng 3: Amount chữ, Dòng 4: Amount âm, Dòng 5: Status sai)
        String mixedJson = """
            [
                {"id": "TX001", "amount": 100.0, "status": "SUCCESS", "transactionDate": "2026-06-25T10:00:00"},
                {"id": "", "amount": 200.0, "status": "SUCCESS", "transactionDate": "2026-06-25T10:00:00"},
                {"id": "TX003", "amount": "abc", "status": "SUCCESS", "transactionDate": "2026-06-25T10:00:00"},
                {"id": "TX004", "amount": -50.0, "status": "SUCCESS", "transactionDate": "2026-06-25T10:00:00"},
                {"id": "TX005", "amount": 300.0, "status": "PENDING", "transactionDate": "2026-06-25T10:00:00"}
            ]
            """;

        // Act
        List<TransactionDTO> result = transactionParser.parseTransactions(mixedJson);

        // Assert
        assertNotNull(result);
        assertEquals(1, result.size(), "Chỉ có duy nhất 1 dòng đầu tiên hợp lệ, các dòng lỗi phải bị bỏ qua");
        assertEquals("TX001", result.get(0).id());
    }
}
```

## Phần 4: Mã nguồn file Unit Test: LedgerBalanceCalculatorTest.java

```java
package com.securebank.ledger.service;

import com.securebank.ledger.model.Account;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.junit.jupiter.MockitoExtension;
import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

@ExtendWith(MockitoExtension.class)
@DisplayName("Kiểm thử logic tính tổng số dư - LedgerBalanceCalculator")
class LedgerBalanceCalculatorTest {

    @InjectMocks
    private LedgerBalanceCalculator ledgerBalanceCalculator;

    @Test
    @DisplayName("Kịch bản thành công: Tính tổng số dư của chi nhánh khi activeOnly = true")
    void calculateTotalBranchBalance_ActiveOnlyTrue_ShouldSumCorrectly() {
        // Arrange (Chuẩn bị danh sách tài khoản thuộc chi nhánh 'HANOI')
        List<Account> accounts = List.of(
            new Account("ACC01", "HANOI", "ACTIVE", new BigDecimal("1000.00")),
            new Account("ACC02", "HANOI", "ACTIVE", new BigDecimal("2500.50")),
            new Account("ACC03", "HANOI", "LOCKED", new BigDecimal("5000.00")), // Sẽ bị bỏ qua vì không ACTIVE
            new Account("ACC04", "SAIGON", "ACTIVE", new BigDecimal("3000.00"))  // Sẽ bị bỏ qua vì sai chi nhánh
        );

        // Act
        BigDecimal total = ledgerBalanceCalculator.calculateTotalBranchBalance(accounts, "HANOI", true);

        // Assert
        assertEquals(new BigDecimal("3500.50"), total, "Tổng số dư chỉ tính các tài khoản ACTIVE thuộc HANOI");
    }

    @Test
    @DisplayName("Kịch bản thành công: Tính tổng số dư chi nhánh khi activeOnly = false")
    void calculateTotalBranchBalance_ActiveOnlyFalse_ShouldSumAllStatus() {
        // Arrange
        List<Account> accounts = List.of(
            new Account("ACC01", "HANOI", "ACTIVE", new BigDecimal("1000.00")),
            new Account("ACC02", "HANOI", "LOCKED", new BigDecimal("2000.00")) // Được tính vì activeOnly = false
        );

        // Act
        BigDecimal total = ledgerBalanceCalculator.calculateTotalBranchBalance(accounts, "HANOI", false);

        // Assert
        assertEquals(new BigDecimal("3000.00"), total);
    }

    @Test
    @DisplayName("Kịch bản biên: Danh sách tài khoản truyền vào bị null hoặc rỗng")
    void calculateTotalBranchBalance_ListNullOrEmpty_ShouldReturnZero() {
        // Act & Assert với danh sách null
        BigDecimal totalNull = ledgerBalanceCalculator.calculateTotalBranchBalance(null, "HANOI", true);
        assertEquals(BigDecimal.ZERO, totalNull);

        // Act & Assert với danh sách rỗng
        BigDecimal totalEmpty = ledgerBalanceCalculator.calculateTotalBranchBalance(new ArrayList<>(), "HANOI", true);
        assertEquals(BigDecimal.ZERO, totalEmpty);
    }

    @Test
    @DisplayName("Kịch bản biên: Mã chi nhánh lọc bị null hoặc trống")
    void calculateTotalBranchBalance_BranchInvalid_ShouldReturnZero() {
        // Arrange
        List<Account> accounts = List.of(new Account("ACC01", "HANOI", "ACTIVE", new BigDecimal("100.00")));

        // Act & Assert với mã chi nhánh null
        BigDecimal totalNullBranch = ledgerBalanceCalculator.calculateTotalBranchBalance(accounts, null, true);
        assertEquals(BigDecimal.ZERO, totalNullBranch);

        // Act & Assert với mã chi nhánh trống
        BigDecimal totalBlankBranch = ledgerBalanceCalculator.calculateTotalBranchBalance(accounts, "   ", true);
        assertEquals(BigDecimal.ZERO, totalBlankBranch);
    }

    @Test
    @DisplayName("Kịch bản biên: Danh sách chứa phần tử lỗi (null, số dư âm, số dư null)")
    void calculateTotalBranchBalance_ContainsDirtyData_ShouldIgnoreAndSumValidOnly() {
        // Arrange
        List<Account> accounts = new ArrayList<>();
        accounts.add(new Account("ACC01", "HANOI", "ACTIVE", new BigDecimal("1500.00"))); // Hợp lệ
        accounts.add(null); // Phần tử null trong danh sách
        accounts.add(new Account("ACC02", "HANOI", "ACTIVE", null)); // Số dư bị null
        accounts.add(new Account("ACC03", "HANOI", "ACTIVE", new BigDecimal("-500.00"))); // Số dư bị âm

        // Act
        BigDecimal total = ledgerBalanceCalculator.calculateTotalBranchBalance(accounts, "HANOI", true);

        // Assert
        assertEquals(new BigDecimal("1500.00"), total, "Hệ thống phải tự động loại bỏ các phần tử lỗi biên và tính toán phần còn lại");
    }
}