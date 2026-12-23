# Distributed Tracing với OpenTelemetry — Truy vết một request xuyên nhiều service

- **Date:** 2026-12-23
- **Topic:** microservices
- **Level target:** Middle+ / Senior

## 1) Câu hỏi phỏng vấn

"Một request vào API gateway sau đó đi qua 5 service và 2 message broker. Có lúc người dùng báo 'chậm' nhưng log từng service đều bình thường. Bạn truy vết chuỗi xử lý đó như thế nào? Trace là gì, span là gì, context được truyền qua HTTP và Kafka ra sao? Vì sao dùng OpenTelemetry thay vì tự chế log correlation?"

## 2) Giải thích như trẻ lên 3

Bạn gửi một bưu kiện đi qua nhiều bưu cục. Mỗi bưu cục ghi lại "tôi xử lý lúc mấy giờ, mất bao lâu".

Nếu chỉ có giờ xử lý của từng bưu cục riêng lẻ, bạn không biết tổng thời gian là bao lâu và cụt giữa đường. Nếu mỗi bưu cục viết lên **cùng một tờ giấy** (mã đơn hàng) đi kèm bưu kiện, thì đọc tờ giấy là biết toàn bộ hành trình: ai làm, làm bao lâu, chỗ nào chậm.

**Trace là tờ giấy đó. Span là mỗi chặng đường đã đi qua. Trace ID là mã đơn hàng.**

## 3) Giải thích đơn giản cho dev

- **Trace** = toàn bộ một luồng xử lý, chia thành nhiềi **span**. Mỗi span có: `traceId` (cả đường đi), `spanId` (chặng này), `parentSpanId` (chặng trước), thời gian bắt đầu/kết thúc, và `attributes` (dữ liệu ngữ cảnh).
- **W3C Trace Context** (chuẩn hiện hành): HTTP truyền context qua **header `traceparent`** (`00-<traceId>-<spanId>-<flags>`) và `tracestate`. Trước đó là `B3` của Zipkin — vẫn thấy trong hệ thống legacy, cần biết để map.
- **Context propagation** là mấu chốt: nếu service B không đọc `traceparent` và tự sinh trace mới, bạn mất liên kết. Với Kafka/RabbitMQ: message header `traceparent` do producer set, consumer đọc và tạo **consumer span** (thường là span con của producer span) — thường dùng `SpanKind.CONSUMER`.
- **OpenTelemetry (OTel)** = chuẩn mở về **instrumentation**, **SDK**, **exporter** (gửi trace đi). Bạn code 1 lần, đổi backend (Jaeger, Tempo, Datadog, New Relic) bằng cách đổi exporter — không phải sửa business code. Đó là lý do "vendor-neutral".
- **Không phải log thay trace**: log là **event cục bộ** (dữ liệu cần đọc/ship alert), trace là **quan hệ cha–con–thời gian giữa các đơn vị xử lý**. Thực tế tốt nhất: **trace + log correlation** — mỗi log line ghi `trace_id`/`span_id` để từ trace nhảy tới log và ngược lại.
- **Sampling**: trace mọi request thì tốn. **Head-based sampling** quyết định ở đầu (nên đánh dấu "sampled" trong `traceparent` để cả chain giữ quyết định); **tail-based sampling** quyết định ở cuối (giữ lại trace có lỗi/slow) — cần collector hỗ trợ (OpenTelemetry Collector Processor).
- **Span attributes** phải **low-cardinality** (không đưa `userId`, `orderId` vào attribute/indexed field — sẽ nổ số metric). Dữ liệu cần truy vết chi tiết thì đưa vào **log/exception event** hoặc baggage cẩn thận.

## 4) Ví dụ code đơn giản

```java
// Spring Boot 3: tự động cả instrumentation HTTP server/client + context propagation
// spring-boot-starter-actuator + opentelemetry-exporter-otlp + micrometer-tracing-bridge-otel
```

```java
// 1) Tạo span thủ công cho business operation
@Service
@RequiredArgsConstructor
public class OrderService {

    private final Tracer tracer;

    public void placeOrder(Long userId) {
        Span span = tracer.spanBuilder("placeOrder")
                .setSpanKind(SpanKind.INTERNAL)
                .setAttribute("user.id", userId)     // chỉ dùng attr low-cardinality
                .startSpan();
        try (Tracer.SpanInScope ws = tracer.withSpan(span)) {
            doBusinessLogic();
        } catch (RuntimeException e) {
            span.recordException(e);
            span.setStatus(StatusCode.ERROR, e.getMessage());
            throw e;
        } finally {
            span.end();
        }
    }
}
```

