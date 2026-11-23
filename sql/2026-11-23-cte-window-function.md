# CTE và Window Function trong SQL

- **Date:** 2026-11-23
- **Topic:** sql
- **Level target:** Middle+ / Senior

## 1) Câu hỏi phỏng vấn

CTE (`WITH`) và window function (`OVER`) khác nhau thế nào? Cho ví dụ query lấy doanh thu theo từng tháng và doanh thu lũy kế (running total). Vì sao window function không làm giảm số dòng trong kết quả?

## 2) Giải thích như trẻ lên 3

- CTE giống **bảng tạm có tên**: bạn tính một tập kết quả trước, đặt cho nó cái tên, rồi query chính dùng lại tên đó.
- Window function giống **nhìn ngang qua một cửa sổ**: mỗi dòng vẫn giữ nguyên, nhưng được gắn thêm thông tin tính từ nhóm dòng khác (cộng dồn, xếp hạng, so sánh với dòng trước).

## 3) Giải thích đơn giản cho dev

**CTE** (`WITH tên AS (...)`) định nghĩa một query con có tên, dùng được nhiều lần trong query chính. Có 2 loại:

- **Không có `RECURSIVE`**: bảng tạm có tên, giúp tách query dài thành từng bước dễ đọc.
- **Có `RECURSIVE`**: CTE tự tham chiếu chính nó, dùng để duyệt cây (category cha–con, org chart, dependency graph).

**Window function** có dạng `func(...) OVER (PARTITION BY ... ORDER BY ...)`:

- `PARTITION BY` chia dữ liệu thành các nhóm độc lập (giống `GROUP BY` nhưng không gộp dòng).
- `ORDER BY` trong `OVER` quyết định thứ tự tính trong nhóm (dùng cho running total, `LAG`/`LEAD`).
- `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` là frame hiện tại; mặc định với `ORDER BY` là `RANGE ... UNBOUNDED PRECEDING` (cần cẩn thận vì `RANGE` gộp các dòng có giá trị `ORDER BY` bằng nhau).

Điểm mấu chốt: window function **không làm giảm số dòng**. Mỗi dòng kết quả vẫn là một dòng của input, chỉ được gắn thêm cột tính toán. Đó là lý do `GROUP BY` không thể làm được `running total` cũng như `LAG/LEAD`.

## 4) Ví dụ code đơn giản

```sql
-- Dữ liệu: orders(id, customer_id, amount, created_at)

-- CTE: tổng doanh thu theo tháng
WITH monthly AS (
    SELECT
        DATE_TRUNC('month', created_at) AS month,
        customer_id,
        SUM(amount) AS revenue
    FROM orders
    WHERE created_at >= '2026-01-01'
    GROUP BY 1, 2
)
SELECT
    month,
    customer_id,
    revenue,
    SUM(revenue) OVER (
        PARTITION BY customer_id
        ORDER BY month
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_total
FROM monthly
ORDER BY customer_id, month;
```

```sql
-- Recursive CTE: cây danh mục (giới hạn độ sâu 3)
WITH RECURSIVE cat AS (
    SELECT id, parent_id, name, 0 AS depth
    FROM categories
    WHERE parent_id IS NULL
    UNION ALL
    SELECT c.id, c.parent_id, c.name, cat.depth + 1
    FROM categories c
    JOIN cat ON c.parent_id = cat.id
    WHERE cat.depth < 3
)
SELECT * FROM cat ORDER BY id;
```

```sql
-- LAG: so sánh doanh thu với tháng trước
SELECT
    month,
    revenue,
    revenue - LAG(revenue) OVER (PARTITION BY customer_id ORDER BY month) AS delta
FROM monthly;
```

## 5) Trả lời Middle+

- CTE là bảng tạm có tên để tách query, tăng khả năng đọc; recursive CTE dùng cho cây phân cấp.
- Window function giữ nguyên số dòng, thêm giá trị tính theo "cửa sổ" (`PARTITION BY` + `ORDER BY`).
- Ứng dụng thực tế: báo cáo doanh thu lũy kế, xếp hạng top-N theo nhóm, so sánh giá trị với dòng trước (`LAG`/`LEAD`), tính % đóng góp.
- Với dữ liệu lớn, cân nhắc index phù hợp cho cột `PARTITION BY`/`ORDER BY` và cột lọc `WHERE` để DB không phải sort toàn bảng.

## 6) Trả lời Senior

Ở production, mình băm nhẹ mấy vấn đề:

