# SS08 - HW05
## BÀI 5: Thiết kế Cổng Kiểm toán đối soát giao dịch

## 1. Ý đồ thiết kế quy trình đối soát

Quy trình được chia thành ba bước để giảm rủi ro thiết kế sai ngay từ đầu:

1. So sánh các phương án kiến trúc và trade-off trước khi chọn cách triển khai.
2. Xử lý riêng rủi ro thời gian và múi giờ, vì đây là nguồn sai lệch phổ biến trong đối soát quốc tế.
3. Khi các quyết định nền tảng đã rõ, mới yêu cầu sinh mã nguồn dịch vụ đối soát.

Với quy mô 5 triệu giao dịch/ngày, phương án mặc định nên ưu tiên database, staging table, index và xử lý theo batch. Đối soát trong bộ nhớ phù hợp hơn với tập dữ liệu nhỏ, cửa sổ dữ liệu giới hạn hoặc khi đã partition dữ liệu.

---

## 2. Nội dung 3 Prompt

### Prompt bước 1 - Options & Trade-offs

```text
Bạn là System Designer cho hệ thống ngân hàng có yêu cầu đối soát
5 triệu giao dịch mỗi ngày.

Hãy tư vấn và so sánh hai phương án:
1. Nạp toàn bộ hai danh sách giao dịch Core Banking và Visa/Mastercard
   vào Java Collection rồi đối soát trong bộ nhớ.
2. Nạp dữ liệu vào staging tables và đối soát tại database bằng SQL JOIN.

Yêu cầu:
- Lập bảng so sánh theo: độ phức tạp, tốc độ, RAM, I/O, khả năng mở rộng,
  khả năng retry, audit, transaction consistency, vận hành và chi phí.
- Ước lượng định tính cho 5 triệu bản ghi mỗi nguồn.
- Phân tích HashMap O(n) và SQL JOIN khi có/không có index.
- Nêu rủi ro OutOfMemory, GC pause và network transfer.
- Đề xuất trường hợp sử dụng phù hợp cho từng phương án.
- Đưa ra khuyến nghị kiến trúc production, có thể là phương án hybrid,
  partition theo ngày/merchant và xử lý batch.
- Không trình bày suy nghĩ nội bộ; chỉ trình bày phân tích và kết luận.
```

### Prompt bước 2 - What-if múi giờ

```text
Tiếp tục thiết kế hệ thống đối soát.

What-if:
Core Banking ghi nhận thời gian ở GMT+7, còn Visa ghi nhận GMT+0.
Việc so sánh LocalDateTime trực tiếp đang làm giao dịch bị đánh dấu lệch ngày.

Hãy:
- Giải thích nguyên nhân.
- Đề xuất mô hình dữ liệu thời gian an toàn.
- Dùng Java Date Time API với ZoneId, ZonedDateTime, Instant.
- Chuẩn hóa cả hai nguồn về UTC trước khi đối soát.
- Phân biệt:
  + timestamp có offset/zone trong dữ liệu,
  + timestamp không có zone nhưng biết zone theo cấu hình nguồn.
- Đưa ví dụ Java 17 chuyển:
  Core "2025-03-15T10:30:00" ở Asia/Ho_Chi_Minh
  sang UTC;
  Partner "2025-03-15T03:30:00Z" sang UTC.
- Nêu cách xử lý DST cho các đối tác ở vùng có daylight saving.
- Khuyến nghị lưu Instant trong database và chỉ đổi timezone ở lớp hiển thị.
- Không trình bày suy nghĩ nội bộ.
```

### Prompt bước 3 - Sinh mã nguồn

