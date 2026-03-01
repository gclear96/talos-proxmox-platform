# Homelab Egress Allow Matrix (Phase 2)

This is the rollout plan for enabling namespace-level `default-deny-egress` safely.

## Rollout order

1. `forgejo`
2. `authentik`
3. `velero`
4. `monitoring`
5. `argocd`

Apply one namespace at a time and verify app health before moving to the next namespace.

Current rollout status:

- `forgejo`: implemented (`networkpolicy-forgejo-egress.yaml`)
- `authentik`: implemented (`networkpolicy-authentik-egress.yaml`)
- `velero`: implemented (`networkpolicy-velero-egress.yaml`)
- `monitoring`: implemented via Cilium policy (`networkpolicy-monitoring-egress-cilium.yaml`)
- `argocd`: implemented (`networkpolicy-argocd-egress.yaml`)

## Baseline allow rules (all namespaces)

These are needed in every namespace before enabling `default-deny-egress`:

- DNS: to `kube-system` CoreDNS (`k8s-app: kube-dns`) on UDP/TCP `53`
- Kubernetes API: to `10.96.0.1/32` on TCP `443`
- Kubernetes API (post-DNAT path): to control-plane subnet `192.168.50.0/24` on TCP `443` and `6443`

## Namespace-specific allow rules

### `forgejo`

- Forgejo pod (`app.kubernetes.io/name=forgejo`) -> Authentik (`authentik` namespace, server labels) on TCP `9000` and `9443` (OIDC)
- Forgejo pod -> DNS/API baseline rules

### `authentik`

- Authentik server+worker -> PostgreSQL primary (`app.kubernetes.io/name=postgresql`, `app.kubernetes.io/component=primary`) on TCP `5432`
- Authentik backup CronJob pods -> S3 endpoint from `authentik-backup-s3` secret on TCP `443`
- Authentik pods -> DNS/API baseline rules

### `velero`

- Velero server + node-agent + backup job pods -> S3 endpoint(s) from `velero-s3-credentials` on TCP `443`
- Etcd backup job pods -> Talos control-plane node IPs (`192.168.50.201-203`) on TCP `50000`
- Velero pods -> DNS/API baseline rules

### `monitoring`

- Grafana -> Authentik endpoint (`authentik.k8s.magomago.moe`) on TCP `443`
- Prometheus/Alertmanager/Grafana -> DNS/API baseline rules

### `argocd`

- `argocd-repo-server` -> Forgejo (`forgejo.k8s.magomago.moe`) on TCP `443`
- `argocd-repo-server` -> OCI/Helm registries in use (Codeberg OCI, chart repos) on TCP `443`
- Argo CD components -> DNS/API baseline rules

## Validation checklist per namespace

- Argo app status for affected apps is `Synced` + `Healthy`
- Service ingress checks return expected HTTP status codes
- Authentik OIDC discovery endpoints return `200`
- No sustained denied flows in Hubble for required traffic