1. **Vận hành**: CTE không tự tối ưu hoá thành bảng vật lý ở mọi DB. PostgreSQL 12+ mặc định **inline** CTE không có `RECURSIVE` (chèn vào query như subquery); chỉ `MATERIALIZED` mới tạo bảng tạm thật. Nếu CTE được dùng nhiều lần và tốn kém, cân nhắc `MATERIALIZED` hoặc viết CTE chỉ dùng 1 lần. MySQL 8 có optimizer tương tự.
2. **Hiệu năng**: window function thường kéo theo sort toàn bộ partition (`ORDER BY` trong `OVER` là sort bắt buộc). Nếu partition lớn và không cần sort toàn cục, dùng `PARTITION BY` + index phù hợp, hoặc giảm số dòng đưa vào window bằng `WHERE`/`QUALIFY` trước khi tính. Với bảng rất lớn, cân nhắc pre-aggregate theo bucket (ngày/tháng) rồi mới window.
3. **Tính đúng đắn**: `RANGE` vs `ROWS` — `RANGE` gộp các dòng có giá trị `ORDER BY` bằng nhau vào cùng frame (nghĩa là peer rows cùng nhận cùng giá trị), `ROWS` là theo vị trí vật lý. Với running total, `ROWS ... UNBOUNDED PRECEDING` là lựa chọn an toàn và deterministic.
4. **Khác biệt về khả năng lọc**: `WHERE` lọc trước khi window function tính, `QUALIFY` (Snowflake/Oracle/BigQuery) lọc sau. Với `HAVING` trên aggregate thì lọc sau aggregate.
5. **Quan sát**: monitor `EXPLAIN (ANALYZE, BUFFERS)` để thấy `WindowAgg` + `Sort`, `shared read`, `temp file`; đặt alert khi query này tăng latency p95 vì thường là do dữ liệu phình to chứ không phải do code đổi.
6. **Tính lũy kế diễn biến (SCD/CDC)**: nếu số dòng rất lớn, cân nhắc tính running total bằng mô hình delta (cộng dồn bằng `UPDATE`/`MERGE` theo batch) thay vì window trên dữ liệu thô.

## 7) Follow-up / pitfall

- **F1.** Có dùng được CTE trong `WHERE` không?
  → Không, `WITH` phải đứng trước `SELECT`. Muốn lọc theo kết quả CTE thì bọc thêm một lớp `SELECT` từ CTE rồi lọc ở lớp ngoài.
- **F2.** CTE có làm chậm query không?
  → Bản thân CTE không tự làm chậm; nó có thể giúp nếu tách bước và tránh lặp logic. Vấn đề là khi engine materialize và dữ liệu lớn.
- **F3.** `PARTITION BY` khác `GROUP BY` thế nào?
  → `GROUP BY` gộp dòng thành 1 dòng mỗi nhóm; `PARTITION BY` giữ nguyên mọi dòng, chỉ chia phạm vi tính. Đây là lý do window function thay thế được "self-join để tính running total" (bản gốc tốn O(n²)).
- **F4.** Recursive CTE có giới hạn gì?
  → Có, phụ thuộc DB (PostgreSQL không có `CONNECT BY`; dùng `depth` để cắt nhánh sâu). Cần chống vòng lặp (chu trình) bằng cột `path` hoặc `visited` set.
- **F5.** Window function có dùng được trong `WHERE` không?
  → Không, phải dùng subquery/CTE bao ngoài (hoặc `QUALIFY` nếu DB hỗ trợ).
- **F6.** Recursive CTE so với `WITH RECURSIVE` của MySQL khác gì?
  → MySQL cần `cte_max_recursion_depth` (mặc định 1000) — truy vấn cây sâu hơn sẽ lỗi; PostgreSQL không giới hạn sâu (nhưng vẫn cần tránh vòng lặp).

## 8) 30 giây tóm tắt miệng

"CTE là bảng tạm có tên, dùng để tách bước và xử lý cây với `WITH RECURSIVE`. Window function thì giữ nguyên số dòng, chỉ gắn thêm giá trị tính trong một 'cửa sổ' xác định bởi `PARTITION BY` và `ORDER BY` — dùng cho running total, ranking, `LAG/LEAD`. Phân biệt `ROWS` với `RANGE` để running total ổn định. Trong production cần chú ý engine có materialize CTE hay không, `WindowAgg` kéo theo sort, và luôn `EXPLAIN ANALYZE` trước khi ship."
