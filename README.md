# snowflake_project

 ```mermaid
flowchart TD
    A["<b>Local Messy CSV Batches</b>"] -->|"Internal Named Stage + FILE FORMAT"| B

    B["<b>1. BRONZE LAYER (Transient Schema, 0 Fail-safe)</b><br/>• BRONZE_ORDERS (VARCHAR landing + MAX_DATA_EXT=14)<br/>• BRONZE_ORDERS_DLQ (Quarantined bad records)"]

    B -->|"Standard CDC Stream<br/>(Gated by SYSTEM$STREAM_HAS_DATA)"| C

    C["<b>2. 3-NODE TASK DAG (Scheduled via Cron Asia/Kolkata)</b><br/>• Node 1 (Root): MERGE Stream into Silver Fact<br/>• Node 2 (Child): Aggregate metrics into Gold Mart<br/>• Node 3 (Child): DLQ Audit & Slack alert trigger"]

    C --> D

    D["<b>3. PERFORMANCE & DISASTER RECOVERY DRILLS</b><br/>• Scale to 2.5M rows: CLUSTER BY (status, date)<br/>• SYSTEM vs BERNOULLI sampling pruning benchmark<br/>• Accidental UPDATE incident: Recover with<br/>CLONE ... BEFORE(STATEMENT) + SWAP TABLE"]

    D --> E

    E["<b>4. GOVERNANCE & SECURE DATA SHARING</b><br/>• Cross-DB SECURE VIEW with REFERENCE_USAGE<br/>• PROJECTION POLICY blocking PII extraction<br/>• SHARE with SECURE_OBJECTS_ONLY = TRUE"]
```
