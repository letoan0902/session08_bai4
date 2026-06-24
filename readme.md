# Bài 4: Thực hành Viết Unit Test

## 1. Phác thảo các kịch bản kiểm thử biên

### TransactionParser

Các kịch bản cần kiểm thử:

- Input là chuỗi JSON rỗng hoặc chỉ chứa khoảng trắng: parser phải trả về danh sách rỗng và không gọi Jackson.
- Input là JSON sai định dạng: parser phải bắt lỗi parse, không ném exception ra ngoài và trả về danh sách rỗng.
- JSON chứa giao dịch có `amount` âm: giao dịch đó phải bị bỏ qua.
- JSON đúng định dạng, đầy đủ `id`, `amount`, `status`, `transactionDate`: parser phải trả về đúng `TransactionDTO`.
- Có thể mở rộng thêm các case như `status` không hợp lệ, thiếu `id`, ngày sai định dạng, nhưng các case trên là bắt buộc theo đề.

### LedgerBalanceCalculator

Các kịch bản cần kiểm thử:

- Danh sách `Account` là `null`: trả về `BigDecimal.ZERO`.
- Danh sách rỗng: trả về `BigDecimal.ZERO`.
- Danh sách chứa tài khoản có số dư âm: bỏ qua tài khoản đó.
- Danh sách chứa tài khoản có số dư `null`: bỏ qua tài khoản đó.
- Khi `activeOnly = true`: chỉ cộng tài khoản có trạng thái `ACTIVE`.
- Khi `activeOnly = false`: cộng tất cả tài khoản thuộc đúng chi nhánh và có số dư dương, không phụ thuộc trạng thái.

## 2. Nội dung Prompt kiểm thử logic

```text
Bạn là Senior QA Engineer trong dự án Spring Boot SecureBank.

Hãy tạo bộ unit test bằng JUnit 5 và Mockito cho hai class:

1. TransactionParser:
- Sử dụng Jackson ObjectMapper để parse Raw JSON string.
- Method parse(String rawJson) trả về List<TransactionDTO>.
- TransactionDTO gồm id, amount, status, localDateTime.
- Parser bỏ qua dòng lỗi và không làm sập toàn bộ tiến trình.

2. LedgerBalanceCalculator:
- Method calculateTotalBalance(List<Account> accounts, String branchCode, boolean activeOnly) trả về BigDecimal.
- Chỉ cộng các tài khoản thuộc đúng branchCode.
- Chỉ cộng số dư lớn hơn 0.
- Nếu activeOnly = true thì chỉ cộng tài khoản ACTIVE.

Công nghệ và ràng buộc:
- Dùng JUnit 5.
- Dùng Mockito.
- Sử dụng @ExtendWith(MockitoExtension.class), @Mock và @InjectMocks.
- Code test sạch, tên test method rõ nghĩa.
- Có chú thích chi tiết bằng tiếng Việt cho các phần kiểm thử quan trọng.

Kịch bản bắt buộc:
Đối với TransactionParser:
- JSON rỗng.
- JSON bị lỗi định dạng.
- JSON chứa số tiền âm.
- JSON đúng định dạng.

Đối với LedgerBalanceCalculator:
- Danh sách Account null.
- Danh sách rỗng.
- Danh sách chứa tài khoản có số dư âm hoặc null.
- Kiểm thử tính đúng đắn khi lọc theo trạng thái hoạt động activeOnly.

Hãy xuất mã nguồn hoàn chỉnh cho:
- TransactionParserTest
- LedgerBalanceCalculatorTest
```

## 3. Minh chứng chạy thực tế với AI

````text
User:
Bạn là Senior QA Engineer trong dự án Spring Boot SecureBank.

Hãy tạo bộ unit test bằng JUnit 5 và Mockito cho hai class:

1. TransactionParser:
- Sử dụng Jackson ObjectMapper để parse Raw JSON string.
- Method parse(String rawJson) trả về List<TransactionDTO>.
- TransactionDTO gồm id, amount, status, localDateTime.
- Parser bỏ qua dòng lỗi và không làm sập toàn bộ tiến trình.

2. LedgerBalanceCalculator:
- Method calculateTotalBalance(List<Account> accounts, String branchCode, boolean activeOnly) trả về BigDecimal.
- Chỉ cộng các tài khoản thuộc đúng branchCode.
- Chỉ cộng số dư lớn hơn 0.
- Nếu activeOnly = true thì chỉ cộng tài khoản ACTIVE.