```java
// 2) Truyền context sang service khác (HTTP client) — dùng Micrometer Tracer
@Service
@RequiredArgsConstructor
public class PaymentClient {

    private final Tracer tracer;
    private final RestClient restClient;

    public void charge(Long orderId, long amount) {
        tracer.currentSpan().ifPresent(s -> s.setAttribute("order.id", orderId));
        restClient.post()
                .uri("http://payment-service/charges")
                .body(new ChargeRequest(orderId, amount))
                .retrieve()
                .toBodilessEntity();   // traceparent tự được inject vào header
    }
}
```

```java
// 3) Kafka: đọc context từ message header, tạo consumer span
@KafkaListener(topics = "order.paid")
public void onOrderPaid(ConsumerRecord<String, String> rec) {
    TextMapPropagator propagator = ContextPropagation.textMapPropagator();
    Context parent = propagator.extract(Context.current(), rec.headers(), getter);

    Span span = tracer.spanBuilder("process order.paid")
            .setParent(parent)
            .setSpanKind(SpanKind.CONSUMER)
            .startSpan();
    try (Tracer.SpanInScope ws = tracer.withSpan(span)) {
        handle(rec.value());
    } finally {
        span.end();
    }
}
```

```yaml
# otel config (OTLP -> collector)
management:
  tracing:
    sampling:
      probability: 0.1        # head-based sampling 10%
  otlp:
    tracing:
      endpoint: http://otel-collector:4318/v1/traces
```

## 5) Trả lời Middle+

- **Trace** = một luồng xử lý end-to-end; **span** = một đơn vị công việc có thời gian, cha–con tạo thành cây. `traceId` giống nhau trong toàn bộ chain, `spanId` khác nhau.
- **Context propagation** = cách mang context từ process này sang process khác: HTTP qua header `traceparent` (chuẩn **W3C Trace Context**), Kafka/RabbitMQ qua **message header**. Bắt buộc dùng cùng format hai đầu, không lệch `B3` vs `W3C`.
- Dùng **OpenTelemetry** vì instrumentation + SDK + exporter tách rời: đổi backend (Jaeger/Tempo/Datadog) chỉ bằng cách đổi cấu hình exporter, business code không đổi.
- Với **Spring Boot 3**: dùng `micrometer-tracing` + `opentelemetry-exporter-otlp`, tự động có span cho HTTP server/client, JDBC, Kafka, Redis; business code chỉ cần `Observation` hoặc `Tracer` khi cần span tay.
- **Log correlation**: log ghi kèm `traceId`/`spanId` → từ trace sang log được, và ngược lại.
- **Sampling** cần bật (ví dụ 10–20%) để không phát điện; trace lỗi/slow nên được ưu tiên giữ lại.

## 6) Trả lời Senior

1. **Tại sao không tự chế `correlationId`?** Vì phải tự truyền qua mọi HTTP client, message header, cả lambda/async; và phải tự quản lý mẫu context phân tán (child span, W3C format, sampling flag). OTel chuẩn hoá điều đó + còn cung cấp metrics/logs trên cùng SDK, một collector, một pipeline.
2. **Head-based vs tail-based sampling**: head-based rẻ và quyết định sớm nhưng **có thể bỏ lỡ đúng trace lỗi** (vì ở đầu chưa biết). Tail-based giữ được trace lỗi/slow nhưng **cần collector đệm toàn bộ trace** → tốn memory, độ trễ và độ phức tạp cao hơn. Production nhiều khi: head-based ở edge + tail-based ở collector cho traffic quan trọng.
3. **Chi phí vận hành**: mỗi span là 1 record gửi đi. Cần kiểm soát **sampling rate**, **attribute cardinality**, và **attribute value length** (giới hạn độ dài chuỗi, không ghi PII). Cân nhắc **drop span không cần thiết** (vd health check, static asset).
4. **Propagation failure là nguyên nhân phổ biến nhất** khiến trace bị "đứt": client không inject header, proxy strip header, message re-publish không copy header, thread pool không truyền context (`ThreadLocal` mất khi submit task — cần `Context` wrap vào task). Đây là điểm phỏng vấn hay: "trace của bạn bị đứt ở đâu?" → kiểm tra propagation, không phải collector.
5. **Async boundary**: khi đi qua queue, producer và consumer thuộc **hai trace chain khác nhau** nếu không dùng link. Cách đúng: dùng **Span Link** (`SpanBuilder.addLink`) thay vì coi consumer span là con — vì không có quan hệ cha–con thật sự về thời gian.
6. **Trace ≠ Metrics ≠ Log**: metrics cho **trend/alert** (low-cardinality, aggregate), trace cho **từng request có lỗi/slow**, log cho **chi tiết sự kiện**. Chỉ dựa vào trace để alert sẽ tốn kém và thiếu context; nên có cả ba.
7. **Sampling decision phải nhất quán trong cả chain**: nếu upstream đã quyết định không sample, `traceparent` phải mang flag đó, và mọi downstream phải tôn trọng → nếu mỗi service tự sample lại sẽ ra nhiều trace rác và chi phí nhân lên.
8. **Bảo mật/privacy**: `traceId` và `userId`/email đính kèm là dữ liệu cá nhân → cần kiểm soát quyền truy cập backend trace (RBAC), retention policy, và không đưa token/PII vào attribute.
9. **Self-observability**: chính pipeline trace có thể hỏng (collector chết, export bị nghẽn) → cần **metrics nội bộ của collector** (dropped spans, export failures) và alert, nếu không thì "không có trace" có thể do hệ thống observability chết chứ không phải app chết.
10. **Chi phí & vendor**: vendor (Datadog/NewRelic) có pricing theo span/host → sample rate quyết định hóa đơn. Cân nhắc **tail-based sampling + drop spans không quan trọng** thay vì sample thấp toàn cục.

