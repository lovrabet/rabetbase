# `.rabetbase.json` 配置参考

项目级配置文件，放在项目根目录。CLI 启动时自动读取，全局配置（`~/.rabetbase.json`）作为 fallback。

这份文件描述的是**本地配置模型**：应用及其 AppCode、用户凭证、风险等级、国家/地区、环境和服务地址。

它**不是**平台应用目录。若要查看当前登录账号在平台上能访问哪些应用，应使用 `rabetbase app list --remote`，而不是直接查看 `.rabetbase.json`。

应用配置只自动读取 `.rabetbase.json`，不会把 `.lovrabet.json` 或 `.lovrabetrc` 当作 Rabetbase 配置。`.lovrabet.json` 属于 Lovrabet 运行态 CLI，可与 `.rabetbase.json` 在同一项目共存；Rabetbase 命令不会迁移、改写或删除它。

需要认证的 CLI 请求对每个目标应用依次读取 `apps.<name>.accessKey`、项目顶层 `accessKey`、`RABETBASE_ACCESS_KEY`、`LOVRABET_ACCESS_KEY`、全局顶层 `accessKey`，跳过空白值。原项目若只有 Cookie，保留原文件并补充用户 AK。使用 `config get/list` 查看配置时，凭据值会脱敏。

日常和线上分别使用各自项目及所选应用的有效服务地址。排障时核对实际请求地址和对应凭据，不根据目录名或相同的 AppCode 推断连接一致，也不切换到另一套配置重试。

## 初始化

```bash
rabetbase workspace init --appcode <code>
```

绑定一个应用时，项目顶层写 `appcode` 即可。首次安装后设置全局节点时，加上 `--global`，例如 `rabetbase config init --global --region id`。

## 单应用模式（默认）

```json
{
  "appcode": "app-xxxxxxxx"
}
```

需要切换到多应用时，用 `rabetbase workspace add <名称> --appcode <code>` 登记另一个应用。共用的凭据和服务地址写在项目顶层，每个应用只填写自己的差异。只有一个命名 profile 的既有文件也会自动选中该应用。

### 完整字段

全局和项目文件均可省略所有顶层字段。每个已登记应用须填写 `apps.<名称>.appcode`；其余 profile 字段可选。编辑器可通过可选的 `$schema` 指向已安装包中的 `@lovrabet/rabetbase-cli/templates/config/rabetbase-config.schema.json`。

使用官方印尼节点只需：

```json
{
  "region": "id"
}
```

按需配置服务地址。配置文件同时有 `region` 时，显式地址逐项优先；可用 `rabetbase doctor` 查看生效地址。设置 `kbServiceDomain` 可单独覆盖知识库基址。示例：

```json
{
  "region": "global",
  "userCenterDomain": "https://user.example.com",
  "userDomain": "https://gateway.example.com/api/auth",
  "studioDomain": "https://gateway.example.com/api/studio",
  "runtimeDomain": "https://gateway.example.com/api/runtime",
  "skillDomain": "https://gateway.example.com/api/skill",
  "kbServiceDomain": "https://gateway.example.com/api/knowledge-base"
}
```

## 多应用模式

一个项目对接多个 Lovrabet 应用时，可用 `defaultApp` 指定默认应用：

```json
{
  "defaultApp": "order",
  "apps": {
    "order": {
      "appcode": "app-yyyyyyyy",
      "riskLevel": "write"
    },
    "product": {
      "appcode": "app-zzzzzzzz",
      "region": "id"
    }
  }
}
```

每个 app profile 可单独覆盖普通顶层字段。顶层 `region` 是共享国家/地区回退值，`apps.<name>.region` 优先；因此同一个项目可以同时登记中国大陆与印尼应用。唯一 app 自动激活；两个及以上 app 必须通过 `--app <name>` 临时选择，或用 `defaultApp` 持久选择，CLI 不按 JSON key 顺序猜测。独立 CLI 按所选应用的 `riskLevel`、项目顶层、`RABETBASE_RISK_LEVEL`、全局顶层的顺序取首个已设置的等级，缺省为 `write`。权限不足时停止执行并请求授权人员处理；Agent 和自动化脚本不得自行修改 `riskLevel`、配置文件、环境变量或尝试提权。

