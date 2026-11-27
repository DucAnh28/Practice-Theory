# Redis Distributed Lock (SET NX PX, Unlock An toàn, Fencing Token)

- **Date:** 2026-11-27
- **Topic:** redis
- **Level target:** Middle+ / Senior

## 1) Câu hỏi phỏng vấn

"Làm sao đảm bảo chỉ một instance xử lý tác vụ cùng lúc khi deploy nhiều pod? Dùng `SET key value NX PX` có đủ để làm distributed lock không? Nếu process bị kill giữa chừng thì lock có tự giải phóng không, và làm sao tránh hai job cùng chạy khi TTL hết hạn?"

## 2) Giải thích như trẻ lên 3

Giống như 1 chiếc **khóa trên cửa có đồng hồ đếm ngược**:

- Bạn muốn vào phòng (chạy job) → dùng 1 chiếc **móc chìa khóa duy nhất** trên giá treo (key trong Redis).
- Ai ** giành được móc** trước thì vào phòng, ghi 1 **mật mã riêng** lên móc (giá trị random duy nhất của mình).
- Trong phòng có **đồng hồ ngắn** (TTL ví dụ 30s) — nếu mình chết/treo máy, đồng hồ hết giờ và móc tự rơi ra để người khác vào.
- Khi xong việc, **gỡ móc ra** nhưng chỉ gỡ được nếu mật mã vẫn đúng là của mình — tránh gỡ nhầm móc của người khác.

## 3) Giải thích đơn giản cho dev

- **Lock = 1 key có TTL**, được tạo bằng `SET key <token> NX PX <ttl>` — `NX` nghĩa là "chỉ set nếu key chưa tồn tại" (atomic), `PX` là thời hạn tính bằng **milli-giây**. Lệnh này **atomic** nên không cần `SETNX` + `EXPIRE` riêng (2 lệnh → kẻ xấu có thể crash giữa chừng, để lại key không TTL → **deadlock vĩnh viễn**).
- **Value phải là token random duy nhất** (UUID), không phải "userId" hay "serviceName". Lý do: để **unlock an toàn** — chỉ ai sở hữu token mới được xóa key.
- **Unlock an toàn** = `EVAL` (Lua script) chạy **so sánh rồi xóa trong 1 lệnh nguyên tử**:
  ```lua
  if redis.call("get", KEYS[1]) == ARGV[1] then
      return redis.call("del", KEYS[1])
  else
      return 0
  end
  ```
  Không dùng `GET` rồi `DEL` bằng 2 lệnh riêng — giữa 2 lệnh có thể hết TTL và lock đã thuộc về người khác, bạn xóa nhầm lock của họ.
- **TTL là bắt buộc** (chống deadlock). TTL ngắn → an toàn nhưng dễ hết hạn giữa chừng; TTL dài → chết process thì phải chờ lâu. Nguyên tắc: **TTL > thời gian xử lý tối đa**, và **gia hạn (renew/extend) định kỳ** nếu job chạy lâu (dùng `PEXPIRE` qua Lua chỉ khi token vẫn khớp).
- **Không có "đúng tuyệt đối"**: Redis có thể failover → mất vài ghi (async replication) → 2 client cùng tin mình giữ lock. Thêm nữa, **GC pause / mạng chậm** ở phía client có thể khiến bạn xử lý xong *sau khi* TTL đã hết → 2 job chạy song song.
- **Fencing token**: thay vì chỉ token ngẫu nhiên, dùng **số thứ tự tăng dần** (`INCR` trên 1 counter). Mỗi lần giành lock nhận token lớn hơn. Bên nhận (DB/storage) **ghi kèm điều kiện token > token đã xử lý** → request cũ bị từ chối. Đây là cách **duy nhất** đảm bảo an toàn khi lock có thể mất hiệu lực.

## 4) Ví dụ code đơn giản