## 7) Follow-up / pitfall

**Q:** "Context truyền qua HTTP bằng cách nào, có phải header `X-Request-Id` không?"
**A:** `X-Request-Id` chỉ là id để **correlate log**, không mang cấu trúc cha–con hay thời gian. Context chuẩn là `traceparent` (+ `tracestate`) theo **W3C Trace Context**; hệ thống cũ dùng `X-B3-*` của Zipkin cần map lại.

**Q:** "Thread pool / `CompletableFuture` có làm mất trace không?"
**A:** Có, nếu `context` được gắn vào `ThreadLocal` của SDK: task chạy ở thread khác sẽ không thấy span hiện tại → span mới thành root, cây trace vỡ. Cách sửa: instrument task với context hiện tại (Spring `Observation`/Micrometer đã xử lý sẵn, hoặc `Context.current().wrap(runnable)`).

**Q:** "Consumer Kafka nên là con của producer span không?"
**A:** Không nên theo nghĩa thời gian — producer đã hoàn tất trước khi consumer chạy. Chuẩn khuyến nghị dùng **link** (`addLink`) để biểu thị quan hệ nhân quả mà không phá cây thời gian.

**Q:** "Trace có làm chậm hệ thống không?"
**A:** Bản thân instrumentation rẻ (vài micro giây/span) nếu dùng sampling hợp lý; cái tốn là **export** (network, disk của collector) và **storage**. Với async không block (non-blocking exporter), ảnh hưởng latency request là rất nhỏ.

**Q:** "Nên lưu trace bao lâu?"
**A:** Tuỳ quy định dữ liệu (PII/audit): thường 7–30 ngày cho trace, log lâu hơn. Nếu cần giữ lâu, hãy export sang kho lưu trữ rẻ (S3/object storage) thay vì giữ trong backend trace.

**Pitfall:**
- Đặt `orderId`, `userId`, email vào **attribute** → nổ cardinality, backend trace tốn kém và chậm. Chỉ dùng cho **metric**/log.
- **Mất `traceparent` khi republish message** hoặc khi proxy/WAF strip header → trace đứt, khó truy.
- Sample rate quá thấp (1%) khiến **hầu như không có trace cho lỗi hiếm**; nhớ bật tail-based hoặc luôn giữ trace có lỗi.
- Để **collector là single point of failure** không HA → mất trace toàn hệ thống khi nó chết.
- **Metric có label = traceId/spanId** → vỡ metric backend. Chỉ log nên chứa trace id.
- Dùng `traceparent` tự chế sai format → downstream từ chối parse, thành trace root mới.

## 8) 30 giây tóm tắt miệng

"Trong hệ thống nhiều service, log từng dịch vụ rời rạc không cho biết một request chậm ở đâu. **Distributed tracing** giải quyết điều đó: một **trace** gồm nhiều **span** có quan hệ cha–con và mốc thời gian, mọi span cùng mang một `traceId`. Điều then chốt là **context propagation** — dùng chuẩn **W3C Trace Context** qua header `traceparent` cho HTTP và qua message header cho Kafka, để mọi service nối được vào cùng một cây. Tôi chọn **OpenTelemetry** vì instrumentation tách khỏi backend: viết code một lần, đổi Jaeger/Tempo/Datadog chỉ bằng cách đổi exporter. Vận hành thì phải chú ý ba thứ: **sampling** phải nhất quán trong cả chain và nên giữ lại trace có lỗi; **attribute phải low-cardinality**, không đưa `userId`/`orderId` vào; và **log phải ghi kèm `trace_id`** để hai hệ thống nối vào nhau. Ngoài ra, khi đi qua queue thì nên dùng **span link** thay vì span con, vì producer đã xong trước khi consumer chạy."
