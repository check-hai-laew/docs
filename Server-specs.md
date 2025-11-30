# Server Specifications

## Constraint

- PostgreSQL (Raw DB) → high write throughput from multiple datasources
- AI Service → news summarization using local labelling logic + Gemini API
- PostgreSQL (Processed DB) → 1 primary + 1 read replica for high read traffic

## Assumtion

- ~100k raw items/day across all feeds/webhooks
- Summarization jobs roughly equal to raw items or at least all "qualified" items
- A few hundred concurrent user sessions reading summaries during peak time period

## Server specs purposal

### PostgreSQL(Raw DB) from multiple datasources - High write throughtput

CPU: 4 vCPU
RAM: 16 GB
Disk: 512 GB (At least for 1st phrase)

**Why this size**

- High write workloads are IO + WAL
- Batched inserts from multiple workers
- Raw data history

### Worker service + Message Queue for feed raw data from datasources

CPU: 2 vCPU
RAM: 8 GB
Disk: 80 - 100 GB (app dependencies, log history)

**Why this size**

- datasources handler storing on PostgreSQL(Raw DB)
- multiple worker handler for publish to message MQ

### AI service

CPU: 8 vCPU
RAM: 32 GB
Disk: 200 GB SSD

**Why this zied**

- Local AI model → classify / label newws
- 4-8 worker processes (Flask + worker framework)
- Each handling 10-20 in-flight Gemini calls at once (using async or threadpool)
- Data labelling

### PostgreSQL(Processed DB) + Redis cached - High Read Thoughput

CPU: 8 vCPU
RAM: 32 GB
Disk: 500 GB

**Why this size**

- High Read Thoughput
- Hot summary rows
- Redis cache

### Web API + News frontend + dashboard

CPU: 4 vCPU
RAM: 16 GB
Disk: 80 - 100 GB (app dependencies, log history)

**Why this size**

- concurrent user sessions
- High traffic
