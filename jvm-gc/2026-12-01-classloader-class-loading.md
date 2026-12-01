# Class Loading & ClassLoader trong JVM: parent-delegation, SPI và classloader leak

- **Date:** 2026-12-01
- **Topic:** jvm-gc
- **Level target:** Middle+ / Senior

## 1) Câu hỏi phỏng vấn

"Class được load vào JVM như thế nào? Parent-delegation model là gì và tại sao `java.lang.String` không bao giờ bị load lại dù bạn đặt file `String.class` trong classpath? Spring Boot fat jar đánh dấu thuộc tính gì để load được, và làm sao tránh **classloader leak** khi redeploy trên Tomcat?"

---

## 2) Giải thích như trẻ lên 3

Hình dung máy chủ là một **tủ sách** (JVM). Sách (class) được lấy ra từ khi cần dùng, không phải lấy sẵn hết.

- Mỗi **tủ con** (ClassLoader) có quy tắc: "Hỏi tủ cha trước, không có thì tự tìm trong tủ mình." Giống nhóm trẻ đi tìm đồ chơi: hỏi mẹ trước, mẹ không có thì mới tự mày lo.
- Sách nào đã lấy ra rồi thì **cất lại đúng chỗ cũ**, không lấy bản khác — nên `String` chỉ có một bản trong cả tiến trình.
- Khi bạn thêm thư viện mới (driver JDBC, plugin), thư viện đó cần "giấy giới thiệu" để tủ JVM chịu lấy sách của nó — đó là `META-INF/services/...` (SPI).

---

## 3) Giải thích đơn giản cho dev

Class được load theo **3 bước**: **define** (nạp byte code từ `.class`/JAR) → **link** (verify + prepare + resolve) → **initialize** (chạy static initializer, `static final` constant gán tại đây).

**Parent-delegation model** (từ `ClassLoader.loadClass`):

```text
AppClassLoader (classpath) → PlatformClassLoader (JDK core, ext) → BootstrapClassLoader (rt.jar / java.*)
        ↑ ưu tiên hỏi cha trước; chỉ tự tìm khi cha không có
```

Hệ quả quan trọng: các class lõi (`java.lang.*`, `javax.*`) luôn đến từ Bootstrap ClassLoader → **không thể override** bằng classpath của app (đây là lý do `java.lang.String` trong classpath của bạn bị bỏ qua). Đây cũng là nền tảng của **SPI**: `ServiceLoader` nạp driver từ `META-INF/services/java.sql.Driver` — thứ mà parent delegation sẽ không load vì parent không có.

Ba loại ClassLoader quan trọng:

| Loại | Nạp từ đâu | Ghi chú |
|---|---|---|
| Bootstrap | `rt.jar` / module path của JDK | Ghi vào `java.*`; `getClassLoader()` trả `null` |
| Platform | `java.sql`, `jdk.*` | Java 9+ tách từ `ExtClassLoader` |
| Application (AppClassLoader) | classpath, `-cp`, JAR | Đọc `java.class.path` |

**Classloader leak** = các ClassLoader cũ bị giữ lại bởi tham chiếu, khiến toàn bộ class đã load của nó không bị GC → dần dẫn tới `OutOfMemoryError: Metaspace` sau nhiều lần redeploy. Nguồn giữ thường gặp: thread pool / `Timer` / JDBC driver đăng ký callback, `ThreadLocal`, static collection, `DriverManager` giữ reference driver, listener chưa `unregister`.

---

## 4) Ví dụ code đơn giản

Xem classloader thực tế và hiệu ứng parent-delegation:

```java
public class ClassLoaderDemo {
    public static void main(String[] args) {
        ClassLoader cl = String.class.getClassLoader();       // null  -> do Bootstrap load
        System.out.println("String loader = " + cl);

        ClassLoader app = ClassLoaderDemo.class.getClassLoader();
        System.out.println("App loader = " + app);
        System.out.println("parent của App = " + app.getParent());

        // Kiểm tra class nào thực sự được load
        System.out.println(String.class.getProtectionDomain()
                .getCodeSource().getLocation());               // luôn trỏ về rt.jar / java.base
    }
}
```

Khai báo SPI (driver do app cung cấp, không cần `Class.forName`):

```text
src/main/resources/META-INF/services/java.sql.Driver
└── nội dung: com.mysql.cj.jdbc.Driver
```

```java
// ServiceLoader đọc file trên, driver được load đúng qua parent-delegation
Driver d = ServiceLoader.load(Driver.class).findFirst().orElseThrow();
```