```java
// 1) giành lock — SET NX PX atomic
private static final String KEY = "lock:invoice:" + invoiceId;
private static final DefaultRedisScript<Long> UNLOCK = new DefaultRedisScript<>(
    "if redis.call('get', KEYS[1]) == ARGV[1] then return redis.call('del', KEYS[1]) else return 0 end",
    Long.class);

boolean acquired = Boolean.TRUE.equals(redisTemplate.opsForValue()
        .setIfAbsent(KEY, token, Duration.ofSeconds(30)));   // SET NX PX

if (!acquired) {
    return; // job khác đang xử lý, để scheduler chạy lại sau
}
try {
    redisTemplate.execute(UNLOCK, List.of(KEY), token);
} finally {
    // luôn unlock trong finally, kể cả khi code bên trong throw
}
```

```java
// 2) fencing token — chống "job cũ ghi đè job mới"
long fencingToken = redisTemplate.opsForValue().increment("lock:fence:" + invoiceId); // 1, 2, 3...

// 3) renew định kỳ khi job chạy lâu (chạy bằng scheduler, KHÔNG dùng thread local static)
private static final DefaultRedisScript<Long> RENEW = new DefaultRedisScript<>(
    "if redis.call('get', KEYS[1]) == ARGV[1] then return redis.call('pexpire', KEYS[1], ARGV[2]) else return 0 end",
    Long.class);
redisTemplate.execute(RENEW, List.of(KEY), token, String.valueOf(30_000L));
```

```sql
-- Bên nhận kiểm tra fencing token, từ chối request cũ
UPDATE invoice
   SET status = 'PAID'
 WHERE id = :id
   AND last_fencing_token < :fencingToken;
-- affected rows = 0 => có job cũ đang chạy => bỏ qua, an toàn
```

## 5) Trả lời Middle+

- Dùng **1 key + `SET NX PX`** là đủ cho phần lớn case "chỉ 1 worker chạy tác vụ" (cron đơn, chống xử lý trùng).
- Bắt buộc: (1) `SET NX PX` atomic — **không** `SETNX` + `EXPIRE` riêng; (2) value là **token random riêng**; (3) unlock bằng **Lua so sánh rồi xóa**; (4) **TTL luôn có** để không deadlock.
- TTL chọn theo thời gian xử lý tối đa (vd 30s). Job vượt TTL thì phải **renew** định kỳ.
- Nếu không giành được lock → **fail fast**, không chờ (tránh job g pile lên). Nếu cần chờ thì dùng backoff có jitter.
- Khi Redis lỗi → **fail closed** (không xử lý) chứ không phải "không lock vẫn chạy", trừ khi nghiệp vụ chấp nhận chạy song song.

## 6) Trả lời Senior

1. **Tính đúng đắn của lock**: Redis async replication + failover có thể **mất ghi vừa rồi** → 2 client cùng nghĩ mình giữ lock. Với tác vụ không chấp nhận chạy song song → **bắt buộc fencing token** (monotonic counter) và kiểm tra ở tầng lưu trữ (DB compare-and-set, unique constraint). Đây là điểm phỏng vấn hay gặp nhất: "SET NX PX là đủ chứ?"
2. **Clock & GC pause**: `GC pause` > TTL là nguyên nhân kinh điển khiến job trùng. Fencing token là cách sửa **duy nhất** đúng (không có cách nào "cứu" lock đã hết TTL); renew chỉ giảm xác suất.
3. **Redlock**: `SET NX PX` trên **N node độc lập** (majority) tăng độ khả dụng, nhưng vẫn **không đảm bảo** tuyệt đối (partition mạng, GC pause) và cần thư viện riêng. Với tác vụ tài chính, thường chọn **DB advisory lock / row lock** hoặc hàng đợi có **exactly-once consumer** thay vì Redlock.
4. **Redis Cluster**: `EVAL` với **1 key** là an toàn (không có cross-slot issue). Nếu khóa nhiều key → cùng **hash slot** (`{tag}`) hoặc dùng transaction riêng.
5. **Multi-tenant**: key phải có **tenant/user prefix** để không lock chéo dữ liệu giữa các khách hàng.
6. **Observability**: theo dõi số lần giành lock thất bại, thời gian giữ lock (phải < TTL), số lần renew thất bại, và **lock TTL hết hạn trong lúc job còn chạy** (báo động). Lock "mồ côi" (không ai unlock) là dấu hiệu process chết giữa chừng.
7. **Bẫy kinh điển**: (a) `SETNX` + `EXPIRE` 2 lệnh → deadlock; (b) unlock bằng `GET`+`DEL` → xóa nhầm lock người khác; (c) token dùng `ThreadLocal`/static → mất khi thread pool đổi thread, dùng `UUID` truyền qua method; (d) unlock **ngoài** `finally` → leak; (e) `tryLock` với `waitTime` cố định → thundering herd khi job hàng loạt cùng đổ.
8. **Không dùng lock cho thay thế idempotency**: nếu nghiệp vụ cần "chạy đúng 1 lần dù chạy 2 lần", phải có **idempotency key** ở DB — lock chỉ giảm xác suất chạy song song, không đảm bảo.

