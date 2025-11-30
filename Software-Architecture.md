```mermaid
flowchart LR
 subgraph DataSources["External Data Sources"]
        RSS["RSS / News API"]
        WEB["Websites"]
        WH["3rd-party Webhooks"]
  end
 subgraph Ingestion["Worker Service - Feed Data"]
        SCRAPE["Scraper Workers"]
        WHH["Webhook Handlers"]
        RAWDB[("PostgreSQL<br>Raw DB")]
  end
 subgraph MQ["RabbitMQ Broker"]
        EX_AI[("Exchange: ai_processing_ex")]
  end
 subgraph AIService["AI Service"]
        Q_AI[["Queue: ai_processing"]]
        FLASK["Flask Workers<br>AI Consumer"]
        GEMINI["Gemini API"]
  end
 subgraph Processed["Dashboard Data Store"]
        PDB_PRIMARY[("PostgreSQL<br>Processed DB - Primary")]
        PDB_REPLICA[("PostgreSQL<br>Processed DB - Read Replica")]
  end
 subgraph WebAPI["Web API Service"]
        FE["Next.js + DaisyUI"]
        BE["Go Backend API"]
        CACHE[("Redis")]
  end

    RSS --> SCRAPE
    WEB --> SCRAPE
    WH --> WHH
    SCRAPE --> RAWDB & EX_AI
    WHH --> RAWDB & EX_AI
    BE --> EX_AI & PDB_REPLICA
    EX_AI --> Q_AI
    Q_AI --> FLASK
    FLASK --> GEMINI & PDB_PRIMARY
    GEMINI --> FLASK
    PDB_PRIMARY -- Streaming Replication --> PDB_REPLICA
    FE <--> BE
    BE -.-> PDB_PRIMARY
    BE <--> CACHE
```
