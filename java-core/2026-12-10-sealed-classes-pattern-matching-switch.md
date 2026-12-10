# Sealed class & Pattern Matching — exhaustive switch trong Java 17/21

- **Date:** 2026-12-10
- **Topic:** java-core
- **Level target:** Middle+ / Senior

## 1) Câu hỏi phỏng vấn

`sealed` class là gì? Nó khác gì `final` / `abstract`? Khi nào nên dùng `sealed` + `switch` pattern? Tại sao compiler bắt buộc `default` phải cover hết các nhánh?

---

## 2) Giải thích như trẻ lên 3

Hình dung một bảng "các loại hình học": hình tròn, hình vuông, hình tam giác — và không có hình nào khác được phép. Giống như một đội vận động viên có danh sách thành viên đóng: không ai tùy ý gia nhập thêm. Vì biết trước danh sách đó, máy có thể bảo đảm bạn không bỏ sót trường hợp nào khi xử lý.

---

## 3) Giải thích đơn giản cho dev

- `sealed` (Java 17, JEP 409) cho phép **giới hạn** các class con có thể extend/implement một type. Khai báo: `sealed interface Shape permits Circle, Square {}` (hoặc `permits` ngầm định nếu các lớp con nằm cùng file).
- Ba từ khoá đi kèm:
  - `sealed` — cha: cho phép con mở rộng, nhưng chỉ trong danh sách `permits`.
  - `non-sealed` — con: muốn mở lại nhánh, cho phép mọi class khác extend tiếp.
  - `final` — con: đóng hẳn nhánh, không ai extend được nữa.
- Lợi ích lớn nhất: **exhaustive matching**. Khi bạn `switch` trên một `sealed` type với pattern matching, compiler biết đúng hết các subclass ⇒ **bắt buộc cover hết nhánh, không cần `default`**. Thiếu nhánh ⇒ **compile error** (không phải runtime bug).
- Pattern matching trong `switch` (JEP 441, Java 21): `case Circle c -> ...`, hỗ trợ `when` (guard): `case Circle c when c.radius() > 0 -> ...`.
- `instanceof` cũng dùng pattern: `if (o instanceof Circle c) { c.radius(); }` — biến `c` chỉ sống trong block `if`, không cần `cast` thủ công.
- `record` là `final` nên **tự động** là một nhánh đóng trong hierarchy `sealed`.

```java
// switch expression trả về giá trị (Java 14+)
double area = switch (shape) {
    case Circle c    -> Math.PI * c.radius() * c.radius();
    case Square s    -> s.side() * s.side();
    case Rect r       -> r.width() * r.height();
}; // không cần default: compile-time exhaustive
```

---

## 4) Ví dụ code đơn giản

```java
sealed interface Shape permits Circle, Square, Rect {}

record Circle(double radius) implements Shape {}
record Square(double side)   implements Shape {}
record Rect(double width, double height) implements Shape {}
```

```java
// 1) switch expression + pattern matching (Java 21)
public static double area(Shape shape) {
    return switch (shape) {
        case Circle c -> Math.PI * c.radius() * c.radius();
        case Square s -> s.side() * s.side();
        case Rect r   -> r.width() * r.height();
    }; // thiếu nhánh → compile error: "the switch expression does not cover all possible input values"
}
```

```java
// 2) Guard (when) + null handling + fallback cho type mở rộng
public static String describe(Object o) {
    return switch (o) {
        case null                                  -> "null";
        case Circle c when c.radius() == 0        -> "tròn rỗng";
        case Circle c                              -> "tròn r=" + c.radius();
        case Square s                              -> "vuông cạnh=" + s.side();
        case Rect r                                -> "chữ nhật " + r.width() + "x" + r.height();
        default                                   -> "loại khác";
    };
}
```

```java
// 3) instanceof pattern — bỏ cast thủ công
public static boolean isCircle(Object o) {
    if (o instanceof Circle c) {
        return c.radius() > 0;   // c có kiểu Circle ở đây
    }
    return false;
}
```

```java
// 4) non-sealed: mở lại nhánh (ví dụ thêm loại hình mới về sau)
sealed interface Event permits OrderCreated, OrderCancelled {}

record OrderCreated(String id)          implements Event {}
non-sealed record OrderCancelled(String id, String reason) implements Event {}
// -> OrderCancelled có thể còn bị extend tiếp ⇒ switch trên Event BẮT BUỘC có default
```

---

## 5) Trả lời Middle+

> `sealed` (Java 17) là cách giới hạn số lớp con được phép kế thừa/implement một type, kèm ba từ khoá `sealed` / `non-sealed` / `final` để mỗi nhánh đóng hay mở. Tôi dùng nó cho các hierarchy domain nhỏ và ổn định — kiểu hình học, trạng thái đơn hàng, các loại event — chủ yếu để **switch pattern matching (Java 21) trở nên exhaustive**: compiler bắt buộc cover hết các nhánh nên thêm một loại mới sẽ gây **compile error** thay vì chạy production rồi mới lọt bug. Với `instanceof` pattern (`o instanceof Circle c`) tôi cũng bỏ được cast thủ công, biến pattern chỉ có scope trong block.

---

## 6) Trả lời Senior

