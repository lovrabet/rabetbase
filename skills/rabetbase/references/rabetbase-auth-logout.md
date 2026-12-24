# auth logout

`rabetbase auth logout` 清除项目顶层 AK 和匹配的待授权记录。全局清理需要显式指定 `--global`。仅在用户要求退出时执行，随后用 `rabetbase auth status` 核对其他生效来源。

退出后若仍有凭据生效，说明其来源。仅在用户明确要求清理该来源时，才执行对应操作。

- 环境变量由设置它的终端或 CI 管理，仅清除指定的 `RABETBASE_ACCESS_KEY` 或兼容变量 `LOVRABET_ACCESS_KEY`。
- 应用级 AK 仅移除指定应用在对应配置中的 `apps.<name>.accessKey`。