Classloader leak kinh điển — thread giữ reference tới classloader cũ:

```java
// SAI: static executor sống mãi, giữ classloader của webapp cũ
static final ExecutorService EXECUTOR = Executors.newFixedThreadPool(5);
EXECUTOR.submit(() -> legacyJob());   // -> leak sau mỗi lần redeploy

// ĐÚNG: dừng và dispose trong lifecycle destroy của app
@PreDestroy
void shutdown() {
    EXECUTOR.shutdownNow();
    legacyJobClassHolder = null;       // clear static reference
}
```

---

## 5) Trả lời Middle+

- **ClassLoader** là cơ chế nạp class theo **lazy** (chỉ load khi thực sự dùng) và theo **parent-delegation**: `loadClass()` hỏi parent trước, chỉ tự `findClass()` khi parent không tìm thấy.
- Vì vậy: `java.*` luôn từ Bootstrap; class trùng tên trong classpath của app sẽ bị bỏ qua (không phải lỗi "class not found").
- **Class identity** trong JVM là cặp `(binary name, defining ClassLoader)` → hai class cùng tên ở **khác classloader** là **khác kiểu**, không ép kiểu chéo được. Đây là gốc rễ của các lỗi `ClassCastException` khi deploy lại app.
- 3 bước: define → link → initialize. Class chỉ initialize một lần cho mỗi classloader (đồng bộ, thread-safe).
- **SPI** (`java.util.ServiceLoader` + `META-INF/services`) là cách chuẩn để mở rộng mà không phụ thuộc compile-time — dùng cho JDBC driver, SLF4J binding, `java.security.Provider`.
- Kiểm tra bằng `X.class.getClassLoader()`, `getParent()`, `getProtectionDomain().getCodeSource().getLocation()`.

---

## 6) Trả lời Senior

**Vì sao parent-delegation vẫn là bắt buộc:**

- **Bảo mật**: không cho app override `java.lang.String`, `SecurityManager`, hay thư viện core để hở lỗ hổng.
- **Tính nhất quán**: một `Class` chỉ được định nghĩa bởi một loader → tránh class identity split.
- Nhưng parent-delegation **không phải luật cứng** — child **được phép** `loadClass()` tự tìm trước (chỉ cần `super.loadClass()` fallback). Đây chính là cách các container/plugin system (OSGi, Tomcat WebAppClassLoader) load thư viện riêng.

**Chiến lược load trong production:**

- **Thứ tự ưu tiên**: `java.class.path` → module path → `-Xbootclasspath/a` (chỉ dùng cho agent) → `java.ext.dirs` (đã bỏ ở Java 9+).
- **Spring Boot fat jar**: `LaunchedURLClassLoader` đọc entry từ nested JAR (`BOOT-INF/lib/*.jar`) theo nested-jar protocol, và các entry `META-INF/services/` được `JarLauncher` gộp lại để SPI vẫn hoạt động.
- **Với Java module system**: `ClassLoader` + module layer là hai khái niệm khác nhau — module quy định *visibility*, classloader quy định *định nghĩa class*. Một module có thể đọc module khác nhưng vẫn phải chia sẻ loader để dùng chung type.
- **Isolation vs. shared**: nếu muốn 2 plugin dùng chung `DTO`, phải đặt DTO ở loader cha (parent-first). Nếu không, mỗi plugin có class riêng → không cast được, tốn memory, và dễ lệch phiên bản dependency.

**Classloader leak — trọng tâm vận hành:**

- Leaked loader giữ **toàn bộ class metadata** → `Metaspace` phình dần. Triệu chứng: redeploy nhiều lần trên Tomcat → `OutOfMemoryError: Metaspace` dù heap vẫn trống.
- Vòng giữ tham chiếu: `ClassLoader → Class → static field → Thread/Executor → Runnable → ClassLoader`. Chặn bằng cách **null static field** trong `stop()`/`@PreDestroy`, `shutdownNow()` thread pool, `DriverManager.deregisterDriver()`.
- `ThreadLocal` trong thread pool không `remove()` → giữ value (và classloader) qua các request.
- Công cụ chẩn đoán: `jcmd <pid> GC.class_histogram` xem `ClassLoader` instance count tăng theo số lần deploy; `-Xlog:class+load=info` để đếm class thực tế nạp; heap dump → MAT → tìm `GC Root` là `ClassLoader`.
- **Giảm rủi ro**: `-XX:+HeapDumpOnOutOfMemoryError`, `MetaspaceSize`/`MaxMetaspaceSize` cấp hạn chế thay vì để OOM; redeploy luôn theo quy trình restart JVM cho workload nặng (Kubernetes `RollingUpdate` sạch hơn hot-redeploy).

