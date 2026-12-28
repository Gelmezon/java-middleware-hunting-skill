---
name: java-middleware-hunting
description: "Spring Cloud Alibaba / Java 企业中间件 / 阿里云授权渗透专项。用于 Java 指纹已确认后，按版本矩阵与行为证据测试 Nacos、Sentinel、Seata、RocketMQ、SchedulerX、Spring Boot Actuator、Spring Cloud Gateway/Config/Function/Bus、Dubbo/HSF、Druid、Fastjson2、Shiro、Tomcat、XXL-JOB，以及 ECS 元数据、AccessKey、OSS、RAM、ACK、SLS、云 Redis 等阿里云常见攻击面。"
license: MIT
metadata:
  version: "0.2.0"
  updated: "2026-12-28"
  upstream: "https://github.com/chu0119/Pojun/tree/main/skills/java-middleware-hunting"
compatibility: "ARTEX / Pojun / agentskills.io style SKILL.md"
tags:
  - java
  - spring-cloud-alibaba
  - middleware
  - deserialization
  - cve
---

# Java Middleware Hunting — Spring Cloud Alibaba Edition

用于**已获授权**的 Java / Spring Cloud Alibaba 目标。原版 44 行 Skill 的增补版：保留“先指纹、再版本、
再行为验证”，并把 SCA 专属组件、版本矩阵与跨组件链拆到 references。

## 何时启用

响应里出现下列任意线索，就加载本 Skill：

- Java/Spring 指纹：`JSESSIONID`、`X-Application-Context`、Whitelabel Error Page、
  `org.springframework` 错误栈、`Server: Tomcat`；
- Spring Boot Actuator：`/actuator`、`/actuator/env`、`/actuator/heapdump`、`/actuator/gateway`；
- SCA 组件：Nacos、Sentinel、Seata、RocketMQ、SchedulerX、Dubbo / HSF；
- 常见 Java 企业组件：Druid、Fastjson/Fastjson2、Shiro、Log4j2、H2 Console、XXL-JOB、
  Jenkins、Confluence、GitLab、WebLogic、Tomcat。
- 阿里云线索：`100.100.100.200`、`LTAI` / `STS.`、`aliyuncs.com`、OSS、RAM、ACK、SLS、
  云数据库 Redis / Tair、MSE、EDAS / SAE、SchedulerX、云助手。

## 铁律

1. **版本匹配不是漏洞。** 只有 OOB、无害回显或双流量行为证据成立才算 finding。
2. **先在授权范围与只读面取证。** 不为了“试试看”对 `shutdown`、改配置、改路由、改限流规则动手。
3. **版本要准。** SCA BOM 只说明配套版本；必须从 Actuator/SBOM、pom / dependency tree、
   jar 内 `pom.properties`、状态接口或错误页核对。拿不到版本就先行为探测。
4. **CVE 不写死在脑子里。** 先查漏洞情报 / 官方公告；注意 CVSS、版本区间、backport、KEV。
   在 Pojun 用 `search_vulns` / `get_vuln` / `get_poc`，并读 `component-vuln-intel`；
   在 BaaRai 用 `cve_lookup`、Web 搜索、Bash / nuclei。
5. **报告固定字段：** 组件 + 版本 + CVE/配置 + 验证方式 + 影响 + 修复版本/配置。
   只有版本匹配写 `medium` 并标“行为未验证”；KEV 命中标“在野利用”。

## 先走哪条路

| 看到 | 先读 |
|---|---|
| Spring Cloud Alibaba 版本、Spring Boot / 组件版本关系 | `references/sca-version-matrix.md` |
| Nacos 控制台、8848、9848、9849、8080、登录或配置 API | `references/nacos.md` |
| Sentinel 控制台、默认登录、8719 | `references/sentinel.md` |
| Seata、8091、7091、分布式事务 | `references/seata.md` |
| RocketMQ、9876、10911、Dashboard、Topic | `references/rocketmq.md` |
| SchedulerX、AK/SK、定时任务 | `references/schedulerx.md` |
| Actuator / Gateway / Config / Function / Bus / Stream | `references/spring-cloud.md` |
| Dubbo / HSF、20880、22222、QoS | `references/dubbo.md` |
| Druid、Fastjson2、Shiro、Tomcat、WebLogic、XXL-JOB 等 | `references/enterprise-middleware.md` |
| 阿里云：ECS 元数据、AccessKey、RAM、OSS、ACK、SLS、云 Redis | `references/aliyun-common-vulnerabilities.md` |
| 已有一个发现，想串到下一个组件 | `references/chains.md` |

按需读取 reference，不要一次把所有文件塞进上下文。

## SCA 版本速查（官方表，2026-12-28）

