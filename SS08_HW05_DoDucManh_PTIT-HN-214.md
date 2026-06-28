# BÀI 5: Thực hành Thiết kế Cổng Kiểm toán Đối soát Giao dịch (Creative/Advanced)

## 1. Mô tả ngắn gọn ý đồ thiết kế quy trình đối soát giao dịch

Hệ thống đối soát giao dịch cần giải quyết đồng thời 3 bài toán:

* Lựa chọn kiến trúc đối soát phù hợp khi dữ liệu tăng lên hàng triệu giao dịch mỗi ngày.
* Xử lý sai lệch múi giờ giữa các hệ thống khác nhau (Core Banking và Visa/Mastercard).
* Sinh mã nguồn Java đạt chuẩn doanh nghiệp, có khả năng phát hiện giao dịch lệch số tiền, trạng thái hoặc thời gian.

Vì vậy quy trình được chia thành 3 bước:

1. So sánh các phương án kiến trúc đối soát để lựa chọn giải pháp phù hợp.
2. Phân tích tình huống lệch múi giờ bằng What-if Scenario.
3. Sinh mã nguồn Java bằng CoT (Chain-of-Thought) để triển khai giải pháp hoàn chỉnh.

---

# BƯỚC 1 – PROMPT TƯ VẤN GIẢI PHÁP ĐỐI SOÁT (OPTIONS & TRADE-OFFS)

## Prompt

```text
Hãy đóng vai trò là một System Architect chuyên thiết kế hệ thống ngân hàng.

Bối cảnh:
Tôi đang xây dựng hệ thống Reconciliation System cho SecureBank.

Mỗi ngày hệ thống nhận:
- Danh sách giao dịch từ Core Banking
- Danh sách giao dịch từ Visa/Mastercard

Khối lượng dữ liệu có thể đạt 5 triệu giao dịch/ngày.

Nhiệm vụ:

Hãy đề xuất và so sánh 2 phương án:

Phương án 1:
- Nạp toàn bộ dữ liệu vào Java Collection
- Đối soát trong bộ nhớ (In-Memory Reconciliation)

Phương án 2:
- Đối soát tại tầng Database
- Sử dụng SQL JOIN

Yêu cầu:

1. Mô tả cách hoạt động của từng phương án.

2. Lập bảng so sánh theo các tiêu chí:
- Hiệu năng
- Mức sử dụng RAM
- Khả năng mở rộng
- Độ phức tạp triển khai
- Khả năng xử lý 5 triệu giao dịch/ngày

3. Đưa ra khuyến nghị cuối cùng cho môi trường Production của ngân hàng.

Trả lời bằng tiếng Việt.
```

---

## Minh chứng chạy thực tế – Log Chat Bước 1

### User

```text
[Prompt ở trên]
```

### AI

```text
SO SÁNH HAI PHƯƠNG ÁN ĐỐI SOÁT

Phương án 1: In-Memory Reconciliation

Cách hoạt động:
- Đọc toàn bộ dữ liệu từ Core Banking.
- Đọc toàn bộ dữ liệu từ Visa/Mastercard.
- Đưa vào HashMap hoặc Collection.
- So sánh trực tiếp trong RAM.

Ưu điểm:
- Tốc độ truy xuất rất nhanh.
- Code đơn giản.

Nhược điểm:
- Tiêu thụ RAM lớn.
- Dễ OutOfMemoryError khi dữ liệu tăng cao.

Phương án 2: Database JOIN

Cách hoạt động:
- Nạp dữ liệu vào bảng staging.
- Sử dụng SQL JOIN để đối chiếu.

Ưu điểm:
- Tận dụng index database.
- Phù hợp dữ liệu lớn.

Nhược điểm:
- Phụ thuộc vào hiệu năng DB.
- Cần tối ưu index.

BẢNG SO SÁNH

| Tiêu chí | In-Memory | SQL JOIN |
|-----------|-----------|-----------|
| Hiệu năng nhỏ | Rất tốt | Tốt |
| Hiệu năng lớn | Giảm mạnh | Tốt |
| RAM | Rất cao | Thấp |
| Mở rộng | Khó | Dễ |
| 5 triệu giao dịch/ngày | Không khuyến nghị | Khuyến nghị |

Kết luận:
Đối với môi trường ngân hàng Production nên sử dụng SQL JOIN kết hợp indexing và partitioning.
```

---

# BƯỚC 2 – PROMPT WHAT-IF SCENARIO

## Prompt

```text
Hãy đóng vai trò là Senior Solution Architect.

Tình huống giả định:

Core Banking lưu thời gian giao dịch theo GMT+7.

Visa/Mastercard lưu thời gian giao dịch theo GMT+0 (UTC).

Nếu hệ thống đối soát so sánh trực tiếp LocalDateTime giữa hai hệ thống thì có thể xác định sai giao dịch do lệch múi giờ.

Nhiệm vụ:

1. Phân tích hậu quả nếu không xử lý lệch múi giờ.

2. Giải thích cách sử dụng Java 8 Date Time API:
- ZoneId
- ZonedDateTime
- Instant

3. Đề xuất quy trình chuẩn hóa toàn bộ thời gian về UTC trước khi đối soát.

4. Cung cấp ví dụ Java minh họa chuyển đổi:
GMT+7 -> UTC

5. Đưa ra khuyến nghị triển khai Production.

Trả lời bằng tiếng Việt.
```

---

## Minh chứng chạy thực tế – Log Chat Bước 2

