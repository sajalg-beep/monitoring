# Enterprise Monitoring Stack for GKE

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-1.28+-blue.svg)](https://kubernetes.io/)
[![ArgoCD](https://img.shields.io/badge/ArgoCD-Ready-green.svg)](https://argoproj.github.io/)

Enterprise-grade monitoring infrastructure for Google Kubernetes Engine (GKE) with Victoria Metrics, Grafana Mimir, Thanos, and Grafana. Includes monitoring for on-premise Kafka and ClickHouse clusters.

## Overview

This repository contains a production-ready monitoring stack that provides:

- **Multi-backend metrics storage** with Victoria Metrics, Mimir, and Thanos
- **Unified visualization** with Grafana
- **Long-term storage** using GCS buckets
- **High availability** with component redundancy
- **Multi-tenancy** support via Mimir
- **On-premise integration** for Kafka and ClickHouse monitoring
- **GitOps ready** with ArgoCD integration

## Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                        GKE Cluster                                │
│                                                                   │
│  ┌────────────┐   ┌────────────┐   ┌────────────┐              │
│  │  Victoria  │   │   Mimir    │   │   Thanos   │              │
│  │  Metrics   │◀──│(Multi-    │◀──│ (Long-term)│              │
│  │  (Fast)    │   │ tenant)    │   │            │              │
│  └─────┬──────┘   └─────┬──────┘   └─────┬──────┘              │
│        │                │                 │                      │
│        └────────────────┴─────────────────┴──────┐              │
│                                                   │              │
│                                            ┌──────▼──────┐       │
│                                            │   Grafana   │       │
│                                            │ (Unified UI)│       │
│                                            └─────────────┘       │
│                                                                   │
│  ┌────────────────┐        ┌──────────────────┐                │
│  │ Kafka Exporter │        │ ClickHouse       │                │
│  │                │        │ Exporter         │                │
│  └────────┬───────┘        └────────┬─────────┘                │
└───────────┼──────────────────────────┼──────────────────────────┘
            │                          │
            ▼                          ▼
    ┌───────────────┐          ┌───────────────┐
    │ On-Prem Kafka │          │ On-Prem       │
    │ Cluster       │          │ ClickHouse    │
    └───────────────┘          └───────────────┘
```

## Features

### Victoria Metrics
- **Fast queries** for recent data (90-day retention)
- **Cost-effective** storage with high compression
- **Prometheus compatible** API
- **High performance** with distributed architecture

### Grafana Mimir
- **Multi-tenant** metrics backend
- **Horizontally scalable** for massive scale
- **Long-term storage** with GCS backend
- **Zone-aware** replication for HA

### Thanos
- **Global query view** across multiple sources
- **Long-term retention** with downsampling (2+ years)
- **Highly available** with redundant storage
- **Remote write** compatible

### Grafana
- **Unified dashboards** across all datasources
- **HA setup** with 2 replicas
- **Pre-configured** datasources and dashboards
- **Unified alerting** enabled

## Quick Start

### Prerequisites

- GKE cluster (1.28+) with Workload Identity enabled
- kubectl configured
- ArgoCD installed (optional)
- GCS buckets created
- On-premise infrastructure accessible from GKE

### 1. Configure GCP

```bash
# Set your project
export PROJECT_ID="your-gcp-project"
export REGION="us-central1"

# Create GCS buckets
gsutil mb -p $PROJECT_ID -c STANDARD -l $REGION gs://mimir-blocks-production
gsutil mb -p $PROJECT_ID -c STANDARD -l $REGION gs://mimir-ruler-production
gsutil mb -p $PROJECT_ID -c STANDARD -l $REGION gs://thanos-metrics-production

# Enable versioning for disaster recovery
gsutil versioning set on gs://mimir-blocks-production
gsutil versioning set on gs://thanos-metrics-production

# Create service accounts
gcloud iam service-accounts create mimir-sa --display-name="Mimir SA"
gcloud iam service-accounts create thanos-sa --display-name="Thanos SA"

# Grant permissions
for SA in mimir-sa thanos-sa; do
  gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member="serviceAccount:${SA}@${PROJECT_ID}.iam.gserviceaccount.com" \
    --role="roles/storage.objectAdmin"
done
```

### 2. Configure Workload Identity

```bash
# Link Kubernetes SA to GCP SA
gcloud iam service-accounts add-iam-policy-binding \
  mimir-sa@${PROJECT_ID}.iam.gserviceaccount.com \
  --role roles/iam.workloadIdentityUser \
  --member "serviceAccount:${PROJECT_ID}.svc.id.goog[monitoring/mimir]"

gcloud iam service-accounts add-iam-policy-binding \
  thanos-sa@${PROJECT_ID}.iam.gserviceaccount.com \
  --role roles/iam.workloadIdentityUser \
  --member "serviceAccount:${PROJECT_ID}.svc.id.goog[thanos/thanos]"
```

### 3. Update Configuration

Update the following files with your specific values:

- `mimir/mimir-config.yaml`: Update bucket names
- `thanos/objstore-config.yaml`: Update bucket name
- `exporters/kafka/deployment.yaml`: Update Kafka broker addresses
- `exporters/clickhouse/deployment.yaml`: Update ClickHouse connection details
- `argocd-apps/monitoring-stack.yaml`: Update Git repository URL

### 4. Deploy with ArgoCD (Recommended)

```bash
# Apply the App of Apps
kubectl apply -f argocd-apps/app-of-apps.yaml

# Sync all applications
argocd app sync monitoring-stack
```

### 5. Deploy with Kubectl

```bash
# Deploy in order
kubectl apply -k base/
kubectl apply -k victoria-metrics/
kubectl apply -k mimir/
kubectl apply -k thanos/
kubectl apply -k grafana/
kubectl apply -k exporters/
```

### 6. Access Grafana

```bash
# Port forward
kubectl port-forward -n monitoring svc/grafana 3000:80

# Get admin password
kubectl get secret -n monitoring grafana-admin-credentials -o jsonpath='{.data.admin-password}' | base64 -d

# Open browser
open http://localhost:3000
```

## Repository Structure

```
.
├── argocd-apps/              # ArgoCD Application manifests
├── base/                     # Base resources (namespaces, RBAC)
├── docs/                     # Documentation
│   ├── README.md            # Detailed deployment guide
│   └── ARCHITECTURE.md      # Architecture documentation
├── exporters/               # Kafka and ClickHouse exporters
│   ├── kafka/
│   └── clickhouse/
├── grafana/                 # Grafana configuration
├── mimir/                   # Mimir distributed setup
│   ├── distributor/
│   ├── ingester/
│   ├── querier/
│   ├── query-frontend/
│   ├── store-gateway/
│   └── compactor/
├── thanos/                  # Thanos components
│   ├── query/
│   ├── query-frontend/
│   ├── store/
│   ├── receiver/
│   └── compactor/
├── victoria-metrics/        # Victoria Metrics cluster
│   ├── vmstorage/
│   ├── vmselect/
│   ├── vminsert/
│   └── vmagent/
├── Chart.yaml              # Helm chart metadata
├── values-production.yaml  # Production Helm values
├── kustomization.yaml      # Kustomization for kubectl
└── README.md              # This file
```

## Documentation

- **[Deployment Guide](docs/README.md)**: Comprehensive deployment instructions
- **[Architecture](docs/ARCHITECTURE.md)**: Detailed architecture documentation
- **[Values Reference](values-production.yaml)**: Helm values documentation

## Configuration

### Resource Requirements

**Minimum**:
- 6 nodes (n2-standard-8 or better)
- 48 CPU cores
- 192 GB RAM
- 3 TB SSD storage

**Recommended for Production**:
- 12+ nodes (n2-standard-16)
- 96+ CPU cores
- 384+ GB RAM
- 5+ TB SSD storage

### Retention Policies

- **Victoria Metrics**: 90 days (raw)
- **Mimir**: 13 weeks (raw), 26 weeks (5m), 2 years (1h)
- **Thanos**: 90 days (raw), 180 days (5m), 730 days (1h)

### Storage Costs (Estimated)

- Victoria Metrics: ~$250/month (1.5TB SSD)
- Mimir GCS: ~$100/month (5TB for 13 weeks)
- Thanos GCS: ~$200/month (10TB for 2 years)
- **Total**: ~$550/month for storage

## Monitoring

### Accessing Services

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

### Health Checks

```bash
# Check all components
kubectl get pods -n monitoring
kubectl get pods -n thanos

# Check specific component health
kubectl exec -n monitoring vmstorage-0 -- wget -qO- http://localhost:8482/health
kubectl exec -n monitoring mimir-ingester-0 -- wget -qO- http://localhost:8080/ready
kubectl exec -n thanos thanos-query-0 -- wget -qO- http://localhost:9090/-/healthy
```

## Troubleshooting

### Common Issues

**Pods not starting**:
```bash
# Check events
kubectl get events -n monitoring --sort-by='.lastTimestamp'

# Check logs
kubectl logs -n monitoring <pod-name> -f
```

**GCS access errors**:
```bash
# Verify Workload Identity
kubectl describe sa -n monitoring mimir
kubectl describe sa -n thanos thanos

# Test GCS access
kubectl run -it --rm gcloud --image=google/cloud-sdk:slim -- \
  gsutil ls gs://mimir-blocks-production/
```

**High memory usage**:
```bash
# Check metrics
kubectl top pods -n monitoring
kubectl top pods -n thanos

# Adjust resource limits in deployments/statefulsets
```

## Scaling

### Horizontal Scaling

```bash
# Scale query components
kubectl scale deployment -n monitoring vmselect --replicas=5
kubectl scale deployment -n monitoring mimir-querier --replicas=5
kubectl scale deployment -n thanos thanos-query --replicas=5
```

### Vertical Scaling

Edit resource requests/limits in the respective deployment/statefulset files.

## Backup and Disaster Recovery

### Backup

- **Victoria Metrics**: Volume snapshots (automated daily)
- **Mimir**: GCS with versioning enabled
- **Thanos**: GCS with versioning enabled
- **Grafana**: PostgreSQL database backups

### Recovery

See [docs/README.md](docs/README.md) for detailed recovery procedures.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## Support

- **Issues**: GitHub Issues
- **Slack**: #platform-monitoring
- **Email**: platform@example.com

## License

MIT License - see LICENSE file for details

## Acknowledgments

- [Victoria Metrics](https://victoriametrics.com/)
- [Grafana Mimir](https://grafana.com/oss/mimir/)
- [Thanos](https://thanos.io/)
- [Grafana](https://grafana.com/)

## Version History

- **v1.0.0** (2024-01-13): Initial release
  - Victoria Metrics cluster setup
  - Mimir distributed deployment
  - Thanos long-term storage
  - Grafana with multiple datasources
  - Kafka and ClickHouse exporters
  - ArgoCD integration
