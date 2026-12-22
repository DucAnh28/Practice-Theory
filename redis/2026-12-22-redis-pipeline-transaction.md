# Redis Pipeline & Transaction (MULTI/EXEC) — Giảm RTT, Ghi nhóm lệnh

- **Date:** 2026-12-22
- **Topic:** redis
- **Level target:** Middle+ / Senior

## 1) Câu hỏi phỏng vấn

"Ứng dụng cần đọc/ghi hàng trăm key Redis trong 1 vòng lặp. Bạn gọi `GET` từng cái thì chậm và tốn RTT. `Pipeline` khác `MULTI/EXEC` ở chỗ nào? Khi nào nên dùng cái nào, và `MULTI` có bảo đảm tính cô lập (isolation) không?"

## 2) Giải thích như trẻ lên 3

- Gọi `GET` 100 lần = **100 chuyến đi về** (mỗi lần phải chờ server trả lời rồi mới gửi lệnh tiếp theo) → rất lâu.
- **Pipeline** = bạn **xếp hàng 100 câu lệnh vào 1 phong bì**, gửi 1 lần, server xử lý tuần tự rồi gửi **100 câu trả lời về 1 lần**. Nhanh hơn nhiều vì giảm số lần đi về.
- **MULTI/EXEC** = bạn **dánh dấu "bắt đầu giao dịch"**, xếp lệnh, rồi `EXEC` → server gom tất cả lệnh trong đó lại **chạy liên tục không bị lệnh nào khác chen vào**, và trả về kết quả cả gói.
- Nhưng `MULTI` **không phải là khóa**: lệnh của người khác vẫn có thể đọc được dữ liệu **giữa** các lệnh của bạn (chỉ đảm bảo không có lệnh *khác* chen vào giữa, không đảm bảo dữ liệu bạn đọc là nhất quán).

## 3) Giải thích đơn giản cho dev

- **Pipeline**: client gom N lệnh → gửi 1 lần qua socket → Redis xử lý **tuần tự trên 1 thread** (không song song) → trả N kết quả. Lợi ích chính là **giảm RTT/network overhead**, không phải tăng throughput CPU phía server.
- **MULTI/EXEC**: `MULTI` mở "khối", mọi lệnh sau đó chỉ được **xếp vào hàng đợi** (trả về `QUEUED`), `EXEC` mới thực thi. Giữa `MULTI` và `EXEC`, **không có lệnh của client khác** chen vào được (đảm bảo *atomicity* theo lệnh, không phải theo transaction kiểu ACID của SQL).
- Không có `ROLLBACK` khi có lỗi giữa chừng: nếu 1 lệnh trong nhóm sai type → lệnh đó trả lỗi, **các lệnh còn lại vẫn chạy**. Cần kiểm tra từng kết quả.
- **`WATCH`** (optimistic locking) + `MULTI/EXEC`: `WATCH key` → đọc → nếu giá trị bị đổi bởi client khác trước lúc `EXEC` thì `EXEC` trả lỗi `nil` (abort) → bạn thử lại. Đây mới là cách đạt **optimistic concurrency**.
- **Round trip thực tế**: LAN ~0.1–0.5ms, Internet/VPN ~20–50ms. Pipeline 100 lệnh giảm 100 RTT xuống 1 (+1 RTT nhận đáp án).

## 4) Ví dụ code đơn giản

```java
// 1) Pipeline — gom lệnh, gửi 1 lần
redisTemplate.executePipelined((RedisCallback<Object>) conn -> {
    conn.stringCommands().get("user:1".getBytes());
    conn.stringCommands().get("user:2".getBytes());
    conn.stringCommands().get("user:3".getBytes());
    return null;
}); // trả về List<Object>

// 2) MULTI/EXEC — nhóm lệnh nguyên tử
List<Object> result = redisTemplate.execute(new SessionCallback<>() {
    @Override
    public Object execute(RedisOperations ops) {
        ops.multi();                      // mở khối
        ops.opsForValue().set("k1", "v1");
        ops.opsForValue().set("k2", "v2");
        return ops.exec();               // chạy cả nhóm -> List<Object>
    }
});

// 3) WATCH — optimistic locking, phải dùng cùng 1 connection
redisTemplate.execute(new SessionCallback<>() {
    @Override
    public Object execute(RedisOperations ops) {
        ops.watch("counter");
        Integer cur = ops.opsForValue().get("counter");
        int next = (cur == null ? 0 : cur) + 1;
        ops.multi();
        ops.opsForValue().set("counter", String.valueOf(next));
        List<Object> res = ops.exec();   // null => key đã bị đổi, abort
        return res;
    }
});
```

## 5) Trả lời Middle+

- Dùng **Pipeline** khi cần **nhiều lệnh độc lập** (đọc nhiều key, batch write) — giảm RTT, code gọn, không cần transaction.
- Dùng **`MULTI/EXEC`** khi cần **một nhóm lệnh không bị lệnh khác chen vào** (vd: cộng counter + ghi log, hoặc xóa key và set bản mới).
- Với Spring Data Redis: `executePipelined(...)` cho pipeline, `SessionCallback` + `multi()/exec()` cho transaction.
- Kiểm tra kết quả từng phần tử (lỗi cục bộ không rollback phần khác).
- Nếu cần điều kiện "đọc rồi mới ghi" → dùng `WATCH`, không dùng `MULTI` trần.

