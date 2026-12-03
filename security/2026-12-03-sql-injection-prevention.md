# SQL Injection — chặn "kẻ xấu" nhét câu lệnh SQL vào input của bạn

- **Date:** 2026-12-03
- **Topic:** security
- **Level target:** Middle+ / Senior

## 1) Câu hỏi phỏng vấn

"Ứng dụng Java của bạn nhận `username`/`keyword` từ người dùng và ghép vào câu SQL. Bạn làm gì để chống **SQL Injection**? Nếu đã dùng `PreparedStatement`/JPA thì còn rủi ro nào? Với quyền DB tối thiểu và defense-in-depth thì thiết kế DB như thế nào?"

---

## 2) Giải thích như trẻ lên 3

Hình dung bạn đứng quầy cơm, khách nói: *"cho tôi phần cơm **với số 5 và 6 trừ nhau**"*.

- Nếu bạn **ghi thẳng** vào sổ đơn: `cơm số 5 và 6 trừ nhau` → toàn bộ món trong ngăn "số 5 và 6" bị trừ → bạn bán thiệt.
- Nếu bạn có **ô ghi sẵn** (mẫu in sẵn có ô trống): khách chỉ được điền vào ô trống, **không thể thêm chữ vào phần "số 5"**. Dù khách ghi bậy cũng chỉ nằm trong ô → an toàn.

**SQL injection** = khách tự viết thêm vào "phần câu lệnh" của bạn.
**PreparedStatement** = chính là "ô ghi sẵn": phần câu lệnh có `?` cố định, giá trị của người dùng **chỉ được điền vào ô**, không bao giờ được ghép chuỗi vào câu lệnh.

---

## 3) Giải thích đơn giản cho dev

**SQL Injection** xảy ra khi dữ liệu người dùng được **nối chuỗi trực tiếp** vào câu SQL, khiến DB hiểu nhầm đâu là "code", đâu là "dữ liệu".

```java
// ❌ NGUY HIỂM — SQL injection
String sql = "SELECT * FROM users WHERE email = '" + email + "'";
stmt.executeQuery(sql);
```

Kẻ xấm nhập `email = ' OR '1'='1` → câu SQL thành:

```sql
SELECT * FROM users WHERE email = '' OR '1'='1'
```

→ trả về **toàn bộ bảng users**. Tệ hơn: `' ; DROP TABLE users; --` → xoá sạch bảng (SQLite/MySQL cũ còn cho phép nối lệnh).

**Nguyên tắc số 1: tách code và data.** Câu SQL là **code** (do dev viết, cố định), giá trị là **data** (không kiểm soát được) — hai thứ phải đi qua hai đường khác nhau.

Ba lớp phòng thủ:

1. **Parameterized query (lớp quan trọng nhất)** — `PreparedStatement` với `?`, hoặc JPA/Hibernate (`:param`) — framework luôn parameterize, không ghép chuỗi.
2. **ORM/allow-list — không dùng string concat để tạo SQL** — kể cả tên bảng/cột động: dùng enum + mapping tường minh thay vì nối tên bảng vào SQL.
3. **Defense-in-depth** — DB user **không có quyền `DROP`/`ALTER`**, không dùng `root`; bật `sql_mode=STRICT`; validate input ở tầng trên (type/length/enum/allow-list).

Điểm hay hiểu sai: **escape string thủ công (`replace("'", "''")`, `mysql_real_escape_string`) là sai hướng** — dễ sót theo encoding, và không chống được `\`/charset attack. Chỉ dùng parameterization.

---

## 4) Ví dụ code đơn giản

**a) JDBC — an toàn**

```java
// ✅ PreparedStatement: phần câu lệnh cố định, giá trị nằm ở ô ?
String sql = "SELECT id, email, role FROM users WHERE email = ? AND status = ?";
try (PreparedStatement ps = conn.prepareStatement(sql)) {
    ps.setString(1, email);      // dù đây là "'; DROP TABLE users; --" cũng vô hại
    ps.setString(2, "ACTIVE");
    try (ResultSet rs = ps.executeQuery()) {
        return rs.next() ? mapUser(rs) : null;
    }
}
```

**b) Spring JdbcTemplate — an toàn**

```java
jdbcTemplate.query(
    "SELECT id, email FROM users WHERE email = ? AND status = ?",
    (rs, i) -> mapUser(rs),
    email, "ACTIVE");
