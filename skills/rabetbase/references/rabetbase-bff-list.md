# bff list

列出当前 App 下的 Backend Function 脚本。

## 命令

```bash
rabetbase bff list --format json
rabetbase bff list --type COMMON --format json
rabetbase bff list --name getUserInfo --format json
```

## 参数

| Flag | 类型 | 必填 | 默认 | 说明 |
|------|------|------|------|------|
| `--app <name>` | string | 否 | — | 多应用模式下指定应用名称 |
| `--appcode <code>` | string | 否 | — | 直接指定 appcode |
| `--type <type>` | string | 否 | `ENDPOINT` | 脚本类型：`ENDPOINT` / `COMMON` |
| `--name <name>` | string | 否 | — | 按脚本名过滤 |
| `--verbose` | boolean | 否 | — | 返回完整脚本对象 |
| `--format <fmt>` | string | 否 | `pretty` | 输出格式 |

## 多应用过滤

多应用模式下：
- 不加 `--app` / `--appcode`：遍历所有已配置应用，依次列出各应用的 Backend Function
- 加 `--app <name>`：仅列出指定应用的 Backend Function
- 加 `--appcode <code>`：反查到对应 app profile，使用其 accessKey/env

```bash
# 仅列出 order 应用的 Backend Function
rabetbase bff list --app order

# 指定 appcode
rabetbase bff list --appcode app-xxxxxxxx
```

## 输出

CLI 自动聚合服务端全部分页。默认返回精简列表（id, functionName, description, scriptType）。`--verbose` 返回完整对象。

## Backend Function 脚本类型

| 类型 | 用途 | 说明 |
|------|------|------|
| ENDPOINT | 独立业务端点，前端通过 `client.bff.execute()` 调用 | 默认类型 |
| COMMON | 公共函数，供其他 Backend Function 脚本 import 复用 | 需 `--type COMMON` 查询 |
| HOOK | 挂在标准数据接口前后执行 | 通过数据集详情查看 |

## 提示

- 写 Backend Function 前先查公共函数列表（`--type COMMON`），看是否有可复用函数
- 复用 COMMON 前用 `bff detail --id <id>` 确认入参、返回值和副作用，不要按函数名猜契约
- 修改已有 Backend Function 前必须先用此命令找到脚本 ID

## 参考

- [SKILL.md](../SKILL.md)
- [bff-creation-workflow.md](../guides/bff-creation-workflow.md)
- [backend-function.md](../guides/backend-function.md)
