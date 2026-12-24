# 整页写入

使用随 CLI 分发的独立 Agent Skill `rabetbase-page-generation`。从已安装 CLI 包的实际目录安装并确认 Agent 可发现该 Skill。

```sh
npx skills add /path/to/rabetbase-cli/skills/rabetbase-page-generation -g -y
```

已有 CustomJSX 页面先用 `page custom-detail` 回读完整文件，再用 `page custom-update --id <id> --expected-version <baseVersion> --page-dir <dir>` 预演和提交，按发布需求执行 `page custom-publish` 并回读。

旧标准页的 PageSchema 和 WebCode 的 CustomJSX 使用不同资源 ID。要求原位修改标准页时，在原页面编辑器维护；需要迁为新页面时先确认新建范围、菜单及旧链接，再创建新资源。
