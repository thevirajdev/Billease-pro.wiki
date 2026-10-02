# ⚡ Architecture & Sync Engine

```mermaid
flowchart TD
    subgraph App["Billease Pro Desktop Client"]
        UI["WinForms UI (.NET 8)"]
        Worker["Background Sync Worker"]
        DB[("Local SQLite DB WAL Mode")]
        
        UI -->|"Fast Local Queries"| DB
        Worker <-->|"Reads/Updates Timestamps"| DB
    end
    Cloud[("Cloud PostgreSQL Supabase")]
    Worker <===>|"HTTPS Delta Sync (sinceUtc)"| Cloud
```

### 1. Offline-First Core
* All operations (creating invoices, checking stock, adding customers) execute against the local SQLite database.
* Even if the internet is disconnected, store billing continues with **zero latency**.

### 2. High-Efficiency Delta Sync
* **Egress Optimization:** Rather than transferring entire database tables on every sync cycle, Billease Pro uses strict timestamp filtering (`UpdatedAt >= sinceUtc - 5min`).
* **DDL Schema Caching:** Database migration scripts run once on process launch instead of repeating every sync cycle.
* **Child Record Handling:** Related line items (`invoice_items`, `purchase_items`) are queried via parent relationship joins, saving up to 99.8% bandwidth (<5 MB/day).
* **Smart UI Updates:** When background sync completes, only the currently active tab grid refreshes, preserving the user's selected row and focus without UI freeze.