# ingress-nginx Remove backend-protocol Annotation — P1AS v2.2.3

Removes the `nginx.ingress.kubernetes.io/backend-protocol: TCP` annotation from the PingDirectory admin Ingresses. ingress-nginx does not accept `TCP` for this annotation, so it logs the warning below on every sync and falls back to HTTP. Removing the annotation silences the warning and does not change the traffic behavior.

```
validation error on ingress ping-cloud/pingdirectory-admin-ingress: annotation backend-protocol contains invalid value TCP
```

## Usage

1. Open the `kustomization.yaml` that renders the PingDirectory chart for your environment, for example `p1as-pingdirectory/<region>/kustomization.yaml`. The Ingresses come from the `p1as-pingdirectory` Helm chart, so the component must be listed there.
2. Locate (or add) the `components:` section.
3. Add the following:

```yaml
components:
  - github.com/pingidentity/ping-cloud-base-patches//components/nginx/ingress_nginx_remove_target_protocol
```

4. Sync ArgoCD in all regions.

## What it patches

| Resource | Namespace | Change |
|---|---|---|
| `Ingress/pingdirectory-admin-ingress` | `ping-cloud` | Removes the `backend-protocol` annotation |
| `Ingress/pingdirectory-admin-passthrough-ingress` | `ping-cloud` | Removes the `backend-protocol` annotation |

## Notes

- If an Ingress is not in the build, its patch is skipped.
- If an Ingress is present but does **not** have the `backend-protocol` annotation, `kustomize build` fails with `Unable to remove nonexistent key`. Only apply this component where the annotation is still set (the chart currently sets `TCP`), and remove the component once the chart no longer adds it.
