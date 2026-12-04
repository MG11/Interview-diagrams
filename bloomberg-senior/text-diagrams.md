# Plain-text whiteboard diagrams

Left-to-right sketches of the system-design architectures in the Bloomberg Senior Software Engineer playbook, sized for a whiteboard or shared editor. Generated; do not edit by hand.

## D01: D01 ride-hailing whiteboard sketch

```text
LOCATION LANE: lossy, in memory, 375,000 updates/s
┌────────┐ 4 s ┌────────────┐   ┌──────────┐   ┌─────────────────┐   ┌──────────────────────┐
│ Driver │────▶│ Connection │──▶│ Location │──▶│ Location stream │┄┄▶│ Geo index, surge,    │
│  app   │     │  gateway   │   │ service  │   │     (Kafka)     │   │ traces, live map     │
└────────┘     └────────────┘   └──────────┘   └─────────────────┘   └──────────────────────┘

TRIP LANE: authoritative, conditional transactions in the city's shard
┌────────┐     ┌─────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────────────┐
│ Rider, │────▶│   API   │──▶│ Trip service │──▶│   Matching   │──▶│ Trip DB: PostgreSQL  │
│ driver │     │ gateway │   │ (+ quote,    │   │ (city lease) │   │ city shards, unique  │
│  apps  │     │         │   │  ETA)        │   │              │   │ indexes, outbox rows │
└────────┘     └─────────┘   └──────────────┘   └──────────────┘   └──────────────────────┘

EVENTS AND PAYMENTS: asynchronous, at least once, consumers deduplicate
┌──────────────┐   ┌─────────────┐   ┌─────────────────┐   ┌──────────────────┐
│ Outbox relay │──▶│ Trip events │┄┄▶│ Payment service │──▶│ Payment provider │
│              │   │   (Kafka)   │   │ + DB and ledger │◀┄┄│ signed webhooks  │
└──────────────┘   └─────────────┘   └─────────────────┘   └──────────────────┘
                          ┆
                          ╰┄▶ Notifications ─▶ connection gateway ─▶ apps

Between lanes: matching reads the geo index; trip DB outbox rows feed the relay; a failed
authorization returns to the trip service as an event; reconciliation asks the provider about
UNKNOWN payments with the original key. Solid = synchronous, dotted = asynchronous.
```

## D02: Rules platform whiteboard sketch

```text
CONTROL PLANE (strongly consistent; may pause without stopping evaluation)
┌─────────┐   ┌────────────────┐   ┌─────────┐   ┌────────────────────┐  blob  ┌──────────────┐
│ Authors │──▶│ Rule service   │──▶│ Rule DB │──▶│ Snapshot publisher │───────▶│ Object store │
└─────────┘   │ validate → AST │   └─────────┘   │ lease epoch, fence │        │ archive      │
              └───────┬────────┘                 └─────────┬──────────┘        └──────┬───────┘
                      └──────── backtest ──────────────────┼──────────── reads ───────┘
                                                           ▼ rules.control
DATA PLANE (stateless except windows)               snapshot_id, activate_at, kill switch
┌───────┐   ┌───────────┐   ┌─────────────┐   ┌──────────────────┐   ┌─────────────────┐
│ Feeds │──▶│ Normalize │──▶│ rules.input │──▶│ Evaluators x12   │──▶│ Decision DB     │
└───────┘   │ ingest_ts │   └─────────────┘   │ index → AST eval │   │ matches, outbox │
            └───────────┘                     └──┬────────────┬──┘   └────────┬────────┘
             rules.stateful → stateful x3 ◀──────┘   verdicts └──▶ gate       │ relay
                                                                              ▼
        notify / ticket / webhook / HOLD ◀── dedupe key ── Executors ◀── rules.actions.*
```

## D03: Metrics and alerting whiteboard sketch

