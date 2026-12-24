# 标准页面生成

使用随 CLI 分发的独立 Agent Skill `rabetbase-page-generation`。从已安装 CLI 包的实际目录安装并确认 Agent 可发现该 Skill。

```sh
npx skills add /path/to/rabetbase-cli/skills/rabetbase-page-generation -g -y
```

从目标 Dataset 和业务操作出发，按需创建列表、详情、新增或编辑页面。通过 `page create` 创建 CustomJSX 页面后，核对返回的页面 ID 与菜单。

旧标准页的 PageSchema 和 WebCode 的 CustomJSX 使用不同资源 ID。要求原位修改标准页时，在原页面编辑器维护；需要迁为新页面时先确认新建范围、菜单及旧链接，再创建新资源。
