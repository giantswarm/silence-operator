<div align="center">

  <img src="assets/silence-operator-logo.svg" alt="silence-operator logo" width="180" height="180">

  # silence-operator

  [![Go Reference](https://pkg.go.dev/badge/github.com/giantswarm/silence-operator.svg)](https://pkg.go.dev/github.com/giantswarm/silence-operator)
  [![CircleCI](https://circleci.com/gh/giantswarm/silence-operator.svg?&style=shield)](https://circleci.com/gh/giantswarm/silence-operator)
  [![GitHub stars](https://img.shields.io/github/stars/giantswarm/silence-operator?style=flat&logo=github)](https://github.com/giantswarm/silence-operator/stargazers)
  [![Docker Pulls](https://img.shields.io/docker/pulls/giantswarm/silence-operator?logo=docker)](https://hub.docker.com/r/giantswarm/silence-operator)
  [![Artifact Hub](https://img.shields.io/endpoint?url=https://artifacthub.io/badge/repository/silence-operator)](https://artifacthub.io/packages/helm/giantswarm-silence-operator/silence-operator)
  [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/giantswarm/silence-operator/badge)](https://scorecard.dev/viewer/?uri=github.com/giantswarm/silence-operator)

</div>

The Silence Operator automates the management of [Alertmanager](https://github.com/prometheus/alertmanager) [silences](https://prometheus.io/docs/alerting/latest/alertmanager/#silences) using Kubernetes Custom Resources. This allows you to define and manage silences declaratively, just like other Kubernetes objects, integrating them into your GitOps workflows.

![Silences as code, in five steps. 1: write a Silence manifest and commit it to Git. 2: apply it with GitOps or kubectl, and it becomes a Silence CR in a namespace of the Kubernetes cluster. 3: the silence-operator creates the silence in Alertmanager via the HTTP API. 4: Alertmanager holds the silence and mutes the matching alerts. 5: the on-call engineer gets no notification. The silence ends in one of two ways. When the end time passes, Alertmanager expires the silence by itself and the operator has nothing to do. When the manifest is removed, the Silence CR is deleted and the silence-operator deletes the Alertmanager silence. Either way, the alert notifies again.](docs/images/silences-as-code.png)

## Prerequisites

- Kubernetes 1.25+
- Helm 3.8+ for the OCI registry install (Helm 3.0+ is enough for the Helm repository install)

## Install

You can now install the chart using either of the following methods:

### Method 1: From OCI Registry (Recommended)

```console
helm install [RELEASE_NAME] oci://gsoci.azurecr.io/charts/giantswarm/silence-operator --version [VERSION]
```

### Method 2: From Helm Repository

```console
helm repo add giantswarm https://giantswarm.github.io/control-plane-catalog/
helm repo update
```

_See [`helm repo`](https://helm.sh/docs/helm/helm_repo/) for command documentation._

```console
helm install [RELEASE_NAME] giantswarm/silence-operator
```

You can customize the installation by providing your own values file or by overriding values on the command line. For example, to set the Alertmanager address and a silence selector:

```console
helm install [RELEASE_NAME] giantswarm/silence-operator \
  --set alertmanagerAddress="http://my-alertmanager:9093" \
  --set silenceSelector="environment=production" \
  --set namespaceSelector="team=platform"
```

_See [helm install](https://helm.sh/docs/helm/helm_install/) for command documentation._

## CRDs

CRDs are automatically created by this chart unless you set `crds.install: false` in its values.
If you need to manually deploy or update the CRDs, use the following commands:

```console
# For existing cluster-scoped silences (legacy)
kubectl apply --server-side -f https://raw.githubusercontent.com/giantswarm/silence-operator/refs/heads/main/config/crd/bases/monitoring.giantswarm.io_silences.yaml

# For new namespace-scoped silences (recommended)
kubectl apply --server-side -f https://raw.githubusercontent.com/giantswarm/silence-operator/refs/heads/main/config/crd/bases/observability.giantswarm.io_silences.yaml
```

**Note**: The operator supports both API versions for backward compatibility. New deployments should use the namespace-scoped `observability.giantswarm.io/v1alpha2` API. See [MIGRATION.md](MIGRATION.md) for migration guidance.

## Uninstall Helm Chart

```console
helm uninstall [RELEASE_NAME]
```

This removes all the Kubernetes components associated with the chart and deletes the release.

_See [helm uninstall](https://helm.sh/docs/helm/helm_uninstall/) for command documentation._

CRDs are not removed by default and should be manually cleaned up:

```console
# Remove legacy cluster-scoped CRD
kubectl delete crd silences.monitoring.giantswarm.io

# Remove namespace-scoped CRD
kubectl delete crd silences.observability.giantswarm.io
```

## Upgrading Chart

### OCI Registry Upgrade (Recommended)

```console
helm upgrade [RELEASE_NAME] oci://gsoci.azurecr.io/charts/giantswarm/silence-operator --version [VERSION]
```

### Helm Repository Upgrade

```console
helm upgrade [RELEASE_NAME] giantswarm/silence-operator
```

The chart updates both CRDs on upgrade.
Update the CRDs manually only when `crds.install` is `false`:

```console
# Update legacy cluster-scoped CRD (if using v1alpha1)
kubectl apply --server-side -f https://raw.githubusercontent.com/giantswarm/silence-operator/refs/heads/main/config/crd/bases/monitoring.giantswarm.io_silences.yaml

# Update namespace-scoped CRD (if using v1alpha2)
kubectl apply --server-side -f https://raw.githubusercontent.com/giantswarm/silence-operator/refs/heads/main/config/crd/bases/observability.giantswarm.io_silences.yaml
```

_See [helm upgrade](https://helm.sh/docs/helm/helm_upgrade/) for command documentation._

## Configuration

The silence-operator can be configured through Helm values to control which resources it processes:

### Silence Selector

Filter which `Silence` custom resources the operator processes based on their labels. This applies to both v1alpha1 and v1alpha2 APIs.

```yaml
# values.yaml
silenceSelector: "environment=production,tier=frontend"
```

**Examples:**
- `"environment=production"` - Only process silences with `environment=production` label
- `"team=platform,tier=monitoring"` - Only process silences with both labels
- `"environment in (production,staging)"` - Process silences with environment in the specified set
- `""` - Process all silence resources (default)

### Namespace Selector

The v2 controller reconciles only `Silence` CRs in namespaces that match this selector. This only applies to the namespace-scoped `observability.giantswarm.io/v1alpha2` API.

```yaml
# values.yaml
namespaceSelector: "environment=production"
```

**Examples:**
- `"environment=production"` - Only reconcile `Silence` CRs in namespaces labeled with `environment=production`
- `"team=platform,tier=monitoring"` - Only reconcile `Silence` CRs in namespaces with both labels
- `"team notin (test,staging)"` - Reconcile `Silence` CRs in all namespaces except those with specified team labels
- `""` - Reconcile `Silence` CRs in all namespaces (default)

**Note:** The namespace selector provides an additional layer of filtering for the v2 controller, allowing you to restrict monitoring to specific namespace subsets. The v1 controller continues to process all cluster-scoped v1alpha1 resources regardless of this setting.

### Silence Enforcement Rules

Enforcement rules let you **inject additional Alertmanager matchers** into silences based on the namespace they are created in. A common use case is lightweight multi-tenancy: by default a `Silence` created in one namespace can mute alerts belonging to _any_ namespace (a silence is just a set of Alertmanager matchers), so you may want to pin silences from certain namespaces to a specific scope.

This applies **only** to the namespace-scoped `observability.giantswarm.io/v1alpha2` API.

```yaml
# values.yaml
enforcementRules:
  # Optional: when set, an authoritative "<label>=<namespace>" matcher is
  # injected into every silence in a matching namespace, so it can only mute
  # alerts carrying that namespace label. When empty (the default), no namespace
  # matcher is added and only each rule's own matchers are injected.
  namespaceMatcherLabel: "namespace"
  # Rules are evaluated top-to-bottom; the first matching rule wins.
  rules:
    # For any namespace labeled tenant-isolation=enabled, just apply the
    # namespace scoping above (no extra matchers).
    - namespaceSelector:
        matchLabels:
          tenant-isolation: "enabled"
    # For platform-team namespaces, also pin a cluster_id matcher.
    - namespaceSelector:
        matchExpressions:
          - key: team
            operator: In
            values: [platform]
      matchers:
        - name: cluster_id
          value: prod
          matchType: "="   # one of =, !=, =~, !~ (default "=")
```

**How it works:**

- A rule applies if a namespace's labels match its `namespaceSelector`. If `rules` is empty, no enforcement is applied — this is the default.
- For a matching namespace, the rule's `matchers` are injected. Additionally, **if `namespaceMatcherLabel` is set**, an authoritative `<namespaceMatcherLabel>="<namespace>"` matcher is injected too. If it is empty (the default), no namespace matcher is added — Alertmanager has no notion of "namespace", so namespace scoping is strictly opt-in.
- Rules are evaluated **top-to-bottom, first-match-wins**: a namespace matching multiple rules gets only the first matching rule's matchers. Order your rules accordingly.
- Enforcement **only ever narrows a silence**: all user-supplied matchers are kept and the enforced matchers are appended. Alertmanager combines matchers with AND, so a user matcher that contradicts an enforced one on the same label (e.g. `cluster_id="staging"` with an enforced `cluster_id="prod"`) results in a silence that mutes nothing. When a user matcher uses the same label as an enforced matcher but differs from it, this is logged and a `MatcherOverridden` Kubernetes Event is emitted on the `Silence` resource.
- An **empty** `namespaceSelector` (`{}`) matches **all** namespaces (standard Kubernetes semantics). This is the way to apply a rule everywhere, but beware of accidentally leaving a selector empty — the operator logs a startup warning for any match-all rule. It also logs a startup warning for any rule that injects no matcher: a rule with no `matchers` while `namespaceMatcherLabel` is empty.

The [enforcement rules example](docs/enforcement-rules.md) shows three rules applied to one `Silence`.

**Caveats:**

- When `namespaceMatcherLabel` is set, alerts that carry **no** matching label (e.g. node- or cluster-level alerts without a `namespace` label) can no longer be silenced from a matching namespace, since the injected equality matcher will never match them. This is usually the desired isolation behavior.
- Enforcement is evaluated at **`Silence` reconcile time**. If a namespace's labels change so that it starts or stops matching a rule, existing `Silence` resources in that namespace are not re-evaluated until they themselves change (are updated or re-reconciled). Enforcement is therefore eventually consistent with respect to namespace label changes.
- This feature is orthogonal to [Mimir multi-tenancy](#mimir-multi-tenancy-configuration): enforcement rules scope _which alerts a silence can match_ via injected matchers, while Mimir tenancy routes silences to different Alertmanager tenants. They can be used together.

### Deployment Values

These Helm values configure the operator deployment:

| Value | Default | Description |
|-------|---------|-------------|
| `replicas` | `1` | Number of operator pods. |
| `extraArgs` | `[]` | Extra arguments passed to the operator container. |
| `podLabels` | `{}` | Extra labels added to the operator pod. |
| `podAnnotations` | `{}` | Extra annotations added to the operator pod. |
| `networkPolicy.enabled` | `true` | Creates a network policy for the operator. |
| `networkPolicy.flavor` | `"kubernetes"` | Network policy flavor: `kubernetes` or `cilium`. |
| `podMonitor.enabled` | `true` | Creates a `PodMonitor` CR for the operator. |

### Complete Configuration Example

```yaml
# values.yaml
alertmanagerAddress: "http://alertmanager.monitoring.svc.cluster.local:9093"
alertmanagerAuthentication: true
tenancy:
  enabled: true
  defaultTenant: "my-tenant"

# Only process silences for production workloads
silenceSelector: "environment=production"

# Only reconcile Silence CRs in namespaces managed by the platform team
namespaceSelector: "team=platform,environment in (production,staging)"
```

## Overview

### API Versions and Migration

The silence-operator supports two API versions:

- **`monitoring.giantswarm.io/v1alpha1`** - Legacy cluster-scoped API (deprecated)
- **`observability.giantswarm.io/v1alpha2`** - New namespace-scoped API (recommended)

**Migration Notice**: The v1alpha1 API is deprecated but remains fully supported for backward compatibility. New deployments should use the v1alpha2 API for better multi-tenancy and namespace isolation. Existing v1alpha1 silences continue to work unchanged. For migration guidance, see [MIGRATION.md](MIGRATION.md).

### Migration from v1alpha1 to v1alpha2

If you're currently using the cluster-scoped `monitoring.giantswarm.io/v1alpha1` API, we recommend migrating to the namespace-scoped `observability.giantswarm.io/v1alpha2` API for improved multi-tenancy and security isolation.

**Key differences in v1alpha2:**
- **Namespace-scoped**: Silences are scoped to specific namespaces instead of cluster-wide
- **New API group**: Uses `observability.giantswarm.io` instead of `monitoring.giantswarm.io`
- **Simplified matcher syntax**: Uses enum-based `matchType` field (`=`, `!=`, `=~`, `!~`) instead of boolean `isRegex`/`isEqual` fields
- **Scheduling fields**: `startsAt`, `endsAt`, and `duration` allow explicit silence windows; `duration` supports `w`/`d`/`h`/`m`/`s` units
- **Streamlined spec**: Removes legacy fields (`targetTags`, `owner`, `issue_url`, `postmortem_url`) for a cleaner API surface
- **Enhanced validation**: Includes stricter field validation and length limits for better error handling

**Migration steps:**
1. Deploy the new v1alpha2 CRD (both CRDs can coexist)
2. Create equivalent v1alpha2 Silence resources in appropriate namespaces
3. Verify the new silences are working correctly
4. Remove old v1alpha1 resources

For detailed migration instructions and examples, see [MIGRATION.md](MIGRATION.md).

### CustomResourceDefinition

The silence-operator monitors the Kubernetes API server for changes
to `Silence` objects and ensures that the current Alertmanager silences match these objects.
The Operator reconciles the `Silence` [Custom Resource Definition (CRD)][crd] which
supports two API versions:

- **v1alpha1** (legacy): [monitoring.giantswarm.io_silences.yaml](config/crd/bases/monitoring.giantswarm.io_silences.yaml)
- **v1alpha2** (recommended): [observability.giantswarm.io_silences.yaml](config/crd/bases/observability.giantswarm.io_silences.yaml)

Giant Swarm management clusters get both the v1alpha1 and the v1alpha2 CRD from the [management-cluster-bases](https://github.com/giantswarm/management-cluster-bases/blob/main/bases/crds/giantswarm/stages/testing/silence-operator/kustomization.yaml) repository.

[crd]: https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/

### How does it work

Deployment runs the Kubernetes controller, which reconciles `Silence` CRs.
The operator can be configured to only process `Silence` CRs that match a specific label selector. This is done by setting the `silenceSelector` value in the Helm chart (e.g., `silenceSelector: "team=alpha"`). If left empty or not provided, the operator will process all `Silence` CRs in the cluster.

**Filtering Options:**

The operator provides two filtering mechanisms:

1. **Silence Filtering (`silenceSelector`):** Filters which `Silence` CRs the operator processes based on their labels. This applies to both v1alpha1 and v1alpha2 APIs. Set via `silenceSelector` in the Helm chart (e.g., `silenceSelector: "team=alpha"`). If empty, all `Silence` CRs are processed.

2. **Namespace Filtering (`namespaceSelector`):** The v2 controller reconciles only `Silence` CRs in namespaces that match the selector. Only applies to the namespace-scoped v1alpha2 API. Set via `namespaceSelector` in the Helm chart (e.g., `namespaceSelector: "environment=production"`). If empty, the v2 controller reconciles `Silence` CRs in all namespaces.

The operator follows a layered architecture:

- **Entry Point** (`cmd/`): Holds `main.go`, which parses the flags and wires the controllers, the service and the Alertmanager client together
- **Controller Layer** (`internal/controller/`): Handles Kubernetes-specific concerns such as CR reconciliation and finalizers
- **Service Layer** (`pkg/service/`): Contains business logic for silence synchronization, including creation, updates, and deletion
- **Alertmanager Client** (`pkg/alertmanager/`): Provides interface and implementation for Alertmanager API interactions
- **Configuration** (`pkg/config/`): Holds the operator configuration and parses the silence and namespace selectors
- **Enforcement** (`pkg/enforce/`): Loads the enforcement rules and injects the enforced matchers into v1alpha2 silences
- **Tenancy** (`pkg/tenancy/`): Extracts the tenant of a `Silence` CR from its labels

This separation ensures clean code organization, improved testability, and easier maintenance.

Sample CR:

**v1alpha1 (legacy, cluster-scoped):**
```yaml
apiVersion: monitoring.giantswarm.io/v1alpha1
kind: Silence
metadata:
  name: test-silence1
spec:
  matchers:
  - name: cluster
    value: test
    isRegex: false
    isEqual: true
  - name: severity
    value: critical
    isRegex: false
    isEqual: true
  owner: example-user
  issue_url: https://github.com/example/issue/123
```

**v1alpha2 (recommended, namespace-scoped):**
```yaml
apiVersion: observability.giantswarm.io/v1alpha2
kind: Silence
metadata:
  name: test-silence1
  namespace: my-namespace
spec:
  matchers:
  - name: cluster
    value: test
    matchType: "="
  - name: severity
    value: critical
    matchType: "="
```

- `matchers` field corresponds to the Alertmanager silence `matchers` each of which consists of:
  - `name` - name of tag on an alert to match
  - `value` - fixed string or expression to match against the value of the tag named by `name` above on an alert
  - `matchType` - the type of matching to perform using Alertmanager operator symbols:
    - `"="` - exact string match
    - `"!="` - exact string non-match
    - `"=~"` - regex match
    - `"!~"` - regex non-match

### Silence Scheduling (v1alpha2)

v1alpha2 silences support three ways to control when a silence is active:

| Field | Type | Description |
|-------|------|-------------|
| `startsAt` | RFC 3339 timestamp | When the silence becomes active. Defaults to the object's creation time. |
| `endsAt` | RFC 3339 timestamp | When the silence expires. |
| `duration` | duration string | How long the silence is active from `startsAt`. Mutually exclusive with `endsAt`. |

`duration` accepts weeks (`w`), days (`d`), hours (`h`), minutes (`m`), and seconds (`s`), and units can be combined: `"7d"`, `"2w"`, `"1d12h"`, `"30m"`. Each unit may appear at most once, ordered from largest to smallest.

When neither `endsAt` nor `duration` is set, the operator falls back to the `valid-until` annotation (migration path from v1alpha1), then to a 100-year default.

When the end time of a `Silence` CR moves into the past while its Alertmanager silence is still active, the operator deletes the Alertmanager silence and keeps the `Silence` CR. The operator ignores Alertmanager silences that have already expired, and it creates no Alertmanager silence for a `Silence` CR whose end time has passed.

**Examples:**

```yaml
# Fixed window: explicit start and end timestamps
spec:
  startsAt: "2025-07-16T02:00:00Z"
  endsAt: "2025-07-16T06:00:00Z"
  matchers: [...]

# Rolling window: active for one week from creation
spec:
  duration: "1w"
  matchers: [...]

# Combination: explicit start, relative end
spec:
  startsAt: "2025-07-16T02:00:00Z"
  duration: "1d12h"
  matchers: [...]
```

## Mimir Multi-Tenancy Configuration

The silence-operator supports multi-tenant configurations for Mimir Alertmanager, allowing different teams or environments to manage their own silences independently.

### Tenancy Configuration

Multi-tenancy can be enabled via Helm values or command-line flags:

**Helm Configuration:**
```yaml
# Enable tenancy support
tenancy:
  enabled: true
  labelKey: "observability.giantswarm.io/tenant"
  defaultTenant: "default"
```

The chart also accepts the deprecated `alertmanagerDefaultTenant` value. Set either `tenancy.*` or `alertmanagerDefaultTenant`, not both. When `alertmanagerDefaultTenant` is set, the chart enables tenancy with that default tenant and ignores `tenancy.labelKey` and `tenancy.defaultTenant`.

```yaml
# Legacy configuration (deprecated but supported)
alertmanagerDefaultTenant: "legacy-tenant"
```

**Command-line Flags:**
```bash
--tenancy-enabled=true
--tenancy-label-key="observability.giantswarm.io/tenant"
--tenancy-default-tenant="default"

# Legacy flag: sets a fixed X-Scope-OrgID header on requests that have no tenant.
# It does not enable tenancy. The Helm chart does not set it.
--alertmanager-default-tenant-id="legacy-tenant"
```

### How Tenancy Works

When tenancy is enabled, the operator:

1. **Extracts tenant information** from the Silence resource using the configured label key
2. **Sets the tenant as the `X-Scope-OrgID` header** on each request of its single Alertmanager client
3. **Falls back to the default tenant** when no tenant label is found on the resource

**Example with tenant label:**
```yaml
apiVersion: observability.giantswarm.io/v1alpha2
kind: Silence
metadata:
  name: team-alpha-silence
  namespace: team-alpha
  labels:
    observability.giantswarm.io/tenant: "team-alpha"
spec:
  matchers:
  - name: team
    value: alpha
    matchType: "="
```

**Example without tenant label (uses default tenant):**
```yaml
apiVersion: observability.giantswarm.io/v1alpha2
kind: Silence
metadata:
  name: shared-silence
  namespace: monitoring
spec:
  matchers:
  - name: severity
    value: warning
    matchType: "="
```

### Backward Compatibility

The operator maintains full backward compatibility with existing configurations:

- Setting `alertmanagerDefaultTenant` automatically enables tenancy and uses that value as the default tenant
- Existing silences without tenant labels continue to work unchanged
- The legacy `alertmanagerDefaultTenant` setting is preserved and mapped to the new tenancy configuration

### Multi-Tenant Alertmanager Setup

For proper multi-tenancy, your Mimir Alertmanager should be configured to support tenant-specific configurations. This typically involves:

1. **Tenant-aware routing** based on the `X-Scope-OrgID` header
2. **Separate silence storage** per tenant
3. **Isolated notification configurations** per tenant

Consult your Mimir Alertmanager documentation for specific multi-tenancy setup instructions.

## Architecture

The silence-operator follows a clean architecture pattern with clear separation of concerns:

### Components

- **Controllers**: Handle Kubernetes-specific reconciliation logic and lifecycle management
  - `SilenceReconciler`: Manages v1alpha1 cluster-scoped silences (legacy)
  - `SilenceV2Reconciler`: Manages v1alpha2 namespace-scoped silences (recommended)
- **Service Layer**: Contains business logic agnostic to Kubernetes concepts
  - `SilenceService`: Core business logic for creating, updating, and deleting silences
- **Alertmanager Client**: Handles communication with Alertmanager API
  - `alertmanager.Client`: Interface for Alertmanager operations
  - `Alertmanager`: Concrete implementation

### Data Flow

1. **Conversion**: Controllers convert Kubernetes CRs to `alertmanager.Silence` objects using `getSilenceFromCR()`
2. **Business Logic**: Controllers call `SilenceService` methods (`SyncSilence`, `DeleteSilence`)
3. **Alertmanager Operations**: Service layer uses the `alertmanager.Client` interface to interact with Alertmanager
4. **Error Handling**: Simple error returns propagate back through the layers for Kubernetes to handle retries

The [reconcile flow](docs/reconciliation.md) shows each step for one v1alpha2 `Silence`, from the event to the Alertmanager call.

### Dependency Injection

The service is instantiated in `cmd/main.go` and injected into controllers via constructor dependency injection, enabling:
- Shared business logic between v1alpha1 and v1alpha2 controllers
- Easier testing through interface mocking
- Clear separation between Kubernetes concerns and business logic

## Architecture Documentation

### Project Structure

```
silence-operator/
├── api/                             # API definitions and schemas
│   ├── v1alpha1/                   # Legacy cluster-scoped API
│   └── v1alpha2/                   # New namespace-scoped API
├── cmd/                             # Operator entry point (main.go)
├── internal/controller/            # Kubernetes controllers
│   ├── silence_controller.go       # v1alpha1 controller (legacy)
│   ├── silence_v2_controller.go    # v1alpha2 controller (recommended)
│   └── testutils/                  # Test utilities and mocks
├── pkg/                            # Reusable packages
│   ├── alertmanager/              # Alertmanager client implementation
│   ├── config/                    # Operator configuration and selector parsing
│   ├── enforce/                   # Silence enforcement rules
│   ├── service/                   # Business logic layer
│   └── tenancy/                   # Tenant extraction from Silence labels
├── config/                        # Kubernetes manifests and CRDs
├── e2e/                           # End-to-end tests against a kind cluster
├── helm/                          # Helm chart for deployment
└── docs/                          # Documentation
```

### Design Principles

1. **Clean Architecture**: Clear separation between controllers, services, and external clients
2. **Dual API Support**: Maintains backward compatibility while providing improved v2 API
3. **Dependency Injection**: Services are injected into controllers for better testability
4. **Interface-Based Design**: Uses interfaces for external dependencies (Alertmanager client)
5. **Shared Business Logic**: Common operations are handled by the service layer

### Controller Responsibilities

**SilenceReconciler (v1alpha1)**:
- Manages cluster-scoped silences
- Handles legacy boolean matcher fields (`isRegex`, `isEqual`)
- Maintains backward compatibility

**SilenceV2Reconciler (v1alpha2)**:
- Manages namespace-scoped silences
- Uses enum-based matcher types (`matchType: =, !=, =~, !~`)
- Provides enhanced validation and user experience

## Getting the Project

Download the latest release:
https://github.com/giantswarm/silence-operator/releases/latest

Clone the git repository: https://github.com/giantswarm/silence-operator.git

The container image is published to `gsoci.azurecr.io/giantswarm/silence-operator`.

### How to build

Build the standard way.

```
go build -o silence-operator ./cmd
```

See [docs/testing.md](docs/testing.md) for how to run and write the tests.

## Contributing & Reporting Bugs

See [CONTRIBUTING](CONTRIBUTING.md) for details on submitting patches, the
contribution workflow as well as reporting bugs.

For security issues, please see [the security policy](SECURITY.md).

## License

This project is licensed under the Apache 2.0 License. See the [LICENSE](LICENSE) file for the full license text.

Copyright 2016 - 2026 Giant Swarm GmbH
