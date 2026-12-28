# JIT Compiler, deoptimization và tiered compilation trong JVM

- **Date:** 2026-12-28
- **Topic:** jvm-gc
- **Level target:** Middle+ / Senior

## 1) Câu hỏi phỏng vấn

"JVM biên dịch bytecode ra native code lúc nào? C1 và C2 khác nhau thế nào, tiered compilation hoạt động ra sao, và **deoptimization** xảy ra khi nào — vì sao code chạy nhanh bỗng nhiễu chậm lại?"

---

## 2) Giải thích như trẻ lên 3

Hình dung máy chủ là một **đầu bếp** (JVM) và món ăn là code của bạn.

- Lúc mới vào bếp, đầu bếp **đọc công thức** (bytecode) và nấu thử theo kiểu thường (interpreter) — chậm nhưng ít phí.
- Món nào được gọi nhiều lần thì đầu bếp **ghi chú lại cách nấu** vào sổ tay (JIT), nấu lần sau nhanh hơn nhiều.
- Có hai đầu bếp: **C1** (nấu nhanh, kiểu an toàn) và **C2** (nấu lâu hơn nhưng tối ưu kỹ). Khi nào cũng có cả hai cùng nấu, chọn theo độ "nổi tiếng" của món.
- Nếu công thức bị sửa (code hot bị thay đổi hành vi), sổ tay cũ **không còn đúng** → đầu bếp **xóa sổ tay, quay về nấu thử** (deoptimization). Đó là lý do code nhiều nhánh, đa hình nặng sẽ chậm hơn bạn tưởng.

---

## 3) Giải thích đơn giản cho dev

Bytecode là **mã trung gian** của JVM, chạy bằng **interpreter** (`-Xint`) ở dạng giải thích — chậm. **JIT compiler (C1/C2)** biên dịch bytecode thành **native code** lúc runtime để chạy như code biên dịch sẵn.

**Tiered compilation** (mặc định từ Java 8, `TieredCompilation=true`):

```text
M bytecode (đọc từ class file)
  │  bị gọi > ~200 lần (Tier3InvocationThreshold) hoặc vòng lặp nóng
  ▼
C1 (client, tier 1-3) — compile nhanh, code tốt, ít tối ưu
  │  số lần gọi tích luỹ vượt ngưỡng (Tier4InvocationThreshold ~5000, hoặc ~1500 với OSR)
  ▼
C2 (server, tier 4) — profile-guided, escape analysis, inlining aggressive
```

- **C1**: nhanh, an toàn, chạy được ngay sau vài trăm lần gọi.
- **C2**: tối ưu sâu dựa trên **profile** (nhánh nào hay chạy, kiểu dữ liệu nào thường gặp, null-check nào không bao giờ fail). C2 chỉ compile được sau khi có profile đủ tin cậy → đó là lý do **warm-up**.
- **OSR (On-Stack Replacement)**: vòng lặp chạy nhiều lần ngay từ đầu (VD xử lý 1 triệu record) sẽ được C2 compile giữa chừng và thay code đang chạy.

**Deoptimization**: C2 đã giả định "object này luôn là `String`" nhưng thực tế có `Integer` → giả định sai → JVM **invalidate** code đã compile, quay về interpreter/C1 rồi compile lại. Thường gặp khi:

- **Megamorphic call site**: cùng một call site nhận nhiều kiểu khác nhau (thường do interface + proxy/framework).
- Class bị **redefine** bởi agent (Mockito, HotSwap).
- Giả định "null check luôn fail/success" bị phá.

**Điểm quan trọng**: JIT không deoptimize vì code "chậm" — nó deoptimize vì **giả định sai**. Code chậm hơn ở production thường do **profile pollution** (data thật khác data trong test) chứ không phải vì JIT "chưa ngấm ngầm".

---

## 4) Ví dụ code đơn giản

**Ví dụ 1 — đo hiệu quả JIT (warm-up):**

```java
public class WarmUpDemo {
    static long work(int n) {
        long sum = 0;
        for (int i = 0; i < n; i++) sum += i;
        return sum;
    }

    public static void main(String[] args) {
        for (int round = 0; round < 5; round++) {
            long t0 = System.nanoTime();
            work(100_000_000);          // workload nặng để trigger OSR
            long ms = (System.nanoTime() - t0) / 1_000_000;
            System.out.println("round " + round + ": " + ms + " ms");
        }
    }
}
```

Chạy với `java -XX:+PrintCompilation WarmUpDemo` → vòng đầu chậm (interpreted), các vòng sau nhanh hơn rõ rệt (C2 đã compile).

**Ví dụ 2 — kích hoạt deoptimization do call site đa hình:**

```java
interface Shape { double area(); }
record Circle(double r) implements Shape { public double area() { return Math.PI * r * r; } }
record Square(double s) implements Shape { public double area() { return s * s; } }

public class DeoptDemo {
    static double compute(Shape s) { return s.area(); }   // call site dùng chung

    public static void main(String[] args) {
        Shape s = new Circle(2);
        compute(s);                       // C2 compile với giả định: area() trả về Circle
        s = new Square(3);                // giả định bị phá -> deoptimization
        compute(s);
        System.out.println(compute(s));
    }
}
```

