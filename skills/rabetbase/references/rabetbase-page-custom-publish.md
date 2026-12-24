# page custom-publish

发布自定义页面的当前保存内容。

```bash
rabetbase page custom-publish --id <pageId> --expected-version <reviewedVersion> --appcode <appCode> --remark "发布说明" --dry-run --format compress
```

## 参数

| 参数 | 必填 | 说明 |
|---|---|---|
| `--id <pageId>` | 是 | 自定义页面 ID |
| `--expected-version <n>` | 是 | 已验收草稿的版本，可取保存结果 `data.after.version`，预演与正式操作使用同一个值 |
| `--appcode <appCode>` | 否 | 已确认的目标应用，预演和正式发布均核对页面归属 |
| `--remark <text>` | 否 | 发布备注 |

CLI 在预演和正式操作时分别核对版本、已发布状态和草稿文件。版本已改变时保留本地文件，读取最新源码、合并差异并重新验收。直接替换参数中的版本号会丢失这层保护。写前比对与服务端写入之间仍有并发窗口。

## 执行步骤

1. 先使用 `page custom-detail` 检查 `status` 和页面版本
2. `status` 为 `FORMAL` 时跳过发布。若草稿版本更新、版本缺失或源码与预期不一致，停止写入并核实
3. 仅在 `status=DRAFT`、`draftVersion` 等于 `--expected-version` 且完整 `codeContent` 与验收时逐文件一致时预演，核对应用、页面 ID 和发布备注
4. 仅在发布已获明确授权、预演通过且上述条件未变化时，用相同参数移除 `--dry-run` 执行发布
5. 发布后回读同一应用、同一页面，核对文件和版本。若提示发布已受理但回读无法确认，先用原页面 ID 和应用执行 `custom-detail`，核对已发布内容后再决定下一步。确认 `data.after.status` 与详情均为 `FORMAL`、`data.after.formalVersion` 与详情正式版本均为 `reviewedVersion + 1`，且源码仍与验收时一致。`data.runtimePageUrl` 查看最近一次已发布内容，`data.pageUrl` 查看最新保存内容（包含尚未发布的修改），`data.editPageUrl` 用于打开页面编辑器。
