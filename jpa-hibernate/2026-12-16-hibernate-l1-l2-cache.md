# Hibernate L1/L2 cache và `@Cacheable` — cache đúng chỗ, invalidate đúng lúc

- **Date:** 2026-12-16
- **Topic:** jpa-hibernate
- **Level target:** Middle+ / Senior

## 1) Câu hỏi phỏng vấn

Hibernate có mấy tầng cache? L1 và L2 khác nhau thế nào, sống bao lâu, dùng chung hay riêng? Khi nào nên bật L2 cache, khi nào bật làm hỏng hệ thống? `@Cacheable` của Spring và `@Cache` của Hibernate có khác nhau không?

---

## 2) Giải thích như trẻ lên 3

Hình dung quán cà phê bán đồ ăn nhanh:

- **L1 cache** là **tủ lạnh nhỏ ngay trong quầy**. Mỗi người bán (mỗi transaction / session) có một tủ riêng, bán xong đóng cửa thì đồ trong tủ bị bỏ. Cùng một món, người đó xin lần hai → lấy trong tủ, không đi xuống kho.
- **L2 cache** là **kho chung của cả quán**. Ai lấy cũng được, và kho tồn tại lâu hơn — nhưng đồ trong kho có thể **cũ** hơn thực tế.
- **Query cache** là **bảng ghi chép "ai hỏi món gì hôm nay"**. Trả lời nhanh, nhưng nếu bếp đổi món thì bảng ghi phải được xoá.

Nguyên tắc: kho chung (L2) chỉ nên dùng cho **món bán đi bán lại nhiều và ít thay đổi** (danh mục, cấu hình, quốc gia). Món thay đổi liên tục (số dư, tồn kho, trạng thái đơn) để trong kho chung là tự tạo bug.

---

## 3) Giải thích đơn giản cho dev

### L1 cache — `PersistenceContext` (Session)

- Là **mặc định có sẵn**, không cần bật gì. Mỗi `EntityManager`/Session giữ một map các entity đang quản lý.
- Cùng 1 id, gọi `find()` lần 2 trong cùng session ⇒ **trả về đúng object instance đó**, **không** query DB lần nữa (identity map).
- Sống trong phạm vi **1 transaction / 1 request** (với OSIV) ⇒ thường coi như "tự động xoá" khi transaction đóng.
- Lệnh quan trọng:
  - `flush()` — đẩy thay đổi xuống DB (để câu query kế tiếp thấy dữ liệu mới), **không** xoá cache.
  - `clear()` — xoá sạch L1 (entity thành detached).
  - `detach(entity)` — gỡ 1 entity ra khỏi L1.
  - `refresh(entity)` — nạp lại từ DB, ghi đè trạng thái trong memory.

### L2 cache — cache dùng chung giữa các Session

- **Phải bật tường minh** và **phải gắn annotation** mới có tác dụng.
- Hibernate: bật `hibernate.cache.use_second_level_cache=true` + đánh dấu entity bằng `@Cacheable` hoặc `@Cache`.
- Spring: dùng `@Cacheable` / `@CacheEvict` / `@CachePut` của `spring-context` (cần `@EnableCaching` + provider).
- **Chia sẻ giữa các Session** trong cùng JVM (và giữa các node nếu provider là distributed như Redis).
- Cần khai báo **chiến lược đồng thời** (concurrency strategy) — mặc định của Hibernate 6 là `READ_WRITE`.

### Query cache

- Cache **kết quả câu query** (không phải entity), bật `hibernate.cache.use_query_cache=true` + query có `cacheable=true`.
- Chỉ nên dùng cho query tĩnh, tham số hóa, ít thay đổi — và **phải có cơ chế invalidate** khi dữ liệu nền đổi.

### `@Cacheable` (Spring) vs `@Cache` (Hibernate) — dễ nhầm nhất

| | `@Cacheable` (Spring) | `@Cache` (Hibernate) |
|---|---|---|
| Tầng | Framework, quanh **method** | Tầng Hibernate, quanh **entity** |
| Kích hoạt | Bật cache + có provider (`CacheManager`) | Bật L2 cache (`use_second_level_cache`) |
| Granularity | Từng method cụ thể | Từng entity class / collection |
| Invalidate | `@CacheEvict` (theo key) | `@CacheEvict` riêng của Hibernate, evict theo entity/id |

