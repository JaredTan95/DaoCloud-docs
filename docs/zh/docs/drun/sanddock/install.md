# 安装沙箱管理

本文介绍如何使用 Helm 在 DCE 5.0 中部署 SandDock。以下示例使用默认的集群发现方式、内置数据库和对象存储。

## 安装前检查

- 准备 Helm 3.8 或更高版本，执行 `kubectl config get-contexts` 确认集群上下文。
- 全局服务集群已安装容器管理、全局管理和门户网关，已纳管目标工作集群。网关需支持 WebSocket 升级并保留 Host 和请求路径。
- 工作集群使用 Kubernetes 1.30 或更高版本，已启用 PodCertificateRequest 和 ClusterTrustBundle API 及信任包投射，具备默认存储类和支持 NetworkPolicy 的网络插件。
- 工作节点可拉取组件和模板镜像。确认节点策略允许运行端的 Worker 使用 `SYS_ADMIN` 和 `NET_ADMIN`，并允许其 seccomp 和 AppArmor 配置为 `Unconfined`。

## 安装工作集群运行端

将 `member-cluster` 和 `global-cluster` 替换为实际上下文。分别设置两个 Chart 的发布版本号。对每个运行沙箱的集群执行以下命令。

```bash
MEMBER_CONTEXT=member-cluster
SUBSTRATE_VERSION='<version>'

helm upgrade --install substrate \
  oci://release.daocloud.io/sanddock/charts/sanddock-substrate \
  --version "$SUBSTRATE_VERSION" --kube-context "$MEMBER_CONTEXT" \
  --namespace ate-system --create-namespace \
  --wait --wait-for-jobs --timeout 15m
```

保留默认命名空间 `ate-system`，便于管理端发现服务。检查 Pod 和资源池，确认 WorkerPool 的 `Resolved` 为 `True`，就绪副本数达到预期。

```bash
kubectl --context "$MEMBER_CONTEXT" -n ate-system get pods
kubectl --context "$MEMBER_CONTEXT" get workerpools.ate.dev -A
```

## 安装全局管理端

默认配置 `config.inline` 中的 `systemAdminSubjects: ["*"]` 会将系统管理权限授予所有通过网关认证的用户。多用户环境中，请先使用 `helm show values` 导出管理端配置，按实际授权范围修改 `systemAdminSubjects` 和 `queryGrants`，并通过 `-f` 加载修改后的配置。

```bash
GLOBAL_CONTEXT=global-cluster
SANDDOCK_VERSION='<version>'

helm upgrade --install sanddock \
  oci://release.daocloud.io/sanddock/charts/sanddock \
  --version "$SANDDOCK_VERSION" --kube-context "$GLOBAL_CONTEXT" \
  --namespace sanddock-system --create-namespace --wait --timeout 5m
```

## 验证安装

重新登录 DCE 5.0，在 __云原生 AI__ 下进入 __沙箱管理__ 。在 __集群__ 中确认目标集群可见，然后[创建沙箱](quickstart.md)并确认其进入运行中状态。

若找不到工作集群，请核对容器管理的纳管状态及运行端的安装命名空间。
若能管理沙箱但无法打开应用，请检查门户网关的 `/sanddock-proxy/` 路由和 WebSocket 转发。
