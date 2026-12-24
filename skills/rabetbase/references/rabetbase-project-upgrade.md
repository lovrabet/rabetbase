# 采用最新项目模板

仅适用于前端子应用。在混合仓库中进入前端模块目录操作。Java 扩展服务按其工程 `AGENTS.md` 开发和打包，不执行 `project upgrade`。

存量前端工程按需对照最新模板升级。在另一个空目录中用 `rabetbase project create <reference-project>` 创建参考工程；不要在存量工程上覆盖初始化。

## 比对与验证

1. 读取本工程和参考工程的 `AGENTS.md`、`.rabetbase.json` 与 `package.json`。一起比对 Vite 配置、API 稳定入口和依赖，按当前任务合入必要变化；SDK 类型或方法变化以对应版本的公开契约为准。
2. 保留业务代码、所选应用、服务/CDN 地址和本地认证；不要整份覆盖工程，也不要复制参考工程的凭据或模型事实。
3. 在存量工程运行 `rabetbase api pull --format compress` 刷新所选应用的模型事实。若返回 `needsProjectUpgrade: true`，对照参考工程补齐稳定入口，再重新拉取；不要猜测 Dataset 代码。
4. 使用本工程的包管理器安装依赖，执行类型检查、构建和启动。浏览器中验证 SDK 请求的目标 Runtime、登录态，以及宿主加载子应用的行为。命令执行成功不等于业务验证通过。

## 现有命令的适用范围

- `rabetbase update` 更新 CLI，不升级业务工程源码。
- `rabetbase project upgrade --dry-run` 是可选辅助：预览 SDK 依赖和 API 源码升级计划。审阅后可执行 `rabetbase project upgrade`；`--yes` 跳过交互确认。标准旧脚手架先备份再替换，业务定制入口保留并生成候选文件；有 `manualMergeRequired` 时仍需比对合入。
- 只有旧 `.rabetbase-routing.json` 或内嵌 `routing` 阻断配置解析时，按提示先预览 `rabetbase config migrate --dry-run`，再执行 `rabetbase config migrate`。新工程只维护 `.rabetbase.json`。

`.lovrabet.json`、`.lovrabet/` 与 Lovrabet Skill 属于 Lovrabet 运行态 CLI。`project upgrade` 不会读取、迁移、改写或删除这些运行态资产。

参考：[项目创建](rabetbase-project-create.md) · [SDK 客户端指南](../guides/sdk-client-generation.md)。
