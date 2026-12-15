# Spring `Filter` vs `Interceptor` — chặn request ở tầng nào, khi nào dùng cái nào

- **Date:** 2026-12-15
- **Topic:** java-spring
- **Level target:** Middle+ / Senior

## 1) Câu hỏi phỏng vấn

Trong Spring Boot, `Filter` và `HandlerInterceptor` khác nhau ở đâu? Thứ tự chạy thế nào? Khi nào nên dùng cái nào? Làm sao skip auth cho một vài endpoint mà không ảnh hưởng endpoint khác?

---

## 2) Giải thích như trẻ lên 3

Hình dung 1 tòa nhà có 2 lớp cửa:

- **`Filter`** là **cửa ngoài, trước cả khi vào sảnh**. Ai cũng phải đi qua: khách, nhân viên, robot quét bảo mật, file tĩnh, request lỗi. Ở đây bạn **không biết** khách đi vào phòng nào — chỉ biết họ đang vào tòa nhà.
- **`Interceptor`** là **cửa trong sảnh, trước phòng họp**. Chỉ khách đã đi đúng đường tới phòng mới bị chặn — và lúc này bạn **biết rõ** họ đi họp phòng nào, họp về việc gì.

Vậy nên: muốn kiểm tra "ai cũng phải qua" (ghi log, gzip, CORS, rate limit, correlation id) → `Filter`. Muốn kiểm tra "endpoint này có được phép không" (quyền theo `@PreAuthorize`, skip theo annotation trên method) → `Interceptor`.

---

## 3) Giải thích đơn giản cho dev

**`Filter`** — `jakarta.servlet.Filter`, chạy ở tầng **Servlet container**, trước `DispatcherServlet`:

```java
void doFilter(ServletRequest req, ServletResponse res, FilterChain chain) throws IOException, ServletException;
```

- Đăng ký: `@Component` + `@Order(n)`, hoặc `FilterRegistrationBean<MyFilter>` (dùng để set `order`, `urlPatterns`, `asyncSupported`).
- Chạy cho **mọi** request đi qua container: `/actuator/**`, `/static/**`, `/error`, cả OPTIONS preflight.
- Thấy **raw** `HttpServletRequest/Response` → có thể **wrap** lại request/response (ví dụ đọc body nhiều lần, đo thời gian, thêm header).
- **Không** biết handler method nào sẽ xử lý ⇒ không thể query theo tên endpoint.
- Exception ném ra trong filter **không** đi qua `DispatcherServlet` ⇒ **không** được `@ControllerAdvice`/`@ExceptionHandler` bắt ⇒ phải `try/catch` ngay trong filter.

**`HandlerInterceptor`** — tầng **Spring MVC**, chạy **sau** khi `DispatcherServlet` đã tìm được handler:

```java
boolean preHandle(HttpServletRequest req, HttpServletResponse res, Object handler);   // false ⇒ dừng chain
void postHandle(HttpServletRequest req, HttpServletResponse res, Object handler, ModelAndView mav);
void afterCompletion(HttpServletRequest req, HttpServletResponse res, Object handler, Exception ex);
```

- Đăng ký: `WebMvcConfigurer#addInterceptors(InterceptorRegistry)`.
- `handler` là `HandlerMethod` ⇒ đọc được **annotation trên method/class** (`@PublicEndpoint`, `@OrderRequired`…) để bypass theo từng endpoint.
- `preHandle` chạy **sau** `HandlerMapping` ⇒ thuộc phạm vi handler, không phải phạm vi URL thô.
- `postHandle` chạy **sau** handler, **trước** khi render view — với `@ResponseBody` (REST) thì **không có view** ⇒ `postHandle` **không chạy**.
- `afterCompletion` chạy **sau** khi render xong, là chỗ đúng để dọn resource / ghi metric cuối cùng.

**Thứ tự chạy (request thường):**

```
FilterChain (doFilter trước)
  → Spring Security FilterChain (nếu có)
    → DispatcherServlet
      → HandlerMapping → Interceptor.preHandle
        → Controller
      → Interceptor.postHandle      (bỏ qua với @ResponseBody)
    → Interceptor.afterCompletion
  → FilterChain (phần sau doFilter)
```

