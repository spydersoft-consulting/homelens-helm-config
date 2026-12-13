# homelens-helm-config

Deployment of [HomeLens](https://github.com/spydersoft-consulting/homelens) with helmfile. Only a test environment exists.

| Path | What |
| --- | --- |
| `environments/test/values.yaml` | Hostname, `env_name`, OTLP endpoint |
| `environments/test/images.yaml` | Chart and image versions, written by the app's pipeline |
| `apps/data/` | Postgres and the ExternalSecrets |
| `apps/homelens-app/` | The app, from `oci://ghcr.io/spydersoft-consulting/charts/homelens` |
| `.devops/pipeline-deploy.yml` | Renders manifests into `ops-nonprod-cluster`, under `apps/homelens` |

## Vault

Under `secrets-k8/homelens/test/`. Every property must exist, or the secret is not created.

| Path | Properties |
| --- | --- |
| `postgres` | `user`, `password` |
| `app` | `master_key` (32 random bytes in base64), `latitude`, `longitude`, `location_name` |
| `auth` | `client_id`, `client_secret` of the identity client in `ops-automation/terraform/identity/homelens.tf` |

## Render locally

```sh
helmfile -e test template
```
