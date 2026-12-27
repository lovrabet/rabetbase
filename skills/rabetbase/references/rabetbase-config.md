# `.rabetbase.json` 配置参考

项目级配置文件，放在项目根目录。CLI 启动时自动读取，全局配置（`~/.rabetbase.json`）作为 fallback。

这份文件描述的是**本地配置模型**：应用及其 AppCode、用户凭证、风险等级、`baseDomain`、`apiMap` 与服务地址。

它**不是**平台应用目录。若要查看当前登录账号在平台上能访问哪些应用，应使用 `rabetbase app list --remote`，而不是直接查看 `.rabetbase.json`。

应用配置只自动读取 `.rabetbase.json`，不会把 `.lovrabet.json` 或 `.lovrabetrc` 当作 Rabetbase 配置。`.lovrabet.json` 属于 Lovrabet 运行态 CLI，可与 `.rabetbase.json` 在同一项目共存；Rabetbase 命令不会迁移、改写或删除它。

需要认证的 CLI 请求依次读取项目顶层 `accessKey`、`RABETBASE_ACCESS_KEY`、`LOVRABET_ACCESS_KEY`、全局顶层 `accessKey`（仅当项目未切换 `baseDomain` 且全部 7 个 API 服务 origin 与全局一致时继承），跳过空白值。原项目若只有 Cookie，保留原文件并补充用户 AK。使用 `config get/list` 查看配置时，凭据值会脱敏。

不同部署站点或租户在各自项目顶层分别配置有效服务地址与 `accessKey`。若文件内已持久化 `accessKey`，通过 `config init`、`config set` 或 `config delete` 修改部署 API 地址（导致 7 个 API 服务 origin 变化）会被拒绝，须先执行 `rabetbase auth logout` 或 `rabetbase config delete accessKey`（全局加 `--global`）。排障时核对实际请求地址和对应凭据，不根据目录名或相同的 AppCode 推断连接一致，也不切换到另一套配置重试。

## 初始化

```bash
rabetbase workspace init --appcode <code>
```

绑定一个应用时，项目顶层写 `appcode` 即可。首次安装后设置全局部署网关时，加上 `--global`，例如 `rabetbase config init --global --base-domain app.lovrabet.ai`。

## 单应用模式（默认）

```json
{
  "appcode": "app-xxxxxxxx"
}
```

需要切换到多应用时，用 `rabetbase workspace add <名称> --appcode <code>` 登记另一个应用。共用的凭据和服务地址写在项目顶层，每个应用只填写自己的差异。只有一个命名 profile 的既有文件也会自动选中该应用。

### 完整字段

全局和项目文件均可省略所有顶层字段。每个已登记应用须填写 `apps.<名称>.appcode`；其余 profile 字段可选。编辑器可通过可选的 `$schema` 指向已安装包中的 `@lovrabet/rabetbase-cli/templates/config/rabetbase-config.schema.json`。

使用官方海外站可直接配置 `baseDomain`：

```json
{
  "baseDomain": "app.lovrabet.ai"
}
```

官方站点与企业独立部署统一使用 `baseDomain + apiMap + 8 个服务 Domain` 模型。`baseDomain` 是网关纯主机名（不含 `https://`、端口或路径，缺省为 `app.lovrabet.com`），可选 `apiMap` 按服务增量覆盖挂载路径前缀（注意业务图谱键为双 `s` 的 `bussinessGraph`，展开对应 `businessGraphDomain`），也可逐项配置完整服务地址。字段级解析优先级为：`显式配置的 Domain > baseDomain + apiMap > baseDomain + 默认服务路径 > 默认值（app.lovrabet.com）`。可用 `rabetbase config list` 或 `rabetbase doctor` 查看内存中展开后的全部 8 个生效地址（展开结果不会写回 `.rabetbase.json`）。示例：

```json
{
  "baseDomain": "lovrabet.example.com",
  "apiMap": {
    "auth": "/gw/api/auth",
    "studio": "/gw/api/studio"
  },
  "userCenterDomain": "https://user-lovrabet.example.com"
}
```

