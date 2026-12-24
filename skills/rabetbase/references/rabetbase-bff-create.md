# bff create

在本地脚手架创建一个新的 Backend Function 脚本文件。

## 命令

```bash
rabetbase bff create --type ENDPOINT --name getUserList --description "获取用户列表" --format json
rabetbase bff create --type COMMON --name normalizePayload --format json
rabetbase bff create --type HOOK --name beforeFilter --alias appUser --operation-type filter --function-node before --format json
```

## 参数

| Flag | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `--type <type>` | string | 是 | — | 脚本类型：`COMMON` / `ENDPOINT` / `HOOK` |
| `--name <name>` | string | 是 | — | 函数名（合法 JS 标识符） |
| `--description <desc>` | string | 否 | — | 脚本描述 |
| `--alias <alias>` | string | HOOK 时推荐 | — | 数据集 alias |
| `--datasetcode <code>` | string | HOOK 兜底 | — | 数据集编码 |
| `--operation-type <op>` | string | HOOK 必填 | — | 如 `getOne` / `filter` / `create` |
| `--function-node <node>` | string | HOOK 必填 | — | `before` / `after` |
| `--format <fmt>` | string | 否 | `pretty` | 输出格式 |

## 本地路径

| 类型 | 路径 |
|------|------|
| ENDPOINT | `.rabetbase/bff/<appCode>/ENDPOINT/<name>.js` |
| COMMON | `.rabetbase/bff/<appCode>/COMMON/<name>.js` |
| HOOK 草稿 | `.rabetbase/bff/<appCode>/HOOK/<alias-or-datasetCode>/<operationType>/<functionNode>/<name>.js` |

Backend Function 源码**仅**应在此目录树内创建与长期维护（与 `bff status` / `bff push` 扫描一致）；不要在本仓库其他路径手写 Backend Function 再尝试推送。

## 脚手架边界

`bff create` 只创建本地脚本模板，不会替你确认数据集字段、必填字段、枚举值或运行时 API 语义。编辑脚本前先按需阅读：

- [`backend-function.md`](../guides/backend-function.md)：`context.client`、模型键、返回值、事务、消息通知扩展、禁止事项
- [`data-api-guidelines.md`](../guides/data-api-guidelines.md)：字段、枚举、外键、性能规则

脚手架会生成中文 JSDoc 契约，包含真实接口/配置地址、根请求参数、返回值，以及依赖数据集、调用 BF、执行 SQL、副作用等维护项。提交前必须按实际代码补充每个 `params.<字段名>` 的类型与含义，更新依赖维护项；显式抛出异常时还要补充 `@throws`。无依赖或无副作用的项目可以保留“无”，不能把模板提示当作已确认的业务事实。

创建可由 CLI 调用的通知型 Backend Function 时使用 `ENDPOINT`，并先用 [`rabetbase notification config-list`](rabetbase-notification-config-list.md) 确认当前应用真实的通知 `configCode`。纯通知 ENDPOINT 不需要虚构数据集；脚本只通过 `context.client.extension.execute("notification", "send", ...)` 使用 `configCode`、`audiences`、`message`，不得写渠道地址或密钥。

## 组合与契约边界

- `ENDPOINT` 可以通过 `context.client.bff.execute` 调用 `COMMON`；**`COMMON` 不能调用其他 `COMMON`**，否则返回 `103 Common functions are not allowed to call other common functions`。共享逻辑放在 `COMMON`，由各 `ENDPOINT` 调用；确需复用时复制调度代码，不要让 COMMON 互相调用。
- `outputSchema` 声明 `additionalProperties: false` 时，新增返回字段（如 `aggregate.granularity`、`aggregate.points`）必须同步修改 JSDoc 契约并重新 push，否则运行态校验失败；只改实现不改契约等于没有交付。
- 参数校验放在 `ENDPOINT`；`COMMON` 只接收已声明的参数。`asOf`、当天边界等派生值在真正使用它的作用域内计算，不要假设外层函数的局部变量可见。
- SQL 的 `--params` 会校验入参集合：未使用的参数、缺失的必填参数都会报错。空字符串表示“全域”时，SQL 里要显式写 `(#{param} = '' OR ...)`，不要依赖调用方不传。
- METADATA 数据集没有物理表，不支持 SQL、aggregate 与索引；需要去重计数、窗口函数或索引时，走业务表 SQL，不要把 METADATA 当表查。
- 更新记录前，按[模型更新签名对照](../guides/bff-creation-workflow.md#backend-function-语义差异)中的 BFF 签名组参。

## 提示

- `HOOK` 非交互场景建议优先传 `--alias`
- 如果 alias 解析失败，再用 `--datasetcode`
- `HOOK` 可以挂载 `DB_TABLE` 或 `METADATA` 数据集；可用 operation 以后端返回为准
- `METADATA` 数据集不支持 SQL / aggregate 路径，脚本里应使用标准数据操作
- 涉及数据集读写时，先执行 `rabetbase dataset detail --code <code> --format compress` 获取当前字段事实
- 创建后先跑 `rabetbase bff status --format json` 确认本地状态

## 参考

- [SKILL.md](../SKILL.md)
- [bff-creation-workflow.md](../guides/bff-creation-workflow.md)
- [backend-function.md](../guides/backend-function.md)
- [data-api-guidelines.md](../guides/data-api-guidelines.md)
