# page pull

拉取数据列表页（Data List Page，DOV2 `smart_page`）的 formal schema 到本地 **`.rabetbase/page/<appCode>/`**，用于核对平台页面结构与字段绑定。

## 命令

```bash
rabetbase page pull --id 1020286 --format json
rabetbase page pull --datasetcode 097b7361b76c42bcb12b923fa5a08861 --format json
rabetbase page pull --datasetcode 097b7361b76c42bcb12b923fa5a08861 --version-tag a1b2c3d4 --format json
rabetbase page pull --id 1020286 --force --format json
rabetbase page pull --datasetcode 097b7361b76c42bcb12b923fa5a08861 --dry-run --format json
```

## 参数

| Flag | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `--id <pageId>` | number | 与 `--datasetcode` / `--alias` 互斥二选一 | — | 单页拉取 |
| `--datasetcode <code>` | string | 与 `--id` 互斥；和 `--alias` 二选一 | — | 按数据集批量拉取 |
| `--alias <name>` | string | 与 `--id` 互斥；和 `--datasetcode` 二选一 | — | 数据集别名 |
| `--version-tag <tag>` | string | 否 | — | 批量模式下指定页面组 |
| `--force` | boolean | 否 | `false` | 覆盖本地修改 |
| `--dry-run` | boolean | 否 | `false` | 仅预览将被拉取/跳过的页面 |
| `--format <fmt>` | string | 否 | `compress` | 输出格式 |

## 本地文件

- 页面文件：`.rabetbase/page/<appCode>/<pageId>-<TYPE>.json`
- 基线锁文件：`.rabetbase/page.lock.json`

## 行为说明

- 单页模式：按 `pageId` 拉取单个页面并更新 lock
- 批量模式：按数据集筛选关联页面；若存在多个 `versionTag` 组且未指定 `--version-tag`，命令会 fail-fast
- 本地文件存在修改且未传 `--force` 时，会跳过或报冲突
- 通过已知页面 ID 核对 versionTag；存在多个候选组时先由用户确认，不按顺序或时间猜测

## 提示

- 快照仅用于核对已有标准页或迁移对照。需要原位修改时，在原页面编辑器保存，正式版本更新后按同一 `pageId` 回读核对。

## 参考

- [SKILL.md](../SKILL.md)
- [rabetbase-page-push.md](rabetbase-page-push.md)
