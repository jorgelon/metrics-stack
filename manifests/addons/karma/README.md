# Karma

Karma is a multi-Alertmanager dashboard for browsing and filtering alerts.

## How to deploy

This directory is a plain kustomization. It renders into the `monitoring` namespace.
List it under `resources:`. Read [DEPLOYING.md](../../../DEPLOYING.md) for the full
walkthrough. It reads the `karma-config-static` ConfigMap of the release, and an optional
`karma-config` ConfigMap that you build from the example.

```yaml
resources:
  - <release>/addons/karma
```

## Files

| File                    | Description       |
|-------------------------|-------------------|
| `k8s-cm-karma-config-static.yaml` | ConfigMap `karma-config-static` with the fixed default settings |
| `k8s-deploy-karma.yaml` | Karma Deployment  |
| `k8s-svc-karma.yaml`    | Karma Service     |

## Examples

`examples/` holds manifests to copy into your own source. The directory carries no
`kustomization.yaml`, so the release never renders it. Copy each file into your
`instance/` folder and list the copy under `resources:`.

| File | What it does | Copy into | List under |
|---|---|---|---|
| `gapi-httproute.yaml` | Exposes Karma through a Gateway API gateway | `instance/` | `resources:` |
| `k8s-cm-karma-config.yaml` | Opens Karma on the active alerts that go to Microsoft Teams | `instance/` | `resources:` |

### The route

`gapi-httproute.yaml` sends every path of one hostname to the `karma` Service on port
8080. Replace four values:

| Field | Value |
|---|---|
| `parentRefs[0].name` | the name of your Gateway |
| `parentRefs[0].namespace` | the namespace of that Gateway |
| `parentRefs[0].sectionName` | the listener on that Gateway |
| `hostnames[0]` | the public hostname of Karma |

You need the Gateway API CRDs and a controller that implements them. You also need a
`Gateway` with a listener that accepts your hostname, and DNS that points at that gateway.

Karma has no authentication of its own. It shows every firing alert to anyone who reaches
it, and it can silence alerts. Put it behind a gateway that authenticates, or keep the
hostname on an internal listener.

### The configuration

`k8s-cm-karma-config.yaml` is a `ConfigMap` named `karma-config`. It holds the filters
that Karma applies at the moment someone opens the page. A viewer can still clear them.
The Karma Deployment already reads this ConfigMap with `envFrom`, marked optional, so the
copy under `resources:` is enough.

The example keeps the active alerts that reached the Microsoft Teams receiver:

```text
FILTERS_DEFAULT: "@state=active @receiver=monitoring/teams/teams"
```

`@state=active` hides the alerts that already resolved. `@receiver` keeps the alerts of
one receiver only, addressed as `<namespace>/<AlertmanagerConfig>/<receiver>`.

`monitoring/teams/teams` is the receiver that `stack/alertmanager/msteams` creates. If you
copied `stack/alertmanager/examples/prom-amc-smtp.yaml` instead, the value is
`monitoring/smtp/smtp`. If no receiver matches, Karma opens on an empty page and shows no
error.

## Configuration

Karma connects to the Alertmanager instance in the `monitoring` namespace on its own. The
base creates no route, so copy the example above, or write your own Ingress.

Karma reads its settings from two ConfigMaps:

| ConfigMap | Owner | Required | Format | Holds |
|---|---|---|---|---|
| `karma-config-static` | the release | yes | the file `karma.yaml`, mounted at `/etc/karma` | fixed default settings |
| `karma-config` | the consumer | no | environment variables, loaded with `envFrom` | the settings of one instance |

Karma reads the file first and the environment variables after it. So a key in
`karma-config` overrides the same key in `karma-config-static`. Some settings are lists,
for example `history.rewrite`. Karma reads lists only from the file, so they go into
`karma-config-static`. To change one of them, patch `karma-config-static` from your own
kustomization.

The Deployment carries a Stakater Reloader annotation for both ConfigMaps. If Reloader
runs in the cluster, a change to either ConfigMap restarts Karma.

### Alert history

Karma shows how often an alert fired in the last 24 hours. It queries the Prometheus
server at the address in the source link of the alert. Prometheus `k8s` sets no
`externalUrl`, so that address is the pod hostname, for example
`http://prometheus-k8s-0:9090`. Karma cannot resolve that name and logs
`History query failed`.

`karma-config-static` holds a `history.rewrite` rule. The rule sends these queries to the
`prometheus-operated` Service in the `monitoring` namespace.

If you set `spec.externalUrl` on Prometheus `k8s`, the source links use that address
instead and the rule matches nothing. Then Karma must reach the external address, or you
add a rule for it in a patch on `karma-config-static`.

## References

- [Karma](https://github.com/prymitive/karma)
- [Karma configuration options](https://github.com/prymitive/karma/blob/main/docs/CONFIGURATION.md)
