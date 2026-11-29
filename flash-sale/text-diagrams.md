# Flash Sale — Text Diagrams

Left-to-right text versions of the PNG diagrams in this folder, for viewing in a terminal or chat.

## 1. Architecture · [PNG](architecture.png)

```
EDGE                                   FAST PATH       DURABLE PATH                            CHECKOUT
┌─────┐   ┌─────────┐   ┌──────────┐   ┌───────────┐   ┌───────┐   ┌────────┐   ┌──────────┐   ┌────────┐   ┌───────┐
│Users│──▶│CDN + WAF│──▶│ Gateway  │──▶│Reservation│──▶│ Kafka │──▶│ Order  │──▶│PostgreSQL│◀──│Checkout│──▶│Payment│
└─────┘   └─────────┘   │ SOLD-OUT │   │  Service  │   └───────┘   │ Writer │   │ (truth)  │   └────────┘   └───────┘
                        │   flag   │   └─────┬─────┘               └────────┘   └┬────────▲┘
                        └─────▲────┘         │ Lua DECR                   outbox │        │ release expired
                              │        ┌─────▼─────┐                    ┌────────▼─────┐ ┌┴──────────────┐
                              └────────┤   Redis   │                    │ Kafka events │ │ Expiry Worker │
                             sold-out  │  buckets  │                    │ email, ship  │ └───────────────┘
                            broadcast  └───────────┘                    │Redis restock │
                                                                        └──────────────┘
```

## 2. Request funnel · [PNG](request-funnel.png)

```
┌───────────┐ 1.5M/s ┌───────────┐ 500K/s ┌───────────┐ ≤50K/s ┌───────────┐  10K   ┌───────────┐  2K/s  ┌───────────┐
│  5M users │───────▶│ CDN + WAF │───────▶│  Gateway  │───────▶│ Redis Lua │───────▶│   Kafka   │───────▶│ PostgreSQL│
│ ×3 in 10s │        │ bot filter│        │  SOLD-OUT │        │ atomic −1 │        │   buffer  │        │   truth   │
└───────────┘        └─────┬─────┘        └─────┬─────┘        └─────┬─────┘        └───────────┘        └───────────┘
                           ▼                    ▼                    ▼
                        Bots →             Sold out →        Stock 0 / bought
                       403 / 429          instant reply         → Sold out
```

## 3. Buy flow · [PNG](buy-flow.png)

```
┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐
│  1. Start │─▶│  2. Click │─▶│  3. Redis │─▶│  4. Kafka │─▶│ 5. DB txn │─▶│   6. Pay  │─▶│ 7. DB txn │─▶│ 8. Events │
│ sale token│  │  Gateway  │  │ Lua check │  │  acks=all │  │  stock −1 │  │ idempotent│  │   PAID +  │  │   email,  │
│server time│  │ rate limit│  │   + DECR  │  │   → 202   │  │  RESERVED │  │  ≤ 10 min │  │   outbox  │  │  shipping │
└───────────┘  └─────┬─────┘  └─────┬─────┘  └───────────┘  └─────┬─────┘  └─────┬─────┘  └───────────┘  └───────────┘
                     ▼              ▼                             ▼              ▼
                 Sold out      Sold out /                    Redis drift     No pay →
                  (flag)           409                       → apologize    EXPIRED +1
```

## 4. Reservation lifecycle · [PNG](reservation-lifecycle.png)

```
                                              payment ok   ┌──────┐
                                           ┌──────────────▶│ PAID │
┌────────────┐  reserve −1  ┌──────────┐   │               └──────┘
│ STOCK POOL │─────────────▶│ RESERVED │───┤
│ DB + Redis │              │  10 min  │   │ timeout /     ┌─────────┐
└─────▲──────┘              └──────────┘   └──────────────▶│ EXPIRED │
      │                                       cancel       └────┬────┘
      └──────────── stock +1 (DB first, then Redis) ────────────┘
```