**Async (`@Async`, `Callable`, `DeferredResult`, `WebFlux` trả `Mono`):**

- Filter đăng ký `DispatcherType.REQUEST` mặc định ⇒ **không** chạy lại ở dispatch `ASYNC` (`OncePerRequestFilter#shouldNotFilterAsyncDispatch()` trả `true`).
- Interceptor **`preHandle` chạy lần 2** ở dispatch `ASYNC` ⇒ log/đếm sẽ **đếm trùng**, cần guard.
- Với async, `postHandle`/`afterCompletion` **không** chạy theo luồng thường: `DispatcherServlet` gọi `afterConcurrentHandlingStarted`; interceptor implement `AsyncHandlerInterceptor` thì nhận callback đó, còn interceptor thường thì `afterCompletion` được gọi ngay với `ex = null`.

---

## 4) Ví dụ code đơn giản

**Filter — gắn correlation id + đo thời gian xử lý (áp dụng cho mọi request):**

```java
import jakarta.servlet.*;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.slf4j.MDC;
import org.springframework.core.annotation.Order;
import org.springframework.stereotype.Component;
import java.io.IOException;
import java.util.UUID;

@Component
@Order(1)                                  // số nhỏ = chạy sớm hơn
public class CorrelationIdFilter implements Filter {

    @Override
    public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain)
            throws IOException, ServletException {
        HttpServletRequest request = (HttpServletRequest) req;
        HttpServletResponse response = (HttpServletResponse) res;

        String traceId = request.getHeader("X-Trace-Id");
        if (traceId == null || traceId.isBlank()) {
            traceId = UUID.randomUUID().toString();
        }
        MDC.put("traceId", traceId);
        response.setHeader("X-Trace-Id", traceId);

        long start = System.nanoTime();
        try {
            chain.doFilter(req, res);      // đi tiếp xuống DispatcherServlet
        } finally {
            long ms = (System.nanoTime() - start) / 1_000_000;
            MDC.put("durationMs", String.valueOf(ms));   // log JSON có traceId + duration
            MDC.remove("traceId");
            MDC.remove("durationMs");
        }
    }
}
```

**Interceptor — bypass auth cho endpoint public, dựa trên annotation trên method:**

```java
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.stereotype.Component;
import org.springframework.web.method.HandlerMethod;
import org.springframework.web.servlet.HandlerInterceptor;

@Component
public class AuthInterceptor implements HandlerInterceptor {

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler)
            throws Exception {
        if (!(handler instanceof HandlerMethod hm)) {
            return true;                          // không phải controller (vd. resource) → cho qua
        }
        if (hm.hasMethodAnnotation(PublicEndpoint.class)
                || hm.getBeanType().isAnnotationPresent(PublicEndpoint.class)) {
            return true;                          // endpoint public → bypass
        }
        // TODO: kiểm tra token / quyền, nếu fail trả 401 tại đây
        return true;
    }

    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response,
                                Object handler, Exception ex) {
        // luôn chạy ⇒ chỗ đúng để dọn resource, đo metric, ghi access log
    }
}
```

