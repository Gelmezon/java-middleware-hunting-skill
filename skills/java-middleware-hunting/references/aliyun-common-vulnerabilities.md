# 阿里云常见漏洞与攻击面

快照：2026-12-28。仅用于**合法授权**的安全评估。以下多数是**配置缺陷 / 凭据暴露 / 管理面暴露**，
不一定有 CVE 编号；不要为了“打云”跳到授权之外的账号或资源。先只读，先验证身份和权限边界。

## 一眼识别阿里云

- ECS 元数据固定链路地址：`100.100.100.200`；从实例内部可访问。
- 长期 AccessKeyId 常见 **`LTAI`** 开头；STS 临时凭据的 AccessKeyId 常见 **`STS.`** 开头，
  且常带 `SecurityToken`。
- 域名：`*.aliyuncs.com`（OSS / SLS / MSE / API endpoint 等），OSS 响应常见
  `x-oss-request-id` / `Server: AliyunOSS`。
- 配置文件中的 `aliyun`、`accessKeyId`、`accessKeySecret`、`securityToken`、
  `schedulerx`、`logtail`、`oss`、`mse`、`edas`、`sae`。
- 阿里云 ECS 元数据、RAM 角色、云助手等只在“阿里云内”的信任链有意义；
  拿到的是云账号权限，可能不止命中一台机器。

## 1. ECS 元数据服务与 RAM 角色（最典型）

地址：`http://100.100.100.200/latest/meta-data/`。它只能从 ECS 实例内部（或 SSRF）访问，
从公网不能直接连到。**普通模式（默认）下无 Token 即可读**；加固模式需 Token：

```bash
TOKEN=$(curl -sS -X PUT 'http://100.100.100.200/latest/api/token' \
  -H 'X-aliyun-ecs-metadata-token-ttl-seconds: 21600')
curl -sS -H "X-aliyun-ecs-metadata-token: $TOKEN" \
  http://100.100.100.200/latest/meta-data/
```

常见只读路径：

| 路径 | 价值 |
|---|---|
| `/latest/meta-data/instance-id`、`hostname`、`region-id`、`zone-id` | 实例身份、定位 |
| `/latest/meta-data/mac`、`network/interfaces/`、`private-ipv4`、`public-ipv4` | 网络拓扑 |
| `/latest/meta-data/ram/security-credentials/` | 列出绑定到实例的 RAM 角色名 |
| `/latest/meta-data/ram/security-credentials/<role-name>` | **AccessKeyId / AccessKeySecret / SecurityToken / Expiration** |
| `/latest/user-data/` | 启动脚本，常含 DB 密码、初始化密钥、AccessKey |

要点：

- 普通模式按源 IP 鉴权，SSRF（Java URL 导入/回调/代理/图片抓取、Webhook、预览、文件读取等）
  可让应用“替攻击者”GET 元数据；加固模式要求先 PUT 换 Token，很多只支持 GET 的 SSRF
  不能直接用，但允许发 PUT / 控制请求头的 SSRF 或 RCE 仍可绕过。确认 `HttpTokens` 模式。
- 拿到 RAM Role 的 STS 后，先验证身份和权限：`aliyun sts GetCallerIdentity` 做只读确认；
  再只读枚举 RAM / ECS / OSS 等。**凭证过期时间**看 `Expiration`。
- 若 Role 有 RAM 写权限（如 CreateUser / CreateAccessKey / AttachPolicy），可从临时云凭证
  升级到长期凭据/控制台；但创建用户是写操作，先确认授权。
- 只从实例内读取，不要把 `SecurityToken` 直接粘到报告；记录有效期与验活结果。
- 若已在实例上 RCE，元数据只是提权链的一环；它本身不是“公网漏洞”。

## 2. AccessKey / STS 泄露

常见来源：Nacos / Spring Cloud Config / Actuator env & heapdump / `/latest/user-data/`、
Git 历史、JS bundle、容器环境变量、日志、OSS 上传产物、阿里云 SDK 默认链。

```text
LTAI... + AccessKeySecret（长期）
STS.... + AccessKeySecret + SecurityToken（临时）
```

- 先 `aliyun sts GetCallerIdentity` 确认身份，再只读 `ram ListPoliciesForUser` /
  `ListAttachedPolicies` / `ListRoles`、`oss ls`、`ecs DescribeInstances` 等确认权限。
