# java-middleware-hunting-skill

一个面向 **Spring Cloud Alibaba / Java 企业中间件** 的授权安全测试 Skill 项目。
它补强了 Pojun 原有 `java-middleware-hunting` 的 SCA 版本矩阵、组件入口和跨组件攻击链，
并保持 `SKILL.md` 简短；详细内容放在 `references/`，由 Agent 按需读取。

> 适用：Pojun、BaaRai/ARTEX 或其他兼容 `SKILL.md` 的 Agent。
> 仅用于**已获授权**的目标；扫描与利用默认只读优先，不把“版本匹配”当成漏洞。

## 目录结构

```text
java-middleware-hunting-skill/
├── README.md
├── LICENSE
├── CHANGELOG.md
└── skills/
    └── java-middleware-hunting/
        ├── SKILL.md
        └── references/
            ├── sca-version-matrix.md
            ├── nacos.md
            ├── sentinel.md
            ├── seata.md
            ├── rocketmq.md
            ├── schedulerx.md
            ├── spring-cloud.md
            ├── dubbo.md
            ├── enterprise-middleware.md
            └── chains.md
```

## 安装

### Pojun / 兼容 ARTEX skills 的目录

把 `skills/java-middleware-hunting` 整个目录复制到目标平台的 `skills/` 下，重启并给
planner / worker 打开可见性：

```powershell
Copy-Item .\skills\java-middleware-hunting '<Pojun>\skills\' -Recurse -Force
```

### BaaRai/ARTEX

1. 把 `skills/java-middleware-hunting` 复制到 ARTEX 的 `skills/`。
2. 在 Web 的 Skill / Agent 可见性配置中给 planner、worker 打开。
3. 用 Docker 且使用自定义 Skill 时，确认 host 的 `skills` 目录同时挂到 `artex` 与
   `artex-runner`（沙箱 Worker 需要能读到 reference 文件）。
4. 当前 BaaRai 代码的沙箱默认在 `/app/skills` 内带内置 skills；自己挂载时按主仓库的
   custom skills 说明处理，升级后重挂。

## 内容快照

- 版本矩阵：Spring Cloud Alibaba 官方 2025.1.0.0 / 2025.0.0.0 / 2023.0.1.0 /
  2022.0.0.0 / 2021.0.6.0 / 2.2.10-RC2 等。
- 核心：Nacos、Sentinel、Seata、RocketMQ、SchedulerX。
- Spring Cloud：Actuator、Gateway、Config、Function、Bus、Stream、OpenFeign、LoadBalancer。
- Java 企业面：Dubbo/HSF、Druid、Fastjson2、H2、Shiro、Log4j2、Tomcat/WebLogic、
  XXL-JOB、Jenkins、Confluence、GitLab、国产信创 Java 容器等。
- 跨越组件的链：Nacos → 配置 → MySQL/XXL-JOB；Actuator → heapdump/env → 凭据；
  Nacos → Dubbo provider；Gateway Actuator → SpEL；RocketMQ 消息 → 下游凭据。

## 重要口径

- **Spring Cloud Alibaba 的 BOM 版本不是线上实际版本**。先查 Actuator/SBOM、pom、
  jar 内 pom.properties、状态接口，再用版本区间；版本匹配仅作低置信度线索。
- **版本和公告会变化**：CVE 不写死在主 Skill；Pojun 用 `component-vuln-intel` /
  `search_vulns` / `get_vuln` / `get_poc`，BaaRai 用 `cve_lookup` / Web search。
- 只有 **OOB、无害回显或双流量行为证据** 才能把线索提升为 finding。
- 默认口令、控制台路径、端口随版本和发行版不同；尤其 Nacos 2.x 与 3.x 的 console
  端口/路径不同。每次读取目标版本/部署材料，不要盲套示例。
- `shutdown`、改 Gateway route、改 Sentinel 规则、改 Nacos 配置等是变更操作，
  需要授权并可回退；生产目标先只读。

## 来源

- 官方版本表：<https://sca.aliyun.com/docs/2025.x/overview/version-explain/>（以及 2023 /
  2022 / 2021 / 2.2.x 各页）
- Nacos 官方部署/控制台文档：<https://nacos.io/>
- Sentinel 官方文档：<https://sentinelguard.io/zh-cn/>
- Pojun 原 `java-middleware-hunting`：<https://github.com/chu0119/Pojun/tree/main/skills/java-middleware-hunting>
- BaaRai/ARTEX：<https://github.com/BaaRai/ARTEX>

快照日期：2026-12-28。

## License

MIT（本项目文本与结构）。外部链接的来源与第三方 Skill 名称仅作引用。