**Đăng ký interceptor (WebMvcConfigurer):**

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(authInterceptor)
                .addPathPatterns("/api/**")
                .excludePathPatterns("/api/public/**");   // trừ khi endpoint có @PublicEndpoint
    }
}
```

---

## 5) Trả lời Middle+

> `Filter` nằm ở tầng Servlet container, chạy **trước** `DispatcherServlet`, áp dụng cho **mọi** request (kể cả `/actuator`, static resource, `/error`) và chỉ thấy `HttpServletRequest/Response` thô — nên phù hợp cho việc áp dụng chung: ghi access log, thêm correlation id, gzip, CORS, rate limit, kiểm tra token ở tầng thấp. `HandlerInterceptor` nằm ở tầng Spring MVC, chạy **sau** khi `DispatcherServlet` đã map được handler, nên `handler` là `HandlerMethod` và tôi đọc được annotation trên method — dùng để bypass auth theo từng endpoint (`@PublicEndpoint`) thay vì hard-code path. Về mặt dọn dẹp, tôi luôn đặt logic sau xử lý vào `afterCompletion` vì `postHandle` **không chạy** với `@ResponseBody`, và nếu `preHandle` trả `false` thì `afterCompletion` cũng không chạy ⇒ phải tự release resource đã mở ngay trong `preHandle`. Lỗi phổ biến nhất là dùng `postHandle` để đo thời gian cho REST API và thấy số liệu luôn bằng 0.

---

## 6) Trả lời Senior

> **Trade-off cốt lõi:** `Filter` là **cross-cutting ở tầng container** — chạy cho mọi request nên overhead phát sinh trên cả static/health check, và không có khái niệm handler ⇒ phải bypass bằng path/header thô. `Interceptor` **gắn với endpoint** nên nhẹ hơn và có ngữ cảnh đầy đủ, nhưng chỉ cover được phần request đi qua `DispatcherServlet` — còn request lỗi ở tầng container, forward/error dispatch hay resource tĩnh thì không có interceptor nào chạy. Quy tắc chọn của tôi: **khả năng thấy handler/annotation → Interceptor; áp dụng cho mọi thứ, không cần biết endpoint → Filter.**
>
> **Vị trí trong chain bảo mật:** Spring Security là một **filter chain** (`springSecurityFilterChain`), chạy trước interceptor ⇒ nếu muốn bỏ qua security cho endpoint public, phải cấu hình ở Security (`permitAll`) chứ không cố làm trong Interceptor (interceptor chạy sau, request đã bị chặn rồi). Với CORS: `CorsFilter` phải **trước** security filter chain, nếu không preflight `OPTIONS` bị chặn 401 ⇒ dùng `http.cors(...)` để Spring tự đặt `CorsFilter` đúng chỗ.
>
> **Exception & error contract:** exception trong `Filter` **không** đi qua `DispatcherServlet` ⇒ không có `@RestControllerAdvice` ⇒ phải bắt trong filter và tự serialize error response (đủ dùng `ObjectMapper` inject qua `FilterRegistrationBean`), nếu không sẽ trả lỗi HTML mặc định của Tomcat cho client đang gọi JSON API. Ngược lại, exception trong `Interceptor` vẫn đi qua `HandlerExceptionResolver` nên `@ExceptionHandler` bắt được. Với `DispatcherType.ERROR` cần filter riêng mới xử lý được lỗi đã render.
>
> **Async & observability:** ở luồng async, interceptor `preHandle` chạy **hai lần** (dispatch `REQUEST` rồi `ASYNC`) ⇒ metric đếm request bằng interceptor sẽ nhân đôi; phải đo ở filter hoặc guard bằng attribute/request attribute. `MDC` và `RequestContextHolder` là **ThreadLocal** ⇒ **không** tự truyền sang thread của `@Async`/`CompletableFuture`; phải copy thủ công (`MDC.getCopyOfContextMap()`) hoặc dùng wrapper để không mất traceId giữa các thread. `afterCompletion` vẫn là nơi đúng để đóng span/metric, với async nên implement `AsyncHandlerInterceptor#afterConcurrentHandlingStarted` để đóng span đúng thời điểm.
>
> **Double registration & thứ tự:** khai báo filter bằng `@Component` **và** bằng `FilterRegistrationBean` ⇒ cùng 1 logic chạy **2 lần**. Thứ tự filter được điều khiển bằng `@Order`/`FilterRegistrationBean#setOrder`; khi phụ thuộc nhau (ví dụ `TracingFilter` phải chạy trước `AuthFilter`) thì đặt rõ ràng thay vì dựa vào thứ tự scan classpath. Với filter cần `asyncSupported = true` thì phải bật ở cả filter và dispatcher.
>
> **Bảo mật & hiệu năng:** filter đọc body (`getInputStream`) sẽ **ăn** stream ⇒ các filter/filter chain phía sau đọc body sẽ ra rỗng ⇒ phải `HttpServletRequestWrapper` để cache body. Không log body/token/PII ở filter. Với rate-limit/IP-based logic thì filter là nơi đúng (đọc IP thật qua `X-Forwarded-For` với danh sách trusted proxy), nhưng phải chống header spoofing. Với request nặng, cân nhắc chỉ filter `/api/**` bằng `urlPatterns` thay vì filter toàn bộ.
>
> **Test:** interceptor dễ unit test (gọi thẳng `preHandle` với `HandlerMethod` giả) và test bằng `@WebMvcTest`/`MockMvc`; filter test bằng `MockHttpServletRequest`/`MockHttpServletResponse` + `MockFilterChain`. Với filter cần wrap body thì test cả `ContentCachingRequestWrapper` vì body chỉ đọc được **một lần** ⇒ dùng wrapper để replay.