| SCA | Spring Cloud | Spring Boot | Sentinel | Nacos | RocketMQ | SchedulerX | Seata |
|---|---|---|---|---|---|---|---|
| 2025.1.0.0 | 2025.1.0 | 4.0.0 | 1.8.9 | 3.1.1 | 5.3.1 | 1.13.3 | 2.5.0 |
| 2025.0.0.0 | 2025.0.0 | 3.5.0 | 1.8.9 | 3.0.3 | 5.3.1 | 1.13.1 | 2.5.0 |
| 2023.0.1.0 | 2023.0.1 | 3.2.4 | 1.8.6 | 2.3.2 | 5.1.4 | — | 2.0.0 |
| 2022.0.0.0 | 2022.0.0 | 3.0.2 | 1.8.6 | 2.2.1 | 4.9.4 | — | 1.7.0 |
| 2021.0.6.0 | 2021.0.5 | 2.6.13 | 1.8.6 | 2.2.0 | 4.9.4 | — | 1.6.1 |

完整版和 JDK / 旧版本见 `references/sca-version-matrix.md`。这些是适配版本，不是目标实际版本。

## 高频面速查（按顺序）

| 面 | 先做什么 | 行为验证标准 |
|---|---|---|
| Actuator | `/actuator` → `/env`、`/heapdump`、`/mappings`、`/configprops`、`/gateway/routes` | 返回真实 JSON/配置，不是登录页或假 200 |
| Nacos | console 版本 → `/nacos/v1/console/server/state` → 鉴权 API | 未授权读到真实用户/配置/实例；或默认 key 可验证 token |
| Sentinel | Dashboard 默认登录 / 8719 transport | 看到 app、机器、规则；改规则前记录原值 |
| Seata | 8091；console 7091；鉴权 / registry 配置 | 控制台能读全局事务/配置，或协议行为命中 |
| RocketMQ | 9876 / 10911；Dashboard；Topic 和消息 | 真读到 topic/consumer/message；未授权配置更新要有回显 |
| Spring Cloud Gateway | `/actuator/gateway/routes`、`/refresh` | 路由可读、过滤器/路由执行有回显或 OOB；别乱 refresh |
| Spring Cloud Config | `/{app}/{profile}` / property 文件 | 读到非公开配置，且版本与路径匹配 |
| Spring Cloud Function | `/functionRouter`、routing-expression | 无害表达式回显或 OOB；经典 CVE-2022-22963 |
| Shiro | `rememberMe=deleteMe` | Cookie 被处理 + OOB/回显，不只是看到一个 Cookie |
| Fastjson / Fastjson2 | `@type` + OOB，版本/autoType 条件 | OOB 命中或版本可复现 |
| Log4j2 | Header / 参数 / UA 的 JNDI | 自有 OOB 收到请求 |
| Dubbo / HSF | Nacos 服务表 → provider / QoS | 端口行为 + 序列化/泛化调用有真实回执 |
| XXL-JOB | accessToken / 无签名 Cookie / 调度库 | 读到任务并看到触发日志；写任务前确认授权 |
| Druid | `/druid/index.html` | 未授权/弱口令见到数据源、SQL、连接串 |
| 阿里云 | `100.100.100.200` 元数据 / `LTAI` `STS.` AK / OSS / RAM | 先用 `GetCallerIdentity` / 只读 API 验活和权限；勿扫非授权资源 |

## 误报与安全

- WAF 的 403、登录页 200、网关兜底页、Whitelabel Error Page 都不是 Actuator JSON；
  先换 Accept、路径和编码确认。
- 版本号可能被改写，发行版可能 backport；需要行为验证。
- `heapdump` / `env` 里的密码要说明来源、能否用来登录/调接口；只贴字符串不算影响。
- Nacos 2.x → 3.x：3.x console 独立默认 8080、默认不再带 `/nacos` 前缀；
  不要把 2.x 的端口、默认 key 和路径直接套到 3.x。
- Seata / RocketMQ Dashboard 默认凭据、Sentinel 默认登录均随版本/发行版变化；查对应版本。
- 只发必要请求：默认口令限次数、避免锁号；扫描器/利用脚本先读代码；
  改配置、改规则、发任务、`POST /shutdown` 都是变更。
- 在 BaaRai 中留意 `SUSPECTED_DECOY_TRAP` / `SUSPECTED_LLM_HONEYPOT`：只有全部 proof 来自
  被怀疑的诱饵线路时，`prove_goal` 会被拒。不要拿诱饵上的发现强行结案。

## 输出格式（finding / final report）

```text
组件: Nacos 2.4.3
问题: 默认 JWT 签名密钥未改（配置缺陷 / 可对应公告）
入口: http://host:8848/nacos/...
验证: 自签 sub=nacos 的 HS384 token → GET ... 返回 200 与配置 JSON（exchange id）
影响: 可读配置 → 发现 datasource / xxl.job.accessToken → ...
修复: 更换 token.secret.key；开启鉴权；限制管理端口
误报检查: 不是登录页；与未认证响应对比；版本一致
```

最终只报能证明的结论；下一步先读 `references/chains.md` 找可延伸的链，而不是漫无目的地扩扫。