```text
Bạn là Senior Java/Spring Boot Developer.

Hãy viết mã nguồn Java 17 production-ready cho ReconciliationService:

reconcile(List<Transaction> coreTxns,
          List<Transaction> partnerTxns)

Yêu cầu nghiệp vụ:
- Ghép giao dịch theo transaction ID.
- Chuẩn hóa thời gian hai nguồn về UTC trước khi so sánh.
- Core timestamp là LocalDateTime với ZoneId nguồn.
- Partner timestamp là ZonedDateTime.
- So sánh amount bằng BigDecimal.compareTo.
- So sánh status sau khi chuẩn hóa uppercase.
- Cho phép time tolerance cấu hình, ví dụ 60 giây.
- Phát hiện:
  MISSING_IN_CORE,
  MISSING_IN_PARTNER,
  AMOUNT_MISMATCH,
  STATUS_MISMATCH,
  TIME_MISMATCH.
- Không dừng cả batch khi có mismatch.
- Tạo List<ReconciliationError>.
- Ghi log chi tiết bằng Lombok @Slf4j nhưng không log dữ liệu nhạy cảm.
- Xử lý null list, null item, ID rỗng và duplicate ID.
- Với duplicate ID, tạo lỗi DUPLICATE_ID và giữ bản ghi đầu tiên.
- Độ phức tạp mục tiêu O(n + m) bằng Map.
- Kết quả trả về ReconciliationResult gồm:
  matchedCount, errors.
- Code gồm đầy đủ:
  Transaction,
  TransactionSource,
  ReconciliationErrorType,
  ReconciliationError,
  ReconciliationResult,
  ReconciliationService.
- Có JavaDoc ngắn.
- Trước code, chỉ cung cấp “Phác thảo thuật toán” ở mức tổng quát;
  không tiết lộ suy nghĩ nội bộ.
```

---

## 3. Minh chứng thực tế - Log chat cả 3 lượt

# Lượt chat 1 - So sánh hai phương án

## Bảng so sánh

| Tiêu chí | Java Collection trong bộ nhớ | Database SQL JOIN |
|---|---|---|
| Ý tưởng | Đọc hai nguồn, tạo `HashMap<ID, Transaction>` rồi đối chiếu | Nạp vào staging tables và `JOIN` theo ID |
| Độ phức tạp | Trung bình, dễ viết ở quy mô nhỏ | Cao hơn do schema, index, ETL và vận hành |
| Độ phức tạp thuật toán | Kỳ vọng O(n + m) với HashMap | Phụ thuộc optimizer; tốt khi index/partition đúng |
| RAM | Rất cao vì giữ object, String, Map overhead của cả hai nguồn | RAM chủ yếu do DB quản lý; có thể spill ra disk |
| 5 triệu + 5 triệu bản ghi | Dễ vượt vài GB heap sau overhead, tạo áp lực GC | Phù hợp hơn nếu staging, index và batch được thiết kế đúng |
| Network | Phải chuyển toàn bộ dữ liệu đến JVM | Có thể xử lý gần dữ liệu, chỉ trả kết quả mismatch |
| GC pause | Rủi ro cao với hàng triệu object | Thấp hơn ở ứng dụng; DB chịu trách nhiệm memory management |
| Khả năng mở rộng | Scale-up heap hoặc chia partition thủ công | Scale theo partition, parallel query, read replica hoặc warehouse |
| Retry | Phải tự checkpoint để tránh chạy lại toàn bộ | Dễ lưu trạng thái batch và chạy lại theo partition |
| Audit | Phải tự lưu log/kết quả | Dễ lưu staging, batch_id và kết quả đối soát |
| Consistency | Snapshot hai nguồn khó đồng bộ nếu dữ liệu thay đổi | Có thể dùng transaction/snapshot isolation |
| Index | HashMap là index trong RAM | B-tree/hash index trên transaction_id |
| Không có index | Không áp dụng nếu Map đã xây; nhưng chi phí build lớn | JOIN có thể full scan/sort, rất chậm |
| Vận hành | Đơn giản khi nhỏ, khó khi lớn | Cần DBA/monitoring nhưng ổn định hơn ở quy mô lớn |
| Trường hợp phù hợp | Dữ liệu nhỏ, prototype, partition nhỏ | Batch lớn, audit nghiêm ngặt, production |

## Phân tích quy mô

Với 10 triệu bản ghi tổng cộng, chi phí thực tế không chỉ là kích thước dữ liệu thô. Mỗi `Transaction`, `String`, `BigDecimal`, timestamp và entry của `HashMap` đều có object overhead. Heap cần thiết có thể cao hơn nhiều lần kích thước file. Điều này làm tăng nguy cơ `OutOfMemoryError`, full GC và thời gian dừng ứng dụng.

SQL JOIN có index trên `transaction_id`, partition theo `business_date` hoặc `merchant_id`, và staging table theo `batch_id` sẽ phù hợp hơn. Database có thể dùng disk, statistics và parallel execution; kết quả trả về chỉ gồm các giao dịch lệch.

## Khuyến nghị

Dùng kiến trúc hybrid:

1. Nạp hai file vào hai staging tables theo `batch_id`.
2. Chuẩn hóa schema, amount, status và UTC timestamp ngay khi ingest.
3. Tạo index tổng hợp, ví dụ `(batch_id, transaction_id)`.
4. Đối soát bằng `FULL OUTER JOIN` hoặc hai chiều `LEFT JOIN`.
5. Chia partition theo ngày hoặc merchant để chạy song song.
6. Lưu mismatch vào bảng audit.
7. Java service điều phối batch, retry và xuất báo cáo; không giữ toàn bộ dữ liệu trong heap.
8. Chỉ dùng in-memory cho partition nhỏ hoặc bước hậu xử lý kết quả mismatch.

---

# Lượt chat 2 - Xử lý lệch múi giờ

## Nguyên nhân

`LocalDateTime` không chứa timezone hoặc UTC offset. Hai giá trị có cùng định dạng nhưng thuộc hai múi giờ khác nhau không đại diện cho cùng một instant. So sánh trực tiếp có thể làm lệch giờ hoặc lệch ngày.

Ví dụ:

- Core: `2025-03-15T10:30:00` tại `Asia/Ho_Chi_Minh`.
- Visa: `2025-03-15T03:30:00Z`.

Hai giá trị này là cùng một thời điểm.

## Mô hình đề xuất

- Khi input có offset hoặc timezone: parse trực tiếp thành `OffsetDateTime` hoặc `ZonedDateTime`, sau đó gọi `toInstant()`.
- Khi input chỉ có local timestamp: gắn `ZoneId` đã cấu hình cho nguồn rồi gọi `toInstant()`.
- Trong domain và database: lưu `Instant` hoặc UTC timestamp.
- Chỉ đổi sang timezone người dùng ở lớp trình bày.

## Java 17 example

```java
import java.time.Instant;
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.time.ZonedDateTime;

public final class TransactionTimeNormalizer {

    private TransactionTimeNormalizer() {
    }

    public static Instant normalizeCoreToUtc(
            String localTimestamp
    ) {
        LocalDateTime coreLocalDateTime =
                LocalDateTime.parse(localTimestamp);

        ZoneId coreZone = ZoneId.of("Asia/Ho_Chi_Minh");

        return coreLocalDateTime
                .atZone(coreZone)
                .toInstant();
    }

    public static Instant normalizePartnerToUtc(
            String partnerTimestamp
    ) {
        return ZonedDateTime
                .parse(partnerTimestamp)
                .toInstant();
    }

    public static void main(String[] args) {
        Instant coreUtc = normalizeCoreToUtc(
                "2025-03-15T10:30:00");

        Instant partnerUtc = normalizePartnerToUtc(
                "2025-03-15T03:30:00Z");

        System.out.println(coreUtc);
        System.out.println(partnerUtc);
        System.out.println(coreUtc.equals(partnerUtc));
    }
}
```

Kết quả:

```text
2025-03-15T03:30:00Z
2025-03-15T03:30:00Z
true
```

## DST

Không nên hard-code offset như `GMT-5` cho vùng có daylight saving. Phải dùng region-based `ZoneId`, ví dụ `America/New_York`, vì Java timezone database sẽ áp dụng quy tắc DST theo ngày. Với local time rơi vào khoảng bị trùng hoặc bị bỏ qua khi đổi DST, cần chính sách rõ ràng: từ chối, chọn offset sớm hơn hoặc dùng offset do nguồn gửi kèm.

---

# Lượt chat 3 - Mã nguồn ReconciliationService

## Phác thảo thuật toán

1. Chuẩn hóa danh sách null thành danh sách rỗng.
2. Index từng nguồn theo ID bằng `LinkedHashMap`.
3. Bỏ qua item null hoặc ID blank và tạo lỗi tương ứng.
4. Nếu ID trùng, tạo `DUPLICATE_ID`, giữ bản ghi đầu tiên.
5. Duyệt Core map:
   - Không có ở Partner: `MISSING_IN_PARTNER`.
   - Có ở cả hai: chuẩn hóa amount, status và timestamp UTC rồi so sánh.
6. Duyệt Partner map để tìm ID không có ở Core.
7. Mỗi sai lệch tạo `ReconciliationError`; không dừng batch.
8. Trả `ReconciliationResult` với số giao dịch khớp và danh sách lỗi bất biến.

### `TransactionSource.java`

```java
package com.securebank.reconciliation;

public enum TransactionSource {
    CORE,
    PARTNER
}
```

### `Transaction.java`

```java
package com.securebank.reconciliation;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.time.ZonedDateTime;

public record Transaction(
        String id,
        BigDecimal amount,
        String status,
        TransactionSource source,
        LocalDateTime coreLocalDateTime,
        ZonedDateTime partnerZonedDateTime
) {
}
```

