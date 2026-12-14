# Node Exporter

Hand-crafted manifests for Prometheus Node Exporter. It collects hardware and operating system metrics of each node.

## How to deploy

This directory is a plain kustomization. It renders into the `monitoring` namespace.
List it under `resources:`. Read [DEPLOYING.md](../../../DEPLOYING.md) for the full
walkthrough. The `stack` path already brings this directory in. Reference it alone only
to deploy this part without the rest.

```yaml
resources:
  - <release>/stack/node-exporter
```

## Components

| File                               | Description                     |
|------------------------------------|---------------------------------|
| `k8s-ds-node-exporter.yaml`        | DaemonSet (runs on every node)  |
| `k8s-sa-node-exporter.yaml`        | ServiceAccount                  |
| `k8s-secret-node-exporter-sa-token.yaml` | ServiceAccount token      |
| `k8s-cr-node-exporter.yaml`        | ClusterRole                     |
| `k8s-crb-node-exporter.yaml`       | ClusterRoleBinding              |
| `k8s-svc-node-exporter.yaml`       | Service                         |
| `prom-sm-node-exporter.yaml`       | ServiceMonitor                  |
| `prom-rule-node-exporter.yaml`     | PrometheusRule alerts           |

## Ports and probes

The pod uses the host network, so each port opens on the node itself.

| Port | Container | Use |
| ---- | --------- | --- |
| `127.0.0.1:9100` | node-exporter | Metrics over plain HTTP, reachable only from the node |
| `9100` | kube-rbac-proxy | Metrics over TLS for Prometheus, with token authentication |
| `9101` | kube-rbac-proxy | `/healthz` over TLS, with no authentication |

The liveness and readiness probes of kube-rbac-proxy send an HTTPS `GET /healthz` to port 9101.
The kubelet does not make sure that the certificate is valid, so the self-signed certificate of kube-rbac-proxy works.

If you added `tcpSocket` probes to kube-rbac-proxy in your own overlay, remove them.
A strategic merge patch merges the probe objects, so a probe gets two handlers and the API server rejects the DaemonSet.
A `tcpSocket` probe on 9100 also closes the connection before the TLS handshake, and kube-rbac-proxy logs `TLS handshake error ... EOF` on every probe.

If port 9101 is in use on your nodes, patch the `--proxy-endpoints-port` argument and the `https-health` port with a JSON 6902 patch.

## References

- [Prometheus Node Exporter](https://github.com/prometheus/node_exporter)
- [kube-rbac-proxy](https://github.com/brancz/kube-rbac-proxy)
- [Node Exporter metrics](https://kubernetes.io/docs/reference/instrumentation/node-metrics/)
