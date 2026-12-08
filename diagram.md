flowchart LR
    subgraph ORACLE["BOUNDARY 1: ORACLE CLOUD (External / Coordination Required)"]
        direction TB
        OPERA["OPERA Cloud PMS<br/>(Reservations, Profiles, Rooms, Folios)"]
        OHIP_GW["OHIP API Gateway & Portal<br/>(OAuth 2.0, Rate Limits, App Scopes)"]
        OHIP_EV["OHIP Event Hub / Streaming<br/>(Business Events, WebSockets / Polling)"]
        OPERA <--> OHIP_GW
        OPERA --> OHIP_EV
    end

    subgraph YOUR_SCOPE["BOUNDARY 2: YOUR INTEGRATION MIDDLEWARE (Primary Role & Ownership)"]
        direction TB
        AUTH["Auth & Header Manager<br/>(OAuth Token Cache, x-app-key, x-hotelid)"]
        INGEST["Event & Webhook Consumer<br/>(Idempotency, Deduplication, Ordering)"]
        QUEUE["Message Broker & DLQ<br/>(Async Queues, Rate-Limit Throttling, Retries)"]
        SYNC["Transformation & Sync Engine<br/>(JSON Mapping, Code Lookups, Loop Prevention)"]
        STATE["Sync State DB & Observability<br/>(Checkpoints, Payload Hashes, Logs, Alerts)"]

        INGEST --> QUEUE
        QUEUE --> SYNC
        SYNC <--> STATE
        SYNC <--> AUTH
    end

    subgraph EXT_SAAS["BOUNDARY 3: EXTERNAL SAAS PLATFORMS (External / Coordination Required)"]
        direction TB
        SAAS_API["External SaaS REST APIs<br/>(CRM, RMS, Channel Manager, Housekeeping)"]
        SAAS_WH["External SaaS Webhooks<br/>(Outbound Change Notifications)"]
    end

    %% Cross-Boundary Interactions
    OHIP_EV == "1. Stream / Fetch Events<br/>(wss:// or /businessEvents)" ==> INGEST
    AUTH == "2. Outbound REST Calls<br/>(Backoff on 429 / 5xx)" ==> OHIP_GW
    OHIP_GW == "3. REST Responses" ==> AUTH

    SYNC == "4. Push Mapped Updates" ==> SAAS_API
    SAAS_WH == "5. Inbound SaaS Webhooks" ==> INGEST
    SAAS_API == "6. Ack / Error Responses" ==> SYNC

    %% Grayscale Styling
    style ORACLE fill:#f4f4f4,stroke:#333333,stroke-width:1.5px
    style YOUR_SCOPE fill:#e0e0e0,stroke:#000000,stroke-width:3px
    style EXT_SAAS fill:#f4f4f4,stroke:#333333,stroke-width:1.5px