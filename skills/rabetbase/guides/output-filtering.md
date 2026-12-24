# 研发查询与输出筛选

先在已授权的目标应用按编码、名称或类型筛选。只查单个操作时用 `dataset operations --code <datasetCode> --operation <name>`。只读结果仍大时用 `--jq` 取所需信息。它只减少 CLI 输出，不减少已有 HTTP 请求的数据量。

`--format compress --jq` 每个结果占一行紧凑 JSON。多条结果保持原顺序。需要缩进时用 `--format json --jq`。

## 只读示例

以下示例用于定位，按目标替换名称。同名时核对全部候选。首次理解数据集或跨表查询时，按[元数据取值规则](data-api-guidelines.md#元数据取值规则)一起读取字段和关联。解释字段、函数或页面用途前，回读相关说明、枚举、关联和约束。缺少证据先补查，不凭名称或空结果推断业务含义。

```bash
rabetbase schema --format compress --jq '[.data.services[] | select(.service=="dataset") | .commands[] | select(.command=="detail")]'
# 仅核对单个字段的定义，不用于判断关联或变更影响范围
rabetbase dataset detail --code <datasetCode> --format compress --jq '.data | {code, fields: [.fields[] | select(.name=="status")]}'
rabetbase bff list --type ENDPOINT --name loadOrders --format compress --jq '[.data[] | select(.functionName=="loadOrders") | {id, functionName, scriptType}]'
rabetbase page custom-list --format compress --jq '.data | {pages: [.pages[] | select(.label=="订单") | {pageId, label, path}], warnings}'
rabetbase db tables --id <id> --format compress --jq '.data | {dbLinkId, totalCount, summaryByType}'
```

## 完整性检查

- 审计、差异分析和批量操作要核对全部分页、稳定标识和失败项。概况计数不能代替完整的 `toAnalyzeTables`。
- 变更前核对相关约束、关系和版本。整页更新要读完整源文件，不用筛选结果覆盖原定义。写入结果未知时先回读。
- 验证真实业务行时按[数据访问边界](data-api-guidelines.md)使用 `lovrabet`。
