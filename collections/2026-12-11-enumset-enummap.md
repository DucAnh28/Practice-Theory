# EnumSet & EnumMap: collection chuyên biệt cho enum

- **Date:** 2026-12-11
- **Topic:** collections
- **Level target:** Middle+ / Senior

## 1) Câu hỏi phỏng vấn

`EnumSet` và `EnumMap` khác gì `HashSet` / `HashMap`? Khi nào nên dùng? Vì sao chúng **không** có constructor public và phải gọi qua factory method?

---

## 2) Giải thích như trẻ lên 3

Hình dung một bảng "các loại trạng thái đơn hàng" có đúng 5 ô: PENDING, PAID, SHIPPED, DELIVERED, CANCELLED.

- `EnumSet` giống như **một tập hợp các ô đã được tô màu trong bảng**. Bạn không tạo được tập hợp chứa ô ngoài bảng.
- `EnumMap` giống như **một bảng tra cứu có cột chính xác là 5 ô đó**, giá trị của mỗi ô là một con số nhỏ nén trong byte.
- Vì bảng chỉ có 5 ô cố định, máy không cần bảng băm, không cần `HashMap` với node object — chỉ cần một mảng bit nhỏ xíu. Nhanh hơn và nhẹ hơn `HashSet`/`HashMap` rất nhiều.

---

## 3) Giải thích đơn giản cho dev

- **`EnumSet<E extends Enum<E>>`** — tập hợp các giá trị enum, **không null**, **không trùng lặp**, luôn theo thứ tự **natural order của enum** (theo `ordinal()`), không phải thứ tự bạn thêm vào.
- **`EnumMap<K extends Enum<K>, V>`** — map với key bắt buộc là enum, duy trì thứ tự natural của key.
- Cả hai **không thread-safe** (khác `EnumSet` là `RegularEnumSet`/`JumboEnumSet` bên trong).
- Vì enum có số lượng giá trị cố định, JDK biết trước cả **domain** (tập giá trị) lẫn **cardinality** ⇒ dùng mảng bit (bit-set) làm đại diện thay vì bảng băm:
  - `RegularEnumSet`: ≤ 64 giá trị → vừa **1 `long`** (64 bit).
  - `JumboEnumSet`: > 64 giá trị → dùng `long[]`.
  - `EnumMap`: mảng `Object[]` đánh chỉ theo `ordinal()`, mỗi ô 1 phần tử ⇒ **zero object overhead** cho node, không có `Node` class, không có `HashMap.Entry`.
- **Không có constructor public** ⇒ phải dùng factory:
  - `EnumSet.noneOf(E.class)`, `EnumSet.allOf(E.class)`, `EnumSet.of(e1, e2)`, `EnumSet.copyOf(collection)` / `EnumSet.complementOf(EnumSet)`, `EnumSet.range(E.from, E.to)`.
  - `EnumMap<K,V>(Class<K> keyType)` — bắt buộc truyền class của key enum.
- `EnumSet.copyOf` **ghi đè** (overload): nếu truyền `Collection` rỗng → ném `IllegalArgumentException`; nếu truyền `EnumSet` → copy trực tiếp, kể cả rỗng. Bản `EnumSet.copyOf(Collection, E.class)` thì nhận collection rỗng (dùng `noneOf`).
- `EnumMap` cũng có `putAll` overwrite, và **không** có `containsKey` null-safe — key null ⇒ `NullPointerException`.
- Thứ tự: `EnumSet`/`EnumMap` luôn sort theo `ordinal()` ⇒ `EnumSet.of(CANCELLED, PENDING)` sẽ iterate ra `PENDING, CANCELLED`.
- **`EnumMap` yêu cầu tất cả key cùng kiểu enum** — không generic kiểu enum khác. Không có `Map<K,V>` "multi-enum".
- `EnumSet` **không** dùng `equals`/`hashCode` theo nghĩa `Set` thông thường: hai `EnumSet` chỉ bằng nhau nếu **cùng kiểu enum** (cùng `Class`) — `EnumSet.of(Day.MONDAY).equals(EnumSet.of(Color.RED))` là `false` dù cùng kiểu `Object`.

```java
enum Status { PENDING, PAID, SHIPPED, DELIVERED, CANCELLED }

// Set
EnumSet<Status> s = EnumSet.of(Status.PENDING, Status.PAID);
s.add(Status.CANCELLED);
s.contains(Status.PENDING);            // true
s.remove(Status.PAID);

// Map
EnumMap<Status, Integer> m = new EnumMap<>(Status.class);
m.put(Status.PAID, 100);
m.get(Status.PAID);                   // 100
m.get(Status.SHIPPED);                // null (không phải lỗi)
```

---

## 4) Ví dụ code đơn giản