```text
WRITE PATH
┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│ Host agents  │──▶│ Gateways x12 │──▶│ Kafka samples│──▶│ Ingesters x36│──▶│ Object store │
│ pull + 2h WAL│   │ mTLS, quotas │   │ 144 parts RF3│   │ 2 zones, 26 h│   │ raw, 1m, 1h  │
└──────────────┘   └──────┬───────┘   └──────────────┘   └──────┬───────┘   └──────┬───────┘
                          │ heartbeats                          │ alert lane       │ via store gw
                          ▼                                     ▼                  ▼
                   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
ALERT + HEALTH     │ Health shards│──▶│ PostgreSQL   │◀──│ Rulers x12   │   │ Queriers x12 │
                   │ + 3 probers  │   │ state, outbox│   │ 256 shards   │   │ + store gw x6│
                   └──────────────┘   └──────┬───────┘   └──────────────┘   └──────────────┘
                                             │ outbox                              ▲
                                             ▼                                     │
                   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
DELIVER + QUERY    │ Pager, chat, │◀──│ Notifiers x3 │   │ Dashboards   │──▶│ Query FE     │
                   │ dead-man rcvr│   │ group, route │   │ and API      │   │ cache, limits│
                   └──────────────┘   └──────────────┘   └──────────────┘   └──────────────┘

Meta-monitor in the other region scrapes every box; the dead-man receiver pages if
the watchdog stops for 5 min. Compactors (not drawn) build rollups in the object store.
```

## D04: Company financials data platform whiteboard sketch

```text
WRITE PATH: PostgreSQL alone decides what is published
┌─────────┐   ┌────────┐   ┌──────────────┐   ┌──────────────────┐
│ Sources │──▶│ Ingest │──▶│ Object store │◀──│ Pipeline workers │ OCR and light pools
└─────────┘   └───┬────┘   └──────────────┘   └────────┬─────────┘
                  │ document, first job                │ claim jobs, fenced writes
                  ▼                                    ▼
┌───────────┐  ┌─────────────────────────────────────────────┐   ┌────────────────┐   ┌──────────┐
│ Publisher │─▶│ PostgreSQL authority, one write region      │◀──│ Review service │◀──│ Analysts │
└───────────┘  │ jobs, tasks, candidates, facts, revisions,  │   └────────────────┘   └──────────┘
               │ gapless publications, counter lock, outbox  │
               └──────┬──────────────────────────────┬───────┘
                      │ outbox rows                  ┆ async replication
                      ▼                              ▼
               ┌──────────────┐              ┌───────────────┐
               │ Outbox relay │              │ Read replicas │─────┐
               └──────┬───────┘              └───────────────┘     │ misses, as-of
                      ▼ sequence order                             ▼
                  ┌───────┐   ┌───────────────┐   ┌───────┐   ┌──────────┐   ┌─────────┐
                  │ Kafka │─┬▶│ Cache updater │──▶│ Redis │──▶│ Read API │──▶│ Clients │
                  └───────┘ │ └───────────────┘   └───────┘   └──────────┘   └─────────┘
                            ├▶ Search indexer ──▶ Search index ──▶ Read API (lookup, screening)
                            ╰▶ Snapshot builder ──▶ Parquet by 06:00 UTC ──▶ Clients (bulk)
READ PATH (from the outbox down): derived, rebuildable from revisions by sequence.
Ops: a reconciler compares counts and hashes by sequence; DLQ replay re-drives from the authority.
```

## D05: Ticker top-K whiteboard sketch

```text
┌───────────────┐    ┌─────────────┐    ┌──────────────────────────────────────┐
│ Post feed     │───▶│ posts.raw   │───▶│ Stream job (event time, watermark)   │
└───────────────┘    │ Kafka, 24 p │    │ parse ▶ resolve $TAG ▶ dedupe        │
                     └─────────────┘    │ ▶ 1 s combiner ▶ keyBy(instrument)   │
┌───────────────┐                       │ aggregators x8: ring[64] + 4 sums    │
│ Symbol master │──────────────────────▶│ ▶ merger x1: top K every 2 s         │
│ point-in-time │                       └─────────┬───────────────────────┬────┘
└───────────────┘                                 │                       │
                                     topk.latest  │                       │ topk.final
                                                  ▼                       ▼
┌───────────────┐                   ┌──────────────────────────────┐  ┌─────────────────────────┐
│ Dashboards    │◀───── SSE ────────│ Push nodes x4 + Top-K API x3 │  │ Snapshot writer         │
│ API clients   │────── GET ───────▶│ latest snapshot in memory    │  │ (epoch fenced, DLQ)     │
└───────────────┘                   └─────────────┬────────────────┘  └──────┬────────────┬─────┘
                                                  │                          ▼            ▼
                                                  │                  ┌────────────┐  ┌────────────┐
                                                  └── as_of history ▶│ PostgreSQL │  │ ClickHouse │
                                                                     └────────────┘  └────────────┘
```

