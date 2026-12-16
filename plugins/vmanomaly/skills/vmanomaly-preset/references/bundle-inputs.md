# Bundle inputs and validation

Run from the installed skill directory:

```sh
python3 -m pip install -r scripts/requirements.txt
python3 scripts/render_bundle.py --artifacts artifacts.json --spec deployment.json --anomaly-dashboard anomaly.json --monitoring-dashboard monitoring.json --output new-bundle
```

The output directory must not exist. The two artifact YAML files are preserved exactly as returned by the backend. Other generated `.yaml` files contain JSON, a YAML 1.2 subset; expressions are serialized, never interpolated through a shell. The helper requires ruamel.yaml (`python3 -m pip install -r scripts/requirements.txt`, from the preset skill directory) to safely parse each artifact as YAML 1.2 and reject disagreement with its structured object before rendering. Date-like scalars remain strings, matching the JSON response contract. It never deploys or downloads anything. This consistency check does not authenticate the source or revalidate runtime semantics.

Common deployment specification fields:

```json
{
  "name": "node-health",
  "deployment": "compose",
  "vmanomaly_image": "victoriametrics/vmanomaly:<supported-version>",
  "vmalert_image": "victoriametrics/vmalert:<supported-version>",
  "score_datasource_url": "https://scores.example.com",
  "notifier_url": "https://alertmanager.example.com",
  "anomaly_datasource_uid": "metrics",
  "monitoring_datasource_uid": "self-monitoring",
  "dashboard_sha256": {"anomaly": "<sha256>", "monitoring": "<sha256>"},
  "dashboard_sources": {"anomaly": "<pinned-source>", "monitoring": "<pinned-source>"}
}
```

Replace placeholders with verified versions and destinations. For license-based Helm deployments add `chart_version`, `license_secret`, optional `license_secret_key` and measured `resources`. For license-based Operator deployments add `operator_version`, `namespace`, `license_secret`, optional `license_secret_key`, measured `resources` and `rule_labels` matching the intended VMAlert selector. Image tags must be explicit and verified against the chosen registry; a tag is not proof of immutable content. Use a digest for Compose when immutability is required. This first Kubernetes renderer does not support digest-form images.

By default, Compose expects `VMANOMALY_LICENSE_FILE` to reference an existing local license file. Configure additional authentication/TLS mounts, durable state paths and reachable service/UI addresses before live validation. Helm emits vmanomaly chart values plus separate rule/dashboard files; it does not assume the customer has installed a particular vmalert chart. Operator emits VMAnomaly and VMRule; it does not install an operator, VMAlert or Grafana.

The initial renderers target one instance and preserve complete groups. HA, automatic sharding, arbitrary secret-mount synthesis, custom writer suffixes and dashboard query rewriting are intentionally excluded. Declare required prediction outputs before generating artifacts; the helper does not silently change model outputs to fill an empty panel.

Validate Compose with `docker compose config`, Helm with lint/template against the pinned chart, and Operator resources against the pinned CRDs followed by a disposable reconciliation check. Extract and validate the resulting vmanomaly config where rendering/reconciliation transforms it. Check alert templates with vmalert, then evaluate score freshness/persistence on fixture data. Query dashboard expressions against fixture outputs and inspect datasource switching and incident links in the browser. Record pass/fail/skipped per layer; the manifest starts with pending checks and never marks a deployment live-tested automatically.

An all-static plan does not use this ML bundle helper. Deliver validated static rules, dashboard context and source/license provenance separately.

## Deployment references and asset provenance

Use the [anomaly chart](https://github.com/VictoriaMetrics/helm-charts/tree/master/charts/victoria-metrics-anomaly) and [Operator VMAnomaly guide](https://docs.victoriametrics.com/operator/resources/vmanomaly/) as discovery references. Resolve mutable documentation links to a chosen release before fetching deployment inputs. Helm needs compatible chart values/templates/schema as well as Chart.yaml; Operator needs the installed CRD schema. Record the release/revision and checksum, validate all required files before rendering, and use a new output directory. Missing or incompatible assets are explicit limitations, not a reason to rewrite selected parts of previously validated YAML. Updating deployment settings requires a newly validated complete artifact pair and bundle.

## Explicit ESA acceptance (v1.33.0+)

When the user explicitly chooses acceptance of the [ESA](https://victoriametrics.com/legal/esa/), set `accept_eula: true`. Never infer acceptance from a missing license. The renderer emits `-eula` for Compose, `extraArgs.eula: "true"` for Helm or `spec.license.acceptEULA: true` for VM Operator (v0.76.0+) and omits license mounts/Secrets. Omit `license_secret` and `license_secret_key` in this mode. The default remains license-based for older deployments.

Use a verified stable v1.33.0+ app tag (including `-dhi`). For digest-pinned Compose images, also supply `vmanomaly_version` after verifying the digest's app version. For Helm/Operator, retain `chart_version`/`operator_version` and verify that exact release's templates, schema and admission logic support EULA-only deployments; then set `eula_verified_adapter_version` to that same version. For VM Operator, the renderer also requires a stable `operator_version` of v0.76.0 or later. This is a caller attestation, not automatic release discovery or proof of compatibility. An app upgrade alone does not update Operator admission. If support cannot be verified, retain license-based deployment or choose a supported adapter. Validate the generated bundle against the pinned adapter before deployment.
