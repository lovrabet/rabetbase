# rabetbase workspace

配置当前项目工作空间使用哪些 Lovrabet 应用。它是面向当前项目目录的推荐入口，所有子命令仅读写当前项目的 `.rabetbase.json`。

> **边界**：`workspace` 负责当前项目目录的应用绑定（`init` / `use`）与应用清单维护（`add` / `remove`），全部子命令仅操作当前项目 `.rabetbase.json`（不能在用户主目录 `~` 下执行）。纯事实查询「有哪些 app」用 [`app list`](rabetbase-app-list.md)。

**选型**：首次安装后设置全局部署网关用 `rabetbase config init --global --base-domain app.lovrabet.ai`（以海外站为例）；当前目录还没绑定 app → `workspace init`（单应用不写 `defaultApp`）；已有配置只再登记 profile → `workspace add`；多应用切换默认 → `workspace use`。

## 命令

```bash
rabetbase workspace init --appcode <code>
rabetbase workspace init --app <name> --appcode <code>
rabetbase workspace use --app <name>
rabetbase workspace use --app <name> --appcode <code>
rabetbase workspace add <name> --appcode <code>
rabetbase workspace remove <name>
```

## 参数

| Flag | 说明 |
|------|------|
| `--app <name>` | 工作空间里的应用名，如 `crm`、`order`（用于 `init` / `use`） |
| `--appcode <code>` | 应用 App Code；不知道本地应用名时可直接使用 |

`add` / `remove` 用位置参数 `<name>` 指定应用名；`add` 必带 `--appcode <code>`。部署站点与 `accessKey` 统一在顶层配置，不写入单个应用 profile。

## 行为

- `workspace init --appcode app-xxx`：默认在当前项目顶层保存 `appcode`；需要应用别名时加 `--app <名称>`。
- `workspace init --app crm --appcode app-xxx`：用业务名 `crm` 绑定 appcode；若它是唯一应用，不写 `defaultApp`。
- `workspace use --app crm`：切换当前目录默认应用；如果 `crm` 只存在于全局配置，会复制非敏感 profile 字段到当前目录。
- `workspace use --app crm --appcode app-xxx`：直接在当前目录新增或更新 `crm`，并设为默认应用。
- `workspace add crm --appcode app-xxx`：在当前项目 `.rabetbase.json` 登记应用 profile。第一个应用不写 `defaultApp`；增加第二个应用时保留原应用为默认。已存在则更新。
- 部署站点与服务地址属于租户级顶层配置，请使用 `rabetbase config init --base-domain <host>` 或 `rabetbase config set --key <domainKey> --value <url>`（不带 `--app`）。
- `workspace remove crm`：从当前项目 `.rabetbase.json` 移除应用 profile。只剩一个应用时删除冗余的 `defaultApp`，仍有多个应用时才自动切换；若该应用同时在全局配置中有定义，只删项目侧并在结果里提示全局侧仍存在；若该应用仅存在于全局配置中，会明确提示当前项目配置中未找到该应用。

`workspace init` / `workspace use` 不会从全局配置复制 `cookie` / `accessKey` 到项目文件。本地凭证保存在所选项目或全局作用域。SDK 输出目录与模型分组在项目根目录的 `.rabetbase-api.json` 中维护。

## 输出

结构化输出会包含：

- `data.operation`：`workspace.init` 或 `workspace.use`
- `data.configPath`：实际写入的配置文件
- `data.app` / `data.appcode`
- `data.credentialsWritten`：固定表示本命令是否写入凭证

`add` / `remove` 返回单行 `message`（如 `Added app "crm" ...` / `Removed app "crm" ...`），移除时若涉及默认应用切换或全局侧仍有定义会在同一 `message` 里说明。

## 参考

- [rabetbase app list](rabetbase-app-list.md) — 查看本地或平台应用列表（只读事实）
- [`.rabetbase.json` 配置参考](rabetbase-config.md) — 配置文件结构
