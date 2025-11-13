# Architecture Documentation

## System Architecture

### High-Level Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          GKE Cluster (Production)                         │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    Monitoring Namespace                           │   │
│  │                                                                   │   │
│  │  ┌──────────────┐      ┌──────────────┐      ┌──────────────┐  │   │
│  │  │              │      │              │      │              │  │   │
│  │  │   VMAgent    │─────▶│  VMInsert    │─────▶│  VMStorage   │  │   │
│  │  │  (Scraper)   │      │ (Ingestion)  │      │  (Storage)   │  │   │
│  │  │              │      │              │      │              │  │   │
│  │  └──────┬───────┘      └──────────────┘      └──────┬───────┘  │   │
│  │         │                                             │          │   │
│  │         │                                             ▼          │   │
│  │         │              ┌──────────────┐      ┌──────────────┐  │   │
│  │         │              │              │      │              │  │   │
│  │         ├─────────────▶│    Mimir     │      │   VMSelect   │  │   │
│  │         │              │ (Distributor)│      │   (Query)    │  │   │
│  │         │              │              │      │              │  │   │
│  │         │              └──────┬───────┘      └──────┬───────┘  │   │
│  │         │                     │                     │          │   │
│  │         │                     ▼                     │          │   │
│  │         │              ┌──────────────┐            │          │   │
│  │         │              │    Mimir     │            │          │   │
│  │         │              │  (Ingester)  │            │          │   │
│  │         │              └──────┬───────┘            │          │   │
│  │         │                     │                     │          │   │
│  │         │                     ▼                     ▼          │   │
│  │         │              ┌─────────────────────────────────┐   │   │
│  │         └─────────────▶│         Thanos Receiver         │   │   │
│  │                        └──────────────┬──────────────────┘   │   │
│  │                                       │                       │   │
│  │  ┌──────────────┐                    │                       │   │
│  │  │              │                    │                       │   │
│  │  │   Grafana    │◀───────────────────┴───────────────────┐  │   │
│  │  │              │                                         │  │   │
│  │  └──────────────┘                                         │  │   │
│  │         ▲                                                 │  │   │
│  └─────────┼─────────────────────────────────────────────────┼──┘   │
│            │                                                 │      │
│  ┌─────────┼──────────────────────────────────────┐         │      │
│  │         │         Thanos Namespace              │         │      │
│  │         │                                        │         │      │
│  │  ┌──────┴───────┐  ┌──────────────┐  ┌────────┴──────┐  │      │
│  │  │    Thanos    │  │    Thanos    │  │    Thanos     │  │      │
│  │  │    Query     │  │    Store     │  │   Compactor   │  │      │
│  │  │              │  │              │  │               │  │      │
│  │  └──────────────┘  └──────┬───────┘  └───────────────┘  │      │
│  │                            │                              │      │
│  └────────────────────────────┼──────────────────────────────┘      │
│                               │                                     │
└───────────────────────────────┼─────────────────────────────────────┘
                                │
                                ▼
                    ┌────────────────────────┐
                    │   GCS Buckets (GCP)    │
                    │                        │
                    │  • Mimir Blocks        │
                    │  • Mimir Ruler         │
                    │  • Thanos Metrics      │
                    └────────────────────────┘

        ┌──────────────────────────────────────┐
        │      On-Premise Infrastructure       │
        │                                      │
        │  ┌────────┐        ┌──────────────┐ │
        │  │ Kafka  │        │  ClickHouse  │ │
        │  │Cluster │        │   Cluster    │ │
        │  └───┬────┘        └──────┬───────┘ │
        └──────┼────────────────────┼─────────┘
               │                    │
               ▼                    ▼
        ┌──────────────┐    ┌──────────────┐
        │    Kafka     │    │  ClickHouse  │
        │   Exporter   │    │   Exporter   │
        └──────────────┘    └──────────────┘
                │                    │
                └─────────┬──────────┘
                          │
                          ▼
                    ┌──────────┐
                    │ VMAgent  │
                    └──────────┘
