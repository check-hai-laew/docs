# Check Hai Laew – Database Design

## Logical Data Model Overview

```plantuml
@startuml
hide circle
skinparam linetype ortho

entity "news" as News {
  * id : uuid PK
  --
  title : text
  excerpt : text
  content : text
  posted_at : timestamptz
  pinned : boolean
  status : text
  created_at : timestamptz
  updated_at : timestamptz
}

entity "news_assets" as NewsAssets {
  * id : uuid PK
  news_id : uuid FK
  asset_type : asset_type_enum
  url : text
  caption : text
  credit : text
  display_order : int
  metadata : jsonb
  created_at : timestamptz
  updated_at : timestamptz
}

entity "sources" as Sources {
  * id : uuid PK
  --
  name : text
  type : source_type_enum
  origin_url : text
  created_at : timestamptz
  updated_at : timestamptz
}

entity "news_sources" as NewsSources {
  * news_id : uuid FK
  * source_id : uuid FK
  confidence : numeric(3,2)
  attribution_notes : text
}

entity "areas" as Areas {
  * id : uuid PK
  --
  province : text
  district : text
  area_name : text
  area_code : text
  parent_area_id : uuid FK
  centroid_lat : numeric(9,6)
  centroid_lon : numeric(9,6)
  boundary_geojson : jsonb
  created_at : timestamptz
  updated_at : timestamptz
}

entity "news_areas" as NewsAreas {
  * news_id : uuid FK
  * area_id : uuid FK
}

entity "situations" as Situations {
  * id : uuid PK
  --
  name : text
  slug : text
  description : text
  severity : situation_severity_enum
  status : text
  taxonomy_id : uuid FK
  started_at : timestamptz
  ended_at : timestamptz
  created_at : timestamptz
  updated_at : timestamptz
}

entity "situation_taxonomy" as SituationTaxonomy {
  * id : uuid PK
  name : text
  slug : text
  description : text
  parent_id : uuid FK
  created_at : timestamptz
  updated_at : timestamptz
}

entity "news_situations" as NewsSituations {
  * news_id : uuid FK
  * situation_id : uuid FK
  relevance_score : numeric(3,2)
}

entity "topics" as Topics {
  * id : uuid PK
  name : text
  slug : text
  description : text
  parent_id : uuid FK
  color_hex : text
  created_at : timestamptz
  updated_at : timestamptz
}

entity "news_topics" as NewsTopics {
  * news_id : uuid FK
  * topic_id : uuid FK
  relevance_score : numeric(3,2)
}

entity "search_vectors" as SearchVectors {
  * news_id : uuid PK/FK
  tsv_title : tsvector
  tsv_content : tsvector
}

entity "ingestion_events" as IngestionEvents {
  * id : uuid PK
  news_id : uuid FK
  worker_id : text
  payload_hash : text
  raw_metadata : jsonb
  received_at : timestamptz
}

News ||--o{ NewsSources
Sources ||--o{ NewsSources
News ||--o{ NewsAssets
News ||--o{ NewsAreas
Areas ||--o{ NewsAreas
Areas ||--o{ Areas : children
News ||--o{ NewsSituations
Situations ||--o{ NewsSituations
SituationTaxonomy ||--o{ Situations
News ||--o{ NewsTopics
Topics ||--o{ NewsTopics
Topics ||--o{ Topics : children
News ||--|| SearchVectors
News ||--o{ IngestionEvents
@enduml
```

## Table Specifications

### `news`

Holds canonical fact-checked articles displayed in the feed.

- `pinned` flags emergency content for prioritized display.
- `status` enables soft workflows (`draft`, `ready`, `archived`).
- `posted_at` drives chronological ordering, date filters, and the global default sort (`posted_at DESC`).
- Triggers maintain `updated_at` and synchronize derived search vectors.

### `sources`

Normalized catalog of publishers.

- `type` uses `source_type_enum` (`government`, `mainstream`, `secondary`, `local_peers`).
- Store canonical URLs to link back to original content.
- Optional `credibility_score` can be added later without impacting relationships.

### `news_sources`

Bridge capturing provenance.

- Composite PK (`news_id`, `source_id`).
- `confidence` (0–1) lets workers communicate certainty.
- `attribution_notes` stores citations or fact-check commentary.

### `areas`

Geographic lookup enabling hierarchical filters.

- Store province/district text plus optional standardized codes for interoperability.
- `boundary_geojson` (`jsonb`) captures simplified polygons or bounding boxes without relying on PostGIS, keeping Cloud SQL Postgres fully managed.
- `centroid_lat`/`centroid_lon` enable map pin drops and distance approximations when exact polygons are unnecessary.
- `parent_area_id` lets you model multi-level administrative structures (province > district > tambon) without a separate hierarchy table; enforce FK to `areas.id`.
- Maintain unique constraints on `(province, district, area_name)` and optionally `area_code`.

