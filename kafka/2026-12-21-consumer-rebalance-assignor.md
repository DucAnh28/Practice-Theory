# Kafka Consumer Rebalance & Partition Assignor

- **Date:** 2026-12-21
- **Topic:** kafka
- **Level target:** Middle+ / Senior

## 1) Câu hỏi phỏng vấn

"Khi thêm một consumer vào consumer group, điều gì xảy ra với các consumer cũ? Vì sao `max.poll.interval.ms` có thể khiến consumer bị kick ra khỏi group? Static vs eager vs cooperative rebalance khác nhau thế nào, và khi nào nên dùng?"

## 2) Giải thích như trẻ lên 3

Hình dung group là một **bàn ăn** có N chiếc ghế (partition) và M người ngồi (consumer).

- Cứ có người mới ngồi vào, bàn phải **xếp chỗ lại** → đây là **rebalance**.
- Trong lúc xếp chỗ, không ai được ăn (consumer **dừng** đọc) → độ trễ tăng.
- Nếu một người ngồi quá lâu không gắp đồ (không poll), mọi người coi như họ "đi rồi" → **kick khỏi group** và bàn xếp lại.
- Có 2 kiểu xếp chỗ: **dời tất cả** (eager, gián đoạn) hay **dời từng phần** (cooperative, ít gián đoạn).

## 3) Giải thích đơn giản cho dev

- **Rebalance** xảy ra khi: có consumer join/leave, consumer bị kick do timeout, partition count thay đổi, hoặc topic metadata thay đổi.
- **Quy trình (eager/range)**: toàn bộ consumer trong group **stop** → leader của group (consumer đầu tiên) tính lại assignment → tất cả consumer revoke partition cũ và vào partition mới → rồi mới poll lại.
- **Quy trình (cooperative)**: consumer chỉ **revoke** những partition bị lấy đi, giữ nguyên partition khác → chỉ 2 vòng (`prepare` → `assign`) → gián đoạn nhỏ hơn nhiều.
- **Điều kiện để không bị kick**:
  - `session.timeout.ms` (mặc định 45s): khoảng cách giữa 2 lần heartbeat tới broker. Heartbeat do background thread gửi.
  - `max.poll.interval.ms` (mặc định 5 phút): khoảng cách tối đa giữa 2 lần `poll()`. Nếu xử lý message quá lâu (mất > 5 phút) → consumer coi như chết → bị kick.
  - `max.poll.records` (mặc định 500): số record trả về mỗi lần poll. Poll nhiều record mà xử lý chậm là nguyên nhân phổ biến nhất gây kick.
- **Assignor**:
  - `RangeAssignor`: chia theo topic → consumer đầu tiên của mỗi partition nhận partition đầu. Dễ **skew** khi consumer subscribe nhiều topic.
  - `RoundRobinAssignor`: phân phối **vòng tròn** các partition cho các consumer → cân bằng hơn.
  - `StickyAssignor`: giữ partition cũ nếu có thể → giảm việc di chuyển khi rebalance (mặc định ở Kafka client mới).
  - `CooperativeStickyAssignor`: sticky + rebalance kiểu cooperative → ít gián đoạn nhất.

## 4) Ví dụ code đơn giản

```properties
# consumer.properties
max.poll.records=100
max.poll.interval.ms=300000
session.timeout.ms=45000
heartbeat.interval.ms=3000
partition.assignment.strategy=org.apache.kafka.clients.consumer.CooperativeStickyAssignor
group.id=order-service
```

