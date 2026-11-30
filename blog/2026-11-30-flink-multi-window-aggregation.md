---
slug: flink-multi-window-aggregation
title: "Apache Fluss as a Flink Co-processor: Offloading Multi-Window SUM Aggregation"
date: 2026-11-30
authors: [yangwang]
tags: [engineering, guides]
description: "Move keyed multi-window SUM accumulation out of Apache Flink into Apache Fluss's Aggregation Merge Engine—so Fluss both maintains running totals and serves queries directly, backed by signed $changelog deltas and paired checkpoint undo."
image: ./assets/flink-multi-window-aggregation/banner.png
---

When an Apache Flink job maintains multi-window `SUM` aggregations over an updating order stream, it typically splits one tightly coupled responsibility across two layers: Flink keeps a private per-window accumulator inside `GroupAggregate` operator state, and continuously upserts totals into a downstream table so other services can read them.

<!-- truncate -->

Earlier on this blog, we showed how [Apache Fluss's Aggregation Merge Engine enables real-time RoaringBitmap UV deduplication](https://fluss.apache.org/blog/roaringbitmap-uv-deduplication)—an append-only, naturally idempotent workload where Flink maps events and Fluss merges bitmaps on write. That post also noted that rollback support for business retractions (such as order cancellations) in the aggregation merge engine was under development.

Running an updating, non-idempotent multi-window `SUM` pipeline against Fluss's [Aggregation Merge Engine](https://fluss.apache.org/docs/table-design/merge-engines/aggregation/) actually involves **two distinct mechanisms operating at different layers**:

1. **Application-level signed deltas for business changes**: In Flink SQL, reading a primary-key table's native `$changelog` virtual table exposes every change image (`'insert'`, `'update_before'`, `'update_after'`, `'delete'`) via `_change_type`. Plain SQL translates repricings, cancellations, and deletes into append-only signed deltas (`+1` / `−1`), so Fluss only ever applies additive `SUM` merges.
2. **Connector-level checkpoint undo (`UndoRecovery`) for crash replay**: Because `SUM` is not idempotent, replaying uncheckpointed records after a TaskManager failure would double-count writes that already reached Fluss. Pairing the Fluss Flink connector's checkpoint undo with Flink source offset replay rolls back post-checkpoint writes before reapplying them.

Together, those two mechanisms let Fluss act as a **co-processor for Apache Flink** rather than a passive result sink: Flink keeps dimension lookup, business filters, window expansion, and delta sign calculation, while a Fluss aggregation table both maintains the keyed `SUM` totals and serves queries directly.

We verified this co-processor split end to end on **Apache Flink 1.20.3**, **Apache Fluss 1.0.0**, and the **Fluss Flink 1.20 connector 1.0.0** using a hotel demand forecasting pipeline. Rather than claiming unmeasured production savings or byte-for-byte equivalence with a dynamic `PROCTIME` pipeline, this post starts with the architecture split and immediately walks **one concrete hotel booking** from change events to directly queryable window totals—before covering the Flink SQL implementation, time-boundary semantics, real TaskManager `SIGKILL` recovery evidence, and where this design fits.

---

## The Co-processor Split: Moving Keyed SUM Into Fluss

Consider a real-time feature pipeline for **hotel demand forecasting**. Upstream systems emit an updating stream of hotel bookings keyed by `(hotel_id, order_id, stay_date)`. Unlike append-only click logs, a booking can be created, repriced, cancelled, or physically deleted. Downstream pricing and demand models need overlapping sliding-window totals of **net room-nights and net revenue**, tracked both overall and for selected distribution channels.

In the motivating business prototype, a processing-time (`PROCTIME`) `HOP` job maintained three overlapping specifications at once—12-hour windows stepping every hour (12 windows), 1-hour windows stepping every minute (60 windows), and 10-minute windows stepping every minute (10 windows)—so one eligible order fell into up to **82 overlapping windows**. Even before operator-specific costs such as processing-time timers (which grow with active keys and overlapping windows and add JVM heap pressure when kept on-heap), a standard Flink `GroupAggregate` pipeline ties compute and serving tightly together:

- **Split accumulator and serving table**: Flink maintains a private running accumulator for every `(hotel_id, stay_date, window_minutes, window_start, window_end)` key inside `GroupAggregate`, and continuously upserts those totals into an ordinary downstream table so external readers can query them.
- **Coupled compute and state lifecycles**: Every job restart, business-rule deployment, or upgrade carries that per-window accumulator state through Flink checkpointing and recovery.

To evaluate the co-processor split cleanly, our companion hotel-order example keeps the core business transformation rules—channel enrichment, stay-date and lookback filters, creation/cancellation logic, and updating changelogs—while fixing the observation timestamp (`observed_at`), narrowing the window specs to **2 minutes / 1-minute step** and **4 minutes / 1-minute step** (up to **6 windows** per input image), and keeping the 5-column window key rather than publishing a flattened wide table. A single Flink SQL Client streaming job (`EXECUTE STATEMENT SET`) reads Fluss's `orders` primary-key table via `orders$changelog`, builds a shared `contributions` view, and feeds two comparison branches from that identical input:

- **Path A (Flink Baseline)**: Flink groups `contributions` by the 5-column window key in a `GroupAggregate` operator, maintains running `SUM` accumulators in Flink operator state, and upserts the totals into an ordinary Fluss primary-key table (`baseline`).
- **Path B (Fluss Co-processor)**: Flink **drops `GroupAggregate` completely** on this branch. It multiplies each per-image metric by `row_sign` and appends signed `INSERT` rows straight into `window_totals`, a Fluss primary-key table configured with the Aggregation Merge Engine. `window_totals` both maintains the running `SUM` totals and serves queries directly.

![Co-processor split architecture comparing Flink GroupAggregate baseline with Fluss Aggregation Merge Engine pushdown](assets/flink-multi-window-aggregation/coprocessor-architecture.svg)

*Figure 1. Before and after on the same hotel-order stream (single-layer pushdown, up to 6 windows per image). Both branches share Flink's front-end—reading `orders$changelog`, enriching from static `channels`, expanding windows via `ASSIGN_WINDOWS`, and computing `contributions`. Path A holds keyed `SUM` accumulators inside Flink `GroupAggregate` and upserts `baseline`. Path B omits `GroupAggregate`, attaches `UndoRecovery`, and appends signed deltas directly into Fluss `window_totals`, which both maintains running `SUM` totals and serves queries directly.*

| Pipeline Responsibility | Path A (Flink Baseline) | Path B (Fluss Co-processor) | Architectural Difference |
|---|---|---|---|
| Channel lookup & business filters | Flink | Flink | Business interpretation stays in compute; static `channels` table lives in Fluss |
| Window assignment & expansion | Stateless Flink `ASSIGN_WINDOWS` | Stateless Flink `ASSIGN_WINDOWS` | Row-by-row `LATERAL TABLE` expansion with zero join state |
| Per-image `factor` & `_change_type` sign | Flink | Flink | Turns append-style `orders$changelog` records into `row_sign` + per-image metrics (before multiplying by `row_sign`) |
| Keyed `SUM` & accumulator state | Flink `GroupAggregate` state | **Fluss `SUM` merge columns** | Per-window accumulation and accumulator state move out of Flink into Fluss |
| Stored result & queryability | `baseline` (standard PK sink) | **`window_totals` (aggregation PK table)** | Both tables are queryable, but `window_totals` performs both accumulation and serving without a Flink `GroupAggregate` |
| Window fan-out per input image | Up to 6 windows | Up to 6 windows | Single-layer pushdown moves accumulation; it does not reduce fan-out |

Two architectural realities hold from the start:

1. **Per-window accumulator state moves to Fluss; Flink runtime state remains.** Dropping `GroupAggregate` removes per-window `SUM` accumulators from the pushdown branch, while Flink still keeps normal streaming runtime state—source checkpoint offsets, async lookup buffers, and sink `UndoRecovery` state. The architectural gain is role consolidation: running window totals live directly in a queryable Fluss table rather than being maintained separately inside Flink's aggregation operator.
2. **Single-layer pushdown preserves the same window fan-out.** Each order image still expands into up to 6 window deltas (or up to 82 in the motivating prototype). Whether to introduce a second pre-aggregation layer is a separate design decision with stricter trade-offs, examined near the end of this post.

---

## One Order Across the Boundary: From Change Event to Queryable Total

Before looking at the SQL definitions, trace **one concrete booking** across the Flink–Fluss boundary so the mechanics—and the directly queryable result—are tangible.

Follow **Order A** (`hotel_id = H1`, `stay_date = 2026-06-02`, `observed_at = 10:00:30`, `created_at = 10:00:00`, `rate_code = OTA` → `selected = 1`) through the 2-minute window `[10:00:00, 10:02:00)`. Order A shares that window with **Order B** (`observed_at = created_at = updated_at = 10:01:00`, `5000` cents, `rate_code = DIRECT` → `selected = 0`).

### How Business Changes Become Additive Signed Deltas

Order A goes through three business events: created at `10000` cents, repriced to `12000` cents, and cancelled at `updated_at = 10:01:00`. Because `orders` is a Fluss primary-key table, `orders$changelog` automatically emits five complete records for Order A. Flink maps `_change_type` to `row_sign` (`+1` for `'insert'` / `'update_after'`, `−1` for `'update_before'` / `'delete'`), evaluates Order A's static window contribution `factor` (`+1` if created in the window, `−1` if cancelled and updated in the window), and emits `row_sign × metric` as an append-only `INSERT` into `window_totals`:

| Business Event | `_change_type` | `updated_at` | `cancelled` | `amount_cents` | `factor` on `[10:00, 10:02)` | `row_sign` | Emitted Delta `(nights, revenue_cents)` | Stored `window_totals` (`A + B`) |
|---|---|---|---|---|---|---|---|---|
| Create A (with B) | `'insert'` | 10:00:30 | 0 | 10000 | +1 | +1 | `(+1, +10000)` | `2 / 15000` |
| Reprice (before) | `'update_before'` | 10:00:30 | 0 | 10000 | +1 | −1 | `(−1, −10000)` | — |
| Reprice (after) | `'update_after'` | 10:00:30 | 0 | 12000 | +1 | +1 | `(+1, +12000)` | `2 / 17000` |
| Cancel (before) | `'update_before'` | 10:00:30 | 0 | 12000 | +1 | −1 | `(−1, −12000)` | — |
| Cancel (after) | `'update_after'` | 10:01:00 | 1 | 12000 | +1 − 1 = 0 | +1 | `(0, 0)` | `1 / 5000` |

![Order A delta lifecycle and stacked window total comparison showing Order A contribution versus stored window_totals and zero-row retention](assets/flink-multi-window-aggregation/order-a-lifecycle.svg)

*Figure 2. Order A's signed delta progression in `[10:00:00, 10:02:00)` alongside the stored Fluss `window_totals` row (`A + B`), covering four selected mutation stages (Stages 1, 2, 4, and 5) of the 7-stage verification run (Stage 3 is the Checkpoint 1 recovery between Stages 2 and 4; Order C arrives later in Stage 6). Top: creation, repricing, cancellation, and Order B's physical delete all become append-only signed deltas. Bottom: separating Order A's share from the stored window total clarifies why cancelling Order A leaves Order B's `1 / 5000` intact, and why the window key reaches and retains `(0, 0)` once Order B is deleted.*

The key invariant behind this table is **keeping business cancellation strictly orthogonal to `_change_type`**:

- `factor` evaluates *only* the static contribution of one order image inside a window (`+1` for creation in the window plus `−1` for cancellation in the window).
- `row_sign` depends *only* on `_change_type` (`+1` for new/after images, `−1` for before/deleted images).

When Order A is cancelled inside `[10:00, 10:02)`, `'update_before'` (`row_sign = −1`, `factor = +1`) retracts the prior `(+1, +12000)`, while `'update_after'` (`row_sign = +1`) evaluates `factor = +1 + (−1) = 0` because both creation and cancellation fall inside the window—emitting `(0, 0)` and leaving Order B's `1 / 5000`. If instead you treated `cancelled = 1` as a standalone `(−1, −12000)` deduction on `'update_after'` *on top of* retracting `'update_before'`, the cancellation would subtract Order A twice (`−2 / −24000` total) and corrupt `[10:00, 10:02)` from `2 / 17000` down to `0 / −7000`. Conversely, for a 12,000-cent order created *before* a window and cancelled *inside* it, `'update_before'` has `factor = 0` and `'update_after'` already evaluates `factor = −1`, so multiplying by `row_sign = +1` produces the exact `(−1, −12000)` deduction—negating it again for `cancelled = 1` would turn a cancellation into a spurious `(+1, +12000)` addition.

### Observing the Directly Queryable Result in Fluss

After Order A is cancelled, the example injects two more events: a physical `DELETE` of Order B from `orders` (emitting `(−1, −5000)`), and a new `INSERT` of **Order C** at `10:02:00` (`7000` cents, `rate_code = MISSING` → `selected = 0`). Because `window_totals` is a [Fluss Primary Key Table](https://fluss.apache.org/docs/table-design/table-types/pk-table/), you can read its stored totals directly in a Flink SQL Client session configured with the Fluss catalog, the `hotel_blog` database, and batch mode. While `run.py` performs its own projection over that bounded final snapshot, the following illustrative `SELECT` projects the same bounded final rows for `H1` / `2026-06-02`:

```sql
SELECT window_minutes, window_start, window_end,
       nights, revenue_cents, channel_nights, channel_revenue_cents
FROM window_totals
WHERE hotel_id = 'H1' AND stay_date = '2026-06-02'
ORDER BY window_minutes, window_start, window_end;
```

That bounded query returns all **10** stored window keys (5 representative rows shown below):

| `window_minutes` | `window_start` | `window_end` | `nights` | `revenue_cents` | `channel_nights` | `channel_revenue_cents` |
|---|---|---|---|---|---|---|
| 2 | 2026-06-01 09:59:00 | 2026-06-01 10:01:00 | 0 | 0 | 0 | 0 |
| 2 | 2026-06-01 10:00:00 | 2026-06-01 10:02:00 | 0 | 0 | 0 | 0 |
| 2 | 2026-06-01 10:01:00 | 2026-06-01 10:03:00 | 1 | 7000 | 0 | 0 |
| 4 | 2026-06-01 09:57:00 | 2026-06-01 10:01:00 | 0 | 0 | 0 | 0 |
| 4 | 2026-06-01 10:00:00 | 2026-06-01 10:04:00 | 1 | 7000 | 0 | 0 |

Two concrete properties show up right away in this output:

1. **Net-zero rows stay retained and resumable.** Once Order B is deleted, all 8 previously touched window keys remain stored at `(0, 0, 0, 0)` instead of disappearing—4 of them (`[09:59, 10:01)`, `[10:00, 10:02)`, `[09:57, 10:01)`, and `[09:58, 10:02)`) stay at `0 / 0` through the end. When Order C arrives, its 6 windows split into two distinct groups: 4 previously zeroed keys (`L = 2`: `[10:01, 10:03)`; `L = 4`: `[09:59, 10:03)`, `[10:00, 10:04)`, `[10:01, 10:05)`) resume accumulating from zero, while 2 keys (`L = 2`: `[10:02, 10:04)`; `L = 4`: `[10:02, 10:06)`) are created as new keys—bringing the table from 8 to 10 stored keys, with all 6 of Order C's windows reading **`1 / 7000`** on overall `(nights, revenue_cents)` and **`0 / 0`** on selected-channel `(channel_nights, channel_revenue_cents)`.
2. **Overall metrics stay visible for Order C while both channel metrics return to zero.** `window_totals` carries four metric columns: two overall (`nights`, `revenue_cents`) and **two channel metrics** (`channel_nights`, `channel_revenue_cents`). In the 6 windows containing Order C, overall totals are `1 / 7000` while both channel metrics are `0 / 0` because Order C's `rate_code = MISSING` maps to `selected = 0`. Across all 10 final keys, both channel metrics are `0 / 0` (Order A was OTA and cancelled; Order B was DIRECT and deleted; Order C was unmatched). Because earlier OTA and DIRECT contributions net back to zero by the end of the run, inspecting only the final snapshot could mask intermediate sign or lookup errors—which is why we verify stage by stage below.

---

## Implementing the Co-processor in Flink SQL

With the behavior clear, the entire pipeline runs inside **Flink SQL Client**, needing just one 26-line stateless Java table function for window enumeration.

### 1. Define the Aggregation Table—and Keep the 5-Column Window Key

In `sql/setup.sql`, we create the `hotel_blog` database with four Fluss tables: `orders` (primary-key input), `channels` (static lookup: `DIRECT = 0`, `OTA = 1`), `baseline` (standard PK sink for Path A), and `window_totals` (the aggregation target for Path B):

```sql
CREATE TABLE window_totals (
  hotel_id STRING,
  stay_date STRING,
  window_minutes INT,
  window_start TIMESTAMP(3),
  window_end TIMESTAMP(3),
  nights BIGINT,
  revenue_cents BIGINT,
  channel_nights BIGINT,
  channel_revenue_cents BIGINT,
  PRIMARY KEY (hotel_id, stay_date, window_minutes, window_start, window_end) NOT ENFORCED
) WITH (
  'bucket.num' = '1',
  'table.merge-engine' = 'aggregation',
  'fields.nights.agg' = 'sum',
  'fields.revenue_cents.agg' = 'sum',
  'fields.channel_nights.agg' = 'sum',
  'fields.channel_revenue_cents.agg' = 'sum'
);
```

Every non-key column declares `'sum'` explicitly under `'table.merge-engine' = 'aggregation'`. Notice also that `window_totals` keeps the **full 5-column primary key** `(hotel_id, stay_date, window_minutes, window_start, window_end)` instead of flattening straight into a wide table keyed only by `(hotel_id, stay_date)`. If multiple overlapping windows wrote directly to the same `(hotel_id, stay_date)` row without an explicit precedence rule, whichever window arrived last would overwrite the others—even with a single-threaded serial writer, **"last to arrive" is not "latest window."** (That wide-table overwrite is a design risk avoided by this schema, not a concurrent race observed in this demo.) If downstream applications need a `(hotel_id, stay_date)` wide view, project it in a separate downstream publishing step with explicit window-selection rules.

### 2. Read `orders$changelog`, Enrich, and Expand Without Join State

In `sql/transform.sql`, we register `blog.AssignWindows` and read `orders$changelog` directly. Because `orders$changelog` emits append-style records carrying a `_change_type` column—rather than Flink retraction messages—a plain `CASE` expression maps `'insert'` and `'update_after'` to `+1`, and `'update_before'` and `'delete'` to `−1`. Here `PROCTIME() AS lookup_pt` is attached strictly to satisfy Flink's `FOR SYSTEM_TIME AS OF` syntax for the static `channels` lookup (missing keys map to `0` via `COALESCE`; a mutable dimension would need its own enriched before-image contract). It never drives window assignment or time filters:

```sql
ADD JAR '/opt/flink/assign-windows.jar';

CREATE TEMPORARY SYSTEM FUNCTION ASSIGN_WINDOWS AS 'blog.AssignWindows';

CREATE TEMPORARY VIEW images AS
SELECT *, PROCTIME() AS lookup_pt
FROM `orders$changelog`;

CREATE TEMPORARY VIEW enriched AS
SELECT i.hotel_id, i.stay_date,
  CAST(i.observed_at AS TIMESTAMP(3)) AS observed_at,
  CAST(i.created_at AS TIMESTAMP(3)) AS created_at,
  CAST(i.updated_at AS TIMESTAMP(3)) AS updated_at,
  i.cancelled, i.amount_cents,
  COALESCE(c.selected, CAST(0 AS BIGINT)) AS selected,
  CASE i._change_type
    WHEN 'insert' THEN CAST(1 AS BIGINT)
    WHEN 'update_after' THEN CAST(1 AS BIGINT)
    WHEN 'update_before' THEN CAST(-1 AS BIGINT)
    WHEN 'delete' THEN CAST(-1 AS BIGINT)
  END AS row_sign
FROM images i
LEFT JOIN channels FOR SYSTEM_TIME AS OF i.lookup_pt c
  ON i.rate_code = c.rate_code;

CREATE TEMPORARY VIEW assigned AS
SELECT e.*, w.window_minutes, w.window_start, w.window_end
FROM enriched e,
  LATERAL TABLE(ASSIGN_WINDOWS(e.observed_at)) AS w(window_minutes, window_start, window_end)
WHERE e.updated_at >= TIMESTAMPADD(MINUTE, -w.window_minutes, e.observed_at)
  AND CAST(e.stay_date AS DATE) >= CAST(e.observed_at AS DATE);
```

Why use a small stateless Java UDTF (`src/AssignWindows.java`, the only Java file in the example) instead of Flink [Windowing TVFs](https://nightlies.apache.org/flink/flink-docs-release-1.20/docs/dev/table/sql/queries/window-tvf/) or a SQL `CROSS JOIN (VALUES ...)`?

- **No watermark-closed windows**: Older windows must stay open to late repricings, cancellations, and deletes on an updating stream.
- **No accidental streaming join state**: In Flink 1.20.3 streaming SQL, cross-joining a stream against a constant `VALUES` source can be planned as a stateful regular streaming join—reintroducing join state and risking duplicate amplification if the constant source re-emits against restored join state after recovery.

```java
package blog;

@FunctionHint(output = @DataTypeHint(
        "ROW<window_minutes INT, window_start TIMESTAMP(3), window_end TIMESTAMP(3)>"))
public class AssignWindows extends TableFunction<Row> {
    private static final int[] WINDOW_LENGTHS_MINUTES = {2, 4};

    public void eval(LocalDateTime observedAt) {
        LocalDateTime minute = observedAt.truncatedTo(ChronoUnit.MINUTES);
        for (int windowMinutes : WINDOW_LENGTHS_MINUTES) {
            for (int endOffsetMinutes = 1; endOffsetMinutes <= windowMinutes; endOffsetMinutes++) {
                LocalDateTime end = minute.plusMinutes(endOffsetMinutes);
                collect(Row.of(windowMinutes, end.minusMinutes(windowMinutes), end));
            }
        }
    }
}
```

Inspecting the actual Flink physical execution plan confirms the operator layout: `CAST(stay_date AS DATE) >= CAST(observed_at AS DATE)` pushes down ahead of `LookupJoin(channels)`; `updated_at >= TIMESTAMPADD(MINUTE, -w.window_minutes, observed_at)` executes immediately after `Correlate(ASSIGN_WINDOWS)`; there is zero `Source: Values` join state; `GroupAggregate` appears **only** on the `baseline` branch; and `UndoRecovery(hotel_blog.window_totals)` wraps the `window_totals` sink.

### 3. Compute Per-Image Contributions Before Applying `row_sign`

Next, `factors` evaluates each image's business contribution (`+1`, `0`, or `−1`), and `contributions` carries `row_sign` alongside the **per-image metric expressions not yet multiplied by `row_sign`** (note that `factor` itself can be `−1`, so these expressions already carry business sign and simply haven't been multiplied by `row_sign` yet). Monetary amounts use non-null integer cents (`BIGINT`) within range; null amounts and arithmetic overflow are excluded rather than silently coerced to zero:

```sql
CREATE TEMPORARY VIEW factors AS
SELECT *,
  CAST(
    CASE WHEN created_at BETWEEN window_start AND window_end THEN 1 ELSE 0 END
    + CASE WHEN cancelled = 1 AND updated_at BETWEEN window_start AND window_end THEN -1 ELSE 0 END
    AS BIGINT
  ) AS factor
FROM assigned;

CREATE TEMPORARY VIEW contributions AS
SELECT
  hotel_id, stay_date, window_minutes, window_start, window_end, row_sign,
  factor AS nights,
  factor * amount_cents AS revenue_cents,
  selected * factor AS channel_nights,
  selected * factor * amount_cents AS channel_revenue_cents
FROM factors;
```

Finally, `sql/write.sql` submits both branches inside one `EXECUTE STATEMENT SET`, multiplying each metric expression by `row_sign` in both `INSERT` statements:

```sql
EXECUTE STATEMENT SET BEGIN

INSERT INTO window_totals
SELECT hotel_id, stay_date, window_minutes, window_start, window_end,
  row_sign * nights,
  row_sign * revenue_cents,
  row_sign * channel_nights,
  row_sign * channel_revenue_cents
FROM contributions;

INSERT INTO baseline
SELECT hotel_id, stay_date, window_minutes, window_start, window_end,
  SUM(row_sign * nights),
  SUM(row_sign * revenue_cents),
  SUM(row_sign * channel_nights),
  SUM(row_sign * channel_revenue_cents)
FROM contributions
GROUP BY hotel_id, stay_date, window_minutes, window_start, window_end;

END;
```

Compare those two `INSERT` statements side by side: Path B runs the exact same SQL logic as Path A, minus `SUM(...)` and `GROUP BY`. Every row sent to `window_totals` is an append-only `INSERT` carrying a signed delta—**no business `DELETE` operations are ever issued to the Fluss Aggregation Merge Engine**.

---

## Time Semantics: Deterministic Replay Without Shifting Boundaries

Pushing `SUM` into storage introduces two time-semantics requirements that must be explicit up front.

### Anchor Windows on Fixed `observed_at`, Not Dynamic `PROCTIME()`

In a dynamic `PROCTIME()` pipeline, wall-clock time keeps advancing across a crash and replay. A replayed record can land in different windows or fail a moving filter, breaking deterministic reconciliation between compute replay and storage-side `SUM`.

To make replay deterministic, this design persists a fixed first-observation timestamp, `observed_at` (naive UTC, with SQL Client configured to `table.local-time-zone = 'UTC'`), kept unchanged across every image of an order. Both `ASSIGN_WINDOWS` and the two time filters anchor on `observed_at`, with no watermarks, window finalization, or TTL. This is an explicit semantic contract—not byte-for-byte equivalence with a dynamic `PROCTIME` `HOP` pipeline. Adopting an event-time or persisted observation anchor is the first contract decision when moving a processing-time aggregation job to storage pushdown.

### Keep Half-Open Window Membership Distinct From Inclusive `BETWEEN`

A subtle refactor trap is "cleaning up" two intentionally different boundary rules:

- **Window membership is half-open `[window_start, window_end)`**, computed from `observed_at` via `window_end = FLOOR(observed_at TO MINUTE) + i` and `window_start = window_end − L`.
- **Business contribution is closed on both ends (`BETWEEN`)**, evaluated on `created_at` and `updated_at` so events landing on either endpoint still count.

![Time boundary contract comparing half-open window membership with inclusive BETWEEN business contribution rules](assets/flink-multi-window-aggregation/window-boundaries.svg)

*Figure 3. Half-open window membership versus inclusive `BETWEEN` business endpoints for Order A (`observed_at = 10:00:30`). Top: the 6 assigned half-open windows across `L = 2` and `L = 4`. Bottom: endpoint zoom-ins showing `created_at = 10:00:00` on the lower endpoint of `[10:00, 10:02)` and `updated_at = 10:01:00` hitting the inclusive upper `BETWEEN` endpoint of `[09:59, 10:01)` and `[09:57, 10:01)` (while remaining interior to `[10:00, 10:02)`).*

Notice how Order A's cancellation at `updated_at = 10:01:00` behaves differently across windows: it is **interior** to `[10:00, 10:02)` (moving that window from `2 / 17000` to `1 / 5000`), while it hits the **inclusive upper `BETWEEN` endpoint** of `[09:59, 10:01)` and `[09:57, 10:01)` (moving both from `1 / 12000` to `0 / 0`). Tightening `BETWEEN` to right-open would silently drop the `−1` cancellation in both windows ending at `10:01`, leaving a wrong net total of `+1` instead of `0`. Conversely, making window membership right-closed would spare fractional timestamps like `10:00:30`, but any exact-minute `observed_at` such as `10:01:00` would spill into extra windows. **Never bundle boundary changes into an architectural pushdown.**

---

## Crash Safety for Non-Idempotent SUM: Paired Checkpoint Undo

The sharpest question any streaming engineer asks about storage-side `SUM` is straightforward: **`SUM` is not idempotent—if the Flink TaskManager crashes after writing to Fluss and before the next checkpoint completes, won't replay double-count?**

Walk through that exact failure window on `[10:00:00, 10:02:00)`:

1. **Before Checkpoint 1 (Stage 1)**: Orders A and B are active. A bounded batch query on `window_totals` reads `2 / 15000`.
2. **Checkpoint 1 completes**: Flink records both the `orders$changelog` source offset and the `window_totals` sink undo recovery state.
3. **Uncheckpointed write lands in Fluss (Stage 2)**: Order A is repriced from `10000` to `12000` cents (`+2000` net). Before Checkpoint 2 runs, a bounded query on `window_totals` already reads `2 / 17000`. (Successive bounded snapshot queries confirm convergence and show that a write can be observed before the next checkpoint completes; they do not establish an instantaneous-visibility or point-lookup latency SLA.)
4. **First TaskManager `SIGKILL`**: The TaskManager container is killed hard with `SIGKILL` before Checkpoint 2.

Fluss's `SUM` merge engine does not deduplicate arbitrary events by `order_id`. Without sink compensation, rewinding the source to Checkpoint 1 and replaying `+2000` onto the `17000` already in Fluss would produce a counterfactual **`19000`**.

Instead, in our verified single-job, parallelism-1 run—where the physical plan attaches `UndoRecovery(hotel_blog.window_totals)` to the Fluss aggregation sink—recovery pairs two mechanisms anchored to **the same completed checkpoint**:

- **Connector Checkpoint Undo**: On restore, the Fluss Flink connector uses the Checkpoint 1 sink recovery state to undo writes beyond that checkpoint position—logically rolling `[10:00, 10:02)` back toward Checkpoint 1's `15000` baseline (`15000` was measured at Stage 1 before Checkpoint 1, not sampled as an intermediate mid-undo snapshot).
- **Source Offset Recovery**: The `orders$changelog` source rewinds to its exact Checkpoint 1 offset and replays Order A's `+2000` delta. Because `observed_at` is persisted per order (replaying `orders` never recomputes timestamps from the clock), the replayed delta lands in the exact same windows.

Once the recovered job settles at **Stage 3**, bounded queries on `window_totals` again read **`2 / 17000`**—not `19000`.

> **Operational red line**: Checkpoint recovery works *only* because Connector Undo and source offset replay are paired to the same checkpoint boundary, compensating exclusively for post-checkpoint writes. Launching a brand-new job without checkpoint state to re-read `orders$changelog` from the start against an already-populated `SUM` table is **not** fault recovery—it reapplies the entire stream on top of existing totals, doubling every non-zero window.

![TaskManager SIGKILL fault recovery via Connector Checkpoint Undo and source offset replay alongside the 7-stage three-way reconciliation timeline](assets/flink-multi-window-aggregation/fault-recovery-reconciliation.svg)

*Figure 4. Non-idempotent `SUM` recovery and the 7-stage three-way reconciliation timeline. Top: killing the TaskManager after an uncheckpointed `+2000` write past Checkpoint 1 contrasts the counterfactual double-count (`19000` without Undo) against paired Checkpoint Undo and source replay (`2 / 17000` observed at Stage 3, with `15000` marking the logical rollback to Stage 1's Checkpoint 1 baseline). Bottom: all seven stages across two real TaskManager `SIGKILL` restarts (Figure 2 shows Stages 1, 2, 4, and 5 as a subset).*

### Reference Evidence: Seven-Stage Three-Way Reconciliation

Comparing `window_totals` only against `baseline` would miss any bug shared by both SQL branches or `AssignWindows`. To close that blind spot, the verification harness checks both Fluss tables against a **third, independent Python snapshot oracle** that keeps only the latest live image of each order, recomputes every window from scratch at each stage (never summing deltas), and zero-fills historically touched keys to match zero-row retention.

Every stage passes only when **`window_totals` (Fluss `SUM`), `baseline` (Flink `GroupAggregate`), and the independent Python oracle agree on every stored window key and all four metrics** across all 8 native `orders$changelog` images, two completed checkpoints, and two real TaskManager `SIGKILL` recoveries:

| Stage (Verification Phase) | Event / Fault Boundary | `[10:00, 10:02)` `(nights / revenue_cents)` | Stored Keys (incl. 0s) | Three-Way Check |
|---|---|---|---|---|
| **Stage 1** (`01-created`) | Insert Order A (OTA, 10000) & Order B (DIRECT, 5000) | `2 / 15000` | 8 | PASS — baseline `SUM` & static lookup |
| **Stage 2** (`03-price-corrected-uncheckpointed`) | *After Checkpoint 1*: reprice Order A to 12000 (uncheckpointed) | `2 / 17000` | 8 | PASS — pre-CP2 write visible in bounded snapshot |
| **Stage 3** (`04-recovered`) | **TaskManager `SIGKILL` #1** → recover & replay from Checkpoint 1 | `2 / 17000` | 8 | PASS — Undo + replay exact, no double count |
| **Stage 4** (`05-cancelled`) | Cancel Order A (`updated_at = 10:01:00`: interior to `[10:00, 10:02)`, inclusive upper `BETWEEN` endpoint of `[09:59, 10:01)` & `[09:57, 10:01)`) | `1 / 5000` | 8 | PASS — cancellation isolated from `_change_type` |
| **Stage 5** (`06-deleted`) | `DELETE` Order B from `orders` | `0 / 0` | 8 | PASS — net-zero rows retained intact |
| **Stage 6** (`07-new-order`) | Insert Order C (`rate_code = MISSING`, `selected = 0`) | `0 / 0` | 10 | PASS — 6 C windows read `1 / 7000` overall, `0 / 0` channel |
| **Stage 7** (`09-recovered-committed`) | *After Checkpoint 2*: **TaskManager `SIGKILL` #2** → recover | `0 / 0` | 10 | PASS — all 10 final keys & 4 metrics exact |

---

## Where This Architecture Fits—and Its Boundaries

The co-processor split generalizes beyond hotel demand to any updating stream maintaining **additive multi-window `SUM` metrics** where running totals are a shared data asset—such as e-commerce net GMV and refund windows, real-time risk and exposure rollups over updating positions, or ad spend and invalidation windows. The decision comes down to two architectural questions: *Do you want a Fluss table to both maintain running window totals and serve queries directly instead of keeping a separate `GroupAggregate` accumulator inside Flink?* And *can your pipeline anchor windows on an event timestamp or persisted observation timestamp rather than wall-clock `PROCTIME()`?*

### Why This Guide Stays on Single-Layer Pushdown

Because single-layer pushdown preserves the original per-row fan-out (up to 6 windows here; up to 82 in the motivating prototype), teams with high fan-out often ask about adding a **two-layer pre-aggregation design**: pre-aggregate into a 1-minute Fluss `SUM` table first, diff each minute bucket's before- and after-values (for example, `10 → 12` emits `+2`), and fan only that net diff out to the upper window table.

Treat a two-layer design as a separate architecture with much stricter proof requirements, not a drop-in optimization. An earlier internal two-layer candidate did not pass end-to-end equivalence testing, so both this guide and the companion example stay strictly on the verified single-layer design. Before building a 1-minute pre-aggregation layer, your team must prove four things up front: (1) the lower table preserves enough state to reconstruct every upper-layer predicate (`BETWEEN` endpoints, cancellation flags, channel flags—four 1-minute `SUM` columns alone have not been shown to suffice here); (2) the target Fluss version provides verified atomic before/after reads, initial snapshot bootstrap, and recovery log continuity for any diff or `CASE` expression built over totals; (3) group-key migrations stay balanced across failures; and (4) keys whose count drops to zero are not evicted in a way that breaks later zero-contribution replays (a hazard our single-layer table avoids by retaining net-zero rows).

### Verified Scope vs. Pre-Production Validation

Keep a sharp boundary between what this local run proves and what must be validated in your own environment before production rollout:

- **Verified in this local run**: One streaming Flink SQL Client job (containing both `window_totals` and `baseline` branches) at parallelism `1`, running on **Flink 1.20.3**, **Fluss 1.0.0**, and the **Fluss Flink 1.20 connector 1.0.0** in local release-archive-built containers; native `orders$changelog` reading all 8 fixture images; fixed `observed_at` windows with static `channels` lookup; `GroupAggregate` confined to `baseline` and `UndoRecovery` on `window_totals`; full 5-column window keys with net-zero row retention; and 7-stage three-way bounded-snapshot reconciliation across two TaskManager `SIGKILL` recoveries (Checkpoints 1 and 2) over all 10 final keys.
- **Validate before production**: Scale-out (`parallelism > 1` with multi-bucket `UndoRecovery`, job rescaling, and concurrent multi-job writers); cluster-level failover (JobManager failover and Fluss Coordinator / TabletServer restarts); mutable lookup dimensions (requiring an enriched before-image contract) and any separate downstream `(hotel_id, stay_date)` wide-table publisher; and real-workload benchmarking across both Flink and Fluss (memory, checkpoint duration/size, recovery time, point-lookup latency, and TabletServer write/merge overhead—none of which were measured here, and our local baseline uses an ordinary-column `GroupAggregate` without window timers).

---

## Reproducing the Local Example

You can browse the exact pinned source files in the [`flink-multi-window-aggregation`](https://github.com/apache/fluss-examples/tree/297271034b3dbd054593b74d54590766bdce7467/flink-multi-window-aggregation) directory of `apache/fluss-examples`.

The companion `flink-multi-window-aggregation` SQL example packages the catalog/DDL setup, `sql/transform.sql`, `sql/write.sql`, `src/AssignWindows.java`, and the staged verification and query driver (`run.py`).

> **Reproducibility note**: The verified results in this post were executed in local release-archive-built containers pinning Flink 1.20.3 and Fluss 1.0.0. The package's Docker Compose stack targets pinned official upstream images (`apache/fluss:1.0.0`, `flink:1.20.3-scala_2.12-java11`, and `zookeeper:3.9.2`); official-image cold-start validation was not completed in our local environment and remains pending.

**Prerequisites**: Docker Engine with Docker Compose v2+ (at least 6 GiB memory allocated to Docker and ~8 GiB free disk), Python 3.11+, and `curl`. No host JDK or Maven is required—`src/AssignWindows.java` compiles during the Docker build.

From the `flink-multi-window-aggregation/` directory:

```sh
./prepare.sh
python3 run.py verify
python3 run.py query
python3 run.py cleanup
```

- `./prepare.sh` fetches and checksum-verifies the Fluss Flink 1.20 connector 1.0.0, builds the Flink image with `assign-windows.jar`, and starts the five-container local stack.
- `python3 run.py verify` creates the `hotel_blog` tables, submits the single streaming SQL Client job, feeds staged updates into `orders`, triggers both checkpoints and both TaskManager `SIGKILL` recoveries, and reconciles `window_totals`, `baseline`, and the Python oracle across all seven stages.
- `python3 run.py query` runs a bounded SQL Client query against `window_totals` and prints all stored rows as JSON.
- `python3 run.py cleanup` tears down the example's containers, network, and named volumes. **Always run `cleanup` and `./prepare.sh` before starting a fresh verification run**—never point a fresh job at previously populated `SUM` tables.

---

Turning streaming storage into a co-processor draws a cleaner architectural line for multi-window `SUM` pipelines: Flink stays focused on enrichment, business rules, and window mapping, while Fluss's Aggregation Merge Engine both maintains the running window totals and serves queries directly. Enabling storage-side `SUM` takes a few lines of table DDL; making it trustworthy across updates, cancellations, and crashes comes from disciplined boundaries—application-level signed deltas over `$changelog`, fixed observation anchors, preserved time endpoints, full 5-column window keys, and connector checkpoint undo paired with source replay. Start with that verified single-layer foundation, benchmark it under your real fan-out, and let measured evidence guide any move toward greater complexity.

### References

- [Apache Fluss — Aggregation Merge Engine](https://fluss.apache.org/docs/table-design/merge-engines/aggregation/)
- [Apache Fluss — Primary Key Table](https://fluss.apache.org/docs/table-design/table-types/pk-table/)
- [Real-Time Multi-Dimensional Unique Visitor Deduplication in Practice](https://fluss.apache.org/blog/roaringbitmap-uv-deduplication)
- [Apache Flink 1.20 — Windowing TVFs](https://nightlies.apache.org/flink/flink-docs-release-1.20/docs/dev/table/sql/queries/window-tvf/)
- [Apache Flink 1.20 — Group Aggregation](https://nightlies.apache.org/flink/flink-docs-release-1.20/docs/dev/table/sql/queries/group-agg/)
- [Apache Flink 1.20 — State Backends (Timers: Heap vs. RocksDB)](https://nightlies.apache.org/flink/flink-docs-release-1.20/docs/ops/state/state_backends/#timers-heap-vs-rocksdb)
