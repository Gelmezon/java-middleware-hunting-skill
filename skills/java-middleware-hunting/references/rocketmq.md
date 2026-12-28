# RocketMQ：消息队列

## 端口与入口

- **NameServer** 默认 9876；
- **Broker** 默认 10911（业务端口）、10909（VIP）、10912（HA）；
- 5.x Proxy / Controller、RocketMQ Dashboard（常见 8080/8180）端口看部署；
- Dashboard 默认凭据各版本/发行版有 `admin/password`、`admin/admin` 等，以对应版本文档/成功响应为准。
- Nacos / Spring 配置里：`rocketmq.name-server`、`spring.rocketmq.name-server`、
  `namesrvAddr`、`spring.cloud.stream.rocketmq.binder.name-server`。

## 指纹 / 版本

- Dashboard 标题、JS bundle 的 `rocketmq` 版本、`/cluster/list.query` 等 Dashboard API
  （路径随版本）；
- Broker / NameServer 端口的二进制协议（`MQVersion` 等）；
- Actuator/env、配置文件、jar/pom 中的 `rocketmq-spring-boot-starter`、`rocketmq-client` 版本。

## 高价值面

1. **Dashboard 未授权/默认口令**：集群、Topic、Consumer Group、Broker 配置、消息查询；
2. **消息内容**：业务消息常含 Token、手机号、内部地址、OTP、订单/设备数据；先只读少量；
3. **NameServer/Broker 未授权**：配置更新接口历史上可 RCE
   （CVE-2023-33246、CVE-2023-37582 等；版本按情报库核实）；
4. **ACL / 鉴权**：4.x/5.x 的 acl 是否启用、账户是否存在、默认配置；
5. **Dashboard 写操作**：重发、发测试消息、改配置、删 Topic 都是状态变更，验证前确认可回退。

## 推荐测试顺序

1. 9876 NameServer 可达性 -> 版本/集群信息（如可得）；
2. Dashboard 端口/登录 -> 默认凭据少量尝试 -> 读 cluster/topic/consumer；
3. 读 1–3 条目标业务相关消息的元数据/摘要，必要时再读 body；
4. 查 ACL 与版本相关公告；未授权 RCE 只在授权且能证明回显/OOB 时报告；
5. 如走 Spring Cloud Stream / SCA RocketMQ，回看 Actuator `/actuator/bindings`、
   Nacos 配置里的 destination / group / broker 地址。

## 误报

- Dashboard 登录页 200 ≠ 登录成功；消息列表空 ≠ 没权限；
- 有版本号和高危 CVE 只是线索；必须核对 4.x/5.x、ACL、暴露端口与行为；
- 不要把消费组/主题名直接当敏感数据；泄露需具体字段和影响。
