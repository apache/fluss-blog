---
slug: columnar-streaming-log
title: "Inside Apache Fluss: The Columnar Streaming Log"
date: 2026-12-28
authors: [giannis]
tags: [engineering]
image: ./assets/columnar_streaming_log/banner-1200x510.webp
description: "How Fluss stores a distributed log by column with Apache Arrow: the layout of a record batch, the write and read paths, and the trade-offs."
---

![Banner](assets/columnar_streaming_log/banner.png)

> **What if the distributed log itself were a table?**

Tables are a common abstraction across operational databases, analytical databases, data warehouses, and lakehouses. Stream processing engines have also adopted the relational model, allowing developers to express continuous computations using SQL.

Yet we often publish changes from database tables to topics, only to reconstruct those tables again downstream.

As more teams require access to the same datasets, each working with different tools and processing engines, data platform teams often end up building and maintaining **multiple ingestion pipelines for the same underlying data**.

**Consider a core operational table containing several terabytes of data.** Multiple streaming applications consume it and independently reconstruct and maintain the table to perform their own processing, like joins. The same table may also be replicated into analytical databases, warehouses and lakehouses to serve other teams.

Each additional copy consumes storage and compute resources, introduces another source of ingestion lag and may need to be rebuilt during recovery or backfills.

<!-- truncate -->

