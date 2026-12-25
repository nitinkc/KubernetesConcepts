# Acme Microservices, Data Tier & Helm Chart

This section documents the runnable application source code (`apps/`) and reusable Helm chart (`charts/acme-microservice/`) used across the KinD labs.

---

## 1. Domain Microservices (`apps/`)

| Service | Language | Source Path | Role |
| --- | --- | --- | --- |
| **orders** | Go | `apps/orders/` (`main.go`, `Dockerfile`) | Public order API; calls `inventory` and `payments`, writes to `commerce-db` |
| **payments** | Python | `apps/payments/` (`main.py`, `Dockerfile`) | Payment processing service; writes to `payments-db` |
| **inventory** | Node.js | `apps/inventory/` (`index.js`, `Dockerfile`) | Stock management service; shares `commerce-db` (`inventory` schema) |
| **data tier** | PostgreSQL | `apps/data/` (`namespace.yml`, `secrets.yml`, `commerce-db/`, `payments-db/`, `seed-job.yml`) | StatefulSets for `commerce-db` and `payments-db` + idempotent `db-seed` Job |

---

## 2. Reusable Helm Chart (`charts/acme-microservice/`)

All three domain services (`orders`, `payments`, `inventory`) are deployed using a single parameterized Helm chart:

- `charts/acme-microservice/Chart.yaml`
- `charts/acme-microservice/values.yaml`
- `charts/acme-microservice/templates/all.yaml`

---

## 3. Build, Load into KinD & Deploy

```bash
# 1. Build domain images, pull DB/sidecar images, and load into KinD
task lab03:images

# 2. Deploy Postgres StatefulSets + seed Job into dom-data
task lab03:data

# 3. Install orders, payments, and inventory via Helm
task lab03:domains
```