```

**c) Spring Data JPA — an toàn (tên biến được bind, không phải nối chuỗi)**

```java
@Query("select u from User u where u.email = :email and u.status = :status")
Optional<User> findByEmailAndStatus(@Param("email") String email,
                                   @Param("status") UserStatus status);
```

**d) Tên bảng/cột động — dùng allow-list, KHÔNG nối chuỗi**

```java
// ❌ SAI
jdbcTemplate.query("SELECT * FROM " + table + " WHERE id = ?", id);

// ✅ ĐÚNG: chỉ chọn trong allow-list đã biết trước
private static final Set<String> ALLOWED = Set.of("users", "orders", "products");
if (!ALLOWED.contains(table)) throw new IllegalArgumentException("table not allowed");
jdbcTemplate.query("SELECT * FROM " + table + " WHERE id = ?", id); // giá trị vẫn bind
```

**e) Tên biến (binding) trong JPA/Hibernate — `:` là bind param, `#{ }` chỉ dùng trong `@Formula`/native ở chỗ an toàn**

```java
@Query("select u from User u where u.email = :email")
```

**f) Kiểm tra "bản thân" — dùng `NativeQuery` / `EntityManager` cẩn thận**

```java
em.createNativeQuery("SELECT count(*) FROM users WHERE email = :email", Long.class)
  .setParameter("email", email)
  .getSingleResult();
```

> **Lưu ý:** Spring Data JPA có **`@Query(nativeQuery = true)`** — nếu bạn viết SQL native **có nối chuỗi** vào đó thì vẫn bị injection. Framework không tự cứu bạn chỗ đó.

---

## 5) Trả lời Middle+

- **SQL Injection** = dữ liệu người dùng bị hiểu là **mã SQL** do ghép chuỗi (`"..." + input + "..."`), cho phép kẻ xấm đọc/sửa/xoá dữ liệu, đôi khi chạy lệnh tuỳ ý (nếu DB user có quyền).
- **Cách chốn đúng**: dùng **parameterized query** — JDBC `PreparedStatement` + `?`, Spring `JdbcTemplate`, JPA `:param` / Spring Data `@Query`. Tuyệt đối **không** nối chuỗi vào SQL.
- **Escape string thủ công là anti-pattern**, không phải fix chuẩn.
- Kiểm tra ngay trong code review: search `+ "` trong chuỗi SQL, `"SELECT ... " +`, `.executeQuery(` với biến nối → nghi vấn ngay.
- **Validate input ở tầng trên** (chỉ nhận enum/UUID/số, chặn ký tự lạ) là lớp phòng thủ **thứ hai**, không thay thế parameterization.
- **Không để lộ lỗi DB ra ngoài**: message SQL stack trace ra API response là lộ cấu trúc DB → trả lỗi chung chung, chi tiết để trong log.

---

## 6) Trả lời Senior

1. **Quyền DB tối thiểu = lớp phòng thủ quan trọng nhất**: user ứng dụng chỉ có `SELECT/INSERT/UPDATE/DELETE` trên schema cần thiết, **không có `DROP`/`ALTER`/`FILE`** và **không phải `root`/`sa`**. Khi bị inject, blast radius giới hạn trong schema đó.
2. **Multi-tenant / row-level security**: nếu dùng `WHERE tenant_id = ?` thì **phải bind `tenant_id` từ context đã xác thực**, không lấy từ input — nếu không, kẻ xấm đọc được dữ liệu tenant khác (IDOR/BOLA).
3. **Blind & time-based injection**: payload không trả dữ liệu về (`' AND SLEEP(5)--`) → dùng để dò tên bảng/cột. Phòng thủ: WAF/rules ở edge, giới hạn `max_execution_time` của DB, alert khi query chạy bất thường.
4. **Second-order injection**: dữ liệu lưu vào DB lúc này sạch, nhưng lúc **report/export** lại nối chuỗi → chạy SQL lúc đó. → Duy trì nguyên tắc parameterization ở **mọi** nơi, kể cả code legacy.
5. **ORM không miễn nhiễm**: `NativeQuery`, `@Query(nativeQuery=true)`, `EntityManager.createNativeQuery`, và các **stored procedure** với `EXECUTE IMMEDIATE` bên trong đều có thể bị inject. Trong stored procedure phải dùng tham số, không `EXEC(@sql)`.
6. **Audit & detection**: log lệnh SQL đã parameterize (kèm số tham số) để phát hiện pattern tấn công; cân nhắc **CSP + output encoding** cho phía web để chặn XSS do inject dữ liệu — hai lỗi hay đi cùng nhau.
7. **Môi trường & secret**: connection string/credential không hard-code trong source → dùng secret manager/vault; **file upload** vào DB cũng phải lưu path chứ không lưu binary base64 rồi nối vào SQL.
8. **Quy trình**: thêm bước **SAST/dependency scan** (vd Semgrep, CodeQL rule SQL injection) vào CI để chặn pattern `"SELECT" + var` trước khi merge — biến "review bằng mắt" thành rule tự động.
9. **Trade-off**: `PreparedStatement` có chi phí nhỏ (parse statement 1 lần rồi cache theo SQL string) → nếu SQL **động theo user input** (sort column, filter tùy ý) thì bắt buộc **allow-list map** từ input → tên cột hợp lệ; không bao giờ nối thẳng.

