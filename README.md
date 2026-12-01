# Interview Diagrams

Left-to-right diagrams for system design (HLD) interview prep. Each `.png` is rendered from the `.dot` file next to it with Graphviz:

```bash
dot -Tpng -Gdpi=120 file.dot -o file.png
```

## Ticketmaster
- [Architecture](ticketmaster/architecture.png)
- [Waiting room](ticketmaster/waiting-room.png)
- [Booking flow](ticketmaster/booking-flow.png)
- [Seat lifecycle](ticketmaster/seat-lifecycle.png)

## Notification System
- [Architecture](notification-system/architecture.png)
- [Happy path](notification-system/happy-path.png)
- [Failure handling](notification-system/failure-handling.png)

## Flash Sale
- [Architecture](flash-sale/architecture.png)
- [Request funnel](flash-sale/request-funnel.png)
- [Buy flow](flash-sale/buy-flow.png)
- [Reservation lifecycle](flash-sale/reservation-lifecycle.png)
- [Text diagrams (terminal-friendly)](flash-sale/text-diagrams.md)

## ACL Expansion
- [SharePoint search architecture](acl-permissions/architecture.png)
- [Text diagram (terminal-friendly)](acl-permissions/text-diagram.md)

## Search Engine
- [Product search architecture](search-engine/architecture.png)
- [Replay-safe indexing flow](search-engine/indexing-flow.png)
- [200 ms search flow](search-engine/searching-flow.png)
- [Text diagrams (terminal-friendly)](search-engine/text-diagrams.md)
