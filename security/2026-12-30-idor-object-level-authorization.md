# IDOR — chuyện "chỉ cần biết ID là xem được hết"

- **Date:** 2026-12-30
- **Topic:** security
- **Level target:** Middle+ / Senior

## 1) Câu hỏi phỏng vấn

"Ứng dụng của bạn có endpoint `GET /api/orders/{id}`. Người dùng A đăng nhập và đổi `id` sang order của người dùng B thì sao? **IDOR** là gì, khác **Broken Access Control** ra sao, và bạn chống nó ở tầng nào?"

---

## 2) Giải thích như trẻ lên 3

Hình dung bạn ở quầy sơ mi may. Mọi khách đều mang số phiếu 3 chữ số.

- Cô gái A có phiếu `123` → cô ấy lấy đúng chiếc áo cô ấy đặt trước.
- Nhưng cô ấy tự sửa phiếu thành `456` → vẫn được đưa chiếc áo của người khác, vì quầy **chỉ kiểm tra phiếu có hợp lệ không**, chưa kiểm tra **phiếu đó có thuộc về ai**.

Đó chính là **IDOR**: ID trong URL là khóa, nhưng server quên hỏi "khóa này có thuộc về khách này không?".

---

## 3) Giải thích đơn giản cho dev

**IDOR (Insecure Direct Object Reference)** xảy ra khi server xác thực **ai đang gọi** (authentication) nhưng không kiểm tra **quyền với đối tượng cụ thể** (authorization).

**Authentication** = "Bạn là ai?" → token hợp lệ, đăng nhập thành công.
**Authorization** = "Bạn được phép chạm vào cái này không?" → phải quyết định theo **chủ sở hữu dữ liệu**, không chỉ theo vai trò.

Phân biệt nhanh:

