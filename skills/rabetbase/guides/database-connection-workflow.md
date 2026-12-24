# 数据库连接（db）工作流

调用数据库服务前先登录。需要应用的命令可通过项目配置、`--app` 或 `--appcode` 选择目标应用。详见 [SKILL.md](../SKILL.md)「前置条件」。

## 解决什么问题

| 场景 | 说明 |
|------|------|
| 接入已有 MySQL/PostgreSQL 等 | 在平台登记 **dblink**，供后续同步表结构、生成数据集 |
| 改连接串 / 账号 | 更新已有连接，避免在界面点来点去 |
| 验证网络与白名单 | **测连**确认研发环境能打到库 |
| 同步结构到 Lovrabet | **分析任务**把表结构同步到平台；可看进度、取消 |
| 分析跨库逻辑关联 | **cross-analyze-start/status/latest** 使用多个库已有的数据集与分析元数据推导跨库关系 |
| 看全部表与差异 | **tables** 查询全部表，**diff** 只查询差异表 |

**与 `dataset` 的区别**：`dataset detail` 里的 `dbId` 来自数据集绑定；**`db list` 的 `id` 是 dblink 主键**，二者数值上通常一致，但 **CLI 管连接用 `db *`，管模型用 `dataset *`**。

## 前置参数从哪拿

```text
appcode     → 项目配置 / --app <name> / --appcode <code>
dblink id   → rabetbase db list 返回 connections[].id（或工作台「数据库连接」列表上的 id）
trace/plan  → 见下一节（分析任务专用）
```

## traceId / planId（`db analyze-*` 用）

三者等价说法：**分析任务 id、plan id、trace id**（平台字段名多为 `latestAnalysisTraceId`）。

| 来源 | 命令 | 字段 |
|------|------|------|
| 列表快照 | `db list` | 每条连接 `latestAnalysisTraceId`、`latestAnalysisStatus` |
| 单条详情 | `db detail --id <n>` | 同上 |
| 刚启动的任务 | `db analyze-start --id <n>` | 响应 `data.planId` |

**`db analyze-status`**：必须传 **`--plan <id>`**，值来自上表之一。

**`db analyze-cancel`**：必须显式传入要取消的既有任务 **`--plan <id>`**。优先使用当前正在跟踪的原 `planId`；`latestAnalysisTraceId` 只是连接快照，不得覆盖已知目标。

## 任务上下文

查询单库分析、跨库分析或差异刷新状态，以及取消单库分析时，用 `--plan` 传入原任务返回的标识。分析任务用 `data.planId`，差异刷新用 `data.traceId`。

- 在原项目目录执行。仅沿用提交时显式传入的 `--app`、`--appcode` 和 `--env`，保留原值。使用项目默认配置时不补传这些参数。
- CLI 自动将选中应用的编码作为请求参数 `appCode` 发送，未选中应用时省略该参数。不要把解析出的编码改写成 `--appcode`。
- 若参数冲突、配置已变或无法确认原应用和环境，先核实目标，不切换应用试探。

## 推荐流程（Agent）

### 跨库关联分析

沿用当前平台节点、应用和连接 ID。

先按 [跨库分析 reference](../references/rabetbase-db-cross-analyze.md) 确认至少两个同应用连接及各库单库分析结果；用 `cross-analyze-start --ids <id1,id2> --dry-run` 审阅范围，提交一次后保存 `data.planId`，只用 `cross-analyze-status --plan <原标识>` 查询。标识丢失时，`cross-analyze-latest` 只读取得应用最新候选；候选不是原请求的幂等证明，响应不确定时不自动重新提交。

终态成功后检查实际参与库与跳过库，对实际参与库逐个执行 `dataset cross-relation-list --from-dblink-id <id>`；单库 `db diff` 和 `dataset relations` 不作为跨库关系分析的完成证据。下方的差异刷新、分批和取消流程用于单库 schema 分析。

### 差异读取策略（单库 schema 分析流程共用）

```text
用户明确要求不分析、不刷新或只看现有结果：
  → 直接读取，并说明结果可能不是最新事实

其他情况（默认）：
  → 无论 tableCount 多少或是否缺失，都走“刷新后读取”

直接读取：
  db diff --id <id> --all

刷新后读取：
  db diff-refresh-start --id <id>
    → 只提交一次，保存 data.traceId
  db diff-refresh-status --id <id> --plan <同一 traceId>
    → 运行中执行返回的 data.query.command，只查询同一 traceId
    → SUCCESS 后按原始意图执行 db diff --all（差异表）或 db tables（全部表）
    → FAILED / CANCELLED 停止，不自动重提
```

