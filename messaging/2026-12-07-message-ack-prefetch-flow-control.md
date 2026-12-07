# Message Acknowledgment & Prefetch: ack, nack và flow control

- **Date:** 2026-12-07
- **Topic:** messaging
- **Level target:** Middle+ / Senior

## 1) Câu hỏi phỏng vấn

Khi consumer nhận message trong RabbitMQ/Kafka, **ack** hoạt động thế nào? `basicAck`, `basicNack` và `basicReject` khác nhau ra sao? Vì sao **prefetch** (QoS) lại quyết định throughput và fairness của consumer? Nên đặt `prefetch_count` bằng bao nhiêu? Xử lý xong mới ack hay ack trước rồi xử lý sau?

## 2) Giải thích như trẻ lên 3

- **Message** giống cái hộp thư. Broker giữ hộp cho tới khi bạn xác nhận đã nhận.
- **Ack** = "tôi đã xử lý xong, đừng gửi lại nữa". Giống bạn lấy hộp thư ở bưu điện rồi ký nhận.
- **Nack / Reject** = "tôi chưa xử lý được, gửi lại cho tôi" (nack) hoặc "bỏ đi, đừng gửi lại" (reject → đẩy sang DLQ).
- **Prefetch** = "mỗi lần chỉ cho tôi lấy N hộp thư thôi". Broker chỉ đưa tối đa N message chưa ack cho bạn. Giống bưu điện chỉ gửi tối đa 2 hộp mỗi lần cho tới khi bạn trả lại.
- **Fairness**: nếu một consumer lấy 1000 hộp không trả, các consumer khác sẽ đứng không có việc làm.

## 3) Giải thích đơn giản cho dev

| Khái niệm | RabbitMQ | Kafka | Ý nghĩa |
|---|---|---|---|
| Xác nhận đã xử lý | `basicAck` | commit offset | Trả "phiếu" cho broker |
| Từ chối / trả lại | `basicNack(requeue=true)` | `seek()` / không commit | Xử lý lại |
| Bỏ hẳn (sang DLQ) | `basicReject(requeue=false)` | commit offset + ghi DLQ topic | Không xử lý lại nữa |
| Giới hạn số message chưa ack | `prefetch_count` | `max.poll.records` | Flow control / backpressure |

- **RabbitMQ**: `basicAck(deliveryTag, multiple)` — `multiple=true` ack tất cả message đến tag đó trở lại, dùng để ack theo lô. `basicNack`/`basicReject` hỗ trợ `requeue`; `requeue=false` thì message đi vào **dead-letter exchange** nếu queue có cấu hình DLX, nếu không thì bị **drop**.
- **Kafka**: không có ack từng message; consumer **commit offset** để ghi nhận "đã xử lý tới đâu". Offsets đọc được có thể đọc lại → phải **commit offset sau khi xử lý**, không commit trước.
- **Prefetch mặc định của RabbitMQ = unlimited**: broker có thể đẩy toàn bộ message còn lại của queue cho một consumer → consumer này ăn hết, consumer kia đói. Đặt `prefetch_count` (theo consumer, không theo channel) là cách cân bằng.
- **Kafka `max.poll.records`** quy tắc tương tự: giới hạn số record lấy mỗi lần poll → không gian heap an toàn + công bằng giữa các consumer trong group.
- **Thời gian xử lý**: nếu xử lý 1 message mất lâu hơn `max.poll.interval.ms` (Kafka, mặc định 5 phút) thì consumer bị coi là chết và **rebalance** → message đang xử lý bị xử lý lại. Đây là nguyên nhân rất phổ biến của lỗi "duplicate message" trên Kafka.
- **RabbitMQ**: không có "rebalance theo thời gian", nhưng có **consumer timeout** và khi consumer chết, message chưa ack được requeue cho consumer khác.

## 4) Ví dụ code đơn giản

**RabbitMQ — ack sau khi xử lý, prefetch giới hạn luồng:**

