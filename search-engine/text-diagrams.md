# Search Engine — Text Diagrams

Left-to-right text versions of the rendered PNG diagrams.

## 1. Architecture

[PNG](architecture.png)

```text
  AUTHORITY           INGEST / INDEXING             DERIVED INDEXES          CONTROL / REBUILD
┌───────────┐       ┌──────────┐
│ Catalog   │──commit→│ Outbox / │──publish→┌───────┐→┌─────────────┐
│ source of │       │ CDC      │          │ Kafka │ │ Normalizer  │
│ truth     │       └──────────┘          └───┬───┘ └──────┬──────┘
└───────────┘                                   │             ├──text────────┐
                                                │             └──embedding──┐│
                                                │                           ┌─▼▼────────┐
                                                │                           │ Version   │
                                                └──replay──────────────────→│ writer    │
                                                                            └─┬────┬────┘
                                                                              │    │
                                                                              ▼    ▼
                                                                       ┌───────────┐ ┌──────────┐
                                                                       │ Lexical   │ │ Vector   │
                                                                       │ postings  │ │ ANN      │
                                                                       └─────┬─────┘ └────┬─────┘
                                                                             │            │
                                                                             └────┬───────┘
                                                                                  ▼
                                                                        ┌──────────────────┐
                                                                        │ Registry / alias │
                                                                        │ new gen verified │
                                                                        └────────┬─────────┘
                                                                                 │
                                                                                 ▼
┌──────────────┐   ┌─────────┐   ┌────────────┐   ┌────────────┐   ┌────────────────┐
│ API gateway  │──→│ Cache   │──→│ Lexical    │──→│ Fusion /   │──→│ Search response│
│ auth, policy │   │ coalesce│   │ mandatory  │   │ ranker     │   │ mode + cursor  │
└──────┬───────┘   └─────────┘   └────────────┘   └────────────┘   └────────┬───────┘
       └────────────────────────── optional vector branch ───────────────────┘

                         DLQ / quarantine ◀── Kafka poison records
                         Telemetry / lag / stale / p99 / cost

Invariant: eligibility never widens | stale overwrite never wins | tombstone is durable
```

## 2. Replay-safe indexing

[PNG](indexing-flow.png)

```text
┌──────────────┐  commit  ┌────────────┐  publish  ┌────────┐  consume  ┌───────────┐
│ Catalog      │────────→ │ Outbox/CDC │─────────→ │ Kafka  │─────────→ │ Normalize │
│ source state │          │ commit     │           │ replay │           │ + validate│
└──────────────┘          └────────────┘           └────────┘           └─────┬─────┘
                                                                              │
                                                                              ▼
                                                                   ┌───────────────────┐
                                                                   │ Compare version   │
                                                                   │ variant + version │
                                                                   └───┬───────────┬───┘
                                                                       │ older     │ newer
                                                                       ▼           ▼
                                                             ┌───────────┐ ┌──────────────┐
                                                             │ NO-OP     │ │ Sink write   │
                                                             │ stale     │ │ atomic guard │
                                                             └─────┬─────┘ └──────┬───────┘
                                                                   └──────┬──────┘
                                                                          ▼
                                                                ┌──────────────────┐
                                                                │ Commit Kafka     │
                                                                │ after sink ACK   │
                                                                └──────────────────┘

Delete / restriction → retain tombstone with newer source_version
Invalid record → DLQ → repair → replay
```

## 3. 200 ms search request

[PNG](searching-flow.png)

```text
┌──────┐  GET  ┌──────────┐  20 ms  ┌───────────┐  20 ms  ┌─────────┐
│ User │──────→│ Gateway  │────────→│ Generation│────────→│ Cache   │
└──────┘       │ auth/policy│       │ alias/cursor│       │ coalesce│
               └──────────┘       └───────────┘       └────┬────┘
                                                            ├──────────────┐
                                                            ▼              ▼
                                                     ┌──────────┐   ┌──────────┐
                                                     │ Lexical  │   │ Vector   │
                                                     │ mandatory│   │ optional │
                                                     │ ≤100 ms  │   │ ≤100 ms  │
                                                     └────┬─────┘   └────┬─────┘
                                                          └──────┬───────┘
                                                                 ▼
                                                         ┌───────────────┐
                                                         │ Fusion/rank 40ms│
                                                         │ facets/cursor │
                                                         └───────┬───────┘
                                                                 ▼
                                                         ┌───────────────┐
                                                         │ 200 ms result │
                                                         │ mode + cursor │
                                                         └───────────────┘

Vector timeout → lexical-only mode (explicit, never fake hybrid)
Lexical down   → 503 (never return empty as successful search)
```