Công nghệ và ràng buộc:
- Dùng JUnit 5.
- Dùng Mockito.
- Sử dụng @ExtendWith(MockitoExtension.class), @Mock và @InjectMocks.
- Code test sạch, tên test method rõ nghĩa.
- Có chú thích chi tiết bằng tiếng Việt cho các phần kiểm thử quan trọng.

Kịch bản bắt buộc:
Đối với TransactionParser:
- JSON rỗng.
- JSON bị lỗi định dạng.
- JSON chứa số tiền âm.
- JSON đúng định dạng.

Đối với LedgerBalanceCalculator:
- Danh sách Account null.
- Danh sách rỗng.
- Danh sách chứa tài khoản có số dư âm hoặc null.
- Kiểm thử tính đúng đắn khi lọc theo trạng thái hoạt động activeOnly.

Hãy xuất mã nguồn hoàn chỉnh cho:
- TransactionParserTest
- LedgerBalanceCalculatorTest

AI:
Dưới đây là bộ unit test sử dụng JUnit 5 và Mockito cho hai class TransactionParser và LedgerBalanceCalculator. Các test tập trung vào dữ liệu biên, đảm bảo class xử lý đúng dữ liệu lỗi mà không làm sập tiến trình.

Mã nguồn TransactionParserTest:

```java
package com.securebank.transaction;

import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertTrue;
import static org.mockito.ArgumentMatchers.anyString;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

@ExtendWith(MockitoExtension.class)
class TransactionParserTest {

    @Mock
    private ObjectMapper objectMapper;

    @InjectMocks
    private TransactionParser transactionParser;

    private final ObjectMapper jsonFactory = new ObjectMapper();

    @Test
    void parse_shouldReturnEmptyList_whenRawJsonIsBlank() throws Exception {
        // Kiểm tra dữ liệu đầu vào rỗng. Parser phải trả về danh sách rỗng
        // và không cần gọi ObjectMapper vì không có dữ liệu để parse.
        List<TransactionDTO> result = transactionParser.parse("   ");

        assertTrue(result.isEmpty());
        verify(objectMapper, never()).readTree(anyString());
    }

    @Test
    void parse_shouldReturnEmptyList_whenJsonFormatIsInvalid() throws Exception {
        // Giả lập Jackson ném lỗi khi JSON sai định dạng.
        // Parser phải bắt lỗi và trả về danh sách rỗng thay vì ném exception ra ngoài.
        String invalidJson = "[{\"id\":\"TXN001\", \"amount\": 1000";
        when(objectMapper.readTree(invalidJson))
                .thenThrow(new JsonProcessingException("JSON sai định dạng") {
                });

        List<TransactionDTO> result = transactionParser.parse(invalidJson);

        assertTrue(result.isEmpty());
    }

    @Test
    void parse_shouldSkipTransaction_whenAmountIsNegative() throws Exception {
        // Giao dịch có amount âm là dữ liệu không hợp lệ
        // nên parser phải bỏ qua bản ghi này.
        String rawJson = """
                [
                  {
                    "id": "TXN_NEGATIVE",
                    "amount": -5000,
                    "status": "SUCCESS",
                    "transactionDate": "2026-06-24T09:30:00"
                  }
                ]
                """;

        when(objectMapper.readTree(rawJson)).thenReturn(jsonFactory.readTree(rawJson));

        List<TransactionDTO> result = transactionParser.parse(rawJson);

        assertTrue(result.isEmpty());
    }

    @Test
    void parse_shouldReturnTransactionDTO_whenJsonIsValid() throws Exception {
        // Giao dịch hợp lệ phải được chuyển đổi đầy đủ sang TransactionDTO.
        String rawJson = """
                [
                  {
                    "id": "TXN001",
                    "amount": 1500000,
                    "status": "SUCCESS",
                    "transactionDate": "2026-06-24T10:30:00"
                  }
                ]
                """;

        when(objectMapper.readTree(rawJson)).thenReturn(jsonFactory.readTree(rawJson));

        List<TransactionDTO> result = transactionParser.parse(rawJson);

        assertEquals(1, result.size());
        assertEquals("TXN001", result.get(0).id());
        assertEquals(new BigDecimal("1500000"), result.get(0).amount());
        assertEquals("SUCCESS", result.get(0).status());
        assertEquals(LocalDateTime.of(2026, 6, 24, 10, 30), result.get(0).localDateTime());
    }
}
```

Mã nguồn LedgerBalanceCalculatorTest:

```java
package com.securebank.ledger;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.mockito.Mockito.when;

@ExtendWith(MockitoExtension.class)
class LedgerBalanceCalculatorTest {

    @InjectMocks
    private LedgerBalanceCalculator ledgerBalanceCalculator;

    @Mock
    private Account activeAccount;

    @Mock
    private Account inactiveAccount;

    @Mock
    private Account negativeBalanceAccount;

    @Mock
    private Account nullBalanceAccount;

    @Test
    void calculateTotalBalance_shouldReturnZero_whenAccountListIsNull() {
        // Danh sách null là dữ liệu biên thường gặp khi repository không trả về dữ liệu.
        // Calculator phải trả về 0 thay vì ném NullPointerException.
        BigDecimal result = ledgerBalanceCalculator.calculateTotalBalance(null, "HN", true);

        assertEquals(BigDecimal.ZERO, result);
    }

    @Test
    void calculateTotalBalance_shouldReturnZero_whenAccountListIsEmpty() {
        // Danh sách rỗng không có tài khoản nào để cộng nên kết quả phải bằng 0.
        BigDecimal result = ledgerBalanceCalculator.calculateTotalBalance(List.of(), "HN", false);

        assertEquals(BigDecimal.ZERO, result);
    }

    @Test
    void calculateTotalBalance_shouldIgnoreNegativeAndNullBalanceAccounts() {
        // Tài khoản có số dư âm hoặc null không được cộng vào tổng số dư.
        when(negativeBalanceAccount.getBranch()).thenReturn("HN");
        when(negativeBalanceAccount.getStatus()).thenReturn("ACTIVE");
        when(negativeBalanceAccount.getBalance()).thenReturn(new BigDecimal("-1000"));

        when(nullBalanceAccount.getBranch()).thenReturn("HN");
        when(nullBalanceAccount.getStatus()).thenReturn("ACTIVE");
        when(nullBalanceAccount.getBalance()).thenReturn(null);

        BigDecimal result = ledgerBalanceCalculator.calculateTotalBalance(
                List.of(negativeBalanceAccount, nullBalanceAccount),
                "HN",
                false
        );

        assertEquals(BigDecimal.ZERO, result);
    }

    @Test
    void calculateTotalBalance_shouldOnlyIncludeActiveAccounts_whenActiveOnlyIsTrue() {
        // Khi activeOnly = true, chỉ tài khoản ACTIVE thuộc đúng chi nhánh
        // và có số dư dương mới được tính vào tổng.
        when(activeAccount.getBranch()).thenReturn("HN");
        when(activeAccount.getStatus()).thenReturn("ACTIVE");
        when(activeAccount.getBalance()).thenReturn(new BigDecimal("2000000"));

        when(inactiveAccount.getBranch()).thenReturn("HN");
        when(inactiveAccount.getStatus()).thenReturn("INACTIVE");
        when(inactiveAccount.getBalance()).thenReturn(new BigDecimal("9000000"));

        BigDecimal result = ledgerBalanceCalculator.calculateTotalBalance(
                List.of(activeAccount, inactiveAccount),
                "HN",
                true
        );

        assertEquals(new BigDecimal("2000000"), result);
    }

    @Test
    void calculateTotalBalance_shouldIncludeAllStatuses_whenActiveOnlyIsFalse() {
        // Khi activeOnly = false, calculator cộng tất cả tài khoản thuộc đúng chi nhánh
        // miễn là số dư lớn hơn 0, không phân biệt trạng thái ACTIVE hay INACTIVE.
        when(activeAccount.getBranch()).thenReturn("HN");
        when(activeAccount.getStatus()).thenReturn("ACTIVE");
        when(activeAccount.getBalance()).thenReturn(new BigDecimal("2000000"));

        when(inactiveAccount.getBranch()).thenReturn("HN");
        when(inactiveAccount.getStatus()).thenReturn("INACTIVE");
        when(inactiveAccount.getBalance()).thenReturn(new BigDecimal("3000000"));

        BigDecimal result = ledgerBalanceCalculator.calculateTotalBalance(
                List.of(activeAccount, inactiveAccount),
                "HN",
                false
        );

        assertEquals(new BigDecimal("5000000"), result);
    }
}
```

Kết luận:
Bộ test trên bao phủ các dữ liệu biên bắt buộc của TransactionParser và LedgerBalanceCalculator. Mockito được dùng để kiểm soát dependency ObjectMapper và mock đối tượng Account, giúp test tập trung vào logic của từng class.
````