## 7) Follow-up / pitfall

**Q:** "TTL hết thì job cũ vẫn chạy, job mới cũng chạy — xử lý sao?"
**A:** Không sửa được bằng cách tăng TTL vô hạn (→ deadlock). Cách đúng: **fencing token** — mỗi lần giành lock nhận số thứ tự tăng dần, bên nhận chỉ chấp nhận token lớn hơn token đã xử lý. Request cũ bị từ chối ở tầng DB, tức là **tính đúng đắn nằm ở storage chứ không ở Redis**.

**Q:** "Unlock bằng `GET` rồi `DEL` có sao không?"
**A:** Không an toàn. Giữa 2 lệnh, TTL có thể hết → lock thuộc về client khác → bạn xóa lock của họ → 2 job cùng chạy. Dùng Lua script (so sánh + xóa trong 1 lệnh nguyên tử).

**Q:** "Redis failover có làm mất lock không?"
**A:** Có thể. Replication async: lock vừa set có thể chưa replicate sang replica mới được bầu leader → sau failover key biến mất → 2 client cùng giành được. Giảm thiểu bằng `WAIT` sau khi set (chờ ≥1 replica xác nhận), nhưng vẫn không phải bảo đảm tuyệt đối → vẫn cần fencing token.

**Q:** "Dùng Redlock có đáng không?"
**A:** Chỉ khi tác vụ chịu được việc chạy song song thỉnh thoảng (thống kê, cache refresh). Với tác vụ tài chính/đếm lượt, chọn **DB lock / unique constraint / idempotency key** — đơn giản và đúng hơn.

**Pitfall:**
- `SETNX` + `EXPIRE` thành 2 lệnh riêng → nếu crash giữa chừng, key **không bao giờ hết hạn** → deadlock.
- Token unlock dùng giá trị cố định ("lock") → client B xóa nhầm lock của client A.
- `finally` quên unlock → lock rò rỉ, hệ thống dần kẹt.
- Token lưu ở `ThreadLocal`/static → sai khi dùng thread pool hoặc job chạy bất đồng bộ.
- TTL cố định 60s nhưng job xử lý 5 phút → 2 job chạy song song mà không có dấu hiệu.
- Renew dùng `EXPIRE` không kèm kiểm tra token → renew nhầm lock của người khác, kéo dài hạn lock đã chết.
- Lock theo key không có tiền tố tenant → dữ liệu khách hàng A chặn tác vụ khách hàng B.

## 8) 30 giây tóm tắt miệng

"Distributed lock trên Redis là 1 key có TTL, giành bằng `SET key token NX PX ttl` — phải atomic và phải có TTL, không dùng `SETNX` + `EXPIRE` riêng vì dễ để lại key không hết hạn. Value là token random riêng của mình, và unlock phải chạy Lua script so sánh rồi xóa trong một lệnh nguyên tử, luôn đặt trong `finally`. Nhưng lock này chỉ *giảm* xác suất chạy song song, không bảo đảm tuyệt đối: failover Redis có thể mất ghi, và GC pause hay mạng chậm có thể làm job còn chạy sau khi TTL hết. Với tác vụ cần tính đúng đắn, mình dùng **fencing token** — số thứ tự tăng dần từ `INCR`, và bên nhận chỉ chấp nhận token lớn hơn token đã xử lý — để request cũ bị từ chối ở tầng DB. Còn với tác vụ đếm lượt hay tài chính thì đơn giản hơn nhiều: dùng unique constraint hoặc idempotency key ở database."
