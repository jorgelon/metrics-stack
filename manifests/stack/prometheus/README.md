# Prometheus

Prometheus instance managed by the Prometheus Operator.

## How to deploy

This directory is a plain kustomization. It renders into the `monitoring` namespace.
List it under `resources:`. Read [DEPLOYING.md](../../../DEPLOYING.md) for the full
walkthrough. The `stack` path already brings this directory in. Reference it alone only
to deploy this part without the rest.

```yaml
resources:
  - <release>/stack/prometheus
```

## Files

| File                              | Description                              |
|-----------------------------------|------------------------------------------|
| `prom-instance.yaml`              | Prometheus CRD instance                  |
| `k8s-sa-prometheus.yaml`          | ServiceAccount                           |
| `k8s-secret-prometheus-sa-token.yaml` | ServiceAccount token                 |
| `k8s-cr-prometheus.yaml`          | ClusterRole                              |
| `k8s-crb-prometheus.yaml`         | ClusterRoleBinding                       |
| `grafana-db-prometheus.yaml`      | Grafana dashboard for Prometheus itself  |

## Storage and sizing

The instance runs one replica that keeps 7 days on its own 100Gi volume. This is the
simple shape: no high availability, no long term storage and no remote write.

The claim sets `storageClassName: changeme`. You must replace it with a storage class of
your cluster in a patch. If you forget the patch, the claim binds nothing and the pod stays
`Pending`. 100Gi holds 7 days
on a mid-sized cluster. The operator does not resize an existing claim, so a later change
needs a new claim, or the StatefulSet deleted with `--cascade=orphan`.

The prometheus container requests 500m CPU and 4Gi of memory. The config-reloader sidecar
requests 100m CPU and 100Mi of memory. Each memory request equals its limit, so the pod
lands in the Guaranteed QoS class for memory. Neither container declares a CPU limit.
The prometheus container tracks the number of series in the cluster, so 4Gi is a starting
point. Raise it from the memory that the container actually uses.

To set the storage class or change a value, write a patch on the Prometheus named `k8s`.
List it under `patches:`. Keep `stack` under `resources:`, because a patch with no target
fails the build. This patch sets the storage class and raises the memory:

```yaml
# overlays/prom-instance.yaml
apiVersion: monitoring.coreos.com/v1
kind: Prometheus
metadata:
  name: k8s
spec:
  resources:
    requests:
      memory: 8Gi
    limits:
      memory: 8Gi
  storage:
    volumeClaimTemplate:
      spec:
        storageClassName: my-storage-class
```

Two alternatives exist. One is two replicas for high availability, where each replica
keeps its own copy on its own volume and Alertmanager deduplicates the alerts. The other
is remote write to a long term store, such as Thanos or Mimir, where local retention drops
to a few hours. This release ships no example for either one yet.

## Scrape Classes

The instance uses scrape classes to manage the `cluster` label consistently.

### Default Scrape Class

If the scraped metric does not already carry a `cluster` label, this adds `cluster="local"`:

```yaml
scrapeClasses:
  - name: default-cluster
    default: true
    relabelings:
      - action: replace
        targetLabel: cluster
        replacement: "local"
        regex: ^$
        sourceLabels: [cluster]
```

### CNPG Scrape Class

Sets `cluster` from the pod label `cnpg.io/cluster`, so each PostgreSQL cluster is identified by its actual name instead of `"local"`:

```yaml
  - name: cnpg
    relabelings:
      - sourceLabels: [__meta_kubernetes_pod_label_cnpg_io_cluster]
        targetLabel: cluster
        action: replace
```

The CNPG instance PodMonitor sets `scrapeClass: cnpg`. The CNPG operator PodMonitor uses the default scrape class.

## Dashboard Sources

| File | Source |
|------|--------|
| `grafana-db-prometheus.yaml` | [Grafana.com dashboard 19105](https://grafana.com/grafana/dashboards/19105) |

## RBAC References

- [Prometheus RBAC setup](https://raw.githubusercontent.com/prometheus/prometheus/refs/heads/main/documentation/examples/rbac-setup.yml)
- [Prometheus Operator RBAC](https://prometheus-operator.dev/docs/platform/rbac/)
- [kube-prometheus ClusterRole examples](https://github.com/prometheus-operator/kube-prometheus/tree/main/manifests)
- [Prometheus storage](https://prometheus.io/docs/prometheus/latest/storage/)