## D06: Market data streaming whiteboard sketch

```text
                                 LIVE LANE (milliseconds)
┌────────────┐   ┌─────────────────┐   ┌───────────┐   ┌───────────────┐   ┌──────────┐
│ Venues     │──▶│ Feed handler    │──▶│ Bus       │──▶│ WS gateways   │──▶│ Clients  │
│ lines A, B │◀──│ arbitrate, gaps │   │ md.<id>   │   │ LVC, licence, │   │ web, API │
│ retransmit │   │ map, stamp      │   └───────────┘   │ 100 ms flush  │   └──────────┘
└────────────┘   │ (epoch, seq)    │         ▲         └───────────────┘         │
                 └─────────────────┘         │ delayed.15m.<id>                  │ GET bars
                          │                  │                                   ▼
                          ▼          ┌───────────────┐                    ┌─────────────┐
                 ┌─────────────────┐ │ Delay service │                    │ CDN, Redis, │
                 │ Kafka md.events │▶│ reads 15 min  │                    │ Chart API   │
                 │ 7 days, by id   │ │ behind        │                    └─────────────┘
                 └─────────────────┘ └───────────────┘                           │
                     │          │       DURABLE LANE (seconds)                   ▼
                     ▼          ▼                                       ┌─────────────────┐
             ┌────────────┐ ┌────────────┐                              │ Columnar ticks, │
             │ Tick writer│ │ Bar        │─────────────────────────────▶│ versioned bars  │
             └────────────┘ │ aggregator │                              └─────────────────┘
                    │       └────────────┘                                       ▲
                    └────────────────────────────────────────────────────────────┘
```

## D07: D07 asset price DAG whiteboard sketch

```text
LIVE LANE: one wave every 500 ms, glitch-free, commit by wave
┌───────┐  ┌────────┐  ┌────────────┐  ┌──────────────┐  ┌───────────────┐  ┌───────────────┐
│ Feeds │─▶│ Ingest │─▶│ Kafka base │─▶│ Wave routers │─▶│ input-changed │─▶│ Partitions x8 │
└───────┘  └────────┘  └────────────┘  └──────▲───────┘  └───────────────┘  └───┬───────┬───┘
                                              ┆ sealed cut                      │ done  │ rows
┌─────────┐  ┌─────────────┐         ┌────────┴─────────┐                       │       ▼
│ Editors │─▶│ DAG service │         │ Wave coordinator │◀──────────────────────┘  ┌──────────┐
└─────────┘  └──────┬──────┘         │ epoch, commit    │                          │ ScyllaDB │
                    ▼                └──┬─────┬─────────┘                          │ history  │
              ┌────────────┐            │     │ COMPLETE                           └────┬─────┘
              │ PostgreSQL │◀───────────┘     ▼                                         │ as-of
              └────────────┘           ┌─────────────┐   ┌───────┐      ┌───────────────▼──┐
                                       │ Publisher   │──▶│ Redis │─────▶│ Query API        │
                                       └─┬───────────┘   └───────┘      │ current, as-of,  │
                                         ┆                              │ history, explain │
                                         ┆                              └──────────────────┘
                                         ╰┄▶ prices.derived + corrections ┄▶ stream gateways

CORRECTION LANE: routers ┄ late or corrected updates ┄▶ backfill workers ┄▶ correction waves
CONTROL: DAG service ┄ dag.changes ┄▶ every router and partition (whole DAG in RAM, ~200 MB)
OPS: partitions and coordinator ┄ alerts ┄▶ alert service, one open alert per asset and type
Solid = synchronous, dotted = asynchronous.
```

## D08: News comments whiteboard sketch

