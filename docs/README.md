# Enterprise Monitoring Stack

Enterprise-grade monitoring infrastructure for GKE with Victoria Metrics, Grafana Mimir, Thanos, and Grafana.

## Architecture Overview

This monitoring stack provides:

- **Victoria Metrics**: High-performance, cost-effective metrics storage and querying
- **Grafana Mimir**: Multi-tenant, horizontally scalable metrics backend
- **Thanos**: Long-term storage with GCS backend and global query view
- **Grafana**: Unified visualization with multiple datasources
- **Exporters**: Kafka and ClickHouse monitoring for on-prem infrastructure

### Data Flow

```
Kubernetes Metrics → VMAgent → (Remote Write) → [Victoria Metrics, Mimir, Thanos]
                                                          ↓
On-Prem Kafka/ClickHouse → Exporters → VMAgent →    [Storage Backends]
                                                          ↓
                                                      Grafana
```

## Components

### Victoria Metrics Cluster

- **VMStorage** (3 replicas): Persistent storage nodes with 500Gi SSD storage
- **VMSelect** (3 replicas): Query nodes with caching
- **VMInsert** (3 replicas): Ingestion nodes with replication factor 2
- **VMAgent** (2 replicas): Scraping and remote write
- **Retention**: 90 days

### Grafana Mimir

- **Distributor** (3 replicas): Ingestion entry point
- **Ingester** (3 replicas): In-memory series storage with 100Gi persistence
- **Querier** (3 replicas): Query execution
- **Query Frontend** (2 replicas): Query caching and splitting
- **Store Gateway** (3 replicas): Object storage interface
- **Compactor** (1 replica): Block compaction with 200Gi storage
- **Retention**: 13 weeks (raw), 26 weeks (5m), 2 years (1h)

### Thanos

- **Query** (3 replicas): Global query view
- **Query Frontend** (2 replicas): Query caching
- **Store** (3 replicas): Long-term storage gateway
- **Receiver** (3 replicas): Remote write endpoint
- **Compactor** (1 replica): Compaction and downsampling
- **Retention**: 90d (raw), 180d (5m), 730d (1h)

### Grafana

- **Replicas**: 2 (HA setup)
- **Datasources**: Victoria Metrics, Mimir, Thanos, ClickHouse
- **Persistence**: 20Gi SSD
- **Features**: Unified alerting, HA gossip ring

## Prerequisites

### GCP Setup

1. **Create GCS Buckets**:
```bash
gsutil mb -p YOUR_PROJECT -c STANDARD -l us-central1 gs://mimir-blocks-production
gsutil mb -p YOUR_PROJECT -c STANDARD -l us-central1 gs://mimir-ruler-production
gsutil mb -p YOUR_PROJECT -c STANDARD -l us-central1 gs://mimir-alertmanager-production
gsutil mb -p YOUR_PROJECT -c STANDARD -l us-central1 gs://thanos-metrics-production
```

2. **Create Service Accounts**:
```bash
# Mimir service account
gcloud iam service-accounts create mimir-sa \
  --display-name="Mimir Service Account"

# Grant storage permissions
gcloud projects add-iam-policy-binding YOUR_PROJECT \
  --member="serviceAccount:mimir-sa@YOUR_PROJECT.iam.gserviceaccount.com" \
  --role="roles/storage.objectAdmin"

# Thanos service account
gcloud iam service-accounts create thanos-sa \
  --display-name="Thanos Service Account"

gcloud projects add-iam-policy-binding YOUR_PROJECT \
  --member="serviceAccount:thanos-sa@YOUR_PROJECT.iam.gserviceaccount.com" \
  --role="roles/storage.objectAdmin"
```

3. **Configure Workload Identity**:
```bash
# Link Kubernetes SA to GCP SA for Mimir
gcloud iam service-accounts add-iam-policy-binding \
  mimir-sa@YOUR_PROJECT.iam.gserviceaccount.com \
  --role roles/iam.workloadIdentityUser \
  --member "serviceAccount:YOUR_PROJECT.svc.id.goog[monitoring/mimir]"

# Link Kubernetes SA to GCP SA for Thanos
gcloud iam service-accounts add-iam-policy-binding \
  thanos-sa@YOUR_PROJECT.iam.gserviceaccount.com \
  --role roles/iam.workloadIdentityUser \
  --member "serviceAccount:YOUR_PROJECT.svc.id.goog[thanos/thanos]"
```

### GKE Cluster Requirements

- **Kubernetes Version**: 1.28+
- **Node Pools**:
  - Monitoring node pool: `n2-standard-8` or better
  - Min 6 nodes for HA
- **Storage**: SSD persistent disks (`pd-ssd`)
- **Workload Identity**: Enabled

### On-Prem Infrastructure

- **Kafka**: Accessible from GKE (VPN/Interconnect)
- **ClickHouse**: Accessible from GKE (VPN/Interconnect)

## Deployment

### Option 1: ArgoCD (Recommended)

1. **Update Repository URL** in `argocd-apps/monitoring-stack.yaml`:
```yaml
repoURL: https://github.com/YOUR_ORG/monitoring.git
```

2. **Deploy App of Apps**:
```bash
kubectl apply -f argocd-apps/app-of-apps.yaml
```

3. **Sync Applications**:
```bash
argocd app sync monitoring-stack
```

### Option 2: Kubectl

1. **Update Configuration**:
   - Edit `mimir/mimir-config.yaml` with your GCS bucket names
   - Edit `thanos/objstore-config.yaml` with your GCS bucket name
   - Update `exporters/kafka/deployment.yaml` with Kafka broker addresses
   - Update `exporters/clickhouse/deployment.yaml` with ClickHouse credentials

2. **Deploy Base Resources**:
```bash
kubectl apply -k base/
```

