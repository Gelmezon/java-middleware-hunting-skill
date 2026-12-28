# Spring Boot Actuator / Spring Cloud 组件

这些面常比单个中间件更高产：一个暴露的 Actuator 就能吐出 DB、Nacos、Seata、RocketMQ 的凭据，
再接到 SCA 组件。先查“有没有”，再查“版本/鉴权”，最后才验证具体漏洞。

## Spring Boot Actuator（P0）

### 端点清单

| 路径 | 价值 | 备注 |
|---|---|---|
| `/actuator` | 列出的 endpoint + 链接 | 基础入口；也可能 404/404 HTML |
| `/actuator/health` | 健康、组件状态、可能带主机/版本 | 不要只凭 200 判暴露 |
| `/actuator/info` | 应用信息、版本 | 常包含 `git`、build info |
| `/actuator/env` | 环境变量、配置、属性；可能含密码 | **高价值**；旧版或自定义可能脱敏/整值 |
| `/actuator/heapdump` | JVM heap（可大） | 下载后本地分析 token/密码/连接串；大文件先控流量 |
| `/actuator/mappings` | 路由/方法/参数类型 | 枚举隐藏 API、内部映射；也可能是大量 JSON |
| `/actuator/configprops` | 配置属性结构化 | 找连接串、地址、开关 |
| `/actuator/beans` | bean 依赖图 | 找库、组件、内部服务 |
| `/actuator/loggers` | 日志级别（GET/POST） | GET 只读；POST 改级别是变更 |
| `/actuator/threaddump` | 线程栈/类路径线索 | 低风险 |
| `/actuator/scheduledtasks` | 定时任务、方法名 | 找到调度执行入口/类名 |
| `/actuator/caches` | 缓存名 | 只读；清缓存不是只读 |
| `/actuator/sbom` | 依赖清单（新 Boot/配置后） | 可拿到准确组件版本 |
| `/actuator/gateway/routes` | Gateway 路由 | Gateway 专属，详见下 |
| `/actuator/jolokia` | JMX | 可能读/写 MBean；高风险 |
| `/actuator/shutdown` | **POST 关闭应用** | 不要随便调 |

也留意：

- 可能配置了 `management.server.port` / base-path / context-path（独立管理端口或路径）；
- Spring Boot 2.x / 3.x 默认暴露集合、端点路径与依赖不同；0.x/1.x 还有 `/env`、`/dump` 等；
- 200 但返回 Whitelabel / 登录页 / 网关兜底页不算 JSON endpoint；用 `Accept: application/json` 复核；
- `GET` 的 `/env` 也可能被脱敏或只返回部分 key；`heapdump` / `sbom` 需要相应暴露条件。

### 读什么

`env` / `heapdump` / `configprops` 中按关键词：`datasource`、`jdbc`、`redis`、`rocketmq`、
`seata`、`nacos`、`xxl`、`schedulerx`、`accessKey`、`secret`、`token`、`password`、
`spring.cloud`、`gateway`。凭据要验证可用性，不要只贴字符串。

`env` 的 `${...}` 占位符旧版可二次读取；确认是否已解析、是否对应真实值。

## Spring Cloud Gateway（P0）

### 入口

- `/actuator/gateway/routes`（查看路由定义）
- `/actuator/gateway/globalfilters`、`/actuator/gateway/routefilters`
- `POST /actuator/gateway/routes/{id}` 新增/修改路由，`DELETE` 删除，`POST /actuator/gateway/refresh`
  刷新；这些都是**变更**，先记录原路由，可回滚。

### 版本化问题

- **CVE-2022-22947**：启用并暴露 Gateway Actuator 时，通过路由定义中的 SpEL 表达式执行；
  对应老版本 Spring Cloud Gateway 3.1.x/3.0.x（具体区间查公告）。
- **2026 年**：`JsonToGrpcGatewayFilterFactory` 相关任意 Spring Resource location / 资源保持（DoS）
  以及转发头信任类问题（CVE-2026-47879、CVE-2026-47825、CVE-2026-59425 等）——必须按实际
  Gateway 版本与配置判断，不要把所有 Gateway 都当 RCE。
- 路由 predicate/filter 可泄露内部服务地址、上游路由、重写规则；先只读。

## Spring Cloud Config（P0）

- Config Server 端点：`/{application}/{profile}`、`/{application}-{profile}.yml`、
  `/{label}/{application}-{profile}.yml` 等（以版本/端点为准）。
- 后端有 native / git / vault / jdbc 等；native 文件路径或 label 处理不当会出现
  **目录穿越**（2026 年有多次 path traversal 公告，例：CVE-2026-40982 / CVE-2026-22739 /
  CVE-2026-47894；区域和版本以公告为准）。
- 读到配置后查 datasource、redis、rocketmq、nacos、xxl、AK/SK；加密 `{cipher}` 未解密不代表无价值。
- Git backend 注意仓库凭据 / 私有 Git 地址；可在 `/actuator/env`、`/actuator/configprops` 找到。
- Config Server 自身的 Spring Security：很多部署直接 Basic/无鉴权，先 GET；不要用改配置/刷新。

## Spring Cloud Function（P1）

- `spring-cloud-function-web` 的 HTTP 端点通常映射函数名；常见 `/functionRouter`；
  路由表达式 `spring.cloud.function.routing-expression`。
- **CVE-2022-22963**：routing-expression 的 SpEL 注入，受限条件下 RCE；
  其它版本/公告以情报库为准。没有 web 暴露或 routing-expression 时别硬套。
- 验证优先无副作用表达式回显，再 OOB；不要直接执行 `Runtime.exec` 的大命令。

## Spring Cloud Bus / Stream / OpenFeign / LoadBalancer

- **Bus**：`/actuator/busrefresh`、`/actuator/busenv`（若暴露）是消息总线级别的刷新/环境变更入口；
  执行会跨节点传播，是变更。
- **Stream**：`/actuator/bindings` 可看到 binding 名、目的地（Kafka/RabbitMQ）、消费组、状态；
  再回到消息中间件看 topic/queue 和数据。
- **OpenFeign**：本身少有通用未授权 RCE；更像 API 地图/客户端配置线索。查看 `/actuator`、
  路由/beans/env 中的 Feign 客户端、服务名、负载均衡地址。
- **LoadBalancer**：没有独立服务器面；从服务名/注册中心（Nacos）回查实例。

## 其他随行组件

- **Spring Boot Admin**：`/instances`、注册的实例、链接到各实例的 Actuator；可以当地图。
- **SpringDoc / Swagger / Knife4j**：`/v3/api-docs`、`/swagger-ui.html`、`/doc.html` 等
  （路径依赖版本/配置）；暴露隐藏 API、参数类型、内部域名。
- **Jolokia**：`/actuator/jolokia` 或独立 `/jolokia`；读 MBean、某些版本可用 Logback 等
  JNDI/写操作，先确认配置与 classpath。
- **H2 Console**、**Druid Monitor** 见 `enterprise-middleware.md`。

## 误报与安全

- 先只读：GET 优先；`shutdown`、`loggers` POST、Bus refresh、Gateway 写路由、Sentinel 规则写入、
  Nacos 改配置是变更。写入前备份并确认可回退。
- 版本匹配只是线索。Spring Cloud Gateway/Config/Function 的很多公告都依赖特定配置（Actuator、
  routing-expression、native 后端等），必须满足前置条件。
- 抓取 heapdump 文件可能很大；用 HEAD/范围下载/先看大小，记录文件哈希；读到的 secrets 脱敏。
- `actuator/env` 的 200 可能是登录页；`/actuator` 也可能被外网关掉而内网可访问。
