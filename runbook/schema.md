# Runbook schema

Sep 28, 2026 · @Simone Bernardello

## Structure of a runbook

A runbook authorizes a single action on a set of clusters and resources, with limits and approval rules fixed in advance; anything not declared is forbidden.

The format follows Kubernetes resources (`apiVersion`, `kind`, `metadata`, `spec`), so whoever writes it finds a familiar structure, and in the future it can become a CRD without changes.

```yaml
apiVersion: thumbops.mobiletechnologies.cloud/v1
kind: Runbook
metadata:
  name: payments-api-restart
  description: Restart payments-api when its pods crash
  owner: team-payments
spec:
  alerts:
    - match: { alertname: KubePodCrashLooping, namespace: payments }
  target:
    clusters:
      matchLabels: { env: prod }
    namespace: payments
    deployment: payments-api
  action:
    type: rollout-restart
  approval: two-person
  cooldown: 10m
```

A file contains a single runbook. A typical repository has one directory per team (`runbooks/payments/`, `runbooks/platform/`), and the `owner` field makes explicit who is responsible for it.

## Fields

`metadata.name`, `spec.target.clusters`, `spec.action` and `spec.approval` are required; any field not listed here makes the runbook invalid.

| Field | Required | Allowed values |
| --- | --- | --- |
| `metadata.name` | Yes | Lowercase DNS name, max 63 characters, unique in the repository |
| `metadata.description` | No | Text, max 200 characters; shown in the app |
| `metadata.owner` | No | Responsible team or person |
| `spec.alerts[].match` | No | Alert labels to match (e.g. `alertname`, `namespace`); max 20 rules. Without alerts, the runbook is available only from the dashboard |
| `spec.target.clusters.matchLabels` | Yes | Labels of the registered clusters (e.g. `env: prod`) |
| `spec.target.namespace` | For restart and scale | Namespace name |
| `spec.target.deployment` | For restart and scale, one of the three | Deployment name |
| `spec.target.statefulset` | For restart and scale, one of the three | StatefulSet name |
| `spec.target.daemonset` | For restart only, one of the three | DaemonSet name (a DaemonSet has no replica count, so it cannot be scaled) |
| `spec.target.nodes.matchLabels` | For cordon, uncordon, drain | Labels of the nodes the action is allowed on |
| `spec.action.type` | Yes | `rollout-restart`, `scale`, `cordon`, `uncordon`, `drain` |
| `spec.action.params` | For scale; optional for drain | Scale: `min` and `max` replicas (0–1000). Drain: `timeoutSeconds` (30–3600, default 600), `deleteEmptyDirData` (default false) |
| `spec.approval` | Yes | `single` or `two-person` |
| `spec.cooldown` | No | Duration such as `30s`, `10m`, `1h`; minimum 1 minute. Minimum time between two runs of this runbook on the same target (see **Cooldown**) |

Restart and scale act on exactly one workload in `namespace`: a Deployment, a StatefulSet or a DaemonSet (restart only). The cluster's local policy allows Deployments only unless its team adds the other kinds.

For scale the user picks the number of replicas in the app, but only between `min` and `max`. For drain, `deleteEmptyDirData` is false by default because deleting `emptyDir` volumes can lose temporary data.

### Cooldown

The cooldown keeps a runbook from being run again on the same target too soon, for example while a restart is still rolling out. The backend enforces it when an action is approved; the agent does not know about it.

