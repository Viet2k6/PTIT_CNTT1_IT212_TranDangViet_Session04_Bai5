# BÀI 5: Sáng tạo (Thiết kế Quy trình & Prompt Kiểm tra Giao dịch đáng ngờ - Fraud Detector)

## 1. Mô tả ý đồ thiết kế quy trình 2 bước

Tôi sử dụng quy trình gồm hai bước để đảm bảo vừa sinh được mã nguồn đúng nghiệp vụ vừa tối ưu hiệu năng hệ thống.

- Bước 1: Yêu cầu AI sinh mã nguồn Java xử lý đầy đủ các quy tắc phát hiện giao dịch đáng ngờ theo yêu cầu nghiệp vụ.
- Bước 2: Sử dụng một prompt độc lập đóng vai trò chuyên gia tối ưu thuật toán để kiểm toán mã nguồn đã sinh, tìm điểm nghẽn hiệu năng và đề xuất giải pháp tối ưu hơn.

Cách tiếp cận này giúp giảm nguy cơ chấp nhận trực tiếp mã nguồn chưa tối ưu và phù hợp với tư duy AI Verification/Auditing.

---

## 2. Prompt sinh mã nguồn (Bước 1)

```text
Vai trò:
Bạn là Java Backend Developer có kinh nghiệm xây dựng hệ thống FinTech.

Mục tiêu:
Hãy xây dựng lớp FraudDetector với phương thức:

detectFraud(List<Transaction> transactions)

Ngữ cảnh:

Mỗi Transaction bao gồm:

- String transactionId
- String cardId
- double amount
- String location
- LocalDateTime transactionTime

Quy tắc phát hiện giao dịch đáng ngờ:

1. Nếu amount > 100000000 VND thì giao dịch bị đánh dấu đáng ngờ.

2. Nếu có hai giao dịch liên tiếp của cùng cardId tại hai địa điểm khác nhau trong khoảng thời gian dưới 10 phút thì cả hai giao dịch đều bị đánh dấu đáng ngờ.

Ràng buộc:

- Sử dụng Java 8 Date Time API (LocalDateTime).
- Xử lý trường hợp transactions = null.
- Xử lý danh sách rỗng.
- Xử lý location bị null hoặc rỗng.
- Viết mã nguồn Java hoàn chỉnh.
- Giải thích ngắn gọn thuật toán sử dụng.

Định dạng đầu ra:

1. Thuật toán
2. Java Code
3. Độ phức tạp thời gian
```

---

## 3. Prompt kiểm chứng chéo hiệu năng (Bước 2)

```text
Vai trò:
Bạn là Performance Engineer và Code Auditor chuyên tối ưu hệ thống Java quy mô lớn.

Mục tiêu:
Hãy phân tích mã nguồn FraudDetector dưới đây và đánh giá hiệu năng khi xử lý 10000 giao dịch.

Ngữ cảnh:

(Mã nguồn FraudDetector được sinh ở Bước 1)

Ràng buộc:

- Xác định độ phức tạp thuật toán hiện tại.
- Chỉ ra các đoạn gây ra độ phức tạp O(N²).
- Đề xuất giải pháp tối ưu.

Yêu cầu tối ưu:

- Gom nhóm giao dịch theo cardId.
- Sắp xếp theo transactionTime.
- Chỉ so sánh các giao dịch lân cận cần thiết.
- Giảm độ phức tạp xuống O(N log N).

Định dạng đầu ra:

1. Performance Analysis
2. Bottlenecks
3. Optimization Strategy
4. Optimized Java Code
5. New Complexity Analysis
```

---

# 4. Minh chứng thực tế

## Lượt chat 1 - Sinh mã nguồn

### Prompt

```text
(Hoàn toàn nội dung Prompt Bước 1)
```

### AI trả lời

```java
public class FraudDetector {

    public List<Transaction> detectFraud(List<Transaction> transactions) {

        List<Transaction> suspicious = new ArrayList<>();

        if (transactions == null || transactions.isEmpty()) {
            return suspicious;
        }

        for (Transaction tx : transactions) {

            if (tx.getAmount() > 100000000) {
                suspicious.add(tx);
            }

            for (Transaction other : transactions) {

                if (tx == other) {
                    continue;
                }

                if (tx.getCardId().equals(other.getCardId())
                        && !tx.getLocation().equals(other.getLocation())) {

                    long minutes =
                        Math.abs(
                            ChronoUnit.MINUTES.between(
                                tx.getTransactionTime(),
                                other.getTransactionTime()
                            )
                        );

                    if (minutes < 10) {
                        suspicious.add(tx);
                        suspicious.add(other);
                    }
                }
            }
        }

        return suspicious;
    }
}
```

### Nhận xét

Thuật toán sử dụng vòng lặp lồng nhau để so sánh mọi cặp giao dịch.

Độ phức tạp thời gian:

```text
O(N²)
```

---

## Lượt chat 2 - Kiểm toán hiệu năng

### Prompt

```text
(Hoàn toàn nội dung Prompt Bước 2)
```

### AI trả lời

```text
Performance Analysis:

Thuật toán hiện tại sử dụng hai vòng lặp lồng nhau.

Khi N = 10000:

Số lần so sánh có thể lên tới:

10000 × 10000 = 100 triệu lần

Điều này làm tăng thời gian xử lý đáng kể.

Bottleneck:

- So sánh toàn bộ giao dịch với nhau.
- Nhiều phép kiểm tra dư thừa.

Optimization Strategy:

1. Gom nhóm giao dịch theo cardId.
2. Sắp xếp từng nhóm theo transactionTime.
3. Chỉ so sánh các giao dịch liền kề trong cùng cardId.
4. Độ phức tạp giảm xuống O(N log N).
```

---

## Mã nguồn tối ưu cuối cùng

```java
Map<String, List<Transaction>> grouped =
    transactions.stream()
        .collect(Collectors.groupingBy(Transaction::getCardId));

for (List<Transaction> list : grouped.values()) {

    list.sort(
        Comparator.comparing(Transaction::getTransactionTime)
    );

    for (int i = 1; i < list.size(); i++) {

        Transaction prev = list.get(i - 1);
        Transaction curr = list.get(i);

        long minutes =
            ChronoUnit.MINUTES.between(
                prev.getTransactionTime(),
                curr.getTransactionTime()
            );

        if (minutes < 10
                && !prev.getLocation().equals(curr.getLocation())) {

            suspicious.add(prev);
            suspicious.add(curr);
        }
    }
}
```

### Độ phức tạp sau tối ưu

```text
O(N log N)
```

Do dữ liệu được nhóm theo cardId và sắp xếp theo thời gian trước khi kiểm tra giao dịch lân cận.

```

```