```java
// application.yml
spring:
  rabbitmq:
    listener:
      simple:
        # chỉ nhận 20 message chưa ack mỗi lần → giới hạn bộ nhớ + fairness
        prefetch: 20
        acknowledge-mode: auto # manual nếu tự gọi basicAck
```

```java
@RabbitListener(queues = "order-queue")
public void handle(Order order, Channel channel, @Header(AmqpHeaders.DELIVERY_TAG) long tag)
        throws IOException {
    try {
        orderService.process(order);          // xử lý xong mới ack
        channel.basicAck(tag, false);        // multiple=false: chỉ ack message này
    } catch (PermanentBusinessException ex) {
        channel.basicReject(tag, false);      // không requeue → đi DLX/DLQ
    } catch (TransientException ex) {
        channel.basicNack(tag, false, true);  // trả lại broker, broker requeue
    }
}
```

**Kafka — commit offset sau khi xử lý, giới hạn số record mỗi lần poll:**

```yaml
spring:
  kafka:
    consumer:
      max-poll-records: 100
      properties:
        max.poll.interval.ms: 300000
```

```java
@KafkaListener(topics = "orders", groupId = "order-worker", containerFactory = "batchFactory")
public void handle(List<ConsumerRecord<String, Order>> records, Acknowledgment ack) {
    for (var r : records) {
        orderService.process(r.value());
    }
    // commit offset của record cuối sau khi đã xử lý hết
    ack.acknowledge();
}
```

## 5) Trả lời Middle+

- **Ack = xác nhận đã xử lý xong**, nên ack **sau** khi business logic + persist thành công. Ack trước thì crash là mất message; ack sau thì crash thì message được requeue và xử lý lại → consumer phải **idempotent**.
- Biết phân biệt `basicNack(requeue=true)` (trả lại, xử lý lại) với `basicReject(requeue=false)` (bỏ, sang DLQ). Lỗi business → reject; lỗi tạm thời → nack có requeue (kèm retry giới hạn, không requeue vô hạn).
- **Prefetch**: đặt `prefetch_count` (RabbitMQ) / `max.poll.records` (Kafka) để giới hạn số message chưa ack. Giá trị nhỏ → fairness cao, latency thấp, throughput thấp; giá trị lớn → throughput cao nhưng dễ OOM và một consumer "chiếm" hết message.
- Kafka: **commit offset sau khi xử lý**; dùng `Acknowledgment` (manual) thay vì auto-commit để kiểm soát chính xác.

## 6) Trả lời Senior

- **Prefetch là backpressure ở tầng broker**. Không có nó, một consumer nhanh có thể giữ toàn bộ message chưa ack trong RAM → OOM, và starvation cho consumer khác. Nguyên tắc: `prefetch_count` nên ≥ số xử lý song song của bạn, và **nhỏ hơn** số message trong queue để message được chia đều ra nhiều consumer.
- **`max.poll.interval.ms` vs `session.timeout.ms`**: nếu thời gian xử lý batch vượt `max.poll.interval.ms`, consumer bị kick khỏi group → rebalance → xử lý lại message đang chạy dở. Cách xử lý: giảm `max.poll.records`, tăng `max.poll.interval.ms`, hoặc đẩy việc nặng sang thread pool và quản lý việc commit offset bằng tay (pause/resume partition).
- **Rebalance storm**: mỗi lần rebalance là một lần pause toàn group. Dùng **static membership** (`group.instance.id`) để consumer giữ nguyên partition sau restart, tránh rebalance oan. Với Kafka client mới dùng **cooperative-sticky** assignor thay vì eager (round-robin/range) để rebalance ít gián đoạn hơn.
- **Redelivery loop**: `requeue=true` vô hạn tạo vòng lặp nóng (poison message). Giới hạn bằng `x-death` header (RabbitMQ đếm số lần dead-letter) hoặc header `x-retry-count` tự quản lý, và có **retry queue có delay** thay vì requeue ngay.
- **Idempotency là bắt buộc** vì at-least-once: dùng `messageId`/idempotency key lưu unique constraint ở DB để xử lý lại không tạo side-effect trùng.
- **Observability**: metric `unacked_messages`, `consumer_lag`, `redelivery_rate`, số lần rebalance, thời gian xử lý p99. Tăng `redelivery_rate` là dấu hiệu consumer đang chậm hơn tốc độ nhận message — nếu `unacked` dồn lên dù đã đặt prefetch, thường là do xử lý quá chậm, cần giảm prefetch hoặc tách task.
- **RabbitMQ quorum queue** (v3.8+) cho HA: message được replicate, prefetch được tính theo consumer (unlimited vẫn nguy hiểm), và có poison message handling tốt hơn classic queue.
- **Kafka transaction** (`sendOffsetsToTransaction`) dùng khi cần consume → gửi tiếp → commit offset cùng một transaction, để tránh mất message khi crash giữa chừng.

