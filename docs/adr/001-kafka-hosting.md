# ADR 001: Where Kafka runs

**Status:** Accepted
**Date:** <today>

## Context

Kafka must serve two needs:

1. Fast, free, offline iteration while learning producers, consumers,
   partitions, and schemas (Weeks 1).
2. Reachability from Databricks, which runs in the cloud and cannot
   connect to a Kafka broker on a laptop (Week 2 onward).

## Options considered

| Option | Pros | Cons |
|---|---|---|
| Local Docker only | Free, offline, full control | Databricks cannot reach it without a tunnel |
| Local Docker + tunnel (ngrok) | Reuses local setup | Fragile, security exposure, flaky for streaming |
| Managed cloud only (Confluent Cloud) | Reachable, realistic, includes Schema Registry | Trial credits, harder to experiment with broker failures |
| **Local Docker for Week 1, managed cloud from Week 2** | Best of both | Two configs to maintain |

## Decision

- **Week 1 (Days 2-5):** Kafka and Schema Registry in Docker Compose
  (Confluent or Redpanda image) for experiments such as killing consumers
  and schema evolution.
- **Week 2 onward:** a managed Kafka cluster (Confluent Cloud free tier or
  trial) that Databricks reads from.
- The producer and consumer read `KAFKA_BOOTSTRAP_SERVERS` and credentials
  from environment variables, so switching between local and cloud is a
  config change, not a code change.

## Consequences

- Credentials for the cloud cluster live in `.env` or a secret store and
  are never committed.
- Topic names, partition counts, and schemas must be defined in code
  (a script) so both environments are reproducible.
- Monitor trial credit usage and delete the cloud cluster when idle.
