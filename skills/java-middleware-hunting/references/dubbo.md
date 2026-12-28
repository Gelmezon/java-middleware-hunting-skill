# Dubbo / HSF：Java RPC

SCA 2022 以后的官方组件表不再列 Dubbo，但企业现场大量使用 Dubbo 2.7/3.x 或阿里 HSF。
通常与 Nacos 注册中心一起出现，是 SCA 项目里“从注册中心到 RPC 攻击面”的下一跳。

## 指纹 / 入口

- RPC 默认端口 **20880**（一个应用多个服务/协议会变）；Triple 协议常见独立端口（如 50051，按部署）；
- Dubbo **QoS** 默认启用、默认端口 **22222**；`qos.accept.foreign.ip` 默认 false（只允许本机），
  但有些部署会打开；
- Nacos 服务列表中常见 `providers:com.example.Service:1.0.0:group`、
  `consumers:...`、`configurators:...`、`routers:...`；
- URL 参数（`dubbo://`、`tri://`）、`ReferenceConfig`、`@DubboService` 等。
- Dubbo Admin / ops console 若暴露，可看服务、消费者、元数据。

## QoS（22222）检查

- `qos.enable=true` 是历史默认；是否外网可连取决于 `qos.accept.foreign.ip`、绑定地址、网络策略。
- 命令常包括 `ls`（服务列表）、`online`/`offline`、`invoke` 等；有的版本要登录（匿名权限）；
- 官方 3.x 威胁模型提到：默认 `anonymousAccessPermissionLevel=PUBLIC`，`invoke` 可能要更高权限；
  不同版本策略不同，先在授权目标上只读 `ls`。
- 不管 QoS 能不能进，**先找 Nacos 服务表**可能更直接。

## 历史漏洞面（按版本查公告）

- Dubbo Hessian2 / 反序列化：历史多个 RCE/CVE 影响 2.x，需核对精确版本、serializer 与暴露面；
- 泛化调用 / telnet handler：旧版本 Telnet handler 曾在外部端口出现，3.x 用 QoS 取代；
  不要把旧 PoC 直接套所有 Dubbo；
- Kryo / FST / nativejava / Fastjson 等开启 serialize-check 与否，影响可用的 gadget；
- Dubbo Admin / 控制台默认口令或未授权。

## 推荐测试顺序

1. 从 Nacos 取 service/instance 列表（只读），记录 provider 地址、协议端口、应用名；
2. 访问 Dubbo 端口（TCP 指纹、Triple 的 HTTP/2 与 `/`、`/health` 等，按版本）；
3. 检查 QoS 22222（若开）→ `ls`；不要先 `offline`；
4. 查 pom / `/actuator/env` / `/actuator/sbom` 的 Dubbo 版本、serializer 配置；
5. 查公告 → 设计 OOB / 无害回显；避免直接调用会改业务状态的方法。

## HSF / Alibaba RPC

- HSF 常见于存量阿里系应用；应用名、group、version 同样可能在 Nacos（或轻量配置中心）里；
- 看 `hsf`、`pandora`、`ark`、HSF 控制台/ops center 地址；先记录版本和注册信息；
- 不把 Dubbo 的 QoS 端口/命令默认套给 HSF；以实际组件配置为准。

## 误报

- 端口开放不等于 Dubbo 可用；需要协议/端口握手或返回特征；
- Nacos `/ns/service/list` 里出现某服务，不代表它对外可达/可调用（网络、鉴权、group/version 匹配）；
- 有 Java 序列化端点不等于可 RCE，需可用 gadget / classpath / autoType 等条件；
- 别只发一个 `invoke` 就算成功；记录请求、响应、是哪个接口/版本。