管理命令（声明式 flags，非位置参数）：

```bash
rabetbase workspace add order --appcode app-order-001
rabetbase workspace add product --appcode app-product-002 --region id
rabetbase workspace use --app order
rabetbase app list
rabetbase workspace remove product --yes
```

## 字段说明

### 顶层字段

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `appcode` | string | — | 单应用项目的默认 AppCode |
| `env` | string | `"production"`（省略） | Lovrabet 平台自身产品研发迭代的环境：`daily` 为平台日常测试，`production` 为平台线上 |
| `accessKey` | string | — | CLI API 请求使用的用户 AccessKey |
| `riskLevel` | string | `"write"` | 允许执行的最高风险等级。可选值：`read`、`write`、`high-risk-write` |
| `region` | string | `"cn"`（省略） | 官方节点快捷配置：当前开放 `cn`、`id`、`global`。显式未知值会阻止业务命令回落默认节点，先用 `rabetbase doctor` 定位后修复 |
| `defaultApp` | string | — | 多应用模式下的默认应用名称；单应用省略 |
| `apps` | object | — | 多应用配置。key 为应用名，value 为 AppProfile（见下方） |
| `userDomain` | string | 平台默认 | 身份服务的 HTTPS 基址，可带挂载路径 |
| `userCenterDomain` | string | 当前地区与环境的官方页面 | 用户中心浏览器页面的 HTTPS origin，可与企业 API 清单一起使用 |
| `runtimeDomain` | string | 平台默认 | Runtime 服务基址，可带挂载路径 |
| `studioDomain` | string | 节点默认 | Studio 服务基址，可带挂载路径 |
| `skillDomain` | string | 节点默认 | Skill 服务基址，可带挂载路径 |
| `kbServiceDomain` | string | 当前地区和环境的知识库地址（如有） | KB Service 管理与搜索基址；无法解析有效地址时搜索报错，可用 `--kb-service-url` 单次覆盖 |

### AppProfile 字段（`apps.*` 内的每个应用）

| 字段 | 类型 | 说明 |
|------|------|------|
| `appcode` | string | **必填**。该应用的 appcode |
| `region` | string | 覆盖顶层国家/地区；当前可写 `cn`、`id`、`global`。显式 `cn` 会保留，以便覆盖顶层 `id` |
| `userCenterDomain`、`userDomain`、`studioDomain`、`runtimeDomain`、`skillDomain`、`kbServiceDomain` | string | 逐项覆盖当前应用的服务地址。格式与顶层同名字段一致。未覆盖的服务沿用主配置和地区默认值；页面地址与 CDN 共用主配置顶层。 |
| `env` | string | 覆盖顶层 Lovrabet 平台研发迭代环境，含义同顶层 `env`；默认值省略 |
| `accessKey` | string | 覆盖顶层 `accessKey` |
| `riskLevel` | string | 只能继续收紧顶层 `riskLevel`，不能提权 |

针对一个已登记应用操作地址时，显式传 `--app <名称>`。在项目文件中设置或读取自己的 Studio 地址：

```bash
rabetbase config set --key studioDomain --value https://gateway.example.com/custom/studio --app order
rabetbase config get --key studioDomain --app order
rabetbase doctor --app order
rabetbase config delete studioDomain --app order
```

`config get --app` 返回应用显式保存的值，`doctor --app` 显示生效地址。删除覆盖后该应用恢复继承。操作全局文件里已登记的应用时加 `--global`。

## 优先级

每个配置项的解析优先级从高到低（`appcode` 不从环境变量自动解析，必须来自 `--appcode` 或配置文件）：

```
CLI flag (--appcode, --format, --app ...)
  ↓
当前项目 app profile（包括 `region`）/ 顶层字段
  ↓
环境变量 (RABETBASE_ENV, RABETBASE_FORMAT ...)
  ↓
全局级 ~/.rabetbase.json app profile / 顶层字段
  ↓
内置默认值
```