### `ReconciliationErrorType.java`

```java
package com.securebank.reconciliation;

public enum ReconciliationErrorType {
    INVALID_RECORD,
    DUPLICATE_ID,
    MISSING_IN_CORE,
    MISSING_IN_PARTNER,
    AMOUNT_MISMATCH,
    STATUS_MISMATCH,
    TIME_MISMATCH
}
```

### `ReconciliationError.java`

```java
package com.securebank.reconciliation;

public record ReconciliationError(
        String transactionId,
        ReconciliationErrorType type,
        String detail
) {
}
```

### `ReconciliationResult.java`

```java
package com.securebank.reconciliation;

import java.util.List;

public record ReconciliationResult(
        long matchedCount,
        List<ReconciliationError> errors
) {
    public ReconciliationResult {
        errors = List.copyOf(errors);
    }
}
```

### `ReconciliationService.java`

```java
package com.securebank.reconciliation;

import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.time.Duration;
import java.time.Instant;
import java.time.ZoneId;
import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Locale;
import java.util.Map;
import java.util.Objects;

@Slf4j
@Service
public class ReconciliationService {

    private final ZoneId coreZoneId;
    private final Duration timeTolerance;

    public ReconciliationService(
            @Value("${reconciliation.core-zone:Asia/Ho_Chi_Minh}")
            String coreZone,
            @Value("${reconciliation.time-tolerance-seconds:60}")
            long timeToleranceSeconds
    ) {
        this.coreZoneId = ZoneId.of(coreZone);
        this.timeTolerance = Duration.ofSeconds(
                timeToleranceSeconds);
    }

    /**
     * Đối soát hai tập giao dịch theo ID, amount, status
     * và thời điểm UTC.
     */
    public ReconciliationResult reconcile(
            List<Transaction> coreTxns,
            List<Transaction> partnerTxns
    ) {
        List<ReconciliationError> errors =
                new ArrayList<>();

        Map<String, Transaction> coreById = indexById(
                safeList(coreTxns),
                TransactionSource.CORE,
                errors
        );

        Map<String, Transaction> partnerById = indexById(
                safeList(partnerTxns),
                TransactionSource.PARTNER,
                errors
        );

        long matchedCount = 0;

        for (Map.Entry<String, Transaction> entry
                : coreById.entrySet()) {

            String transactionId = entry.getKey();
            Transaction coreTransaction = entry.getValue();
            Transaction partnerTransaction =
                    partnerById.get(transactionId);

            if (partnerTransaction == null) {
                addError(
                        errors,
                        transactionId,
                        ReconciliationErrorType
                                .MISSING_IN_PARTNER,
                        "Transaction exists in CORE only"
                );
                continue;
            }

            int errorsBeforeComparison = errors.size();

            compareAmount(
                    coreTransaction,
                    partnerTransaction,
                    errors
            );
            compareStatus(
                    coreTransaction,
                    partnerTransaction,
                    errors
            );
            compareTime(
                    coreTransaction,
                    partnerTransaction,
                    errors
            );

            if (errors.size() == errorsBeforeComparison) {
                matchedCount++;
            }
        }

        for (String partnerId : partnerById.keySet()) {
            if (!coreById.containsKey(partnerId)) {
                addError(
                        errors,
                        partnerId,
                        ReconciliationErrorType
                                .MISSING_IN_CORE,
                        "Transaction exists in PARTNER only"
                );
            }
        }

        log.info(
                "Reconciliation completed: coreCount={}, "
                        + "partnerCount={}, matchedCount={}, "
                        + "errorCount={}",
                coreById.size(),
                partnerById.size(),
                matchedCount,
                errors.size()
        );

        return new ReconciliationResult(
                matchedCount,
                errors
        );
    }

    private Map<String, Transaction> indexById(
            List<Transaction> transactions,
            TransactionSource expectedSource,
            List<ReconciliationError> errors
    ) {
        Map<String, Transaction> result =
                new LinkedHashMap<>();

        for (int index = 0;
             index < transactions.size();
             index++) {

            Transaction transaction = transactions.get(index);

            if (transaction == null) {
                addError(
                        errors,
                        null,
                        ReconciliationErrorType.INVALID_RECORD,
                        "%s item at index %d is null"
                                .formatted(expectedSource, index)
                );
                continue;
            }

            String normalizedId =
                    normalizeId(transaction.id());

            if (normalizedId == null) {
                addError(
                        errors,
                        null,
                        ReconciliationErrorType.INVALID_RECORD,
                        "%s item at index %d has blank ID"
                                .formatted(expectedSource, index)
                );
                continue;
            }

            if (transaction.source() != expectedSource) {
                addError(
                        errors,
                        normalizedId,
                        ReconciliationErrorType.INVALID_RECORD,
                        "Expected source %s but found %s"
                                .formatted(
                                        expectedSource,
                                        transaction.source())
                );
                continue;
            }

            if (result.containsKey(normalizedId)) {
                addError(
                        errors,
                        normalizedId,
                        ReconciliationErrorType.DUPLICATE_ID,
                        "Duplicate ID in %s; first record retained"
                                .formatted(expectedSource)
                );
                continue;
            }

            result.put(normalizedId, transaction);
        }

        return result;
    }

    private void compareAmount(
            Transaction core,
            Transaction partner,
            List<ReconciliationError> errors
    ) {
        BigDecimal coreAmount = core.amount();
        BigDecimal partnerAmount = partner.amount();

        if (coreAmount == null
                || partnerAmount == null
                || coreAmount.compareTo(partnerAmount) != 0) {

            addError(
                    errors,
                    core.id(),
                    ReconciliationErrorType.AMOUNT_MISMATCH,
                    "Amount mismatch"
            );
        }
    }

    private void compareStatus(
            Transaction core,
            Transaction partner,
            List<ReconciliationError> errors
    ) {
        String coreStatus = normalizeStatus(core.status());
        String partnerStatus =
                normalizeStatus(partner.status());

        if (!Objects.equals(coreStatus, partnerStatus)) {
            addError(
                    errors,
                    core.id(),
                    ReconciliationErrorType.STATUS_MISMATCH,
                    "Status mismatch"
            );
        }
    }

    private void compareTime(
            Transaction core,
            Transaction partner,
            List<ReconciliationError> errors
    ) {
        Instant coreInstant = toCoreInstant(core);
        Instant partnerInstant = toPartnerInstant(partner);

        if (coreInstant == null || partnerInstant == null) {
            addError(
                    errors,
                    core.id(),
                    ReconciliationErrorType.TIME_MISMATCH,
                    "Timestamp is missing"
            );
            return;
        }

        Duration difference = Duration.between(
                coreInstant,
                partnerInstant
        ).abs();

        if (difference.compareTo(timeTolerance) > 0) {
            addError(
                    errors,
                    core.id(),
                    ReconciliationErrorType.TIME_MISMATCH,
                    "UTC timestamps exceed configured tolerance"
            );
        }
    }

    private Instant toCoreInstant(Transaction transaction) {
        if (transaction.coreLocalDateTime() == null) {
            return null;
        }

        return transaction.coreLocalDateTime()
                .atZone(coreZoneId)
                .toInstant();
    }

    private Instant toPartnerInstant(
            Transaction transaction
    ) {
        if (transaction.partnerZonedDateTime() == null) {
            return null;
        }

        return transaction.partnerZonedDateTime()
                .toInstant();
    }

    private String normalizeId(String id) {
        if (id == null || id.isBlank()) {
            return null;
        }
        return id.trim();
    }

    private String normalizeStatus(String status) {
        if (status == null) {
            return null;
        }

        String normalized = status.trim()
                .toUpperCase(Locale.ROOT);

        return normalized.isBlank() ? null : normalized;
    }

    private List<Transaction> safeList(
            List<Transaction> transactions
    ) {
        return transactions == null
                ? List.of()
                : transactions;
    }

    private void addError(
            List<ReconciliationError> errors,
            String transactionId,
            ReconciliationErrorType type,
            String detail
    ) {
        errors.add(new ReconciliationError(
                transactionId,
                type,
                detail
        ));

        log.warn(
                "Reconciliation issue: transactionId={}, "
                        + "type={}, detail={}",
                transactionId,
                type,
                detail
        );
    }
}
```

### Cấu hình gợi ý

```yaml
reconciliation:
  core-zone: Asia/Ho_Chi_Minh
  time-tolerance-seconds: 60
```

### Nhận xét production

Mã trên phù hợp để minh họa thuật toán O(n + m). Với 5 triệu giao dịch/ngày, nên chạy theo partition hoặc chuyển bước match chính xuống database để tránh giữ toàn bộ dữ liệu trong heap. Java service có thể dùng cùng logic chuẩn hóa cho từng batch nhỏ và lưu `ReconciliationError` vào bảng audit.