**Ví dụ 3 — xem log JIT:**

```bash
# Cấp độ log để theo dõi compile / deopt
java -XX:+UnlockDiagnosticVMOptions \
     -XX:+PrintCompilation \
     -XX:+PrintInlining \
     -XX:+LogCompilation \
     -XX:LogFile=hotspot.log \
     -jar app.jar
```

Trong `hotspot.log` tìm các dòng `made not entrant` (code đã bị loại) để thấy deoptimization xảy ra ở method nào.

---

## 5) Trả lời Middle+

- JVM chạy bytecode bằng **interpreter**, và **JIT compiler** (Just-In-Time) biên dịch **hot method** thành native code lúc runtime để chạy nhanh như native code.
- **C1**: compile nhanh, tối ưu ở mức cơ bản → dùng cho code ít chạy. **C2**: tối ưu sâu dựa trên runtime profile → dùng cho code chạy rất nhiều.
- **Tiered compilation** (mặc định) chuyển dần: interpreter → C1 → C2, nên app cần **warm-up** vài giây đến vài phút tùy tải.
- **OSR** cho phép compile giữa chừng một vòng lặp đang chạy → tránh trường hợp method chạy mãi không bao giờ thoát.
- **Deoptimization**: khi **runtime profile sai** so với giả định của C2 (null check, kiểu dữ liệu, receiver type), JVM loại code đã compile và biên dịch lại.
- Dùng `-XX:+PrintCompilation` để xem method nào được compile, `-XX:+PrintInlining` để xem method nào **không** được inline.
- **Phỏng đoán hiệu năng**: nếu benchmark chạy vài giây thì đo cả **JIT time** và **GC time**, không chỉ thời gian thực thi.

---

## 6) Trả lời Senior

**Trade-off của các flag JIT quan trọng:**

| Cờ | Ý nghĩa | Khi nào dùng |
|---|---|---|
| `-XX:-TieredCompilation` | Chỉ dùng C2 | Benchmark chuẩn, không đổi workload |
| `-XX:TieredStopAtLevel=1` | Chỉ C1 (compile nhanh) | **Cold start / CLI / job ngắn** — startup nhanh hơn nhiều |
| `-XX:+PrintCompilation` | Log compile | Debug hiệu năng |
| `-XX:CompileCommand=...` | Blacklist method | Tránh compile method lỗi (đôi khi hữu ích, cũng làm code chậm) |

**Deoptimization trong production — đọc đúng:**

- **Nguyên nhân gốc không phải "JIT chậm"** mà là **profile không đại diện**: ví dụ endpoint chủ yếu xử lý `List` rỗng ở dev nhưng thực tế chạy batch 100k record → C2 compile theo profile của dev → deopt liên tục ở production.
- **Megamorphic call site**: nếu một interface có > 2–3 implementation thực tế được gọi tại cùng chỗ, C2 không inline được → mỗi call thành invokeinterface thật. Cách xử lý: đóng gói implementation vào **type-specific dispatch**, dùng `instanceof` chain nhỏ, hoặc chuyển sang dispatch table.
- **Đo deopt thực tế**: `-XX:+UnlockDiagnosticVMOptions -XX:+LogCompilation` → file `hotspot.log`, đếm dòng `made not entrant` theo method. Hoặc **JFR**: event `jdk.Deoptimization` (chỉ có ở bản đủ tính năng) / `jdk.CompilerStatistics`.
- **Inlining budget**: `-XX:MaxInlineSize=35` (mặc định), `-XX:FreqInlineSize=325`, `-XX:MaxInlineLevel=15`. Method > 325 byte bytecode thường **không** được inline → ảnh hưởng lớn tới throughput của hot path.
- **Bật `PrintInlining`** để thấy `too big` / `hot method too big` / `callee is too large` — nguyên nhân phổ biến nhất khiến code "tưởng nhanh" hoá ra chậm.

**Observability & vận hành:**

- **JFR (Java Flight Recorder)** là công cụ chuẩn ở production: `-XX:StartFlightRecording=duration=60s,filename=app.jfr` → phân tích bằng **JMC** hoặc `jfr` CLI (`jfr summary app.jfr`, `jfr print --events jdk.ExecutionSample app.jfr`). Nên bật sẵn (dễ 1% overhead) thay vì bật khi sự cố.
- **Đừng đổi JIT flag trong lúc sự cố**: `TieredStopAtLevel=1` là "cứu hộ" cho cold-start app nhưng sẽ **giảm throughput ổn định** 20–40%. Chỉ dùng tạm và có thời hạn.
- **AOT vs JIT**: với workload batch/deterministic, **AppCDS** (Class Data Sharing) hoặc **GraalVM Native Image** loại bỏ warm-up và cho startup ms — nhưng đánh đổi reflection/dynamic proxy và profile-driven optimization.
- **JVM 21+**: **Generational ZGC**, và **JFR cải thiện** giúp đo allocation rate + GC pause tốt hơn; cân nhắc `-XX:+UseZGC` cho service latency-sensitive với heap lớn.

