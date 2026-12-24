# rabetbase config init

首次使用、切换地区或更改服务地址时，重建 Lovrabet 连接配置。默认写入当前项目；显式传 `--global` 时写入全局配置。该命令只处理 region/Domain，不负责认证或项目应用绑定。

```bash
# 交互选择 cn / id / global
rabetbase config init

# 云端只需选地区
rabetbase config init --region id

# 从清单导入自定义服务地址
rabetbase config init --domain-config ./lovrabet-domains.json

# 也可只传所需的服务地址。以下列出完整配置供选用
rabetbase config init \
  --user-center-domain https://user.customer.example.com \
  --user-domain https://accounts-api.customer.example.com \
  --studio-domain https://studio.customer.example.com/api/studio \
  --runtime-domain https://runtime.customer.example.com \
  --skill-domain https://skills.customer.example.com \
  --kb-service-domain https://kb-service.customer.example.com
```

## 交互与默认行为

- 交互执行时选择 `Mainland China (cn)`、`Indonesia (id)` 或 `Global (global)`，默认选中 `cn`
- 使用地区默认值时传 `--region cn|id|global`；自定义地址可按需传 Domain 或导入清单。非交互且未传 region/Domain 时回退 `cn`
- 当前开放 `cn`、`id`、`global`；例如 `rabetbase config init --region global`
- 已保存的 `region` 无法识别时，依赖连接配置的命令会在请求前停止；先用 `rabetbase doctor` 定位作用域，再执行对应作用域的 `config init` 或 `config delete region` 修复

## 写入行为

- 主配置默认写入当前项目 `.rabetbase.json`；`--global` 写入 `~/.rabetbase.json`。连接配置统一保存在同作用域的 `.rabetbase.json`。部署清单只作一次性导入输入，不参与后续命令解析。项目显式选择官方地区或导入完整企业连接后，不补入全局服务地址；局部服务覆盖保留既有全局默认继承。
- 默认中国节点 `cn` 通常可省略；项目需要覆盖全局企业部署时会显式保留 `region: "cn"`
- 官方节点模式会清除所有显式 Domain，以及遗留的 `agentDomain` / `platformDomain` / `skillHubDomain`
- 只提供 Domain 或清单时会清除旧 `region`、显式 Domain 和遗留 Domain，再写入显式提供的 Domain
- 保留已有用户 AK、风险上限与应用绑定
- 不负责登录，也不绑定当前项目应用

## 自定义服务地址

`--domain-config` 推荐使用两个 CLI 共用的版本化企业路由清单：

```json
{
  "protocol": "lovrabet-routing/v1",
  "kind": "enterprise",
  "cdn": {
    "libraries": "https://cdnjs.cloudflare.com/ajax/libs",
    "lovrabet": "https://g.lovrabet.com"
  },
  "domains": {
    "userDomain": "https://accounts-api.customer.example.com",
    "studioDomain": "https://studio.customer.example.com/api/studio",
    "runtimeDomain": "https://runtime.customer.example.com",
    "skillDomain": "https://skills.customer.example.com",
    "kbServiceDomain": "https://kb-service.customer.example.com"
  }
}
```

CLI 导入 `lovrabet-routing/v1` 清单要求 `userDomain`、`runtimeDomain`、`skillDomain` 和 `cdn.libraries` / `cdn.lovrabet`，缺少必填字段会报错。Studio 操作可配置 `studioDomain`，知识库操作可配置 `kbServiceDomain`。CLI 不消费清单中的 `appDomain`、`kbDomain`，无需为建项补齐页面域名。解析全部适用配置后仍无显式 KB 地址时，使用生效地区和环境的知识库地址；导入后服务地址的调整应写入 `.rabetbase.json`。可同时传入 `--user-center-domain`，它作为 CLI 顶层页面配置保存。`cdn.libraries` 是第三方库的完整基地址，可包含 `/code/lib` 或 `/ajax/libs`；`cdn.lovrabet` 是 Lovrabet 自有资源 origin。Domain 可写成所有消费者共用的 HTTPS 字符串；确有差异时写成带 `default` 或消费者键的对象。对象优先使用当前消费者键，其次使用 `default`，两者都没有时命令报错。使用扁平 JSON 文件时，直接填写服务字段：

```json
{
  "userCenterDomain": "https://user.customer.example.com",
  "userDomain": "https://accounts-api.customer.example.com",
  "studioDomain": "https://studio.customer.example.com/api/studio",
  "runtimeDomain": "https://runtime.customer.example.com",
  "skillDomain": "https://skills.customer.example.com",
  "kbServiceDomain": "https://kb-service.customer.example.com"
}
```

- `userDomain`、`studioDomain`、`runtimeDomain`、`skillDomain`、`kbServiceDomain` 可带挂载路径；其余字段使用 HTTPS origin。地址不含账号密码、查询串或片段。
- 扁平文件至少提供一个受支持的服务地址
- 每个官方节点直接配置自己的 `cdn.libraries` 与 `cdn.lovrabet`；中国大陆当前使用 AliCDN，印尼当前使用 Cloudflare cdnjs，导入清单时使用其中的显式值
- 前端模板默认使用 `https://dev.lovrabet.com:5173` 和开发证书，无需配置本地回调；已有 `localDomain` / `certificateDomain` 配置继续兼容，两者必须同时提供
- 同名 `--*-domain` flag 仅覆盖扁平文件中的值
- 部分覆盖示例：`rabetbase config init --region id --runtime-domain https://gateway.example.com/custom/runtime` 在项目中设置印尼节点和 Runtime 基址。这条命令重建项目顶层路由。该作用域中还要保留的服务地址，须在本次命令中一并传入或通过部署清单导入。其余服务优先使用适用的显式地址（含继承值和所选应用的覆盖值），缺省时使用生效地区和环境的默认地址。
- 在目标项目运行 `rabetbase doctor`，核对 `Connection Endpoints` 中各服务的完整基址和挂载路径。

## 结果语义

- 未指定自定义服务地址时返回 `data.mode="official"` 与选中的 `data.region`
- 指定自定义服务地址时返回 `data.mode="independent"` 与实际写入的 `data.domains`；同传地区时，`data.region` 返回所选地区
- 重复执行用于切换连接配置，保留用户 AK 和应用绑定

在终端设置 `RABETBASE_ACCESS_KEY` 或在本机配置 `accessKey` 后，执行：

```bash
rabetbase config init
rabetbase auth info
rabetbase workspace init --appcode <code>
```
