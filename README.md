# Grafana Loki for TOS 7

Grafana Loki 集中保存带标签的应用日志，并使用 LogQL 查找所需记录。此包使用 Grafana Loki 3.7.10 官方镜像，支持 x86_64 和 aarch64 TNAS。[Loki 文档](https://grafana.com/docs/loki/latest/)

## 首次连接

1. 在 TOS 安装 Docker Engine 后启动 Loki，打开 `http://<NAS-IP>:3100/ready` 检查状态。此单机配置未启用身份校验，请用 NAS 防火墙限制该端口的访问范围。
2. 将 Grafana Alloy 等采集器的 Loki 写入地址设为 `http://<NAS-IP>:3100/loki/api/v1/push`。为日志流设置来源标签，例如 `service`，便于查询。
3. 在已有的 Grafana 实例添加 **Loki** 数据源，URL 填 `http://<NAS-IP>:3100`。在 Explore 用类似 `{service="my-app"}` 的 LogQL 选择器查看日志。[LogQL 文档](https://grafana.com/docs/loki/latest/query/) · [配置 Alloy](https://grafana.com/docs/alloy/latest/reference/components/loki/loki.write/)

## 数据与备份

Loki 将日志块和索引写入 TOS 挂载到 `/loki` 的应用目录。停止 Loki 后，在 Docker 管理器中查看并备份宿主源目录，保留权限。请定期检查存储空间，此包未开启自动清理。

[安装包与 SHA-256 校验文件](https://github.com/LuYifei-TOS-Apps/tos-grafana-loki/releases) · [上游项目](https://github.com/grafana/loki)

[隐私政策](PRIVACY.md)