或按服务逐项配置完整 HTTPS 基址：

```json
{
  "userCenterDomain": "https://user.example.com",
  "userDomain": "https://gateway.example.com/api/auth",
  "studioDomain": "https://gateway.example.com/api/studio",
  "runtimeDomain": "https://gateway.example.com/api/runtime",
  "harnessDomain": "https://gateway.example.com/api/harness",
  "skillDomain": "https://gateway.example.com/api/skill",
  "kbServiceDomain": "https://gateway.example.com/api/knowledge-base",
  "businessGraphDomain": "https://gateway.example.com/api/bussiness-graph"
}
```

## 多应用模式

一个项目对接同一部署下的多个 Lovrabet 应用时，可用 `defaultApp` 指定默认应用：

```json
{
  "baseDomain": "app.lovrabet.com",
  "defaultApp": "order",
  "apps": {
    "order": {
      "appcode": "app-yyyyyyyy",
      "riskLevel": "write"
    },
    "product": {
      "appcode": "app-zzzzzzzz",
      "riskLevel": "read"
    }
  }
}
```

按租户级部署模型，部署地址（`baseDomain`、`apiMap`、8 个服务 Domain）与 `accessKey` 统一配置在文件顶层；`apps.<name>` 仅支持 `appcode`（必填）与可选 `riskLevel`，不支持在 `apps.<name>` 中配置 `accessKey`、`baseDomain`、`apiMap` 或 `*Domain`。若需连接不同部署站点或租户，请在独立项目目录中配置各自的顶层 `baseDomain` 与 `accessKey`。唯一 app 自动激活；两个及以上 app 必须通过 `--app <name>` 临时选择，或用 `defaultApp` 持久选择，CLI 不按 JSON key 顺序猜测。独立 CLI 按所选应用的 `riskLevel`、项目顶层、`RABETBASE_RISK_LEVEL`、全局顶层的顺序取首个已设置的等级，缺省为 `write`。权限不足时停止执行并请求授权人员处理；Agent 和自动化脚本不得自行修改 `riskLevel`、配置文件、环境变量或尝试提权。

管理命令（声明式 flags，非位置参数）：

```bash
rabetbase workspace add order --appcode app-order-001
rabetbase workspace add product --appcode app-product-002
rabetbase workspace use --app order
rabetbase app list
rabetbase workspace remove product --yes
```

## 字段说明

### 顶层字段

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `appcode` | string | — | 单应用项目的默认 AppCode |
| `accessKey` | string | — | CLI API 请求使用的用户 AccessKey |
| `riskLevel` | string | `"write"` | 允许执行的最高风险等级。可选值：`read`、`write`、`high-risk-write` |
| `baseDomain` | string | `"app.lovrabet.com"`（省略） | 网关纯主机名（如 `app.lovrabet.com`、`app.lovrabet.ai`、`app.daily.lovrabet.ai`、`lovrabet.example.com`），不含协议头、端口、路径或尾斜杠；非法值直接报错退出。在项目层设置时会隔离全局层的显式 Domain 与 `apiMap` |
| `apiMap` | object | 默认服务路径 | 按服务增量覆盖挂载路径前缀，可选键：`auth`、`studio`、`runtime`、`harness`、`skill`、`knowledgeBase`、`bussinessGraph`（双 `s`，映射到 `businessGraphDomain`，值均以 `/` 开头） |
| `defaultApp` | string | — | 多应用模式下的默认应用名称；单应用省略 |
| `apps` | object | — | 多应用配置。key 为应用名，value 为 AppProfile（见下方） |
| `userCenterDomain` | string | `https://user.{baseDomain}` | 用户中心浏览器页面的 HTTPS origin |
| `userDomain` | string | `https://{baseDomain}/api/auth` | 身份服务的 HTTPS 基址，可带挂载路径 |
| `studioDomain` | string | `https://{baseDomain}/api/studio` | Studio 服务基址，可带挂载路径 |
| `runtimeDomain` | string | `https://{baseDomain}/api/runtime` | Runtime 服务基址，可带挂载路径 |
| `harnessDomain` | string | `https://{baseDomain}/api/harness` | Harness 服务基址，可带挂载路径 |
| `skillDomain` | string | `https://{baseDomain}/api/skill` | Skill 服务基址，可带挂载路径 |
| `kbServiceDomain` | string | `https://{baseDomain}/api/knowledge-base` | KB Service 管理与搜索基址；可用 `--kb-service-url` 单次覆盖搜索 |
| `businessGraphDomain` | string | `https://{baseDomain}/api/bussiness-graph` | Business Graph 服务基址，可带挂载路径 |

