# Install SandDock

Use Helm to deploy SandDock on DCE 5.0. This example uses the default cluster discovery settings, bundled database, and object storage.

## Prerequisites

- Install Helm 3.8 or later and run `kubectl config get-contexts` to identify your clusters.
- In the global cluster, install Container Management, Global Management, and the portal gateway. Register the member clusters. The gateway must preserve the Host header and request path and support WebSocket upgrades.
- Each member cluster needs Kubernetes 1.30 or later, the PodCertificateRequest and ClusterTrustBundle APIs, trust bundle projection, a default storage class, and a CNI plugin that enforces NetworkPolicy.
- Check that workers can pull component and template images. Node policies must allow the workers to use `SYS_ADMIN` and `NET_ADMIN` with seccomp and AppArmor set to `Unconfined`.

## Install the runtime in each member cluster

Replace `member-cluster` and `global-cluster` with your context names. Set the release version for each chart separately. Run the following commands for each cluster that hosts sandboxes.

```bash
MEMBER_CONTEXT=member-cluster
SUBSTRATE_VERSION='<version>'

helm upgrade --install substrate \
  oci://release.daocloud.io/sanddock/charts/sanddock-substrate \
  --version "$SUBSTRATE_VERSION" --kube-context "$MEMBER_CONTEXT" \
  --namespace ate-system --create-namespace \
  --wait --wait-for-jobs --timeout 15m
```

Keep the default namespace, `ate-system`, so SandDock can discover the runtime. Check the pods and verify that the WorkerPool reports `Resolved=True` with the expected number of ready replicas.

```bash
kubectl --context "$MEMBER_CONTEXT" -n ate-system get pods
kubectl --context "$MEMBER_CONTEXT" get workerpools.ate.dev -A
```

## Install the management service in the global cluster

By default, `systemAdminSubjects: ["*"]` in `config.inline` grants system management privileges to every user authenticated by the gateway. For a shared environment, export the chart values with `helm show values`, restrict `systemAdminSubjects` and `queryGrants` to the intended users, and pass the updated file with `-f`.

```bash
GLOBAL_CONTEXT=global-cluster
SANDDOCK_VERSION='<version>'

helm upgrade --install sanddock \
  oci://release.daocloud.io/sanddock/charts/sanddock \
  --version "$SANDDOCK_VERSION" --kube-context "$GLOBAL_CONTEXT" \
  --namespace sanddock-system --create-namespace --wait --timeout 5m
```

## Verify the installation

Sign back in to DCE 5.0 and open __Cloud Native AI__ → __Sandbox__. Confirm that the member cluster appears under __Clusters__. [Create a sandbox](quickstart.md) and verify that it reaches the running state.

If the cluster is missing, check its registration in Container Management and the runtime namespace.
If you can manage sandboxes but cannot open an application, check the portal gateway's `/sanddock-proxy/` route and WebSocket forwarding.
