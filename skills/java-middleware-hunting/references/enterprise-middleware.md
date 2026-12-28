# Java 企业中间件补充面

这些面原 `java-middleware-hunting` 只列了名字或完全没写。按“先低风险、再版本、再行为”使用。
所有路径和默认账号都要结合版本/部署，不要盲套。

## Alibaba Druid（数据库连接池 / 监控）

- 常见入口：`/druid/`、`/druid/index.html`、`/druid/login.html`；StatViewServlet。
- 关注：SQL 监控、URI、Session、数据源 URL / 用户名 / 连接属性、SQL 参数；
  `allow` / `deny` / `loginUsername` / `loginPassword` 配置、`resetEnable`（重置会改数据）。
- 未授权或弱口令属于配置缺陷；先打开监控页，不要直接点“重置”。
- 找到 datasource URL → 再查 DB 端口 / 凭据；它自己通常不是 RCE。

## Fastjson / Fastjson2

- 指纹：`@type` 报错、`fastjson`/`fastjson2` 依赖、JSON autoType 响应差异；
- 版本：Fastjson 1.x 与 Fastjson2 的 autoType 规则不同；必须读 pom / SBOM / 报错；
- 行为：先 OOB JNDI（DNS/HTTP），再考虑无害回显；检查 `autoTypeSupport`、safeMode、
  classpath 是否有可用 gadget；
- 只返回 `@type` 字段或 200 不是成功；至少 OOB 命中或行为差异。

## Log4j2 / Logback

- Log4j2：在 User-Agent、X-Forwarded-For、Referer、参数、表单、JSON 字段放 `${jndi:...}`；
  用你自己的 OOB 域名/端口看回调。2.x 版本、formatMsgNoLookups、JNDI 开关、JDK 版本决定是否可打。
- Logback：JNDI 配置（如 logback JNDI）可经配置修改 / Actuator env 触发；
  先确认写入配置的权限，不要默认能用。
- 版本从 `/actuator/sbom`、Maven、heapdump、日志依赖栈取；只凭“用了 log4j”别报。

## Apache Shiro

- 指纹：Cookie `rememberMe=...`；发送 `rememberMe=deleteMe`，响应含 `rememberMe=deleteMe`
  说明由 Shiro 处理（仍需行为验证）。
- 历史：Shiro rememberMe 反序列化（Shiro-550 等）、默认 AES key / Padding Oracle 等；
  用版本与行为匹配；可用 CommonsBeanutils 等 gadget 需 classpath 具备。
- 验证：最好先用 OOB / 无害回显，不要起手反连 shell。

## Tomcat

- 管理：`/manager/html`、`/host-manager/html`、`/manager/text`；默认账号在 `tomcat-users.xml`
  中配置，不是固定万能；弱口令限次。
- AJP：8009（Ghostcat 类）检查是否暴露，需版本和 AJP 允许；
- PUT：`readonly=false` 时可能上传 JSP，先确认配置；不要以默认就一定会 PUT。
- 版本：Server header、错误页、`/docs/`、jar 清单；并非所有 Tomcat 都受影响。

## WebLogic

- 常见 7001；控制台 `/console`；T3/IIOP 端口（默认 7001/7002/7102 等随部署）；
- 历史 T3/IIOP 反序列化、XMLDecoder 等大把 CVE；必须按 WebLogic 精确版本 + 补丁查情报；
- 先看 console 登录页/版本、T3 握手；利用注意 JDK 版本、classpath、回显/OOB 条件。
- 不要直接上会写文件/重启的 PoC。

## H2 Console

- 常见 `/h2-console`；可读连接配置与内存/文件 DB；
- 已知 `CREATE ALIAS` 可到 RCE，但需要能执行 SQL、权限足够、JDBC URL 可控；
- 先确认 console 可访问、能登录（默认凭据由部署决定）；执行 SQL 是变更。

## XXL-JOB

- Console 常见 `/xxl-job-admin`；默认端口 8080、很多部署改成 8088/25808 等。
- 关键面：登录接口 / 默认口令、`accessToken`（`/api` 调用）、`xxl_job_user` 中的密码 MD5、
  `XXL_JOB_LOGIN_IDENTITY` 无签名 Cookie（hex(JSON) 格式常见于 2.x）。
- 读 `/jobinfo/pageList`、`/joblog`、执行器 registry；**GLUE_SHELL / GLUE_GROOVY** 任务可在
  执行器执行命令（管理员预期能力，权限是 root 取决于部署）。
- 2.4.0 相关实测经验：`/api/registry` 可注册执行器；`/jobinfo/add` + `/jobinfo/start` +
  `/jobinfo/trigger`，看日志 `handle_code=200`。写任务/触发前确认授权和可清理。
- 直连库：`xxl_job_info`、`xxl_job_user`、`xxl_job_registry`；Nacos 配置里常含 accessToken / datasource。
- 默认口令见版本部署：历史常见 `admin/123456`，但也常被改；限次尝试。

## Jenkins / GitLab / Confluence

- **Jenkins**：`/script`、`/scriptText`、`/cli`、`/manage`；账号/匿名权限、crumbs；
  历史 RCE 公告按版本查。Script Console 执行 Groovy 是变更，先只打印 (!) 。
- **GitLab**：版本号在 `/help`/`/api/v4/version`（需权限或匿名配置）；
  公开项目、注册、SSRF、公告相关；先浏览公开仓库，再谈利用。
- **Confluence**：`/rest/api/`、`/setup/`、页面版本；历史 OGNL/RCE 按版本查；
  先只读 `/rest/api/space` 等。

## 其他 / 国产化

- **SkyWalking**：OAP gRPC 11800 / HTTP 12800，UI 常见 8080；先看是否暴露、是否开鉴权；
  主要泄露拓扑/服务名/慢 SQL 等。
- **Jolokia / Arthas / Spring Boot Admin**：看到就看版本、鉴权、日志/配置；
  Jolokia 可涉及写 MBean， Arthas 命令是变更。
- **国产 Java 容器 / 信创**：东方通 TongWeb、宝兰德 BES、中创 InforSuite、金蝶 Apusic 等，
  查默认控制台路径/端口/默认口令、版本 CVE；
  国内 OA：泛微 E-cology / 致远 A8 / 蓝凌 EKP 等常与 Java 中间件一起出现，按产品版本查公告。
- **基础设施**：Redis、MySQL/PostgreSQL/Oracle、RabbitMQ、Kafka、ZooKeeper、Elasticsearch、
  MinIO、Nginx 等；先从配置中心/Actuator 拿连接串/版本，再决定是否碰。
  对 Redis/DB 的只读查询也要授权；不要默认执行 `FLUSHALL` 或 `DROP`。

## 误报

- 客户端类库版本可见但服务端未启用功能 → 不是漏洞；
- 默认账号只是一种条件，应以“成功进入后台/ API JSON”证明；
- 依赖 CVE 只代表依赖版本；确认具体功能启用、协议可达；
- 不把“能改配置”冒充 RCE，除非你是真的用配置执行了无害命令并回显/OOB。
