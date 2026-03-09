# External App Ingress Flow (non-Kubernetes services)

This guide describes how to expose LAN services running outside Kubernetes (for example Proxmox, TrueNAS, OPNsense, Home Assistant) through the HA in-cluster ingress-nginx.

Current implementation uses the `external-ingress` wrapper chart:

- Chart: `apps/external-ingress/chart`
- Cluster values: `clusters/homelab/values/external-ingress.yaml`
- Namespace: `external-ingress`

Each route is rendered as:

- selectorless `Service` (port 80)
- `EndpointSlice` with the external backend IP:port
- `Ingress` with TLS from cert-manager (`letsencrypt-prod`)

## Prerequisites

1. Ingress-nginx is healthy and exposed via MetalLB (`192.168.50.220`).
2. cert-manager + Porkbun DNS-01 webhook are healthy.
3. `ClusterIssuer/letsencrypt-prod` includes the requested zone (`magomago.moe`).

## Add a new external app route

1. Open `clusters/homelab/values/external-ingress.yaml`.
2. Add a new item under `externalIngress.routes`:

```yaml
- id: myapp-ext
  host: myapp.magomago.moe
  upstreamScheme: http
  upstreamHost: 192.168.50.123
  upstreamPort: 8080
```

3. Use `upstreamScheme: https` for HTTPS backends (for example Proxmox UI).
4. Add app-specific ingress annotations if needed.
5. Commit/push to `talos-proxmox-platform-repo`; Argo CD will sync automatically.

## Common annotation profiles

- Basic HTTP backend:
  - no extra annotations required
- HTTPS backend with self-signed cert or IP/SAN mismatch:
  - `nginx.ingress.kubernetes.io/backend-protocol: "HTTPS"`
  - `nginx.ingress.kubernetes.io/proxy-ssl-verify: "off"`
- Long-lived/websocket-heavy apps:
  - `nginx.ingress.kubernetes.io/proxy-read-timeout: "3600"`
  - `nginx.ingress.kubernetes.io/proxy-send-timeout: "3600"`

## Verify a new route

1. Confirm Argo app health:

```bash
KUBECONFIG=talos-proxmox-bootstrap-repo/out/talos-admin-1.kubeconfig \
kubectl -n argocd get application platform-external-ingress
```

2. Confirm rendered objects:

```bash
KUBECONFIG=talos-proxmox-bootstrap-repo/out/talos-admin-1.kubeconfig \
kubectl -n external-ingress get ingress,svc,endpointslice
```

3. Test through ingress LB without DNS cutover:

```bash
curl -skI --resolve "myapp.magomago.moe:443:192.168.50.220" https://myapp.magomago.moe/
```

## Home Assistant specific note

Home Assistant rejects reverse-proxy traffic with `400: Bad Request` unless trusted proxies are configured.

On Home Assistant host (`configuration.yaml`):

```yaml
http:
  use_x_forwarded_for: true
  trusted_proxies:
    - 10.245.0.0/16
```

Then restart Home Assistant.

## Notes

- `minecraft.magomago.moe` (TCP/25565) is intentionally not managed by this HTTP ingress flow.
- Traefik dashboard route (`traefik.magomago.moe`) is not migrated in this model.