- RAM 用户 / 角色可能只读、也可能 `AdministratorAccess`；**必须有权限枚举证据**，
  不要按 `LTAI` 前缀猜“阿里云 root”。
- 阿里云官方建议：AccessKey 泄漏后 OSS 的公共读 ACL 挡不住持有效 AK 的认证用户，
  可能被 DeleteObject；不要因为“bucket 是 public-read”就认定安全。
- 若权限含 **ECS 云助手 / RunCommand** 相关 action，可通过云助手在 ECS 内执行
  `RunCommand` / `InvokeCommand`。这是管理员原生能力（可能 root），属于凭据影响链，
  不算独立 RCE 漏洞；写命令前确认授权与内存。
- **禁止**第一轮就 CreateAccessKey / CreateUser / DeleteObject / StopInstance；
  至少确认身份与权限后再只读。

## 3. RAM / 角色信任

- 角色信任策略的范围过宽（Principal 为 `*` / 整个阿里云账号 / 不可信账号）；
- 用户/角色挂 `AdministratorAccess`、`AliyunRAMFullAccess`、`*:*`，或过宽资源；
- 实例 RAM Role 可被同一台机器上的任意进程读取临时凭证；
- 能创建 AccessKey 或修改 role 信任，就能持久化；写操作需授权。
- 优先只读：`GetUser`、`ListUsers`、`ListRoles`、`GetPolicy`、`GetRole`、`ListPoliciesForUser`。

## 4. OSS Bucket

- Bucket ACL 为 `public-read` / `public-read-write`；匿名可读、匿名可写；
- Bucket Policy、CORS、静态网站、过期 / 删除的 Bucket、CNAME 指向已释放 OSS Bucket
  （可能接管，需确认域名与 CNAME 证据）；
- Bucket 中常放：源码 / Source Map、构建产物、备份、`.env`、日志、数据库导出、证书；
- 泄漏 AK 且 OSS 授权过宽 → 可 `ListBuckets` / `ListObjects` / `GetObject`，甚至写/删。
- 先只读：列少量对象（`max-keys` 限制）、看元数据，再决定下载；不要整桶拉走。
- 公共读不一定能写/删；`public-read-write` 也不意味着这是“漏洞”，要写影响和证据。

## 5. 云数据库 Redis / Tair

阿里云 2026-12-01 官方风险通告特别提示：**开启了公网连接地址，或 IP 白名单包含 `0.0.0.0/0`**
会扩大暴露面。注意：

- 公网地址/白名单本身**不绕过账号认证**；仍然需要弱密码、无密码、凭据泄漏等条件。
- 检查：公网 endpoint、白名单 0.0.0.0/0、无密码/弱密码、账号权限过宽；
- 只读：`PING`、`INFO`、有限 `SCAN`/`GET`；**不要** `FLUSHALL/FLUSHDB`、`CONFIG SET`、`SLAVEOF`；
- Tair/Redis 可能启用 TLS 或账号格式 `user:password`，连接方式以阿里云控制台为准。

## 6. RDS / 云数据库（MySQL / PostgreSQL / SQL Server 等）

- 公网 endpoint 开放、白名单 `0.0.0.0/0`、弱口令、默认账号、权限过大；
- 从 Nacos 配置 / Actuator / Config Server 拿到连接串后，只做 `SELECT`/show 类只读；
- 先确认连接来源 IP 在可控范围；不要对生产库做大查询/DDL。
- RDS 的备份/日志/快照权限也是云权限的一部分（AK 泄漏时）。

## 7. ACK / Kubernetes

- API Server 6443 公网暴露、匿名认证、Kubeconfig 泄漏、Dashboard 暴露、NodePort/Ingress 管理面板；
- kubelet 10250（认证）/10255（旧匿名只读，历史）暴露；RBAC 过宽；
- 只读检查：`kubectl auth can-i --list`、`kubectl get ns,pods,svc -A`、
  `kubectl get secrets -A -o yaml`（可能很多敏感值，先标明范围）；
- 历史 Dashboard CVE-2018-18264 只影响很老的自建版本；阿里云称 ACK 内置 Dashboard 已加固，
  **不要把老 CVE 直接套 ACK**；以版本/公告为准；
