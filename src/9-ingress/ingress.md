## Ingress: Path-Based Routing

An Ingress is not a service type; it is a smart Layer 7 traffic controller (reverse proxy) that sits at the very edge 
of your cluster. It listens on standard web ports (`80` for HTTP, `443` for HTTPS) and routes incoming requests based on 
the **URL path or Domain name**.

#### Step 1: Install the NGINX Ingress Controller (KinD Provider)
```shell
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
```

#### Step 2: Map my-app.local to localhost (`127.0.0.1`)

Open your computer's hosts file with administrator/sudo privileges:

- Mac / Linux: `/etc/hosts`
- Windows: `C:\Windows\System32\drivers\etc\hosts`

With KinD `extraPortMappings` (80/443), traffic to `127.0.0.1` routes directly to the Ingress controller:

3. Add a new line at the bottom mapping `127.0.0.1` to your custom domain:
```text
127.0.0.1  my-app.local
```

#### Step 3: Verify Ingress Routing
```shell
curl http://my-app.local
```

#### Test

```shell
curl -H "Host: my-app.local" http://127.0.0.1/
```