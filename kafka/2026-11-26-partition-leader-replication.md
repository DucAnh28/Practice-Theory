# Kafka Partition, Leader Election và Replication

- **Date:** 2026-11-26
- **Topic:** kafka
- **Level target:** Middle+ / Senior

## 1) Câu hỏi phỏng vấn

"Mỗi partition của Kafka có 1 leader và nhiều follower. Khi leader chết thì chuyện gì xảy ra? `min.insync.replicas` và `acks=all` quyết định điều gì? Vì sao follower bị lag quá thì producer có thể bị từ chối dữ liệu?"

## 2) Giải thích như trẻ lên 3

Kafka chia cuốn sổ thành nhiều **tập giấy** (partition). Mỗi tập có 1 bản gốc (leader) và vài bản sao (follower) nằm ở máy khác.

- Khi bản gốc hỏng, các bản sao bầu ra bản gốc mới → ai đó phải làm bản gốc, còn lại làm bản sao.
- Mỗi lần ghi vào bản gốc, bản gốc gửi cho tất cả bản sao và chỉ trả về "OK" cho bạn khi **đủ số bản sao** đã ghi xong (theo `min.insync.replicas`).
- Nếu bạn yêu cầu ghi quá chắc (`acks=all`) mà số bản sao đang lag không đủ, Kafka **từ chối** ghi để không mất dữ liệu — bạn phải xử lý lỗi này.

## 3) Giải thích đơn giản cho dev

- **Partition** là đơn vị lưu trữ và song song hoá. Mỗi partition có 1 **leader** (phục vụ đọc/ghi) và N-1 **follower** (chỉ sao chép dữ liệu).
- **Producer** luôn gửi tới leader của partition. Leader append record vào log, đồng thời replicate tới followers. Chỉ khi đủ follower đồng bộ mới ack.
- **Leader election**: khi leader chết hoặc ngắt kết nối, các follower ứng cử, broker gọi là leader nhiều nhất trong ISR được bầu làm leader mới. Cơ chế này dựa trên **epoch** (kỳ hạn nhiệm kỳ) để chống "split brain" — broker cũ quay lại vẫn là leader của epoch cũ nên bị chặn.
- **`acks` (producer config)**:
  - `acks=0`: không chờ ack → nhanh nhất, mất data không biết.
  - `acks=1`: chỉ chờ leader ghi xong → leader chết ngay sau đó là mất record.
  - `acks=all` (mặc định từ Kafka 3.0): chờ **tất cả ISR** ghi xong → an toàn nhất, chậm hơn, phụ thuộc `min.insync.replicas`.
- **`min.insync.replicas`**: số replica tối thiểu phải đồng bộ để partition được coi là "healthy" (write-allowed). Ví dụ RF=3, `min.insync.replicas=2` → khi chỉ còn 1 replica healthy thì partition bị đánh dấu **under-replicated** và producer với `acks=all` sẽ nhận `NotEnoughReplicasException` thay vì ghi mất.
- **`unclean.leader.election.enable`** (mặc định `false`): cho phép bầu leader mà **không** nằm trong ISR. Chỉ bật `true` khi mất dữ liệu chấp nhận được — nếu không, dữ liệu đã commit có thể bị mất (violation của durability).

## 4) Ví dụ code đơn giản

```bash
# Topic 3 partition, mỗi partition 3 replica trên 3 broker
kafka-topics.sh --create --topic orders \
  --partitions 3 --replication-factor 3 \
  --config min.insync.replicas=2

# Xem tình trạng replica / ISR
kafka-topics.sh --describe --topic orders
# Partition: 0  Leader: 2  Replicas: 2,0,1  Isr: 2,0,1
# Partition: 1  Leader: 0  Replicas: 0,2,1  Isr: 0,2       <- follower 1 đang lag
```

