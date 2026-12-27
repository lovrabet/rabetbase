# rabetbase config init

首次使用或切换部署网关时，初始化或重置 Lovrabet 连接的 `baseDomain`。默认写入当前项目 `.rabetbase.json`；显式传 `--global` 时写入全局 `~/.rabetbase.json`。该命令只处理 `baseDomain`，不负责认证或项目应用绑定。

```bash
# 交互选择官方部署网关（app.lovrabet.com / app.lovrabet.ai / app.daily.lovrabet.ai）
rabetbase config init

# 直接指定官方或企业独立部署的网关纯主机名 baseDomain
rabetbase config init --base-domain app.lovrabet.ai
rabetbase config init --global --base-domain app.lovrabet.ai
rabetbase config init --base-domain lovrabet.customer.example.com
```

## 参数

| Flag | 说明 |
|------|------|
| `--base-domain <host>` | 部署网关纯主机名（不含 `http://`、`https://`、端口、路径或尾斜杠），如 `app.lovrabet.com`、`app.lovrabet.ai`、`lovrabet.example.com` |
| `--global` | 写入全局配置 `~/.rabetbase.json`；默认写入当前项目 `.rabetbase.json` |

## 交互与默认行为

- 交互执行且未传 `--base-domain` 时，弹出官方预设菜单：`app.lovrabet.com`（默认）、`app.lovrabet.ai`、`app.daily.lovrabet.ai`
- 非交互且未传 `--base-domain` 时默认选择 `app.lovrabet.com`
- 配置文件若包含不受支持的 `region` 字段，依赖连接配置的命令会在请求前停止并提示改用 `baseDomain`；执行对应作用域的 `rabetbase config init --base-domain <host>` 可自动清理并完成配置

## 写入行为

- 主配置默认写入当前项目 `.rabetbase.json`；`--global` 写入 `~/.rabetbase.json`。连接配置统一保存在同作用域的 `.rabetbase.json`。
- 执行时先清空该作用域原有的路由字段（`baseDomain`、`apiMap`、各显式服务 Domain 与 `cdn`），再写入本次选定的 `baseDomain`。
- 显式传入 `--base-domain` 时始终写入该值；未传且选定默认 `app.lovrabet.com` 时通常省略落盘，若项目需要隔离全局自定义路由，会显式写入 `"baseDomain": "app.lovrabet.com"`。
- 保留已有用户 AK、风险上限与应用绑定。若配置文件中已保存 `accessKey` 且本次变更会导致 7 个 API 服务 origin 变化，命令会拒绝写入，须先执行 `rabetbase auth logout` 或 `rabetbase config delete accessKey`。
- 不负责登录，也不绑定当前项目应用。

## 按服务细粒度覆盖

各服务按 `显式配置的 Domain > baseDomain + apiMap > baseDomain + 默认服务路径 > 默认值（app.lovrabet.com）` 展开全部 8 个服务地址。若需要在 `baseDomain` 基础上定制单个服务基址、`apiMap` 或 `cdn`，请先执行 `config init --base-domain <host>`，再通过 `rabetbase config set` 逐项设置：

```bash
rabetbase config init --base-domain lovrabet.customer.example.com
rabetbase config set --key userCenterDomain --value https://user-lovrabet.customer.example.com
rabetbase config set --key runtimeDomain --value https://gateway.example.com/custom/runtime
rabetbase config set --key apiMap --value '{"auth":"/gw/api/auth","bussinessGraph":"/gw/api/bussiness-graph"}'
```

- 完整字段说明与 `cdn` 配置格式见 [`.rabetbase.json` 配置参考](rabetbase-config.md)。
- 在目标项目运行 `rabetbase doctor` 或 `rabetbase config list`，核对内存中展开后的全部 8 个生效基址和挂载路径。

## 结果语义

- 返回 `data.baseDomain`（实际生效的 `baseDomain`，省略写入时为 `"app.lovrabet.com"`）
- 重复执行用于切换部署网关，保留用户 AK 和应用绑定

在终端设置 `RABETBASE_ACCESS_KEY` 或在本机配置 `accessKey` 后，执行：

```bash
rabetbase config init
rabetbase auth info
rabetbase workspace init --appcode <code>
```