- **Scope.** A cooldown applies to one cluster, one runbook and one target. The runbook is identified by its `metadata.name`, not by the Git commit, so editing the file does not reset a running cooldown. The target is the workload with its kind (a Deployment, a StatefulSet and a DaemonSet with the same name are different targets) or the node. Two different runbooks on the same workload have independent cooldowns, and so do the same runbook on two clusters or on two nodes.
- **Start.** The cooldown starts when the action is approved and queued for the agent, and ends at approval time plus `cooldown`. Until then, a new action of the same runbook on the same target is refused, and the refusal says when it will be allowed again.
- **Outcomes.** Only actions that may have touched the cluster keep the cooldown: `succeeded`, `failed`, and `expired` or `cancelled` after the agent claimed them. An action that never touched the cluster releases it at once: `expired` without a claim (for example while the agent was offline), `cancelled` before the claim, and `rejected` by the agent's local policy. This way the on-call can retry right away when the agent was down, without waiting for a cooldown that protected nothing.

A runbook without `cooldown` has no cooldown.

## Validation rules

Validation has two levels: a JSON Schema (draft 2020-12) for structure and values, and a few semantic checks in code for the rules the schema does not express well.

**In the schema:**

- No additional fields anywhere, so a runbook cannot contain unexpected commands or parameters.
- The action schema is chosen based on `type`, so the error names the wrong field instead of a generic "no schema matches".
- Consistency between action and target: restart and scale require `namespace` and exactly one of `deployment`, `statefulset`, `daemonset`, and forbid `nodes`; scale forbids `daemonset`; cordon, uncordon and drain require `nodes` and forbid `namespace` and the workload fields.
- Names and labels follow the Kubernetes rules (DNS names, label keys and values).

**Semantic checks:**

- In `scale`, `min` cannot exceed `max`.
- `cooldown` cannot be less than 1 minute.
- `metadata.name` must be unique across all the files validated together.

Cases used to test the schema, all rejected with the error shown:

| Case | Error returned |
| --- | --- |
| `command` field added to a rollout-restart | `spec.action`: additional field not allowed (`command`) |
| `delete-namespace` action | `spec.action.type`: value not among the allowed ones |
| Scale on `nodes` instead of a deployment | `spec.target`: `namespace` and a workload missing, `nodes` not allowed |
| Scale on a DaemonSet | `spec.target`: `daemonset` not allowed |
| Restart naming a Deployment and a StatefulSet | `spec.target`: more than one workload |
| Drain on a namespace | `spec.target`: `nodes` missing, `namespace` not allowed |
| Scale with `min: 8`, `max: 3` and cooldown `10s` | Min greater than max; cooldown below the minimum |
| Name `Payments_API` and approval `always` | Invalid name; approval not among the allowed ones |
| Two files with the same `metadata.name` | Name already used in the first file |

Five valid runbooks (restart with two-person approval, scale with limits, restart of a DaemonSet, scale of a StatefulSet, drain on staging nodes) pass without errors. The script exits with code 1 when at least one runbook is invalid, so it can simply be added to the pipeline.

## Where the checks happen

The same runbook is checked in three places, and each one blocks a different kind of error: none of the three trusts the previous one.

| Where | When | What it checks |
| --- | --- | --- |
| Repository CI | On every pull request | Schema and semantic checks; the merge is blocked if they fail |
| Backend | When syncing from the repository and on every request from the app | The schema again (an invalid runbook is discarded and reported); user-chosen parameters within the limits; the user's permissions on the cluster; cooldown |
| Agent | Before running | The cluster's local policy: action types, workload kinds, namespaces and limits allowed by the team that runs the cluster |

The backend uses the same `runbook.schema.json` file as the CI, so the rules cannot diverge. The schema has a versioned `$id` (`runbook-v1.json`): an incompatible change will require `apiVersion: .../v2`, and the backend will accept both versions during the transition.

## Open questions

- Are selectors more expressive than `matchLabels` needed (for example `matchExpressions` with `In` and `NotIn`)? For the MVP equality is enough.
- A runbook on several workloads (for example all those with a given label) instead of a single one: useful, but it widens the blast radius.
- Is there one runbook repository per organization or one per team? It changes how the backend handles duplicate names and edit permissions.
- Some schema messages are still technical (for example "should not be valid under"): the script could rewrite them into readable messages before showing them.
