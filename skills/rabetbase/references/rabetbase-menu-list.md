# menu list

查询当前 App 的线上菜单事实。

> **风险等级：read** — 只读查询，不修改平台菜单配置。

## 命令

```bash
# AI / 脚本优先
rabetbase menu list --format compress

# 人类阅读
rabetbase menu list --format json

# 按 path 片段过滤（替换占位符）
rabetbase menu list --format json --jq '.data.menus[] | select(.path | contains("<path-fragment>"))'

# 按 label 片段过滤（替换占位符）
rabetbase menu list --format json --jq '.data.menus[] | select(.label | contains("<label-fragment>"))'

# 仅查看配置了资源 URL 的菜单
rabetbase menu list --format json --jq '.data.menus[] | select(.resources | length > 0)'

# 查看最近更新人和更新时间
rabetbase menu list --format compress --jq '.data.menus[] | {id, label, path, updateUserId, updateUserName, updateTime}'

# 排查 extend.resources 原始形态
rabetbase menu list --verbose --format json
```

如需找出重复 path、根级重名等异常菜单并生成平台手动删除清单，先按 [`menu-anomaly-manual-cleanup`](../guides/menu-anomaly-manual-cleanup.md) 执行。清单中的 `<appBaseUrl>` 由当前 `rabetbase` 环境解析：production 为 `https://app.lovrabet.com/app/<appCode>`，daily 为 `https://app.daily.lovrabet.com/web-app/app/<appCode>`。

## 参数

| Flag | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `--appcode <code>` | string | 否 | 配置解析 | 显式指定 App Code，覆盖配置文件 |
| `--verbose` | boolean | 否 | `false` | 每个菜单项额外返回 `extend` 排障字段 |
| `--format <fmt>` | string | 否 | `compress` | 输出格式 |
| `--jq <expr>` | string | 否 | — | 对最终 JSON 信封执行 jq；仅配合 `json` / `compress` |

`menu list` 不提供 `--path` / `--label` / `--resources-only` 等领域筛选 flag。需要过滤时使用 `--jq`。

## 输出

`json` / `compress` 信封的 `data` 包含全量 `snapshotHash`：

```json
{
  "total": 1,
  "snapshotHash": "sha256:<hex>",
  "menus": [
    {
      "id": 21,
      "parentId": null,
      "depth": 0,
      "label": "Example Menu",
      "path": "/example-page",
      "url": "https://example.com/example-page?hideShell=true",
      "type": "procode",
      "visible": true,
      "sort": 0,
      "childrenIds": [],
      "childrenCount": 0,
      "pageId": null,
      "pageType": "",
      "resources": [
        "https://cdn.example.com/app.js"
      ],
      "updateUserId": "user-1",
      "updateUserName": "张三",
      "updateTime": "2026-08-02T12:00:00Z"
    }
  ]
}
```

默认菜单项只返回稳定字段：

- `id`
- `parentId`
- `depth`
- `label`
- `path`
- `url`
- `type`
- `visible`
- `sort`
- `resources`
- `childrenIds`
- `childrenCount`
- `pageId`
- `pageType`
- `updateUserId`
- `updateUserName`
- `updateTime`

`--verbose` 只额外返回 `extend`，不返回服务端原始 `raw`。

## 字段约定

- `menus[]` 顺序是 DFS 前序：父节点在前，子节点紧随其后，兄弟节点按 `sort` 升序。
- 字符串字段缺失时返回空字符串。
- 布尔 / 数值字段缺失时返回 `null`。
- 最近更新人和更新时间直接取线上菜单事实；字段缺失时返回 `null`，不回退为创建人或本地 Git 用户。
- folder 的 `path` 可能由平台生成；`menu list` 按线上事实原样返回。
- `url` 是可审计的菜单事实，按线上值原样返回，并参与快照哈希和写后核验。
- `extend.resources` 会被归一化为 `resources: string[]`。
- `extend.resources` 为 JSON 字符串、数组、异常字符串或缺失值时，命令都不会因为资源字段解析失败而失败。

## 适用场景

- 查询当前 App 已有哪些线上菜单。
- 确认菜单路径、层级和可见状态。
- 查看菜单最近更新人和更新时间，辅助确认菜单整理的协作对象。
- 查看菜单是否已配置 CDN 资源 URL。
- 审计重复 path、根级 label 重复、孤儿父节点等菜单异常，并生成平台人工处理清单。
- 修改菜单名称前确认 `id/label`；所有菜单类型统一使用 `menu rename`。
- 显示或隐藏菜单前确认 `id/path/visible`；批量写入统一使用 `menu visibility-update`。
- 修改 iframe/link 页面 URL 前确认 `id/url/parentId`；写入入口使用 `menu external-link-update`。
- 前端子应用优先用 `menu subapp-assets-status` 核查共享资源，升级使用 `menu subapp-assets-update`；平台页面或明确维护的菜单兜底资源使用 `menu asset-update`。
- 提供稳定的菜单事实入口，避免使用底层数据源查询菜单配置。

## 不负责

- 不做本地 `src/pages` 与线上菜单 diff；这类对比使用 `menu sync`。
- 核对数据集相关菜单时，用 `dataset detail` 的 relatedPages 定位未删除页面，再比对菜单绑定。
- 不修改外链 URL；使用 `menu external-link-update`，并带旧 URL 与父级断言。
- 不修改资源；共享子应用与独立菜单资源分别使用对应更新命令，并先执行 dry-run。
- 不修改菜单；显示隐藏使用 `menu visibility-update`，改名使用 `menu rename`，空 folder 删除使用计划化的 `menu delete`，分组生命周期使用 `group-create/group-update/regroup-start`，写操作都必须先 dry-run。

## 参考

- [menu sync](rabetbase-menu-sync.md)
- [menu external-link-create](rabetbase-menu-external-link-create.md)
- [menu external-link-update](rabetbase-menu-external-link-update.md)
- [menu rename](rabetbase-menu-rename.md)
- [menu visibility-update](rabetbase-menu-visibility-update.md)
- [menu asset-update](rabetbase-menu-asset-update.md)
- [menu delete](rabetbase-menu-delete.md)
- [menu group-create](rabetbase-menu-group-create.md)
- [menu group-update](rabetbase-menu-group-update.md)
- [menu regroup-start](rabetbase-menu-regroup-start.md)
- [task status](rabetbase-task-status.md)
- [SKILL.md](../SKILL.md)
