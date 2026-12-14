---
name: verify-release
description: Make sure that a deployed metrics-stack release works on a live cluster. It reads the consumer deploy path to find the release tag and the deployed pieces, then inspects the stack components with read-only kubectl commands. It reads their logs, the operator resource status and the Prometheus API. Use when the user asks to verify, check or smoke-test a metrics-stack deployment or release. Needs a working KUBECONFIG.
argument-hint: <deploy-path> [log-window, default 24h]
allowed-tools: Bash(kubectl get:*), Bash(kubectl describe:*), Bash(kubectl logs:*), Bash(kubectl top:*), Bash(kubectl kustomize:*), Bash(kubectl version:*), Bash(kubectl auth can-i:*), Read, Grep, Glob
---

# Verify a deployed metrics-stack release

Arguments: `$ARGUMENTS`

- The first argument is the deploy path. It is the consumer folder that holds the root `kustomization.yaml`, for example `<repo>/clusters/<cluster>/metrics-stack/kustomize-stack`.
- The second argument is the log window, in the format of `kubectl logs --since`. The default is `24h`.

If the deploy path is missing, ask the user for it and stop.

## Rules

- Use read-only commands only: `kubectl get`, `kubectl describe`, `kubectl logs`, `kubectl top`, `kubectl kustomize`, `kubectl auth can-i` and `kubectl get --raw` with a GET path.
- Never run `apply`, `create`, `delete`, `patch`, `edit`, `scale`, `rollout restart`, `port-forward` or `exec`.
- Deployment is GitOps. Describe a fix as a change to a file in the deploy path or in this repository, never as a command.
- Save rendered output and logs in the session scratchpad directory, never in this repository or in the deploy path.
- Do not copy secrets, tokens, hostnames or IP addresses from the cluster into this repository. This repository is public.

## Step 1: preconditions

Stop with a clear message if one of these fails.

1. Make sure that `$KUBECONFIG` is set and that the file exists.
2. Run `kubectl version` and `kubectl get --raw /readyz`. Both must succeed.
3. Make sure that the deploy path exists and holds `kustomization.yaml`.

## Step 2: read the deploy path

Read the root `kustomization.yaml` of the deploy path.

1. Find the tag in two places: the `app.kubernetes.io/version` label under `labels:`, and the `<tag>/stack` entry under `resources:`.
2. Make sure that both values are equal and that the folder `<deploy-path>/<tag>` exists. If not, the tag check is FAIL.
3. Find the instance name in the `app.kubernetes.io/instance` label.
4. List the entries of `resources:`, `components:` and `patches:`. The report names the stack, the apps, the addons, the components and the patches that the consumer deploys.
5. Render the deploy path once:

   ```bash
   kubectl kustomize <deploy-path> > <scratchpad>/rendered.yaml
   ```

   If the render fails, report the error and continue with the live checks only.

6. From the render, list the expected stack workloads with namespace and images. Take every Deployment, DaemonSet, `Prometheus`, `Alertmanager` and `Grafana` object. Do not hardcode the names, because a consumer can patch them.

The stack of this repository ships these workloads. Use the list to make sure that the render is complete.

| Component | Kind | Namespace | Containers |
| --- | --- | --- | --- |
| prometheus-operator | Deployment | monitoring | prometheus-operator |
| grafana-operator | Deployment | monitoring | manager |
| kube-state-metrics | Deployment | monitoring | kube-state-metrics |
| node-exporter | DaemonSet | monitoring | node-exporter, kube-rbac-proxy |
| metrics-server | Deployment | kube-system | metrics-server |
| Prometheus `k8s` | StatefulSet `prometheus-k8s` from the operator | monitoring | prometheus, config-reloader |
| Alertmanager `k8s-alertmanager` | StatefulSet `alertmanager-k8s-alertmanager` from the operator | monitoring | alertmanager, config-reloader |
| Grafana `grafana-k8s` | Deployment from the Grafana Operator | monitoring | grafana |

Read the container names from the live pods. The table can be out of date.

The `monitoring` namespace also holds pods of addons and apps, for example karma and x509-certificate-exporter. Check them with the same steps, and report them as addon or app rows, apart from the stack rows.

