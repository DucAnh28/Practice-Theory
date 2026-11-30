# Transactional Outbox Pattern — Ghi DB và gửi Message không mất dữ liệu

- **Date:** 2026-11-30
- **Topic:** microservices
- **Level target:** Middle+ / Senior

## 1) Câu hỏi phỏng vấn

"Service A vừa lưu đơn hàng vào DB, vừa cần gửi event sang Kafka để service B xử lý. Nếu lưu DB xong mà publish message thì fail (hoặc ngược lại), hệ thống sẽ ra sao? Bạn giải quyết tính nhất quán giữa DB và message broker bằng cách nào? Transactional Outbox hoạt động thế nào và có điểm yếu gì?"

## 2) Giải thích như trẻ lên 3

Bạn làm đơn hàng ở quầy: **ghi biên nhận vào sổ** (database) rồi **đưa phiếu cho bếp** (gửi message).

Nếu ghi sổ xong mà quên đưa phiếu → bếp không nấu → đơn mất. Nếu đưa phiếu trước rồi ghi sổ → có phiếu không có đơn → bếp nấu nhầm.

Cách chắc chắn: **ghi phiếu vào sổ luôn cùng lúc ghi đơn**. Xong việc đơn hàng, một người phụ (relay) đi rút các phiếu trong sổ và đưa cho bếp. Đơn và phiếu luôn khớp vì cùng nằm trong sổ.

## 3) Giải thích đơn giản cho dev

- Vấn đề gốc: **không có transaction ACID nào phủ được cả DB lẫn Kafka**. Distributed transaction 2PC giữa DB và Kafka rất nặng, broker thường không hỗ trợ và làm tăng latency + rủi ro deadlock.
- **Transactional Outbox**: thay vì publish thẳng ra broker, ta **ghi message vào bảng `outbox` trong cùng một transaction** với thay đổi nghiệp vụ.
  ```text
  BEGIN;
  UPDATE orders SET status = 'PAID';
  INSERT INTO outbox (id, topic, payload, created_at) VALUES (?, 'order.paid', ?, now());
  COMMIT;   -- cả 2 cùng được commit hoặc cùng rollback
  ```
  → **không bao giờ** có case "DB có data nhưng message mất" hay "message có nhưng DB rollback".
- **Relay (publisher)**: 1 worker đọc các row trong `outbox` chưa gửi, publish lên Kafka, rồi đánh dấu đã gửi (hoặc xoá). Worker chạy **liên tục** (poll theo interval) hoặc dùng **CDC** (Debezium) để đọc log binlog → publish.
- **Cơ chế chống trùng (at-least-once)**: việc "publish xong rồi mới đánh dấu" không atomic → có thể publish 2 lần nếu worker crash giữa chừng. Vì vậy **consumer phía nhận phải idempotent**, hoặc dùng **deduplication theo `message_id`** (Kafka idempotent producer chỉ chống trùng trong 1 session, không chống trùng do retry của relay).
- **Vì sao gọi là "transactional"?** Vì transaction đi kèm là transaction **của DB** (ACID), không phải transaction phân tán. Đó là điểm mấu chốt: đánh đổi "consistency tức thời" lấy "consistency cuối cùng + không mất dữ liệu".

## 4) Ví dụ code đơn giản

```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final OrderRepository orderRepo;
    private final OutboxRepository outboxRepo;   // insert cùng transaction

    @Transactional
    public void pay(Long orderId) {
        Order order = orderRepo.findById(orderId).orElseThrow();
        order.setStatus(OrderStatus.PAID);
        orderRepo.save(order);

        // ghi event vào outbox TRONG cùng transaction
        outboxRepo.save(OutboxEvent.builder()
                .messageId(UUID.randomUUID().toString())   // idempotency key cho consumer
                .topic("order.paid")
                .payload("""
                        {"orderId": %d, "status": "PAID"}""".formatted(orderId))
                .createdAt(Instant.now())
                .published(false)
                .build());
    }
}
```

```java
// Relay: đọc row chưa publish -> gửi Kafka -> đánh dấu đã gửi
@Scheduled(fixedDelay = 500)
public void relay() {
    List<OutboxEvent> batch = outboxRepo.findTop100ByPublishedFalseOrderByCreatedAtAsc();
    for (OutboxEvent e : batch) {
        kafkaTemplate.send(e.getTopic(), e.getPayload())
                .whenComplete((res, ex) -> {
                    if (ex == null) {
                        outboxRepo.markPublished(e.getId());   // hoặc delete
                    }
                    // nếu lỗi -> để nguyên, lần sau poll lại (at-least-once)
                });
    }
}
```