```text
┌─────────┐   ┌──────────────────┐   ┌──────────────┐   ┌────────────────┐   ┌───────────────┐
│ Readers │──▶│ CDN: pages,      │──▶│ API gateway  │──▶│ Write, read,   │──▶│ PostgreSQL    │
│         │   │ badges, polls    │   │ auth, limits │   │ vote, moderate │   │ 4 shards by   │
└────▲────┘   └──────────────────┘   └──────────────┘   └────────────────┘   │ article       │
     │ SSE                                                                   └───────┬───────┘
┌────┴──────────┐   ┌──────────────┐   ┌─────────────────┐   ┌────────────┐   ┌──────▼───────┐
│ Live gateways │◀──│ Pub/sub      │◀──│ Live aggregator │◀──│ Kafka      │◀──│ Outbox relay │
│ 30 x 50K conn │   │ live.{a}     │   │ push/batch/poll │   │ by article │   └──────────────┘
└───────────────┘   └──────────────┘   └─────────────────┘   └─────┬──────┘
                                                                   ├──▶ cache purge (Redis, CDN)
   Counter aggregator (1 s per shard): deltas ──▶ counts, Redis    ├──▶ moderation, audit WORM
   Reconciler (nightly): votes ──▶ counts                          └──▶ warehouse
```

## D09: Photo-sharing service whiteboard sketch

```text
┌────────┐ signed PUT ┌───────────┐ media.uploaded ┌───────────────────┐   ┌────────────┐
│ Client │───────────▶│ Originals │───────────────▶│ Workers: decode,  │──▶│ Renditions │◀── CDN
└───┬────┘            └───────────┘                │ EXIF strip, sizes │   └────────────┘
    │ API                                          └─────────┬─────────┘
    ▼                                                        │ fenced READY
┌─────────┐   ┌──────────────────────┐             ┌─────────▼─────────┐  outbox  ┌───────────┐
│ Gateway │──▶│ Upload, Post, Graph  │────────────▶│ PostgreSQL shards │─────────▶│ Kafka     │
└────┬────┘   └──────────────────────┘             │ metadata + graph  │          │ events    │
     │                                             └───────────────────┘          └─────┬─────┘
     │        ┌──────────────────┐ LRANGE, recent ┌───────────────────────┐ Lua   ┌─────▼─────┐
     └───────▶│ Feed service     │───────────────▶│ Redis: feed:user 300, │◀──────│ Fan-out   │
              │ merge, hydrate   │                │ recent:author, post   │ push  │ <100K     │
              └──────────────────┘                └───────────────────────┘       └───────────┘
Images: Client ◀── CDN ◀── renditions. Authors with 100K+ followers skip fan-out; reads merge them.
```

## D10: Notification lanes whiteboard sketch

```text
PRODUCERS           KAFKA LANES                 DISPATCH POOLS          CHANNELS
┌──────────────┐    ┌──────────────────────┐    ┌──────────────────┐    ┌──────────────────┐
│ chat, OTP,   │───▶│ critical             │───▶│ critical x6      │───▶│ WebSocket, APNs, │
│ price alerts │    │ (kafka-critical)     │    │ no batching      │    │ FCM, SMS A or B  │
├──────────────┤    ├──────────────────────┤    ├──────────────────┤    ├──────────────────┤
│ news matcher │───▶│ alert, 192 parts     │───▶│ alert x24        │───▶│ APNs, FCM        │
├──────────────┤    ├──────────────────────┤    ├──────────────────┤    ├──────────────────┤
│ services     │───▶│ standard             │───▶│ standard x6      │───▶│ email, push      │
├──────────────┤    ├──────────────────────┤    ├──────────────────┤    ├──────────────────┤
│ campaigns    │───▶│ bulk (throttled)     │───▶│ bulk x10         │───▶│ push, email, SMS │
└──────────────┘    └──────────────────────┘    └────────┬─────────┘    └────────┬─────────┘
                                                         │ claim, policy         │ receipts
                                                         ▼                       ▼
                    ┌──────────────────────────────────────────────┐    ┌──────────────────┐
                    │ Redis: claims, caps, pref and token caches   │    │ delivery.events  │
                    │ PostgreSQL: prefs, templates, campaigns      │◀───│ ▶ status writer  │
                    │ Cassandra: status, inbox, devices, timers    │    │ ▶ warehouse      │
                    └──────────────────────────────────────────────┘    └──────────────────┘
```

## D11: Train reservation whiteboard sketch