> **Trade-off & vì sao chọn `sealed` thay `enum`:** enum đóng hoàn toàn, nhưng mỗi instance mang state riêng và bị giới hạn ở 1 type duy nhất. `sealed` cho phép **mỗi nhánh là một type riêng**, mỗi type có field riêng ⇒ phù hợp với domain có dữ liệu khác nhau, và vẫn giữ được tính exhaustive. Ngược lại, nếu cần mở rộng type mới liên tục mà không muốn sửa switch, `sealed` là **sai lựa chọn** — lúc đó dùng `non-sealed` hoặc chuyển sang `instanceof` chain / visitor.
>
> **Exhaustiveness là lợi ích lớn nhất nhưng cũng là "breaking change" by design:** mỗi lần thêm một nhánh mới sẽ fail compile ở mọi `switch` chưa xử lý ⇒ đây là chủ ý, nhưng đừng dùng `sealed` cho những type hay đổi (enum trạng thái nghiệp vụ vẫn đôi khi hợp hơn vì không cần `permits` ceremony).
>
> **Pattern matching + `null`:** `case null` phải được viết **trước** (Java 21 đã cho phép null trong switch pattern). Với `switch` expression dùng trong `Optional`/null-heavy code, cẩn thận `NullPointerException` khi pattern match lên biểu thức null.
>
> **Performance:** pattern matching trên `switch` compile thành `invokedynamic` + `typeSwitch` (Java 21 có `SwitchBootstraps` tối ưu cho sealed/pattern) — thường nhanh hơn chuỗi `instanceof` + cast, và javac còn reorder branch theo tần suất. Nhưng đừng kỳ vọng đây là bottleneck cần tối ưu tay; ưu tiên đọc code.
>
> **Domain modeling:** hierarchy `sealed` là cách **đóng API contract**: người gọi biết chính xác các biến thể mà xử lý được. Kết hợp với `record` (tự động final) để biến thể mang dữ liệu ⇒ pattern matching + destructuring (`case Circle(double r)`) rất gọn. Lưu ý: **record phải khai báo `implements`** shape; nếu bạn muốn dùng deconstruct pattern phải có record component trùng tên.
>
> **Migration:** chuyển enum sang sealed cần đổi cả serialization/deserialization, DB schema, và mọi chỗ `switch` trong codebase — nên làm theo giai đoạn, có feature flag, và cân nhắc giữ enum ở boundary (API contract) còn sealed ở domain model.

---

## 7) Follow-up / pitfall

- **Thiếu nhánh ⇒ compile error, không phải runtime.** Đây là điểm cốt lõi của `sealed`. Nhưng lưu ý: nếu bất kỳ nhánh nào là `non-sealed`, hierarchy **không còn exhaustive** ⇒ `switch` **bắt buộc** phải có `default`.
- **`permits` và quy tắc khác file:** nếu tất cả subclass nằm **cùng một file** với `sealed` type thì `permits` không bắt buộc; nếu khác file thì **phải** khai báo `permits` (và cả 2 file phải cùng package, hoặc cùng module với `exports`).
- **`non-sealed` là con của `sealed`, không phải của `final`:** một `sealed` type không được vừa `non-sealed` vừa `final` — compiler sẽ báo lỗi.
- **`switch` trên `sealed` type có `default`:** vẫn compile được (default bị coi là unreachable nhưng hợp lệ) — nhưng **đừng thêm default một cách mù quáng**, sẽ mất đi lợi ích compile-time safety. Tránh `default -> throw new IllegalStateException()` trừ khi thực sự cần.
- **Guard (`when`) không làm mất exhaustiveness:** `case Circle c when ...` vẫn tính là đã cover nhánh `Circle`, nhưng nếu guard **false** lúc runtime thì cần nhánh khác hoặc `default` để không rơi vào trạng thái "không match".
- **`case null` phải đặt trước** trong `switch` pattern (Java 21+). Với Java 17 chỉ có `instanceof` pattern, phải check null riêng bằng `Objects.nonNull`.
- **Pattern phải là type cụ thể, không dùng `var` trong pattern** — `case var x ->` không hợp lệ vì không tạo được binding kiểu cụ thể. Và **một pattern không được có cùng tên biến với pattern khác trong cùng switch** (trừ khi cùng tên trong `when` guard không phải binding mới).
- **Câu hỏi xoáy:** "Sealed khác gì `final`?" → `final` = không ai extend được; `sealed` = chỉ vài class con được chỉ định, còn lại bị chặn.
- **Câu hỏi xoáy:** "Dùng `sealed` thay `enum` được không?" → Được khi mỗi biến thể cần hành vi/dữ liệu riêng; không dùng khi các biến thể chỉ là nhãn hằng số.

---

## 8) 30 giây tóm tắt miệng

> "`sealed` trong Java 17 cho phép tôi đóng hierarchy: chỉ những class con được `permits` mới extend được, và mỗi nhánh đánh dấu `final` / `non-sealed` / `sealed`. Giá trị lớn nhất khi ghép với switch pattern matching của Java 21: vì compiler biết hết biến thể, `switch` trở thành exhaustive và **thiếu nhánh là compile error** — nên thêm loại mới không bao giờ lọt bug production. `instanceof` pattern cũng giúp bỏ cast thủ công. Tôi dùng cho domain hierarchy nhỏ ổn định như hình học, trạng thái đơn hàng, event; còn nếu loại mới thêm liên tục thì `sealed` sẽ thành gánh nặng và nên dùng enum hoặc `non-sealed`. Pitfall: nếu có một nhánh `non-sealed` thì hierarchy mất exhaustiveness và `switch` bắt buộc có `default`."
