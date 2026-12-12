# 07. GCP 双节点 K3s 生产部署、Traefik 白名单、GitOps 与实战踩坑记录

> **记录时间**：2026-12-12  
> **环境基线**：GCP Compute Engine (`us-west1-b`, Debian 13, x86_64) · `work-server-1` (2C8G) + `work-server-2` (2C2G) · K3s `v1.37.3+k3s1` · `cert-manager v1.16.2` · `ArgoCD + Argo Rollouts`  
> **目标**：在有限云资源下搭建生产同构的 K3s 微服务底座，打通 GitHub Actions + `ghcr.io` + ArgoCD 自动化流水线，实现 WebUI 域名化 HTTPS + 特定 IP 白名单隔离，以及 ConfigMap 热更新导航面板。

---

## 一、 架构设计与资源规划

### 1. 非对称双机分工（同 Region 同 Zone）
* **地域与可用区原则**：两台机器必须放在同一 Region（推荐同一 Zone，GCP 同 Zone 内网通信 **$0 流量费**、延迟 < 1ms）。跨洲或跨 Zone 部署会导致高频 DB/Redis 调用延迟与流量成本上升。
* **节点职责隔离**：
  * **`work-server-1`（2C8G，K3s Server 核心底座）**：运行 `PolarisMesh`（Server + Console）、`MySQL 8.0`（`innodb_buffer_pool_size=1536M`）、`Redis 7.2`（`maxmemory=512mb`）、`RabbitMQ 3.13`、轻量 `Prometheus`（保留 3 天）+ `Grafana`、精简版 `ArgoCD` + `Argo Rollouts` + `cert-manager`。实测常驻约 **3.3 GiB / 7.8 GiB**。
  * **`work-server-2`（2C2G，K3s Agent 边缘入口）**：加入集群时立即打上污点 **`role=edge:NoSchedule`**，仅调度 `Traefik` 入口网关、边缘静态导航面板（`nav-dashboard`）及未来无状态网关副本，严禁重型组件漂移过来。实测常驻约 **~600 MiB / 1.9 GiB**。

### 2. 系统与磁盘关键调优
* **Swap 兜底**：小内存节点务必创建 **2GB Swap** 并设置 `vm.swappiness=10`，防止突发尖刺直接触发 OOM Killer 强杀 MySQL。
* **GCP 磁盘选型**：GCP `pd-balanced` 为 6 IOPS/GB、`pd-ssd` 为 30 IOPS/GB（IOPS 与容量线性挂钩）。系统盘至少 **30–40 GB**，避免触发 Kubelet 85% `DiskPressure` 驱逐或过低 IOPS 卡顿。
* **GCP 静态 IP 计费**：VM 运行中时静态 IP 与动态 IP 同价（$0.005/hr）；VM 关机（Stopped）时静态 IP 仍继续计费；删机后未释放的闲置静态 IP 会按双倍（$0.010/hr）计费。

---

## 二、 核心落地配置要点

### 1. ArgoCD 精简瘦身（Non-HA，节省 ~250–300MB）
对非企业多租户场景，安装 ArgoCD 官方清单后直接缩容非核心控制器：
```bash
kubectl scale deployment argocd-dex-server argocd-notifications-controller argocd-applicationset-controller -n argocd --replicas=0
```
仅保留 `application-controller`、`repo-server`、`server`、`redis` 四个核心组件（常驻约 ~600–750MB）。

### 2. Traefik 保留真实客户端源 IP（`IPAllowList` 生效关键）
在 K3s 中，若默认使用 `svclb-traefik`（`externalTrafficPolicy: Cluster`）或 `hostPort`，请求经过 kube-proxy / CNI `portmap` 转发时会被 SNAT 成集群内网 IP（`10.42.x.x`），导致 `IPAllowList` 失效。

**正确解法**：通过 `/var/lib/rancher/k3s/server/manifests/traefik-config.yaml` 将 Traefik 固定到边缘节点 `work-server-2`，启用 `hostNetwork: true` 直接监听宿主机 `80/443`：
```yaml
apiVersion: helm.cattle.io/v1
kind: HelmChartConfig
metadata:
  name: traefik
  namespace: kube-system
spec:
  valuesContent: |-
    hostNetwork: true
    deployment:
      dnsPolicy: ClusterFirstWithHostNet
    ports:
      web:
        port: 80
      websecure:
        port: 443
    securityContext:
      runAsNonRoot: false
      runAsUser: 0
      capabilities:
        drop: [ALL]
        add: [NET_BIND_SERVICE]
    nodeSelector:
      kubernetes.io/hostname: work-server-2
    tolerations:
      - key: "role"
        operator: "Equal"
        value: "edge"
        effect: "NoSchedule"
```