Use these rules for the commands of the next steps:

- Always write the full resource name `grafanas.grafana.integreatly.org`. The short name `grafana` can match another kind, for example the External Secrets generator `grafanas.generators.external-secrets.io`.
- Find the pods of a workload with the selector of that workload, not with a fixed label. For example, the metrics-server pods use `k8s-app=metrics-server`, not `app.kubernetes.io/name`. Read the selector with `kubectl get deploy <name> -n <namespace> -o jsonpath='{.spec.selector.matchLabels}'`.

## Step 3: release tag match

1. Read the labels of the live `Prometheus`, `Alertmanager` and `Grafana` objects, and of the stack Deployments and DaemonSets:

   ```bash
   kubectl get prometheuses.monitoring.coreos.com,alertmanagers.monitoring.coreos.com,grafanas.grafana.integreatly.org -n monitoring -o jsonpath='{range .items[*]}{.kind}/{.metadata.name}{"\t"}{.metadata.labels.app\.kubernetes\.io/version}{"\t"}{.metadata.labels.app\.kubernetes\.io/instance}{"\n"}{end}'
   ```

2. Make sure that `app.kubernetes.io/version` equals the tag and that `app.kubernetes.io/instance` equals the instance name.
3. Compare the live container images with the rendered images:

   ```bash
   kubectl get deploy,ds -n monitoring -o jsonpath='{range .items[*]}{.kind}/{.metadata.name}{"\t"}{.spec.template.spec.containers[*].image}{"\n"}{end}'
   kubectl get deploy -n kube-system -l app.kubernetes.io/name=metrics-server -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.template.spec.containers[*].image}{"\n"}{end}'
   ```

4. Compare `spec.version` or `spec.image` of the live `Prometheus` and `Alertmanager` with the render. Compare the Grafana image of the live `Grafana` object with the render.

A mismatch means one of two things. The cluster runs another release, or the kubeconfig points at another cluster. Report which values differ.

## Step 4: workload health

1. Deployments, DaemonSets and StatefulSets in `monitoring`, and the metrics-server Deployment in `kube-system`: the ready count must equal the desired count.
2. Pods in `monitoring` and the metrics-server pods (found with the selector of the metrics-server Deployment): report the phase, the restart count and the last termination reason, for example `OOMKilled` or `Error`.

   ```bash
   kubectl get pods -n monitoring -o wide
   kubectl get pods -n monitoring -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{range .status.containerStatuses[*]}{.name}={.restartCount}:{.lastState.terminated.reason} {end}{"\n"}{end}'
   ```

3. PersistentVolumeClaims in `monitoring` must be `Bound`. A `Pending` claim usually means a missing or wrong `storageClassName` patch in the deploy path.
4. Warning events:

   ```bash
   kubectl get events -n monitoring --field-selector type=Warning --sort-by=.lastTimestamp
   kubectl get events -n kube-system --field-selector type=Warning --sort-by=.lastTimestamp
   ```

   In `kube-system`, keep only the events of metrics-server.

## Step 5: operator resource status

1. `Prometheus` and `Alertmanager`: the conditions `Available` and `Reconciled` under `status.conditions` must be `True`. `status.availableReplicas` must equal `spec.replicas`.
2. `grafanas.grafana.integreatly.org`: read `status.stage` and `status.stageStatus`. The stage must be `complete` and the stage status must be `success`.
3. `GrafanaDashboard` and `GrafanaDatasource`: first read one object with `-o yaml`, because the status fields differ between Grafana Operator versions. Then list every object with a failed condition or no sync condition.
4. `PrometheusRule`, `ServiceMonitor`, `PodMonitor`, `Probe`, `GrafanaDashboard`, `GrafanaDatasource` and `AlertmanagerConfig`: list the live objects with the label `app.kubernetes.io/part-of=metrics-stack` in all namespaces. Compare them by kind, namespace and name with the render, not only by count.
   - An object in the render but not on the cluster means that the sync is incomplete. Report it as FAIL.
   - An object on the cluster but not in the render is a leftover. Report it as WARN, with its `app.kubernetes.io/version` label and its `argocd.argoproj.io/tracking-id` annotation. If the tracking ID names the ArgoCD Application of this deploy path, ArgoCD did not prune the object. If the tracking ID names another Application, the object belongs to that Application and is not a problem.

