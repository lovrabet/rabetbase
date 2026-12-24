# project create

创建独立的本地前端子应用或 Java 扩展服务源码工程（两类工程按独立仓库按需维护，互不捆绑、不相互嵌套）。选型遵循主 Skill「交付形态与工程选型优先级」：已有目标仓库时直接修改，仅在当前目录绑定应用时用 [workspace](rabetbase-workspace.md)；新建未指定交付形态时默认采用平台云端页面与 SDK / Custom SQL / BFF，确认需要新建本地源码工程（或用户明确指定建项）后再执行本命令。

> **风险等级：write** — 创建项目文件和配置。

创建新子工程时只读复制父工程的有效连接和所选本地 AK；旧父工程的路由文件仅作为本次复制输入，不修改、迁移或归档父文件。新子工程统一写入 `.rabetbase.json`，无需先在父目录执行 `config migrate`。

交互和非交互建项都按最终选择的 AppCode 解析父工程配置。同一 AppCode 匹配多个配置时，先核对环境，用 `--app <配置名>` 指定目标，不能仅凭编码选择。同时传入 `--app` 和 `--appcode` 时，配置名必须存在且对应同一编码，冲突时先核实目标，勿直接删掉其中一个参数重试。

`project create` 仅在建项时生成初始配置。后续 `config init` 和 `config set` 只管理 CLI 连接，不会同步前端模型或 Java 调试文件。变更节点或环境时，按工程 `AGENTS.md` 手动核对应用与地址，或在新目录重新建项。前端须确认 `.rabetbase.json` 中的 `runtimeDomain`，执行 `rabetbase api pull` 后重启 Vite 或重新构建。Java 须单独核对 `src/test/resources/ext-dev.yaml`（共享配置）及本机忽略的 `ext-dev.local.yaml`。

## 命令

```bash
# 交互模式
rabetbase project create

# 指定项目名
rabetbase project create my-project

# 通过 flag 指定
rabetbase project create --name my-project

# 在当前空目录创建前端子应用
rabetbase project create --current-dir --appcode <code>

# 非交互模式
rabetbase project create my-project --appcode <code>

# 在已绑定应用的父工程下使用默认应用，或用 --app <配置名> 指定目标
rabetbase project create orders-api --type java-extension

# 显式指定应用编码，按目标目录二选一
rabetbase project create orders-api --type java-extension --appcode <code>
rabetbase project create --current-dir --type java-extension --appcode <code>
```

## 参数

| Flag | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `<project-name>` | positional | 否 | — | 项目名称（也可用 `--name`） |
| `--type <type>` | string | 否 | `react` | 前端子应用选 `react`，Java 扩展服务选 `java-extension` |
| `--name <name>` | string | 否 | — | 项目名称（优先于位置参数） |
| `--current-dir` | boolean | 否 | `false` | 初始化当前空目录；项目名取目录名，不创建子目录 |
| `--appcode <code>` | string | 否 | — | 绑定的应用 code（跳过交互选择） |
| `--app <name>` | string | 否 | — | 选择已有应用配置并绑定对应 AppCode |
| `--env <env>` | string | 否 | — | 目标环境 |

## 两种模式

1. **交互模式** — 通过提示选择项目配置
2. **非交互模式**（`--non-interactive` 或非 TTY）— 必须提供项目名称，或使用 `--current-dir`；支持 `--appcode` 跳过应用选择

## Java 扩展服务

Java 扩展服务必须绑定应用。显式传入 `--app` / `--appcode`、位于已绑定父工程目录或处于非交互模式时，直接复用配置层唯一解析出的目标应用（当前工程优先，缺省回退全局配置）；在未绑定父工程的独立目录交互式建项且未传 `--app` / `--appcode` 时，提示确认或输入应用编码（配置层已有默认应用时作为默认值预填）。无法唯一确定目标时，非交互模式需传入 `--app` 或 `--appcode`。只有 React 子应用可跳过绑定。

内置模板以工程名生成 Maven artifactId 和 JAR 名称，初始业务路由为空。建项时按配置层计算后的有效 `appCode` 与完整 `runtimeDomain` 写入共享的 `src/test/resources/ext-dev.yaml`（不含 AK，归 Git 管理），并在持久化配置层（`app > project > global`，不含进程临时环境变量）存在有效 `accessKey` 时自动生成被 `.gitignore` 忽略的 `0600` 本地文件 `src/test/resources/ext-dev.local.yaml`（其他成员克隆后可复制 `ext-dev.local.yaml.example` 或用 `LOVRABET_EXT_DEV_AK` 注入）。切换环境后重新核对，CLI 不持续同步该文件。

内置 Java 模板在本地生成，不查询远端应用、不安装 SDK、不生成前端模型、不启动或发布。`DEVELOPMENT.md` 提供参数映射表、GET 查询和 POST 事务示例，初始工程不注册示例路由。需要开发调试时按[Java 扩展服务指南](../guides/java-extension.md)继续。

## 当前目录创建 React 工程

已确定要在当前空目录创建前端子应用时，使用 `rabetbase project create --current-dir --appcode <code>`。新工程的 `package.json` 版本统一从 `1.0.0` 开始，独立于 CLI 和模板版本。这个初始值不能证明该版本已经发布。

