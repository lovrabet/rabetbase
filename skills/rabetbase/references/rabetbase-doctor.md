# doctor

诊断 CLI 与 Built-in Skill 一致性、当前生效的配置、API 域名和认证状态。

遇到配置错误、`auth_required`、`api_error` 等问题时，先运行此命令定位根因。

## 命令

```bash
rabetbase doctor
# 等价（Diagnostics 为单命令 service，默认子命令为 check）：
rabetbase doctor check
```

无需额外参数，直接执行。

## 输出内容

| 段落 | 说明 |
|------|------|
| CLI Version | 当前 CLI 版本（含 build number） |
| Built-in Skill | 目标路径、包版本、Skill 版本、内容状态；不一致时给出 `rabetbase cli-skill install` 修复命令 |
| Config Files | 全局和项目级配置文件路径 |
| Config JSON | 分别检测全局/项目配置文件是否为**合法 JSON**；非法时标红并给出解析错误（常见于尾随逗号、注释等，会导致该侧配置在合并时被忽略） |
| Routing Configuration | 仅当配置中存在非法 `baseDomain`、`apiMap`、服务地址或残留 `region` 键时出现，标明原因与修复建议 |
| Merged Config | 合并后的所有配置项（appCode / baseDomain / accessKey 配置状态 / riskLevel 等） |
| Apps | 多应用模式下的应用列表及各自显式配置的 `baseDomain` 与 AK 来源 |
| Connection Endpoints | 生效的 `baseDomain` 与全部 8 个展开后的服务基址（`userCenterDomain`、`userDomain`、`studioDomain`、`runtimeDomain`、`harnessDomain`、`skillDomain`、`kbServiceDomain`、`businessGraphDomain`） |
| Auth | 用户 AccessKey 配置及身份验证状态 |

## 典型场景

```bash
# 核对当前生效的服务地址
rabetbase doctor
# 检查 Connection Endpoints 中的服务基址和挂载路径是否符合预期

# 认证失效时，查看 Auth 状态
rabetbase doctor
# 核对当前服务地址与用户 AccessKey，再执行 rabetbase auth info

# 多应用配置混乱时，查看 Merged Config
rabetbase doctor
# 确认 --app 指定的配置是否正确生效

# 项目里「明明配了 apps 但行为像没配」— 先看 Config JSON 是否 Invalid
rabetbase doctor
# 若 Project JSON 为 ✗，修正 .rabetbase.json 语法后再试

# Skill 缺失、版本不一致或内容被修改时
rabetbase doctor
rabetbase cli-skill install
```
