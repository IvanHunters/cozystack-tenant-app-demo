# Dashboard walkthrough

This is the point-and-click version of the lab. Instead of applying the `tenant/` manifests with `kubectl`, you create the tenant Kubernetes cluster and its worker pool from the Cozystack Dashboard, pull the cluster's kubeconfig, connect to it with `kubectl` through OIDC (`kubelogin`), and deploy the sample app into it.

The `kubectl`-only path is in the [README](../README.md). This guide and that one end at the same place: podinfo served through the tenant ingress.

## About the screenshots

The images below are placeholders. Drop your own captures into `docs/images/` using the file names referenced here. Capture them on a clean cluster and crop out anything cluster-specific (real hostnames, tenant names, user emails) before committing, since this is a public repository.

## Prerequisites

- A Cozystack management cluster, version **v1.8.0 or newer**, and access to its Dashboard.
- A tenant you can deploy into (for example `tenant-root`), and dashboard sign-in for it.
- For the `kubelogin` access path: the platform must have the OIDC server enabled (`authentication.oidc.enabled`). See the [Cozystack OIDC docs](https://cozystack.io/docs/operations/oidc/enable_oidc/). Without it, use the `admin.conf` break-glass path in Step 6 instead.
- `kubectl` on your machine, plus [krew](https://krew.sigs.k8s.io/) for installing the `kubelogin` plugin.
- A DNS name that resolves to the Cozystack ingress and is routed to this tenant cluster. This guide uses `podinfo.demo.example.com` as a placeholder.

## Step 1: open the Dashboard and switch to your tenant

Sign in to the Cozystack Dashboard. Depending on how the platform is configured you either land on an OIDC login button that redirects you to Keycloak, or a token login where you paste the token from your tenant kubeconfig.

Once in, switch the active tenant to the one you deploy into (for example `tenant-root`) using the tenant switcher.

![Dashboard tenant switcher](images/01-tenant-switch.png)

_Screenshot: the Dashboard with the tenant switcher set to your tenant._

## Step 2: create the tenant Kubernetes cluster

Open the **Catalog** tab, find the **Kubernetes** application, and click **Deploy**.

![Catalog with the Kubernetes application](images/02-catalog-kubernetes.png)

_Screenshot: the Catalog tab, Kubernetes application selected._

The deploy form has a **Visual editor** and a **YAML editor**; you can switch between them. Set the following:

- **Name**: `demo`. This cannot be changed after the cluster is deployed.
- **Version**: a Kubernetes minor from `v1.31` to `v1.35` (this lab uses `v1.33`).
- **Storage class**: `replicated` (cannot be changed after creation).
- **etcd replicas**: `3` for a highly available control plane, or `1` for a single-node or small cluster. Three members spread across three distinct nodes and each needs a volume from the cluster's default StorageClass; if that class is not present on at least three nodes the third member stays Pending.
- **Ingress controller**: enable the ingress-nginx addon, set its expose method to `Proxied`, and add your hostname (`podinfo.demo.example.com`) to its hosts list. `Proxied` publishes the tenant ingress through the parent Cozystack ingress.
- **cert-manager**: enable it if you want TLS certificates inside the tenant cluster.

![Kubernetes deploy form](images/03-kubernetes-deploy-form.png)

_Screenshot: the Kubernetes deploy form with name, version, storage class, etcd and the ingress addon set._

If you want `kubectl` access over OIDC (Step 7), switch to the **YAML editor** and add an `oidc` block. In `System` mode the cluster trusts the platform Keycloak realm and binds the users you list by email:

```yaml
spec:
  oidc:
    mode: System
    users:
      - email: you@example.com
        role: admin   # binds to ClusterRole/cluster-admin; "view" binds to ClusterRole/view
```

Click **Deploy**.

## Step 3: create the worker node pool

Since Cozystack v1.8.0 the Kubernetes application creates no worker nodes on its own. Worker pools are a separate resource, one per pool, each named `<cluster>-<pool>` and pointing at its cluster.

Back in the **Catalog**, find the **Kubernetes Nodes** application and click **Deploy**. Set:

- **Name**: `demo-md0` (the `<cluster>-md0` naming is what ties the pool to the `demo` cluster).
- **Cluster**: `demo`.
- **Min replicas**: `1` (at least one, or the ingress controller has nowhere to run).
- **Roles**: add `ingress-nginx` so the ingress controller schedules onto this pool.
- **Instance type / disk size / storage class**: small values are fine for a lab (for example `u1.medium`, `20Gi`, `replicated`).
- **Version**: keep it equal to the cluster version (`v1.33`).

![Kubernetes Nodes deploy form](images/04-kubernetes-nodes-form.png)

_Screenshot: the Kubernetes Nodes deploy form for `demo-md0`._

Click **Deploy**.

## Step 4: wait for the cluster to become Ready

Open the `demo` application page in the Dashboard and watch its status. Wait until the control plane, etcd, the worker node and the ingress controller are all up and the cluster reports Ready.

![Kubernetes application status](images/05-cluster-ready.png)

_Screenshot: the `demo` application page showing a Ready cluster._

## Step 5: locate the kubeconfig in the Dashboard

Open the `demo` application page and go to its **Secrets** tab. You will see several kubeconfig files:

- `admin.conf`: standard kubeconfig for the cluster.
- `super-admin.conf`: extended permissions, for troubleshooting and maintenance.

If you enabled OIDC in Step 2, the platform also writes an OIDC kubeconfig into a Secret named `kubernetes-demo-oidc-kubeconfig` in your tenant namespace. That file contains the cluster CA, the external API server URL, and a `kubectl oidc-login` exec block.

![Secrets tab with kubeconfig files](images/06-secrets-kubeconfig.png)

_Screenshot: the Secrets tab of the `demo` application page._

## Step 6: fetch the kubeconfig

**OIDC path (recommended).** Fetch the OIDC kubeconfig from the management cluster:

```bash
kubectl --namespace tenant-root get secret kubernetes-demo-oidc-kubeconfig \
  --output=jsonpath='{.data.kubeconfig}' | base64 -d > demo.kubeconfig
```

**Break-glass path (no OIDC).** If the platform has no OIDC server, use the static admin kubeconfig instead and skip Step 7:

```bash
kubectl --namespace tenant-root get secret kubernetes-demo-admin-kubeconfig \
  --output=go-template='{{ printf "%s\n" (index .data "admin.conf" | base64decode) }}' > demo.kubeconfig
```

## Step 7: install kubelogin and connect

Install the `kubelogin` plugin:

```bash
kubectl krew install oidc-login
```

Make the first call against the guest cluster. `kubectl oidc-login` opens the Keycloak login page in your browser on `localhost:8000` (falling back to `localhost:18000`), captures the token, and caches it locally. Later calls are silent until the token expires:

```bash
kubectl --kubeconfig demo.kubeconfig get nodes
```

The worker node should report `Ready`.

Note on CA: the generated kubeconfig carries the API server CA but not the OIDC issuer CA. If your Keycloak uses a private CA, pass it to `kubelogin`; see the [Cozystack private CA docs](https://cozystack.io/docs/operations/oidc/self-signed-certificates/).

## Step 8: deploy the application into the guest cluster

Edit `app/ingress.yaml` and set `spec.rules[0].host` to the hostname you configured in Step 2. Then apply the `app/` manifests against the guest cluster:

```bash
kubectl --kubeconfig demo.kubeconfig apply --filename app/
```

```bash
kubectl --kubeconfig demo.kubeconfig --namespace podinfo get pods,svc,ingress
```

## Step 9: verify

Once DNS for your hostname points at the Cozystack ingress:

```bash
curl --silent http://podinfo.demo.example.com/ | head
```

You should get the podinfo JSON greeting, and the hostname opens the podinfo UI in a browser.

## Cleanup

Remove the application from the guest cluster:

```bash
kubectl --kubeconfig demo.kubeconfig delete --filename app/
```

Delete the worker pool and then the cluster. Order matters: delete pools before the cluster they belong to. You can do this from each application's page in the Dashboard (the delete action), or from the management cluster:

```bash
kubectl --namespace tenant-root delete kubernetesnodes.apps.cozystack.io demo-md0
kubectl --namespace tenant-root delete kubernetes.apps.cozystack.io demo
```