| Lỗi | Mô tả |
|---|---|
| IDOR | Kiểm tra quyền với **đối tượng cụ thể** bị thiếu (đổi `id` là lộ data) |
| Broken Access Control (OWASP #01) | Lỗi rộng hơn: role/permission/URL bị vượt |
| Missing Function Level Access Control | Thiếu kiểm tra **role** (user thường gọi được endpoint admin) |
| Missing Object Level Access Control | Thiếu kiểm tra **chủ sở hữu** — đây chính là IDOR |

Ba dấu hiệu điển hình trong code:

- Truy vấn bằng `findById(id)` rồi trả thẳng, **không** lọc theo `principal`.
- Endpoint admin chỉ kiểm tra `hasRole("ADMIN")` nhưng không kiểm tra resource scope.
- Filter động lấy từ query string rồi đưa vào `WHERE` → cũng là một dạng injection dữ liệu (mass assignment / filter injection).

---

## 4) Ví dụ code đơn giản

**Code có lỗi (không chống IDOR):**

```java
@GetMapping("/orders/{id}")
public OrderDto get(@PathVariable Long id) {
    return OrderDto.from(orderRepository.findById(id).orElseThrow());
    // ^ bất kỳ user đăng nhập nào cũng xem được order của người khác
}
```

**Code đã chống IDOR — lọc theo chủ sở hữu trong chính câu query:**

```java
@GetMapping("/orders/{id}")
public OrderDto get(@PathVariable Long id, @AuthenticationPrincipal UserPrincipal me) {
    return orderRepository.findByIdAndOwnerId(id, me.userId())   // <- điều kiện chủ sở hữu
            .map(OrderDto::from)
            .orElseThrow(() -> new OrderNotFoundException(id));
}
```

**Repository (JPA):**

```java
Optional<Order> findByIdAndOwnerId(Long id, Long ownerId);
```

**Không dùng JPA thì vẫn phải ép điều kiện sở hữu ở tầng query:**

```sql
SELECT * FROM orders WHERE id = :id AND owner_id = :currentUserId;
```

**Spring Security ở tầng method:**

```java
@PreAuthorize("isAuthenticated()")
@GetMapping("/orders/{id}")
public OrderDto get(@PathVariable Long id, @AuthenticationPrincipal UserPrincipal me) {
    // vẫn phải check owner trong service — @PreAuthorize không tự hiểu "order này của ai"
    return orderService.getOwned(id, me.userId());
}
```

**Nguyên tắc:** **deny by default** — thiếu kiểm tra quyền ⇒ từ chối, không phải "cho qua cho tới khi ai đó phát hiện".

---

## 5) Trả lời Middle+

- IDOR là lỗi **authorization ở mức object**: đã xác thực nhưng không ràng buộc đối tượng với principal.
- Cách phòng chống: **luôn lọc theo chủ sở hữu trong câu query** (`findByIdAndOwnerId`) thay vì `findById` rồi kiểm tra ở tầng trên — vì kiểm tra kiểu "fetch rồi so sánh" dễ bị quên ở một nhánh code nào đó.
- Phân quyền theo **vai trò** (`ROLE_ADMIN`) và phân quyền theo **đối tượng** (chủ sở hữu) là hai lớp khác nhau, cần cả hai.
- Với tài nguyên không nhạy cảm (danh mục sản phẩm), chỉ cần role là đủ; với dữ liệu cá nhân, phải kiểm tra sở hữu.
- Kiểm thử: đổi ID trong request và thử truy cập resource của tài khoản khác → phải trả 404/403 chứ không phải 200 kèm dữ liệu.
- Không dùng **sequential ID** là biến thể của vấn đề này: enum ID giúp attacker đoán tài nguyên khác dễ dàng hơn.

---

## 6) Trả lời Senior

**Trade-off & cách chọn mô hình:**

- **Ownership check (owner_id)**: đơn giản, hiệu quả, nhưng mô hình dữ liệu phải gắn owner vào mọi bảng nhạy cảm → nhiều bảng, nhiều chỗ sót.
- **ACL/Policy-based (OPA, Casbin, hoặc Spring Method Security)**: linh hoạt cho hệ thống nhiều loại tài nguyên và quy tắc phức tạp (role + tenant + attribute) → thêm dependency và độ phức tạp vận hành.
- **ABAC/PBAC** khi cần quyết định theo thuộc tính (thời gian, IP, mức độ nhạy cảm của field).

**Production concern:**

- **Multi-tenancy**: trong hệ thống multi-tenant, thiếu `tenant_id` trong điều kiện lọc là biến thể IDOR nguy hiểm nhất — chuyển tenant_id trong header/param là đủ để đọc dữ liệu khách hàng khác.
- **Enumeration vs not-found**: trả `404` thay vì `403` để không leak sự tồn tại của resource; `403` chỉ dùng khi client cần biết "tồn tại nhưng không được xem".
- **Response filtering**: có resource mà chủ sở hữu được xem nhưng **field nhạy cảm** (số CCCD, lương) phải bị ẩn → cần DTO riêng, không trả entity thẳng. Đây là chỗ hay sót nhất vì "đã kiểm tra quyền rồi" khiến người ta quên cắt field.
- **Mass assignment**: không bind toàn bộ request body vào entity (`@ModelAttribute` tự động map `isAdmin`, `ownerId`) → dùng DTO + `setter` tường minh, chặn field không cho phép.
- **Cache**: nếu cache kết quả theo id mà không khoá theo user (cache key thiếu principal) → user B có thể nhận cache của user A. Luôn khoá cache theo (resource, principal, version).
- **Audit**: IDOR thường bị phát hiện từ log. Ghi lại `actor_id`, `target_resource_id`, `decision` (allow/deny) để phát hiện pattern đọc hàng loạt id (dấu hiệu enumeration).
- **Rate limit / anomaly detection**: một tài khoản đọc hàng trăm resource khác nhau trong vài phút là dấu hiệu enumeration → cảnh báo.
- **ID thay thế**: cân nhắc UUID/snowflake thay cho auto-increment để giảm khả năng đoán, nhưng đây là **defense in depth**, không phải fix gốc — và UUID v4 phân tán làm index phình to.
- **Testing**: contract test hoặc integration test với 2 user khác nhau, khẳng định user B không đọc được data của user A — nên có trong pipeline CI.

---

## 7) Follow-up / pitfall

**Q:** "Chỉ cần kiểm tra role là đủ chứ?"
**A:** Không. Role là quyền theo **chức năng**; IDOR là quyền theo **đối tượng**. Một user hợp lệ vẫn có thể đọc dữ liệu người khác dù role đúng. Phải có cả hai lớp.

**Q:** "Filter động (`?status=PAID&from=...`) có liên quan gì tới IDOR?"
**A:** Có — nếu server lấy tên cột từ query string rồi nối vào JPQL/SQL, attacker có thể đổi thành `owner_id = <id khác>` để đọc dữ liệu người khác. Luôn **allowlist** tên cột, không nối chuỗi.

**Q:** "Quyền được quản lý ở gateway thì có cần check trong service không?"
**A:** Có. Gateway chỉ chặn ở cửa ngoài; service có thể được gọi từ nội bộ, từ job, từ consumer message → vẫn phải check ở tầng nghiệp vụ. Defense in depth nhiều lớp.

**Q:** "Trả 403 hay 404?"
**A:** 404 nếu không muốn lộ sự tồn tại của resource (mặc định an toàn); 403 chỉ khi client hợp lệ cần biết "có nhưng không được phép".

**Pitfall hay gặp:**

- **Lọc ở tầng service nhưng query đã lấy hết record** → vẫn là lỗi (đọc data vào memory rồi mới lọc là lộ qua log/memory dump và tốn tài nguyên).
- **Check bằng `if (order.getOwner() != currentUser)`** → dễ sót ở nhánh `orElse`/exception path; nên đẩy điều kiện xuống query.
- **Cache kết quả theo id đơn thuần** → rò dữ liệu giữa các user.
- **Trả entity JPA trực tiếp ra API** → kèm luôn field nhạy cảm (`passwordHash`, `internalNote`) dù đã kiểm tra quyền.
- **Dựa vào UUID khó đoán** → coi đây là che chắn, không phải kiểm soát truy cập.
- **Endpoint search/export** thường bị quên check → đây là đường vào IDOR phổ biến nhất vì viết nhanh hơn.
- **Service-to-service**: tin nhắn Kafka/queue mang `orderId` mà không mang `actorId` → không ai chịu trách nhiệm authorize → phải truyền kèm danh tính trong message.

---

## 8) 30 giây tóm tắt miệng

IDOR là lỗi quyền ở mức đối tượng: server đã biết bạn là ai nhưng quên kiểm tra dữ liệu này có thuộc về bạn không, nên chỉ cần đổi id trong URL là đọc được dữ liệu người khác.
Cách chống là luôn lọc theo chủ sở hữu ngay trong câu query như findByIdAndOwnerId, kết hợp phân quyền theo vai trò và ẩn các field nhạy cảm trong DTO trả về.
Pitfall: hay kiểm tra quyền sau khi đã lấy dữ liệu vào bộ nhớ hoặc cache theo id đơn thuần, lúc đó dữ liệu đã lọt ra trước rồi, nên phải chặn ngay từ câu truy vấn.
