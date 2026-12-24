# 自定义页面工作流

本指南说明如何使用 `rabetbase` 创建、修改和发布自定义页面。页面内容由完整 JSX、样式和多语言文件组成。

## 适用范围

适用于以下目标：

- 新建或修改 自定义页面、看板、门户、落地页或复杂交互页面
- 使用 ECharts 实现图表、统计卡片和数据大屏
- 为 `INDEPENDENT_FLOW + CUSTOM_PAGE` 实现发起、待办、详情和任务办理页面

## 前置上下文

- 创建页面前确认 `appCode`；修改页面前确认 `pageId`
- 确认页面目标，以及影响实现的布局、交互、数据和样式约束
- 页面需要驱动独立工作流时，确认 `flowCode`、业务变量契约和页面承担的发起/办理阶段
- 无法确定新建页面或目标页面时，先向用户确认

## 编排规则

### 新建页面

1. 先阅读 [`rabetbase-page-create.md`](../references/rabetbase-page-create.md)
2. 阅读 [`page-templates.md`](../knowledge/custom-page/page-templates.md)，先判断内置模板能否作为页面的主要结构和交互起点；适合时选择 `BLANK`、`ONEPAGE` 或 `DASHBOARD`，不适合时按完整页面内容创建。模板也可在创建或更新页面时作为布局、主题和交互实现参考
3. 根据模板判断和本地内容情况选择创建方式：

| 内容来源 | 处理方式 |
|---|---|
| 使用内置模板 | 直接传 `--page-pattern <BLANK|ONEPAGE|DASHBOARD>`，由 CLI 读取对应模板 |
| 不使用内置模板，且没有本地已有内容 | 在当前工作目录创建临时专用页面目录，生成完整 JSX、样式、词包和组件文件，再将该目录传给 `--page-dir <dir>` |
| 本地已有完整页面目录 | 直接将该目录传给 `--page-dir <dir>`，无需创建临时目录或重新生成内容 |

模板只能作为局部实现参考，或创建后需要替换其中大部分文件时，按不使用内置模板处理，直接准备完整页面目录并使用 `--page-dir`。

`--page-pattern` 与 `--page-dir` 必须且只能选择一个；两者同时提供、均未提供，或 `--page-dir` 指向空目录时，本地校验失败。CLI 会递归读取 `--page-dir` 指向的目录并转换为页面请求内容，Agent 不得自行拼接或转码 `page-content` JSON
4. 先使用与正式创建相同的 `--page-pattern` 或 `--page-dir` 参数执行 `page create --dry-run`，确认页面名称、父菜单和最终页面文件
5. 用户已授权创建页面及随之创建的菜单且预演符合目标时，使用相同参数执行创建。目标或菜单范围变化时先确认
6. 仅当步骤 2 为从零生成内容而创建了临时目录时，流程成功、失败、中断或用户取消后都删除该目录；删除范围仅限本次创建的临时目录，不得删除用户已有页面目录
7. 创建成功时记录 `data.after.pageId`。新页面默认尚未发布
8. 执行 `page custom-detail --id <pageId>`，以 `data.codeContent` 中的完整页面文件为修改基线
9. 需要定制初始文件时，再按“更新页面”流程保存完整页面文件

创建页面会同时创建菜单入口。不得额外调用菜单创建命令重复创建入口。

### 查找或修改已有页面

1. 未知页面 ID 时，先阅读 [`rabetbase-page-custom-list.md`](../references/rabetbase-page-custom-list.md)，执行 `page custom-list`；仅在跨应用或覆盖工作区默认应用时传 `--appcode <appCode>`
2. 按已有运行地址、`data.pages[].pageId` 或 `label` 定位目标；多个候选无法区分时再询问用户；`data.pages[].pageUrl` 用于查看最新保存内容，`data.pages[].runtimePageUrl` 是可选的完整运行态地址；CLI 无法生成时会省略该字段。页面从未发布时，打开此地址会显示错误提示，`data.pages[].editPageUrl` 用于打开页面编辑器
3. 阅读 [`rabetbase-page-custom-detail.md`](../references/rabetbase-page-custom-detail.md)，执行 `page custom-detail --id <pageId>`
4. 只在返回的最新 `data.codeContent` 基础上编辑，不得根据旧缓存或猜测覆盖文件

### 更新页面

