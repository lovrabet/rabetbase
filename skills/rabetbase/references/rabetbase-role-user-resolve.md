# rabetbase role user-resolve

把 Studio 用户的昵称/用户名解析为稳定 `userId`，用于 `user-add` / `user-remove` 前确认唯一人员。

## 命令

```bash
rabetbase role user-resolve --name 小张 --format compress
```

## 行为

- 优先按完整 ID 匹配，区分大小写并保留前导零。搜索会读取所有匹配页。输入用户 ID，或用户名、昵称唯一精确匹配（忽略大小写）时，从 `data.user` 读取 `userId`、`username`、`nickname` 和 `matchedBy`。
- 名称片段命中时，`data.candidates` 列出匹配账号的 ID、用户名和昵称。多个账号精确同名时，列表只包含这些同名账号。即使列表只有一个账号，也先确认其身份，再把选中的 ID 传给 `role user-add/user-remove --user <id>`。
- 搜索结果为空时，命令返回校验错误。请核对名称或用户 ID。

## 边界

- 未登录或当前账号无法查询 Studio 用户时会失败，应先恢复 rabetbase 登录状态。
- 命中仅确认用户身份。只做只读解析，不写任何角色成员；实际加入用 [`role user-add`](rabetbase-role-user-add.md)。

## 参考

- [role user-add / user-remove](rabetbase-role-user-add.md)
- [role list](rabetbase-role-list.md)
- [SKILL.md](../SKILL.md)
