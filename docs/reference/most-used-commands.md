## Login and config setup

[Namespace](http://localhost:8081/theory/03-kubernetes-fundamentals/#4-namespace-logical-isolation)

* **Check Current Google Cloud Account & Project**
To see what email and project `gcloud` is currently using:

  ```bash
  # 1. See all logged-in accounts and which one is active (marked with *)
  gcloud auth list

  # 2. See your active project, account, and default zone/region
  gcloud config list

  # 3. Print just the current email or project:
  gcloud config get-value account
  gcloud config get-value project

  gcloud auth login your-email

  # Set the active project:
  gcloud config set project YOUR_PROJECT_ID
  ```

*(To list all projects your account has access to: `gcloud projects list`)*

---

* **Fetch credentials for your **GKE cluster**:**

Once your `gcloud` account and project are set the target cluster

  ```bash
  gcloud container clusters get-credentials CLUSTER_NAME \
      --region REGION \
      --project YOUR_PROJECT_ID
  ```

*This automatically adds a **new entry** (context) into your `~/.kube/config` and activates it.*

* **View all your clusters (KinD + GKE):**

  ```bash
  kubectl config get-contexts
  ```

* **Rename the long tedious name**

  ```bash
  kubectl config rename-context <gke_my-gcp-project_zone_cluster_text> corp-dev
  ```

* **Delete context**

  ```
  kubectl config delete-context <name>
  ```

#### Switch by name

```bash
# Switch to local KinD cluster:
kubectl config use-context kind-acme
# Switch to corporate GCP cluster:
kubectl config use-context corp-dev

# Switch back without alias
kubectl config use-context <gke_your-project_zone-prjId>
```

#### Setting a Default Namespace (Save Typing)

If you are working heavily in one namespace, set it as the default for your current context
so you don't have to add `-n <namespace>` to every command:

```bash
kubectl config set-context --current --namespace=my-backend-dev
```

*(To switch back later, run the same with `--namespace=default` or another namespace).*

---

## Monitoring Deployments & Rollouts

Deployments manage the desired state and replicas of your application pods.

* **Start a deployment**

  ```shell
  kubectl rollout restart deployment/my-backend -n my-backend-dev
  ```

* **Check deployment status:**

  ```bash
  kubectl get deployment my-backend <-n my-backend-dev>
  ```

* **Watch a rollout live:**

  ```bash
  kubectl rollout status deployment/my-backend -n my-backend-dev
  ```

  *Blocks and streams real-time updates until the rollout succeeds or times out.*

* **View rollout revision history:**

  ```bash
  kubectl rollout history deployment/my-backend -n my-backend-dev
  ```

* **Undo/rollback a bad deployment:**

  ```bash
  # Roll back to the previous version:
  kubectl rollout undo deployment/my-backend -n my-backend-dev

  # Or roll back to a specific revision from the history:
  kubectl rollout undo deployment/my-backend --to-revision=2 -n my-backend-dev
  ```

* **Scale replicas up or down:**

  ```bash
  kubectl scale deployment/my-backend --replicas=3 -n my-backend-dev
  ```

---

### 3. Watching & Inspecting Pods

* **List all pods in the namespace:**

  ```bash
  kubectl get pods -n my-backend-dev
  ```

* **Watch pods update in real-time (`-w` flag):**

  ```bash
  kubectl get pods -n my-backend-dev -w
  ```

  *Hit `Ctrl + C` to stop watching.*

* **Filter pods by label:**

  ```bash
  kubectl get pods -l app=my-backend -n my-backend-dev
  ```

* **Get more details (IPs, node locations):**

  ```bash
  kubectl get pods -n my-backend-dev -o wide
  ```

---

### 4. Viewing & Streaming Logs

Logs are critical for debugging runtime errors, startup failures, or traffic flow.

* **Stream live logs across ALL pods in the deployment (`-f` follows):**

  ```bash
  kubectl logs -f deployment/my-backend -n my-backend-dev
  ```

  *(Kubernetes will multiplex logs from all active replicas into one terminal stream).*

* **Stream logs for a specific pod:**

  ```bash
  kubectl logs -f <pod-name> -n my-backend-dev
  ```

* **View recent logs (last N lines or time window):**

  ```bash
  # Last 100 lines:
  kubectl logs --tail=100 -f <pod-name> -n my-backend-dev

  # Logs from the last 15 minutes:
  kubectl logs --since=15m <pod-name> -n my-backend-dev
  ```

* **Check logs of a crashed/restarted container (`--previous`):**
  If a pod crashed and restarted (`CrashLoopBackOff`), standard logs only show the *new* container. Use `--previous` to see why the previous one crashed:

  ```bash
  kubectl logs <pod-name> --previous -n my-backend-dev
  ```

* **If the pod has multiple containers:**
  Specify the container name with `-c`:

  ```bash
  kubectl logs -f <pod-name> -c <container-name> -n my-backend-dev
  ```

---

### 5. Debugging & Troubleshooting

When a pod is stuck in `Pending`, `CrashLoopBackOff`, or `ImagePullBackOff`:

#### 1. Inspect the resource with `describe`

```bash
kubectl describe pod <pod-name> -n my-backend-dev
# or for the deployment:
kubectl describe deployment my-backend -n my-backend-dev
```

*Look at the bottom section labeled **`Events:`**. It will show why images failed to pull, probe timeouts, or missing ConfigMaps/Secrets.*

#### 2. View recent cluster events in the namespace

```bash
kubectl get events -n my-backend-dev --sort-by='.metadata.creationTimestamp'
```

#### 3. Execute an interactive shell inside a running pod (`exec`)

```bash
kubectl exec -it <pod-name> -n my-backend-dev -- /bin/sh
# (or /bin/bash if available in your image)
```

*Inside the shell, you can inspect environment variables (`env`), curl internal services, or check configuration files.*

---

### 6. Local Testing via Port-Forwarding

Forward a port from a pod or service directly to your local machine:

```bash
# Forward local port 8080 to container port 8080:
kubectl port-forward deployment/my-backend 8080:8080 -n my-backend-dev
```

---

### Summary Cheatsheet

| Task | Command |
| :--- | :--- |
| **Restart deployment** | `kubectl rollout restart deployment/<name>` |
| **Watch rollout status** | `kubectl rollout status deployment/<name>` |
| **List & watch pods** | `kubectl get pods -w` |
| **Stream deployment logs** | `kubectl logs -f deployment/<name>` |
| **Investigate pod issues** | `kubectl describe pod <pod-name>` |
| **Check crashed logs** | `kubectl logs <pod-name> --previous` |
| **Open shell inside pod** | `kubectl exec -it <pod-name> -- /bin/sh` |
| **Forward port to localhost** | `kubectl port-forward deployment/<name> 8080:8080` |