**Trade-off:** dùng chung loader (fat jar, ít class) → nhẹ, nhưng dễ xung đột version. Dùng loader riêng per-jar (container) → cô lập tốt, đổi dependency không sập app, nhưng tốn memory và phải xử lý duplicate class cẩn thận.

---

## 7) Follow-up / pitfall

**Q:** "App có class `com.example.Utils` trong cả JAR lẫn thư mục `target/classes`, class nào được load?"

**A:** Theo thứ tự classpath (tuỳ `Class-Path` trong JAR và thứ tự `-cp`), chỉ class **đầu tiên** được load; class còn lại bị bỏ qua. Không có "classpath conflict error" mặc định — chỉ khi `split package` với JPMS hoặc module path mới báo lỗi.

**Q:** "Có nên override `loadClass()` để load plugin không?"

**A:** Được, nhưng phải cẩn thận: đảm bảo vẫn gọi `super.loadClass()` (fallback), không để lọt class `java.*`, và phải quản lý vòng đời loader. Sai chỗ dễ tạo leak hoặc mất tính nhất quán type.

**Q:** "`NoClassDefFoundError` khác `ClassNotFoundException` thế nào?"

**A:** `ClassNotFoundException` = không **tìm thấy** class trên classpath (lỗi runtime khi load bằng tên). `NoClassDefFoundError` = class **đã tìm thấy và định nghĩa** nhưng thiếu dependency của nó (VD class được load trước khi dependency JAR kịp nạp, hoặc thiếu `javax.*` sau khi đổi package). `NoClassDefFoundError` thường che mất `ClassNotFoundException` gốc → phải xem `Caused by`.

**Q:** "Dùng `Thread.currentThread().getContextClassLoader()` để làm gì?"

**A:** Là loader *hiện tại theo ngữ cảnh thread*, dùng để nạp resource theo kiểu "gần với caller hiện tại". Quan trọng ở container (Tomcat/Spring Boot) khi code trong thư viện nạp resource/driver theo loader của webapp; cũng là nơi phát sinh rò rỉ: thread pool giữ `contextClassLoader` cũ → leak. Luôn set lại `setContextClassLoader` khi trả thread về pool, hoặc dùng `ClassLoader#close()` (Java 9+) để đóng loader.

**Pitfall hay gặp:**

- Dùng `Class.forName("com.x.Y")` với `initialize=true` mặc định → chạy static initializer ngay, có thể gây side-effect lúc khởi động. Dùng SPI để load lazily.
- `static` field trong class của webapp giữ reference tới listener/thread → leak sau redeploy.
- Đặt file `java.lang.String.class` trong classpath để "override" → **không bao giờ được dùng**, dễ gây hiểu nhầm.
- `ThreadLocal` không `remove()` trong `finally` → rò rỉ qua thread pool.
- Đóng gói 2 phiên bản cùng dependency trong fat jar → class nào được load phụ thuộc thứ tự JAR, dễ lỗi `NoSuchMethodError` mà rất khó truy.
- Dùng `new SecureRandom()` mỗi request → chặn entropy, nên khởi tạo 1 instance `static final` dùng chung (thread-safe).

---

## 8) 30 giây tóm tắt miệng

"JVM load class lazy qua ClassLoader theo parent-delegation: hỏi cha trước, không có mới tự tìm — nên java.lang.String luôn đến từ Bootstrap và class trùng tên trong classpath của app bị bỏ qua, đồng thời đây cũng là nền tảng để SPI (META-INF/services + ServiceLoader) load driver/plugin. Class identity là cặp tên class + defining classloader, nên hai class cùng tên ở khác loader là khác kiểu và không cast chéo được. Ở tầng production, thứ tự ưu tiên là parent-first để bảo mật và nhất quán, còn container thì tách loader riêng để cô lập plugin — đổi lại phải quản lý version duplicate. Điểm hay hỏi nhất là classloader leak: tham chiếu vòng ClassLoader → static field → thread/Executor → Runnable giữ class cũ lại, làm Metaspace phình dần sau nhiều lần redeploy; cách chặn là shutdown thread pool, null static field, deregister driver, remove ThreadLocal trong finally, và đếm ClassLoader instance bằng jcmd GC.class_histogram để phát hiện sớm."
