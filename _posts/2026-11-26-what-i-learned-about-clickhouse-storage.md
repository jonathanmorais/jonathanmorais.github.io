---
layout: post
title: What I Learned About How ClickHouse Stores Data on Disk
subtitle: Parts, Wide vs Compact formats, LowCardinality, and compression codecs — observed hands-on in a local Docker lab.
description: Hands-on notes from studying ClickHouse's storage layer in a self-hosted observability lab.
---

I built a local Docker lab to study ClickHouse from the inside out. In this post I write up what I found about the **storage layer**: parts, Wide and Compact formats, LowCardinality, and compression codecs — all observed in practice, with real numbers from my cluster.

## The lab: the architecture behind the experiments

Before talking about storage, let me show where I'm running everything. The lab is a single `docker-compose.yml` with up to 14 containers: replicated ClickHouse (3 nodes), ClickHouse Keeper (3 Raft quorum nodes), an OpenTelemetry pipeline in two roles (agent → gateway → ClickHouse), Grafana for exploring the data, and MinIO as a local S3 substitute for studying tiered storage.

```
telemetrygen ──OTLP──▶ otel-agent ──OTLP──▶ otel-gateway ──INSERT──▶ ClickHouse (replica 1)
                        enriches,            large batches,            ▲
                        2s batches           ONLY writer          Grafana queries
                                                                      │
                                                              clickhouse-2, clickhouse-3
                                                              (replicated tables only)
                                                                      │
                                                              keeper-1, keeper-2, keeper-3
                                                              (Raft quorum, metadata only)
                                                                      │
                                                              MinIO (cold tier, S3 API)
```

Telemetry reaches ClickHouse through one path only: the gateway. Only `repl.*` tables (ReplicatedMergeTree) exist on all three replicas; `lab.*` and `otel.*` live only on replica 1. The keepers store metadata, not data. Old partitions sink to MinIO via TTL.

---

## Parts: the fundamental unit of MergeTree

When you run an `INSERT` in ClickHouse, it doesn't append rows to an existing file. It creates a **new part** — a directory on disk with its own files. In my lab, the table `lab.events` produced 14 parts in Wide format, which is exactly the number of per-column files.

Each INSERT creates a new part and marks it for **background merging**. The previous part is left unmarked. This is the heart of MergeTree: write fast first, optimize later.

You can watch it happening in real time:

```sql
SELECT name, rows, bytes_on_disk, part_type
FROM system.parts
WHERE database = 'lab' AND table = 'events' AND active
ORDER BY rows DESC
```

---

## Two formats on disk: Compact and Wide

This was one of the first surprises. ClickHouse uses **two** physical storage formats for parts, and switches between them based on size:

**Compact** — a single `data.bin` file for all columns together. Prioritizes **writes**: fewer files, less I/O overhead on disk. This is what's born on INSERT.

**Wide** — each column gets its own `<column>.bin` file. Prioritizes **reads**: a query can select one column and physically skip everything else.

The flow is: INSERT → Compact part (fast write) → background merge → Wide part (fast read). Two distinct problems solved by two distinct formats. To force Wide and be able to measure per-column sizes, I used `min_bytes_for_wide_part = 0`.

> **The insight:** on the way in, MergeTree optimizes for writes (Compact). In the background, it optimizes for reads (Wide). You never have to choose — it does it on its own.

---

## LowCardinality: the dictionary trick

Columns typed as `LowCardinality(String)` don't store the full text on every row. Instead, they store **numeric identifiers** pointing to a dictionary (for example, `1 = brazil`, `2 = USA`).

On disk, this produces an extra `.dict.bin` file containing the dictionary, alongside the normal `.bin` with the IDs. A plain `String` column, by contrast, stores the full text on every single row.

The result in practice? The `service` column (LowCardinality, first in the ORDER BY) compressed **165×** in my lab — from 979 KiB down to 6 KiB. It's absurdly efficient for categories that repeat a lot, like log levels, service names, or country codes.

| Column | Type | Raw | Compressed | Ratio |
|---|---|---|---|---|
| `service` | LowCardinality(String) | 979 KiB | 6 KiB | **165×** |
| `message` | String | 24.5 MiB | 6 MiB | 4× |
| `level` | LowCardinality(String) | 979 KiB | 396 KiB | 2.5× |
| `latency_ms` | UInt32 | 3.8 MiB | 2.5 MiB | 1.5× |
| `ts` | DateTime | 3.8 MiB | 2.8 MiB | 1.4× |

Order matters: `service` is the first column of the `ORDER BY`, so equal values sit physically next to each other. That's what makes compression explode. `ts` compresses poorly because, within each service, the synthetic timestamps are random.

---

## Codecs: choosing compression per column

**Key concept:** codecs are algorithms applied directly to columns *before* they're written to the `.bin` file. It's not the same as block compression — it's a prior transformation that prepares the data to compress better.

I tested several codecs on the `lab.metricas_codecs` table, creating copies of each column with different codecs: `LZ4`, `ZSTD(1)`, `ZSTD(9)`, `Delta`, `DoubleDelta`, `Gorilla`, `T64`, `FPC`, and combinations like `CODEC(Delta, ZSTD(1))`.

### Results

For most columns — `ts` (timestamp), `cnt` (incrementing counter), and `serie` (ID) — **ZSTD** won. But for `gauge` (floating-point values with noise), the combination **Delta + ZSTD** did better.

It makes sense: Delta transforms absolute values into differences between neighbors. For a gauge with noise, the differences are smaller and more uniform than the raw values, and ZSTD can compress that more uniform sequence more efficiently.

| Column | Nature | Best codec | Why |
|---|---|---|---|
| `ts` | Regular timestamps | ZSTD | Intervals already regular; DoubleDelta doesn't improve much over plain ZSTD |
| `cnt` | Incrementing counter | ZSTD | Predictable increments; Delta+ZSTD close but ZSTD alone is already excellent |
| `gauge` | Float with noise | **Delta + ZSTD** | Delta reduces the amplitude of variations; ZSTD compresses the residual |
| `serie` | Numeric ID | ZSTD | Low cardinality, contiguous thanks to ORDER BY |

---

## The formula that stuck

- **Size on disk = ORDER BY + CODEC.** The ORDER BY defines how data is physically organized. The codec defines how each column is compressed. Together they determine the final size.
- **LowCardinality** for any column with repetitive categories (level, service, country, status).
- **ZSTD** as the safe default for most columns.
- **Delta + ZSTD** for numeric values with noise (gauges, sensor readings).
- **DoubleDelta** for perfectly regular timestamps (metric series with a fixed interval).
- The first column of the **ORDER BY** compresses the most — put the one with the fewest distinct values there.

---

## What's next

This was just the first layer. The lab continues with sparse indexes and granules (how ClickHouse finds row 1,234,567 without scanning everything), query execution, the write and merge pipeline, and distribution with sharding. Each layer has its own exercises and real measurements.

The repository is open and runs entirely in Docker on your computer: no cloud resources, no paid accounts. If you want to reproduce it, the `docker-compose.yml` brings everything up with one command.

---

*Written from notes taken during hands-on study in the [ClickHouse Lab](https://github.com/jonathanmorais) — a study project inspired by Proscia's talk on self-hosted observability.*
