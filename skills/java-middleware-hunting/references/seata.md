# Seata：分布式事务

## 入口与版本

- **TC（Server）端口**：默认 **8091**；**Console** 常见 **7091**（版本/发行版可能有差）。
- Console 凭据：`seata-ctl` 的默认常量是 `seata/seata` 和 7091；
  部分发行版/文档也见 `admin/admin`。按目标版本/镜像说明先确认，再少量尝试。
- 版本指纹：Console 登录页、`/api/v1/...` 路由（按版本）、`seata-server` 启动日志、
  `io.seata` / `org.apache.seata` 包名、pom/SBOM。
- 与 Nacos 的关联：`registry.conf` / `file.conf` 中 registry（Nacos/Eureka/Consul/ZK 等）与
  config 地址。Nacos 配置里搜 `seata`、`tx-service-group`、`service.vgroupMapping`。

## 关键配置

- `registry.conf`：registry.type、Nacos serverAddr、namespace、group、cluster；
- `file.conf`：store.mode（file/db/redis）、table、datasource 配置；
- `server` 端 auth 开关 / 账号配置、事务存储（db/redis/file）、seata 私有协议端口；
- 业务端配置：`seata.enabled`、`tx-service-group`、`service.vgroup-mapping`、`registry` / `config`。

## 高价值面

1. **Console**：全局事务/分支事务、全局锁、配置；默认/弱口令，或 auth 关闭；
2. **TC 8091 私有协议**：历史反序列化（如 CVE-2024-22399：认证关闭、且无 client SDK 依赖条件下，
   可构造恶意序列化请求；受影响版本 1.0.0–1.8.0、2.0.0，修复见 1.8.1/2.1.0）。
   另外 Seata 2.4.0 还有旧公告；用情报库核对当前版本；
3. `registry.conf` 或 Nacos 里泄露的事务库 DB 账密 -> 读 `global_table` / `branch_table` / `undo_log`；
4. 只关注“事务协调”元数据，不要把读业务表当默认动作。

## 验证建议

- 先 `GET /` / console 页面、登录只读；不能登录也记录版本和 auth 是否开启（如能从接口看出）；
- 若怀疑反序列化，优先 OOB（DNS/HTTP）或无害回显；不要直接上会改数据的利用 payload；
- 记录端口是 8091 还是 7091，不要混淆；从 Nacos 拿到的 `serverAddr` 以真实配置为准。

## 误报

- Console 200 登录页不代表已登录；需要真实事务/配置页面或 API JSON；
- “默认账号”各版本/发行版不同，一定以目标版本或成功响应证明；
- 有版本号 + 存在反序列化公告 ≠ 环境可利用；需 auth 状态、协议可达、classpath 条件。