## Step 6: logs

For each container of each stack pod, read the logs of the log window:

```bash
kubectl logs -n <namespace> <pod> -c <container> --since=<window> --timestamps > <scratchpad>/logs/<pod>_<container>.log
```

The `--timestamps` flag adds a time stamp to every line, also for applications that log none. Use these time stamps to find the first and the last line of each group.

If a container has restarts, also save the log of the previous container with `--previous`.

Find the metrics-server pods with the selector of the metrics-server Deployment.

Read every pod of node-exporter, because each node can fail on its own.

Search the saved logs for these patterns, case-insensitive:

- `level=error`, `level=warn`, `lvl=eror`, `lvl=warn`, `"level":"error"`, `"level":"warn"`
- `panic`, `fatal`, `failed`, `error`
- `permission denied`, `forbidden`, `unauthorized`, `x509`, `connection refused`, `deadline exceeded`

Group lines that differ only by time stamps, IDs, IP addresses or object names, and count each group. Report the top groups for each component, with the time of the first and the last line.

Rate the findings:

- FAIL: an error that repeats until the end of the window, a panic, a crash loop, or a `forbidden` error that blocks reconciliation.
- WARN: errors that stopped before the end of the window, and repeated warnings.
- INFO: one startup error before the pod became ready, and a single watch error that does not repeat.

## Step 7: Prometheus API health

Run `kubectl auth can-i get services/proxy -n monitoring`. If the answer is `no`, skip this step and say so in the report.

Read the Prometheus API through the API server proxy. The base path is:

```text
/api/v1/namespaces/monitoring/services/prometheus-operated:9090/proxy
```

1. Targets: `kubectl get --raw "<base>/api/v1/targets?state=active"`. List the targets with `health` not equal to `up`, grouped by `scrapePool`, with `lastError`.
2. Rules: `kubectl get --raw "<base>/api/v1/rules"`. List the groups and the rules with a `lastError`, or with `health` not equal to `ok`.
3. Alerts: `kubectl get --raw "<base>/api/v1/alerts"`. List the firing alerts, grouped by alert name and severity, with a count. For each group, say whether a stack rule or an app rule sends it. Ignore `Watchdog` and `InfoInhibitor` in the list of problems. The stack ships no `Watchdog` rule, so do not expect that alert. If a `Watchdog` rule exists, it must fire.
4. Configuration reload: `kubectl get --raw "<base>/api/v1/status/runtimeinfo"`. The field `reloadConfigSuccess` must be `true`. Also report `lastConfigTime`. Do not use the metric `prometheus_config_last_reload_successful`, because the stack does not scrape Prometheus itself and the query returns no data.
5. Alertmanager discovery: `kubectl get --raw "<base>/api/v1/alertmanagers"`. The active list must hold at least one Alertmanager.
6. Alertmanager status: `kubectl get --raw "/api/v1/namespaces/monitoring/services/alertmanager-operated:9093/proxy/api/v2/status"`. The call must succeed and show a cluster status of `ready`, or no peers for a single replica.
7. metrics-server: `kubectl top nodes` must return a value for every node.

If the `prometheus-operated` or `alertmanager-operated` Service has another name in the render, use that name.

## Step 8: report

Write the report in the chat. Do not write a file to the repository.

1. A header line with the deploy path, the tag, the instance name, the log window and the kubeconfig context name.
2. One table with the columns component, status and evidence. The status is OK, WARN or FAIL. Give one row to each component of step 2, plus the rows tag match, leftover objects, Prometheus targets, Prometheus rules and firing alerts. Add one row for each addon or app pod in `monitoring`.
3. The top log findings, with counts, for each component that is not OK.
4. The down targets and the firing alerts.
5. For each FAIL, the likely cause and the file to change. The file is in the deploy path, for example an overlay or an `instance/` manifest, or in this repository under `manifests/`.
6. The scratchpad path of the rendered manifests and the saved logs.
