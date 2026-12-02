# D Protocol SQL Optimization

Benchmarks from `d_protocol_sql_optimization.ipynb`, measuring how composite B-Tree indexes affect real PostgreSQL query plans on the Quickmart sales dataset.

## The D Protocol Loop

Each benchmark in the notebook follows the same three steps:

1. **Before:** Run `EXPLAIN (ANALYZE, BUFFERS)` on the unindexed query to capture a baseline (plan nodes, buffer hits/reads, planning time, and execution time).
2. **Index:** Create composite B-Tree index(es) on the join and filter columns (with `INCLUDE` columns where applicable), then run `ANALYZE` on the target table(s) to refresh planner statistics.
3. **After:** Re-run `EXPLAIN (ANALYZE, BUFFERS)` to capture the new plan, then compute the absolute delta (ms) and percentage speedup.

## Benchmark Summary

| Concept | Workload Description | Before (ms) | After (ms) | Delta (ms) | Speedup (%) |
|:-------:|----------------------|------------:|-----------:|-----------:|------------:|
| **A** | Join + Date Filter + Roll-up (`public.sales` ⋈ `public.branches`, `s.date >= '2026-01-01'`) | 13.744 | 0.098 | -13.646 | **+99.29%** |
| **B** | Branch + Payment + Date Filter (`branch_id`, `payment_method`, `date` with join & sort) | 0.065 | 0.197 | +0.132 | -203.08% |
| **C** | Sales-Stream Join + Date Filter (`public.sales` ⋈ `public.sales_stream` on `transaction_id`, `s.date >= '2026-01-01'`) | 5.478 | 156.435 | +150.957 | -2755.70% |

---

## Concept A: Branch Join + Date Filter + Daily Roll-Up

**Workload:** Join `public.sales` (`s`) to `public.branches` (`b`) on `branch_id`, filter rows with `s.date >= DATE '2026-01-01'` and non-null `branch_id`, aggregate transaction count and `net_sales_kshs`, and order by `s.date DESC, s.branch_id ASC`.

**Index created:**

```sql
CREATE INDEX idx_sales_branch_date_incl_net
    ON public.sales (branch_id, date) INCLUDE (net_sales_kshs);

ANALYZE public.sales;
```

**Measured performance:** Before **13.744 ms** → After **0.098 ms** (-13.646 ms, **+99.29% speedup**).

Execution buffers at the top `GroupAggregate` / `Sort` nodes moved from `shared hit=10 read=1` before to `shared hit=5` after.

---

## Concept B: Multi-Column Filter + Payment Method Aggregation

**Workload:** Join `public.sales` (`s`) and `public.branches` (`b`) on `branch_id`, filter on `branch_id`, `payment_method`, and `date`, aggregate transaction count, quantity, and `net_sales_kshs`, and order the results.

**Index created:**

```sql
CREATE INDEX idx_sales_branch_payment_date
    ON public.sales (branch_id, payment_method, date) INCLUDE (quantity, net_sales_kshs);

ANALYZE public.sales;
```

**Measured performance:** Before **0.065 ms** → After **0.197 ms** (+0.132 ms, -203.08%). Both runs remained sub-millisecond.

---

## Concept C: Sales vs. Stream Transaction Reconciliation Join

**Workload:** Join `public.sales` (`s`) and `public.sales_stream` (`st`) on `transaction_id`, filter for `s.date >= DATE '2026-01-01'` and a net-sales discrepancy above 0.01, and sort by `s.date DESC, s.transaction_id ASC`.

**Indexes created:**

```sql
CREATE INDEX idx_sales_tx_date_net
    ON public.sales (transaction_id, date) INCLUDE (branch_id, net_sales_kshs);

CREATE INDEX idx_sales_stream_tx_date_net
    ON public.sales_stream (transaction_id, date) INCLUDE (net_sales_kshs);

ANALYZE public.sales;
ANALYZE public.sales_stream;
```

**Measured performance:** Before **5.478 ms** → After **156.435 ms** (+150.957 ms, -2755.70%).

The plan shifted into a `Nested Loop` with an `Index Only Scan` (`Heap Fetches: 0`) and an `Incremental Sort` (`Presorted Key: s.date`).

---

## Analytical Takeaways from `EXPLAIN (ANALYZE, BUFFERS)`

Running real benchmarks, rather than assuming every index speeds up every query, highlights several PostgreSQL optimizer behaviors visible in the cell outputs:

- **Sub-millisecond and small-dataset variance:** When baseline execution times are already tiny (0.065 ms in Concept B, 5.478 ms in Concept C), minor differences in join strategy (such as the shift from a Hash Join to a Nested Loop in Concept C), filter evaluation order, or cold/warm buffer state can make an indexed run take more milliseconds than an unindexed one.
- **Join condition type casting (`::text`):** In Concepts A and B, the Hash Join condition shows `((b.branch_id)::text ...`. Implicit type casts between join columns can constrain index usage or force explicit conversions during join evaluation.
- **Index-Only Scans and Sort nodes:** In Concept C, the post-index plan achieved an Index Only Scan (`Heap Fetches: 0`) on the stream side, paired with an Incremental Sort (`Presorted Key: s.date`). This shows the index structure was reachable by the planner, even though total elapsed time on that specific run was 156.435 ms.
- **Empirical verification is mandatory:** Always compare `EXPLAIN (ANALYZE, BUFFERS)` before and after adding indexes, and keep only indexes that demonstrably improve real workloads without bloating write overhead or planner search space."# glowing-enigma_SQL" 