```java
Properties props = new Properties();
props.put("bootstrap.servers", "broker1:9092,broker2:9092");
props.put("group.id", "order-service");
props.put("key.deserializer", "org.apache.kafka.common.serialization.StringDeserializer");
props.put("value.deserializer", "org.apache.kafka.common.serialization.StringDeserializer");
props.put("max.poll.records", "100");
props.put("max.poll.interval.ms", "300000");
props.put("partition.assignment.strategy",
        "org.apache.kafka.clients.consumer.CooperativeStickyAssignor");

try (KafkaConsumer<String, String> consumer = new KafkaConsumer<>(props)) {
    consumer.subscribe(List.of("orders"));

    while (running) {
        ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(500));
        for (ConsumerRecord<String, String> r : records) {
            handle(r);            // xử lý nhanh, hoặc đẩy vào hàng đợi nội bộ
        }
        consumer.commitSync();    // commit offset sau khi xử lý xong
    }
}
```

> Mẹo: nếu xử lý nặng, dùng **pause/resume + hàng đợi nội bộ** (dispatch sang thread pool), poll liên tục để giữ nhịp heartbeat, và **commit offset sau khi xử lý** chứ không phải ngay sau poll.

## 5) Trả lời Middle+

- Rebalance = group thay đổi phân bố partition giữa các consumer. Nguyên nhân: consumer join/leave, broker restart, partition count đổi, consumer vượt `max.poll.interval.ms`.
- Mỗi lần rebalance consumer sẽ **revoke** partition cũ → dừng xử lý → commit offset cuối cùng → rồi **assign** partition mới. Nếu xử lý dở dở thì dễ sinh **duplicate** (message được xử lý lại) hoặc **mất** (nếu commit trước khi xử lý xong).
- Để consumer không bị kick: đảm bảo `poll()` được gọi đều và xử lý xong nhanh hơn `max.poll.interval.ms`. Giảm `max.poll.records` là cách đơn giản và hiệu quả nhất.
- Với nhiều consumer ngồi trên cùng topic, cân bằng partition là điều kiện để **scale ngang**: số consumer hiệu dụng ≤ số partition. Thêm consumer vượt số partition → consumer thừa ngồi không, và mỗi lần thêm là một lần rebalance.
- Nếu dùng `assign()` (manual assignment) thì **không có rebalance** — mình tự tính partition, đổi lại phải tự xử lý việc chia partition và failover.

## 6) Trả lời Senior

Ở production mình băm mấy điểm sau:

1. **Eager (stop-the-world) vs Cooperative**: eager revoke **toàn bộ** partition rồi assign lại → mọi consumer ngừng xử lý, độ trễ tăng vọt theo số consumer. Cooperative chỉ revoke phần bị lấy → gián đoạn gần như bằng 0. Nhưng cooperative cần client hỗ trợ và **không** mix được assignor eager trong cùng group → cần rollout đồng loạt, upgrade client trước khi bật.
2. **Static membership** (`group.instance.id`): đặt id cố định cho từng instance → khi instance restart, broker coi nó là "membership cũ" và chuyển partition sang mà **không cần rebalance**. Dùng cho deployment rolling, tránh rebalance đẹp mà đau.
3. **Chống rebalance bằng backoff**: `rebalance.backoff.ms`, `rebalance.max.retries` (Kafka 4.x) — tránh hot loop khi broker lỗi liên tục.
4. **Chống consumer bị kick do xử lý lâu**: pattern chuẩn là **poll → đẩy vào queue nội bộ bounded → worker thread xử lý → commit offset khi đã xử lý**. Queue bị đầy thì `pause()` partition và chờ, thay vì poll một lũ record rồi xử lý lâu. Ngoài ra cân nhắc tăng `max.poll.interval.ms` khi handler chắc chắn chậm.
5. **Exactly-once không giải quyết rebalance**: với `enable.auto.commit=true` (mặc định) → **mất dữ liệu** khi consumer chết. Luôn commit thủ công (`commitSync`/`commitAsync`) sau khi xử lý, và với business quan trọng thì dùng transaction (`sendOffsetsToTransaction`) + `isolation.level=read_committed`.
6. **Quan sát**: alert trên `consumer group lag` (bằng `kafka-consumer-groups --describe` hoặc Burrow/Kafka Exporter), số lần rebalance/consumer (`RebalanceRateAndTimeMs`, `AssignedPartitions`, `CommitRate`), và thời gian xử lý message để phát hiện consumer sắp vượt `max.poll.interval.ms`.
7. **Static assignor skew**: `RangeAssignor` với nhiều topic → consumer đầu tiên bị gánh nhiều partition. Dùng `RoundRobin`/`Sticky` để cân bằng.
8. **Kafka 4.x**: consumer protocol mới (KIP-848) đưa rebalance về server-side, hỗ trợ `group.consumer.session.timeout.ms` cấu hình ở broker thay vì client, và có "consumer group member metadata" mới. Cần check phiên bản cluster trước khi dùng.