**完成口径：**

- 工程绑定目标 AppCode，项目配置、公开路由和 SDK 客户端保持一致。
- 已获取 Dataset 事实，并确认本地模型配置与返回事实一致。
- 项目提供的类型检查和构建验证通过。
- 向用户报告创建结果、Dataset 数量、验证结果及仍需处理的问题。

**关键边界：**

- 当前目录非空时不得覆盖、移动或删除已有内容，应报告冲突。
- `needsProjectUpgrade` 表示模型事实已刷新，但已有项目尚未安装稳定源码入口；新建项目模板正常不会出现该状态。
- `--force --yes` 在注册表模式只用于确认远端空清单，不用于源码迁移。
- 此意图只授权本地工程创建与平台事实读取，不授权修改线上业务数据或平台资源。

`api pull` 的单应用/项目应用清单输出结构见 [`rabetbase-api-pull.md`](rabetbase-api-pull.md)，TypeScript 合并规则见 [`sdk-client-generation.md`](../guides/sdk-client-generation.md)。Agent 可根据实际输出选择检查、修复和验证方式。


项目创建完成后，如需在子应用页面中使用公共组件，先阅读 [`components.md`](../knowledge/components.md) 确认最新组件用法，并可参考项目内 `src/pages/components-demo` 的交互和实现。`components-demo` 必须在项目配置了有效 AppCode 后使用，优先在创建工程时传入 `--appcode <code>`；如创建后补充 AppCode，需执行 `rabetbase config set --key appcode --value <code>` 和 `rabetbase api pull` 完成初始化，否则用户选择、附件上传等依赖应用信息的组件无法使用。示例中的 mock 数据和富文本图片 mock 上传仅用于展示效果，正式页面需按实际业务替换。

## 提示

- `--name` 和位置参数二选一，`--name` 优先
- `--current-dir` 不可与 `--name` 或位置项目名同时使用
- `--current-dir` 只接受空目录；创建失败会保留该目录并清理本次暂存内容
- 非交互模式下缺少项目名且未使用 `--current-dir` 会报错
- 项目名只接受字母、数字、`-`、`_`，不能传绝对路径、`../`、子目录路径或 Windows 保留名称
- 新项目中的 `.rabetbase.json` 保存创建时生效的地区和服务地址，以及全局风险上限，**不会**把全局的 `apps` / `defaultApp` 复制进新项目
- 临时环境变量 AK 不持久化落盘；子工程 `.rabetbase.json` 仅继承所选父工程本地 AK（应用级优先于工程顶层），而 Java 扩展工程被 Git 忽略的 `src/test/resources/ext-dev.local.yaml` 按持久化配置层计算后的有效 AK（`app > project > global`）自动生成。AK 轮换后需同步更新已有工程本地文件。

### React 模板和模型同步

- 前端模板从 CDN 下载并校验 SHA-256，失败时停止。交互与非交互模式都会安装前端依赖并格式化代码。
- 首次拉模型使用所选配置的 `studioDomain` 和有效 CLI 凭据，生成的前端 SDK 使用对应的 `runtimeDomain`。浏览器使用登录态，不使用开发者 AK。
- 新模板只维护 `.rabetbase.json`。官方节点建项时自动按地区与环境将公开用户中心地址 `userCenterDomain` 写入 `.rabetbase.json`（企业独立部署未配置时保持缺省）；Vite 在启动和构建时按白名单读取 `runtimeDomain` 与可选的 `cdn.libraries`（兼容多应用 `apps[defaultApp]` profile），仅在开发服务器运行时向浏览器提供显式 `userCenterDomain`，不从服务 API 地址反向推导页面域名。不得把主配置整体导入前端或注入整个对象。新工程不继承 `appDomain`、`localDomain`、`certificateDomain`；已有父配置保持不变。
- 新项目已经包含稳定 `api.ts` / `client.ts`；若首次同步失败，命令保留工程并报告原因。修正连接、认证或模型冲突后，在工程目录执行 `rabetbase api pull --format compress` 并核对模型数量。

注册表模式下，`models.generated.ts` 保存各 profile 的模型事实与对应 Runtime 地址，不再生成空的 `sdk-config.ts`。`.rabetbase.json` 的 `runtimeDomain` 选择匹配的模型 profile；切换 Runtime 地址后先拉取对应模型，不回退到不匹配的 profile。官方地址包含 `/api/runtime`，自定义地址沿用配置的完整挂载路径。

V3 模板与当前 CLI 使用同一 SDK 版本。新工程将所选 Runtime 的最终地址写入主配置；显式 CDN 配置沿用所选父工程，非默认官方地区沿用节点 CDN。默认开发入口为 `https://dev.lovrabet.com:5173`，域名和证书只在 `vite.config.ts` 的 `local` 代码中定义，定制时修改该处和标准 Vite `server` / `preview` 配置。修改主配置后重启 Vite 或重新构建。服务地址不受开发域名影响。父工程及其旧配置文件保持不变。

## 参考

- [SKILL.md](../SKILL.md)
- [rabetbase config init](rabetbase-init.md)