### 3. “公用镜像 + ConfigMap” vs “自定义镜像流”
* **极简单页工具（如 `prod-nav-dashboard`）**：使用 `nginx:alpine` + 目录挂载 `ConfigMap (nav-services)`（不用 `subPath`），配合 Nginx `Cache-Control: no-store`。修改 `services.json` 后约 30 秒内热生效，**0 镜像重编、0 Pod 重启、无需 `ghcr-secret`**；CI 仅需做 JSON/YAML 校验即可。
* **业务微服务 / 复杂前端**：受限于 ConfigMap 1MB 上限且需编译，必须走 `GitHub Actions → ghcr.io (sha-xxx 不可变标签) → ArgoCD/Rollouts` 自定义镜像流。

---

## 三、 常见踩坑与解决方案 (Pitfalls & Troubleshooting)

1. **ArgoCD CRD 安装报注解超长**
   * **报错**：`The CustomResourceDefinition "applicationsets.argoproj.io" is invalid: metadata.annotations: Too long: may not be more than 262144 bytes`
   * **原因**：`kubectl apply` 客户端保存的 `last-applied-configuration` 注解超过 K8s 256KB 上限。
   * **解决**：改用服务端应用 `kubectl apply --server-side --force-conflicts`。

2. **MySQL 初始化挂载 Goose 迁移脚本后表全部消失**
   * **现象**：挂载 `deploy/migrations/00001_init_schema.sql` 到 `/docker-entrypoint-initdb.d/` 后，库存在但 `SHOW TABLES` 为空。
   * **原因**：文件末尾包含 `-- +goose Down` 及其下的 `DROP TABLE IF EXISTS ...`，MySQL 官方镜像会从头到尾执行整个文件，导致建完表又被 `Down` 段删掉。
   * **解决**：初始化导入时截断 `-- +goose Down` 及之后的内容（`sed '/-- +goose Down/,$d'`）。

3. **RabbitMQ 就绪探针频繁超时**
   * **报错**：`Readiness probe failed: command timed out: "rabbitmq-diagnostics -q ping" timed out after 1s`
   * **原因**：在 500m CPU 限额下每次启动 Erlang CLI 耗时易超过默认的 1s `timeoutSeconds`。
   * **解决**：将 `readinessProbe` 改为轻量的 `tcpSocket: port: 5672`。

4. **Polaris WebUI 域名打开只显示 `Polaris Server` 且接口 500**
   * **原因**：`polaris-server:8090` 是后端 OpenAPI，控制台界面在独立的 `polarismesh/polaris-console` 镜像（`8080` 端口）；且 `polaris-console` 默认读取 `polaris-console.yaml` 中的 `127.0.0.1:8090`，不识别 `POLARIS_SERVER_HOST` 环境变量。
   * **解决**：独立部署 `polaris-console`，启动命令先 `sed` 替换 `polaris-console.yaml` 中的 `127.0.0.1:8090` 与 `127.0.0.1:9090` 为集群 Service DNS，Ingress 指向 `polaris-console:8080`。

5. **ArgoCD 放在 Traefik HTTPS 后端重定向死循环**
   * **现象**：浏览器访问 ArgoCD 域名报 `ERR_TOO_MANY_REDIRECTS`。
   * **解决**：在 `argocd-cmd-params-cm` 中配置 `server.insecure: "true"` 并重启 `argocd-server`，由 Traefik 统一做 TLS 终结。

6. **GitHub Actions 推送 `ghcr.io` 报仓库名非法**
   * **报错**：`ERROR: failed to build: invalid tag "ghcr.io/FrontTechLeo/...": repository name must be lowercase`
   * **解决**：GHCR 镜像路径强制全小写，Workflow 中使用 `tr '[:upper:]' '[:lower:]'` 转换 `${{ github.repository_owner }}`。

7. **本地代理多出口导致 `IPAllowList` 偶发 `403 Forbidden`**
   * **现象**：`curl ifconfig.me` 查到的 IP 已加入白名单，但访问业务域名依然返回 `403`。
   * **排查**：在入口节点 `tcpdump` 抓包发现本地代理按规则/负载均衡走了不同的出口 IP。
   * **解决**：将管理后台域名在本地代理中设为 **直连（Direct）** 或固定走单一静态出口节点。

---

## 四、 关键经验总结 (Lessons Learned)
1. **单机起步也直接用 K3s**：即使初期只有 1 台 8GB 机器，直接装单节点 K3s Server 并在有状态组件上加 `nodeSelector`，未来加第 2 台机只需一条 `k3s agent` 命令即可零停机、零数据迁移扩容。
2. **Pull 模式 GitOps 更安全**：ArgoCD 在集群内主动拉取 GitHub 私有库，无需将 K3s `6443` 端口暴露给公网 CI。
3. **明文凭据绝不入库**：DB/MQ 密码、GitHub PAT 与 Cloudflare Token 统一通过集群 `Secret` 或本机受保护文件（`chmod 600`）管理，前端静态导航页同样不存储任何账号密码。