### AppProfile 字段（`apps.*` 内的每个应用）

| 字段 | 类型 | 说明 |
|------|------|------|
| `appcode` | string | **必填**。该应用的 appcode |
| `riskLevel` | string | 只能继续收紧顶层 `riskLevel`，不能提权 |

`apps.<name>` 不支持配置 `accessKey`、`baseDomain`、`apiMap`、`*Domain` 或 `region`。若旧配置文件中残留这些字段，业务命令与 `config list` 会直接报错拒绝执行，可用 `rabetbase config delete <key> --app <name>`（全局加 `--global`）清理后再将配置移至顶层：

```bash
rabetbase config delete accessKey --app order
rabetbase config delete baseDomain --app order
rabetbase config delete studioDomain --app order
```

## 优先级

每个配置项的解析优先级从高到低（`appcode` 不从环境变量自动解析，必须来自 `--appcode` 或配置文件）：

```
CLI flag (--appcode, --format, --app ...)
  ↓
当前项目 app profile / 顶层字段
  ↓
环境变量 (RABETBASE_FORMAT, RABETBASE_APP ...)
  ↓
全局级 ~/.rabetbase.json app profile / 顶层字段
  ↓
内置默认值（baseDomain 默认 app.lovrabet.com）
```

业务落点类字段以当前项目为主。`appcode` 不允许从 shell 残留环境变量自动推断；CI 或一次性脚本如需使用环境变量，必须显式传 `--appcode "$RABETBASE_APPCODE"`。对需要 App Code 的业务命令，如果检测到 `RABETBASE_APPCODE` / `LOVRABET_APPCODE` 已设置但未显式传 `--appcode`，且当前解析结果为空或与环境变量不同，CLI 会直接拒绝执行，避免误操作其他应用。`RABETBASE_APP` 仅作为无项目配置时的临时应用名 fallback。

## 环境变量

所有环境变量以 `RABETBASE_` 为前缀，兼容旧前缀 `LOVRABET_`。

| 环境变量 | 对应配置项 | 说明 |
|----------|-----------|------|
| `RABETBASE_APPCODE` | — | 仅作为 shell 变量供脚本显式传给 `--appcode`；业务命令检测到冲突时会拒绝执行 |
| `RABETBASE_ACCESS_KEY` | `accessKey` | Access Key |
| `RABETBASE_FORMAT` | — | 输出格式 |
| `RABETBASE_PAGE_SIZE` | — | 分页大小 |
| `RABETBASE_VERBOSE` | — | 全局 verbose 开关（`1` 或 `true` 启用），仅环境变量，不支持配置文件 |
| `RABETBASE_APP` | — | 无项目显式选择时的临时应用名 fallback（显式切换优先用 `--app`） |

## 其他设置

通过 `rabetbase config init --base-domain <host>` 设置部署网关，按服务覆盖 `apiMap`、单个服务 Domain 或 `cdn` 使用 `rabetbase config set`。连接配置统一保存在同作用域的 `.rabetbase.json`。仅当项目将 `baseDomain` 切换为与全局不同的站点时，才隔离全局层的部署地址、`apiMap` 与 `cdn`；仅设置 `cdn`、`userCenterDomain`、单个服务 Domain 或相同 `baseDomain` 时，只覆盖对应字段，保留其他全局地址。

