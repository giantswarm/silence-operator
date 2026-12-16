# Reconcile flow

This page shows what the `SilenceV2Reconciler` does with one `Silence` in the `observability.giantswarm.io/v1alpha2` API, from the event to the Alertmanager call.
It covers v1alpha2 only, because the v1alpha1 controller has no namespace selector, no enforcement rules and no `startsAt` or `duration` fields.

![Flowchart of the v1alpha2 reconcile flow in four lanes. Event filters and finalizer: a Silence event passes the silenceSelector and namespaceSelector filters or is ignored; a Silence that is being deleted goes to the deletion lane; otherwise the controller adds the finalizer. Deletion: when the finalizer is set, DeleteSilence resolves the tenant and deletes the Alertmanager silence by comment, then the controller removes the finalizer. Build the Alertmanager silence: build the silence from the matchers, comment and start time; resolve the end time from endsAt, then startsAt plus duration, then the valid-until annotation; apply the enforcement rules; resolve the tenant. SyncSilence: if no Alertmanager silence exists, create one when the end time is in the future; if one exists, delete it when the end time is in the past, update it when the matchers or the end time changed, and make no call otherwise.](images/reconciliation.png)

## How to read the diagram

Read the lanes from top to bottom and the steps in each lane from left to right.
Dark boxes are steps of the operator.
Diamonds are decisions.
White boxes with a blue border are calls to the Alertmanager HTTP API.

- **Event filters and finalizer.**
  The controller gets an event when a `Silence` is created, updated or deleted.
  The event filters drop the event when the `Silence` does not match `silenceSelector` or its namespace does not match `namespaceSelector`.
  A finalizer is a marker on the resource that makes Kubernetes wait for the operator before it deletes the resource.
  The controller adds its finalizer to every `Silence` that is not being deleted.
- **Deletion.**
  The controller resolves the tenant and deletes the Alertmanager silence whose comment matches the `Silence`.
  An Alertmanager silence that is already gone counts as deleted.
  The controller then removes the finalizer, and Kubernetes deletes the `Silence`.
- **Build the Alertmanager silence.**
  An Alertmanager silence is the silence object that the operator writes to Alertmanager.
  Its comment, `silence-operator-<namespace>-<name>`, links it to the `Silence`.
  The start time is `startsAt`, or the creation time of the `Silence`.
  The end time is `endsAt`, then `startsAt` plus `duration`, then the `valid-until` annotation.
  The enforcement rules append their matchers, and the controller resolves the tenant.
- **SyncSilence.**
  The `SilenceService` lists the Alertmanager silences of the tenant and finds the one with the same comment.
  It ignores Alertmanager silences that have already expired.
  It then creates, updates or deletes the Alertmanager silence, or makes no call.

Every Alertmanager call carries the tenant in the `X-Scope-OrgID` header when a tenant is set.
When a step fails, the controller returns the error and Kubernetes retries the reconcile.

The README describes the inputs of this flow:

- [Namespace Selector](../README.md#namespace-selector) and [Silence Selector](../README.md#silence-selector) for the event filters.
- [Silence Scheduling (v1alpha2)](../README.md#silence-scheduling-v1alpha2) for the start time and the end time.
- [Silence Enforcement Rules](../README.md#silence-enforcement-rules) for the enforced matchers. The [enforcement rules example](enforcement-rules.md) shows one rule set at work.
- [Mimir Multi-Tenancy Configuration](../README.md#mimir-multi-tenancy-configuration) for the tenant.
