# ReentrantLock & Condition — thay thế `synchronized`, điều kiện chờ có kiểm soát

- **Date:** 2026-12-14
- **Topic:** concurrency
- **Level target:** Middle+ / Senior

## 1) Câu hỏi phỏng vấn

Khi nào nên dùng `ReentrantLock` thay cho `synchronized`? `Condition` khác `wait/notify` như thế nào? Khi nào cần **fair lock** (FIFO) và cái giá phải trả là gì?

---

## 2) Giải thích như trẻ lên 3

Hình dung một bàn làm việc có **1 chiếc khoá cửa**:

- `synchronized` là cái khoá mà bạn **không cầm chìa khóa** — ra khỏi phòng là tự động mở khoá, kể cả khi bạn bị ngất giữa chừng (JVM tự lo).
- `ReentrantLock` là cái khoá **có chìa khóa thật**: bạn phải tự `unlock()` trong `finally`, nếu quên thì cửa **khoá vĩnh viễn** và cả hệ thống đứng hình.
- Đổi lại, bạn có thêm: chờ có **timeout** (đợi 200ms rồi bỏ), chờ **bị ngắt** (interrupt), xếp hàng **công bằng** (FIFO), và nhiều **điều kiện chờ** trên cùng một khoá.

Về `Condition`: `wait/notify` là cái **bảng chuông 1 chuông, tất cả mọi người nghe chung** — bạn đánh thức ai đó thì không biết ai đúng, có khi đánh thức nhầm người chưa đủ điều kiện thì lại ngủ tiếp. `Condition` là **nhiều chuông riêng** (`notEmpty`, `notFull`): đánh thức đúng người đang chờ đúng điều kiện.

---

## 3) Giải thích đơn giản cho dev

- `ReentrantLock` implement `Lock` (`java.util.concurrent.locks`), xây trên **AQS** (`AbstractQueuedSynchronizer`): một hàng đợi FIFO của các thread đang chờ, mỗi node có prev/next, trạng thái dùng chung nằm trong `volatile int state`.
  - `lock()` — chặn tới khi có khoá; **không** ném `InterruptedException` (nếu bị interrupt trong lúc chờ, cờ interrupt được giữ lại và set sau khi có khoá).
  - `lockInterruptibly()` — chặn tới khi có khoá, **ném `InterruptedException`** nếu bị interrupt lúc đang chờ (dùng cho worker pool cần huỷ nhanh).
  - `tryLock()` — **không chờ**: có khoá thì `true`, không thì `false` ngay lập tức.
  - `tryLock(long time, TimeUnit unit)` — chờ trong khoảng thời gian rồi trả `false`.
  - `unlock()` — **phải** do đúng thread đang giữ khoá gọi, nếu không ⇒ `IllegalMonitorStateException`.
  - `isLocked()`, `isHeldByCurrentThread()`, `getHoldCount()`, `hasQueuedThreads()`, `getQueueLength()`, `hasQueuedPredecessors()` — **diagnostics**.
- **Reentrant**: cùng một thread có thể `lock()` nhiều lần, phải `unlock()` tương ứng số lần (`getHoldCount()` đếm số lần đang giữ).
- **`Condition`** (`lock.newCondition()`):
  - `await()` — nhả khoá, ngủ trong hàng đợi của condition, **đánh thức ⇒ phải giành lại khoá** mới trả về ⇒ thường **phải trong `try/finally` của `lock`**.
  - `await(long, TimeUnit)` — có timeout.
  - `awaitUninterruptibly()` — không ném `InterruptedException`, nhưng **set lại cờ interrupt** khi trả về.
  - `signal()` — đánh thức **đúng một** thread đang chờ **condition này**; `signalAll()` — đánh thức tất cả.
  - **Spurious wakeup** là có thật (JVM được phép đánh thức ngẫu nhiên) ⇒ **luôn** dùng `while (điều kiện chưa đúng) await();` chứ không dùng `if`.