3. **Deploy Victoria Metrics**:
```bash
kubectl apply -k victoria-metrics/
```

4. **Deploy Mimir**:
```bash
kubectl apply -k mimir/
```

5. **Deploy Thanos**:
```bash
kubectl apply -k thanos/
```

6. **Deploy Grafana**:
```bash
kubectl apply -k grafana/
```

7. **Deploy Exporters**:
```bash
kubectl apply -k exporters/
```

### Option 3: Helm

```bash
helm install monitoring-stack . \
  -f values-production.yaml \
  -n monitoring \
  --create-namespace
```

## Configuration

### Update Secrets

1. **Grafana Admin Password**:
```bash
kubectl create secret generic grafana-admin-credentials \
  -n monitoring \
  --from-literal=admin-user=admin \
  --from-literal=admin-password=YOUR_STRONG_PASSWORD \
  --from-literal=secret-key=YOUR_32_CHAR_SECRET_KEY \
  --from-literal=db-password=YOUR_DB_PASSWORD
```

2. **ClickHouse Credentials**:
```bash
kubectl create secret generic clickhouse-credentials \
  -n monitoring \
  --from-literal=username=monitoring_user \
  --from-literal=password=YOUR_CLICKHOUSE_PASSWORD \
  --from-literal=dsn=http://clickhouse-onprem.external:8123/
```

### Configure On-Prem Endpoints

Edit `exporters/kafka/deployment.yaml`:
```yaml
data:
  kafka-brokers: "kafka-1.onprem.local:9092,kafka-2.onprem.local:9092,kafka-3.onprem.local:9092"
```

## Accessing Services

### Port Forward for Local Access

```bash
# Grafana
kubectl port-forward -n monitoring svc/grafana 3000:80

# Victoria Metrics
kubectl port-forward -n monitoring svc/vmselect 8481:8481

# Mimir Query Frontend
kubectl port-forward -n monitoring svc/mimir-query-frontend 8080:8080

# Thanos Query
kubectl port-forward -n thanos svc/thanos-query-frontend 9090:9090
```

### URLs

- **Grafana**: http://localhost:3000 (admin/YOUR_PASSWORD)
- **Victoria Metrics**: http://localhost:8481
- **Mimir**: http://localhost:8080
- **Thanos**: http://localhost:9090

## Monitoring and Alerts

### Key Metrics

- **Ingestion Rate**: Monitor `vminsert`, `mimir-distributor`, `thanos-receiver`
- **Query Latency**: Monitor `vmselect`, `mimir-querier`, `thanos-query`
- **Storage Usage**: Monitor PVC usage for all StatefulSets
- **Replication**: Monitor Mimir ingester replication, Thanos receiver replication

### Health Checks

```bash
# Check all pods
kubectl get pods -n monitoring
kubectl get pods -n thanos

# Check Victoria Metrics health
kubectl exec -n monitoring vmstorage-0 -- wget -qO- http://localhost:8482/health

# Check Mimir health
kubectl exec -n monitoring mimir-ingester-0 -- wget -qO- http://localhost:8080/ready

# Check Thanos health
kubectl exec -n thanos thanos-query-0 -- wget -qO- http://localhost:9090/-/healthy
```

## Scaling

### Horizontal Scaling

```bash
# Scale VMSelect
kubectl scale deployment -n monitoring vmselect --replicas=5

# Scale Mimir Queriers
kubectl scale deployment -n monitoring mimir-querier --replicas=5

# Scale Thanos Query
kubectl scale deployment -n thanos thanos-query --replicas=5
```

### Vertical Scaling

Edit resource requests/limits in values files or deployments.

## Backup and Disaster Recovery

### GCS Buckets

- Mimir and Thanos data is automatically backed up to GCS
- Enable versioning on GCS buckets:
```bash
gsutil versioning set on gs://mimir-blocks-production
gsutil versioning set on gs://thanos-metrics-production
```

### Victoria Metrics

- VMStorage uses persistent volumes
- Create VolumeSnapshots regularly:
```bash
kubectl create volumesnapshot vmstorage-0-snapshot \
  --volumesnapshotclass=pd-snapshot \
  --source=persistentvolumeclaim/storage-vmstorage-0 \
  -n monitoring
```

## Troubleshooting

### Common Issues

1. **Pods Not Starting**: Check PVC binding and storage class availability
2. **Ingestion Errors**: Verify network policies and service connectivity
3. **Query Timeouts**: Increase query timeout and check resource allocation
4. **GCS Access Errors**: Verify Workload Identity configuration

### Logs

```bash
# Victoria Metrics logs
kubectl logs -n monitoring -l app=vmstorage -f

# Mimir logs
kubectl logs -n monitoring -l app=mimir-ingester -f

# Thanos logs
kubectl logs -n thanos -l app=thanos-receiver -f

# Grafana logs
kubectl logs -n monitoring -l app=grafana -f
```

## Performance Tuning

### Victoria Metrics

- Adjust `-dedup.minScrapeInterval` based on scrape interval
- Tune `-search.maxConcurrentRequests` based on query load
- Monitor memory usage and adjust limits

### Mimir

- Tune ingester memory limits based on active series
- Adjust compactor concurrency based on block count
- Configure chunk cache sizes based on query patterns

### Thanos

- Tune store gateway cache sizes
- Adjust compactor retention policies
- Configure downsampling based on requirements

## Cost Optimization

1. **Storage**: Use lifecycle policies on GCS buckets
2. **Retention**: Adjust retention periods based on requirements
3. **Downsampling**: Enable Thanos downsampling for long-term data
4. **Deduplication**: Configure proper replica labels

## Support

For issues and questions:
- GitHub Issues: https://github.com/YOUR_ORG/monitoring/issues
- Slack: #platform-monitoring
- Email: platform@example.com
