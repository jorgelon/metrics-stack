# Kube State Metrics

Hand-crafted manifests for kube-state-metrics. It generates Prometheus metrics from the state of Kubernetes objects.

## How to deploy

This directory is a plain kustomization. It renders into the `monitoring` namespace.
List it under `resources:`. Read [DEPLOYING.md](../../../DEPLOYING.md) for the full
walkthrough. The `stack` path already brings this directory in. Reference it alone only
to deploy this part without the rest.

```yaml
resources:
  - <release>/stack/kube-state-metrics
```

## Components

| File                            | Description                             |
|---------------------------------|-----------------------------------------|
| `k8s-deploy-kube-state-metrics.yaml` | Deployment                         |
| `k8s-sa-kube-state-metrics.yaml`     | ServiceAccount                     |
| `k8s-cr-kube-state-metrics.yaml`     | ClusterRole with resource permissions |
| `k8s-crb-kube-state-metrics.yaml`    | ClusterRoleBinding                 |
| `k8s-svc-kube-state-metrics.yaml`    | Service                            |
| `prom-sm-kube-state-metrics.yaml`    | ServiceMonitor                     |
| `prom-rule-kube-state-metrics.yaml`  | PrometheusRule alerts              |

## Extending RBAC for Custom Resources

To add metrics for custom resources, for example Gateway API, list the app directory under `components:` of your root kustomization, not under `resources:`. Read [manifests/apps/gateway-api/](../../apps/gateway-api/). It is a kustomize component that patches this ClusterRole and Deployment. So it works together with the whole `stack/` kustomization and does not replace this directory.

## Upgrading

The `images:` entry of `kustomization.yaml` selects the kube-state-metrics version.
The files of this directory follow the upstream standard example of that version.

When you change the image tag, follow these steps:

1. Open `examples/standard` of the upstream repository at the new tag.
2. Compare `cluster-role.yaml` with `k8s-cr-kube-state-metrics.yaml`.
3. Add every new resource to the ClusterRole.

A newer version can watch new resource kinds by default. If the ClusterRole does not allow them, kube-state-metrics logs a `forbidden` error on every retry and drops the metrics of those kinds.

Keep the Deployment selector `app: kube-state-metrics`. The selector of a Deployment cannot change after it is created.

## References

- [kube-state-metrics](https://github.com/kubernetes/kube-state-metrics)
- [Standard example manifests](https://github.com/kubernetes/kube-state-metrics/tree/main/examples/standard)
- [Custom Resource State Metrics](https://github.com/kubernetes/kube-state-metrics/blob/main/docs/metrics/extend/customresourcestate-metrics.md)