```java
// Consumer phía nhận: phải idempotent vì có thể nhận trùng
@KafkaListener(topics = "order.paid")
public void onOrderPaid(String payload, @Header(KafkaHeaders.RECEIVED_MESSAGE_ID) String msgId) {
    if (processedMsgIds.contains(msgId)) return;   // hoặc insert vào bảng unique
    processedMsgIds.add(msgId);
    handle(payload);
}
```

```sql
CREATE TABLE outbox (
    id           BIGSERIAL PRIMARY KEY,
    message_id   UUID NOT NULL UNIQUE,
    topic        VARCHAR(255) NOT NULL,
    payload      TEXT NOT NULL,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    published    BOOLEAN NOT NULL DEFAULT FALSE
);
CREATE INDEX idx_outbox_pending ON outbox (created_at) WHERE published = FALSE;
```

## 5) Trả lời Middle+

- Không dùng **2PC / XA** giữa DB và Kafka: broker không phải RDBMS, transaction phân tán tốn tài nguyên, tăng latency và dễ treo.
- **Transactional Outbox**: ghi event vào bảng `outbox` trong **cùng transaction** với thay đổi nghiệp vụ → đảm bảo "data và event cùng tồn tại hoặc cùng biến mất".
- Worker relay đọc outbox → publish Kafka → đánh dấu đã gửi. Dùng **poll theo interval** (đơn giản) hoặc **Debezium + Kafka Connect** (CDC, độ trễ thấp, không cần code relay).
- Chấp nhận **at-least-once** → **consumer phải idempotent** (unique constraint theo `message_id`, hoặc bảng dedup).
- Dùng khi nghiệp vụ cần "đơn hàng đã lưu thì chắc chắn event sẽ tới" nhưng **chấp nhận vài ms/giây độ trễ**.

## 6) Trả lời Senior

1. **Đánh đổi thật**: Outbox đổi **consistency tức thời** lấy **eventual consistency + độ trễ**. Nếu nghiệp vụ cần đọc được trạng thái mới ngay lập tức (ví dụ: vừa thanh toán phải thấy ngay), phải có **read-your-writes** (đọc từ DB chính, hoặc đẩy event vào cache/CDN trước khi trả về).
2. **Relay nhanh hay chậm?** Poll 500ms → độ trễ ~1s, tải DB cao khi bảng phình. CDC (Debezium) → độ trễ ~ms, không tăng tải read trên DB nhưng **phụ thuộc vào config binlog** (`binlog_format=ROW`, `binlog_row_image=FULL`) và **vẫn là async** (không có guarantee tuyệt đối giữa commit và event tới broker).
3. **Bảng outbox phình to**: cần **cleanup job** (xoá row đã publish sau N ngày) + **partition theo `created_at`/tenant** để tránh hot table. Index partial trên `published = FALSE` là mấu chốt để index nhỏ và query nhanh.
4. **Outbox không thay thế idempotency**: relay crash sau khi publish nhưng trước khi mark → **trùng message**. Với Kafka, bật `enable.idempotence=true` giúp trong 1 producer session, nhưng khi **restart relay** thì `producerId` mới → vẫn trùng. Vì vậy **consumer vẫn phải idempotent**, đây là điểm phỏng vấn hay gặp: "outbox có đảm bảo exactly-once không?" → **Không**.
5. **Ordering**: nếu nhiều event cùng aggregate (order.paid rồi order.shipped) đi qua outbox → cần đảm bảo thứ tự (cùng partition key, đọc theo `created_at` + sequence per aggregate, hoặc **aggregate version** để consumer bỏ qua event cũ).
6. **Schema & versioning**: `payload` phải có **schema version** (`"v": 1`) và dùng **Avro/Protobuf + Schema Registry** để tương thích ngược — deploy consumer mới không được làm hỏng consumer cũ.
7. **Observability**: theo dõi **độ trễ publish** (max/created_at của row chưa publish), **số row pending**, **tỉ lệ publish fail**. Alert khi pending tăng dần → relay chết làm pipeline đứng. Metric "outbox lag" là **SLI quan trọng nhất** của hệ thống event-driven.
8. **Bảo mật**: `payload` có thể chứa PII (email, số điện thoại) → cân nhắc **mã hoá cột** hoặc chỉ đưa **ID + schema** sang event, consumer tự query (kèm lưu ý đây là anti-pattern nếu tạo N+1 call). Cũng nên **không để PII nằm lâu** trong outbox (nó là bản sao dữ liệu).
9. **Phương án thay thế**: nếu hạ tầng đã có **Kafka Connect + Debezium** sẵn thì CDC là cách chuẩn; nếu broker không phải Kafka mà là RabbitMQ/SQS → vẫn dùng được Outbox, chỉ đổi phần relay. Với hệ thống nhỏ, chấp nhận dual-write rủi ro + cơ chế **reconciliation job** định kỳ soát sánh DB với message có thể chấp nhận được, nhưng phải nói rõ đây là **giảm rủi ro, không phải loại bỏ**.