Hai cái **không thay thế nhau**. Rất nhiều ứng viên nói "dùng `@Cacheable` của Hibernate" — sự thật Hibernate **không có** annotation tên `@Cacheable` cho method-level caching; nó có `@Cacheable` cho **entity/collection**. Đây là câu hỏi bắt điểm kinh điển.

---

## 4) Ví dụ code đơn giản

**L1 — cùng session, `find()` 2 lần chỉ 1 query:**

```java
@Transactional
public void demoL1() {
    User a = em.find(User.class, 1L);
    User b = em.find(User.class, 1L);   // KHÔNG query lại, lấy từ L1
    System.out.println(a == b);          // true — cùng 1 instance
}
```

**L2 — bật cache cho entity:**

```java
@Entity
@Table(name = "product")
@Cacheable                       // Hibernate annotation (entity-level)
@Cache(usage = CacheConcurrencyStrategy.READ_WRITE)
public class Product {
    @Id
    private Long id;
    private String name;
}
```

```properties
# application.properties
spring.jpa.properties.hibernate.cache.use_second_level_cache=true
spring.jpa.properties.hibernate.cache.region.factory_class=org.hibernate.cache.internal.ehcache.EhcacheRegionFactory
```

**Spring `@Cacheable` — cache theo method, invalidate bằng `@CacheEvict`:**

```java
@Service
public class ProductService {

    @Cacheable(cacheNames = "product", key = "#id")        // đọc
    public Product findById(Long id) {
        return repo.findById(id).orElseThrow();
    }

    @CachePut(cacheNames = "product", key = "#product.id") // ghi + cập nhật cache
    public Product save(Product product) {
        return repo.save(product);
    }

    @CacheEvict(cacheNames = "product", key = "#id")      // xoá cache khi xoá
    public void delete(Long id) {
        repo.deleteById(id);
    }
}
```

```java
@Configuration
@EnableCaching
public class CacheConfig { }
```

**Bulk update — phải clear cache, nếu không sẽ đọc dữ liệu cũ:**

```java
@Modifying(clearAutomatically = true, flushAutomatically = true)
@Query("update Product p set p.status = :status where p.id = :id")
void bulkUpdateStatus(@Param("id") Long id, @Param("status") String status);
```

---

## 5) Trả lời Middle+

> Hibernate có 3 tầng cache. **L1 (Persistence Context)** là mặc định, sống trong 1 transaction/1 session: `find()` lần hai trả về đúng instance cũ, không query lại. **L2** là cache dùng chung giữa các session, phải bật `hibernate.cache.use_second_level_cache=true` và đánh dấu entity bằng `@Cacheable`/`@Cache` với chiến lược đồng thời (mặc định `READ_WRITE`). **Query cache** cache kết quả query, cần `use_query_cache=true` + `cacheable=true`. Về thực hành: tôi chỉ cache dữ liệu **đọc nhiều, ghi ít, stale-tolerant** (danh mục, cấu hình), đặt TTL ngắn. Với dữ liệu hay thay đổi thì để L1 lo, vì L1 đã tự dọn theo transaction. Và phải nhớ: bulk update bằng JPQL **bypass** L1 lẫn L2 ⇒ dùng `@Modifying(clearAutomatically = true, flushAutomatically = true)`, nếu không sẽ đọc ra dữ liệu cũ. Một điểm hay bị hỏi: `@Cacheable` của Spring là method-level, `@Cache` của Hibernate là entity-level — chúng là hai cơ chế khác nhau, không thay thế nhau.

---

## 6) Trả lời Senior

