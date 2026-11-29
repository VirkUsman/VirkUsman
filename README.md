<p align="center">
  <img src="./assets/usman-virk-banner.png" width="100%" alt="Usman Virk, Senior Software Engineer in Germany with 7+ years of experience">
</p>

I build software end to end: backend services, web and mobile clients, data models, and the deployment and monitoring around them. I have 7+ years of experience, and this profile keeps growing as I add projects across more of that work.

Each project says what it covers and where it stops. Together they carry more than 2,800 automated tests, and the ones that need a database or a queue run against the real service.

I work in **Python, Go, TypeScript** (React and Node.js), **Java** and **Kotlin**. Projects are grouped by language below.

**Jump to:** [Python](#python) · [Go](#go) · [React and front end](#react-and-front-end) · [Node.js and TypeScript back end](#nodejs-and-typescript-back-end) · [Java and Kotlin](#java-and-kotlin) · [Data](#data) · [Infrastructure](#infrastructure)

## Python

FastAPI, Django, Django REST Framework, Celery, SQLAlchemy, PostgreSQL, MySQL, Redis. [Show only these projects](https://github.com/VirkUsman?tab=repositories&language=python)

- [stream-dedup](https://github.com/VirkUsman/stream-dedup): event deduplication and sequence gap detection on Redpanda with Redis Lua windows, where a worker killed mid batch neither loses nor repeats an event
- [feature-store](https://github.com/VirkUsman/feature-store): ML feature serving where historical joins never leak a value from after the training timestamp, with an online Redis store and measured p99 latency
- [doc-chunker](https://github.com/VirkUsman/doc-chunker): layout-aware document chunking on pgvector that lifted recall@5 from 0.67 to 0.94 over fixed-size chunks on a labelled query set
- [chaos-proxy](https://github.com/VirkUsman/chaos-proxy): an asyncio HTTP and TCP proxy that injects latency, drops and resets, with every fault rate checked statistically in its tests
- [payout-runs](https://github.com/VirkUsman/payout-runs): seller payouts that pay once, even when a worker is killed mid transfer
- [shop-django](https://github.com/VirkUsman/shop-django): a shop checkout where 16 buyers racing for 5 units produce exactly 5 orders, with expired holds released by Celery
- [trace-lab](https://github.com/VirkUsman/trace-lab): a service with traces, metrics, a dashboard and burn-rate alerts that are tested against each other
- [seat-holds](https://github.com/VirkUsman/seat-holds): a seat that cannot be sold twice, a group that gets all its seats or none, and a seat map that updates live
- [webhook-relay](https://github.com/VirkUsman/webhook-relay): webhooks that keep retrying through restarts, signed, replay-protected and with a dead-letter list
- [rate-limits](https://github.com/VirkUsman/rate-limits): five rate limiters measured under 50 concurrent clients, including the one that admits double at a boundary
- [release-watch](https://github.com/VirkUsman/release-watch): a release that takes live traffic only as far as its measurements allow, and goes back by itself when they say no
- [answer-sources](https://github.com/VirkUsman/answer-sources): answers from a document set that name the passages they used, with retrieval measured on a labelled set

## Go

PostgreSQL with pgx, Redis, RabbitMQ, gRPC, Protobuf, Kubernetes. [Show only these projects](https://github.com/VirkUsman?tab=repositories&language=go)

- [cron-scheduler](https://github.com/VirkUsman/cron-scheduler): a distributed cron scheduler on Postgres and Redis leases, where a fencing token rejects a stale worker and a full tick at 10,000 jobs went from 522 ms to 378 ms
- [gossip-membership](https://github.com/VirkUsman/gossip-membership): SWIM membership and failure detection with ping-req probes and suspicion timers, with convergence measured at 10, 50 and 100 simulated nodes under packet loss and partitions
- [canary-gate](https://github.com/VirkUsman/canary-gate): a canary controller on client-go that promotes, pauses or rolls back from multi-window burn rates and p99 latency, and never promotes on stale or missing metrics
- [raft-kv](https://github.com/VirkUsman/raft-kv): a Raft replicated key-value store, tested through partitions, leader crashes and snapshots with a linearizability checker
- [wal-engine](https://github.com/VirkUsman/wal-engine): a segmented write-ahead log that recovers from a record torn at every byte offset, with the cost of each fsync policy measured
- [shard-router](https://github.com/VirkUsman/shard-router): consistent hashing with bounded loads, where adding an eleventh node moves 9% of keys and no node carries more than 1.25 times the average load
- [tenant-quota](https://github.com/VirkUsman/tenant-quota): per-tenant rate and concurrency quotas over gRPC and Redis Lua scripts, shown not to over-grant under parallel clients
- [outbox](https://github.com/VirkUsman/outbox): a database write and its published message that cannot disagree
- [edge-grpc](https://github.com/VirkUsman/edge-grpc): a gRPC price feed with streaming in both directions, deadlines, interceptors and a shutdown that drains open streams
- [push-fanout](https://github.com/VirkUsman/push-fanout): one price drop to 40,000 devices, one notification per person
- [cache-stampede](https://github.com/VirkUsman/cache-stampede): 2,000 origin calls collapsed into 1 when a popular key expires
- [query-plans](https://github.com/VirkUsman/query-plans): four queries fixed, including a textbook N+1 fix that ran 600 times slower
- [mobile-bff](https://github.com/VirkUsman/mobile-bff): payloads cut from 270 KB to 3.4 KB, with the budget enforced by a test
- [offline-basket](https://github.com/VirkUsman/offline-basket): a cart that survives a dead signal: 200 offline actions, settled once
- [api-versioning](https://github.com/VirkUsman/api-versioning): four live versions of one endpoint, pinned by golden files
- [contract-checks](https://github.com/VirkUsman/contract-checks): fails a pull request that would break an app already on a phone
- [graded-catalogue](https://github.com/VirkUsman/graded-catalogue): a marketplace where every unit is one of a kind
- [k8s-rollout](https://github.com/VirkUsman/k8s-rollout): why rolling deploys return 502s, and the drain order that stops it

## React and front end

React, Next.js, Redux, Vue, Vite, Tailwind CSS, React Native. [Show only these projects](https://github.com/VirkUsman?tab=repositories&q=react)

- [clinic-slots](https://github.com/VirkUsman/clinic-slots): A clinic booking app where 50 patients pressing Book at once still get one appointment per slot
- [ledger-next](https://github.com/VirkUsman/ledger-next): a shared-expense ledger in Next.js where the money maths is in integer cents and settle-up is tested end to end
- [table-state](https://github.com/VirkUsman/table-state): A data table for 50,000 rows where a slow old response can never overwrite newer data
- [form-schema](https://github.com/VirkUsman/form-schema): a multi-step form built from a schema, with validation races, saved drafts and screen reader announcements
- [live-board](https://github.com/VirkUsman/live-board): A shared task board that replays exactly what you missed after a dropped connection, across two servers
- [shift-swaps](https://github.com/VirkUsman/shift-swaps): a team rota where two approvals at the same moment cannot put one person on two shifts
- [outage-notes](https://github.com/VirkUsman/outage-notes): a public status page that stays up when the service it reports on is down, and never shows green because it could not check
- [price-watch](https://github.com/VirkUsman/price-watch): one feature across a service, a mobile app and a web page, with a generated contract
- [ts-api-client](https://github.com/VirkUsman/ts-api-client): the API client a mobile app uses, with single-flight refresh and full jitter

## Node.js and TypeScript back end

Express, NestJS, MongoDB, GraphQL, Elasticsearch, PostgreSQL, Redis, BullMQ. [Show only these projects](https://github.com/VirkUsman?tab=repositories&q=nodejs)

- [checkout-guard](https://github.com/VirkUsman/checkout-guard): a NestJS checkout where 80 buyers racing for 20 units buy exactly 20 under both row locks and optimistic versions, with signed webhooks retried into a replayable dead-letter queue
- [workflow-studio](https://github.com/VirkUsman/workflow-studio): a DAG workflow engine in Next.js with a visual editor, retries with backoff, and a dead-letter list you can inspect and requeue
- [feature-flags](https://github.com/VirkUsman/feature-flags): percentage rollouts where raising 10% to 20% only adds users, evaluated locally in the SDK at a p99 under one microsecond
- [fleet-logs](https://github.com/VirkUsman/fleet-logs): a maintenance records API for many fleet companies, where no company can read another's data
- [order-stream](https://github.com/VirkUsman/order-stream): orders over Kafka where a duplicate delivery is ignored, a poison message goes to a dead-letter topic and a crash resumes cleanly
- [search-desk](https://github.com/VirkUsman/search-desk): product search on Elasticsearch with a hand-judged query set that fails the build if relevance drops
- [order-graph](https://github.com/VirkUsman/order-graph): an API where hostile queries are refused and the N+1 problem is proven gone by counting statements
- [app-session](https://github.com/VirkUsman/app-session): refresh token rotation where a stolen token ends the whole family
- [thumb-queue](https://github.com/VirkUsman/thumb-queue): an image job queue with one output per image however often it is sent, and a clean drain on shutdown

## Java and Kotlin

Spring Boot, Ktor, JPA, Flyway, MySQL, PostgreSQL, Testcontainers. [Java projects](https://github.com/VirkUsman?tab=repositories&language=java) · [Kotlin projects](https://github.com/VirkUsman?tab=repositories&language=kotlin)

- [escrow-kt](https://github.com/VirkUsman/escrow-kt): milestone escrow on a double-entry ledger in Kotlin and Ktor, with partial releases, dispute holds and two settlement sweepers that never pay twice
- [settlement-engine](https://github.com/VirkUsman/settlement-engine): double-entry clearing and batch settlement where concurrent transfers keep every account balanced and a replayed idempotency key returns the stored result
- [quote-service](https://github.com/VirkUsman/quote-service): freight quotes with versioned rate tables, where sixteen simultaneous accepts produce exactly one
- [invoice-kt](https://github.com/VirkUsman/invoice-kt): invoicing in Kotlin and Ktor, where two payments racing on one invoice can never overpay it

## Data

Airflow, dbt, PySpark, DuckDB, Parquet. [Show only these projects](https://github.com/VirkUsman?tab=repositories&q=data-engineering)

- [cdc-lakehouse](https://github.com/VirkUsman/cdc-lakehouse): change events into Parquet and incremental dbt models, where out-of-order and duplicate events still give the right current state
- [trip-warehouse](https://github.com/VirkUsman/trip-warehouse): a batch trip pipeline where every injected bad row and duplicate is caught and counted, from PySpark through dbt tests

## Infrastructure

Terraform, Pulumi, Ansible, AWS, Azure, Google Cloud, Bicep, Helm, Kubernetes, Prometheus, Grafana, OpenTelemetry. [Show only these projects](https://github.com/VirkUsman?tab=repositories&q=terraform)

- [eks-blueprint](https://github.com/VirkUsman/eks-blueprint): Terraform modules for EKS with Karpenter, IRSA and a three-zone VPC, checked with tflint and native terraform test suites
- [stack-forge](https://github.com/VirkUsman/stack-forge): Terraform modules for a small AWS service, tested with mock providers and a plan checker
- [chart-kit](https://github.com/VirkUsman/chart-kit): a Helm chart that installs, upgrades and rolls back on a real kind cluster, with a values schema that refuses bad settings
- [az-pipeline](https://github.com/VirkUsman/az-pipeline): invoice intake on Azure Functions, where each upload is processed once and failures land in a poison queue, tested against Azurite
- [gcp-intake](https://github.com/VirkUsman/gcp-intake): order intake for Cloud Run on Firestore and Pub/Sub, where a redelivered message never creates a second order, tested on the emulators
- [host-bootstrap](https://github.com/VirkUsman/host-bootstrap): a Pulumi fleet definition with tests that refuse open SSH, and Ansible roles that converge twice with nothing changed

## Contact

[LinkedIn](https://www.linkedin.com/in/usman-virk)
