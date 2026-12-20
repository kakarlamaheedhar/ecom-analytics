# E-Commerce Analytics Platform with an AI Context Layer

Real-time pipeline from event streams to trusted business metrics, exposed
to AI assistants through a governed MCP server.

**Stack:** Kafka · Databricks (Delta) · Snowflake · dbt · Airflow · SQL · MCP

## Problem statement

An online retailer generates orders, clickstream, and payment events
continuously. Today the data is scattered, arrives late or duplicated, and
each team calculates "revenue" differently. Analysts spend more time
reconciling numbers than analyzing them.

Raw LLM access to the warehouse makes this worse: text-to-SQL against
undocumented tables produces confident but wrong answers.

This project builds:

1. A streaming ingestion layer that tolerates late, duplicate, and malformed events.
2. A medallion lakehouse (bronze → silver) with quality checks and quarantine.
3. A modeled warehouse (star schema) with tested, documented, single-definition metrics.
4. An orchestrated pipeline with retries, backfills, and alerting.
5. An MCP server that lets an AI answer questions using only approved metrics,
   documented tables, and live pipeline health, with no free-form SQL.

## Architecture

```mermaid
flowchart LR
    P[Python event producer] --> K[(Kafka<br/>orders / clicks / payments)]
    K --> B[Databricks Bronze<br/>raw Delta]
    B --> S[Databricks Silver<br/>deduped, validated Delta]
    S --> Q[(Quarantine table)]
    S --> SF[(Snowflake<br/>raw schema)]
    SF --> D[dbt<br/>staging → marts]
    D --> M[Semantic layer<br/>metric definitions]
    M --> MCP[MCP server]
    MCP --> C[Claude / MCP client]
    A{{Airflow}} -. orchestrates .-> B
    A -. orchestrates .-> SF
    A -. orchestrates .-> D
    A -. status API .-> MCP
```

## Business questions

See [docs/business_questions.md](docs/business_questions.md).

1. What was our daily revenue, and how is it trending?
2. Where do customers drop off in the conversion funnel?
3. Which products drive the most revenue?

## Key design decisions

| ADR | Decision |
|---|---|
| [001](docs/adr/001-kafka-hosting.md) | Kafka hosting: local Docker for development, managed cloud for Databricks |

## Project status

- [x] Day 1: problem statement, architecture, business questions
- [ ] Week 1: Kafka foundations
- [ ] Week 2: Databricks lakehouse
- [ ] Week 3: Airflow and Snowflake
- [ ] Week 4: dbt and the warehouse DAG
- [ ] Week 5: Reliability and governance
- [ ] Week 6: MCP and context engineering
- [ ] Week 7: Evaluation and polish

## How to run

_Filled in as the project progresses._