```

## Component Responsibilities

### Victoria Metrics

**Purpose**: High-performance, cost-effective metrics storage optimized for fast queries

**Components**:
- **VMStorage**: Persistent storage layer (StatefulSet)
  - 3 replicas with anti-affinity
  - 500Gi SSD per replica
  - 90-day retention
  - Handles raw metric storage and retrieval

- **VMSelect**: Query execution layer (Deployment)
  - 3 replicas with HPA (3-10)
  - Queries multiple VMStorage nodes in parallel
  - Result caching and aggregation
  - Exposes Prometheus-compatible API

- **VMInsert**: Ingestion layer (Deployment)
  - 3 replicas with HPA (3-10)
  - Load balances writes across VMStorage
  - Replication factor: 2
  - Handles deduplication

- **VMAgent**: Scraping and forwarding (StatefulSet)
  - 2 replicas for HA
  - Kubernetes service discovery
  - Multi-target remote write
  - Metrics relabeling and filtering

**Data Flow**:
```
Metrics → VMAgent → VMInsert → VMStorage (replicated)
Query → VMSelect → VMStorage (parallel) → Result
```

### Grafana Mimir

**Purpose**: Multi-tenant, horizontally scalable, long-term metrics storage

**Components**:
- **Distributor**: Entry point for metrics ingestion
  - Hash ring-based routing
  - Load balancing across ingesters
  - HA tracker for duplicate detection

- **Ingester**: In-memory series cache with persistent storage
  - 3 replicas with zone awareness
  - Writes to GCS after 2-hour chunks
  - Replication factor: 3
  - 100Gi local storage for WAL

- **Querier**: Executes queries against ingesters and store-gateway
  - Queries both recent (ingester) and historical (GCS) data
  - Result merging and deduplication

- **Query Frontend**: Query optimization and caching
  - Query splitting for parallelization
  - Response caching (Memcached)
  - Query queuing and scheduling

- **Store Gateway**: Long-term storage interface
  - Syncs blocks from GCS
  - Index and chunk caching (Memcached)
  - Sharded across replicas

- **Compactor**: Block compaction and retention
  - Merges smaller blocks into larger ones
  - Applies retention policies
  - Generates downsampled data

**Data Flow**:
```
Metrics → Distributor → Ingester → GCS
                           ↓
Query → Query Frontend → Querier → Ingester + Store Gateway → Result
```

### Thanos

**Purpose**: Long-term storage, global view, and high availability for Prometheus-compatible metrics

**Components**:
- **Receiver**: Remote write endpoint
  - Accepts Prometheus remote write protocol
  - Hash ring-based routing
  - Local TSDB with 15-day retention
  - Uploads blocks to GCS

- **Query**: Global query layer
  - Aggregates data from multiple sources
  - Deduplication across replicas
  - Supports partial responses

- **Query Frontend**: Query caching and splitting
  - In-memory response cache
  - Query result caching (24h validity)
  - Retry logic

- **Store**: Historical data gateway
  - Reads blocks from GCS
  - Index and chunk caching
  - Supports time-based filtering

- **Compactor**: Block maintenance
  - Compacts small blocks
  - Generates downsampled data (5m, 1h)
  - Applies retention policies

**Data Flow**:
```
Remote Write → Receiver → Local TSDB → GCS
                             ↓
Query → Query Frontend → Query → Store + Receiver → Result
                                    ↓
                                  GCS