- AK 有 ACK 权限时可获取 kubeconfig / exec，视权限而定；排空节点/重启 Pod 是变更。

## 8. SLS 日志服务

- 配置 / 环境变量 / Actuator 中出现 `sls`、`logtail`、`project`、`logstore`、`endpoint`；
- AK 有 SLS 权限时可查询 project/logstore，日志常有 Token、手机号、请求体、内部地址；
- 先少量 `GetLogs` / 最近 N 分钟；不要拉全量；不要把日志原文直接贴进报告。
- SLS 自身通常不靠“默认口令”，是 AK/STS 权限链。

## 9. MSE / EDAS / SAE / Function Compute

- **MSE**：托管的 Nacos/Sentinel/Seata；有独立实例地址、用户名/密码或 AK 管理面；
  与自建 Nacos 的端口/鉴权不同，先看 MSE 控制台/实例信息（授权内）。
- **EDAS / SAE**：应用运行环境变量、发布配置、AK/角色、公网/内网访问地址；
  部署/重启/环境变量修改属于写操作。
- **Function Compute**：函数 URL / HTTP trigger、环境变量、AK 权限；
  调用函数可能产生费用/副作用，先只读元数据。

## 10. 常见弱配置速查

| 面 | 常见问题 | 先怎么验证 |
|---|---|---|
| ECS 元数据 | 默认普通模式无 Token；SSRF 读 RAM Role | `GET 100.100.100.200` 只读路径；核对加固模式 |
| AccessKey | 源码/config/日志泄露，权限过宽 | `GetCallerIdentity` + 只读权限枚举 |
| RAM | 角色信任过宽、AdministratorAccess | 只读 IAM 枚举 |
| OSS | `public-read` / `public-read-write`、AK 权限过大 | 列少量对象、ACL 只读 |
| 云 Redis / Tair | 公网地址 + 0.0.0.0/0 白名单 + 无/弱密码 | 只读 `PING/INFO/SCAN` |
| RDS | 公网 endpoint、白名单、弱口令 | 只读 `SELECT`；几行验证 |
| ACK | API/Dashboard/Kubelet 暴露、匿名/RBAC | `kubectl auth can-i`、只读 list |
| SLS | AK 权限过宽、日志敏感 | 少量 `GetLogs` |
| 云助手 | AK 含 RunCommand 权限 | 先用只读 `DescribeCommands`，写前确认 |
| 安全组 | 管理端口对公网开放 | 先只读端口/服务指纹；不要滥扫全 VPC |

## 11. 云上证据纪律

- “AccessKey 泄漏”报告至少写：**来源（配置 dataId/文件名/Actuator 字段）+ 凭据类型 + 验活身份 +
  权限举例 + 到期时间**；不要只贴 AK 文本。
- 拿到云凭证先只读，禁止默认：删桶、写对象、建用户、CreateAccessKey、Stop/Delete ECS；
  这些是变更操作。
- 账号/资源权限边界 = 授权边界；客户可能授权一个测试账号，不是整个阿里云主账号。
- 时间敏感：STS 到期；先记录 `Expiration`，过期后重取而不是重复用旧 token。
- 同一 AK 可能在多台 ECS 复用；不要因一台机器的范围把全部 15 台以外资源也扫了。
- 阿里云优惠/官方通告可能变化：定期看官方 `aliyun.com/notice` 与 ECS 元数据文档。

## 官方参考

- ECS 实例元数据（含加固模式）：<https://help.aliyun.com/zh/ecs/user-guide/view-instance-metadata>
- 仅加固模式：<https://www.alibabacloud.com/help/en/ecs/user-guide/access-instance-metadata-using-hardened-only-mode>
- 降低 AccessKey 泄漏风险（OSS）：<https://help.aliyun.com/zh/oss/user-guide/reduce-the-risks-of-unauthorized-access-caused-by-accesskey-pair-leaks>
- 云数据库 Redis 公网/白名单风险通告（2026-12-01）：<https://www.aliyun.com/notice/118910>
- ACK Kubernetes Dashboard 历史 CVE 说明：<https://www.alibabacloud.com/help/en/ack/product-overview/vulnerability-fixed-cve-2018-18264-in-kubernetes-dashboard>