项目根目录的 `.rabetbase-api.json` 保存 SDK 生成目录与分组。顶层 `apiDir` 是共享目录，`apps.<name>.apiDir` 可指定该应用的目录，`apps.<name>.apiGroup` 可将同一目录中的多个应用归入同一模型注册表。单应用平铺配置使用 AppCode 作为布局中的名称。

输出用 `--format` 或 `RABETBASE_FORMAT`，使用共享分页参数的命令可用正整数 `RABETBASE_PAGE_SIZE` 设置默认条数；其他命令按自身帮助中的分页参数与默认值执行。CLI 指引和 SDK 版本配置的 CDN 基址可用 `RABETBASE_TEMPLATE_BASE_URL` 指定。API 目录按 `api pull --output > RABETBASE_API_DIR > 应用布局 apiDir > 共享布局 apiDir > ./src/api` 选择。

## 配置文件查找规则

| 作用域 | 查找目录 | 文件名优先级 |
|--------|---------|------------|
| 项目级 | 从 `process.cwd()` 向父目录查找 | 仅 `.rabetbase.json` |
| 全局级 | `~`（用户 HOME） | 仅 `.rabetbase.json` |

配置合并使用固定模型，`inherit` 不是受支持的配置项：

- 项目显式值覆盖全局显式值。
- 地址合并规则：仅当项目将 `baseDomain` 切换为与全局不同的站点时，隔离全局层的 `baseDomain`、8 个服务 Domain、`apiMap`、`cdn`、`region`、`apps` 与 `defaultApp`。未切换 `baseDomain` 时（包括设置相同 `baseDomain`、仅覆盖 `userCenterDomain`、`cdn`、单个 API `*Domain` 或局部 `apiMap`），单字段覆盖仅影响该字段，`apiMap` 按键浅合并，其余全局地址保留继承。
- 凭据继承规则：地址合并与凭据继承独立判断。仅当项目未切换 `baseDomain` 且有效配置的全部 7 个 API 服务 origin（不含 `userCenterDomain` 和 `cdn`）与全局完全一致时，才继承全局 `accessKey`；否则不继承全局 `accessKey`。
- 写配置保护：文件内存在持久化 `accessKey` 时，`config init`、`config set`、`config delete` 若会改变 7 个 API 服务 origin（含从旧 `region` 迁移），会被直接拒绝并保持原文件不变（`--yes` 不可绕过），须先 `auth logout` 或 `config delete accessKey`。
- 同一文件同时指定 `defaultApp` 和顶层 `appcode` 时，优先使用 `defaultApp`。
- 配置文件若包含不受支持的 `region` 字段，依赖连接配置的命令会在请求前报错拒绝执行；移除 `accessKey`（如有）后运行 `rabetbase config init --base-domain <host>` 或替换为 `baseDomain` 即可修复。
- 旧配置中的 `inherit` 会被忽略，可用 `rabetbase config delete inherit` 清理。

> **为什么固定为项目主导**：避免全局 `.rabetbase.json` 中的 `defaultApp` / `apps` 在用户进入项目后被无声继承（曾导致写操作误选应用）。`api list` / `api pull` 仍可通过 `--global` 显式读取双层 apps。

## 示例

### 最小化（CI 环境用环境变量）

```json
{}
```

```bash
export RABETBASE_APPCODE=app-xxx
rabetbase dataset list --appcode "$RABETBASE_APPCODE"
```

### 指定官方站点示例

连接海外测试站点 `app.daily.lovrabet.ai`：

```json
{
  "appcode": "app-xxxxxxxx",
  "baseDomain": "app.daily.lovrabet.ai"
}
```

### 多应用 + 限制风险

```json
{
  "riskLevel": "write",
  "defaultApp": "order",
  "apps": {
    "order": {
      "appcode": "app-order-001"
    },
    "product": {
      "appcode": "app-product-002",
      "riskLevel": "read"
    }
  }
}
```