```

### Grafana

**Purpose**: Unified visualization and alerting platform

**Features**:
- Multiple datasources (Victoria Metrics, Mimir, Thanos)
- HA setup with gossip ring (2 replicas)
- Persistent dashboards and settings
- Unified alerting with PostgreSQL backend
- Session management with Redis

**Datasource Strategy**:
- **Default**: Victoria Metrics (fast, recent data)
- **Mimir**: Multi-tenant queries, specific tenant views
- **Thanos**: Long-term historical analysis, cross-cluster queries
- **ClickHouse**: Log analytics and custom queries

## Data Retention Strategy

### Short-term (0-90 days)
- **Victoria Metrics**: Raw metrics, 30s resolution
- **Mimir Ingesters**: Recent metrics (0-13 weeks)
- **Thanos Receiver**: Recent metrics (0-15 days)

### Medium-term (90-180 days)
- **Mimir GCS**: Raw blocks (0-13 weeks)
- **Thanos GCS**: Raw blocks (0-90 days)
- **Thanos GCS**: 5m downsampled (90-180 days)

### Long-term (180+ days)
- **Mimir GCS**: 5m resolution (13-26 weeks)
- **Mimir GCS**: 1h resolution (26+ weeks, up to 2 years)
- **Thanos GCS**: 5m resolution (90-180 days)
- **Thanos GCS**: 1h resolution (180-730 days)

## Scalability

### Horizontal Scaling

**Auto-scaling components**:
- Victoria Metrics: VMSelect, VMInsert (HPA based on CPU/Memory)
- Mimir: Distributor, Querier (HPA based on CPU)
- Thanos: Query (HPA based on CPU)

**Manual scaling**:
- Victoria Metrics: VMStorage (requires careful planning)
- Mimir: Ingester (requires rebalancing)
- Thanos: Store, Receiver (simple scale up/down)

### Vertical Scaling

Adjust resource requests/limits based on:
- Active series count
- Query complexity and frequency
- Ingestion rate
- Storage I/O

## High Availability

### Data Redundancy

- **Victoria Metrics**: 2x replication within VMStorage
- **Mimir**: 3x replication across ingesters
- **Thanos**: 2x replication in receiver hash ring
- **GCS**: Multi-region replication (configured at bucket level)

### Component Redundancy

- Multiple replicas for all query components
- StatefulSet with anti-affinity for storage components
- Pod disruption budgets (PDBs) for critical components

### Failure Scenarios

1. **VMStorage pod failure**: Other replicas serve data, no data loss
2. **Mimir ingester failure**: Data replicated to 2 other ingesters
3. **Thanos receiver failure**: Hash ring rebalances, data rerouted
4. **GCS unavailable**: Query recent data from ingesters/receivers
5. **Zone failure**: Zone-aware replication ensures availability

## Security

### Network Security

- Network policies isolate monitoring namespace
- Service mesh (optional) for mTLS
- Private GKE cluster with VPC peering to on-prem

### Authentication & Authorization

- Grafana: RBAC with LDAP/OAuth integration
- Mimir: X-Scope-OrgID header for tenant isolation
- GCS: Workload Identity with least-privilege IAM roles

### Secrets Management

- Kubernetes Secrets for credentials
- External Secrets Operator (optional) for external secret stores
- Encrypted secrets at rest (GKE default)

## Cost Optimization

### Storage Costs

- **Victoria Metrics**: Local SSD (~$170/TB/month)
  - 3 replicas × 500Gi = 1.5TB ≈ $255/month

- **Mimir GCS**: Standard storage (~$20/TB/month)
  - Estimated 5TB for 13 weeks ≈ $100/month

- **Thanos GCS**: Standard storage (~$20/TB/month)
  - Estimated 10TB for 2 years ≈ $200/month

### Compute Costs

- **Total CPU**: ~50 cores (varies with autoscaling)
- **Total Memory**: ~150Gi
- **Estimated cost**: ~$1,500/month (n2-standard-8 nodes)

### Optimization Strategies

1. Adjust retention periods based on actual needs
2. Enable aggressive downsampling in Thanos
3. Use GCS lifecycle policies for old data
4. Right-size resource requests/limits
5. Use preemptible/spot nodes for non-critical components

## Disaster Recovery

### Backup Strategy

- **Victoria Metrics**: Volume snapshots (daily)
- **Mimir**: GCS versioning enabled
- **Thanos**: GCS versioning enabled
- **Grafana**: Database backups (PostgreSQL)

### Recovery Procedures

1. **Complete cluster loss**: Redeploy from Git, data restored from GCS
2. **Partial failure**: Rolling restart, auto-healing
3. **Data corruption**: Restore from GCS versions or snapshots
4. **GCS bucket deletion**: Use retention policies and delete protection

### RTO/RPO

- **RTO** (Recovery Time Objective): 2 hours
- **RPO** (Recovery Point Objective): 15 minutes (WAL replay)

## Monitoring the Monitoring Stack

### Self-Monitoring

All components export Prometheus metrics:
- Victoria Metrics: Internal metrics on health endpoints
- Mimir: Internal metrics on /metrics endpoints
- Thanos: Internal metrics on /metrics endpoints
- Grafana: Internal metrics enabled

### Key Metrics to Monitor

- Ingestion rate and latency
- Query latency (p50, p95, p99)
- Error rates (5xx errors)
- Storage usage and growth rate
- GCS operation latency
- Cache hit rates
- Compaction lag
- Replication lag

### Alerting Rules

Critical alerts configured for:
- Component unavailability
- High error rates
- Storage capacity warnings
- Replication failures
- Query timeouts

## Performance Tuning

### Query Performance

- Enable query result caching
- Use recording rules for expensive queries
- Set appropriate query timeouts
- Limit query ranges for ad-hoc queries

### Ingestion Performance

- Tune remote write batch sizes
- Adjust queue configurations
- Monitor and limit cardinality
- Use appropriate retention periods

### Storage Performance

- Use SSD for hot data (Victoria Metrics, Ingester WAL)
- Tune GCS upload concurrency
- Configure appropriate chunk sizes
- Monitor and optimize cache sizes