**Trade-off kinh điển của tuning:**
- Tăng heap → GC ít hơn nhưng **không** tăng throughput nếu bottleneck là CPU-bound allocation.
- Giảm JIT aggressiveness (compile ít hơn) → dễ hiểu hơn nhưng throughput giảm ở long-running service.
- **Container**: đặt `-XX:MaxRAMPercentage` và cũng `-XX:ReservedCodeCacheSize` / `-XX:+UseCodeCacheFlushing`; JIT code cache đầy sẽ **tắt JIT** (fallback về interpreter) → đơn giản là "app tự nhiễu chậm sau vài giờ".

---

## 7) Follow-up / pitfall

**Q:** "Tại sao benchmark của tôi chạy 3 giây mà production vẫn chậm hơn?"

**A:** Vì benchmark chưa đủ "nóng" — phần lớn thời gian đo được là **interpreted/C1**, chưa phải code C2 tối ưu. Nguyên nhân gốc: (1) workload thật khác workload benchmark, (2) call site đa hình khiến C2 không inline, (3) dữ liệu thật làm **giả định của C2 sai** → deopt liên tục. Kiểm bằng `PrintCompilation` + đếm `made not entrant`.

**Q:** "Có cách nào biết method nào đang bị deoptimize không?"

**A:** Có: `-XX:+LogCompilation -XX:LogFile=hotspot.log` → grep `made not entrant` / `made zombie` theo method name. Hoặc dùng **JFR** với event `jdk.Deoptimization`. Hoặc bật `-XX:+PrintCompilation` và tìm dòng `made not entrant` in ngay trong stdout.

**Q:** "`-XX:+UseCompressedClassPointers` khác gì với JIT?"

**A:** Không liên quan trực tiếp — đó là **layout** của object trong heap (giảm kích thước reference), không phải JIT. Nhưng nó giảm footprint → giảm pressure → **ít GC hơn** → cải thiện throughput gián tiếp.

**Q:** "Có nên dùng `-XX:+UseParallelGC` thay vì G1 cho service không?"

**A:** Tùy workload. ParallelGC cho **batch/throughput** (GC pause ngắn, throughput cao). G1 cho **service latency-sensitive** (pause mục tiêu, cân bằng). Với heap lớn (> 8–16GB) cân nhắc **ZGC** (pause < 1ms, overhead thấp). Điều chỉnh GC thường **đáng chú ý hơn** nhiều so với flag JIT.

**Pitfall hay gặp:**

- **Đo trong JIT storm**: chạy benchmark quá ngắn → kết luận sai. Cần warm-up riêng và đo **JVM uptime**.
- **`-XX:TieredStopAtLevel=1` dùng như fix vĩnh viễn** → giảm throughput production 20–40%.
- **Bật `-XX:+PrintCompilation` trong production lâu** → log cực lớn, tốn disk và gây nhiễu.
- **`-XX:CompileThreshold` chỉnh tay quá thấp** → code bị compile lại liên tục, CPU đốt cháy.
- **Giả định "JIT deopt = bug trong code của tôi"** → thường là **framework tạo proxy/lambda nhiều** (Spring, Jackson) → call site megamorphic. Fix ở tầng thiết kế dispatch, không phải ở tầng JVM.
- **Trong container, quên set heap/code cache theo limit** → JVM tự tính theo host RAM → bị OOMKill dù cấu hình container nhỏ.
- **Tranh luận "JIT nhanh hơn AOT"** → phụ thuộc workload: AOT thắng ở cold start và predictability, JIT thắng ở code động và profile-specific optimization.

---

## 8) 30 giây tóm tắt miệng

"JVM chạy bytecode bằng interpreter rồi JIT (C1/C2) biên dịch hot method thành native code lúc runtime; tiered compilation đưa code đi từ interpreter lên C1 rồi C2 theo số lần gọi, và OSR cho phép compile giữa chừng một vòng lặp đang chạy — đó là lý do app cần warm-up. Khi runtime profile sai với giả định của C2 (null check, kiểu dữ liệu, receiver type) thì JVM deoptimization: loại code đã compile và biên dịch lại. Trong production tôi đo bằng -XX:+PrintCompilation, -XX:+PrintInlining và LogCompilation để đếm dòng 'made not entrant', dùng JFR để theo dõi; nguyên nhân deopt phổ biến nhất không phải lỗi code mà là profile không đại diện và call site megamorphic do framework tạo proxy nhiều. Về tuning: TieredStopAtLevel=1 chỉ dùng cho cold-start job ngắn, còn service dùng GC flag và heap là đòn bẩy lớn hơn JIT flag; và luôn để code cache/heap theo đúng limit container."
