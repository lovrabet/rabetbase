# Dataset design

使用随 CLI 分发、由使用方显式安装的 `rabetbase-dataset-generation` Skill，由调用方 Agent 生成结构化 DO 与关联清单。

从已安装 CLI 包的真实位置安装，并确认 Agent 能发现此 Skill：

```sh
npx skills add /path/to/rabetbase-cli/skills/rabetbase-dataset-generation -g -y
```

`cli-skill install` 与 `doctor` 只管理主 `rabetbase` Skill，此独立 Skill 需要显式安装或更新。

1. design-context：取得真实部署语言、版本及能力边界；引用已有实体前读取detail/relations。
2. design-validate --file raw.json --output normalized.json：服务端确定性校验，无模型调用、不创建业务产物。
3. design-start --file normalized.json --checkpoint operation.json：创建前保存恢复记录。
4. design-status --checkpoint operation.json：查询同一操作并核对创建集合。
5. 成功后使用dataset detail/relations/operations回读字段、枚举、主键和关系。

单表与批次使用同一设计清单（`kind=dataset-design`、`schemaVersion=1`、`doVersion=v2`），类型与字段以 `design-context` 为准。

提交结果未确认时，用 checkpoint 查询同一操作；无法用 checkpoint 恢复时，按 `rabetbase-dataset-generation` 的 `references/workflow.md`「按 ID 查询原任务」核实，确认前不得自动重提。

`PENDING` 和 `PROCESSING` 都是非终态，继续查询原操作。同步失败时用 `design-sync-status` 和 `design-sync-retry` 恢复已有 datasetCode。dry-run 不提交，也不写文件或 checkpoint。页面创建和业务行数据初始化需单独验收。