---

## 7) Follow-up / pitfall

- **`postHandle` không chạy với `@ResponseBody`** ⇒ đo thời gian/đếm metric bằng `postHandle` sẽ ra 0 với toàn bộ REST API. Dùng `afterCompletion` hoặc filter.
- **`afterCompletion` không chạy nếu `preHandle` trả `false`** ⇒ resource đã mở trong `preHandle` phải được release ngay trong chính `preHandle` khi trả `false`.
- **`preHandle` trả `false` ⇒ handler không bao giờ chạy**, phải tự trả response (401/403) — `postHandle`/`afterCompletion` không giúp được.
- **Exception trong `Filter` không được `@ControllerAdvice` xử lý** ⇒ bắt trong filter, tự serialize error.
- **Filter chạy 2 lần nếu vừa `@Component` vừa `FilterRegistrationBean`** (hoặc vừa `Filter` vừa `OncePerRequestFilter` khai báo sai) ⇒ kiểm tra `registration.getFilterName()` / log thứ tự.
- **`OncePerRequestFilter` mặc định bỏ qua async dispatch** ⇒ logic quan trọng trong async cần `shouldNotFilterAsyncDispatch()` trả `false` + `AsyncListener` để cleanup.
- **Interceptor chạy 2 lần với async** (`preHandle` ở dispatch `REQUEST` + `ASYNC`) ⇒ metric đếm sai, log trùng.
- **`MDC`/`RequestContextHolder` không tự truyền sang thread async** ⇒ mất traceId, mất `SecurityContext` (đừng dùng `InheritableThreadLocal` cho cái này).
- **`@WebMvcTest` không load filter của servlet container** ⇒ test filter phải khai báo riêng (`@Component` trong slice hoặc `MockMvcBuilders.addFilters(...)`); Spring Security filter chain cũng không tự vào.
- **Đừng trả business data từ filter/interceptor** — chỉ làm cross-cutting (auth, log, metric, CORS). Business logic để ở service layer để test và tái sử dụng được.
- **`HandlerInterceptor` không chạy cho `DispatcherType.ERROR`/forward** ⇒ lỗi 404 từ Spring Boot không đi qua interceptor của bạn.
- **Câu hỏi xoáy:** "Filter hay Interceptor nhanh hơn?" → Filter chạy sớm hơn nhưng không thu được thông tin handler; nếu chỉ cần thông tin endpoint thì interceptor nhẹ hơn vì đã có kết quả mapping sẵn.

---

## 8) 30 giây tóm tắt miệng

> "`Filter` và `Interceptor` khác nhau ở **tầng** và **phạm vi**. `Filter` thuộc tầng Servlet container, chạy trước `DispatcherServlet`, áp dụng cho mọi request kể cả static và `/actuator`, không biết handler nào sẽ xử lý — dùng cho cross-cutting: correlation id, access log, gzip, CORS, rate limit, kiểm tra token ở tầng thấp. `HandlerInterceptor` thuộc tầng Spring MVC, chạy sau khi đã map được handler nên `handler` là `HandlerMethod` — tôi đọc được annotation trên method để bypass auth theo từng endpoint thay vì hard-code path. Về dọn dẹp: `postHandle` **không chạy** với `@ResponseBody` nên đo thời gian phải dùng `afterCompletion`; nếu `preHandle` trả `false` thì `afterCompletion` cũng không chạy nên phải tự release resource tại chỗ; exception trong filter không qua được `@ControllerAdvice` nên phải bắt trong filter; và ở luồng async thì interceptor `preHandle` chạy 2 lần còn `MDC`/`RequestContextHolder` không tự nhảy sang thread async — hai chỗ đó là nguồn bug đếm sai và mất traceId phổ biến nhất."