```java
import java.util.*;

enum Status { PENDING, PAID, SHIPPED, DELIVERED, CANCELLED }

// 1) Set: lọc trạng thái "đang xử lý"
EnumSet<Status> active = EnumSet.of(Status.PENDING, Status.PAID, Status.SHIPPED);
EnumSet<Status> done   = EnumSet.complementOf(active); // DELIVERED, CANCELLED
System.out.println(active);   // [PENDING, PAID, SHIPPED]
System.out.println(done);     // [DELIVERED, CANCELLED]
```

```java
// 2) Map: đếm số đơn theo trạng thái — thay vì HashMap<Integer,...>
// Duyệt theo đúng thứ tự enum, không phụ thuộc thứ tự insert
EnumMap<Status, Long> counter = new EnumMap<>(Status.class);
counter.put(Status.PAID, 5L);
counter.put(Status.PENDING, 3L);
counter.merge(Status.PAID, 1L, Long::sum);

for (Map.Entry<Status, Long> e : counter.entrySet()) {
    System.out.println(e.getKey() + " = " + e.getValue());
}
// PENDING = 3
// PAID = 6
```

```java
// 3) RangedEnumSet: chỉ 1 vùng trạng thái
EnumSet<Status> late = EnumSet.range(Status.SHIPPED, Status.DELIVERED);
System.out.println(late);   // [SHIPPED, DELIVERED]
```

```java
// 4) Map -> EnumSet / EnumSet -> Map
EnumMap<Status, String> label = new EnumMap<>(Status.class);
label.put(Status.PAID, "Đã thanh toán");

// keySet() của EnumMap trả về chính là EnumSet => copyOf luôn OK (kể cả khi rỗng)
EnumSet<Status> withLabel = EnumSet.copyOf(label.keySet());
EnumSet<Status> fromEmpty = EnumSet.copyOf(Collections.<Status>emptyList()); // ❌ IllegalArgumentException
EnumSet<Status> fromEmptyOk = EnumSet.noneOf(Status.class);                 // ✅ cách đúng
```

---

## 5) Trả lời Middle+

> `EnumSet` và `EnumMap` là bộ chuyên biệt cho enum: `EnumSet` là tập hợp các giá trị enum, `EnumMap` là map có key là enum. Vì enum có số lượng giá trị cố định, JDK biết trước cả domain lẫn số lượng, nên thay vì dùng bảng băm chúng lưu bằng **mảng bit** (`EnumSet` ≤ 64 giá trị chỉ tốn 1 `long`) và **mảng index theo `ordinal()`** (`EnumMap` không có object `Node` nào). Kết quả: nhẹ hơn, không cấp phát object, `contains`/`get` O(1) tuyệt đối, và luôn iterate đúng thứ tự natural của enum. Tôi dùng `EnumMap` khi đếm/thống kê theo trạng thái, dùng `EnumSet` khi cần tập các trạng thái hợp lệ để validate — với các collection thông thường vẫn dùng `HashMap`/`HashSet`. Lưu ý phải khởi tạo qua factory method vì chúng không có constructor public.

---

## 6) Trả lời Senior

> **Trade-off:** `EnumSet`/`EnumMap` thắng về memory và tốc độ nhưng **gắn chặt với enum**. Đổi `Status` từ `enum` sang `class` hằng (hoặc sang `String` để persist linh hoạt) là phải đổi cả collection type ⇒ coupling code với domain model. Với `Status` nhỏ, ổn định (vài chục giá trị, không bao giờ động) thì đây là lựa chọn đúng. Ngược lại, nếu trạng thái được lưu DB dưới dạng string và có thể sinh thêm theo cấu hình, `HashMap<String, …>` mới đúng — vì `EnumMap` không chứa key nào ngoài enum đó.
>
> **Về `EnumMap` vs `HashMap`:** `HashMap` đánh hash `ordinal()` (mặc định `Enum.hashCode` là `super.hashCode()` = identity hash ⇒ **hash KHÔNG phải ordinal**!). Điều này thường gây hiểu nhầm: thứ tự iterate của `HashMap` với enum key là **không xác định**. `EnumMap` dùng `ordinal()` làm index trực tiếp ⇒ thứ tự luôn ổn định và deterministic, thuận tiện cho báo cáo/audit trail và test golden-file. Nếu cần thứ tự theo enum nhưng vẫn dùng `HashMap`, phải dùng `LinkedHashMap` + `EnumMap`-style comparator.
>
> **`EnumSet` vs `HashSet`:** `EnumSet.contains` là O(1) bằng phép AND bit, `HashSet.contains` cần hash + so sánh (và hash của enum là identity hash ⇒ có thể đổi mỗi lần chạy JVM ⇒ thứ tự `HashSet` với enum **không ổn định giữa các lần chạy** — đây là lý do test snapshot dễ fail "linh hồn"). `EnumSet` giải quyết hẳn vấn đề đó.
>
> **Bộ nhớ:** `RegularEnumSet` 64 giá trị = 1 `long` (mảng `long[]` backing, kèm `size` + `Universe` reference) ⇒ gần như zero overhead, thường nhỏ hơn cả 1 `HashSet` rỗng. `EnumMap` = 1 `Object[]` + `KeyUniverse` ⇒ không có entry object nào. Với map hàng trăm nghìn entry theo trạng thái, đây là khác biệt rất lớn cho heap.
>
> **Thread safety:** cả hai đều **không** thread-safe. Nếu map trạng thái được chia sẻ nhiều thread, dùng `ConcurrentHashMap` thay vì `EnumMap` (đánh đổi memory/thứ tự), hoặc bọc lock. Đừng dùng `Collections.synchronizedMap(new EnumMap<>(...))` rồi tưởng là an toàn khi iterate — vẫn phải lock khi duyệt.
>
> **Persistence:** không serialize trực tiếp `EnumSet`/`EnumMap` bằng Jackson một cách an toàn mặc định — cần cấu hình `WRITE_ENUMS_USING_TO_STRING` / `READ_ENUMS_USING_TO_STRING`, hoặc map sang DTO. Nếu đổi tên hằng enum, dữ liệu cũ deserialize fail ⇒ cần chiến lược versioning.
>
> **Quan sát vận hành:** nếu dùng `EnumMap` để đếm trạng thái, có thể expose metric theo trạng thái (vd: `status.count.PAID`) — giá trị đã có sẵn trong map, không cần query DB riêng. Nhưng cẩn thận **cardinality explosion** nếu dùng `EnumMap` map theo trạng thái × khách hàng.