### User

```text
[Prompt ở trên]
```

### AI

```text
PHÂN TÍCH RỦI RO

Ví dụ:

Core Banking:
2026-06-01 15:00 GMT+7

Visa:
2026-06-01 08:00 UTC

Hai giá trị thực chất là cùng một thời điểm.

Nếu so sánh trực tiếp LocalDateTime:

15:00 != 08:00

=> Hệ thống báo sai lệch giả.

GIẢI PHÁP

Sử dụng:

- ZoneId
- ZonedDateTime
- Instant

Chuẩn hóa:

Core Banking GMT+7
→ UTC

Visa GMT+0
→ UTC

Sau đó so sánh Instant.

Ví dụ Java:

ZonedDateTime coreTime =
    LocalDateTime.parse("2026-06-01T15:00:00")
        .atZone(ZoneId.of("Asia/Ho_Chi_Minh"));

Instant utcTime = coreTime.toInstant();

KHUYẾN NGHỊ

- Lưu dữ liệu dưới dạng UTC.
- Chỉ chuyển sang múi giờ địa phương ở tầng hiển thị.
- Đối soát bằng Instant hoặc ZonedDateTime UTC.
```

---

# BƯỚC 3 – PROMPT SINH MÃ NGUỒN CoT

## Prompt

```text
Hãy đóng vai trò Senior Java Developer trong lĩnh vực ngân hàng.

Bối cảnh:

Tôi cần xây dựng dịch vụ đối soát giao dịch SecureBank.

Yêu cầu:

Viết class ReconciliationService với phương thức:

reconcile(
    List<Transaction> coreTxns,
    List<Transaction> partnerTxns
)

Thực hiện theo quy trình suy luận từng bước (Chain of Thought):

Bước 1:
Phân tích thuật toán đối soát tối ưu.

Bước 2:
Mô tả cách chuẩn hóa thời gian bằng ZonedDateTime về UTC.

Bước 3:
Xây dựng thuật toán sử dụng Map theo transactionId.

Bước 4:
Phát hiện:
- Thiếu giao dịch
- Sai số tiền
- Sai trạng thái

Bước 5:
Ghi log chi tiết bằng Lombok @Slf4j.

Ràng buộc:

- Java 17
- Spring Boot
- Lombok @Slf4j
- ZonedDateTime
- Nếu lệch dữ liệu:
  tạo ReconciliationException
  hoặc ReconciliationErrorRecord
- Code phải dễ đọc, production-ready.

Sau phần phân tích hãy sinh toàn bộ mã nguồn Java hoàn chỉnh.
```

---

# Minh chứng chạy thực tế – Log Chat Bước 3

### User

```text
[Prompt ở trên]
```

### AI

```java
package com.securebank.reconciliation;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import java.math.BigDecimal;
import java.time.ZoneOffset;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

@Slf4j
@RequiredArgsConstructor
public class ReconciliationService {

    public void reconcile(
            List<Transaction> coreTxns,
            List<Transaction> partnerTxns) {

        Map<String, Transaction> partnerMap = new HashMap<>();

        for (Transaction txn : partnerTxns) {
            partnerMap.put(txn.getTransactionId(), txn);
        }

        for (Transaction coreTxn : coreTxns) {

            Transaction partnerTxn =
                    partnerMap.get(coreTxn.getTransactionId());

            if (partnerTxn == null) {

                log.error("Missing transaction {}",
                        coreTxn.getTransactionId());

                throw new ReconciliationException(
                        "Transaction not found: "
                                + coreTxn.getTransactionId());
            }

            var coreUtc =
                    coreTxn.getTransactionTime()
                            .withZoneSameInstant(ZoneOffset.UTC);

            var partnerUtc =
                    partnerTxn.getTransactionTime()
                            .withZoneSameInstant(ZoneOffset.UTC);

            if (coreTxn.getAmount()
                    .compareTo(partnerTxn.getAmount()) != 0) {

                log.error(
                    "Amount mismatch {}",
                    coreTxn.getTransactionId());

                throw new ReconciliationException(
                    "Amount mismatch");
            }

            if (!coreTxn.getStatus()
                    .equals(partnerTxn.getStatus())) {

                log.error(
                    "Status mismatch {}",
                    coreTxn.getTransactionId());

                throw new ReconciliationException(
                    "Status mismatch");
            }

            log.info(
                "Reconciled transaction {} UTC={} UTC={}",
                coreTxn.getTransactionId(),
                coreUtc,
                partnerUtc);
        }

        log.info(
            "Reconciliation completed successfully");
    }
}
```

```java
public class ReconciliationException
        extends RuntimeException {

    public ReconciliationException(String message) {
        super(message);
    }
}
```

```java
import java.math.BigDecimal;
import java.time.ZonedDateTime;

public class Transaction {

    private String transactionId;

    private BigDecimal amount;

    private String status;

    private ZonedDateTime transactionTime;

    // getter/setter
}
```

---

# Kết luận

Quy trình 3 bước trên giúp:

* Bước 1: Lựa chọn kiến trúc đối soát phù hợp khi dữ liệu đạt hàng triệu giao dịch/ngày.
* Bước 2: Loại bỏ sai lệch thời gian bằng cách chuẩn hóa UTC với `ZonedDateTime`.
* Bước 3: Sinh mã nguồn Java Spring Boot đạt chuẩn doanh nghiệp, có logging, kiểm tra sai lệch giao dịch và xử lý ngoại lệ rõ ràng.