```text
WRITE PATH: authoritative, exactly one writer per (train_id, run_date)
┌────────┐   ┌──────────────┐   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐   ┌────────────┐
│ Users, │   │ CDN, WAF,    │   │ API gateway │   │ Booking svc │   │ Run actor   │   │ Inventory  │
│ agents │──▶│ waiting room │──▶│ admit token │──▶│ holds, PNR  │──▶│ 1 per run   │──▶│ PG x16     │
│        │   │ bot defence  │   │ rate limits │   │ idempotency │   │ seat masks  │   │ CAS, EXCL  │
│        │   │              │   │             │   │             │   │ etcd lease  │   │            │
└────────┘   └──────────────┘   └──────┬──────┘   └──────┬──────┘   └─────────────┘   └──────┬─────┘
                                       │                 ▲                                   │
                                       │ search          │ pay, paid                  outbox │
                                       ▼                 ▼                                   ▼
READ PATH    ┌──────────────┐   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐   ┌────────────┐
advisory,    │ Availability │◀──│ Search svc  │   │ Payment svc │   │ Kafka       │◀──│ Outbox     │
seconds      │ replicas     │   │ Redis cache │   │ payments DB │   │ events      │   │ relay      │
stale        └──────┬───────┘   └─────────────┘   └──────┬──────┘   └──────┬──────┘   └────────────┘
                    ▲                                    ▲ order, webhook  │
                    └─ inventory events, ordered by seq ─┼─────────────────┤
                                                         ▼                 ▼
                                                  ┌─────────────┐   ┌─────────────┐
                                                  │ Payment     │   │ Notify svc  │
                                                  │ provider    │   │ SMS, push   │
                                                  └─────────────┘   └─────────────┘

Truth = run actor + conditional UPDATE + EXCLUDE constraint. Search and replicas are advisory.
```

## D12: Collaborative editor whiteboard sketch

```text
┌───────────────┐    ┌──────────┐    ┌──────────────┐    ┌──────────────────────┐    ┌────────────┐
│ Editor app    │───▶│ L7 LB    │───▶│ WS gateways  │◀──▶│ Doc owner, 1 per doc │───▶│ etcd       │
│ local echo,   │    │ DNS, TLS │    │ 60 x 50K     │    │ transform, seq,      │    │ leases,    │
│ offline queue │    │          │    │ connections  │    │ presence in memory   │    │ ring       │
└───────────────┘    └────┬─────┘    └──────────────┘    └────┬─────────────┬───┘    └────────────┘
                          │                     fenced append │             │ changes
                          ▼                                   ▼             ▼
                   ┌────────────────┐        ┌──────────────────────┐   ┌──────────────────┐
                   │ REST API       │        │ PostgreSQL shards    │   │ Viewer relays    │
                   │ share, history │───────▶│ docs, ops, ACL,      │   │ 250 ms frames    │
                   │ comments       │        │ comments, outbox     │   │ to viewers       │
                   └────────────────┘        └────┬─────────────┬───┘   └──────────────────┘
                                     outbox relay │             │ seal, snapshot
                                                  ▼             ▼
                              ┌────────────────────┐        ┌────────────────────┐
                              │ Kafka doc-events   │        │ Object storage     │
                              │ search, notify,    │        │ snapshots, sealed  │
                              │ audit, user index  │        │ segments, images   │
                              └────────────────────┘        └────────────────────┘
```

## D13: Museum CCTV whiteboard sketch

```text
┌──────────┐ RTSP ┌─────────────────┐ sealed 60 s ┌─────────────┐ PUT+SHA-256 ┌───────────────┐
│ Cameras  │─────▶│ Edge recorders  │────────────▶│ Uploader    │────────────▶│ Raw bucket    │
│ 1,000    │      │ 4+1, RAID-6,    │             │ live lane + │             │ 31-day expiry │
└──────────┘      │ 7-11 day ring   │             │ backfill    │             └───────┬───────┘
                  └──┬───────────┬──┘             └──────┬──────┘                     │ signed
                     │ 720p live │ recent 7 days         │ batch register             │ ranged GETs
                ┌────▼─────┐ ┌───▼──────┐     ┌──────────▼──────────┐       ┌─────────▼───────┐
                │ Live GW  │ │ Edge API │     │ Segment registry    │       │ Playback svc    │
                │ WebRTC   │ │ playback │     │ PostgreSQL index    │◀──────│ dynamic HLS     │
                └──┬────┬──┘ └──────────┘     │ (camera, start_ts)  │       └─────────────────┘
                   │    │                     └─────────────────────┘
   Control room ◀──┘    └── mTLS tunnel ──▶ SFU relay (cloud) ──▶ remote viewers
Holds copy raw segments into a WORM evidence bucket and verify SHA-256; exports add a signed
manifest. Every view is authorized and audited first. Index time = chrony-synced recorder clock.
```