```java
Properties props = new Properties();
props.put("bootstrap.servers", "broker1:9092,broker2:9092,broker3:9092");
props.put("key.serializer", "org.apache.kafka.common.serialization.StringSerializer");
props.put("value.serializer", "org.apache.kafka.common.serialization.StringSerializer");
props.put("acks", "all");                  // chờ đủ ISR
props.put("retries", Integer.MAX_VALUE);
props.put("delivery.timeout.ms", "120000");
props.put("max.in.flight.requests.per.connection", 5);
props.put("enable.idempotence", "true");   // mặc định true khi acks=all + retries>0

KafkaProducer<String, String> producer = new KafkaProducer<>(props);
producer.send(new ProducerRecord<>("orders", "order-123", "{\"status\":\"PAID\"}"))
        .whenComplete((meta, ex) -> {
            if (ex != null) {
                // NotEnoughReplicasException: partition under-replicated -> có thể retry có backoff
                log.warn("send failed, partition under-replicated", ex);
            } else {
                log.info("sent to partition={} offset={}", meta.partition(), meta.offset());
            }
        });
producer.close();
```

## 5) Trả lời Middle+

- Partition = đơn vị song song hoá. Mỗi partition 1 leader + N-1 follower; producer ghi vào leader, leader replicate xuống follower.
- Consumer đọc từ leader (hoặc follower đã đồng bộ với `follower.fetch.replication.threshold`), nên **độ trễ đọc phụ thuộc độ trễ replicate**.
- Với `acks=all` + `min.insync.replicas=2` (RF=3): producer chỉ được ack khi **ít nhất 2** replica đã ghi, tức kể cả khi 1 broker chết thì dữ liệu vẫn còn và vẫn đảm bảo không mất record đã commit.
- `acks=1` nhanh hơn nhưng khi leader chết ngay sau khi ghi (trước khi replicate xong) record đó mất.
- Nếu số replica healthy < `min.insync.replicas`, partition bị đánh dấu **under-replicated** → producer với `acks=all` nhận `NotEnoughReplicasException`. Đây là hành vi **đúng** (fail-fast thay vì mất dữ liệu), cần retry có backoff + jitter, và có fallback nếu nghiệp vụ chấp nhận mất dữ liệu.
- Với idempotence bật (mặc định khi `acks=all`), retry trong phạm vi `delivery.timeout.ms` sẽ không sinh duplicate.

## 6) Trả lời Senior

Ở production mình băm mấy điểm sau:

1. **Durability vs availability**: `acks=all` + `min.insync.replicas=RF-1` đánh đổi availability lấy durability. Khi 1 broker chết, partition vẫn write được nhưng **không** ở mức chống chịu 2 lỗi đồng thời. Muốn "chịu được N broker chết mà vẫn ghi" thì cần `min.insync.replicas = RF - N` và đủ replica thực tế. Ngược lại, set `min.insync.replicas=1` với `acks=all` → coi như mất đảm bảo, vì leader ghi xong là được ack dù follower chưa có dữ liệu.
2. **Unclean leader election**: mặc định `false` là đúng — broker bị "network partition" không được bầu leader vì nó có thể đã mất dữ liệu. Bật `true` để "giữ sống" hệ thống đánh đổi bằng **mất dữ liệu đã commit**, vi phạm guarantee. Chỉ dùng trong trường hợp mất dữ liệu chấp nhận được và có cơ chế rebuild từ nguồn khác.
3. **Consumer đọc follower**: mặc định follower bị trễ quá `replica.lag.time.max.ms` sẽ bị loại khỏi ISR và consumer chỉ đọc leader → tăng độ trễ cho consumer. Tune `replica.lag.time.max.ms` và `num.replica.fetchers` để cân bằng.
4. **Rebalance + hot partition**: nếu key hash dồn vào 1 partition, partition đó vừa nóng vừa là nút thắt cổ chai. Dùng key phân tán hoặc `DefaultPartitioner` với murmur2; với workload rất lớn, cân nhắc phân tầng key thủ công (`partition=0..N` explicit) để tránh lệch.
5. **Leader election + ZK-less (KRaft)**: Kafka 3.x dùng KRaft — metadata và leader election qua quorum `__cluster_metadata` thay vì ZooKeeper. Nghĩa là **mất quorum metadata = cả cluster không hoạt động**, cần `controller.quorum.voters` có 3 node và theo dõi tình trạng quorum.
6. **Quan sát**: monitor `UnderReplicatedPartitions`, `OfflinePartitionsCount`, `LeaderElectionRateAndTimeMs`, `MinISR` per topic (JMX/Confluent metrics), `kafka-consumer-groups --describe` để xem lag. Alert khi URP > 0 kéo dài — thường là dấu hiệu disk chậm, network chật, hoặc broker vừa restart.
7. **Multi-AZ / rack awareness**: đặt replica trên 3 AZ (`broker.rack`) và dùng follower fetch tới rack khác để tránh cả AZ cùng chết. Trade-off: tăng latency của replicate.
8. **Migration & thay đổi cấu hình**: tăng `min.insync.replicas` phải làm **từ từ** (đổi lên rồi hạ xuống), vì tăng đột ngột sẽ làm partition không write được khi đang có replica lag. Đổi `replication-factor` cần `kafka-reassign-partitions`, không sửa tay.