无论 `tableCount` 大小或是否缺失，默认发起一次异步刷新并跟踪到终态。刷新后用 `db diff` 查询差异表；需要查看无差异表或主动重新分析已有表时用 `db tables`。只有用户明确要求跳过时才直接读取现有结果。

差异刷新与 schema 分析是两个独立任务：`diff-refresh-*` 只刷新差异事实，`analyze-*` 才把选中表同步为数据集。两类 traceId 不得混用。

### A. 取消已有任务

```text
已知需要取消的原 <planId>：
  db analyze-cancel --id <id> --plan <原 planId>
    → 只取消该 planId 对应的既有任务，不调用 analyze-start
  db analyze-status --id <id> --plan <原 planId>
    → 继续查询同一 planId；取消请求已提交不等于已到达 CANCELLED
```

- 取消分支不得调用 `analyze-start`，不得为了获得 planId 新建全量或单表任务。
- 只取消该 `planId` 对应的既有任务，不得用连接级最新快照替换明确目标。
- `CANCELING` 不是终态；只有状态真实变为 `CANCELLED` 或其它既有终态后，才按后续业务意图决定是否启动新分析。

### B. 只读排查（已有连接）

```text
db list --format compress
  → 记下目标 connections[].id
db test --id <id>
db tables --id <id>
按“差异读取策略”执行 db diff        # 可选：看与上次分析的 schema 差异
```

### C. 新建连接并跑分析

```text
db create --dbname … --dbtype MYSQL --dburl host:port --username … --password … [--autostart]
  → 默认先测试未保存配置；失败不创建。只有用户明确要求才加 --skip-connection-test
  → 记下返回的 data.connection.id；可把 data.links.databasePage 返回给用户按需查看
db test --id <id>        # 可选
db analyze-start --id <id>
  → 记下 data.planId；把 data.links.erPage 返回给用户确认 ER 图
db analyze-status --id <id> --plan <planId>   # 轮询直到终态
  → data.isTerminal=true 后按“差异读取策略”复查，确认目标差异收敛
  → 检查并返回 data.links.erPage，引导用户确认 ER 图与数据集同步结果
```

### D. 既有连接增量分析

```text
db detail --id <id>
按“差异读取策略”默认刷新后执行 db diff --id <id> --all
  → 只取 data.toAnalyzeTables；用户要求跳过的表先从列表中剔除
db analyze-batch-plan --id <id> --tables <toAnalyzeTables> --format compress
  → 保存 data.batches；这是本地 batch plan，不是服务端任务 plan
  → 命令不创建或预留任务，输出不包含 `planId`
  → data.planningEstimate 与 batches[].estimatedDurationSeconds 按每表 60 秒估算，仅用于排期

按 data.batches[].index 顺序处理，每批严格串行：
  db analyze-start --id <id> --tables <当前 batch.tableNames>
    → 只有此时才创建服务端任务；每批只调用一次并独立保存返回的 data.planId
    → 如果没有明确返回 `data.planId`，立即停止；请求结果不确定时不得盲目重试
  db analyze-status --id <id> --plan <当前批次 planId>
    → 始终查询当前批次的同一 planId
    → 对照 data.requestedAnalysis 核验最初提交范围；它不代表实际执行范围
    → data.hasMultipleAttempts=true 只表示观察到多个执行尝试，不推断执行连续性或实际分析范围
    → PENDING / RUNNING / RETRYING / CANCELING：继续等待，不启动下一批
    → SUCCESS：进入下一批
    → PARTIAL_SUCCESS：记录失败事实后进入下一批
    → FAILED / CANCELLED：停止整个批次编排，不再启动后续批次
    → 未知状态：停止自动推进并报告，不猜测为终态

全部批次处理完毕：
按“差异读取策略”默认刷新后执行 db diff --id <id> --all
  → 重新读取完整事实；目标差异收敛后才算本轮分析完成
  → 仍未收敛则只对剩余非删除表进入下面的逐表恢复
```