- **Fair vs non-fair**: mặc định là **non-fair** (barging — thread mới đến có thể " chen" vào trước thread đang chờ). `new ReentrantLock(true)` ⇒ FIFO, không ai chen được, **nhưng** throughput thấp hơn và `tryLock()` **không tôn trọng fairness** (vẫn barge được).
- **`synchronized` vs `ReentrantLock`**:
  - `synchronized` — **JVM quản lý**: luôn unlock khi thoát khối bất thường (throw/return), **reentrant**, đảm bảo happens-before, và **không thể** timeout/interrupt.
  - `ReentrantLock` — nhiều tính năng hơn nhưng **phải tự `unlock()` trong `finally`** ⇒ nếu quên ⇒ khoá rò rỉ ⇒ **deadlock toàn hệ thống**, không chỉ thread đó.
  - Cả hai đều **không reentrant giữa 2 lock khác nhau** ⇒ vẫn có thể deadlock do **lock ordering**.

```java
import java.util.concurrent.locks.ReentrantLock;

ReentrantLock lock = new ReentrantLock();          // non-fair (mặc định)
ReentrantLock fair = new ReentrantLock(true);       // FIFO

lock.lock();
try {
    // critical section
} finally {
    lock.unlock();          // BẮT BUỘC
}
```

---

## 4) Ví dụ code đơn giản

Producer–Consumer cổ điển — dùng 2 `Condition` thay cho `wait/notify` chung:

```java
import java.util.concurrent.locks.Condition;
import java.util.concurrent.locks.ReentrantLock;

public class BoundedBuffer<T> {
    private final ReentrantLock lock = new ReentrantLock();
    private final Condition notFull  = lock.newCondition();  // chuông riêng: "còn chỗ"
    private final Condition notEmpty = lock.newCondition();  // chuông riêng: "có hàng"
    private final Object[] items = new Object[100];
    private int count, putIdx, takeIdx;

    public void put(T x) throws InterruptedException {
        lock.lockInterruptibly();          // cho phép huỷ khi worker bị shutdown
        try {
            while (count == items.length) {   // while, không phải if → tránh spurious wakeup
                notFull.await();               // nhả khoá + ngủ, tỉnh lại → giành lại khoá
            }
            items[putIdx] = x;
            putIdx = (putIdx + 1) % items.length;
            count++;
            notEmpty.signal();                 // đánh thức đúng người đang chờ "có hàng"
        } finally {
            lock.unlock();
        }
    }

    @SuppressWarnings("unchecked")
    public T take() throws InterruptedException {
        lock.lockInterruptibly();
        try {
            while (count == 0) {
                notEmpty.await();
            }
            T x = (T) items[takeIdx];
            items[takeIdx] = null;             // giảm rõ ràng reference → tránh rò rỉ
            takeIdx = (takeIdx + 1) % items.length;
            count--;
            notFull.signal();
            return x;
        } finally {
            lock.unlock();
        }
    }
}
```

Timeout + không chặn cứng:

```java
import java.util.concurrent.TimeUnit;

// Đợi tối đa 200ms rồi bỏ cuộc thay vì chờ vô hạn
if (!lock.tryLock(200, TimeUnit.MILLISECONDS)) {
    throw new BusyException("Hệ thống đang quá tải, thử lại sau");
}
try {
    // critical section
} finally {
    lock.unlock();
}
```

---

## 5) Trả lời Middle+

> `synchronized` là đủ cho phần lớn code: đơn giản, JVM tự unlock khi thoát khối bất thường, không bao giờ "rò khoá". Khi cần nhiều hơn thứ đó — chờ có **timeout** (`tryLock(time)`), chờ **bị interrupt** (`lockInterruptibly`), **thứ tự FIFO** (`new ReentrantLock(true)`), hay **nhiều nhóm điều kiện chờ** riêng trên cùng một khoá — thì tôi chuyển sang `ReentrantLock` + `Condition`. `Condition` thay cho `wait/notify` vì mỗi condition có hàng đợi riêng: `notEmpty.signal()` chỉ đánh thức đúng người đang chờ "có hàng", còn `notify()` đánh thức một người **bất kỳ** trong toàn bộ hàng đợi — rất dễ đánh thức nhầm và gây deadlock. Điều kiện bắt buộc khi dùng `Condition`: `unlock()` trong `finally`, `await()` nằm trong `while` chứ không phải `if` (tránh spurious wakeup), và `signal()` chỉ gọi khi **đang giữ** khoá.

