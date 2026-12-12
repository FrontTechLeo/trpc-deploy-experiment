# 实施知识经验沉淀库 (Knowledge Base)

本目录用于沉淀 **tRPC-Go 微服务与生产级治理体系在本地落地过程中** 的所有知识经验、最佳实践、踩坑记录及排错手册。

---

## 沉淀规范与准则

为了保证团队知识沉淀的系统性与可持续维护性，后续所有技术实践建议遵循以下沉淀规范：

1. **命名规范**：
   - 编号 + 业务/主题短语，例如 `01-environment-setup.md`、`02-polaris-standalone-setup.md`。
   - 专项故障分析与排障记录统一命名为 `troubleshooting-<date>-<issue>.md`。
2. **文档结构模板**：
   - **背景与目标**：解决什么问题，预期达成什么效果。
   - **技术方案与关键配置**：具体配置文件、代码片段或命令行步骤。
   - **常见踩坑与解决方案 (Pitfalls & Troubleshooting)**：记录遇到的具体错误日志、原因分析与修复手段。
   - **关键经验总结 (Lessons Learned)**：架构决策或开发调试的最佳实践提炼。
3. **版本同构与可重现**：
   - 记录具体的软件版本号（如 `Go 1.24.11`、`Polaris v1.16`、`Docker 27.x`）。
   - 提供可直接复制粘贴并在本地干净环境复现的命令与配置。

---

## 知识库索引

| 序号 | 文档名称 | 核心内容 | 状态 |
|---|---|---|---|
| 01 | [本地开发环境配置与依赖避坑指南](01-environment-setup.md) | Ubuntu 环境下 Docker、Docker Compose、Go 1.24 配置与国内镜像加速 | 已完成 |
| 02 | [北极星单机版部署与 tRPC 接入实践](02-polaris-standalone-setup.md) | PolarisMesh standalone 容器部署、配置中心热更新与路由规则验证 | 已完成 |
| 03 | [轻量化可观测体系搭建经验](03-observability-quickstart.md) | Loki + Vector + Prometheus + Jaeger 资源控制与 Trace-to-Log 联动 | 已完成 |
| 04 | [生产环境选型分析：K3s vs Docker Compose 深度对比](04-k3s-vs-docker-compose-production.md) | 深入剖析生产环境下 K3s 相比 Docker Compose 的高可用、平滑升级、弹性伸缩优势与双模演进路线 | 已完成 |
| 05 | [湖仓一体分析、ClickHouse 实时数仓、TiDB 分布式数据库与 DuckDB 联邦查询实践](05-lakehouse-duckdb-clickhouse-tidb.md) | ClickHouse 实时 OLAP、MinIO S3 Parquet 列式存储、DuckDB Serverless 离线报表与 TiDB 跨源联邦查询实战 | 已完成 |
| 06 | [Gitea + Drone CI 部署、OAuth 2.0 联动避坑与生产主机通用落地指南](06-gitea-drone-oauth-production-guide.md) | 深度解析容器域名泄漏 (NXDOMAIN)、PKCE 强制校验拦截 (invalid_request)、宿主机回环防火墙以及生产通用部署模板 | 已完成 |
| 07 | [GCP 双节点 K3s 生产部署、Traefik 白名单、GitOps 与实战踩坑记录](07-gcp-k3s-production-deployment-and-pitfalls.md) | GCP 双机分工、ArgoCD 瘦身、Traefik 保留真实源 IP、ConfigMap 热更新方案与 7 项实战排障沉淀 | 已完成 |
