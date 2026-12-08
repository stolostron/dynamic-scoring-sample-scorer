# Experimental Dynamic Scoring Sample Scorer chart

This experimental chart deploys the sample scorer and its optional MCH
resources. It is not integrated into MCH's default add-on installation flow.

## Hub-side resources

- `templates/00-hub-dynamic-scoring-sample-scorer.yaml`: scorer Deployment,
  Service, and OpenShift Route in `dynamicScoringSampleScorer.namespace`. The
  chart does not create the namespace.
- `templates/10-dynamicscorer.yaml` and
  `12-dynamicscorer-minimum.yaml`: registrations for the average and
  minimum CPU-idle examples, created in `dynamicScoringSampleScorer.namespace`.
  Both target the shared Placement below via `spec.placementRef`, which
  references a Placement in the same namespace as the scorers. Each API
  config supplies its query and scoring settings; the CR supplies the
  Prometheus host fallback and token Secret reference.
- `templates/20-dynamic-scoring-sample-scorer-placement.yaml`,
  `21-dynamic-scoring-sample-scorer-policy.yaml`,
  `22-dynamic-scoring-sample-scorer-placementbinding.yaml`, and
  `23-dynamic-scoring-sample-scorer-managedclustersetbinding.yaml`: select
  labeled spokes for both scorer distribution and the Policy, and render in
  `dynamicScoringSampleScorer.namespace`.

All chart resources — the `DynamicScorer` registrations, Placement, Policy,
PlacementBinding, ManagedClusterSetBinding, Deployment, Service, and Route —
render in `dynamicScoringSampleScorer.namespace` (default
`open-cluster-management-dsf`), the namespace where ACM installs the DSF
controller. This namespace must already exist; the chart does not create it.
Current DSF only reconciles `DynamicScorer` CRs in its own controller namespace,
so deploying into any other namespace requires a DSF that watches that
namespace. Colocating the scorers with their shared Placement satisfies DSF's
same-namespace `placementRef`, and keeping the Policy, Placement,
PlacementBinding, and ManagedClusterSetBinding together satisfies OCM
governance's same-namespace requirement. The chart binds the `global`
ManagedClusterSet to the deployment namespace, so installing it requires
permission to bind that set in `open-cluster-management-dsf`. If a `global`
ManagedClusterSetBinding already exists in that namespace (for example, one
created by DSF's installer), Helm will conflict with it; remove or skip
template 23, or pre-create the binding outside Helm. The optional
`static-scorer-scores` ConfigMap is created outside the chart in the same
namespace (see `examples/static-scorer/README.md`). The spoke
Prometheus-reader ServiceAccount and token remain in the DSF agent's
`dynamic-scoring` namespace.
The Route, `DynamicScorer.configURL`, and scoring endpoint share one host from
MCH's `hubconfig.clusterIngressDomain`. MCH obtains that value from the hub's
`Ingress/cluster` resource. `tests/values.yaml` provides local fixture values
only.

No `DynamicScoringConfig` is deployed. Both chart scorers are
Placement-targeted through `spec.placementRef`, so `DynamicScoringConfig`
masks no longer apply to them.

The chart defaults to
`quay.io/open-cluster-management/dynamic-scoring-sample-scorer:latest`.
Override `dynamicScoringSampleScorer.image.repository`,
`dynamicScoringSampleScorer.image.tag`, and
`dynamicScoringSampleScorer.image.pullPolicy` to deploy an image built or
published elsewhere.

The default Prometheus host is configurable with
`dynamicScoringSampleScorer.prometheusHost`. The current DSF `DynamicScorer` API
sends one host to all managed clusters; supporting different Prometheus URLs
per spoke requires a DSF framework enhancement.

The Prometheus-backed examples publish the score names
`sample_cpu_idle_average` and `sample_cpu_idle_minimum`. Their endpoints are
`/average/config`, `/average/scoring`, `/minimum/config`, and `/minimum/scoring`.

The static scorer endpoints are served by the Deployment, but the chart does not
register a `DynamicScorer` for them. The Deployment optionally mounts the
`static-scorer-scores` ConfigMap (`optional: true`); no ConfigMap is required
for the pod or the Prometheus examples to work. QE can apply the sample
registration from `examples/static-scorer/dynamicscorer.yaml` when needed; see
`examples/static-scorer/README.md` for the registration, the ConfigMap format,
and static scoring behavior.

`dynamicScoringSampleScorer.scheme` selects `http` or `https` for the Route and
the config/scoring endpoints for both examples. It defaults to `http` for this
test setup because the default OpenShift ingress certificate is not trusted by
DSF. Use `https` only when the Route presents a certificate trusted by both
the hub controller and spoke agents.

Render the chart locally with:

```sh
helm lint ./charts/sample-scorer -f ./charts/sample-scorer/tests/values.yaml
helm template dynamic-scoring-sample-scorer ./charts/sample-scorer -f ./charts/sample-scorer/tests/values.yaml
```

The rendered output can be inspected as YAML. Do not apply the raw template files directly with `kubectl`.

## Spoke-side resources

- `templates/20-dynamic-scoring-sample-scorer-placement.yaml`: selects OpenShift
  spokes where the DSF add-on is available, excluding `local-cluster`. The
  Placement renders in `dynamicScoringSampleScorer.namespace`, and its
  PlacementDecisions drive both DSF scorer distribution and the Policy.
- `templates/21-dynamic-scoring-sample-scorer-policy.yaml`: creates the
  Prometheus-reader ServiceAccount, its `cluster-monitoring-view` binding, and
  the token Secret on selected spokes.
- `templates/22-dynamic-scoring-sample-scorer-placementbinding.yaml`: binds that Placement to the Policy.

The selected clusters must have the Governance Policy Framework and
`config-policy-controller` addons enabled, and the `dynamic-scoring` namespace
must exist there. The DSF add-on supplies its availability label automatically;
the sample scorer chart does not need a separate opt-in label.

## Known gaps to resolve

- The sample chart uses `${scoreName}` as its score dimension. Its default
  Prometheus query aggregates to one cluster-wide series per scoring call; if
  you customize the query to return multiple series, update the dimension
  format or the results will collide in `AddOnPlacementScore`.
- MCH does not coordinate readiness between the Policy and scorer
  configuration. If the token Secret arrives after the agent receives its
  ConfigMap, the agent currently retries on ConfigMap resync (about 10 minutes).
  A targeted Secret refresh/retry change is planned separately.
- Deleting a Policy does not necessarily delete objects it enforced. The
  optional bundle needs an explicit cleanup strategy for the spoke
  ServiceAccount, ClusterRoleBinding, and token Secret when disabled.
- `cluster-monitoring-view` is OpenShift-specific. This Policy/Placement should only target OpenShift spokes.
