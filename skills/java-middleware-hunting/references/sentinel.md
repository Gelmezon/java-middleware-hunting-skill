# Sentinel：限流 / 熔断 / 流量治理

## 指纹

- **Sentinel Dashboard**：端口常见 8080；页面标题/内容 “Sentinel 控制台”；`sentinel-dashboard` 静态资源。
- **客户端 transport**：默认 8719（会被占用时递增）；`/clusterNode` 等 HTTP 命令接口。
- 响应/报错里 `sentinel`、`flow`、`degrade`、`ParamFlow`、`SPI`、`csp.sentinel` 等。
- `spring-cloud-starter-alibaba-sentinel` 通常在 Actuator / env / heapdump / 配置中心的 `spring.cloud.sentinel.*` 出现。

## Dashboard 登录与默认口令

- Sentinel 1.6.0 起控制台有基本登录；**官方默认用户名和密码均为 `sentinel` / `sentinel`**。
- 参数：`-Dsentinel.dashboard.auth.username` / `-Dsentinel.dashboard.auth.password`；
  `auth.enabled=true`（默认）。也可在配置/环境变量改。
- 只做一次或少量尝试；默认口令是**配置缺陷**，不是 CVE。很多部署还是默认。
- 拿到控制台后先读应用/机器/规则，再考虑写；控制台本身声明“不作为生产可靠安全保障”。

## 高价值面

- **Dashboard**：应用列表、机器 IP、实时 QPS、线程/RT、规则（流控/降级/热点/授权/系统保护）。
- **规则修改**：改 flow/degrade/authority 规则可影响目标业务可用性（例如全限流），是变更操作；
  修改前记录原值，选测试规则。
- **客户端 transport 8719**：若对非本机开放，`/clusterNode` 能读资源 QPS/线程信息；
  查看是否支持 setRules 等命令，按版本先在授权目标试。默认 8719，多个实例会自增端口。
- **Actuator/env/configprops/heapdump**：查找 `spring.cloud.sentinel.*`、`csp.sentinel.*`、
  Dashboard 地址、named auth token、规则来源（Nacos 等）与内网地址。
- **规则持久化**：很多项目接 Nacos；Nacos 配置里的 Sentinel 数据源也可能泄露内部应用名/规则。

## 推荐验证顺序

1. 找 Dashboard（端口、标题、`remember` 登录框）→ 默认口令只试少量；
2. 登录成功查看应用与机器清单，记下 app 名、IP、规则；
3. 只读：不改规则；如果必须证明可控，将单条规则恢复原值；
4. 找客户端 transport（8719/8720...）→ `/clusterNode` 返回资源统计；
5. 从 Actuator/配置中心继续查 Nacos / 下游服务地址。

## 误报

- 状态码 200 或登录页不等于控制台可进入；需要登录后能看到真实 app/machine/规则。
- “默认密码”报告要写清登录成功后的页面/接口证据。
- Dashboard 登录成功不等于一定能 RCE；其影响是流量规则控制/信息泄漏；
  不要直接写成已验证 RCE。
- 1.8.9/1.8.10 的传递依赖 CVE 要查 SBOM/依赖，不要把依赖漏洞当成已能利用。
