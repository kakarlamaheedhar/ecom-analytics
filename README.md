# ecom-analytics
'''Project: Real-Time E-Commerce Analytics Platform with an AI Context Layer

Architecture
Producer → Kafka → Databricks (bronze → silver) → Snowflake (dbt marts)
                                        │
                                        ▼
                         Airflow orchestrates every step 
                                        │
                                        ▼
                        Semantic layer → MCP server → Claude
Repo structure
ecom-analytics/
├── README.md
├── docker-compose.yml          # Kafka + Schema Registry
├── producers/
├── databricks/                 # bronze, silver, DQ notebooks
├── airflow/
│   ├── dags/                   # ingest_dag, warehouse_dag, maintenance_dag
│   └── tests/
├── snowflake/                  # DDL, roles, grants, load scripts
├── dbt/                        # staging, marts, snapshots, tests
├── sql/analysis/
├── mcp_server/
├── tests/
├── .github/workflows/
└── docs/                       # ADRs, data dictionary, screenshots, postmortem
'''
