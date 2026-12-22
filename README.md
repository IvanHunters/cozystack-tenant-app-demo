# Cozystack tenant app demo

A minimal, copy-and-adapt example that shows how to provision a tenant Kubernetes cluster on [Cozystack](https://cozystack.io), enable an ingress controller inside it, and deploy an application reachable through that ingress.

The sample application is [podinfo](https://github.com/stefanprodan/podinfo), a tiny web service with a UI, `/healthz`/`/readyz` probes and `/metrics`, handy for confirming that ingress actually routes traffic to your pods.

## Layout

```text
tenant/kubernetes.yaml   # tenant K8s cluster (applied to the MANAGEMENT cluster)
app/namespace.yaml       # app resources (applied INSIDE the guest cluster)
app/deployment.yaml
app/service.yaml
app/ingress.yaml
```

There are two clusters in play:

- **Management cluster**: the Cozystack installation. You apply `tenant/kubernetes.yaml` here, in your tenant namespace. It creates a guest Kubernetes cluster.
- **Guest cluster**: the tenant Kubernetes cluster that just got created. You apply everything under `app/` here.

## Prerequisites

- Access to a Cozystack management cluster with a tenant namespace (e.g. `tenant-root`).
- `kubectl` configured against that management cluster.
- A DNS name that resolves to the Cozystack ingress and that you will route to this tenant cluster. Replace the `podinfo.demo.example.com` placeholder everywhere.

## Step 1: create the tenant Kubernetes cluster

Edit `tenant/kubernetes.yaml` and replace the two placeholders:

- `metadata.namespace`: your tenant namespace.
- `spec.addons.ingressNginx.hosts[0]`: the hostname you will serve the app on.

Then apply it to the **management** cluster:

```bash
kubectl apply --filename tenant/kubernetes.yaml
```

Watch it come up (control plane, worker node, ingress controller):

```bash
kubectl --namespace tenant-root get kubernetes.apps.cozystack.io demo --watch
```

Wait until it reports `Ready`. The single worker node group carries the `ingress-nginx` role, so the ingress controller runs on it; the group must have at least one replica (`minReplicas: 1`) or the controller stays Pending.

## Step 2: get the guest cluster kubeconfig

From the **management** cluster (replace `tenant-root` and `demo` as needed):

```bash
kubectl get secret --namespace tenant-root kubernetes-demo-admin-kubeconfig \
  -o go-template='{{ printf "%s\n" (index .data "admin.conf" | base64decode) }}' > admin.conf
```

Check you can reach the guest cluster:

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

Remove the whole tenant cluster from the management cluster (this deletes the guest control plane and worker nodes):

```bash
kubectl --namespace tenant-root delete kubernetes.apps.cozystack.io demo
```

## Notes

- **Ingress exposure.** `addons.ingressNginx.exposeMethod: Proxied` publishes the tenant ingress through the parent Cozystack ingress: every hostname in `addons.ingressNginx.hosts` is routed down to this tenant cluster. Use `LoadBalancer` instead if you want a dedicated external address.
- **Host must match.** The hostname in `tenant/kubernetes.yaml` (`addons.ingressNginx.hosts`) and in `app/ingress.yaml` (`rules[].host`) must be identical, otherwise the parent routes the request but the tenant ingress has no rule for it.
- **ingressClassName.** The tenant ingress addon installs a controller with class `nginx`; `app/ingress.yaml` uses it.
- **Sizing.** `controlPlane.replicas: 1` and one small worker keep this cheap for a demo. For production use `controlPlane.replicas: 2` (or 3) and size the node group for your workload.
- **Kubernetes version.** `spec.version` accepts `v1.31` through `v1.35`.