> **Trade-off cốt lõi:** L2 cache đổi latency lấy **tính đúng đắn**. Nó đáng bật khi read:write lệch rõ (≥ 20:1) và dữ liệu chịu được độ trễ. Ngược lại, cache trên dữ liệu ghi nhiều tạo ra **stale read**, và stale read trong hệ thống tài chính/đơn hàng là bug production chứ không phải quyết định tối ưu. Quy tắc tôi áp dụng: **cache theo use-case, không cache theo entity**. Một entity `Product` dùng ở 5 API thì cache theo từng API (Spring `@Cacheable` trên service method) sẽ cho kiểm soát TTL/invalidate chính xác hơn cache cả entity (Hibernate `@Cache`).
>
> **Multi-node & coherence:** L2 cache cục bộ (EhCache/Caffeine) ⇒ **mỗi node một bản riêng**, node A sửa data thì node B vẫn trả bản cũ tới hết TTL ⇒ lệch dữ liệu giữa các pod. Ba lựa chọn: (1) dùng provider distributed (Redis) để mọi node thấy cùng 1 nguồn; (2) đặt TTL rất ngắn và chấp nhận stale nhẹ; (3) không cache ở L2 mà cache ở tầng HTTP/CDN. Với nhà cung cấp distributed còn thêm độ trễ network + chi phí mỗi lần get/put, phải đo lại tổng latency chứ không chỉ latency DB. Ngoài ra cache **không tự nhất quán với transaction**: ghi DB xong mà put cache lỗi, hoặc ngược lại, sẽ tạo trạng thái lệch — với dữ liệu quan trọng nên cân nhắc write-through hoặc để invalidate (Xóa) thay vì cập nhật (Put) để tránh phục hồi bản cũ.
>
> **Invalidation là phần khó, không phải phần hit:** mọi lỗi stale đều quy về "còn đường nào ghi DB mà quên evict không?". Những đường này gồm: bulk JPQL update/delete, native SQL, update ở service khác, job đêm, admin tool ghi trực tiếp, và **chính Spring proxy**: gọi `productService.update()` từ bên trong `productService` ⇒ **self-invocation** ⇒ proxy `@Cacheable`/`@CacheEvict` không được kích hoạt ⇒ cache không bao giờ được xoá. Cách xử lý: tách service, dùng `AopContext.currentProxy()`, hoặc inject chính interface. Ngoài ra bulk update cần `clearAutomatically = true` **và** `flushAutomatically = true` — thiếu một trong hai là vẫn đọc dữ liệu cũ từ L1.
>
> **Caching ở tầng khác:** rất nhiều trường hợp cache trong DB là **sai tầng**. Nếu dữ liệu được đọc bởi nhiều service qua HTTP, cache ở tầng HTTP (Caffeine/Redis + `@Cacheable` theo response) giúp giảm tải cho **cả** hệ thống chứ không chỉ 1 service. Với query đọc-heavy không đổi, **materialized view / read replica** thường bền vững hơn L2 cache vì không cần quản lý invalidation.
>
> **Quan sát & vận hành:** bắt buộc có metric hit-ratio theo cache name, kích thước cache, số lần evict, và **độ trễ đọc khi cache miss**. Hit-ratio thấp dưới ~50% thường nghĩa là cache tốn RAM mà không ích — nên tắt. Bật cache cũng làm **tăng rủi ro memory/GC**: cache sống trong heap (nếu là local provider) ⇒ phải cấu hình `maxSize`/`maxEntries` và TTL, không cache collection to hay entity chứa payload nặng. Với provider distributed, cần cân nhắc connection pool, timeout và hành vi khi Redis chậm/đứt (fail-open có thể tạo tải đột biến về DB ⇒ cần rate-limit hoặc fallback).
>
> **Bảo mật:** cache phải được scope theo **tenant/user** nếu dữ liệu nhạy cảm — key chỉ có `id` là lộ dữ liệu chéo tenant; và **không** cache DTO chứa PII/token lâu dài mà không mã hoá hay TTL phù hợp. Cũng không nên log key chứa PII.
>
> **Test:** L2 cache làm test trở nên **không xác định** — test chạy lại thấy dữ liệu cũ do cache còn. Cách xử lý: `@AutoConfigureTestDatabase` + profile test tắt L2 cache, hoặc `sessionFactory.getCache().evictAllRegions()` trước mỗi test, hoặc dùng `@DirtiesContext`.

---

## 7) Follow-up / pitfall