```bash
rabetbase sql list --app order
rabetbase dataset list --app product
```

## config 命令

### config set

写入配置项：

```bash
# 写入项目级配置（默认；须在能解析到项目 .rabetbase.json 的目录下执行）
rabetbase config set --key studioDomain --value https://custom-studio.example.com/api/studio

# 写入全局配置（任意目录）
rabetbase config set --key studioDomain --value https://custom-studio.example.com/api/studio --global
```

`config set` **默认写入项目**配置文件（当前工作目录能解析到 `.rabetbase.json` 等）；加 **`--global`** 则写入 **`~/.rabetbase.json`**。

若当前目录**没有**项目配置文件且**未**指定 `--global`，CLI **拒绝执行**并提示使用 `--global` 或先 `rabetbase workspace init --appcode <code>`，**不会**静默改全局。

### config get

读取配置项（读取合并后的值）：

```bash
rabetbase config get --key studioDomain
# 输出: https://custom-studio.example.com/api/studio
```

### config delete

删除当前作用域显式配置的 key；命令幂等，key 已不存在时仍成功返回。默认删除项目层，`--global` 删除全局层。`riskLevel` 受保护，不能通过 CLI 删除。

```bash
rabetbase config delete studioDomain
rabetbase config delete studioDomain --global
```

### config list

以 JSON 格式输出当前合并后的生效配置（包含内存中展开后的完整 8 个 Domain，`accessKey` 自动脱敏，不改写磁盘上的 `.rabetbase.json`）：

```bash
rabetbase config list
rabetbase config list --app order
```

## 诊断命令

遇到配置问题时，用 `rabetbase doctor` 快速定位问题：

```bash
rabetbase doctor
```

输出包括：CLI 版本、配置文件路径、**各侧配置文件 JSON 语法是否合法**（非法则该侧内容在合并时会被忽略）、合并后的所有配置项（appCode / baseDomain / accessKey 配置状态 / riskLevel 等）、展开后的全部 8 个服务基址、认证状态。

多应用列表与来源说明见 [`rabetbase app list`](rabetbase-app-list.md)（`items` / `meta` / `definedIn`）。

## 网关域名和自定义服务地址

切换官方或独立部署网关只需设置 `baseDomain`（缺省为 `app.lovrabet.com`，官方可选 `app.lovrabet.com`、`app.lovrabet.ai`、`app.daily.lovrabet.ai`）：

```bash
rabetbase config init --base-domain app.lovrabet.ai --global
```

也可以在 `baseDomain` 基础上通过 `config set` 按项覆盖 `apiMap`、`cdn` 或单个服务 Domain（详见 [config init](rabetbase-init.md)）：

```bash
# 写入全局配置（所有项目生效）
rabetbase config set --key studioDomain --value https://your-studio.example.com/api/studio --global
rabetbase config set --key userDomain --value https://your-user.example.com/api/auth --global
rabetbase config set --key runtimeDomain --value https://your-runtime.example.com/api/runtime --global
rabetbase config set --key harnessDomain --value https://your-harness.example.com/api/harness --global
rabetbase config set --key skillDomain --value https://your-skills.example.com/api/skill --global
rabetbase config set --key kbServiceDomain --value https://your-kb-service.example.com/api/knowledge-base --global
rabetbase config set --key businessGraphDomain --value https://your-graph.example.com/api/bussiness-graph --global
rabetbase config set --key apiMap --value '{"auth":"/gw/api/auth","studio":"/gw/api/studio"}' --global
```

未配置 `baseDomain` 与显式服务地址时，CLI 默认基于 `app.lovrabet.com` 展开 8 个服务地址；当有效 `baseDomain` 为海外官方站点（`app.lovrabet.ai` / `app.daily.lovrabet.ai`）且未显式配置 `cdn` 时，自动选用海外 CDN。

`cdn` 只保存在主配置顶层，含 `libraries` 和 `lovrabet`。前端开发入口在 Vite 代码中定制，SDK 生成文件不作为 CLI 配置来源。
