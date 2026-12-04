# netclab-sre

SRE for the automation of network configuration managed with netclab.

netclab-sre measures the automation, not the network. Its SLIs answer two questions:
whether the configuration on the router conforms to the intent, and how quickly the
automation makes it conform. They do not answer whether that configuration delivers the
service. The Ready condition of a TunnelInterface object, which says that the configuration
on the router conforms to the intent, can be True while the tunnel is down, since a
conforming configuration brings no tunnel up when the far end, the underlay or the intent
itself is wrong. Ready does not wait on the tunnel's operational state, and the SLIs do not
read it. `status.oper` serves automation built on the object, as the go or no-go of its
next step, such as a key rotation that moves to the next tunnel only once the last one is
up; where a step waits on it, the delay of `status.oper` counts in how quickly that
automation works.

## SLIs

Continuous, from the status through kube-state-metrics, as recording rules in
`<package>/rules/`. One SLI, on configuration-iosxe v0.5.0 or later, which has
`status.confirmed`:

| SLI | Good while | Objects |
|-----|------------|---------|
| `intent_held` | Ready is True, the last GET found the current generation of the spec on the router (`status.confirmed`) less than 120 s ago, and no write has put a change by hand back since that GET | Merge, Replace |

Ready alone follows a write; `status.confirmed` follows a read of the router. 120 s is two
polls at provider-http's default `--poll=1m`. Observe writes nothing, so it has no part in
`intent_held`. Synced is no SLI: it misses the provider's errors, and every failure lowers
`intent_held` anyway.

Measured in experiments, where the start is the change the experiment makes:

| Measure | From | To |
|---------|------|----|
| Apply | a change of the spec | `status.confirmed` for its generation |
| Restore | a change by hand on the router, in Merge or Replace | `status.reverted.time` |
| Detect | a change by hand on the router, in Observe or Merge | the field in `status.drift` or `status.extra` |
| Status lag | a change of state on the router | the same state in `status.oper` |
