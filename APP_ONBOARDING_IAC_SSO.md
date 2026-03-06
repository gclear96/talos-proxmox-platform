# App Onboarding Flow (GitOps + Vault + Authentik)

This document describes the standard flow to onboard a new app into the homelab Kubernetes cluster with:

- GitOps deployment (Argo CD + wrapper chart pattern)
- secrets from Vault via External Secrets
- Authentik OIDC SSO managed as Terraform

Use this flow to keep app deployment and SSO fully declarative.

## Repos and ownership

- `talos-proxmox-platform-repo`
  - app deployment, ingress, namespaces, ExternalSecret manifests
- `authentik-terraform-repo`
  - Authentik OAuth2 providers/applications (client IDs, redirect URIs, discovery)
- `vault-terraform-repo`
  - Vault auth roles/policies for External Secrets and `kv/authentik/env` values

## End-to-end sequence

1. Add app deployment in `talos-proxmox-platform-repo`
2. Add Authentik OAuth provider/app in `authentik-terraform-repo`
3. Add Vault-managed secret keys and External Secrets access in `vault-terraform-repo`
4. Add ExternalSecret wiring in `talos-proxmox-platform-repo`
5. Reconcile/apply in safe order (Vault -> Authentik -> Platform)

## 1) Platform repo: app deployment

1. Create wrapper chart under `apps/<app>/chart/`.
2. If available, pin official upstream chart in `Chart.yaml` `dependencies`.
3. Add cluster values at `clusters/homelab/values/<app>.yaml`.
4. Register app in `clusters/homelab/bootstrap/applicationset-wrapped-charts.yaml`.
5. If app needs namespace-level bootstrap resources (SecretStore/ExternalSecret), ensure namespace exists in bootstrap kustomization.

## 2) Authentik Terraform: OAuth app/provider

In `authentik-terraform-repo`:

1. Add `authentik_provider_oauth2` for the app:
   - stable `client_id`
   - `client_secret` from sensitive Terraform var
   - exact `allowed_redirect_uris`
   - `openid/email/profile/groups` mappings
2. Add `authentik_application` with predictable slug.
3. Add variable definitions for new client secret(s) in `variables.tf`.
4. Update CI workflow env mappings and secret guards in `.forgejo/workflows/*.yml`.

### Redirect URI conventions

- OpenWebUI: `https://openwebui.k8s.magomago.moe/oauth/oidc/callback`
- OpenGist: `https://opengist.k8s.magomago.moe/oauth/openid-connect/callback`
- oauth2-proxy: `https://oauth2-proxy.k8s.magomago.moe/oauth2/callback`

## 3) Vault Terraform: secret source of truth + access control

In `vault-terraform-repo`:

1. Add required keys to `kv/authentik/env` (via `vault_kv_secret_v2.authentik_env`).
2. Add sensitive input variables in `variables.tf` with validation when `manage_authentik_env_secret=true`.
3. Add scoped `external-secrets-<namespace>` role config entries in `main.tf`:
   - bind to `vault-auth` service account
   - bind to target namespace
   - grant only required path(s), typically `authentik/env`
4. Update `scripts/import-existing.sh` with new role/policy imports.
5. Update CI workflow env mappings and secret guards in `.forgejo/workflows/*.yml`.

## 4) Platform repo: External Secrets wiring

For each app namespace in `talos-proxmox-platform-repo/clusters/homelab/bootstrap/`:

1. Ensure namespace exists (e.g. `namespace-<app>.yaml`).
2. Ensure `vault-auth` ServiceAccount exists in `sa-vault-auth.yaml`.
3. Add `SecretStore` using:
   - Vault server `http://platform-vault.vault.svc:8200`
   - path `kv`, version `v2`
   - Kubernetes auth role matching Vault Terraform (`external-secrets-<app>`)
4. Add `ExternalSecret` to render the app-native secret schema.
5. Add all new manifests to `bootstrap/kustomization.yaml`.

## 5) Apply/reconcile order

Use this order to avoid missing-secret or auth-role races:

1. `vault-terraform-repo` apply (roles/policies + `kv/authentik/env` keys)
2. `authentik-terraform-repo` apply (providers/apps)
3. `talos-proxmox-platform-repo` sync (SecretStores/ExternalSecrets + app charts)

## Verification checklist

- Vault:
  - `external-secrets-<app>` role exists
  - policy allows only expected `kv/data/...` paths
  - `kv/authentik/env` contains required keys
- External Secrets:
  - SecretStore `Ready=True`
  - ExternalSecret `Ready=True`
  - target K8s Secret exists with expected keys
- Authentik:
  - provider slug/discovery URL matches app config
  - redirect URI exactly matches app callback
- App:
  - ingress reachable
  - SSO login roundtrip succeeds

## Current app patterns in this migration

- ChangeDetection: protected by ingress external auth through oauth2-proxy
- OpenWebUI: native OIDC integration
- OpenGist: native OIDC integration
- Stirling-PDF: protected by ingress external auth through oauth2-proxy

## oauth2-proxy notes for shared ingress-auth

- For cross-subdomain ingress auth (for example `changedetection.*` and `stirling-pdf.*`), set oauth2-proxy cookie domain to `.k8s.magomago.moe`.
- `https://oauth2-proxy.k8s.magomago.moe/oauth2` returning `404` is expected; use `/oauth2/start?...` or let ingress auth redirects drive the flow.