When I first came across [Apache Fluss](https://fluss.apache.org/), I was intrigued by the idea of building a **streaming data warehouse around shared tables**. What caught my attention was how Fluss approached the distributed log itself.

![Every consumer of a topic keeps its own copy of the dataset, while a shared Fluss table is read directly and Lakestream maintains a historical copy in the lakehouse](assets/columnar_streaming_log/fig1.png)

Fluss exposes the distributed log as an **append-only table** and uses [Apache Arrow](https://arrow.apache.org/) to organize records by column within each batch, while preserving append order and offset-based consumption within each bucket.

In this article, I’ll explore how Fluss implements its columnar streaming log, from the physical layout of a record batch to the write and read paths and their engineering trade-offs.

## The Distributed Log as a Table

Systems like Apache Kafka store records in an ordered sequence within each partition. Applications can consume new records, replay historical data, or resume from a committed offset. A stream processing engine can interpret these records as a table using a schema and serialization format, while the broker handles record values as bytes.

**Apache Fluss brings the table abstraction into the storage layer.** The storage engine understands the columns and data types of each table while retaining the offset-based consumption model of a distributed log.

Fluss supports two types of tables:

- **Log tables:** maintain an append-only sequence of records within each bucket.
- **Primary key tables:** maintain the latest row for each key alongside a changelog, allowing applications to retrieve current records without reconstructing the table from its history.

Both table types are built on a distributed log. Consider the following append-only table of API calls.

```sql
CREATE TABLE api_calls (
    call_id BIGINT,
    payload STRING,
    latency_ms BIGINT
) WITH (
    'bucket.num' = '4',
    'table.log.format' = 'arrow'
);
```

Without a primary key, `api_calls` is an append-only log table distributed across four buckets. **Arrow** is the default log format and is specified explicitly here for clarity.

A streaming application can consume API calls as they arrive, while an analytical engine calculates latency distributions.

During an incident, an engineer can query the same table to investigate slow requests without writing a dedicated consumer or setting up another ingestion pipeline.

```sql
SELECT call_id, latency_ms
FROM api_calls
WHERE latency_ms > 250;
```

![The same four calls as serialized bytes in a Kafka topic, as columns in a Fluss log table, and as an Arrow record batch with each column kept together](assets/columnar_streaming_log/fig2.png)

The query requires only `call_id` and `latency_ms`. With a conventional topic-based source, the entire record crosses the network, **including the potentially much larger `payload`**.

For local reads, the Fluss TabletServer can **return only the requested column buffers** and, when suitable statistics are available, **skip entire batches** that cannot satisfy the predicate.

> **How can a distributed log store records by column while continuously serving new records to consumers?**

## The Physical Organization of the Log

### Buckets, Segments and Record Batches

Fluss distributes a table across **buckets**, each with its own ordered, replicated log. A bucket plays a similar role to a Kafka partition. In a partitioned Fluss table, each partition has its own set of buckets.

TabletServers host bucket replicas and organize their logs into segments. New records are appended to the **active segment**.

A log segment can remain open for thousands of writes. Waiting for it to close before organizing records into columns would prevent consumers from reading new records as they arrive.

Fluss instead organizes records into smaller units called **record batches**. Consumers can read committed batches while the TabletServer continues appending to the same segment.

**The log is ordered by offset across batches and organized by column within each batch.**

![Bucket 1 with two closed segments and an active segment holding batches 992, 996 and 1,000](assets/columnar_streaming_log/fig3.png)

### Inside a Fluss Record Batch

Apache Arrow represents each column as a vector backed by one or more contiguous buffers. Grouping values of the same type enables sequential access and often improves compression.

Fluss uses Arrow’s interprocess communication (IPC) format to encode these buffers. The **IPC metadata** describes their locations and lengths, while the **Fluss batch header** identifies the schema and range of log offsets.

![A batch from top to bottom: Fluss header, statistics, IPC metadata, and the call_id, payload and latency_ms buffers with their byte offsets and lengths](assets/columnar_streaming_log/fig4.png)

*Simplified: the byte positions count values only. Real batches also contain validity and offset buffers.*

Fluss stores optional column statistics between the header and the Arrow data. The TabletServer can check these statistics against pushed-down predicates before reading the column buffers.

The schema ID in the header tells readers which schema a batch was written with. After a nullable column is added, readers return nulls for batches that carry the earlier schema ID and stored values for batches that carry the new one. **Batches with the old and new schema can be interleaved in the log**, because a writer opened before the change can keep appending with the old schema. Existing batches and their offsets remain unchanged.

### Semi-Structured Data and VARIANT Shredding

API requests often carry device metadata whose structure varies across devices and evolves over time. Consider the following JSON record:

```json
{
  "call_id": 83,
  "payload": "...",
  "latency_ms": 95,
  "device": {
    "type": "mobile",
    "os": "ios",
    "version": 18,
    "manufacturer": "Apple"
  }
}
```

To calculate average API latency by operating system, we need only `latency_ms` and `device.os`.

If we store device as a JSON string, each consumer must fetch the entire object and parse it to extract a single field. **Column pruning cannot skip individual fields within a JSON string.**

Fluss supports the **VARIANT** data type for semi-structured data. Giving `device` its own VARIANT column lets its fields evolve without changing the table schema.

```sql
ALTER TABLE api_calls ADD device VARIANT;
```

The ingestion pipeline parses the JSON once. Fluss stores the result in binary form, so readers avoid parsing JSON text on every read. The operating system values are still embedded in separate device objects.

**VARIANT shredding** ([FIP-36](https://cwiki.apache.org/confluence/display/FLUSS/FIP-36%3A+Support+Variant+Type+and+Shredding)) groups values of the same field across records into typed Arrow columns. Automatic shredding is disabled by default. When enabled, the writer samples earlier batches to select frequent top-level fields with consistent types.

![Device data for four calls as JSON strings, as binary VARIANT values, and as shredded VARIANT columns with fallback and residual fields](assets/columnar_streaming_log/fig5.png)

For local reads of shredded batches, the scanner can request `device.os` directly, allowing the TabletServer to omit unrelated typed buffers.

**The physical layout can evolve independently of the table schema.** A field such as manufacturer may acquire its own typed column in subsequent batches without rewriting earlier data. The trade-off is additional processing during ingestion and when reconstructing complete objects.

## The Write Path: From Records to Committed Batches

Fluss assembles record batches on the client. The writer assigns each incoming record to a bucket and appends its fields to the corresponding Arrow vectors. **Each writer maintains a separate batch for every bucket it writes to.**

Engines that already work with Arrow can submit batches through a compatible client, although records may still need to be redistributed across buckets.

A writer sends a batch when it fills up, the batching timeout expires, or a flush is triggered. The default timeout is **100 milliseconds**.

Consider a different table receiving 100,000 records per second through ten writers across 100 buckets. With traffic evenly distributed, each bucket receives 100 records in 100 ms, but each writer collects only ten of them.

A **bucket shuffle** routes records for each bucket to a single writer, allowing it to collect all 100 records in that interval if the batch size permits. Larger batches reduce metadata overhead and generally improve compression, at the cost of redistributing records between tasks.

The Flink connector enables shuffling by default for log tables with a bucket key. For tables without one, such as `api_calls`, a **sticky bucket assigner** can route consecutive records to the same bucket while a batch fills.

Once a batch is ready, three steps make it available to consumers.

![The write path: batches fill per bucket on the client, are compressed by column, appended by the bucket leader, and become readable below the high watermark](assets/columnar_streaming_log/fig6.png)

**Serialization and compression.** The client serializes the batch using Arrow IPC and compresses each buffer independently, using ZSTD by default. This lets the server send one column without decompressing the others. The writer can also collect statistics for selected columns.

**Appending to the log.** The client sends the batch to the TabletServer hosting the bucket leader. The leader assigns offsets and appends the batch to the active segment.

**Replication and commit.** As replication progresses, the bucket’s **high watermark** advances. Consumers can read committed records below that offset.

## The Read Path: From Offsets to Column Buffers

### Resuming at Offset 1,001

A consumer resuming at offset 1,001 in bucket 1 must locate the corresponding record, even if the segment has closed or the table schema has evolved.

A **committed offset** identifies the next record to read. With server-side offset management ([FIP-53](https://cwiki.apache.org/confluence/spaces/FLUSS/pages/449282458/FIP-53+Log+Scanner+Offset+Consumer+Offsets+Management)), Fluss persists this position for each consumer group and bucket in an internal primary key table. Applications remain responsible for bucket assignment.

The reader and TabletServer use three pieces of metadata:

- **Offset index.** The sparse index locates a position in the segment from which the TabletServer scans forward.
- **Fluss batch header.** The base offset and last offset delta identify the batch’s offset range. The schema ID identifies the writer’s schema.
- **Arrow IPC metadata.** The reader uses the location and length of each buffer to find the requested columns.

The requested record belongs to a batch spanning offsets `1,000` through `1,003`. The client receives the batch, skips its first record, and resumes at `call_id = 82`.

![Finding offset 1,001: the offset index gives a file position, the server scans forward to batch 1,000, and the Arrow metadata locates the second entry of each column](assets/columnar_streaming_log/fig7.png)

A row-based API reconstructs records from the requested columns. A **native Arrow scanner** exposes the vectors directly, allowing engines to evaluate expressions without reconstructing individual rows.

### Column Pruning and Zero-Copy Transfer

Consider two consumers resuming at offset 1,001. A streaming application requires complete records, while an analytical query needs only `call_id` and `latency_ms`.

With an average payload of 2 KiB per record, the four records contain **8,256 bytes of uncompressed values**. The two requested columns account for just **64 bytes**. These figures exclude metadata, padding, and other buffers.

**A log offset identifies a record within a bucket. A byte offset identifies the location of a buffer within an Arrow batch.**

In this simplified layout, excluding `payload` from the response shifts the `latency_ms` buffer from byte **8,224** to byte **32**. The original Arrow IPC metadata would point to the wrong location.

The TabletServer constructs the projected response in three steps.

1. **Rebuilds the Arrow IPC metadata** with the updated buffer positions and lengths.
2. **Updates the Fluss batch header** and removes the original batch statistics.
3. **Reuses the selected column buffers** without decoding, decompressing or re-encoding their contents.

![Projecting out the payload reuses the call_id and latency_ms bytes and rebuilds the metadata, shrinking 8,256 bytes of values to 64](assets/columnar_streaming_log/fig8.png)

*Simplified: values only, as in the batch layout above.*

**Column pruning determines how much data needs to be transferred. Zero-copy transfer determines how efficiently that data can be sent.**

For local reads over an unencrypted connection, Fluss can use **zero-copy transfer** to send selected file regions directly to the network while constructing the response metadata separately in memory. With TLS enabled, the server reads those regions into memory buffers for encryption.

### Predicate Pushdown and Batch Skipping

Even a query that requests only two columns may receive thousands of batches with no matching records.

Fluss can collect **minimum and maximum values for selected columns** during ingestion. The following table property enables statistics for `latency_ms` in newly written batches.

```sql
ALTER TABLE api_calls SET (
    'table.statistics.columns' = 'latency_ms'
);
```

When the engine pushes down the earlier query’s `latency_ms > 250` predicate, the TabletServer checks each batch’s statistics before reading the column buffers.

![The TabletServer checks four batches against latency_ms > 250, sends batches 992 and 1,000, and skips 996 and 1,004](assets/columnar_streaming_log/fig9.png)

In bucket 1, statistics collection begins at offset 996. The server returns the batch at 992 because it has no statistics. Of the remaining batches, only the one at 1,000 has a maximum latency above 250 ms. The engine checks individual records in both returned batches.

**Readers choose columns at query time. Batch skipping depends on statistics collected at write time.**

> **So, how does a consumer advance past records it never receives?**

Suppose the last returned record has offset 1,003 and the TabletServer skips ten batches covering offsets 1,004 through 1,043.

To avoid repeating those checks, the server returns **1,044 as the exclusive end offset of the examined range**, allowing the client to resume there.

![After ten skipped batches, the client resumes at offset 1,044 instead of checking the same batches again from 1,004](assets/columnar_streaming_log/fig10.png)

**A note on remote reads.** For log segments in remote storage, the client downloads the segment data and processes it locally. Projection doesn't reduce how much is downloaded, although it can still avoid decompressing and decoding unused buffers. TabletServer-side batch skipping does not apply.

## Shared Storage, Independent Compute

The same Fluss log table can serve both continuous streaming applications and bounded analytical queries.

- **Continuous consumption.** Readers follow each bucket's high watermark and process new records as they become available.
- **Bounded consumption.** Readers can capture each bucket’s current high watermark as the exclusive end offset of the scan.

Records appended after a bucket’s end offset is captured fall outside the scan, regardless of their event timestamps. These offsets **don’t guarantee a transactionally consistent snapshot across buckets**.

Consider a dashboard displaying the number of slow API calls during the last hour. Refreshing it every five seconds through repeated scans would revisit **59 minutes and 55 seconds** of overlapping data. A streaming application can instead maintain a rolling count by adding new matches and expiring older ones.

Both approaches operate on the same records but have different computational and state management requirements.

Streaming applications may still need to maintain and recover join state or windows. Where current records are required, shared primary key tables can reduce the need to reconstruct source tables independently.

Through [Lakestream](https://fluss.apache.org/docs/next/streaming-lakehouse/overview/), supported engines can also combine historical data in open table formats with recent Fluss records using Union Read.

## Storage Engine Trade-offs

- **Batch size and freshness.** Larger batches amortize metadata overhead and generally improve compression. Increasing the batching timeout can delay delivery, particularly when individual writers receive few records per bucket.
- **Append order and batch skipping.** For a range predicate such as `latency_ms > 250`, ten matching records concentrated in a single batch may allow the server to skip nine out of ten batches using min/max statistics. One match in each batch forces it to return all ten.
- **Batch size and batch skipping.** Larger batches compress better, but they are harder to skip. Suppose 1% of calls are slower than 250 ms, spread at random. The server can skip about 90% of batches with 10 records, about 37% with 100, and almost none with 1,000.
- **Columnar and row-oriented access.** Consumers reading complete records may incur additional CPU overhead reconstructing rows. For predominantly full-row access patterns, the row-oriented **COMPACTED** format may be a better fit.
- **Resource contention.** Independently scaled processing engines still share TabletServer resources. Large scans and replays can compete with live consumers and producers for disk bandwidth, network capacity and CPU. Monitor consumer lag per bucket alongside TabletServer utilization and write latency.

## Closing Thoughts

A producer can write a batch of records long before anyone knows how those records will eventually be queried.

By combining schema-aware storage with Apache Arrow, Fluss preserves append order and offset-based consumption while allowing processing engines to retrieve selected columns, push down predicates and skip entire batches when suitable statistics are available.

Schema evolution and VARIANT shredding extend these capabilities to datasets whose structure changes over time.

**The same distributed log can serve continuous streaming applications and analytical queries with fundamentally different access patterns.**

In many data platforms, a new request for access to an existing dataset results in another ingestion pipeline, another copy of the data, and another system responsible for keeping it up to date.

This opens up the possibility of designing data platforms around **shared, continuously updated tables** that different teams and processing engines can independently consume and query.

> **What if making data available to another team were simply a matter of granting access to a table rather than building another ingestion pipeline?**