业务落点类字段以当前项目为主。`appcode` 不允许从 shell 残留环境变量自动推断；CI 或一次性脚本如需使用环境变量，必须显式传 `--appcode "$RABETBASE_APPCODE"`。对需要 App Code 的业务命令，如果检测到 `RABETBASE_APPCODE` / `LOVRABET_APPCODE` 已设置但未显式传 `--appcode`，且当前解析结果为空或与环境变量不同，CLI 会直接拒绝执行，避免误操作其他应用。`RABETBASE_APP`、`RABETBASE_ENV` 仍只作为无项目配置时的显式选择 / 环境 fallback。

## 环境变量

所有环境变量以 `RABETBASE_` 为前缀，兼容旧前缀 `LOVRABET_`。

| 环境变量 | 对应配置项 | 说明 |
|----------|-----------|------|
| `RABETBASE_APPCODE` | — | 仅作为 shell 变量供脚本显式传给 `--appcode`；业务命令检测到冲突时会拒绝执行 |
| `RABETBASE_ENV` | `env` | Lovrabet 平台自身研发迭代环境；无项目 env 时的 fallback |
| `RABETBASE_ACCESS_KEY` | `accessKey` | Access Key |
| `RABETBASE_FORMAT` | — | 输出格式 |
| `RABETBASE_PAGE_SIZE` | — | 分页大小 |
| `RABETBASE_VERBOSE` | — | 全局 verbose 开关（`1` 或 `true` 启用），仅环境变量，不支持配置文件 |
| `RABETBASE_APP` | — | 无项目显式选择时的临时应用名 fallback（显式切换优先用 `--app`） |

## 其他设置

通过 `rabetbase config init --domain-config <文件>` 导入企业路由。连接配置统一保存在同作用域的 `.rabetbase.json`。部署清单只作一次性导入输入，不参与后续命令解析。项目显式选择官方地区或导入完整企业连接后，不补入全局服务地址；局部服务覆盖保留既有全局默认继承。

项目根目录的 `.rabetbase-api.json` 保存 SDK 生成目录与分组。顶层 `apiDir` 是共享目录，`apps.<name>.apiDir` 可指定该应用的目录，`apps.<name>.apiGroup` 可将同一目录中的多个应用归入同一模型注册表。单应用平铺配置使用 AppCode 作为布局中的名称。

输出用 `--format` 或 `RABETBASE_FORMAT`，使用共享分页参数的命令可用正整数 `RABETBASE_PAGE_SIZE` 设置默认条数；其他命令按自身帮助中的分页参数与默认值执行。CLI 指引和 SDK 版本配置的 CDN 基址可用 `RABETBASE_TEMPLATE_BASE_URL` 指定。API 目录按 `api pull --output > RABETBASE_API_DIR > 应用布局 apiDir > 共享布局 apiDir > ./src/api` 选择。

## 配置文件查找规则

| 作用域 | 查找目录 | 文件名优先级 |
|--------|---------|------------|
| 项目级 | 从 `process.cwd()` 向父目录查找 | 仅 `.rabetbase.json` |
| 全局级 | `~`（用户 HOME） | 仅 `.rabetbase.json` |

配置合并使用固定模型，`inherit` 不是受支持的配置项：

- 项目显式值覆盖全局显式值。
- 项目存在时，共用用户 AK、风险上限、地区与显式服务地址可以来自全局配置；不继承 `apps` / `defaultApp` / `appcode` 等项目状态。
- `apps` / `defaultApp` 始终项目隔离，避免研发写操作落到全局应用。
- `region` 是 Domain fallback profile；显式 Domain 按普通 key 继承和覆盖，不会被 `region` 清除或屏蔽。
- 同一文件同时指定 `defaultApp` 和顶层 `appcode` 时，优先使用 `defaultApp`。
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

### Lovrabet 平台自身研发测试示例

连接 Lovrabet 平台日常测试环境 `daily`：

```json
{
  "appcode": "app-xxxxxxxx",
  "env": "daily"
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
rabetbase config delete inherit  # 清理已移除的旧字段
```

### config list

以 JSON 格式输出当前合并后的完整配置：

```bash
rabetbase config list
```

## 诊断命令

遇到配置问题时，用 `rabetbase doctor` 快速定位问题：

```bash
rabetbase doctor
```

输出包括：CLI 版本、配置文件路径、**各侧配置文件 JSON 语法是否合法**（非法则该侧内容在合并时会被忽略）、合并后的所有配置项（appCode / env / accessKey 配置状态 / studioDomain 等）、各服务基址、认证状态。

