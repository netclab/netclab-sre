# netclab-sre

SRE for automation built with netclab.

netclab-sre measures the automation, not the network. It answers two questions: does the
router hold what an object declares, and when it does not, how soon it holds it again.

It does not say whether the network works, for example whether a tunnel is up. Some
objects report this operational state, as TunnelInterface does in `status.oper`. It is
meant for automation that waits for it before its next step; neither `intent_held` nor
the SLI uses it.

## Terms

- **Intent**: the `spec` of an object.
- **Change**: the creation of an object, or a change of its spec. Kubernetes raises
  `metadata.generation` by one with every change of the spec and never lowers it.
- **Confirmation**: a GET that found the current spec on the router, with no field that
  differs (drift) and, in Replace, nothing beyond the spec (extra). The object keeps the
  last one in `status.confirmed`: its generation and its time.
- **Revert**: a write that put back a change made by hand on the router, kept in
  `status.reverted`.
- **Timeslice**: 30 s, one evaluation of the rules: good when `intent_held` (below) is 1
  in it, bad when it is 0.
- **Time to restore**: the longest run of bad timeslices allowed: four, 120 s.

## What is measured

Prometheus recording rules in `<package>/rules/`, over the status of the objects that
kube-state-metrics exports. Today TunnelInterface of configuration-iosxe v0.5.0 or later,
the only kind with `status.confirmed`, in Merge and Replace. Another kind joins once its
package adds `status.confirmed`.

| Recorded series | 1 for a timeslice when |
|-----------------|------------------------|
| `intent_held` | Ready is True, the last confirmation is of the current generation and less than 120 s old, and no revert has followed it |
| `overdue` | this timeslice and the four before it are bad |

Otherwise both are 0. `overdue` needs five timeslices in a row, so it has no value for two
minutes after a gap in the metrics, nor for an object younger than 600 s, whose creation
waits on the objects it depends on.

Ready alone follows a write; a confirmation follows a read of the router. 120 s is two polls
at provider-http's default `--poll=1m`. `intent_held` covers only what the object declares:
it says nothing of changes on the router since the last confirmation. Observe writes
nothing, so it has no part in `intent_held`. The Synced condition of the object is not
used: it says whether Crossplane reconciled the object, not whether provider-http's write
to the router succeeded, and a write or read that fails leaves no fresh confirmation, so
`intent_held` falls anyway.

## SLI

`intent_held` is not an SLI: it judges one timeslice. The SLI is the share of timeslices
that are not overdue, over a window:

```
SLI = 1 - avg_over_time(overdue[<window>])
```

A change confirmed by the next GET takes two or three bad timeslices; one GET lost after
it, four or five. A timeslice with no `overdue` is not counted.

## SLO

An SLO is a target for the SLI over a window. None is set yet. An example, with values for
illustration only:

```
SLO: SLI >= 99.5 % over 28 days
```

The error budget is what may go wrong without missing the target. For one object, 0.5 % of
28 days is about 3.4 hours of timeslices past the time to restore: one router unreachable
for three hours, or about 67 runs of five minutes, each costing three minutes beyond its
first two. Changes confirmed within the time to restore, and reverts confirmed within it,
cost nothing. Open: the values, and whether a target holds per object, per device, per
namespace or for all of them together.

## Quick start

A cluster with configuration-iosxe v0.5.0 or later and its objects, Helm, and a clone of this
repository. kube-state-metrics with the monitors, and Prometheus with the rules:

```bash
kubectl create namespace monitoring
kubectl -n monitoring create configmap netclab-sre \
  --from-file=config.yaml=iosxe/metrics/tunnelinterface.yaml
kubectl -n monitoring create configmap netclab-sre-rules \
  --from-file=iosxe/rules/tunnelinterface.yaml
helm install ksm oci://ghcr.io/prometheus-community/charts/kube-state-metrics \
  -n monitoring -f kube-state-metrics.yaml --wait
helm install prometheus oci://ghcr.io/prometheus-community/charts/prometheus \
  -n monitoring -f prometheus.yaml --wait
```

After five timeslices, `overdue` of each object older than 600 s:

```bash
kubectl -n monitoring port-forward svc/prometheus-server 9090:80 &
curl -s -G --data-urlencode 'query=netclab_iosxe_tunnelinterface:overdue' \
  localhost:9090/api/v1/query | jq -r '.data.result[] | "\(.metric.name) \(.value[1])"'
```

```console
r3--tunnel0--d311cfe5 0
r1--tunnel0--d311cfe5 0
```

With kube-prometheus-stack, the groups of a rules file go into a PrometheusRule as they are.

## Layout

- `<package>/metrics/`: kube-state-metrics Custom Resource State monitors, which turn the
  status of the objects into metrics.
- `<package>/rules/`: Prometheus recording rules, with their promtool tests.
- `kube-state-metrics.yaml`: values for the kube-state-metrics chart, which reads the
  monitors from the ConfigMap `netclab-sre`.
- `prometheus.yaml`: values for the prometheus chart, which reads the rules from the
  ConfigMap `netclab-sre-rules`.
