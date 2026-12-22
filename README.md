# Cozystack tenant app lab

A hands-on, copy-and-adapt lab that shows how to provision a tenant Kubernetes cluster on [Cozystack](https://cozystack.io), enable an ingress controller inside it, and deploy an application reachable through that ingress. Follow the steps in order and you end with a public URL serving the sample app.

The sample application is [podinfo](https://github.com/stefanprodan/podinfo), a tiny web service with a UI, `/healthz`/`/readyz` probes and `/metrics`, handy for confirming that ingress actually routes traffic to your pods.

Prefer clicking to copy-pasting? The same lab done from the Cozystack Dashboard, with `kubelogin` for `kubectl` access, is in [docs/dashboard-walkthrough.md](docs/dashboard-walkthrough.md).

## Layout

```text
tenant/kubernetes.yaml         # tenant K8s cluster (applied to the MANAGEMENT cluster)
tenant/kubernetes-nodes.yaml   # worker node pool (applied to the MANAGEMENT cluster)
app/namespace.yaml             # app resources (applied INSIDE the guest cluster)
app/deployment.yaml
app/service.yaml
app/ingress.yaml
```

There are two clusters in play:

- **Management cluster**: the Cozystack installation. You apply the two files under `tenant/` here, in your tenant namespace. They create a guest Kubernetes cluster and its worker pool.
- **Guest cluster**: the tenant Kubernetes cluster that just got created. You apply everything under `app/` here.

## Prerequisites

- A Cozystack management cluster, version **v1.8.0 or newer**, with a tenant namespace (e.g. `tenant-root`). Since v1.8.0 worker pools are separate `KubernetesNodes` resources, which is what this lab uses.
- `kubectl` configured against that management cluster.
- A DNS name that resolves to the Cozystack ingress and that you will route to this tenant cluster. Replace the `podinfo.demo.example.com` placeholder everywhere.

## Step 1: create the tenant Kubernetes cluster and its worker pool

Edit `tenant/kubernetes.yaml` and replace the placeholders:

- `metadata.namespace`: your tenant namespace.
- `spec.addons.ingressNginx.hosts[0]`: the hostname you will serve the app on.

Edit `tenant/kubernetes-nodes.yaml` and set `metadata.namespace` and `spec.cluster` to match (the resource name must stay `<cluster>-md0`).

Apply both to the **management** cluster:

```bash
kubectl apply --filename tenant/kubernetes.yaml
kubectl apply --filename tenant/kubernetes-nodes.yaml
```

Watch the cluster come up (control plane, etcd, worker node, ingress controller):

```bash
kubectl --namespace tenant-root get kubernetes.apps.cozystack.io demo --watch
```

Wait until it reports `Ready` with `WORKLOADS` true. The worker pool carries the `ingress-nginx` role, so the ingress controller runs on it; the pool must have at least one replica (`minReplicas: 1`) or the controller stays Pending.

## Step 2: get the guest cluster kubeconfig

From the **management** cluster (replace `tenant-root` and `demo` as needed):

```bash
kubectl get secret --namespace tenant-root kubernetes-demo-admin-kubeconfig \
  -o go-template='{{ printf "%s\n" (index .data "admin.conf" | base64decode) }}' > admin.conf
```

Check you can reach the guest cluster and that the worker node is `Ready`:

```bash
kubectl --kubeconfig admin.conf get nodes
```

## Step 3: deploy the application into the guest cluster

Edit `app/ingress.yaml` and set `spec.rules[0].host` to the same hostname you put in `tenant/kubernetes.yaml`. Then apply everything against the **guest** cluster:

```bash
kubectl --kubeconfig admin.conf apply --filename app/
```

```bash
kubectl --kubeconfig admin.conf --namespace podinfo get pods,svc,ingress
```

## Step 4: verify

Once DNS for your hostname points at the Cozystack ingress:

```bash
curl --silent http://podinfo.demo.example.com/ | head
```

You should get the podinfo JSON greeting. You can also open the hostname in a browser to see the podinfo UI.

## Cleanup

Remove the application from the guest cluster:

```bash
kubectl --kubeconfig admin.conf delete --filename app/
```

Remove the tenant cluster and its worker pool from the management cluster (this deletes the guest control plane, etcd and worker nodes):

```bash
kubectl --namespace tenant-root delete kubernetesnodes.apps.cozystack.io demo-md0
kubectl --namespace tenant-root delete kubernetes.apps.cozystack.io demo
```

## Notes

- **Ingress exposure.** `addons.ingressNginx.exposeMethod: Proxied` publishes the tenant ingress through the parent Cozystack ingress: every hostname in `addons.ingressNginx.hosts` is routed down to this tenant cluster. Use `LoadBalancer` instead if you want a dedicated external address.
- **Host must match.** The hostname in `tenant/kubernetes.yaml` (`addons.ingressNginx.hosts`) and in `app/ingress.yaml` (`rules[].host`) must be identical, otherwise the parent routes the request but the tenant ingress has no rule for it.
- **ingressClassName.** The tenant ingress addon installs a controller with class `nginx`; `app/ingress.yaml` uses it.
- **etcd placement.** `etcd.replicas: 3` gives a highly available control plane, but the three members spread across three distinct nodes and each needs a volume from the cluster's default StorageClass. If that StorageClass is not present on at least three nodes, the third etcd member stays Pending and the control plane never comes up. In that case either point etcd at a StorageClass that spans enough nodes, or set `etcd.replicas: 1`.
- **Sizing.** `controlPlane.replicas: 1` and one small worker keep this cheap for a lab. For production use `controlPlane.replicas: 2` (or 3) and size the node pool for your workload.
- **Kubernetes version.** `spec.version` accepts `v1.31` through `v1.35`. Keep the version in `tenant/kubernetes.yaml` and `tenant/kubernetes-nodes.yaml` identical.
