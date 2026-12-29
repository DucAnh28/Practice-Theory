# Cursor-based pagination: offset hỏng, cursor ổn định

- **Date:** 2026-12-29
- **Topic:** system-design
- **Level target:** Middle+ / Senior

## 1) Câu hỏi phỏng vấn

"API list của bạn phân trang thế nào? Vì sao `OFFSET` lại chậm dần theo page, và **cursor-based pagination** giải quyết vấn đề gì? Khi nào nên dùng cursor thay vì offset?"

---

## 2) Giải thích như trẻ lên 3

Hình dung quán cà phê xếp 10.000 ly trên kệ.

- **Offset pagination** = "Cho tôi 101 ly trở đi" → mỗi lần phải **đếm lại từ đầu** 100 ly để biết bắt đầu từ đâu. Càng về sau càng mệt.
- **Cursor pagination** = "Cho tôi 100 ly gần nhất trước mốc thời gian 10:00" → đi thẳng tới vị trí đó, không cần đếm.

Và nếu có người mới chen vào kệ giữa lúc bạn đang lật trang → **offset sẽ lặp hoặc bỏ sót món**, cursor thì không.

---

## 3) Giải thích đơn giản cho dev

**Offset pagination**: `SELECT ... ORDER BY id LIMIT 20 OFFSET 10000`.

- Offset lớn → DB phải **scan rồi bỏ** 10.000 dòng → latency tăng tuyến tính, page càng sâu càng chậm.
- Nhạy cảm với **dữ liệu thay đổi giữa chừng**: có record mới chen vào → các record cũ bị đẩy lùi 1 vị trí → page 2 có thể trùng record đã thấy ở page 1, và 1 record bị bỏ sót.
- Deep pagination (`OFFSET 100000`) là nguồn kinh điển của query chậm trên API list.

**Cursor pagination**: client gửi **con trỏ** của trang trước, server trả về con trỏ kế tiếp.

```sql
-- keyset pagination
SELECT * FROM orders
WHERE (created_at, id) < (:lastCreatedAt, :lastId)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

- Điều kiện trên **cột khóa sắp xếp** (sort key) → DB dùng được index, không phải offset.
- Con trỏ **encode** (thường là base64 của `created_at + id`, có thể ký HMAC để chống sửa) chứ không phải số thứ tự tuyệt đối.
- Ổn định: record mới chèn vào không làm lệch các trang đã xem, vì điều kiện so sánh theo giá trị khóa chứ không theo vị trí.

**Quy ước bắt buộc:** sort key phải **unique + deterministic** ( ví dụ `created_at, id` ), nếu không sẽ có record trùng hoặc mất khi có hai record cùng `created_at`.

---

## 4) Ví dụ code đơn giản

**Encode/decode cursor (Spring Boot):**

```java
public record Cursor(String createdAt, String id, String value) {
    // value = base64url("2026-12-29T10:00:00Z|12345")
    public static Cursor encode(OffsetDateTime t, long id) {
        String raw = t.toString() + "|" + id;
        String value = Base64.getUrlEncoder().withoutPadding()
                .encodeToString(raw.getBytes(StandardCharsets.UTF_8));
        return new Cursor(t.toString(), Long.toString(id), value);
    }

    public static Cursor decode(String cursor) {
        String raw = new String(Base64.getUrlDecoder().decode(cursor), StandardCharsets.UTF_8);
        String[] parts = raw.split("\\|");
        return new Cursor(parts[0], parts[1], cursor);
    }
}
```

**Repository query (JPA):**

```java
@Query("""
       select o from Order o
       where (o.createdAt, o.id) < (:at, :id)
       order by o.createdAt desc, o.id desc
       """)
