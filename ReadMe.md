## Run the docs

```shell
uv venv
source .venv/bin/activate
uv pip install -r requirements.txt
mkdocs serve
```

## Install & Start KinD

```shell
brew install kind cloud-provider-kind kubectl helm cilium-cli jq go-task

# Create the 3-node cluster (1 control-plane + 2 workers, no default CNI, port 80/443 mapped)
kind create cluster --config kind-config.yaml
```

## Clean Reset

```shell
kind delete cluster --name acme
kind create cluster --config kind-config.yaml
```

## Local Setup (Taskfile)

```shell
task --list
```

| Task | Runs |
| --- | --- |
| `lab02:up` | `kind create cluster --config kind-config.yaml` + Cilium (k8s IPAM + Hubble) + node labels |
| `lab03:images` / `lab03:chart` / `lab03:data` / `lab03:domains` | Builds, `kind load docker-image`, vendored chart copy + lint, StatefulSets + seed, 3 helm installs |
| `lab08:ingress` | Install NGINX Ingress Controller for KinD (`extraPortMappings` 80/443) |
| `status` / `stop` / `start` / `clean` / `verify:all` | Lifecycle & verification helpers |
