# Java 扩展服务（Java Extension Service）

在 Lovrabet 应用内用 Java 实现 HTTP 接口。用 AppCode、HTTP 方法和路径定位接口。一个应用的 Extension JAR 可以包含多个接口，发布会影响整包。

## 先确定要交付什么

- **只调用已有接口**。用运行态 `lovrabet ext list` 发现当前应用已部署的接口，按方法和路径用 `lovrabet ext describe` 核对契约、权限和副作用，获授权后用 `lovrabet ext call` 调用并核对业务结果。到此结束，无需建项。
- **修改已有接口**。先查调用方与实现归属。修改 Java Handler 时在原模块内改，即使涉及事务或调用已有 SQL。只改 BFF 对扩展的调用时沿用 BFF。
- **新增接口**。先按主 Skill「交付形态与工程选型优先级」确定实现归属（Dataset 前后置 `HOOK` 与 `notification` 等脚本扩展固定用 BFF；默认服务端编排与同库查询走 BFF / Custom SQL）。确定使用 Java 扩展服务后，核实依赖准入和执行时限，并优先复用目标应用已有独立扩展仓（尚无时再按需新建，不因仅有前端子应用仓就自动增建 Java 仓）。
- **确定用 Java 后**，结合目标 AppCode、仓库的 SDK 依赖、Handler 与路由确认工程归属。确认已有目标独立仓后，直接在其中增改接口。仅有 `pom.xml` 不能证明是目标工程。已知线上有扩展但找不到源码时先定位原仓库，避免用新样板替代现有整包。
- **新建工程**。确认需要新建独立的 Java 扩展仓后，在独立目录按 [project create](../references/rabetbase-project-create.md) 选择 `--type java-extension`（不嵌套在前端子应用仓内）。仅要求初始化时，核对工程文件与应用绑定后结束。只需绑定已有工程时用 [workspace](../references/rabetbase-workspace.md)。

## 进入目标工程

- 内置工程先读根目录 `AGENTS.md`，只执行目标任务所需的步骤。编写接口时按需查阅 `DEVELOPMENT.md`。自定义工程遵循目标模块的开发规范和构建脚本。
- 以工程实际依赖和 SDK 签名为准，按版本参考[官方 Starter](https://github.com/lovrabet/lovrabet-ext-java-starter)。准备依赖前核对安装脚本，避免覆盖已有 SDK。
- 操作远端前核实应用、环境和权限。CLI 与调试凭据独立，勿将凭据写入源码或日志。涉及数据时先查目标应用元数据（`rabetbase dataset detail --code <datasetCode>` 核实存储类型、字段与 `data.dbtable`，`rabetbase db list` 核实外部数据源 `dbId`），写入后按需回读，结果不明时停止依赖写入：平台内置 `METADATA` 数据集（无外部 `dbId`、不支持 `inlineSql`）与常规单表操作走 `Context.dataset(datasetCode)`；多分支并行开发下的外部 `DB_TABLE` 复杂多表 JOIN 或聚合查询通过 `Context.inlineSql(sql, dbId, params)`（事务内 `tx.inlineSql(...)`）执行随 Git 分支版本化管理的源码内联 SQL（`#{param}` 参数化占位符，严禁 `${...}` 拼接），无需向云端推送共享 `Custom SQL`。
- 与独立前端子应用仓跨仓本地联调时，前端代码统一通过 `@lovrabet/sdk` 的 `lovrabetClient.ext` 调用相对 `@Api` 路径：日常 `npm run start` 始终请求云端已部署接口；联调本机扩展服务时先在本仓启动 `./dev.sh`（默认端口 `9090`），核对前端仓 `package.json` 含 `start:ext` 脚本且绑定同一 AppCode 后运行 `npm run start:ext`（端口不同时通过本地回环地址 `EXT_DEV_URL` 或 `VITE_EXT_DEV_URL` 覆盖）并在浏览器直开本地 Vite 开发页，此时 Dataset / BFF / Custom SQL 及其他应用仍走云端，仅当前绑定应用的 `{runtimeMount}/ext/v1/apps/{appCode}/`（标准部署为 `/api/runtime/ext/v1/apps/{appCode}/`）经本地 Vite 同源代理转发到本机扩展服务（嵌入远端 `icestark` 宿主页面验收时不改写全局 `fetch`）。双仓同步上线时先发布向后兼容的后端 JAR，再更新前端子应用静态资源版本（回滚顺序相反）。

## 接口元数据

- 先看工程 `DEVELOPMENT.md` 的参数映射。路径、查询、业务头和列表响应参考 GET 示例，嵌套请求、嵌套响应和事务参考 POST 示例。使用目标应用的真实配置和权限，勿照搬示例数据模型。
- 在 `@Api` 写清用途、权限和副作用。用 `@ApiParam` 完整声明所有对外的路径、查询和业务头参数（运行态 CLI 在已有查询声明时拒绝未列出的查询键），用 `requestBody` 与 `@ApiField` 描述实际 JSON 输入。默认值和示例为文本，范围写入说明并由 Handler 校验。
- 有稳定 JSON 响应类型时默认用 `responseBody` 指向实际业务 DTO 或 record。动态结构或原始响应可省略，无需重复定义 DTO。核对 `/_catalog` 的 `parameters`、`requestSchema`、`responseSchema` 与实际请求和返回。旧清单声明不完整时从可信契约核实，不猜测输入或输出。

## 打包、发布与回滚

- 优先按工程 `AGENTS.md` 使用团队指定的发布脚本或流水线。未指定时，有模板脚本就用 `./deploy.sh --help` 核对目标和用法。没有上述入口时使用下表的标准接口。`rabetbase` CLI 不提供 Extension JAR 上传、发布或回滚命令。
- 本地交付核对 `target/<artifactId>.jar`、业务 `@Api`、测试、SDK 版本与 SHA-256。单包不超过 50 MB，排除平台 SDK、违禁依赖、调试入口和凭据。未获发布授权时仅交付本地结果和待执行命令。
- 发布与回滚分别需要明确授权。写入前核对环境、应用、当前版本和目标。写后确认状态和历史的 `activeVersion` 均为目标版本，目标历史记录的 `active` 为 true 且 SHA-256 与预期一致，再核对线上路由并验证业务。`running` 和 `runningVersion` 只反映响应节点，节点未加载或暂未同步时稍后复查。结果不明时先回读，不重复提交或自动回滚。

以下路径相对可信的 HTTPS Runtime 基址，保留挂载前缀（标准部署为 `/api/runtime`）。通过 `X-User-AK` 请求头认证，管理操作需应用管理权限。检查 HTTP 2xx 和响应的 `success: true`，再核对返回数据。

| 操作 | 方法与路径 | 核对项 |
| --- | --- | --- |
| 发布 | `POST /ext/admin/apps/{appCode}/releases` | multipart 表单传 `file`、`sha256`、`autoActivate=true`，确认 `activated: true` 并记录返回版本 |
| 状态 | `GET /ext/admin/apps/{appCode}/status` | 区分应用激活版本与节点运行版本 |
| 版本列表 | `GET /ext/admin/apps/{appCode}/releases/history?limit=20` | 最多 100 条，回滚前确认目标版本与摘要 |
| 回滚 | `POST /ext/admin/apps/{appCode}/rollback?version={version}` | 核对返回版本，回滚不会撤销业务数据 |
| 路由 | `GET /ext/v1/apps/{appCode}/_catalog` | 读取当前 Worker 内存路由，可能触发启动。按目标版本核对方法、路径和元数据 |
