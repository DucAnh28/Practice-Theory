# Phân trang: Offset vs Keyset (Seek) Pagination

- **Date:** 2026-12-17
- **Topic:** sql
- **Level target:** Middle+ / Senior

## 1) Câu hỏi phỏng vấn

API list của bạn dùng `?page=1&size=20`. Câu hỏi: trang 10.000 load chậm, và nếu có người chèn/xoá dữ liệu giữa chừng thì client có bị skip hoặc lặp record không? Bạn xử lý pagination thế nào trong production?

---

## 2) Giải thích như trẻ lên 3

Offset pagination giống đếm từ đầu danh sách: "bỏ qua 10.000 người đầu, cho tôi 20 người tiếp theo". Muốn người thứ 10.001 thì phải đếm qua cả 10.000 người → chậm dần.

Keyset pagination giống đưa mốc: "cho tôi 20 người tiếp theo sau bạn Ngọc, đứng sau mốc `id = 5000`". Không cần đếm từ đầu → luôn nhanh, và có cái giá là bạn không nhảy ngẫu nhiên sang trang bất kỳ được.

---

## 3) Giải thích đơn giản cho dev

**Offset-based** (`LIMIT ? OFFSET ?`): DB phải **đọc và vứt bỏ** `OFFSET` dòng trước rồi mới trả `LIMIT` dòng.

- Offset 0 → nhanh.
- Offset 100.000 → vẫn phải scan 100.000 dòng, tốn CPU + I/O, thời gian tăng tuyến tính theo offset.
- Rủi ro thêm: dữ liệu bị insert/delete giữa chừng → **lệch trang** (record bị lặp hoặc bị bỏ sót).

**Keyset / seek-based** (cursor pagination): truyền khoá của record cuối cùng đã thấy, DB tìm bản ghi **bắt đầu từ đúng chỗ đó** bằng index.

- Độ trễ gần như không đổi theo độ sâu trang.
- Ổn định với insert/delete: dùng khoá **duy nhất + bất biến** (id, hoặc `(created_at, id)`).
- Đánh đổi: không có "trang 37" ngẫu nhiên; cần trả kèm `nextCursor`/`hasMore` cho client.

Với bảng lớn và API duyệt liên tục (feed, danh sách log, export), keyset là lựa chọn mặc định. Với bảng nhỏ, admin cần nhảy trang tùy ý, hoặc dữ liệu gần như không đổi, offset vẫn ổn và dễ làm hơn.

---

## 4) Ví dụ code đơn giản

Offset — nhanh ở trang đầu, chậm dần:

```sql
SELECT id, name, created_at
FROM products
WHERE status = 'ACTIVE'
ORDER BY created_at DESC, id DESC
LIMIT 20 OFFSET 100000;  -- DB phải đọc rồi bỏ 100.000 dòng
```

Keyset — cursor chứa khoá sort cuối cùng:

```sql
-- Lần 1
SELECT id, name, created_at
FROM products
WHERE status = 'ACTIVE'
ORDER BY created_at DESC, id DESC
LIMIT 20;

-- Lần 2, client gửi lại cursor = (created_at, id) của dòng cuối
SELECT id, name, created_at
FROM products
WHERE status = 'ACTIVE'
  AND (created_at, id) < (:lastCreatedAt, :lastId)   -- tuple comparison
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

Index đi kèm (khắp phụ `status` không bắt buộc, tuỳ query):

```sql
CREATE INDEX idx_products_status_created_id
  ON products (status, created_at DESC, id DESC);
