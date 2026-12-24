# page custom-update

从本地目录读取完整页面文件更新 自定义页面，并创建新的保存版本。目录中未包含的文件会被删除。

```bash
rabetbase page custom-update --id <pageId> --expected-version <baseVersion> --page-dir <dir> --appcode <appCode> --dry-run --format compress
```

## 参数

| 参数 | 必填 | 说明 |
|---|---|---|
| `--id <pageId>` | 是 | 自定义页面 ID |
| `--expected-version <n>` | 是 | 开始编辑时从详情读取的 `data.draftVersion`，预演与正式操作使用同一个值 |
| `--page-dir <dir>` | 是 | 包含完整页面文件的本地目录，CLI 递归读取其中的常规文件 |
| `--appcode <code>` | 否 | 目标应用 code，省略时根据 `pageId` 查询 |

CLI 在预演和正式操作时分别读取当前草稿版本。版本已改变时保留本地文件，读取最新源码、合并差异并重新验收。直接替换参数中的版本号会丢失这层保护。写前比对与服务端写入之间仍有并发窗口。

## 执行步骤

1. 先使用 `page custom-detail` 读取 `data.codeContent` 中的完整页面文件，并写入专用本地目录。
2. 需要调整页面布局或交互时，以具体需求和最新页面文件为准。[`page-templates.md`](../knowledge/custom-page/page-templates.md) 中的 `BLANK`、`ONEPAGE` 和 `DASHBOARD` 仅作为可选参考；模板实现适合当前需求时，可将相关结构、样式和交互选择性合并到最新页面文件中，不要求使用模板。
3. 在该目录完成所有文件新增、修改或删除后，使用 `--page-dir` 与 `--dry-run` 确认完整页面文件。
4. 在保存已获授权、目录和目标均未改变时，用原参数去掉 `--dry-run` 执行更新。保存不包含发布。
5. 冲突或结果未知时保留本地目录，回读详情核对。确认保存内容后可清理本次临时目录。
6. 保存会回读新草稿版本和完整文件，核对成功才返回 `data.after.version`，其值应为 `baseVersion + 1` 且等于详情的 `draftVersion`。若服务端已接收保存但回读失败，先核对远端草稿，再决定是否重试。
7. 输出的 `pageUrl` 用于查看最新保存内容，包含尚未发布的修改；`editPageUrl` 用于打开页面编辑器，继续修改页面。

`page custom-update` 不接受 `--page-pattern`。内置模板在更新场景中仅作为实现参考，详细规则见 [`page-templates.md`](../knowledge/custom-page/page-templates.md)；更新始终以 `page custom-detail` 返回的最新完整页面内容为基线，避免覆盖已有功能和尚未发布的修改。