---

## 7) Follow-up / pitfall

**Q:** "Dùng JPA rồi thì chắc an toàn?"
**A:** An toàn với query JPQL/HQL có bind param. Nhưng `@Query(nativeQuery = true)`, `createNativeQuery`, và code tự dựng SQL bằng `String.format`/concat → vẫn có lỗ hổng.

**Q:** "Escape dấu nháy thôi có được không?"
**A:** Không. Với charset đa byte (GBK) có thể bypass; và bạn phải nhớ escape ở **mọi** chỗ. Parameterization là cách đúng và nhanh hơn.

**Q:** "Có cần `PreparedStatement` cho cả `IN` list không?"
**A:** Có, hoặc dùng `NamedParameterJdbcTemplate` với collection expansion. Với list rỗng → `IN ()` là **syntax error**, phải xử lý riêng (trả về empty result).

**Q:** "Stored procedure có an toàn không?"
**A:** Chỉ an toàn nếu tham số hoá bên trong SP (`?`/biến tham số). `EXEC(@sqlString)` với nối chuỗi là lỗ hổng kinh điển.

**Q:** "File upload lên DB có liên quan gì?"
**A:** Có — lưu đường dẫn file + metadata trong DB (parameterized), **không** nhét nội dung file vào câu SQL.

**Pitfall hay gặp:**

- Ghép chuỗi để **sắp xếp/filter động** (`ORDER BY " + sortField`) → lỗ hổng kinh điển; phải có allow-list map.
- `ORDER BY`/`LIMIT` không dùng được bind param → phải map từ allow-list sang giá trị hợp lệ.
- Dùng **chung 1 DB user có quyền `ALL`** cho app + migration tool → kẻ xấm có thể xoá cả schema.
- Log lỗi SQL ra response → lộ cấu trúc bảng, dễ tấn công tiếp.
- Tin rằng ORM/framework "tự parameterize hết" → quên mọi native query.
- **Không escape** ở tầng validate: validate rồi vẫn nối chuỗi → validation không thay thế parameterization.
- `LIKE` với `%` từ input → có thể gây full scan; và `%`/`_` trong LIKE cần escape riêng (`\` theo chuẩn ESCAPE).

---

## 8) 30 giây tóm tắt miệng

"SQL injection xảy ra khi dữ liệu người dùng bị ghép chuỗi vào câu SQL và bị DB hiểu là mã. Cách chốn chuẩn là tách code và data: dùng `PreparedStatement` với `?`, `JdbcTemplate`, hoặc JPA `:param` — tôi không bao giờ nối chuỗi vào SQL, kể cả tên bảng/cột động thì cũng phải có allow-list map. Escape string thủ công là anti-pattern, không phải fix. Nhưng tôi không dừng ở đó: defense-in-depth với quyền DB tối thiểu (không `DROP`, không phải `root`), validate input ở tầng trên, không để lộ lỗi SQL ra API, và có rule SAST trong CI chặn pattern ghép chuỗi. Lưu ý quan trọng: ORM không miễn nhiễm — native query và stored procedure vẫn có thể bị inject. Với multi-tenant thì `tenant_id` phải lấy từ context đã xác thực chứ không phải từ input."