## 7) Follow-up / pitfall

- **Pitfall 1**: **auto-ack** (ack trước khi xử lý) → mất message khi crash. Chỉ dùng khi xử lý thuần bộ nhớ và không quan tâm mất dữ liệu.
- **Pitfall 2**: **ack không trong `finally`** → nếu exception ném ra giữa chừng, message không bao giờ được ack và không bao giờ được nack → treo consumer. Luôn ack/nack trong `try/catch` đầy đủ.
- **Pitfall 3**: **ack với `multiple=true` sai thứ tự** → ack nhầm message chưa xử lý xong → mất dữ liệu. Chỉ dùng `multiple=true` khi xử lý cả lô theo thứ tự.
- **Pitfall 4**: **prefetch mặc định unlimited** của RabbitMQ → một consumer nuốt hết message, giảm hiệu quả dù số consumer tăng.
- **Pitfall 5**: **Kafka auto-commit** (`enable.auto.commit=true`) → offset có thể bị commit trước khi xử lý xong → mất message khi crash. Đặt `false` và commit thủ công.
- **Pitfall 6**: **quên `max.poll.records`** khi xử lý batch nặng → OOM hoặc vượt `max.poll.interval.ms` → rebalance liên tục.
- **Pitfall 7**: **ack trùng** (ack lại message đã ack) → channel đóng, mất connection. Cần cẩn thận khi retry thủ công.
- **Pitfall 8**: **requeue=true vô hạn** cho lỗi business → hot loop, log flood, CPU cháy.
- **Follow-up**: "Ack trước hay sau?" → Sau khi xử lý xong; chấp nhận duplicate (at-least-once) + idempotency, thay vì mất message.
- **Follow-up**: "Prefetch nên đặt bao nhiêu?" → Bằng số task xử lý song song của consumer, nhưng nhỏ hơn độ dài queue; tăng dần và quan sát `unacked` + `redelivery_rate`.
- **Follow-up**: "RabbitMQ và Kafka khác nhau ở ack thế nào?" → RabbitMQ ack từng message trả về broker; Kafka commit offset theo partition, là mốc "đã xử lý tới đâu".

## 8) 30 giây tóm tắt miệng

"Ack là bằng chứng bạn đã xử lý xong message: RabbitMQ thì `basicAck`/`basicNack` trả thẳng broker, Kafka thì commit offset. Nguyên tắc là xử lý xong mới ack — chấp nhận xử lý lại và bắt buộc idempotent, thay vì mất dữ liệu khi crash. Kèm theo đó là prefetch: giới hạn số message chưa ack để broker không đẩy hết hàng vào một consumer, vừa tránh OOM vừa giữ fairness, và giúp phát hiện consumer xử lý quá chậm. Ở tầng Senior thì còn phải quan tâm `max.poll.interval.ms` gây rebalance mất message, static membership để giảm rebalance storm, và metric redelivery/unacked để phát hiện consumer bị nghẽn."
