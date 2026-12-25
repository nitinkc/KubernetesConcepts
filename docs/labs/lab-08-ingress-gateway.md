# Lab 08 · North-South Entry: KinD Ingress, Gateway API & `cloud-provider-kind`

> **Core Lesson:** Expose `orders` north-south using **KinD `extraPortMappings` + NGINX Ingress / Kubernetes Gateway API** and **`cloud-provider-kind`** (for `Service type: LoadBalancer`), then diagnose and fix the **Cilium Ingress `NetworkPolicy` drop** so external traffic reaches your workload safely.  
> **GCP Twin:** Phase P9 (`Gateway` `gke-l7-rilb`, `HTTPRoute`, `proxy-only-subnet` `10.10.254.0/23`, health-check firewall rules).

---

## 1. Architecture Decision: Ingress, Gateway API, and `cloud-provider-kind`

In `kind-config.yaml` (Lab 02), we mapped host ports `80` and `443` to the control-plane node (`ingress-ready=true`) so standard Ingress and Gateway controllers work out of the box on `localhost`.

![North-South ingress gauntlet](../diagrams/lab08-ingress-gauntlet.png)

| Ingress Option | How It Works on KinD | GCP GKE Twin |
| --- | --- | --- |
| **NGINX Ingress Controller** | Installed via upstream `provider/kind` manifest; binds to host `80`/`443` via `extraPortMappings`. | `Ingress` (`kubernetes.io/ingress.class: gce`) |
| **Kubernetes Gateway API** | Install Gateway API CRDs + a Gateway controller (e.g., Envoy Gateway) and route via `Gateway` + `HTTPRoute`. | `Gateway` (`gatewayClassName: gke-l7-rilb`) + `HTTPRoute` |
| **`cloud-provider-kind`** | Lightweight host process (`brew install cloud-provider-kind`) that watches `Service type: LoadBalancer` and assigns reachable IPs. | GKE Cloud Controller Manager + Google Cloud Load Balancer |

> **Why `externalTrafficPolicy: Local` matters:** with `externalTrafficPolicy: Cluster`, a node receiving LoadBalancer traffic **SNATs the packet to its own Node IP** before forwarding to the `orders` pod, erasing the client's true source IP. Setting `externalTrafficPolicy: Local` preserves the source IP for audit logging and IP-based `NetworkPolicy`.

---

## 2. Step-by-Step Hands-On Build

### Step 1: Install NGINX Ingress Controller (KinD Provider)

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
kubectl -n ingress-nginx wait --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller --timeout=120s
```

*(Optional shortcut in `Taskfile.yml`: `task lab08:ingress`. For `Service type: LoadBalancer` testing, run `sudo cloud-provider-kind` in a separate terminal — any `type: LoadBalancer` Service will receive an `EXTERNAL-IP` automatically.)*

---

### Step 2: Create an `Ingress` for `orders`

```bash
kubectl apply -f - <<'EOF'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: orders-ingress
  namespace: dom-orders
spec:
  ingressClassName: nginx
  rules:
    - http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: orders
                port:
                  number: 80
EOF
```

---

### Step 3: Diagnose & Fix Cilium Ingress `NetworkPolicy` Drop

Try calling `http://localhost/healthz`:

```bash
curl -sS -m 3 -o /dev/null -w 'HTTP Code: %{http_code}\n' http://localhost/healthz || true
kubectl -n kube-system exec ds/cilium -- hubble observe --to-namespace dom-orders --verdict DROPPED --last 5
```

* **Why?** The request hits `ingress-nginx`, which forwards to `orders:8080`, and is **dropped by `dom-orders` Ingress `NetworkPolicy`** (`dom-orders` has `default-deny` from Lab 05 with no ingress allow yet).
* **Fix:** Allow ingress from namespace `ingress-nginx` on Pod port `8080` *(On GCP P9, this is `proxy-only-subnet` `10.10.254.0/23` + Google health-check ranges)*:

```bash
kubectl apply -f - <<'EOF'
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ingress-nginx
  namespace: dom-orders
spec:
  podSelector:
    matchLabels:
      app: orders
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ingress-nginx
      ports:
        - protocol: TCP
          port: 8080
EOF
```

Now run the final test — the **full order saga through the public door**:

```bash
curl -i -sS -m 3 http://localhost/healthz | head -n 5
# Expected: HTTP/1.1 200 OK!

curl -sS -m 5 -X POST -H 'Content-Type: application/json' \
  -d '{"item_id":1,"qty":1}' http://localhost/orders
# Expected: {"order_id":N,"status":"confirmed","amount":19.99}
```

---
**Next Step:** [Lab 15 · Cluster Maintenance: PDBs, Drains & Safe Upgrades →](lab-15-cluster-maintenance.md)
