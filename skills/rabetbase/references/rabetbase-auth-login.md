# 用户认证

- 只读核验当前用户用 `rabetbase auth info`，传入与业务命令相同的应用参数。用户身份和应用权限分别核验。
- 通过 `rabetbase auth status` 查看本地 AK 来源。应用、项目、环境变量、全局配置依次解析，跳过空值。在 CI 中通过秘密管理机制注入 `RABETBASE_ACCESS_KEY`。
- 用户在终端执行 `rabetbase auth login`。已有有效 AK 时直接返回 `data.userId`。首次可选择浏览器或隐藏输入，默认写入项目。在项目外保存时明确使用 `--global`。主动换号使用 `--force`。无凭据时 `--non-interactive` 非零退出。
- 登录返回 `saved=true` 且 `authenticated=false` 时，其他凭据仍优先。停止依赖新身份的操作，保留原配置，沿用业务命令的应用参数执行 `rabetbase auth info` 核对实际用户。
- `rabetbase auth device` 可独立发起浏览器授权。使用 `--url-only` 后需在相同作用域执行 `rabetbase auth status --check`，无现有 AK 时完成授权并保存凭据需要写权限。已配置时 `Status: valid` 仅表示找到了凭据。
- 复用已保存的 AK 时，`auth login` 和 `auth info` 会核对凭据来源的认证 API 基址（含挂载路径）。保存新 AK 时还会核对用户中心地址。目标不一致时停止操作，保留配置，沿用原应用参数用 `rabetbase doctor` 核对部署和凭据来源。不要自动更换凭据、修改地址或重试。
- 不向用户索取 AK，不把凭据或设备授权链接写入日志、对话或前端。仅有旧 Cookie 的项目需要配置 AK。通过 `rabetbase config init` 配置地区与服务地址。