## 6) Trả lời Senior

1. **Isolation thực tế**: `MULTI` đảm bảo *không xen kẽ lệnh*, nhưng **không** phải snapshot isolation — client khác vẫn đọc được trạng thái giữa lệnh của bạn (ví dụ `INCR` + `SET` có thể bị một `INCR` khác chen vào → mất cập nhật). Muốn an toàn thì `WATCH` (retry loop) hoặc dùng **Lua script** (nguyên tử, không cần retry).
2. **Pipeline vs Lua vs Transaction**: chọn theo nhu cầu — *read nhiều, không phụ thuộc nhau* → pipeline; *cần điều kiện ràng buộc giữa các lệnh* → Lua script (1 round trip, nguyên tử, chạy trên 1 thread, nhưng giới hạn thời gian chạy và **không được dùng lệnh chậm/blocking**); *cần gom lệnh* → `MULTI/EXEC`.
3. **Rủi ro vận hành**: pipeline quá lớn (vd 10k lệnh) → reply buffer phình, tốn bộ nhớ ở client và block server; nên **chunk 100–1000 lệnh/lần**. Reply dùng `byte[]` → cân nhắc serializer (JSON/Kryo/protobuf) thay vì JDK serialization.
4. **Pipeline + timeout**: lệnh đầu lỗi (vd WRONGTYPE) **không** làm hỏng các lệnh còn lại trong pipeline, nhưng client phải đọc đúng số reply (dùng `executePipelined` sẽ ném `PipelineException` kèm lỗi đầu tiên).
5. **Quan sát**: đo **latency p50/p99 theo số lệnh/lần**, tỉ lệ `OOM command` (client buffer), `slowlog` phía server. Không dùng pipeline cho lệnh chậm (vd `KEYS`, `SORT` lớn) vì sẽ chặn server.
6. **Không cần transaction cho đa số case**: với nghiệp vụ cần "chỉ 1 lần", `SETNX`/idempotency key ở DB đơn giản và bền hơn `MULTI` rồi rollback.

## 7) Follow-up / pitfall

**Q:** "Pipeline và `MULTI` khác nhau thế nào?"
**A:** Pipeline = gom lệnh để **giảm RTT**, không có rào chắn nào giữa các lệnh (lệnh khác chen vào thoải mái). `MULTI/EXEC` = gom lệnh **và** bảo đảm không lệnh nào khác chen vào giữa, nhưng không rollback khi 1 lệnh lỗi.

**Q:** "Có rollback trong `MULTI` không?"
**A:** Không. Nếu 1 lệnh sai type, lệnh đó lỗi, các lệnh còn lại vẫn chạy. Muốn "all-or-nothing" → viết **Lua script** và tự kiểm tra điều kiện trong script.

**Q:** "Làm sao chống mất cập nhật counter?"
**A:** `WATCH key` + `MULTI/EXEC` (abort → retry), hoặc tốt hơn: `INCR` là lệnh atomic sẵn, hoặc Lua script đọc-ghi trong 1 script.

**Q:** "Dùng pipeline có làm server chậm hơn không?"
**A:** Không tăng tổng CPU (vẫn tuần tự 1 thread), chỉ giảm số lần round trip. Nhưng payload lớn / quá nhiều lệnh một lần sẽ tạo **bottleneck ở network và buffer**, cần chunk.

**Pitfall:**
- `MULTI` trong Spring: gọi `multi()` rồi `exec()` **phải trong cùng 1 `SessionCallback`/connection** — nếu dùng `redisTemplate` riêng lệ sẽ không nằm cùng transaction.
- Quên `exec()` sau `multi()` → connection giữ trạng thái transaction, lệnh sau bị `QUEUED`/`DISCARD` bắt buộc.
- Pipeline trả về **thứ tự lệnh**, không phải thứ tự key truy vấn được → phải map kết quả theo index, đừng dựa vào key.
- Dùng `KEYS *`/`SCAN` không có cursor trong pipeline → chặn server, tránh.
- `WATCH` cần retry loop + backoff, nếu không sẽ **spin** dưới tải cao.
- Pipeline trong connection pool: phải **trả connection về pool** (Spring `executePipelined` đã lo, viết tay thì dễ leak).

## 8) 30 giây tóm tắt miệng

"Pipeline và `MULTI/EXEC` đều gom nhiều lệnh Redis thành một lần gửi để giảm RTT, nhưng mục đích khác nhau: pipeline chỉ tối ưu network, không có rào chắn giữa các lệnh; còn `MULTI/EXEC` bảo đảm không lệnh nào của client khác chen vào giữa nhóm lệnh. Điểm quan trọng là `MULTI` **không có rollback** — một lệnh sai type thì lệnh đó lỗi còn các lệnh khác vẫn chạy — và nó cũng không phải snapshot isolation, nên vẫn có thể mất cập nhật khi đọc rồi ghi. Khi cần điều kiện ràng buộc giữa các lệnh, mình dùng `WATCH` + retry hoặc tốt hơn là Lua script vì script chạy nguyên tử trong 1 round trip. Về vận hành thì không nên pipeline quá lớn, nên chunk theo 100–1000 lệnh, và không đưa lệnh chậm vào pipeline vì sẽ chặn server."
