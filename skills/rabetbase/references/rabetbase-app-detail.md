# rabetbase app detail

需要核对单个应用的基本信息或发布状态时使用。风险等级为 `read`，需要当前用户的 AK 和所选应用的读取权限。查询不修改本地配置。

```sh
rabetbase app detail --format compress
rabetbase app detail --app <name> --format compress
rabetbase app detail --appcode <code> --format compress
```

默认使用当前应用。已知应用编码时可用 `--appcode`；多个配置对应同一编码时，用 `--app` 指定本地配置名。需要查找可访问的应用时用 [`app list --remote`](rabetbase-app-list.md)。

成功时核对 `data.appCode`。平台提供文本值时，结果还包含 `appName`（名称）、`appDesc`（描述）和 `appPublishStatus`（发布状态）。发布状态不能代替具体功能的运行验证。

应用不存在、返回编码不匹配或访问被拒绝时，报告实际错误，不用本地配置代替平台查询结果。
