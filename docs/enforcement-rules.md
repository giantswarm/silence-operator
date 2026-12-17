# Enforcement rules example

This page shows one set of enforcement rules at work on one `Silence`.
An enforcement rule adds matchers to every v1alpha2 `Silence` in the namespaces that its `namespaceSelector` selects.

![Worked example of enforcement rules. The namespace payments has the labels team: payments and environment: production. The Helm values set namespaceMatcherLabel to namespace and list three rules. Rule 1 selects tenant-isolation: enabled and does not match. Rule 2 selects team: payments, matches first and is applied; it injects the matcher team=payments. Rule 3 selects environment: production; it matches too but is skipped. The Silence high-latency in the namespace payments has the matcher alertname=HighLatency. The Alertmanager silence keeps alertname="HighLatency" and gets namespace="payments" and team="payments" appended.](images/enforcement-rules.png)

## How to read the diagram

- **Namespace.**
  The namespace `payments` has the labels `team: payments` and `environment: production`.
  The operator matches these labels against the `namespaceSelector` of each rule.
- **Rules.**
  The operator checks the rules from top to bottom and stops at the first match.
  Rule 1 does not match, because the namespace has no `tenant-isolation` label.
  Rule 2 matches, so the operator applies it.
  Rule 3 also matches, but the operator skips it because rule 2 matched first.
- **Silence.**
  The `Silence` `high-latency` in the namespace `payments` has one matcher, `alertname="HighLatency"`.
- **Alertmanager silence.**
  The Alertmanager silence keeps the matcher of the `Silence`.
  The operator appends the namespace matcher `namespace="payments"`, because `namespaceMatcherLabel` is `namespace`.
  The operator then appends the matcher of rule 2, `team="payments"`.

Alertmanager combines matchers with AND.
The Alertmanager silence therefore mutes only `HighLatency` alerts that carry both `namespace="payments"` and `team="payments"`.

See [Silence Enforcement Rules](../README.md#silence-enforcement-rules) in the README for the configuration reference and the caveats.
