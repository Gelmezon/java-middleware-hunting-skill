# java-middleware-hunting-skill

一个面向 **Spring Cloud Alibaba / Java 企业中间件 / 阿里云** 的授权安全学习与测试 Skill 项目。
它补强了 Pojun 原有 `java-middleware-hunting` 的 SCA 版本矩阵、组件入口和跨组件攻击链，
并补充 ECS 元数据、AccessKey、OSS、RAM、ACK、SLS、云 Redis 等阿里云常见攻击面；
`SKILL.md` 保持简短，详细内容放在 `references/`，由 Agent 按需读取。

> 适用：Pojun、BaaRai/ARTEX 或其他兼容 `SKILL.md` 的 Agent。
> 仅用于**已获授权**的目标；扫描与利用默认只读优先，不把“版本匹配”当成漏洞。
> **免责声明：本项目仅供学习、研究及合法授权测试使用，详见文末。**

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
            ├── aliyun-common-vulnerabilities.md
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
- 阿里云：ECS 元数据 `100.100.100.200` 与 RAM Role、AccessKey / STS 泄漏、RAM 权限、
  OSS、云数据库 Redis / Tair、RDS、ACK、SLS、MSE / EDAS / SAE、Function Compute、云助手。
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
- 阿里云 ECS 实例元数据：<https://help.aliyun.com/zh/ecs/user-guide/view-instance-metadata>
- 阿里云 OSS AccessKey 泄漏风险：<https://help.aliyun.com/zh/oss/user-guide/reduce-the-risks-of-unauthorized-access-caused-by-accesskey-pair-leaks>
- 阿里云云数据库 Redis 公网/白名单风险通告：<https://www.aliyun.com/notice/118910>

快照日期：2026-12-28。

## 免责声明（仅供学习使用）

**本项目（包括 `SKILL.md`、`references/`、示例命令、版本与漏洞描述）仅供网络安全学习、教学、
研究以及经合法授权的安全测试使用，不构成任何专业安全服务、法律意见或对特定环境的保证。**

1. **仅限授权目标。** 使用前请确认你已取得目标所有者明确、有效的书面授权，并遵守授权范围、
   测试规则（ROE）及适用法律法规。不得用于未授权的扫描、探测、入侵、横向移动或数据访问。
2. **学习性资料，不保证准确完整。** 端口、默认口令、控制台路径、版本关系、CVE/公告及利用条件
   可能随时间和版本变化；本项目不保证其准确、完整或适用于你的环境。执行前请对照官方文档、
   目标版本与漏洞情报。
3. **变更操作先备份。** 示例可能包含只读探测，也可能包含会改变目标状态的命令（修改配置、
   改规则、写任务、重启/关闭服务等）。请先在隔离环境或可回滚的授权范围验证，并自行备份。
4. **风险自担。** 作者与贡献者不对因使用本项目造成的任何直接或间接损失、数据丢失、
   业务中断、账号封禁、数据泄露、法律纠纷或其他后果承担责任。
5. **非官方项目。** 本项目不是阿里巴巴、阿里云、Spring、Pojun 或 BaaRai/ARTEX 的官方文档，
   与上述项目没有隶属或背书关系；相关商标归各自权利人所有。

> 简单说：**仅供学习与授权测试使用；先授权、先只读、先备份，风险自担。**

## License

MIT（本项目文本与结构）。外部链接的来源与第三方 Skill 名称仅作引用。
