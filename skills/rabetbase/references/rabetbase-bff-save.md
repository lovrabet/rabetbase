# 保存 Backend Function

遇到 `bff save` 的调用时，先确认目标是新建脚本还是更新已有脚本。

- 新建脚本使用 [bff create](rabetbase-bff-create.md) 生成本地文件，再编辑脚本。
- 更新已有脚本先用 `rabetbase bff status` 核对本地修改，按需用 `rabetbase bff pull` 拉取目标脚本。发生冲突时按[冲突处理](../guides/conflict-detection.md)核对两侧内容。
- 保存到远端前，用 `rabetbase bff push --type <type> --name <name> --dry-run` 核对目标。在写入授权范围内执行同一条命令并去掉 `--dry-run`，按 [bff push](rabetbase-bff-push.md) 核对上传结果。删除脚本使用 [bff delete](rabetbase-bff-delete.md)。

完整开发流程见 [Backend Function 创建与发布](../guides/bff-creation-workflow.md)。