---

## 6) Trả lời Senior

> **Trade-off cốt lõi:** `synchronized` = *an toàn mặc động lực*; `ReentrantLock` = *nhiều tính năng hơn nhưng đòi hỏi kỷ luật*. `synchronized` không bao giờ rò khoá vì JVM lo phần `unlock` khi thread chết/throw; `ReentrantLock` thì phải có `finally` — và chỉ **một** chỗ quên là cả service treo. Ngược lại, `ReentrantLock` cho phép `tryLock` + timeout để **fail fast** thay vì xếp hàng vô hạn (rất quan trọng khi downstream chậm), cho phép `lockInterruptibly()` để shutdown nhanh, và cho phép nhiều `Condition` để tránh hiện tượng "đánh thức nhầm" của `notify()`. Với hệ thống có traffic cao và nhiều loại chờ, đây là khác biệt giữa "chậm" và "treo".
>
> **Fair lock:** chỉ nên bật khi **quan sát được starvation** (một thread đợi vô hạn). Giá phải trả: throughput giảm rõ vì mỗi lần release phải chuyển quyền khoá theo thứ tự ⇒ context switch tăng, cache locality giảm. Tệ hơn: `tryLock()` **không tôn trọng fairness** ⇒ chỉ cần một nhánh code dùng `tryLock` là cơ chế "công bằng" bị đục thủng. Với đa số hệ thống, non-fair cho throughput cao hơn và chỉ starvation là biến hiếm — bật fair "cho có" là tự tạo bottleneck.
>
> **Anti-pattern phổ biến:** giữ khoá trong khi gọi I/O (DB, HTTP, MQ). Toàn bộ request cùng tranh một khoá ⇒ latency p99 bùng nổ và **thread pool cạn** khi downstream chậm. Cách đúng: **tinh luyện lock theo resource** (lock theo `userId`/`orderId` thay vì 1 lock toàn cục), hoặc bỏ shared mutable state đi — dùng `ConcurrentHashMap` / message passing / immutable object + CAS. Nếu phải chờ, dùng `BlockingQueue`/`Semaphore` thay vì tự quản lý khoá.
>
> **Quan sát & chẩn đoán contention:** `getQueueLength()`, `hasQueuedThreads()` cho phép expose metric; `ThreadMXBean.getThreadInfo()` và `jcmd <pid> Thread.print` cho biết thread đang **parked** ở đâu (JVM hiện `Locked ownable synchronizers` cho `ReentrantLock`); JFR event `jdk.ThreadPark` / `jdk.JavaMonitorEnter` cho phép đo **thời gian chờ khoá** theo call-site. Đừng đoán bằng cảm giác — contention phải có số liệu.
>
> **Deadlock:** `ReentrantLock` không giải quyết deadlock kiểu **lock ordering** (A giữ lock1 chờ lock2, B giữ lock2 chờ lock1). Phải đặt quy ước thứ tự acquire toàn cục, hoặc dùng `tryLock(timeout)` để phát hiện và **phá vòng lặp** thay vì chờ vô hạn.
>
> **Virtual threads (Loom):** `ReentrantLock` **không pin** carrier thread (khác `synchronized` ở JDK 21–23; JDK 24 đã gỡ pinning của `synchronized` theo JEP 491). Nhưng một khoá chia sẻ giữa hàng nghìn virtual thread vẫn là **bottleneck**: chúng không chờ đợi mà là **xếp hàng**. Với bài toán "giới hạn số request đồng thời", `Semaphore` (permit) hợp hơn `ReentrantLock`; với bài toán "chia sẻ tài nguyên", dùng hàng đợi thay vì khoá.
>
> **Observability:** nên expose `lock.getQueueLength()` + thời gian chờ (histogram) để cảnh báo **lock starvation** trước khi nó thành sự cố. Và luôn để lời gọi blocking **nằm ngoài** đường ghi trạng thái quan trọng.

---

## 7) Follow-up / pitfall

