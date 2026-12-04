# Contract Testing (Pact) — Test hợp đồng API giữa các service

- **Date:** 2026-12-04
- **Topic:** testing
- **Level target:** Middle+ / Senior

## 1) Câu hỏi phỏng vấn

Trong microservice, làm sao đảm bảo service B không phá vỡ khi service A đổi API mà không ai biết? Contract Testing khác gì với integration test? Khi nào dùng Pact?

## 2) Giải thích như trẻ lên 3

Hai đứa bán hàng cầm tay nhau trước khi ký hợp đồng: một đứa nói "em gửi 3 món, giá 200k", đứa kia ghi lại vào giấy. Sau đó mỗi đứa tập luyện theo đúng giấy đó. Nếu một đứa tự ý đổi "3 món" thành "5 món", đứa kia phát hiện ngay khi đối chiếu giấy — không cần chờ tới lúc họp cả hai cùng chạy thật.

## 3) Giải thích đơn giản cho dev

- **Integration test** chạy service A và service B cùng lúc → nặng, chậm, cần môi trường thật, và lỗi "hỏng" có thể do mạng/DB chứ không phải do code.
- **Contract test** chỉ kiểm tra **giao diện (interface)**: format request/response, tên field, kiểu dữ liệu, HTTP status, header bắt buộc.
- Với **Pact**: consumer (service A) viết test và sinh ra file **pact** (JSON) mô tả đúng những gì A mong đợi từ B. File này publish lên Pact Broker. Provider (service B) chạy test xác minh API thật của B có khớp với pact đó không.
- Kết quả: đổi API phía server mà không cập nhật consumer → **pact verification fail ở CI của provider**, trước khi lên production.

## 4) Ví dụ code đơn giản

```java
// Consumer side (service A) - định nghĩa mong muốn về API của service B
@ExtendWith(PactConsumerTestExt.class)
class OrderClientPactTest {

    @Pact(consumer = "order-service", provider = "inventory-service")
    public V4Pact checkStock(PactDslWithProvider builder) {
        return builder.given("inventory with SKU-1 in stock")
                .uponReceiving("a request for stock of SKU-1")
                .path("/api/stock/SKU-1")
                .method("GET")
                .willRespondWith()
                .status(200)
                .body(newJsonBody(body -> body.integerType("quantity", 10).booleanType("available", true)).build())
                .toPact(V4Pact.class);
    }

    @Test
    @PactTestFor(pactMethod = "checkStock")
    void stockIsAvailable(MockServer mockServer) {
        StockResponse res = new InventoryClient(mockServer.url()).getStock("SKU-1");
        assertTrue(res.available());
        assertEquals(10, res.quantity());
    }
}
```

```java
// Provider side (service B) - xác minh API thật khớp pact
@ExtendWith(PactVerificationTestExt.class)
class InventoryControllerPactTest {
    @Test
    @PactTestFor(providerName = "inventory-service")
    void verifyPact(PactDslWithProvider builder, MockServer mockServer) {
        builder.given("inventory with SKU-1 in stock")
               .uponReceiving("a request for stock of SKU-1")
               .path("/api/stock/SKU-1")
               .method("GET")
               .willRespondWith()
               .status(200)
               .body(newJsonBody(b -> b.integerType("quantity", 10).booleanType("available", true)).build())
               .verify(() -> new InventoryController(mockServer).getStock("SKU-1"));
    }
}
```

## 5) Trả lời Middle+

- **Vấn đề:** Contract test giải quyết "test pyramid bị lệch" — unit test nhanh nhưng không bắt được lỗi hợp đồng API giữa các service.
- **Cách làm:** Consumer viết pact → publish Pact Broker → Provider verify pact trong CI.
- **Khi nào dùng:** khi có nhiều service nội bộ gọi nhau, deploy độc lập, hoặc API là hợp đồng với team khác/bên ngoài.
- **Kết hợp:** vẫn giữ unit test + E2E smoke test; contract test thay thế phần lớn integration test chậm.

## 6) Trả lời Senior

- **Trade-off:** Pact Broker là hạ tầng vận hành thêm (deploy, retention, version policy). Pact file cũ (stale pact) có thể gây cảnh báo giả — cần `pactVerification` với `pending` flag và chính sách xoá pact cũ.
- **Provider state:** mỗi pact cần state setup (ví dụ "inventory with SKU-1 in stock"). State phải được cô lập giữa các test, nếu không sẽ flaky.
- **Failure mode:** breaking change ở provider bị chặn bởi CI — nhưng nếu team cố tình deploy bằng cách bỏ qua pact verification thì cơ chế này vô nghĩa; cần enforce branch protection.
- **Observability:** pact verification report nên publish artifact lên CI để truy vết "thay đổi breaking nào bị chặn lúc nào".
- **Không nên dùng:** service đơn lẻ, internal không có contract, hoặc API chưa ổn định (sẽ tốn công sửa pact liên tục).

## 7) Follow-up / pitfall

- "Pact có thay thế được E2E test không?" -> Không. Pact kiểm tra hợp đồng giữa các cặp service; E2E vẫn cần cho luồng xuyên nhiều service và hệ thống bên ngoài.
- "Consumer-driven hay provider-driven?" -> Consumer-driven phổ biến hơn vì consumer mới là bên biết mình thực sự dùng field nào; provider-driven (schema/OpenAPI) hợp khi API đã public và ổn định.
- **Pitfall:** đổi response thêm field mới — Pact mặc định **strict** về method/path/status nhưng **không** cấm field mới trong body (trừ khi dùng `matching` nghiêm ngặt), nên đừng lạm dụng; ngược lại xoá field là breaking change chắc chắn bị fail.
- **Pitfall:** chạy verify pact trên branch feature mà consumer chưa merge → nhiều pact trùng lặp, cần dedupe theo provider version.

## 8) 30 giây tóm tắt miệng

Contract testing kiểm tra hợp đồng API giữa các service thay vì chạy chúng cùng lúc. Với Pact, consumer mô tả bằng test cái mình cần, sinh ra file pact và publish lên Pact Broker; provider chạy verify pact trong CI để chặn breaking change trước khi lên production. Nó giúp pipeline nhanh hơn integration test nhiều, nhưng cần Pact Broker, provider state cẩn thận và vẫn phải giữ E2E smoke test.