## 7) Follow-up / pitfall

**Q:** "Leader chết thì mất bao lâu để có leader mới?"
**A:** Phụ thuộc `session.timeout.ms` (client) và `broker.heartbeat.interval.ms` — leader phát hiện follower chết sau vài giây, sau đó broker đi tìm và bầu leader mới. Tổng thời gian stop-the-world thường vài giây → vài chục giây tuỳ cấu hình. Dùng `ControlledShutdown`/rolling restart để giảm tác động.

**Q:** "Producer với `acks=all` báo `NotEnoughReplicasException` thì xử lý sao?"
**A:** Đây là tín hiệu hệ thống đang mất khả năng chịu lỗi, không phải lỗi cấu hình. Retry với exponential backoff + jitter, có circuit breaker để không dồn tải. Nếu nghiệp vụ chịu được mất (log telemetry, metric), có thể fallback sang `acks=1` cho tới khi cluster hồi phục — nhưng phải ghi nhận rõ rằng dữ liệu đó không còn chắc chắn.

**Q:** "`acks=all` + `enable.idempotence=true` có bảo đảm exactly-once không?"
**A:** Không. Idempotence chỉ chống duplicate do **retry trong cùng producer session**. Exactly-once thật (read-process-write) cần **transaction** (`transactional.id` + `sendOffsetsToTransaction`) và consumer đọc ở chế độ `isolation.level=read_committed`. Trong cả hai trường hợp, business logic phía dịch vụ vẫn nên có idempotency key ở DB.

**Q:** "Có thể đọc trực tiếp từ follower không?"
**A:** Được, bằng `follower.fetch.replication.threshold` (số replica mà consumer được phép đọc từ, tính từ leader). Trade-off: độ trễ đọc thấp hơn (không phải chờ leader), nhưng dữ liệu có thể chưa đủ "mới" và follower lag làm consumer đọc trễ hơn so với leader tùy độ trễ replicate.

**Pitfall:**
- Set `min.insync.replicas` = `replication-factor` → chỉ cần 1 broker chết là **toàn bộ topic ngừng ghi**. Dùng `RF-1` là mặc định lý thuyết an toàn.
- `acks=1` tưởng "an toàn" vì "leader đã nhận" — thực tế khi leader chết ngay sau đó, record chưa replicate sẽ mất.
- `unclean.leader.election.enable=true` (mặc định `false`) — bật "cho sống" là mất dữ liệu đã commit.
- Producer cũ (Kafka < 3.0) `acks=all` **không** mặc định bật idempotence → retry vẫn sinh duplicate.
- Tăng `min.insync.replicas` đột ngột khi đang có replica lag → partition ngừng ghi, backlog dồn dập.
- `replication.factor=1` cho topic tạm/backup → không có bản sao, mất broker là mất topic.
- Đặt tất cả replica trên cùng rack/AZ → chết cả AZ là mất toàn bộ dữ liệu topic.

## 8) 30 giây tóm tắt miệng

"Kafka chia topic thành partition, mỗi partition có 1 leader và các follower; producer luôn ghi vào leader, leader replicate xuống follower rồi mới ack. Với `acks=all` và `min.insync.replicas=RF-1`, Kafka chỉ nhận ghi khi đủ số replica đồng bộ — nếu thiếu thì trả `NotEnoughReplicasException` để fail-fast thay vì mất dữ liệu. Khi leader chết, các follower trong ISR bầu leader mới theo epoch nên tránh split-brain; `unclean.leader.election.enable` mặc định `false` vì bật lên có thể mất dữ liệu đã commit. Vận hành thì cần theo dõi UnderReplicatedPartitions, đặt replica trên nhiều AZ, và tăng `min.insync.replicas` từ từ để không chặn ghi."
