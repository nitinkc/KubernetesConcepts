# Lab 02 · KinD Multi-Node Cluster, IPAM & Cilium eBPF Dataplane

> **Core Lesson:** Design your Pod and Service address spaces before booting the cluster, spin up a **3-node KinD (Kubernetes in Docker)** cluster with `disableDefaultCNI: true`, install **Cilium via Helm with Kubernetes IPAM and Hubble**, and verify cross-node pod networking.  
> **GCP Twin:** Phase P3 & P4 (`ip_allocation_policy`, `max_pods_per_node`, `datapath_provider = "ADVANCED_DATAPATH"`).

---

## 1. Architecture Decision: Why KinD + Cilium for 1:1 GKE Parity

| Decision Point | Choice Made | Why It Matters on GCP GKE |
| --- | --- | --- |
| **Why KinD?** | Pure upstream CNCF Kubernetes in Docker containers with a declarative `kind-config.yaml`. | Zero proprietary CLI shortcuts — every `kubectl` and `helm` workflow transfers 1:1 to GKE. |
| **How are Pod IPs allocated?** | `kube-controller-manager` carves `10.20.0.0/20` into `/24` per-node slices (`node.spec.podCIDR`), and Cilium runs with `ipam.mode=kubernetes`. | On GKE VPC-Native clusters, GKE carves the `gke-pods` secondary range (`10.20.0.0/20`) into per-node alias IP ranges based on `max_pods_per_node`. Using `ipam.mode=kubernetes` locally ensures your pods get `10.20.x.x` IPs instead of Cilium's private `10.0.x.x` default pool. |
| **Why `disableDefaultCNI: true` + Cilium Helm?** | Start KinD without `kindnet`, then install Cilium via Helm with `hubble.relay.enabled=true`. | `kindnet` silently ignores `NetworkPolicy`. Installing Cilium via Helm gives you **exact CIDR parity** + **`hubble observe`** for L3/L4 packet debugging (the same eBPF engine behind GKE Dataplane V2). |
| **Why 3 Nodes (`acme-control-plane`, `acme-worker`, `acme-worker2`)?** | 1 Control Plane + 2 Workers, with `extraPortMappings` (80/443) on the control-plane for Ingress/Gateway. | Lets you test PodDisruptionBudgets, DaemonSets, node selectors, anti-affinity, and cross-node pod traffic — concepts impossible on a single-node cluster. |

---

## 2. Visual Blueprint: The 3 Address Spaces & eBPF Datapath

![Three address spaces — node / pod / service](../diagrams/lab02-address-spaces.png)

### CIDR Capacity Math (Do This Before Every Cluster Build)

* **Pod CIDR:** `10.20.0.0/20` = $2^{32-20} = 4,096$ total IPs.
* **Per-Node Slice (Default `/24`):** $2^{32-24} = 256$ IPs per node → $\frac{4096}{256} =$ **16 nodes maximum**.
* **GKE Optimization (`max_pods_per_node = 64`):** GKE allocates a `/25` ($128$ IPs, always $2 \times \text{max\_pods}$) per node → $\frac{4096}{128} =$ **32 nodes maximum**.

---

## 3. Step-by-Step Hands-On Build

> **Muscle-Memory First:** Run the raw `kind`, `helm`, and `kubectl` commands below directly. `Taskfile.yml` (`task lab02:up`) is available as an optional shortcut when rebuilding later.

### Step 1: Boot the 3-Node KinD Cluster

```bash
kind create cluster --config kind-config.yaml
kubectl config use-context kind-acme
```

The cluster uses `kind-config.yaml` at the repo root (`acme-control-plane`, `acme-worker`, `acme-worker2`; pods `10.20.0.0/20`; services `10.30.0.0/24`; `disableDefaultCNI: true`):

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: acme
networking:
  disableDefaultCNI: true
  podSubnet: "10.20.0.0/20"
  serviceSubnet: "10.30.0.0/24"
nodes:
  - role: control-plane
    kubeadmConfigPatches:
      - |
        kind: InitConfiguration
        nodeRegistration:
          kubeletExtraArgs:
            node-labels: "ingress-ready=true"
    extraPortMappings:
      - containerPort: 80
        hostPort: 80
        protocol: TCP
      - containerPort: 443
        hostPort: 443
        protocol: TCP
  - role: worker
  - role: worker
```

---

### Step 2: Install Cilium CNI + Hubble (GKE Dataplane V2 Engine)

```bash
helm repo add cilium https://helm.cilium.io && helm repo update

