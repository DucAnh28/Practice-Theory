# Kubernetes Probes và Graceful Shutdown: deploy an toàn cho Spring Boot

- **Date:** 2026-12-08
- **Topic:** devops
- **Level target:** Middle+ / Senior

## 1) Câu hỏi phỏng vấn

"Kubernetes quyết định pod sống hay chết bằng cách nào? Phân biệt **liveness**, **readiness** và **startup** probe, và khi nào dùng cái nào? Khi pod bị terminate, làm sao để request đang xử lý không bị cắt ngang — **graceful shutdown** thực hiện thế nào với Spring Boot?"

## 2) Giải thích như trẻ lên 3

Kubernetes giống nhà trọ có quản lý sàn:

- **Liveness (còn sống không)**: quản lý đi kiểm tra "bạn còn thở không?". Trả lời sai → Kubernetes **giết** pod và tạo pod mới. Giống bác sĩ kiểm tra sức khoẻ, thấy tim ngừng đập thì gọi cấp cứu.
- **Readiness (sẵn sàng chưa)**: hỏi "bạn đã sẵn sàng nhận khách chưa?". Trả lời "chưa" → pod **vẫn sống** nhưng **không được gửi traffic** vào. Giống quầy lễ tân bảo "xin chờ chút, tôi đang sắp xếp".
- **Startup (khởi động xong chưa)**: dành cho app khởi động lâu. Trong lúc chưa sẵn sàng, Kubernetes **không hỏi liveness/readiness**, chỉ chờ. Giống lúc bánh xe đang nướng, chưa cho ai đi.

Còn "graceful shutdown" là: khách đang ăn dở thì cho ăn xong đã, đừng giật bàn — nhưng cũng không đợi mãi.

## 3) Giải thích đơn giản cho dev

| Probe | Câu hỏi | Hành động khi fail | Mục đích |
|---|---|---|---|
| **liveness** | App có còn sống không? | **Restart** container | Phát hiện deadlock, treo, OOM |
| **readiness** | App có nhận traffic được không? | **Bỏ khỏi Service endpoints** | Tạm dừng khi đang warm-up, mất dependency, quá tải |
| **startup** | App đã khởi động xong chưa? | Restart nếu quá thời gian | App khởi động chậm, bảo vệ khỏi liveness giết sớm |

Nguyên tắc phân biệt:

- **Liveness không bao giờ phụ thuộc dependency ngoài.** Nếu liveness check gọi DB và DB chết → Kubernetes restart hàng loạt pod → thảm họa (restart loop) trong khi app vốn vẫn ổn. Liveness chỉ nên kiểm tra trạng thái **nội bộ của process**.
- **Readiness thì được phụ thuộc dependency**, vì mục đích là "tao chưa phục vụ được thì đừng gửi khách vào". Readiness fail = pod vẫn chạy (không restart) nhưng traffic được chuyển đi.
- **Startup probe dùng `startupProbe`**: khi có nó, K8s **disable liveness và readiness** cho tới khi startup thành công. Đây là lý do không cần `initialDelaySeconds` to trong `livenessProbe` — cách sạch hơn là dùng `failureThreshold × periodSeconds` để cho app đủ thời gian warm-up.

**Graceful shutdown** là phần đối tác của probe: khi pod bị xoá (rolling update, scale-in, node drain), K8s gửi `SIGTERM` và chờ đợi `terminationGracePeriodSeconds` (mặc định 30s) trước khi `SIGKILL`. Nếu app không xử lý `SIGTERM`, request đang chạy bị cắt → client thấy 502/504, và đặc biệt là **job đang ghi dở ra DB bị mất**.

Chuỗi đúng đắn khi terminate:

1. Pod bị xoá → **readiness probe fail** → Service ngừng gửi traffic mới vào pod (đây là lý do readiness quan trọng cho shutdown).
2. K8s gửi `SIGTERM` → app bắt đầu **dừng nhận việc mới**.
3. App chờ các request đang chạy xong (bounded theo `grace period`).
4. Hết thời gian → `SIGKILL`.

## 4) Ví dụ code đơn giản

**Cấu hình probes trong `application.yml` (Spring Boot 3):**

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, liveness, readiness   # actuator
  endpoint:
    health:
      probes:
        enabled: true                        # bật /actuator/health/liveness và /readiness
      group:
        liveness:
          include: livenessState             # chỉ trạng thái nội bộ process
        readiness:
          include: readinessState, db, redis # kèm dependency
```

```yaml
# manifest: dùng cả 3 probe
livenessProbe:
  httpGet: { path: /actuator/health/liveness, port: 8080 }
  periodSeconds: 10
  failureThreshold: 3
readinessProbe:
  httpGet: { path: /actuator/health/readiness, port: 8080 }
  periodSeconds: 5
  failureThreshold: 2
startupProbe:
  httpGet: { path: /actuator/health/liveness, port: 8080 }
  periodSeconds: 5
  failureThreshold: 30        # cho tối đa 150s khởi động, trong lúc này không hỏi liveness
