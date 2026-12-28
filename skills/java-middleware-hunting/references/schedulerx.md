# SchedulerX：阿里云分布式任务调度

## 是什么

Spring Cloud Alibaba 的定时任务接入之一；通常是**客户端接入阿里云托管服务**，不是本地
自建 scheduler 的 Web 应用。2025 版 SCA 表中对应 1.13.3 / 1.13.1。

## 入口 / 指纹

- 依赖 `spring-cloud-starter-alibaba-schedulerx` / `schedulerx-client`（按版本）；
- 配置前缀通常在 `spring.cloud.schedulerx.*`（以目标版本配置为准）：
  **endpoint、namespace、groupId、appKey、accessKey、secretKey**（也可能由环境变量 / RAM 角色提供）；
- console 在阿里云控制台，公网 Web 蛇形入口通常不来自目标；
- 在 Nacos 配置、`/actuator/env`、`/actuator/configprops`、heapdump、进程环境搜索；
- 不是在 Nacos 中的 “schedulerx” 就一定能打；先区分 SchedulerX 和 XXL-JOB。

## 高价值面

- **AK/SK 泄露**：AccessKey ID / Secret、RAM 角色 / STS token；
  影响可能从应用升级到**阿里云账号/资源**，但必须按题目授权范围评估；
- **namespace / group / appKey**：能确定应用的任务分组、所属环境和云账号边界；
- **自建场景**：部分企业用 SchedulerX 的私有化/兼容实现，需额外核实端口和 console。
- 从配置里可继续找 RDS、Redis、OSS、SLS、MSE 等 endpoint/账号。

## 验证纪律

- 对 AK/SK 先用只读 API（例如查任务列表/命名空间），不要在未授权时创建/删除任务；
- 记住这可能是“线下配置泄漏”而非目标 HTTP 漏洞；报告写清来源文件/配置 dataId；
- 不在报告里完整回显 Secret，保留指纹和可用性证明；
- 有 AK/SK 不代表就是阿里云 root，记录实际权限和影响的资源。

## 误报

- 只匹配到 `schedulerx` 字样不等于 Token 有效；
- 关键字段可能通过 RAM Role 获取，不在明文配置里；
- 云控制台的公网暴露面不在目标资产里；如要测试云 API，先确认授权覆盖。