### `news_areas`

Associates a news item with every relevant geographic unit.

- Composite PK (`news_id`, `area_id`).
- Enables province-level (`area.province`) and district-level (`area.district`) filtering through joins.

### `situations`

Catalog of ongoing or historical situations/events (e.g., regional floods) used for thematic filtering.

- `slug` provides a stable identifier for URLs and APIs.
- `severity` uses `situation_severity_enum` (e.g., `info`, `watch`, `warning`, `emergency`).
- `status` tracks lifecycle (`active`, `monitoring`, `resolved`).
- `taxonomy_id` links each situation to a reusable taxonomy node for higher-level rollups.
- Optional `started_at`/`ended_at` enable chronological analytics and automatic archiving.

### `news_situations`

Associates news stories with relevant situations.

- Composite PK (`news_id`, `situation_id`).
- `relevance_score` (0–1) lets workers or editors express how tightly a story links to the situation, enabling weighted sorting.
- Power filters like "only flood-related news" without re-tagging articles per query.

### `search_vectors`

Materialized `tsvector` columns for PostgreSQL full-text search.

- Implemented as generated columns in PostgreSQL 18+, eliminating custom triggers while keeping vectors authoritative.
- `tsv_title` and `tsv_content` allow weighted search ranking (title > content).

### `ingestion_events`

Audit trail for RabbitMQ-driven ingestion.

- Links back to `news` when an item is successfully persisted; otherwise `news_id` may be NULL for failed parses.
- `payload_hash` prevents duplicate processing.
- `raw_metadata` keeps normalized worker payload for debugging.

### `news_assets`

Stores media supporting each news item (images, documents, clips).

- Supports multiple assets per article with `display_order` to control gallery sequencing.
- `asset_type_enum` constrains formats (e.g., `image`, `video`, `document`, `external_link`).
- `metadata` (`jsonb`) captures dimensions, thumbnails, or transcripts without schema churn.

### `situation_taxonomy`

Reusable catalog that groups situations into consistent categories (e.g., "Disaster" → "Flood").

- `parent_id` enables arbitrary depth (stored as adjacency list) so the UI can present nested filters.
- `slug` stays stable for API routes; enforce uniqueness per level.
- Additional localized labels/descriptions can be added later using JSON or a related table if multilingual support is needed.

### `topics`

Editorially managed themes (politics, health, lifestyle) that complement situations.

- `slug` fuels clean URLs and filter parameters; enforce uniqueness.
- `parent_id` allows nesting (e.g., "Health" → "Disease Control").
- `color_hex` helps the SPA render consistent badges or chips per topic.
- Keep descriptions concise for tooltip use; store longer copy in future localization tables if required.

### `news_topics`

Associates news items with one or more topics.

- Composite PK (`news_id`, `topic_id`).
- `relevance_score` mirrors the `news_situations` approach so ingestion workers can weight relationships, enabling UI sort or feature logic.
- Supports feed filters like "only health-related news" that are orthogonal to situations.

## Indexing 

- `news`: indexes on `(posted_at DESC)`, `(pinned DESC, posted_at DESC)`, and `(status, posted_at)` for feed queries.
- `news_areas`: composite indexes `(area_id, news_id)` and `(news_id, area_id)` to support filtering both directions.
- `news_sources`: `(source_id, news_id)` to allow source-type filters via joins.
- `news_situations`: `(situation_id, news_id)` to accelerate situation filters; add `(news_id, situation_id)` to validate uniqueness.
- `situations`: unique index on `slug` plus partial indexes per `status` for quick active-situation retrieval.
- `news_assets`: `(news_id, display_order)` keeps ordered galleries fast; optional partial indexes by `asset_type` for specialized feeds.
- `areas`: partial indexes per geography granularity if province/district queries dominate, plus `(parent_area_id, area_name)` to traverse hierarchies quickly.
- `situation_taxonomy`: unique index on `slug`, plus `(parent_id, name)` for quick child listings.
- `news_topics`: `(topic_id, news_id)` mirrors other junction tables for efficient reverse lookups.
- `topics`: unique index on `slug` and `(parent_id, name)` for deterministic ordering within a branch.
- `search_vectors`: GIN indexes on `tsv_title` + `tsv_content` (optionally combined using `tsvector_concat`).
- Partition `news` by month or quarter when insertion velocity grows beyond ~10M rows/year.