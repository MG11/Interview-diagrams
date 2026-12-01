# ACL Expansion — Architecture Text Diagram

Left-to-right text version for chat and terminal use.

```text
 SHAREPOINT SOURCES                              INDEXING PIPELINE                              PARTNER SERVICES

 ┌──────────────────────┐
 │ SharePoint content DB│────┐
 │ + change log         │    │
 └──────────────────────┘    │     ┌──────────────────┐
                             ├────▶│ Change processor │────┐
 ┌──────────────────────┐    │     │ classify + route │    │
 │ Site-admin group     │────┘     └────────┬─────────┘    │
 │ add / remove member  │                   │              │
 └──────────────────────┘                   ▼              ▼
                                  ┌──────────────────┐  ┌──────────────────┐
                                  │ Eligibility +    │  │ ACL builder      │
                                  │ enablement       │  │ IDs or expanded  │
                                  └────────┬─────────┘  └────────┬─────────┘
                                           │                     │
                              ┌────────────┴────────────┐        ▼
                              ▼                         ▼   ┌──────────────┐
                    ┌──────────────────┐      ┌────────────────┐ │ Document     │
                    │ Per-tenant config│      │ Crawl state DB │ │ submit       │
                    │ budget + flag    │      │ flags + queue  │ └──────┬───────┘
                    └──────────────────┘      └────────┬───────┘        │
                                                       │                ▼
                                                       │      ┌──────────────────┐
                                                       └─────▶│ Search index     │
                              ┌──────────────────┐     ┌──────▶│ docs + ACLs      │
                              │ Group sync       │     │       └────────┬─────────┘
                              │ diff + batch     │     │                │
                              └────────┬─────────┘     │                │
                                       │               │                ▼
                                       ▼               │       ┌──────────────────┐
                              ┌──────────────────┐      │       │ Search service    │
                              │ Directory API    │      │       │ claim → ACL match │
                              │ find / create    │      │       └────────┬─────────┘
                              └────────┬─────────┘      │                │
                                       ▼                │                ▼
                              ┌──────────────────┐      │       ┌──────────────────┐
                              │ Lightweight      │──────┘       │ Authorized       │
                              │ groups + members │              │ search results   │
                              └──────────────────┘              └──────────────────┘

 BEFORE: one membership change → O(documents) permission writes
                    ───────────────── inline enablement ────────────────▶
 AFTER:  one membership change → O(1) lightweight-group update
```