多应用列表与来源说明见 [`rabetbase app list`](rabetbase-app-list.md)（`items` / `meta` / `definedIn`）。

## 地区和自定义服务地址

官方节点使用内置完整映射，默认 `cn` 可省略：

```bash
rabetbase config set --key region --value id --global
```

已有连接清单时，可一次导入自定义服务地址：

```bash
rabetbase config init --domain-config ./lovrabet-domains.json
```

推荐使用 `lovrabet-routing/v1`，声明 CLI 所需的 `userDomain`、`runtimeDomain`、`skillDomain`、`cdn.libraries` 与 `cdn.lovrabet`，知识库地址通过可选的 `kbServiceDomain` 配置，并兼容成对出现的 `localDomain`、`certificateDomain`。Domain 默认写成共用 HTTPS 字符串，确有差异时可按消费者覆盖。也可导入扁平 Domain 文件。两种格式的校验和覆盖规则见 [`rabetbase config init`](rabetbase-init.md)。

也可以逐项覆盖：

```bash
# 写入全局配置（所有项目生效）
rabetbase config set --key studioDomain --value https://your-studio.example.com/api/studio --global
rabetbase config set --key userDomain --value https://your-user.example.com --global
rabetbase config set --key runtimeDomain --value https://your-runtime.example.com --global
rabetbase config set --key skillDomain --value https://your-skills.example.com --global
rabetbase config set --key kbServiceDomain --value https://your-kb-service.example.com --global
```

`region` 选择内置地址，默认 `cn`，配置文件可省略；当前开放 `cn`、`id`、`global`，通过参数或交互选择节点时保存对应的 `region`。每个官方节点直接配置最终 `cdn.libraries` 与 `cdn.lovrabet`，因此可按节点使用独立 CDN；中国大陆当前使用 AliCDN，印尼当前使用 Cloudflare cdnjs。导入清单时保存显式 Domain 与 CDN。项目级配置可覆盖全局配置；默认项目合并会继承全局节点配置。

CLI 通过 `@lovrabet/fetch` 根据已有页面上下文生成辅助链接，缺少地址时省略链接，不影响 API。新建工程不复制 `appDomain`，清单导入不消费该字段，不要为初始化或导航新增它。已有工程顶层显式 `appDomain` 仅兼容读取，应用 profile 不另设页面地址。`cdn` 只保存在主配置顶层，含 `libraries` 和 `lovrabet`。

## 旧连接配置的一次性迁移

以当前命令的退出码和实际结果判断，不把配置警告等同于执行失败：

- 命令成功且仅提示旧配置迁移或与当前服务无关的配置问题：说明警告后继续已授权任务，不要求先迁移，也不擅自改配置。
- 命令因目标不明确、当前服务配置无效或要求迁移而失败：先核对错误指出的配置来源和作用域，修复后再重试。部分命令仍需完整连接预检，不能把一次成功外推为其他命令也可跳过检查；不得猜测地区/域名、删除旧路由文件或切换身份来绕过阻断。

迁移会修改配置；先预览，确认影响且已获配置修改授权后才正式执行：

```bash
rabetbase config migrate --dry-run
# 仅在确认预览并获配置修改授权后执行
rabetbase config migrate
```

按实际配置来源选择作用域：项目配置不加 `--global`，全局配置在两条命令中均加 `--global`。预览隐藏 AK，执行保留原有 AK、应用绑定、profile 服务覆盖和当前生效地址。旧文件中的地址与主配置冲突时，迁移沿用迁移前已生效的服务覆盖，不由 Agent 选择。迁移成功后旧文件保存为 `.rabetbase-routing.json.bak`，备份不参与执行；已有备份不覆盖，失败保留原配置。重复执行返回无须迁移。

`config migrate` 用于保持当前连接；`config init --domain-config <file>` 用于导入指定连接并替换顶层连接字段，保留既有应用 profile。不要把重新导入当作保留当前覆盖项的迁移。服务地址修改后运行 `rabetbase api pull` 刷新模型与 SDK，再重启 Vite 或重新构建。

前端建项不继承 `localDomain` / `certificateDomain`，开发入口在 Vite 代码中定制。SDK 生成文件不作为 CLI 配置来源。
