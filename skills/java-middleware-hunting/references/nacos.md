# Nacos：注册中心 / 配置中心

授权测试。Nacos 是 SCA 项目里最高价值的入口：它既能列出服务（发现 Dubbo/HTTP 下游），
又保存配置（常含 DB、Redis、MQ、XXL-JOB、Seata、阿里云 AK/SK）。

## 版本与端口

| 版本 | 端口 / 入口 |
|---|---|
| 2.x | HTTP API 默认 8848；客户端 gRPC 9848；服务端 gRPC 9849；Raft 7848；console 通常随 8848、路径 `/nacos` |
| 3.x | server HTTP API 默认 8848；client gRPC 9848、server gRPC 9849、Raft 7848；**console 独立默认 8080**，默认不再带 `/nacos` 前缀（`nacos.console.port` / `nacos.console.contextPath` 可改） |
| 1.x / 旧版 | 主要是 8848 HTTP，常见 `/nacos` 控制台；没有 2.x 的 gRPC 端口 |

端口可被改、可被反向代理；先读页面/状态接口，不要只看端口猜。

## 指纹与版本

- `GET /nacos/`、`/nacos/v1/console/server/state`（2.x 常见；返回版本 / 鉴权信息）。
- `GET /nacos/v1/console/server/state` 的响应若只有一个版本字符串或 JSON，记录原样。
- 页面标题、JS、启动日志、“Nacos” 版权、默认登录框；3.x console 的根路径/端口与 2.x 不同。
- 状态接口不一定在所有版本/路径可用；结合 `Server` 响应、Nacos 客户端端口、服务端 API 行为判断。

## 高价值 API（2.x 常见路径）

先只做 GET，参数用分页限制；具体参数的版本差异以返回为准。

| 目的 | 路径 |
|---|---|
| 状态 / 版本 | `/nacos/v1/console/server/state` |
| 用户列表 | `/nacos/v1/auth/users?pageNo=1&pageSize=10` |
| 配置列表 | `/nacos/v1/cs/configs?dataId=&group=&pageNo=1&pageSize=10` |
| 某个配置 | `/nacos/v1/cs/configs?dataId=<id>&group=<group>` |
| 服务列表 | `/nacos/v1/ns/service/list?pageNo=1&pageSize=20` |
| 实例列表 | `/nacos/v1/ns/instance/list?serviceName=<service>` |
| 登录（若需） | `/nacos/v1/auth/login`（POST 用户名/密码，返回 accessToken） |

> 路径、参数名与鉴权方式在 1.x / 2.x / 3.x 及插件间不完全相同；401/403 先看响应体区分是
> 需要 token 还是无权限，不要误判成“接口不存在”。带 token 常用 `accessToken=` 或
> `Authorization: Bearer`，按目标版本测试。

## 鉴权面的检查顺序

1. **是否根本没开鉴权**：`nacos.core.auth.enabled=false` 在旧版/部分部署常见。
   看 `/nacos/v1/auth/users`、配置列表、服务实例是否匿名返回真实 JSON。
2. **默认口令**：历史常见 `nacos/nacos`；3.x 首次启动会初始化 console 管理员。
   密码尝试要限次数，避免锁号；不要用大字典在登录页滥炸。
3. **默认 JWT signing key（典型 Nacos 2.x，旧默认值**）：
   - 配置项（新）`nacos.core.auth.plugin.nacos.token.secret.key`：
     检查是否仍是公开默认的 Base64 key；
   - 旧键：`nacos.core.auth.default.token.secret.key`；
   - 历史默认值例子（官方安全公告/阿里云文档公开）：
     `SecretKey01234567890123456789012345678901234567890123456789012345678`；
   - 用默认 key 签 HS384 的 `sub=nacos` JWT（按目标版本/插件要求），拿 token 调用户/配置接口；
   - 验证：未带 token 与带 token 的响应差异 + 真实非空 JSON；不要只看“登录返回 200”。
4. **server identity / 旧绕过**：
   - `nacos.core.auth.server.identity.key` / `value` 默认值（常见默认 `serverIdentity` /
     `security`）是否没改；`User-Agent: Nacos-Server` 在旧 Nacos 是经典绕过，但只在版本适用时用。
   - 这些不是每个版本都成立，必须验证真实接口返回。
5. **历史漏洞**：如认证绕过类公告（Nacos 1.x/2.x、User-Agent 相关）用情报库查版本；
   不要把某个 CVE 当成“所有 Nacos 都能打”。

## 拿到配置后看什么

按 key 搜（只读，记录来源配置的 dataId/group）：

- `spring.datasource` / `jdbc:` / `druid` / `mysql` / `postgresql`；
- `spring.redis` / `redisson`；
- `rocketmq` / `spring.rocketmq` / `namesrvAddr`；
- `seata` / `tx-service-group`；
- `xxl.job` / `accessToken` / `admin.addresses`；
- `schedulerx` / `schedulerx.*`；`accessKey`、`secretKey`、`accessKeyId`、`accessKeySecret`；
- `spring.cloud`、`gateway` 路由、内部域名、`nacos`、`dubbo`、JWT、密码、`*_URL`。

配置里的凭据必须做**可用性验证**（能否登录/调用/读取），只贴出明文只算“信息暴露”；
如果没有必要，不要把整份配置粘进报告，脱敏但保留可复核位置/哈希。

## 常见链

- **Nacos → 配置 → MySQL → XXL-JOB → GLUE_SHELL → 定时任务**（最贴近国内企业常见链路）。
- Nacos → 服务列表 → Dubbo provider → 20880 / QoS 22222。
- Nacos → 配置 → Seata / RocketMQ / Redis / 阿里云 SchedulerX AK/SK。
- Nacos → gateway/后端内部域名 → Actuator / Swagger / 内网管理面板。

## 误报与边界

- 200 登录页、HTML 通用跳转不是 API 成功；要求 JSON 结构、字段或真实内容。
- 鉴权关闭时“能访问用户列表”也要确认非空/非演示；空数组不要当高价值。
- 版本 2.x 与 3.x 的 console 端口/路径不同；不要把 2.x `/nacos` 控制台直接套 3.x。
- 改动 Nacos 配置可能立即影响业务；只读优先。必须用授权+备份+可回退，并说明影响。
- Nacos 是配置中心，读配置会产生访问日志；低调模式用最少路径、低频率（`quiet`）。
- 不要把默认 key 的 Base64 原文随意回显在报告；写“默认 key 未更换”即可。