- **`@Cacheable` của Spring ≠ `@Cache` của Hibernate** — Spring: method-level, cần `@EnableCaching` + `CacheManager`. Hibernate: entity/collection-level, cần `use_second_level_cache=true`. Đừng gọi nhầm tên.
- **Self-invocation bypass proxy** ⇒ `@Cacheable`/`@CacheEvict` không chạy ⇒ cache không được evict ⇒ stale read. Gọi qua proxy, tách bean, hoặc dùng `AopContext.currentProxy()`.
- **Bulk update (`@Modifying`) không invalidate L1/L2** ⇒ đọc ra dữ liệu cũ. Dùng `clearAutomatically = true` + `flushAutomatically = true`.
- **`flush()` ≠ `clear()`** — `flush` đẩy thay đổi xuống DB, `clear` mới xoá L1.
- **Gọi `find()` trong vòng lặp** trên cùng session ⇒ lỗi N+1 *không* bị giảm nhờ L1, vì mỗi id khác nhau đều là 1 lần query.
- **L1 giữ entity sống lâu hơn bạn nghĩ** nếu OSIV bật (`spring.jpa.open-in-view=true`) ⇒ session mở suốt request ⇒ giữ object lớn trong heap, tăng áp lực GC. Production nên tắt OSIV.
- **Multi-node với L2 local** ⇒ stale giữa các pod. Dùng Redis hoặc TTL ngắn.
- **Cache key thiếu tham số** ⇒ các request khác nhau trả lẫn dữ liệu của nhau (lỗi rò rỉ dữ liệu). `key` phải chứa **mọi** tham số ảnh hưởng kết quả, kể cả tenant id.
- **`@Cacheable` trên method trả về `null`** ⇒ có thể cache cả `null` ⇒ sau khi data xuất hiện vẫn trả null. Cân nhắc `unless = "#result == null"`.
- **`@CacheEvict(allEntries = true)` ở tần suất cao** ⇒ cache coi như vô dụng và đẩy tải về DB.
- **Query cache + `@Modifying` bulk update** ⇒ cache bị "bẩn" không ai xoá ⇒ phải evict thủ công toàn region.
- **Cache không tự phân mảnh** khi entity có `@Version` hoặc collection lớn ⇒ dễ cache "object rác".
- **Không cache exception** — Spring mặc định không cache exception; đừng cố cache lỗi để "giảm tải" vì sẽ che mất sự cố thật.
- **Câu hỏi xoáy:** "Bật L2 cache có an toàn không?" → Không mặc định an toàn; phải có câu trả lời về: dữ liệu nào stale-tolerant, chiến lược invalidate, hành vi multi-node, và metric hit-ratio để quyết định giữ hay bỏ.

---

## 8) 30 giây tóm tắt miệng

> "Hibernate có 3 tầng cache. **L1** là Persistence Context, mặc định có, sống trong 1 transaction: `find()` lần hai trả về cùng instance, không query lại — lệnh quan trọng là `flush()` (đẩy thay đổi xuống DB) và `clear()` (xoá L1), hai cái này khác nhau. **L2** là cache dùng chung giữa các session, phải bật `use_second_level_cache` và đánh dấu entity bằng `@Cacheable`/`@Cache` với chiến lược đồng thời, mặc định `READ_WRITE`. **Query cache** cache kết quả query, chỉ nên dùng cho query tĩnh và phải có cơ chế invalidate. Điểm hay bị hỏi: `@Cacheable` của **Spring** là method-level, còn `@Cache` của **Hibernate** là entity-level — hai cơ chế khác nhau. Về thực hành, tôi chỉ cache dữ liệu đọc nhiều ghi ít và chịu stale, đặt TTL ngắn, và luôn kiểm tra metric hit-ratio. Ba pitfall tôi nhớ kỹ: bulk update bằng `@Modifying` bypass mọi cache nên phải `clearAutomatically = true` + `flushAutomatically = true`; **self-invocation** làm `@CacheEvict` không chạy nên cache không bao giờ được xoá; và L2 cache cục bộ trên nhiều pod sẽ sinh stale giữa các node — lúc đó phải dùng provider distributed hoặc TTL rất ngắn."