```

**`/actuator/health/liveness` phải chỉ kiểm tra process, không gọi DB:**

```java
// bean đăng ký trong liveness group: KHÔNG gọi dependency ngoài
@Bean
HealthIndicator livenessState() {
    return () -> Health.up().build();
}
```

**Graceful shutdown — phía Spring Boot:**

```yaml
server:
  shutdown: graceful          # bật graceful shutdown
spring:
  lifecycle:
    timeout-per-shutdown-phase: 20s
```

**Phía JVM/Spring, `SIGTERM` sẽ tự kích hoạt luồng shutdown:**

```java
@RestController
public class OrderController {

    @PreDestroy
    void onShutdown() {
        // dừng nhận việc mới, đẩy việc đang chạy vào queue để worker xử lý nốt
        inFlightQueue.markDraining();
    }
}
```

**Tắt pod có kiểm soát (kiểm tra drain + pod đã sẵn sàng):**

```bash
kubectl drain node-1 --ignore-daemonsets --timeout=5m
kubectl delete pod myapp-7d9f -n prod --grace-period=30
```

**Ở client (Java) — dùng `RestClient`/`WebClient` với connection pool để tránh request dở bị đứt:**

```java
@Bean
RestClient restClient(RestClient.Builder builder) {
    return builder
        .requestFactory(ClientHttpRequestFactoryBuilder.JdkClientHttpRequestFactoryBuilder
            .newBuilder()
            .build())
        .build();
}
```

## 5) Trả lời Middle+

Ba probe có ba việc khác nhau, tôi dùng đúng mục đích:

- **Liveness**: "process còn sống không" → restart. Chỉ dùng endpoint không chạm dependency ngoài, ví dụ `/actuator/health/liveness`. Nếu app bị treo/deadlock thì K8s tự restart.
- **Readiness**: "nhận traffic được không" → gỡ khỏi endpoint. Dùng khi app vừa start còn đang warm-up cache/connection pool, hoặc dependency (DB, cache) đang chập chờn. Pod vẫn sống, chỉ là không nhận khách.
- **Startup**: dành cho app khởi động lâu (JVM cold start, migration, cache warm-up). Có nó thì không cần `initialDelaySeconds` cực lớn.

Với **graceful shutdown**, tôi bật `server.shutdown=graceful` và cấu hình `timeout-per-shutdown-phase` ngắn hơn `terminationGracePeriodSeconds` để app kịp dừng nhận request và trả lời request đang chạy trước khi K8s `SIGKILL`. Nếu job nền ghi DB, tôi chuyển việc đang chạy vào queue để xử lý nốt thay vì để bị cắt.

## 6) Trả lời Senior

Ở production, tôi xem probe là **cơ chế self-healing**, nên thiết kế nó như một vòng lặp có trạng thái, không phải một câu lệnh:

- **Tách "liveness" khỏi "readiness" là ranh giới quan trọng nhất.** Liveness phụ thuộc dependency là nguyên nhân kinh điển của **restart loop** khi DB chập chờn: cả cụm pod bị restart liên tục, rồi DB lại bị tăng tải vì app vừa restart xong. Liveness nên chỉ hỏi "process còn phản hồi không" — ví dụ endpoint `/actuator/health/liveness` chỉ đọc trạng thái nội bộ, và probe **timeout phải ngắn hơn** `periodSeconds` để một lần check chậm không bị tính thành fail.
- **Readiness là "circuit breaker" ở tầng Kubernetes.** Cho phép giảm tải lên DB khi DB chập chờn, thay vì để app retry càng nhiều càng tệ. Nhưng phải cẩn thận: readiness phụ thuộc dependency là **mũi tên hai chiều** — nếu cả app lẫn DB cùng chờ nhau thì toàn cụm đứng yên. Thường dùng `failureThreshold` + `successThreshold` để hysteresis, tránh flapping.
- **Trạng thái `Availability` phụ thuộc cả 3 probe.** Nếu readiness fail thì pod vẫn "Running" nhưng không có endpoint → traffic tổng giảm dần. Dashboard phải phân biệt `Running` với `Ready`, nếu không sẽ tưởng hệ thống còn 100% trong khi thực tế đã mất capacity.
- **Graceful shutdown cần đồng bộ với `preStop` hook.** Chỉ `SIGTERM` là chưa đủ: traffic còn tới trong vài giây đầu (K8s chưa kịp cập nhật endpoint). Quy chuẩn là: `preStop` hook `sleep 5-10s` (hoặc gọi endpoint để readiness fail ngay) → sau đó mới `SIGTERM`. Như vậy request mới không còn chạm pod đang chết.
- **`terminationGracePeriodSeconds` phải > thời gian shutdown của app.** Nếu app cần 25s để drain mà K8s chỉ cho 30s rồi `SIGKILL`, các request dở sẽ bị cắt đúng lúc cần nhất. Ngược lại, đặt quá dài (5 phút) làm rollout chậm và tốn slot trong quota.
- **Với long-running job / batch**, graceful shutdown phải kèm **checkpoint + resume**: job ghi batch dở thì lưu offset, pod mới nhận việc và tiếp tục từ đó, tránh chạy lại và trùng dữ liệu (cần idempotency key).
- **Long-lived connections (WebSocket, SSE)** không tự dóng theo `SIGTERM`; cần gửi frame "server đang đóng" để client reconnect sang pod khác, và dùng `terminationGracePeriodSeconds` để có thời gian gửi.
- **Connection draining vs pool**: nếu dùng HikariCP, cần `maximumPoolSize` + thời gian shutdown sao cho request đang dùng connection còn kịp trả về. K8s `preStop` sleep cũng giúp chờ các request đang chờ connection.
- **Observability**: lưu lý do pod bị restart (liveness fail) và số lần restart. Restart loop là triệu chứng, không phải nguyên nhân — luôn tìm lý do gốc ở dependency hoặc deadlock, đừng chỉ tăng `failureThreshold` để "cho qua".
- **Feature flag kill switch**: cho logic mới, luôn có cờ tắt từ xa để rollback mà không cần deploy lại — đặc biệt khi lỗi chỉ xuất hiện ở một vùng.

## 7) Follow-up / pitfall

- **Pitfall 1**: liveness probe gọi DB/Redis → DB chập chờn làm cả cụm pod restart loop. Liveness phải chỉ kiểm tra process.
- **Pitfall 2**: dùng `initialDelaySeconds: 300` cho liveness để "cho app kịp start" → app treo 4 phút mới bị phát hiện, lỗi kéo dài. Dùng `startupProbe` thay cho delay.
- **Pitfall 3**: quên readiness → pod vừa start xong đã nhận traffic nhưng connection pool/ cache còn trống → lỗi 502 hàng loạt. Readiness chính là chỗ để chặn.
- **Pitfall 4**: bật `server.shutdown=graceful` nhưng quên `timeout-per-shutdown-phase` → app treo vô hạn, K8s `SIGKILL` giữa chừng, vẫn mất request dở.
- **Pitfall 5**: không có `preStop` hook → có request mới vẫn tới pod đang chết trong vài giây đầu, request đó rơi mất.
- **Pitfall 6**: đặt `terminationGracePeriodSeconds` ngắn hơn thời gian drain của app → job nền bị cắt dở, dữ liệu ghi nửa.
- **Pitfall 7**: scale-in / drain node mà không dừng traffic trước → websocket và request dở bị đứt; cần `kubectl drain` + kiểm tra pod đã `Ready=false`.
- **Pitfall 8**: readiness phụ thuộc DB và DB lại chờ app → deadlock vận hành; nên tách "sẵn sàng nhận" khỏi "dependency khỏe" (chỉ dùng liveness cho bản thân app).
- **Follow-up**: "Không dùng Spring Actuator thì sao?" → vẫn làm được bằng một endpoint health tự viết trả `200`/`500`, hoặc dùng `exec` probe gọi script; nhưng actuator có sẵn `AvailabilityState` và nhóm health nên tiện hơn.
- **Follow-up**: "Probe check chậm thì sao?" → `timeoutSeconds` phải ngắn hơn `periodSeconds`; nếu probe timeout mà không có `failureThreshold` đủ cao, một lần nghẽn mạng sẽ khiến pod restart oan.
- **Follow-up**: "Deploy không downtime thì liên quan gì?" → rolling update dựa chính vào readiness: pod mới phải Ready mới nhận traffic, pod cũ phải nhận SIGTERM và drain trước khi bị xoá. Probe sai là nguyên nhân phổ biến nhất của downtime khi deploy.

## 8) 30 giây tóm tắt miệng

"Kubernetes dùng ba probe với ba mục đích khác nhau: **liveness** hỏi process còn sống không, fail thì Kubernetes restart pod — nên nó phải chỉ kiểm tra nội bộ process, tuyệt đối không gọi DB hay Redis, nếu không sẽ rơi vào restart loop mỗi khi DB chập chờn; **readiness** hỏi app có nhận traffic được không, fail thì pod vẫn chạy nhưng bị gỡ khỏi endpoint, đây là chỗ để chặn traffic lúc warm-up hoặc khi dependency chập chờn; **startup** dành cho app khởi động lâu, có nó thì không cần `initialDelaySeconds` to. Với shutdown, tôi bật `server.shutdown=graceful`, cấu hình `timeout-per-shutdown-phase` ngắn hơn `terminationGracePeriodSeconds`, và thêm `preStop` hook sleep vài giây để traffic ngừng chạm pod trước khi `SIGTERM` tới — vì nếu không, request mới vẫn kịp gửi tới pod đang chết. Với job nền thì thêm checkpoint để resume thay vì chạy lại, tránh trùng dữ liệu."