```

**Quan trọng:** thứ tự `ORDER BY` và điều kiện cursor phải **khớp nhau**, và phải có tie-breaker (`id`) để tránh trùng/mất dòng khi nhiều record có cùng `created_at`.

---

## 5) Trả lời Middle+

- Offset chỉ nên dùng cho các trang đầu, dataset nhỏ, hoặc khi người dùng thực sự cần nhảy trang tùy ý (admin table).
- Keyset pagination: lưu cursor của dòng cuối, truyền lại cho request sau; thêm `id` làm tie-breaker.
- Cần index đúng thứ tự `(filter..., sort_col DESC, id DESC)`, nếu không keyset cũng chậm không khác gì offset.
- API cần trả `nextCursor` + `hasMore` để client biết còn dữ liệu không.
- Nếu hệ thống cần "đếm tổng số bản ghi", đừng tính bằng `COUNT(*)` mỗi request — nó phá hỏng lợi thế của pagination; dùng estimate (`EXPLAIN` row estimate) hoặc cache.

---

## 6) Trả lời Senior

Ở production mình xử lý theo 4 lớp:

1. **Chọn chiến lược theo access pattern**: feed/listing dài → keyset; drill-down nhỏ, cần jump-to-page → offset. Khi cả hai đều cần (bảng admin vừa cần nhảy trang vừa cần feed), làm **hai endpoint**: `/products?page=100` (offset, có cap) và `/products/feed?cursor=xxx` (keyset).
2. **Cap offset**: giới hạn `OFFSET` tối đa (vd 10.000) và trả lỗi `400` khi vượt → buộc client chuyển sang cursor. Đây là "leaky abstraction" nên nói rõ với team.
3. **Tính ổn định của sort key**: nếu `created_at` có thể trùng hoặc bị sửa, dùng `(created_at, id)` hoặc một cột monotonic (`version`/`seq`). Với sort key không bất biến, cân nhắc snapshot/materialized view để đọc là nhất quán.
4. **Quan sát**: metric `db.query.rows_scanned` vs `rows_returned` (chênh lệch lớn = query quét nhiều), slow query log, `EXPLAIN (ANALYZE, BUFFERS)` để thấy `Index Scan` + `Rows Removed by Filter`. Alert khi p95 latency của endpoint list tăng.

Ngoài ra: với dữ liệu cực lớn, keyset trên cột phân tán kém sẽ vẫn chậm → cân nhắc partition theo tháng, index phù hợp partition, hoặc phân tầng key (sparse index). Với API cần "mở rộng vô hạn", cân nhắc `search_after` (Elasticsearch) thay vì `from/size`.

---

## 7) Follow-up / pitfall

- **F1.** Offset bị chậm vì DB không dùng index?
  → Không hẳn. DB thường dùng index để **sắp xếp** rồi bỏ `OFFSET` dòng; điểm chí mạng là **vẫn phải đi qua** từng dòng offset đó. Nên `OFFSET 1.000.000` luôn chậm hơn `OFFSET 10` dù cùng index.
- **F2.** Insert giữa chừng có làm record bị lặp với offset không?
  → Có. Trang 2 lấy dòng 21–40; nếu có record mới chen vào đầu, trang 3 sẽ lặp lại dòng 21. Keyset với khoá bất biến không bị lỗi này.
- **F3.** Cursor có cần mã hoá/ký không?
  → Nên. Cursor chứa khoá sort nên client có thể sửa → encode base64url + ký (HMAC) để chống giả mạo, và kiểm tra schema để tránh SQL injection khi nối cursor vào query. Luôn dùng **parameter binding**, không nối chuỗi.
- **F4.** `created_at` có định dạng gì, timezone nào?
  → Phải thống nhất (khuyến nghị `timestamptz` + so sánh trong UTC). Lệch timezone làm cursor "nhảy" và lặp/mất dòng.
- **F5.** Có cách nào vừa offset vừa keyset?
  → Có: hybrid — dùng offset cho các trang đầu (vài trăm), chuyển sang keyset khi sâu. Hoặc API hai kiểu như đã nói ở phần Senior.

---

## 8) 30 giây tóm tắt miệng

"Offset pagination dùng `LIMIT/OFFSET`, đơn giản nhưng phải đọc và bỏ dòng trước nên offset càng lớn càng chậm, và không ổn định khi dữ liệu thay đổi giữa chừng. Keyset pagination thay offset bằng cursor chứa khoá sort của dòng cuối, để DB seek thẳng bằng index — độ trờ gần như không đổi theo độ sâu và không bị lệch trang. Đổi lại là không nhảy trang ngẫu nhiên được, nên thường thiết kế hai kiểu API: offset có cap cho admin, cursor cho feed dài. Nhớ thêm tie-breaker `id` để không trùng/mất dòng, khoá sort phải bất biến, cursor nên ký để chống giả mạo, và index phải khớp đúng thứ tự `WHERE` + `ORDER BY`."