1. 阅读 [`rabetbase-page-custom-update.md`](../references/rabetbase-page-custom-update.md)
2. 以 `page custom-detail` 返回的最新完整页面内容为修改基线
3. 需要调整页面模式或交互时，可参考 `BLANK`、`ONEPAGE` 或 `DASHBOARD` 的布局、主题和交互实现，按实际需求选择性合并；模板仅作为实现参考，不直接覆盖已有页面
4. 将新增、修改和保留的所有文件整理到一个专用本地目录
5. 先执行 `page custom-update --expected-version <baseVersion> --page-dir <dir> --dry-run` 审阅完整页面文件
6. 已授权保存且差异符合请求时，用同一完整目录和 `--expected-version` 执行更新。出现意外删除或覆盖时先核对，不提交超出授权的差异
7. 执行 `page custom-detail --id <pageId>`，确认 `codeContent` 已包含预期文件和内容
8. 成功核对后可清理本次临时目录；冲突或中断时保留本地文件，供合并和回读核对
9. 已发布页面更新后，最新保存内容需要再次发布，用户访问的已发布页面才能看到本次修改

`page custom-update` 会完整保存页面文件：传入目录中未包含的文件会被删除。不得只保留本次修改的单个文件，也不得为删除文件再调用不存在的独立删除命令。

当前 CLI 没有逐文件新增、编辑或删除命令。将本地文件操作整理到完整目录后再调用 `custom-update`；每次更新都会创建一个新的保存版本，`custom-detail` 默认读取最新页面内容。

更新时以开始编辑时的 `data.draftVersion` 作为 `--expected-version`。若版本冲突，将自己的改动合入最新源码，并回归受影响的交互后再提交。

### 发布页面

发布预演和正式发布均携带已验收的 `--expected-version`（例如本次保存返回的 `data.after.version`）。

1. 先执行 `page custom-detail --id <pageId>`，确认当前 `data.status`
2. 当前状态为 `FORMAL` 时不执行 `page custom-publish`。若版本矛盾或源码与预期不符，先回读核实，不把本地修改当成已发布
3. 仅在当前状态为 `DRAFT`、`draftVersion` 与已验收版本相同且完整 `codeContent` 未变化时，读取 [`rabetbase-page-custom-publish.md`](../references/rabetbase-page-custom-publish.md)，再执行 `page custom-publish --dry-run`
4. 只有明确授权发布该页面且预演与已验收版本一致时才执行。创建、保存和预览不含发布权限，已有相同范围的发布授权无需重复询问
5. 回读同一应用和页面，核对 `data.after.status` 与详情均为 `FORMAL`、`data.after.formalVersion` 和详情的 `formalVersion` 均为 `--expected-version` 加 1，且完整源码与验收时一致。结果不明时先核实，不重发

`data.pageUrl` 用于查看最新保存内容，包含尚未发布的修改；`data.editPageUrl` 用于打开页面编辑器；`page custom-publish` 成功返回的 `data.runtimePageUrl` 用于查看已发布内容。不要将三者混用。

将页面绑定到独立工作流时，`flowJson.startPath`、`APPROVAL.path` 和 `END.path` 填写完整 `runtimePageUrl`，不能填写菜单原始 `path` 或其他地址。绑定前必须用 `custom-detail` 确认 `status === "FORMAL"`；未发布时先按本节核对发布授权，发布成功并回读 `FORMAL` 后再绑定。

## 页面生命周期

自定义页面的 React JSX 实现有“未发布”和“已发布”两种状态。未发布的修改可通过 `pageUrl` 或编辑器查看，已发布页面只展示最近一次发布的内容。

```text
page create --page-pattern <BLANK|ONEPAGE|DASHBOARD>
或 page create --page-dir <dir>
  → 未发布
  → 生成或更新完整页面文件
  → 未发布
  → page custom-publish
  → 已发布（FORMAL）→ 可通过 runtimePageUrl 查看已发布内容
  → page custom-update
  → 未发布（已发布页面仍显示上一次发布内容）
  → page custom-publish
  → 已发布（FORMAL）→ 已发布页面展示最新发布内容
```

| 阶段 | `pageUrl` 或编辑器可见内容 | 已发布页面可见内容 | 下一步 |
| --- | --- | --- | --- |
| 创建后 | 初始页面文件，尚未发布 | 无新发布内容 | 读取详情并生成或更新内容 |
| 更新后、未发布 | 最新保存内容，尚未发布 | 最近一次已发布内容 | 完成自检并发布 |
| 发布后 | 当前已发布版本，状态为 `FORMAL` | 本次已发布内容 | 通过 `runtimePageUrl` 查看或继续修改 |
| 已发布后再次更新 | 最新保存内容，尚未发布 | 更新前的已发布内容 | 再次发布后才切换已发布页面内容 |

