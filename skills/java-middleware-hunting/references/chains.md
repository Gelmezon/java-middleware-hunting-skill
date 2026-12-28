# 跨组件链

单点“Nacos 未授权”往往只是信息泄漏；“Nacos → 配置 → DB → 调度器” 才体现影响。
每条链都写前置条件、最小验证、只读备选、状态影响和证据。

## 1. Actuator → 凭据 → 中间件

```text
GET /actuator/env | /heapdump | /configprops | /mappings
    → 找 datasource / nacos / redis / rocketmq / seata / xxl / schedulerx / AK/SK
    → 在授权网络内验证对应组件（先只读）
```

- 证据：Actuator 原始响应/下载 hash、字段来源路径；不要贴完整 secret 的明文。
- `heapdump` 可能是 100 MB 级：先 HEAD/看大小，本地分析，不要在上下文里放大文件。
- 优先选能验证可用性的凭据（登录/API 200 + 真实 JSON）。

## 2. Nacos 默认 JWT → 配置 → MySQL → XXL-JOB → RCE

```text
Nacos 状态接口/指纹拿版本
→ 验证鉴权关闭或默认 JWT key 仍可用
→ 读 /nacos/v1/cs/configs（dataId/group）
→ datasource → MySQL（只读先查）
→ xxl_job_info / xxl_job_user / accessToken
→ XXL-JOB 管理员接口（无签名 Cookie 或登录）
→ 新建 GLUE_SHELL 任务 + 触发
→ joblog / 执行器 stdout / 文件回显证明
```

- 前置条件：Nacos 配置可达；默认 key/鉴权状态确证；MySQL 可达/凭据可用；XXL-JOB 管理端可达；
  有可用执行器；授权允许写入任务。
- 验证点：Nacos token 访问真实接口；`/jobinfo/pageList` 真实；`handle_code=200`；
  记录任务 ID、cron、执行器组、日志 ID、第一次手动/自动执行。
- 只读替代：只看配置/用户/Topic；要写任务前备份原状态并记录清理方法。
- 不要拿 Actuator 的旧 JWT 掩盖来源；每段证据分开记。

## 3. Nacos 服务表 → Dubbo / Gateway → 内网

```text
Nacos service/instance list
→ providers:Interface:version:group、host:port、dubbo/tri URL
→ QoS 22222 / Dubbo 20880 / Gateway 路由
→ 版本/序列化检查 → OOB / 无害回显
```

- Nacos 为 2.x/3.x 时接口/端口不同；3.x console 默认 8080。
- 先读 service 表，不要扫全网；记录 group/version 以确定 invoke 目标。
- Dubbo 的默认 QoS `qos.accept.foreign.ip=false` 只在部分部署能外连；
  Nacos 显示注册不等于实际网络可达。

## 4. Spring Cloud Config → 业务凭据 / 源码

```text
Config Server /{application}/{profile}
→ 读 datasource/redis/rocketmq/Nacos/XXL/AK
→ 对 native 后端按版本测试 path traversal（先只读已知文件）
→ 版本化查 2026 path traversal 公告
```

- 先确认 Git/native 后端；只读 profile 配置。`{cipher}` 是密文，别直接当明文。
- 读到仓库地址/凭据后不要 clone 无关私有库；授权内的源码才读。

## 5. Spring Cloud Gateway Actuator → SpEL / 内网

```text
GET /actuator/gateway/routes
→ 版本号 / Actuator 是否暴露
→ 旧版：CVE-2022-22947 SpEL（条件：Gateway Actuator enabled）
→ 或 2026 新版公告
→ 只读/回显，最后才写 route
```

- 写路由/刷新是变更；保存原路由、允许回滚。
- 路由会暴露内部 host；用内部 host 回查 Actuator/Nacos。

## 6. RocketMQ → 下游

```text
NameServer 9876 / Dashboard → cluster, topics, consumers
→ 读少量消息 → Token / URL / order / device / OTP
→ 按消息中线索验证下游 API/管理台
```

- 不要批量拉取消息造成数据外泄；只读授权范围内必要字段。
- Dashboard 默认凭据随版本；先登录成功再读，记录原样。

## 7. Seata → Nacos / DB

```text
Seata registry.conf / Nacos 的 seata 配置
→ Nacos/Eureka/Consul/ZK registry、store.db/redis
→ global_table / branch_table / undo_log（只读）
→ 查 Seata 版本 + auth 状态 → 历史反序列化
```

- 事务表可能体量大，别整表导出；只查相关 row key/limit。
- Seata 版本与 CVE-2024-22399 等适用条件必须核对。

## 8. Actuator / 日志 → Log4j2 / Jolokia / 其他

```text
Actuator env/loggers/beans
→ Log4j2 依赖/参数可达 → JNDI OOB
→ 或 Jolokia MBean → Logback JNDI 等
→ 用自有 OOB 收包验证
```

- 只能证明“能够触发”，不能只凭依赖版本。回显/OOB 的 URL 用唯一 nonce。

## 证据模板

```text
标题: 组件 + 版本 + 缺陷/配置 + 简短影响
前置: 网络可达 / 匿名 / 需登录 / 版本范围
入口: URL / port / 参数（不含真实密码）
请求: 去重后的最小请求
响应: 状态码 + 关键字段 / 哈希 / exchange id
验证: OOB / 无害回显 / 双流量 / 真实数据
影响: 能读什么 / 能改什么 / 能执行什么
修复: 版本升级 / 改配置 / 限制暴露面
误报检查: 登录页排除、未认证对照、版本确认
```

## 链路管理纪律

- **越界不追**：每一步回到任务 Scope；有新 host/port 先记录并经目标 gate。
- **只读优先**：Nacos 配置、Config property、Actuator env 都是低噪声；
  写任务/规则、发消息、改路由是变更。
- **不暴露凭据**：报告脱敏，保留可验证性（哈希、来源、能否调用）。
- **重现性**：保留原始工具调用/HTTP 流量；不要只在文本中复述。
- **强度分级**：只版本匹配 = low/medium 且标“行为未验证”；OOB 或回显 = 已验证；
  真正读到敏感数据/命令输出 = 高影响，要说明数据来源和边界。