## 7) Follow-up / pitfall

**Q:** "Outbox có phải 2PC không?"
**A:** Không. 2PC là transaction phân tán giữa nhiều participant (DB + broker cùng commit/rollback). Outbox chỉ dùng transaction ACID **của DB**; phần publish ra broker là **một bước riêng, không atomic**, và consistency đạt được là **eventual**.

**Q:** "Nếu publish Kafka thất bại thì sao?"
**A:** Giữ row ở trạng thái chưa publish (kèm số lần retry + thời điểm retry backoff), relay sẽ thử lại. Cần **dead-letter** cho event bị poison (retry vô hạn → bảng đầy, pipeline nghẽn). Không được `delete` row khi publish fail.

**Q:** "Consume trùng message thì xử lý sao?"
**A:** Consumer phải **idempotent**: `INSERT INTO processed_message (msg_id) ON CONFLICT DO NOTHING` và chỉ xử lý khi insert thành công; hoặc dùng **conditional update** (`UPDATE ... WHERE status = 'PENDING'`) để tranh chấp. Nếu xử lý có side effect gửi email/charge tiền → cần dedup ở chính side effect đó (idempotency key truyền xuống provider).

**Q:** "Có cách nào bỏ bảng outbox không?"
**A:** Có: **CDC từ binlog** (Debezium) — không cần bảng outbox, đọc thẳng thay đổi trong WAL và publish. Đổi lại: payload phải map được về event, và bạn phải quản lý schema, DDL, và **không gửi được event không phải thay đổi dữ liệu** (vd cần gửi thông báo tùy biến). Đây là trade-off giữa **sự kiểm soát** và **độ trễ + độ phức tạp vận hành**.

**Q:** "Outbox có đảm bảo đúng thứ tự event không?"
**A:** Chỉ đảm bảo thứ tự **ghi vào outbox**. Khi publish, phải publish theo thứ tự đó (1 partition, đọc tuần tự, không chạy song song nhiều relay cho cùng aggregate) và dùng **cùng partition key** để Kafka giữ thứ tự trong partition. Nhiều relay chạy song song = mất thứ tự.

**Pitfall:**
- Publish trực tiếp Kafka trong `@Transactional` mà **không** dùng outbox → DB rollback nhưng event đã đi → "ma" không có hồ sơ.
- Dùng `KafkaTemplate` **không** bật `acks=all` + `enable.idempotence=true` → mất event khi leader chết.
- Xoá row outbox **trước** khi publish xong → mất event khi crash.
- Không có index trên `published = FALSE` → relay poll full scan, bảng phình nhanh, DB nóng.
- Bảng outbox **không cleanup** → tốn disk, query chậm dần.
- Payload không có version → deploy consumer mới làm hỏng consumer cũ đang chạy.
- Tưởng outbox = exactly-once → bỏ qua idempotency ở consumer → trùng side effect (double charge, double email).

## 8) 30 giây tóm tắt miệng

"Khi cần ghi DB và gửi message cùng lúc, ta không thể dùng transaction ACID cho cả hai vì Kafka không tham gia 2PC. Giải pháp phổ biến nhất là **Transactional Outbox**: trong cùng transaction với thay đổi nghiệp vụ, ta `INSERT` event vào bảng `outbox`; sau đó một relay worker poll bảng này để publish lên Kafka rồi đánh dấu đã gửi. Nhờ vậy không bao giờ xảy ra case 'DB có data nhưng event mất' — và nếu có thì đồng thời rollback cả hai. Nhưng phải nói rõ đây là **eventual consistency**, độ trễ thấp đến vài trăm mili giây, và relay publish xong rồi mới đánh dấu nên **at-least-once** — consumer bắt buộc phải idempotent theo `message_id`, không có exactly-once tuyệt đối. Với độ trễ thấp hơn nữa thì dùng **CDC (Debezium)** đọc binlog thay vì bảng outbox, và cái giá phải trả là phải tự quản lý schema versioning, cleanup bảng outbox, và monitor **outbox lag** để phát hiện relay chết."