## D14: Kanban board whiteboard sketch

```text
┌──────────┐    ┌─────────────┐    ┌───────────────┐  one tx   ┌──────────────────┐
│ Clients  │───▶│ LB + API GW │───▶│ Board service │──────────▶│ PostgreSQL x16   │
│ web, bot │    │ auth, quota │    │ moves, edits  │           │ ticket + activity│
└──────────┘    └─────────────┘    └───────┬───────┘           └────────┬─────────┘
     ▲                                     │ snapshots                  │ WAL via CDC
     │ wss: events with seq                ▼                            ▼
┌────┴────────┐                   ┌─────────────────┐          ┌──────────────────┐
│ WS gateways │◀─── subscribe ────│ Redis pub/sub   │◀─router──│ Kafka            │
│ 18 nodes    │                   │ + snapshots     │          │ project-events   │
└─────────────┘                   └─────────────────┘          └────────┬─────────┘
                                                                        ▼
                                  ┌─────────────────┐          ┌──────────────────┐
                                  │ OpenSearch      │◀─────────│ Search indexer   │
                                  └─────────────────┘          └──────────────────┘
```

## D15: Recipe sharing whiteboard sketch

```text
┌─────────┐  ┌──────────┐  ┌─────────┐  ┌──────────────────┐  ┌──────────────────────┐
│ Clients │─▶│ CDN, WAF │─▶│ Gateway │─▶│ Recipe · Rating  │─▶│ PostgreSQL           │
└────┬────┘  └────▲─────┘  └─────────┘  │ Search · Media   │  │ primary + standby    │
     │ pre-signed │ renditions          └──┬───────────┬───┘  │ rows + outbox        │
     │ PUT        │                        │           │      └──────────┬───────────┘
     ▼            │                        ▼           ▼                 │ CDC
┌──────────────┐  │                    ┌───────┐ ┌────────────┐          ▼
│ Object store ├──┘                    │ Redis │ │ OpenSearch │ ┌────────────────────┐
└──────▲───────┘                       └───▲───┘ └─────▲──────┘ │ Kafka              │
       │                                   │           │        │ recipe, rating,    │
       │                                   │           │        │ media events       │
       │                                   │           │        └─────────────┬──────┘
       │            ┌──────────────────────┴───────────┴────────────────┐     │
       └────────────┤ Workers: image processing · search indexer ·      │◀────┘
                    │ rating aggregator (→ PostgreSQL) · purger (→ CDN) │
                    └───────────────────────────────────────────────────┘
```

## D16: URL shortener whiteboard sketch

```text
CREATE PATH (all writes go to Region A)
┌─────────┐  ┌─────────┐  ┌──────────────┐  ┌──────────────────┐  ┌───────┐  ┌─────────────┐
│ Creator │─▶│ Gateway │─▶│ Link service │─▶│ PostgreSQL (A)   │─▶│ Relay │─▶│ link.events │
└─────────┘  └─────────┘  └──┬────────┬──┘  │ link+idem+outbox │  └───────┘  └──────┬──────┘
                             ▼        ▼     └────────┬─────────┘                    │
                   ┌───────────┐ ┌─────────┐         │ WAL                          │ new state
                   │ Allocator │ │ Scanner │         ▼                              ▼
                   └───────────┘ └─────────┘  ┌───────────────┐             ┌───────────────┐
                                              │ Replicas B, C │             │ Redis L2 and  │
                                              └───────┬───────┘             │ node overlays │
REDIRECT PATH (every region)                          │ miss                └───────┬───────┘
┌─────────┐  ┌────────┐  ┌────────────────────────┐   │                             │ hit
│ Browser │─▶│ GeoDNS │─▶│ Redirect service       │◀──┴─────────────────────────────┘
└─────────┘  └────────┘  │ L1, L2, replica, 302   │
                         └───────────┬────────────┘
CLICKS (async)                       │ click event; never blocks the redirect
                         ┌───────────▼────────────┐  ┌──────────────┐  ┌────────────┐
                         │ clicks.raw (Kafka)     │─▶│ Aggregator   │─▶│ ClickHouse │─▶ Stats API
                         └────────────────────────┘  │ dedupe, bots │  └────────────┘
                                                     └──────────────┘
```
