# 已有数据列表页维护

前置条件：已配置 CLI 用户 AccessKey，并确认目标应用的 `appcode`。

## 适用范围

为已有 Dataset 新建列表、详情、新增或编辑页面使用 `rabetbase-page-generation`。本指南用于维护已有数据列表页（`smart_page`）：

- 核对已有页面组和菜单
- 数据集字段变更后核对已有页面绑定
- 将数据列表页 schema 拉到本地核对页面事实

不适用于：

- 平台 WebCode 页面
- 本地主子应用开发（使用 `rabetbase project`）
- 只凭“数据集缺页”就批量生成所有页面的场景

评论、附件、历史记录等子资源，默认不优先作为独立主页面；若业务目标不是数据列表页（Data List Page），先停下来确认是否还应继续走 `page` 工作流。

## 核心原则

1. 数据列表页是数据查看与维护方案，不是所有数据集的默认答案，也不等同于最终业务工作台。
2. 平台是页面权威来源；核对标准页使用其 PageSchema；整页更新须先确认实际页面类型。
3. 生产环境先做 `--dry-run`，确认目标、页面组和风险后再执行真实写操作。

## 工作流

```text
确认维护目标 → 核对已有页面 → 拉取 schema 核对字段绑定 → 核对结果
```

### 1. 确认维护目标

按页面 ID 或所属数据集定位本次维护对象。

### 2. 校验数据集与关联页

执行以下命令拿事实，不要凭经验判断：

```bash
rabetbase dataset detail --code <datasetCode> --format json
rabetbase dataset relations --datasetcode <datasetCode> --format json
```

重点确认：

- 数据集是否存在
- 字段名、字段类型、关联关系是否符合预期
- `relatedPages` 中是否已有未删除数据列表页

### 3. 核对已有页面

从数据集详情的 relatedPages 中定位未删除的页面；需要核对入口时，从 `menu list` 查对应的菜单绑定。数据集字段变化且已有目标页面时，用 `page relation-audit` 核对关联绑定，按需在原页面编辑器修改。找不到目标页面时报告核查结果。

### 4. 拉取页面 schema 到本地

需要核对现有 formal schema 时，执行 [`page pull`](../references/rabetbase-page-pull.md)：

```bash
rabetbase page pull --id <pageId> --format json
rabetbase page pull --datasetcode <datasetCode> --format json
rabetbase page pull --datasetcode <datasetCode> --version-tag <versionTag> --format json
```

规则：

- `--id` 用于单页
- `--datasetcode` / `--alias` 用于按数据集批量
- 同一命令里 `--id` 与 `--datasetcode` / `--alias` 互斥
- 单页使用 `page pull --id <pageId>` 查看页面的 versionTag
- 批量模式下若同一数据集存在多组页面且 `versionTag` 不唯一，必须由用户确认后显式传 `--version-tag`

本地文件位置：

- 页面文件：`.rabetbase/page/<appCode>/<pageId>-<TYPE>.json`
- lock 文件：`.rabetbase/page.lock.json`

### 5. 选择写入目标

原位维护标准页请使用原页面编辑器。核对 `LrSmartJsx` 时区分 `render.source` 源码和由编辑器编译的 `render.value`。需要生成或整页更新 CustomJSX 时使用独立 Skill `rabetbase-page-generation`，保存后回读目标页面并按需要发布。新建替代页前核对菜单、旧链接及新建授权。

## 参考

- [SKILL.md](../SKILL.md)
- [rabetbase-page-generate-start.md](../references/rabetbase-page-generate-start.md)
- [rabetbase-page-pull.md](../references/rabetbase-page-pull.md)
- [rabetbase-page-push.md](../references/rabetbase-page-push.md)