helm upgrade --install cilium cilium/cilium -n kube-system \
  --set ipam.mode=kubernetes \
  --set routingMode=tunnel \
  --set tunnelProtocol=vxlan \
  --set devices=eth0 \
  --set hubble.relay.enabled=true \
  --set hubble.ui.enabled=true

kubectl -n kube-system rollout status ds/cilium --timeout=300s
kubectl -n kube-system rollout restart deploy/coredns
kubectl -n kube-system rollout status deploy/coredns --timeout=120s

# Label workers (mirrors GKE node pool labels)
kubectl label node acme-worker  pool=main --overwrite
kubectl label node acme-worker2 pool=main --overwrite
```

---

### Step 3: Prove the 3 Address Spaces with Evidence

Run these commands and verify every range matches your IPAM blueprint:

```bash
kubectl get nodes -o wide
kubectl get svc -A
kubectl -n kube-system exec ds/cilium -- cilium status --brief
```

What you're looking for in that output:

1. **Node IPs** on the `kind` Docker bridge and per-node pod CIDRs `10.20.0.0/24`, `10.20.1.0/24`, `10.20.2.0/24` (check `.spec.podCIDR` per node).
2. **Service CIDR** — `kubernetes.default` = `10.30.0.1`, `kube-dns` = `10.30.0.10`.
3. **Pod IPs** — notice which `kube-system` pods show Node IPs vs Pod IPs (`10.20.x.x`).

> **Architect's Observation:** Why do `kube-apiserver`, `etcd`, `kube-proxy`, and `cilium` show Node IPs instead of `10.20.x.x`? Because they set `hostNetwork: true`—they must run in the node's root network namespace to program the network before any Pod network exists!

---

## 4. Deliberate Break & Triage Drills

### Drill 1: Trace Cross-Node Pod Traffic with Hubble

Let's see how a pod on `acme-worker` (`10.20.1.x`) talks to a pod on `acme-worker2` (`10.20.2.x`):

```bash
# Schedule two netshoot pods on different worker nodes
kubectl run pod-w1 --image=nicolaka/netshoot \
  --overrides='{"spec":{"nodeSelector":{"kubernetes.io/hostname":"acme-worker"}}}' -- sleep 3600
kubectl run pod-w2 --image=nicolaka/netshoot \
  --overrides='{"spec":{"nodeSelector":{"kubernetes.io/hostname":"acme-worker2"}}}' -- sleep 3600
kubectl wait --for=condition=ready pod/pod-w1 pod/pod-w2 --timeout=90s

IP_W2=$(kubectl get pod pod-w2 -o jsonpath='{.status.podIP}')
echo "pod-w2 IP is $IP_W2"

# Ping from pod-w1 -> pod-w2 while inspecting Hubble
kubectl exec pod-w1 -- ping -c 2 "$IP_W2"
kubectl -n kube-system exec ds/cilium -- hubble observe --protocol icmp --last 5

# Clean up test pods
kubectl delete pod pod-w1 pod-w2 --wait=false
```

---

## 5. Where the 1:1 GKE Mapping Ends (3 Infrastructure Differences)

Once you move manifests from KinD to GKE, only three infrastructure-layer areas differ:

1. **LoadBalancer Services:** `type: LoadBalancer` stays `Pending` in KinD unless you run `cloud-provider-kind` (covered in Lab 08), whereas GKE automatically provisions a Google Cloud Load Balancer.
2. **StorageClasses:** KinD uses Rancher's `local-path-provisioner` (`standard`), while GKE uses Compute Engine Persistent Disks (`standard-rwo` / `premium-rwo`). Keep `PersistentVolumeClaim` YAML portable by omitting a hardcoded `storageClassName` or parameterizing it.
3. **IAM & Secrets:** GKE uses **Workload Identity** to bind Kubernetes ServiceAccounts to GCP IAM roles—something you practice on live GCP.

---

## 6. Readiness Gate G-02

Verify you can answer from memory:

1. Why can a second cluster on the same VPC **never** share `10.20.0.0/20` if the networks are routed together? *(Both clusters allocate overlapping `10.20.0.x` pod IPs; return traffic routes to the wrong cluster).*
2. Which Kubernetes component assigns `10.20.1.0/24` to `acme-worker`, and which component assigns `10.20.1.15` to an individual Pod on that node? *(`kube-controller-manager` assigns the `/24` `podCIDR` to the Node object; the local CNI IPAM plugin on `acme-worker` assigns individual IPs from that `/24` to Pods).*

---
**Next Step:** [Lab 03 · Services, CoreDNS & App Packaging with Docker/Helm →](lab-03-services-dns-packaging.md)