`page custom-detail` 用于确认最新保存内容，`page custom-publish` 用于发布当前保存内容。不要仅因 `custom-update` 成功就认为已发布页面已经更新。

`custom-detail` 返回 `FORMAL` 时跳过重复发布。若版本或内容与预期有冲突，按[发布页面](#发布页面)核实。

### 地址语义

| 操作结果 | 输出字段 | 用途 |
| --- | --- | --- |
| 创建/保存成功 | `pageUrl`、`editPageUrl` | `pageUrl` 查看最新保存内容，`editPageUrl` 打开页面编辑器 |
| 发布成功 | `runtimePageUrl` | 查看最近一次已发布内容 |
| 页面查询 | `pageUrl`、`runtimePageUrl`、`editPageUrl` | 快速打开最新保存内容、运行态页面或页面编辑器 |

## 数据与服务契约

图表与统计场景使用 `page create` 与 `page custom-update/publish` 管理的 React JSX 页面，呈现层直接使用白名单内的 `echarts@5`。

### 选型

根据页面的实际业务需求选择数据访问方式，不要为了简单查询引入 SQL 或 Backend Function：

| 方式 | 适用场景 | 边界 |
| --- | --- | --- |
| 单一数据集请求 | 只涉及一个数据集的查询、详情、分页、筛选、创建、更新或删除 | 严格按照当前数据集 API-doc 返回的调用说明实现，不得自行推测或自由发挥调用标识、方法、字段、参数、返回值或异常处理 |
| Custom SQL | 需要组合多个数据集，或需要数据库完成关联、聚合、分组、排序、计算和复杂筛选 | 先复用或按 SQL 工作流创建、校验并发布 Custom SQL，再通过 `client.sql.execute({ sqlCode, params })` 调用；不要把 CLI 的 `data.rows` 当作运行时返回结构 |
| Backend Function | 需要按当前用户、角色、数据范围或业务规则额外鉴权，或需要数据转换、条件分支、多步编排和外部服务调用 | 将校验和编排放入已确认的 Backend Function，由页面通过 SDK 调用；前端只传业务参数，Backend Function 内按需执行已发布的 Custom SQL；简单查询不额外包装成 Backend Function |
| Flow SDK | 页面发起、查询或办理已发布的独立自定义页面工作流 | 先完整阅读 [`custom-page-flow-sdk.md`](custom-page-flow-sdk.md) 的返回对象字段字典、状态映射和页面组合规则；使用页面注入的 `client.flow()`，不手动拼 Runtime URL、传 `appCode` 或根据字段名猜展示语义 |

判断顺序：先确认单一数据集请求能否满足需求；数据组合和数据库计算是主要问题时选择 Custom SQL；当前用户、角色、数据范围或业务规则需要额外控制时选择 Backend Function；页面需要推进独立工作流时使用 Flow SDK。四种方式可以根据已确认的 SDK 契约配合使用，但不得自行推测方法、参数或返回结构。

页面通过已发布 Custom SQL 的 `sqlCode` + `params` 执行查询；Backend Function 默认使用 `context.client.sql.byName(sqlName).execute({ params })`，`sql.execute({ sqlCode, params })` 仅作兼容路径。Dataset、Custom SQL 或 Backend Function 执行失败时，保留并报告原始错误，根据资源状态、参数与权限定位问题。

页面需要读取或写入数据集时，先按以下顺序确认事实：

1. `rabetbase dataset list --appcode <appCode>` 查找可用数据集
2. `rabetbase dataset detail --code <datasetCode>` 确认字段、类型和必填约束
3. `rabetbase dataset operations --code <datasetCode>` 确认可用操作及其输入
4. 需要生成调用示例时，阅读 [`rabetbase-codegen-sdk.md`](../references/rabetbase-codegen-sdk.md)，使用 `rabetbase codegen sdk`

页面需要调用自定义 SQL 或 Backend Function 时，先通过当前 CLI 获取目标资源事实：

1. SQL：先执行 `rabetbase sql list` 查找可复用 SQL；命中后执行 `rabetbase sql detail --sqlcode <sqlCode>` 确认目标 SQL。没有满足需求的 SQL 时，先阅读并遵循 [`sql-creation-workflow.md`](sql-creation-workflow.md) 与 [`sql-mybatis.md`](sql-mybatis.md)，完成其中规定的流程后，再使用服务端生成的 `sqlCode` 编写页面
2. Backend Function：执行 `rabetbase bff list`，再执行 `rabetbase bff detail --id <id>` 确认目标脚本
3. 按 `@lovrabet/sdk` 的使用规范实现 `client.sql` 或 `client.bff` 调用，不得根据 CLI 返回结构猜测页面调用参数或返回值
4. 页面使用自定义 SQL 前，使用代表性参数执行 `rabetbase sql exec --sqlcode <sqlCode> --params <json> --format json`，确认执行没有报错并检查实际数据结构
5. `sql exec` 仅用于确认 SQL 可执行及返回数据结构。页面代码按 `@lovrabet/sdk` 的使用规范处理 `client.sql` 的返回值，不使用 CLI 输出字段 `data.rows`

当前 CLI 没有按单个数据集返回页面数据访问说明的专用命令。在页面中使用 `client` 前，必须以数据集、SQL 或 Backend Function 的事实，以及对应的 `@lovrabet/sdk` 使用规范为依据；无法确认的字段、接口路径和响应结构不得猜测。

### ECharts 呈现层

- 在自定义页面的 React JSX 实现中直接使用白名单内的 `echarts@5` 构建图表；按组件生命周期初始化、更新和销毁实例。
- ECharts 只消费页面已经取得的业务数据，不负责访问数据库、执行 SQL 或做权限判断。
- `page custom-*` 页面与 `project create` 微前端模板是不同运行环境；前者不得因为模板示例使用了包装库，就引入白名单外依赖。
- 图表查询使用 Dataset、`client.sql.execute({ sqlCode, params })` 或受控 Backend Function，并完整处理加载、空态、失败和重试行为。

## 使用 Agent 侧边栏

自定义页面可通过页面上下文的 `useAgent()` 唤起应用内置的 Agent 侧边栏：打开、关闭、指定会话、预填输入框和订阅事件。侧边栏由平台常驻挂载，页面无需初始化，也无需判断就绪状态，不得自行创建实例。

适合承接的场景是“页面负责收集与确认，Agent 负责执行”：例如页面正在展示某条审批单、工单或客户记录时，把记录 id、关键字段摘要和期望结果预填给 Agent，由它在侧边栏中查询明细、生成文档或推进后续动作，用户可以继续追问和修正；页面只做筛选与勾选时，也可以把选中对象交给 Agent 批量处理。不要把一个完整的多步业务流程压缩成按钮回调，页面只负责提供上下文和触发时机。

```jsx
import { useAgent } from "@/context/app-context";

const App = () => {
  const agent = useAgent();

  return (
    <Button
      onClick={() =>
        agent.call("setSenderInput", {
          text: "请根据当前审批单（id: xxx）核对附件完整性，并给出需要补充的材料清单",
        })
      }
    >
      让 Agent 处理
    </Button>
  );
};
```

方法、`setSenderInput` 载荷字段、事件名与使用边界统一见 [`generation-standards.md`](../knowledge/custom-page/generation-standards.md) 的“使用 Agent 侧边栏”；只使用其中已登记的调用方式，不传未登记参数。需要用户确认后再执行时省略 `autoSubmit`，只预填并聚焦输入框；同一业务对象建议复用同一 `sessionId`，便于用户下次回到该上下文。

调用会改变用户可见的侧边栏并写入输入框，`autoSubmit` 会立即向 Agent 发送消息，只能在用户明确操作后触发；`/chat` 路由下侧边栏不可用。`agent.call` 返回的 Promise 需 `await` 并捕获异常。

## 页面开发参考

编写页面内容前，先阅读 [`generation-standards.md`](../knowledge/custom-page/generation-standards.md)。

- 选择、组合或新增 UI 组件时，按需阅读 [`components.md`](../knowledge/components.md)
- 调用页面上下文、国际化、路由或数据客户端时，按需阅读 `generation-standards.md` 中的“页面上下文内置能力”
- 使用 `client.flow()` 时，先完整阅读 [`custom-page-flow-sdk.md`](custom-page-flow-sdk.md) 的全部固定返回对象与嵌套字段说明
- 展示流程时间线时，再阅读 [`custom-page-flow-timeline-display.md`](custom-page-flow-timeline-display.md)，在页面内按节点、办理人状态、操作记录三层生成纵向视图
- 使用 Ant Design 组件时，先确认页面实际使用的 Ant Design 版本，并严格按照该版本的公开文档和类型定义编写组件 API；不得沿用其他版本写法，也不得凭经验猜测组件属性、组合结构或事件签名
- 未登记的组件、方法、参数和返回结构不得猜测，先补充确认后的规范再复用

## 页面文件与代码约束

默认文件结构：

```text
src/app/index.jsx
src/app/index.css
src/locales/index.js
src/components/*.jsx
```

代码遵循以下约束：

- 仅导入 [`generation-standards.md`](../knowledge/custom-page/generation-standards.md)“依赖白名单”中的包及其子路径
- 使用页面上下文时，从 `@/context/app-context` 导入 `useSdkClient`、`useI18n`、`useNavigate`、`useLocation`、`useAppTheme`、`useAgent`
- 数据读取或写入前，先确认数据集及 SDK 用法；接口或字段无法从现有事实确认时，不得猜测请求协议
- 所有用户可见文案通过 `$i18n.t("key")` 获取，并在 `src/locales/index.js` 提供有效翻译
- 路由跳转使用 `navigate`，读取地址信息使用 `location`；关联页面优先使用 `navigate("/pagecode", { onePage: true })`
- CSS 使用 Ant Design CSS 变量，不写死颜色或其他样式常量
- 不新增白名单外依赖，不使用 `window.location`

内置模板的本地文件、内容边界、mock 数据替换方式以及 `ONEPAGE`、`DASHBOARD` 交互设计统一见 [`page-templates.md`](../knowledge/custom-page/page-templates.md)。页面通过 `client` 访问真实业务数据的方式仍按 [`generation-standards.md`](../knowledge/custom-page/generation-standards.md) 执行。

## 页面内容自检

在首次提交或每次更新完整 `codeContent` 前，按以下顺序自检：

1. 先用 `page custom-detail --id <pageId>` 读取最新页面文件，避免覆盖其他尚未发布的修改
2. 确认提交内容包含全部需要保留的文件，入口、样式、词包和组件之间的导入路径一致
3. 对照 [`generation-standards.md`](../knowledge/custom-page/generation-standards.md) 检查依赖白名单、国际化、路由、样式和数据契约
4. 使用组件或内置方法时，分别对照 `components.md` 和 `generation-standards.md` 中的“页面上下文内置能力”，确认不存在未登记的属性、方法或返回结构假设；涉及 Agent 侧边栏时，对照本指南“Agent 侧边栏”中的方法、载荷字段与事件
5. 先完成“页面生成规范”中的静态自检，再执行 `page custom-update --dry-run`。CLI 会阻止缺少 React 源码或存在基础 JS/JSX/TS/TSX 语法错误的内容，但不推断变量引用、模块导出、数据契约或运行时行为
6. 更新后再次执行 `page custom-detail --id <pageId>`，确认最新保存的 `codeContent` 与提交内容一致
7. 需要让用户查看已发布页面时，先检查最新 `data.status`。状态为 `FORMAL` 时跳过发布；状态为 `DRAFT` 时执行 `page custom-publish --dry-run`、按[发布页面](#发布页面)核对授权和版本后发布，并确认 `data.after.status` 为 `FORMAL` 和 `data.runtimePageUrl` 已返回

当前 CLI 不提供已发布页面截图或自动浏览器预览。发布成功后，使用返回的 `data.runtimePageUrl` 打开已发布页面进行人工预览。

## 最小验证闭环

```text
新建：选择 --page-pattern <BLANK|ONEPAGE|DASHBOARD> 或 --page-dir <dir> → 使用相同来源参数执行 create --dry-run → create → custom-detail → [按需] custom-update --dry-run → custom-update → custom-detail → [待发布草稿（status 为 DRAFT）且已明确授权发布] custom-publish --dry-run → custom-publish

修改：custom-list（按需）→ custom-detail → custom-update --dry-run → custom-update → custom-detail → [待发布草稿（status 为 DRAFT）且已明确授权发布] custom-publish --dry-run → custom-publish
```

CLI 当前不提供本地预览或独立删除命令。

## 参考

- [`rabetbase-page-create.md`](../references/rabetbase-page-create.md)
- [`rabetbase-page-custom-list.md`](../references/rabetbase-page-custom-list.md)
- [`rabetbase-page-custom-detail.md`](../references/rabetbase-page-custom-detail.md)
- [`rabetbase-page-custom-update.md`](../references/rabetbase-page-custom-update.md)
- [`rabetbase-page-custom-publish.md`](../references/rabetbase-page-custom-publish.md)
- [`generation-standards.md`](../knowledge/custom-page/generation-standards.md)
- [`components.md`](../knowledge/components.md)
- [`rabetbase-codegen-sdk.md`](../references/rabetbase-codegen-sdk.md)
- [`custom-page-flow-sdk.md`](custom-page-flow-sdk.md)
