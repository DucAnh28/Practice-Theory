# CQRS và Event Sourcing — Tách lệnh với truy vấn, lưu trạng thái bằng event

- **Date:** 2026-12-02
- **Topic:** system-design
- **Level target:** Middle+ / Senior

## 1) Câu hỏi phỏng vấn

"Một hệ thống đặt vé có bảng `orders` vừa bị ghi liên tục vừa bị report query nặng, và ai cũng thanh 'sửa cái này phá cái kia'. Bạn sẽ dùng **CQRS** và **Event Sourcing** như thế nào? Khi nào nên dùng, khi nào không nên? Với Java/Spring thì implement ra sao, và rủi ro production là gì?"

---

## 2) Giải thích như trẻ lên 3

Hình dung quầy bán vé có **hai quầy**:

- **Quầy giao dịch** (command): có người xếp hàng, mỗi giao dịch ghi vào **sổ cái** (event log). Sổ chỉ ghi thêm, không sửa/xoá.
- **Quầy tra cứu** (query): có **bảng sao chép** hiển thị sẵn để mọi người xem nhanh, ai cũng đọc thoải mái.

- **Event Sourcing**: giữ **sổ cái** là nguồn sự thật. Muốn biết "đơn hàng hiện tại trạng thái gì" thì đọc sổ ra, cộng lại từ đầu.
- **CQRS**: tách **ghi** (đổi vào sổ) khỏi **đọc** (đọc bảng sao chép). Một bên nặng ghi, một bên nặng đọc — không đụng nhau.

Nếu quầy tra cứu hỏng thì **không mất đơn hàng**, chỉ cần dựng lại bảng sao chép từ sổ.

---

## 3) Giải thích đơn giản cho dev

**CQRS (Command Query Responsibility Segregation)** — không phải "một pattern của Java" mà là một **ranh giới thiết kế**:

| | Command (lệnh) | Query (truy vấn) |
|---|---|---|
| Ý nghĩa | Thay đổi trạng thái | Đọc trạng thái |
| Ví dụ | `PlaceOrder`, `CancelOrder` | `GetOrderDetail`, `RevenueReport` |
| Model | Aggregate ghi, có invariant, có transaction | DTO phẳng, denormalized, tối ưu đọc |
| Vật hành | Ít nhưng nặng, cần lock/transaction | Nhiều, nhẹ, có thể cache/scale ngang |

Ba mức độ áp dụng (đừng nhảy thẳng lên mức 3):

1. **Tách service/class**: 1 service cho ghi, 1 cho đọc — vẫn dùng chung 1 DB.
2. **Tách model + read DB**: ghi dùng model đầy đủ, đọc dùng DTO từ bảng riêng (denormalized).
3. **Tách hẳn store**: read side là DB riêng, đồng bộ bằng event.

**Event Sourcing** — lưu **event** (sự kiện đã xảy ra) thay vì lưu **state** (trạng thái hiện tại):

- Write side: ghi **append-only** event vào stream (EventStore, Kafka topic, bảng `events`).
- Read side: **projection** = cách fold các event thành view để đọc (bảng SQL, Redis, Elasticsearch).
- `Order(id=1)` hiện tại = `OrderPlaced` + `PaymentCaptured` + `OrderShipped` **cộng lại**.

Điểm mấu chốt: **event là sự thật đã xảy ra, không thể sửa**. Muốn "sửa" thì phát thêm event mới (`OrderCancelled`) hoặc bù trừ (`RefundIssued`).

**Vì sao Event Sourcing khó?** Vì hệ thống phải **replay** được: đọc lại toàn bộ event để dựng lại state. Nó đổi lấy khả năng audit đầy đủ, khôi phục trạng thái bất kỳ, và replay để test/sửa lỗi nghiệp vụ.

---

## 4) Ví dụ code đơn giản

Event (sự kiện) — dữ liệu bất biến:

```java
public sealed interface OrderEvent permits OrderPlaced, PaymentCaptured, OrderCancelled {
    long orderId();
    Instant at();
}

public record OrderPlaced(long orderId, long customerId, long amount) implements OrderEvent {
    public Instant at() { return Instant.now(); }
}
public record PaymentCaptured(long orderId, String txId) implements OrderEvent {
    public Instant at() { return Instant.now(); }
}
```

Aggregate — nơi giữ invariant, **quyết định** event tiếp theo:

```java
public class Order {
    private final long id;
    private OrderStatus status = OrderStatus.NEW;
    private final List<OrderEvent> changes = new ArrayList<>();

    // Rehydrate: khôi phục state từ event history (dùng khi replay)
    public static Order rehydrate(long id, List<OrderEvent> history) {
        Order o = new Order(id);
        history.forEach(o::apply);       // apply KHÔNG ghi thêm event
        o.changes.clear();
        return o;
    }

    public void pay(String txId) {
        if (status != OrderStatus.NEW) {
            throw new IllegalStateException("Order " + id + " không ở trạng thái NEW");
        }
        status = OrderStatus.PAID;         // invariant được bảo vệ ở đây
        changes.add(new PaymentCaptured(id, txId));
    }

    private void apply(OrderEvent e) {
        if (e instanceof PaymentCaptured p) status = OrderStatus.PAID;
        if (e instanceof OrderCancelled c) status = OrderStatus.CANCELLED;
    }

    public List<OrderEvent> pendingChanges() { return List.copyOf(changes); }
    public OrderStatus status() { return status; }
}
```

Application service — transaction 1: ghi event:

```java
@Transactional
public void pay(long orderId, String txId) {
    Order order = eventStore.load(Order.class, orderId)   // đọc event + fold
            .orElseThrow(() -> new NotFoundException(orderId));
    order.pay(txId);
    eventStore.append(orderId, order.pendingChanges(), "order-" + orderId);
}
```

Projection — transaction 2, **idempotent**, cập nhật read model:

```java
@KafkaListener(topics = "order-events")
public void onEvent(OrderEvent e) {
    // upsert theo id -> chạy lại nhiều lần vẫn cho cùng kết quả
    if (e instanceof PaymentCaptured p) {
        jdbc.update("UPDATE order_view SET status='PAID', tx_id=? WHERE id=?",
                p.txId(), p.orderId());
    }
}
```

> **Lưu ý phổ biến:** 2 bước (ghi event, cập nhật projection) **không atomic** → đây chính là lý do projection phải **idempotent** và có cơ chế **rebuild** (`replay` toàn bộ event để dựng lại read model).

---

## 5) Trả lời Middle+

- **CQRS** = tách **mô hình ghi** (aggregate, đầy đủ business rule, có transaction) và **mô hình đọc** (DTO phẳng, denormalized, tối ưu cho query). Hai bên có thể dùng chung DB.
- **Event Sourcing** = lưu **event** làm source of truth, state hiện tại là **fold** của các event. Event **append-only**, bất biến, có `eventId`, `aggregateId`, `version`, `timestamp`, `payload`, `metadata`.
- **Projection/read model** được cập nhật bởi consumer; vì cập nhật không atomic với việc ghi event → projection phải **idempotent** (upsert theo id) và phải có **cơ chế rebuild** khi logic projection sai.
- Khi nào dùng: nghiệp vụ có **audit/history rõ ràng** (order, ledger, giao dịch tài chính), cần **replay** để tính lại số liệu, hoặc model đọc và ghi **xung đột** (ghi nặng + query nặng).
- Khi nào **không** dùng: hệ thống CRUD đơn giản, đọc-ghi đều nhẹ, đội ngũ chưa có kinh nghiệm vận hành event-driven. Khi đó dùng **transactional outbox + read model** là đủ.

---

## 6) Trả lời Senior

1. **Đánh đổi thật — đừng nói quá**: Event Sourcing đổi lấy **audit + khả năng replay + lịch sử đầy đủ**, đổi lại mất: truy vấn hiện tại phải đọc projection (nếu projection hỏng thì **mất dữ liệu hiển thị**, dù event vẫn còn); schema event **gắn với đời**, không sửa được nữa → cần **versioning** (`eventVersion`, `upcaster` để đọc event cũ); công sức vận hành cao hơn nhiều.
2. **Event schema là hợp đồng không đổi được**: dùng **Avro/Protobuf + Schema Registry**, `compatibility = BACKWARD` (consumer mới đọc được event cũ), và **upcaster** để chuẩn hoá event cũ khi đọc. Đừng bao giờ `delete`/`rename` field trong event.
3. **Concurrency**: nhiều writer trên cùng aggregate → **optimistic concurrency** bằng `version` (đúng 1 sự kiện đúng 1 lần), không dùng lock phân tán. Append event phải là **compare-and-set** trên `(aggregateId, version)` → tránh lost update.
4. **Read model phình to**: mỗi use case một projection → nhiều bảng, nhiều consumer, nhiều điểm hỏng. Cần **chiến lược projection**: build-time (replay khi deploy) hoặc **on-demand** (fold khi đọc, dùng cho báo cáo hiếm) hoặc **live** (streaming, dùng cho màn hình vận hành).
5. **Rebuild là hoạt động vận hành, không phải việc tình cờ**: phải có **projection version** trong mỗi event, script replay toàn bộ, **backfill theo lô** (không rebuild cả hệ thống trong giờ cao điểm), và **dual-write** khi chuyển sang projection mới để so sánh kết quả (verify checksum).
6. **Event Store chọn loại gì?** Kafka (replay tốt, nhưng không có point lookup theo `aggregateId` → cần index phụ), EventStoreDB (đúng ngữ nghĩa event store, hỗ trợ optimistic concurrency), hay **bảng `events` trong PostgreSQL** (đơn giản, `SELECT ... ORDER BY version`, nhưng dễ phình → cần partition theo thời gian + index `(aggregate_id, version)`).
7. **Snapshot**: stream dài thì replay rất chậm → lưu **snapshot** (state tại version N) và chỉ replay từ N+1. Snapshot phải **atomic** với event log, và cần chính sách xoá/compact event cũ (GDPR "quyền được quên" → event chứa PII là vấn đề lớn, phải mã hoá hoặc tách PII ra khỏi event).
8. **Observability**: theo dõi **projection lag** (event đã ghi nhưng read model chưa cập nhật) — đây là SLI số 1; thêm `replay duration`, `event schema version distribution`, `dead-letter` cho event không xử lý được.
9. **Không phải ai cũng cần**: với phần lớn hệ thống CRUD, **outbox + projection bảng đọc** đã giải quyết được 80% vấn đề với 20% công sức. Event Sourcing chỉ đáng khi **luật nghiệp vụ thực sự dựa trên lịch sử** (tính lãi, tính điểm thưởng, audit bắt buộc, tái tạo state).