## 7) Follow-up / pitfall

**Q:** "Consumer bị kick khỏi group nhưng log không báo lỗi, có phải lỗi code không?"
**A:** Thường do xử lý message quá `max.poll.interval.ms` → broker coi consumer chết và log `Member ... has left the group` / `CommitFailedException`. Fix: giảm `max.poll.records`, tách việc nặng sang thread pool, hoặc tăng `max.poll.interval.ms`.

**Q:** "Dùng `assign()` thì có cần consumer group không?"
**A:** Vẫn cần `group.id` để commit offset, nhưng **không** có rebalance tự động. Bạn phải tự chia partition, tự xử lý khi broker chết, và tự phát hiện partition mới. Hợp với batch job hơn là consumer chạy liên tục.

**Q:** "Consumer đang xử lý dở thì rebalance xảy ra thì sao?"
**A:** Partition cũ bị revoke → consumer phải commit offset đã xử lý xong trước khi bị revoke; nếu không, message đó sẽ được giao lại cho consumer khác → **duplicate**. Với nghiệp vụ không idempotent thì cần cơ chế dedupe (idempotency key ở DB) vì rebalance + at-least-once là chuyện bình thường, không phải bug.

**Q:** "Thêm consumer mới vào group thì có làm giảm throughput không?"
**A:** Có, trong thời gian rebalance các consumer khác dừng xử lý. Cooperative assignor giảm đáng kể downtime này.

**Pitfall:**
- Để `enable.auto.commit=true` → mất message khi consumer crash.
- Commit offset **trước** khi xử lý xong → mất dữ liệu khi crash.
- Tăng consumer số vượt số partition → consumer thừa không làm gì, chỉ tốn tài nguyên.
- `session.timeout.ms` quá nhỏ → false positive kick khi GC pause dài.
- `max.poll.records` để mặc định 500 với handler nặng → dễ vượt `max.poll.interval.ms`.
- Bật `CooperativeStickyAssignor` trên group mà còn client cũ (Kafka 2.x) → lỗi assignor không tương thích.
- Dùng `subscribe()` với `ConsumerRebalanceListener` mà quên `commitSync()` trong `onPartitionsRevoked` → offset cuối bị mất, sinh duplicate.
- `group.instance.id` dùng chung giữa nhiều instance → xung đột static membership.

## 8) 30 giây tóm tắt miệng

"Khi số consumer trong group thay đổi, Kafka rebalance lại partition cho từng consumer, và trong lúc đó consumer phải dừng xử lý. Có hai kiểu: eager thì revoke hết rồi assign lại (gián đoạn lớn), cooperative thì chỉ revoke phần bị lấy (ít gián đoạn). Consumer bị kick chủ yếu vì gọi `poll()` quá lâu — tức xử lý message vượt `max.poll.interval.ms`, nên cách phòng tránh là giảm `max.poll.records` và tách việc nặng sang worker pool. Với Static Membership (`group.instance.id`) thì restart instance không gây rebalance. Nhớ luôn commit offset sau khi xử lý xong, và dùng idempotency key ở DB vì rebalance với at-least-once là chuyện bình thường sẽ sinh duplicate."