- **Quên `unlock()` ⇒ khoá rò rỉ vĩnh viễn.** Luôn `try { ... } finally { lock.unlock(); }`. Cân nhắc bọc `lock` trong 1 helper để không lặp lại pattern.
- **`unlock()` mà không đang giữ khoá ⇒ `IllegalMonitorStateException`** (đúng như `synchronized`).
- **`Condition.signal()` khi không giữ khoá ⇒ `IllegalMonitorStateException`** — `await()`/`signal()` đều yêu cầu đang giữ khoá.
- **`await()` ném `InterruptedException` ⇒ khoá đã được giành lại** trước khi ném ⇒ `finally` vẫn phải `unlock()` (nếu không sẽ rò rỉ).
- **`if` thay vì `while` quanh `await()`** ⇒ chết vì spurious wakeup / `IllegalMonitorStateException` khi điều kiện đã đổi.
- **`await()` phải nằm trong `try` bao `finally unlock()`** — `await` giải phóng khoá khi ngủ và **giành lại** khi tỉnh.
- **`tryLock()` barge được cả trên fair lock** ⇒ đừng tin fairness tuyệt đối nếu có nhánh dùng `tryLock`.
- **`signal()` chỉ đánh thức 1 thread** — nếu nhiều thread chờ cùng condition mà điều kiện chỉ cho 1 người đi tiếp thì phải `signalAll()`, nếu không sẽ còn thread ngủ vĩnh viễn.
- **`notify()` không tôn trọng điều kiện** ⇒ dễ đánh thức nhầm ⇒ deadlock; `Condition` giải quyết đúng vấn đề này.
- **`lock()` vs `lockInterruptibly()`:** `lock()` **không** ném `InterruptedException` (cờ interrupt được set sau khi giành khoá) ⇒ dùng `lockInterruptibly()` cho worker cần dừng nhanh.
- **Reentrant count phải khớp:** `lock(); lock();` ⇒ cần `unlock()` 2 lần (xem `getHoldCount()`).
- **Giữ khoá khi gọi I/O** ⇒ bottleneck, p99 tăng vọt. Đây là lỗi phổ biến nhất khi review code.
- **Không cần `ReentrantLock` khi đã có `AtomicInteger`/`AtomicReference`/`ConcurrentHashMap`** — lock đồng nghĩa với khoá toàn cục, còn CAS chỉ khoá 1 ô. Chọn công cụ nhẹ nhất.
- **Câu hỏi xoáy:** "Fair lock có luôn tốt không?" → Không: throughput giảm, và `tryLock` phá fairness.
- **Câu hỏi xoáy:** "`synchronized` còn nhanh hơn `ReentrantLock` không?" → Từ JDK 15 biased locking đã bị gỡ; ở JDK 21+ cả hai đều dùng cơ chế park thread khi tranh chấp, chênh lệch hiệu năng nhỏ và phụ thuộc pattern — hãy **đo** trên workload thật thay vì tin benchmark cũ.

---

## 8) 30 giây tóm tắt miệng

> "`synchronized` là lựa chọn mặc định: đơn giản, JVM tự unlock khi thread chết hay throw nên không bao giờ rò khoá. Tôi chuyển sang `ReentrantLock` khi cần thêm tính năng mà `synchronized` không có: chờ có timeout hoặc fail fast bằng `tryLock`, chờ bị interrupt bằng `lockInterruptibly`, thứ tự FIFO bằng `new ReentrantLock(true)`, và nhiều nhóm chờ độc lập bằng `Condition` — `Condition` tốt hơn `wait/notify` vì mỗi điều kiện có hàng đợi riêng nên `notEmpty.signal()` chỉ đánh thức đúng người đang chờ hàng, tránh đánh thức nhầm gây deadlock. Ba nguyên tắc: luôn `unlock()` trong `finally`, luôn `while` chứ không phải `if` quanh `await()`, và `signal()` chỉ gọi khi đang giữ khoá. Pitfall production lớn nhất là giữ khoá khi gọi I/O — phải tinh luyện lock theo resource hoặc chuyển sang message passing; và fair lock chỉ bật khi thấy starvation vì `tryLock` vẫn barge được."