---

## 7) Follow-up / pitfall

- **`EnumSet.copyOf(emptyCollection)` ném `IllegalArgumentException`** — dùng `EnumSet.noneOf(E.class)` nếu collection rỗng. Bản overload `copyOf(Collection, E.class)` thì chấp nhận rỗng.
- **`new EnumSet<>()` / `new EnumMap<>()` không compile** — không có constructor public. `EnumMap` bắt buộc `new EnumMap<>(Status.class)`, sai class ⇒ `ClassCastException` khi dùng.
- **`EnumSet` không null-safe:** `contains(null)` trả `false` (không ném), nhưng `EnumMap.get(null)` / `put(null, v)` ⇒ **`NullPointerException`**.
- **`equals` khác `Set` chuẩn:** hai `EnumSet` chỉ bằng nhau nếu **cùng kiểu enum**. `EnumSet.of(Day.MON).equals(EnumSet.of(Color.RED))` = `false`. `HashSet` của enum thì dùng `equals/hashCode` thật nên cũng `false` — nhưng lý do khác.
- **`hashCode` của enum là identity hash** (`Object.hashCode()`) ⇒ `HashSet<Status>` có **thứ tự iterate không ổn định giữa các lần chạy JVM**. Đừng snapshot test so sánh thứ tự của `HashSet<Enum>` — dùng `EnumSet` hoặc sort trước khi assert.
- **`EnumSet` không serializable được** (ném `NotSerializableException`); phải serialize thành `List`/mảng string rồi `EnumSet.copyOf` khi đọc lại.
- **Không dùng `ordinal()` làm ID lưu DB** — thứ tự khai báo enum có thể bị đổi khi refactor, dẫn tới dữ liệu cũ sai ý nghĩa. `EnumMap`/`EnumSet` dùng `ordinal()` bên trong là chi tiết implementation, đừng để nó lọt ra DB.
- **`EnumSet.of()` không có overload rỗng** — `EnumSet.of()` với 0 tham số không tồn tại; dùng `noneOf`.
- **Câu hỏi xoáy:** "Vì sao `EnumMap` nhanh hơn `HashMap`?" → vì index trực tiếp theo `ordinal()` không cần băm và không cần object node.
- **Câu hỏi xoáy:** "Dùng `EnumMap` thay `HashMap` cho mọi enum-key map được không?" → Không, nếu map phải nhận key không thuộc enum (dữ liệu từ DB/JSON cũ) hoặc số lượng trạng thái thay đổi động ⇒ `HashMap` an toàn hơn.

---

## 8) 30 giây tóm tắt miệng

> "`EnumSet` và `EnumMap` là collection chuyên biệt cho enum. Vì enum có số lượng giá trị cố định, JDK biết trước domain nên lưu bằng mảng bit — `EnumSet` ≤ 64 giá trị chỉ tốn đúng 1 `long` — và `EnumMap` dùng mảng index theo `ordinal()` nên không có object node nào; kết quả là nhẹ hơn `HashSet`/`HashMap` nhiều và luôn iterate theo thứ tự natural của enum, ổn định giữa các lần chạy JVM. Tôi dùng `EnumMap` để đếm/thống kê theo trạng thái, `EnumSet` để định nghĩa tập trạng thái hợp lệ. Pitfall: chúng không có constructor public nên phải qua `noneOf`/`allOf`/`of`/`new EnumMap<>(Status.class)`, và `EnumSet.copyOf` với collection rỗng sẽ ném `IllegalArgumentException`."
