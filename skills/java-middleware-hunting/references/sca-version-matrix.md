# Spring Cloud Alibaba 版本矩阵

快照：2026-12-28。来源：[SCA 官方版本发布说明（2025.x）](https://sca.aliyun.com/docs/2025.x/overview/version-explain/)，
以及官方 2023 / 2022 / 2021 / 2.2.x 同名页面。

## 官方适配关系

| Spring Cloud Alibaba | Spring Cloud | Spring Boot | 备注 |
|---|---|---|---|
| 2025.1.0.0 | 2025.1.0 | 4.0.0 | 2025.1.x；JDK 17+ |
| 2025.0.0.0 | 2025.0.0 | 3.5.0 | 2025.0.x；JDK 17+ |
| 2023.0.1.0 | 2023.0.1 | 3.2.4 | 官方表最新 2023 行 |
| 2023.0.0.0-RC1 | 2023.0.0 | 3.2.0 | RC |
| 2022.0.0.0 | 2022.0.0 | 3.0.2 | JDK 17+ |
| 2021.0.6.0 | 2021.0.5 | 2.6.13 | JDK 8 时代 |
| 2.2.10-RC2 | Hoxton.SR12 | 2.3.12.RELEASE | 存量项目常见 |

## 各版本对应的组件版本

| Spring Cloud Alibaba | Sentinel | Nacos | RocketMQ | SchedulerX | Seata |
|---|---|---|---|---|---|
| 2025.1.0.0 | 1.8.9 | 3.1.1 | 5.3.1 | 1.13.3 | 2.5.0 |
| 2025.0.0.0 | 1.8.9 | 3.0.3 | 5.3.1 | 1.13.1 | 2.5.0 |
| 2023.0.1.0 | 1.8.6 | 2.3.2 | 5.1.4 | 表未列 | 2.0.0 |
| 2022.0.0.0 | 1.8.6 | 2.2.1 | 4.9.4 | 表未列 | 1.7.0 |
| 2021.0.6.0 | 1.8.6 | 2.2.0 | 4.9.4 | 表未列 | 1.6.1 |
| 2.2.10-RC2 | 1.8.6 | 2.2.0 | 4.9.4 | 表未列 | 1.6.1 |

更早的 2021.x 行还有：2021.0.4.0（Sentinel 1.8.5 / Nacos 2.0.4 / Seata 1.5.2）；
2021.0.1.0（Sentinel 1.8.3 / Nacos 1.4.2 / Seata 1.4.2）。
2021 及更早的官方表还列 Dubbo；2022 后表内不再列 Dubbo，但企业现场仍常见 Dubbo/HSF，单独处理。

> 官方页面可能落后于 Maven Central / GitHub Release 的 patch。看到 2025.1.0.1 之类的新补丁时，
> 以 Maven Central、Release notes 与对应官网页面联合确认，不把上表当成永久绝对。

## 怎么判断线上实际版本

优先顺序（拿到证据比猜版本重要）：

1. `GET /actuator/info`、`/actuator/sbom`（若暴露）、`/actuator/env`、`/actuator/configprops`；
2. 白盒源码：`pom.xml`、Gradle 的 dependency tree / lockfile、父 POM、私有仓库 BOM；
   注意 `spring-cloud-alibaba-dependencies` 的版本、实际 starter 版本；
3. 反编译/读 JAR：`META-INF/maven/<g>/<a>/pom.properties`、`MANIFEST.MF`；
4. 组件自身状态接口或页面：Nacos state API、Sentinel / Seata / RocketMQ Dashboard；
5. 错误页、依赖栈、`Server` / `X-Application-Context` 等。

注意：

- **SCA BOM 表说明适配组合，不等于目标运行它。** 目标可能只引用了 Nacos starter，或者单独升级了某个组件；
  也可能引用了不同 branch 的 Spring Cloud。
- Spring Boot 3.x 和 2.x 的 Actuator 默认暴露、路径、依赖包名可能不同；
  3.x 的 SBOM endpoint 也依赖配置。
- 只有版本匹配 → 写 `medium + 行为未验证`；必须 OOB / 无害回显 / 双流量验证。
- CVE 查询走 `component-vuln-intel` / `search_vulns` → `get_vuln` → `get_poc`，
  或 BaaRai 的 `cve_lookup` / Web 搜索；不要只凭记忆写版本区间。

## 旧工程里的典型搭配

- 2018–2020 的祖传微服务：Spring Boot 2.0–2.3 + Spring Cloud Finchley/Hoxton + SCA 2.1/2.2，
  常见 Nacos 1.x/2.x、Dubbo 2.7、Shiro、Fastjson 1.2.x、Log4j2。
- Boot 2.6 时代：SCA 2021.0.6.0 / Spring Cloud 2021.0.5。
- Boot 3 迁移：SCA 2022.0.0.0 → 2023.0.1.0；很多企业仍在迁。
- 新项目：SCA 2025.0.x（Boot 3.5）或 2025.1.x（Boot 4.0）。

旧工程最值得优先补查：Nacos 默认 JWT / 未授权、Actuator heapdump/env、Shiro rememberMe、
Fastjson / Log4j2、Dubbo QoS、旧 RocketMQ。