---

## 7) Follow-up / pitfall

**Q:** "Event Sourcing khác Outbox thế nào?"
**A:** Outbox = giữ **state** trong DB và dùng event chỉ để **đồng bộ sang nơi khác** (nơi khai báo event là nguồn sự thật vẫn là DB). Event Sourcing = **event mới là nguồn sự thật**, state chỉ là projection. Outbox rẻ hơn nhiều và đủ dùng cho 90% trường hợp.

**Q:** "Có mất đơn hàng không nếu projection hỏng?"
**A:** Không mất event, nhưng **read model sai** → người dùng thấy dữ liệu cũ. Phải có cơ chế **rebuild projection** từ event log + **alert khi lag vượt ngưỡng**. Đây là trade-off cốt lõi.

**Q:** "2 giao dịch (ghi event, cập nhật projection) có atomic không?"
**A:** Không, và không nên cố làm atomic bằng distributed transaction. Giải pháp: **projection idempotent** (upsert theo `eventId`/`aggregateId`) + **eventual consistency** + **rebuild** khi cần.

**Q:** "Event có được sửa/xoá không?"
**A:** Về mặt kỹ thuật event store thường cho phép "corrective event" (bù trừ) nhưng **không được sửa lịch sử**. Nếu cần xoá (GDPR) → tách PII ra khỏi event, lưu ở nơi có thể xoá, event chỉ giữ `customerId`.

**Pitfall hay gặp:**

- Dùng chung 1 entity model cho cả ghi lẫn đọc → **không phải CQRS**, chỉ là 2 tầng trên cùng bảng, không được lợi gì.
- Projection **không idempotent** → chạy lại event (retry, replay) là **nhân đôi** dữ liệu (VD cộng tiền 2 lần).
- Sửa/đổi tên field trong event cũ → consumer cũ lỗi deserialize → **pipeline hỏng lúc deploy**.
- Không có `version`/`aggregateId` trong event → không replay đúng thứ tự, không optimistic concurrency.
- Rebuild projection **lúc cao điểm** → chặn hết traffic; phải backfill theo lô + dual-write.
- Dùng Event Sourcing cho hệ thống CRUD đơn giản → **chi phí vận hành vượt xa giá trị**.
- Nhét **PII vào event** → không xoá được khi có yêu cầu bảo vệ dữ liệu cá nhân.
- Coi event store là "database thay thế" rồi query bằng SQL phức tạp → tự tạo lại 1 DB mà còn chậm hơn.

---

## 8) 30 giây tóm tắt miệng

"CQRS là tách mô hình ghi (aggregate có invariant, có transaction) khỏi mô hình đọc (DTO denormalized tối ưu cho query) — và tôi áp dụng ở 3 mức, từ tách service cho tới tách hẳn read DB. Event Sourcing là mức đi sâu hơn: lưu event làm nguồn sự thật, state chỉ là kết quả fold. Nó đổi lấy audit đầy đủ và khả năng replay để tính lại số liệu, nhưng đổi lại phải chấp nhận event schema không đổi được nữa, cần versioning và upcaster, và phải có cơ chế rebuild projection khi read model hỏng. Điểm hay hỏi nhất là **tính nhất quán**: ghi event và cập nhật projection không atomic, nên projection phải idempotent, và projection lag là SLI cần alert sớm. Với hệ thống CRUD thông thường thì tôi chọn transactional outbox + read model là đủ, chỉ dùng Event Sourcing khi luật nghiệp vụ thực sự dựa trên lịch sử — ledger, điểm thưởng, audit bắt buộc."
