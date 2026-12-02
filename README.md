# snowflake_project

   [ Local Messy CSV Batches ]
                │
                ▼ (Internal Named Stage + FILE FORMAT)
   ┌────────────────────────────────────────────────────────┐
   │ 1. BRONZE LAYER (Transient Schema, 0 Fail-safe)       │
   │    • BRONZE_ORDERS (VARCHAR landing + MAX_DATA_EXT=14) │
   │    • BRONZE_ORDERS_DLQ (Quarantined bad records)       │
   └────────────────────────────┬───────────────────────────┘
                                │
                    [ Standard CDC Stream ]
                                │
                                ▼ (Gated by SYSTEM$STREAM_HAS_DATA)
   ┌────────────────────────────────────────────────────────┐
   │ 2. 3-NODE TASK DAG (Scheduled via Cron Asia/Kolkata)   │
   │    • Node 1 (Root): MERGE Stream into Silver Fact      │
   │    • Node 2 (Child): Aggregate metrics into Gold Mart  │
   │    • Node 3 (Child): DLQ Audit & Slack alert trigger   │
   └────────────────────────────┬───────────────────────────┘
                                │
                                ▼
   ┌────────────────────────────────────────────────────────┐
   │ 3. PERFORMANCE & DISASTER RECOVERY DRILLS              │
   │    • Scale to 2.5M rows: CLUSTER BY (status, date)     │
   │    • SYSTEM vs BERNOULLI sampling pruning benchmark   │
   │    • Accidental UPDATE incident: Recover with          │
   │      CLONE ... BEFORE(STATEMENT) + SWAP TABLE          │
   └────────────────────────────┬───────────────────────────┘
                                │
                                ▼
   ┌────────────────────────────────────────────────────────┐
   │ 4. GOVERNANCE & SECURE DATA SHARING                    │
   │    • Cross-DB SECURE VIEW with REFERENCE_USAGE         │
   │    • PROJECTION POLICY blocking PII extraction         │
   │    • SHARE with SECURE_OBJECTS_ONLY = TRUE             │
   └────────────────────────────────────────────────────────┘