全部批次终态后，如果新的 `data.toAnalyzeTables` 仍非空，按返回顺序逐表处理，每张表在本轮只恢复一次：

```text
对每个 <tableName>（每次只传一张表）：
  db analyze-start --id <id> --tables <tableName>
    → 保存本次返回的 data.planId
  db analyze-status --id <id> --plan <本次 planId>
    → 使用本次 planId 重复查询，直到 data.isTerminal=true
    → 到达终态后才处理下一张表

全部单表任务结束后：
  按“差异读取策略”默认刷新后执行 db diff --id <id> --all
    → 以最终 `db diff --all` 的 data.toAnalyzeTables 判断是否收敛
    → 已尝试的剩余表只恢复一次，不再次循环提交
```

规划估算的 `basis` 固定为 `heuristic`。排队、表复杂度、关系分析和自动重试可能延长实际耗时，因此估算不是服务端 SLA，也不得驱动超时、取消、重试、自动重启或状态判断；任务事实与实际耗时始终以同一 `planId` 的 `db analyze-status` 返回为准。

- 规划出的每个批次对应一个真实且独立的 `planId`；不存在聚合父 planId，也不得把多个 planId 合成为一个虚假标识。
- 状态查询超时、断网或临时 API 失败时，继续使用同一 `planId` 恢复查询，不重新执行 `analyze-start`。
- `data.attemptElapsedMs` 是当前或最近执行尝试耗时；累计墙钟时间看 `data.totalElapsedMs`。两者都只用于观察，不驱动自动超时或重启。
- `data.requestedAnalysis` 只还原最初请求范围；`data.hasMultipleAttempts` 只表示观察到多个执行尝试。两者都不能证明实际执行范围。
- 同一个 dblink 不并行启动多个单表任务。单表任务进入 `PARTIAL_SUCCESS`、`FAILED` 或 `CANCELLED` 后记录结果并继续下一张，避免一张异常表阻断其它表。
- 同一张表到达终态后，本轮编排不再无限提交；最终仍未收敛时返回表名、单表任务 `planId`、原始终态及可用排障信息。
- `data.accumulatedErrorTypeCounts` 只原样展示并注明可能不完整；字段缺失、为空或原因码大小写不一致均不得改变编排。
- Agent 可以语义理解 `data.status.errorMsg`，用于解释、建议和问题上报，但要标明它是低置信度辅助证据；不得仅凭文案判断终态、计算失败表数或重新提交任务。

- `PARTIAL_SUCCESS` 是任务终态，不等于目标差异已经收敛。
- `data.isRetrying=true` 只对应后端 `RETRYING`；运行中的 `failedTables` 不是最终失败结论。
- `DELETED_TABLE` 只进入 `data.deletedTables` 供人工确认，不传给 `analyze-start`，也不自动清理。
- 未知状态的 `data.isTerminal` 为 `false`，继续查询或人工排查，不猜测结果。

### E. 改连接再测

```text
db detail --id <id>
db update --id <id> --dburl … [--username …] [--password …]   # 只传要改的字段；默认保存前测试合并配置
db test --id <id>
```

### F. 删除连接（高危）

```text
db delete --id <id> --dry-run
  → 检查 datasetDependency、activeDatasetCount 与 datasets
db delete --id <id> --expected-dataset-count 0 --confirm --yes
  → 执行前重新查询；存在 DB_TABLE Dataset 时中止，无 force
```

## 与其它命令的配合

- **写 SQL 前要 `dbId`**：`dataset detail --code …` 里 `db.id`；或 `db list` 的 `id` 与数据集侧 `dbId` 对应。
- **看模型关系**：同库用 `dataset relations`，跨库用 `dataset cross-relation-list`；物理库连接和表清单用 `db list` / `db tables` 对照。
- **查看所有数据表**：使用 `db tables`，它自动聚合全部分页；`db diff` 只读取差异结果。
- **给用户确认页面**：DB 更新或单库 schema 分析完成后检查并返回 `data.links.erPage`；新建连接后返回 `data.links.databasePage`。跨库分析按实际参与库回读跨库关系。
- **不确定 flags**：`rabetbase schema`（无需登录）查契约。

## 输出格式

db 子命令默认 **`--format compress`**（省 token）。需要人工读时用 `--format json`。

## 参考

- 各子命令单页：`../references/rabetbase-db-*.md`
- [SKILL.md](../SKILL.md)