List<Order> nextPage(@Param("at") OffsetDateTime at, @Param("id") Long id, Pageable pageable);
```

**Controller:**

```java
@GetMapping("/orders")
public Page<OrderDto> list(@RequestParam(required = false) String cursor,
                            @RequestParam(defaultValue = "20") int size) {
    Pageable pageable = PageRequest.of(0, Math.min(size, 100));  // chỉ lấy 1 trang
    List<Order> orders = (cursor == null)
            ? orderRepository.findFirstByOrderByCreatedAtDescIdDesc(pageable)
            : orderRepository.nextPage(Cursor.decode(cursor).at(), Long.parseLong(Cursor.decode(cursor).id()), pageable);

    String next = orders.isEmpty() ? null
            : Cursor.encode(orders.get(orders.size() - 1).getCreatedAt(),
                            orders.get(orders.size() - 1).getId()).value();
    return new PageDto<>(orders.stream().map(OrderDto::from).toList(), next);
}
```

---

## 5) Trả lời Middle+

- **Offset**: đơn giản, client tự biết page number, nhưng page sâu thì DB phải scan bỏ N dòng → chậm dần.
- **Cursor (keyset)**: client nhận `nextCursor` từ server, server encode sort key của record cuối trang → điều kiện so sánh trực tiếp trên index, chi phí gần như không đổi theo độ sâu trang.
- Ưu điểm lớn nhất của cursor: **ổn định khi dữ liệu thay đổi** (có insert mới) — không lặp/mất record như offset.
- Trade-off: client **không nhảy ngang** được (không có "đến trang 57"), phải duyệt tuần tự từ đầu → không phù hợp use case cần nhảy trang ngẫu nhiên.
- Sort key phải unique: dùng `(created_at, id)` chứ không chỉ `created_at`.

---

## 6) Trả lời Senior

**Trade-off chính:**

| | Offset | Cursor |
|---|---|---|
| Độ sâu trang | O(offset) → chậm dần | O(log N) → ổn định |
| Nhảy trang ngẫu nhiên | Có | Không |
| Tính nhất quán khi insert | Lặp/mất record | Ổn định |
| Vị trí trong DB | Phụ thuộc thứ tự vật lý | Không có khái niệm "thứ N" |

**Vấn đề production cần biết:**

- **Hot key / deep pagination**: API cho phép `?page=100000` là lỗ hổng DoS — attacker đẩy offset cực lớn để bắt DB scan. Nên **cap offset** hoặc chỉ cho cursor.
- **Consistency với replica**: query chạy trên read replica có độ trễ → cursor có thể trả về record vừa ghi (chưa nhìn thấy) hoặc bỏ sót. Fix: đọc **sort key từ primary** rồi đọc dữ liệu từ replica, hoặc đọc primary cho các request "xem mới nhất".
- **Index phải khớp**: `ORDER BY created_at DESC, id DESC` cần **composite index** `(created_at, id)`; nếu thiếu, cursor cũng chậm như offset.
- **Tombstone/soft delete**: nếu lọc `deleted = false` trong query nhưng cursor dựa trên cột khác → số lượng record trả về mỗi trang không cố định, cần `limit + 1` để biết còn trang sau không.
- **Security**: cursor **không nên để lộ PII** (email, số điện thoại) vì nó bị lưu trong log và analytics; tốt hơn dùng khóa opaque (UUID/snowflake) hoặc **ký HMAC** để chống client tự chế cursor nhảy lung tung.
- **Có cần offset không?** Với API admin cần "đến trang N" → giữ offset nhưng **giới hạn** `offset <= 10000` và cảnh báo khi vượt.
- **Count tổng**: `COUNT(*)` trên bảng lớn rất tốn; trả `hasMore` bằng cách fetch `size + 1` thay vì count chính xác.
- **Observability**: log `cursor decode fail` — cursor hỏng thường do client tự chế; nên trả 400 với message rõ thay vì 500.
- **Migration**: khi đổi cấu trúc cursor (thêm cột sort key), cursor cũ sẽ không decode được → cần version trong payload (`v1`) và xử lý fallback.

---

## 7) Follow-up / pitfall

**Q:** "Client muốn nhảy tới trang 50 thì sao?"
**A:** Với cursor thuần thì không nhảy được. Giải pháp: cursor **encode cả page offset lẫn sort key** (hybrid), hoặc thêm API riêng `GET /orders/{id}` để điều hướng bằng ID đã biết. Nếu use case bắt buộc nhảy trang → dùng offset nhưng phải có index phù hợp và giới hạn độ sâu.

**Q:** "Cursor encode kiểu gì cho an toàn?"
**A:** Base64 URL-safe của `sortKey + id`, **kèm HMAC** để client không tự sửa. Payload nên có `version` để tương thích ngược.

**Q:** "Offset bao nhiêu thì chậm?"
**A:** Tùy index và độ rộng dòng, nhưng thường **vài nghìn** là đã thấy rõ; với bảng hàng triệu dòng và `ORDER BY` không có index, vài chục nghìn là đau. Có thể `EXPLAIN` xem "rows examined" so với "rows returned".

**Q:** "Có nên cache trang đầu không?"
**A:** Được, nhưng cache phải có TTL ngắn và **cache key theo sort key chứ không theo page number** — nếu cache theo offset thì lại quay lại vấn đề dữ liệu không nhất quán.

**Pitfall hay gặp:**

- **Sort key không unique** → dùng `created_at` đơn thuần là thiếu record khi trùng timestamp.
- **Không có composite index** khớp `ORDER BY` → cursor biến thành offset ngầm, vẫn chậm.
- **Dùng `id` tăng dần làm sort key** → an toàn về thứ tự, nhưng **lộ số lượng bản ghi** tổng (đếm ngược ra) và không ổn định nếu ID không phải auto-increment thuần.
- **Dữ liệu bị xóa giữa chừng** → cursor trỏ tới record đã mất vẫn hoạt động (vì dựa trên giá trị khóa, không cần record tồn tại) — đây là ưu điểm, nhưng cần biết để không "fix" nhầm.
- **Offset + `ORDER BY` không có index** → DB full scan rồi sort, tệ nhất.
- **Client tự chế cursor** để nhảy lung tung → cần ký HMAC.
- **Tính nhất quán**: đọc cursor trên replica có lag → mất/ trùng record; dùng `created_at` làm khóa giúp giảm hiện tượng này.

---

## 8) 30 giây tóm tắt miệng

"Offset pagination dùng LIMIT/OFFSET nên page càng sâu càng chậm vì DB phải scan rồi bỏ N dòng, và khi có dữ liệu mới chen vào thì record bị lặp hoặc mất. Cursor pagination — còn gọi là keyset pagination — encode sort key của record cuối trang rồi query bằng điều kiện so sánh trực tiếp trên cột khóa, nên chi phí không tăng theo độ sâu và ổn định khi dữ liệu thay đổi. Đổi lại client không nhảy được tới trang ngẫu nhiên, nên tôi chọn cursor cho API list dữ liệu lớn và giữ offset cho các API admin có phân trang theo số trang, kèm giới hạn offset tối đa để tránh bị lạm dụng. Với cursor tôi luôn đòi sort key unique như created_at kèm id, index composite khớp ORDER BY, và ký HMAC để client không tự chế cursor — kèm chú ý độ trễ read replica khiến cursor đọc thiếu record."
