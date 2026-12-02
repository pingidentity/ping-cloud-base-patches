# ingress-nginx Patch 2.1.2

- Updates the `nginx-ingress-controller` image (both public and private) to `v2.1.2`
- Removies modsecurity annotations from the `pingaccess-was-ingress` ingress object
- Adds `--enable-metrics=true` to both controllers, because the fork defaults metrics to `false`, which leaves the ingress Grafana dashboards empty

## Usage

1. Open the `k8s-configs/base/kustomization.yaml` file for your environment.
2. Locate (or add) the `components:` section.
3. Add the following:

```yaml
components:
  - github.com/pingidentity/ping-cloud-base-patches//components/nginx/ingress_nginx_vuln_2_1_2
```

When testing, you may also add the branch name as shown below.

```yaml
components:
  - github.com/pingidentity/ping-cloud-base-patches//components/nginx/ingress_nginx_vuln_2_1_2?ref=PDO-12637
```

4. Sync ArgoCD in all regions.

## What it patches

| Resource | Namespace | Change |
|---|---|---|
| `Deployment/nginx-ingress-controller` | `ingress-nginx-private` | Updates image to `v2.1.2`; adds `--enable-metrics=true` to the controller args |
| `Deployment/nginx-ingress-controller` | `ingress-nginx-public` | Updates image to `v2.1.2`; adds `--enable-metrics=true` to the controller args |
| `Ingress/pingaccess-was-ingress` | `ping-cloud` | Removes `enable-modsecurity` and `modsecurity-snippet` annotations |
