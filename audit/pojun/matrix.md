# 验收矩阵

- 仓库：https://github.com/Silver-cybersec/Pojun （fork，上游 https://github.com/chu0119/Pojun ）
- 基准：`2230279b7e6eef1fdf2b008dda06664782e3b9c4`（开工时 HEAD 与此相同，未改切）
- 提交时间：2026-11-19 05:42:12 香港时间（Asia/Hong_Kong，UTC+8；git `%ci` 为 `2026-11-19 05:42:12 +0800`）
- 作者栏：xingchuan `<chu0119@users.noreply.github.com>`
- 查询时间：2026-12-15 00:06–00:16 香港时间
- 方法：只读静态。未安装依赖、未构建、未起服务、未拉镜像层、未对目标发请求。动态验证不在本单授权内。

| 需求 | 检查项 | 证据 | 结论 | 未覆盖 |
|---|---|---|---|---|
| 受理 1 仓库与基准 | 开工时 fork `main` 的 HEAD | 本地 `git rev-parse HEAD` = `2230279b7e6eef1fdf2b008dda06664782e3b9c4`；`git log -1` 时间与说明与派工一致 | 与派工基准相同，未自行切到上游 | 无 |
| 受理 1 上游关系 | fork 与 `chu0119/Pojun` `main` 的提交差，以 `merge-base` / `rev-list` 为准 | 开工时 `merge-base` 即本基准；上游 `08e40a3a0016a264928a246e50351aa4432f5c19`（2026-12-14 23:02:02 香港时间）领先 148、fork 领先 0。00:12 香港时间再次 `ls-remote`，上游 `main` 变为 `f94f06c0d71b0a67af54db66d865c01b655900fe`（2026-12-15 00:09:25 香港时间），领先变为 149 | 历史分叉误报不适用于这两条 `main`：共同祖先就是本基准。多出的上游提交一律未审计 | 未读这 149 个提交的补丁内容 |
| 受理 1 语言与许可 | `go.mod`、`LICENSE`、GitHub API | `go.mod` 模块 `github.com/chu0119/pojun`，`go 1.26.3`；根 `LICENSE` 为 GNU AGPL-3.0 正文；API `license.spdx_id=AGPL-3.0` | 与派工描述一致。`web/LICENSE` 另有一份 MIT 模板署名，见报告，不做法律意见 | 许可证深挖本单未启用 |
| 受理 2 只做预设代码审计 | 用户原话里的飞书页、并入专题页 | 本单交付 `audit/pojun/` 四件，供总调度并入；不建飞书页、不改产品 | 范围停在代码审计交付 | 飞书页与专题页并入不在本单 |
| 受理 2 突出二开差异 | 与 RuoJi6/ARTEX、v0.3.15 的树对比 | 见报告差异章；blob 哈希对比，不靠 README 代替 | 已做，并分开写【官方自述】与代码证据 | 214 个「253a 相对 e6ec 内容不同」的文件未逐份打开；本仓 tag `08c9b479` 相对 `e6ec569` 的 140 个文件差异未逐份打开 |
| 受理 3 一口径关切 | 来源、更新、设密、拦截、工具权限、hostd、容器挂载 | 报告第 3 节与发现 `PJ-H1`–`PJ-L3`；行号链到本基准 | 已逐条在本基准取证。旧 PR 文档只作线索 | 未动态验证这些路径在运行中的效果 |
| 受理 3 官方自述 vs 代码 | README / CHANGELOG / `docs/项目交接文档.md` 与 git 对象 | 作者统计、tag 剥开、blob 对比，见报告第 1、6 节 | 自述与可达 `main` 历史不完全一致，已分开写 | 未重写或「纠正」仓内文档 |
| 受理 4 交付位置 | 只新增 `audit/pojun/`，不改产品、不覆盖既有 `docs/audit/` 与 `audit/` | 本分支只加四个新文件；`main` 上无 `audit/`；PR #1/#2 的文档在别的分支，未检出修改 | 符合 | 无 |
| 基础 1 谱系 | Autumn-27/ARTEX、RuoJi6/ARTEX、failsafe-security/artex、BaaRai/ARTEX | API：Autumn-27/ARTEX 404。RuoJi6 `main` `c5561957`，tag `v0.3.15` 剥开为 `a91b27fe`。`e6ec569` 在 RuoJi6、BaaRai、failsafe 与本 fork 的对象库可按 SHA 取到，但与本 fork `main` 无共同祖先 | Autumn-27/ARTEX 不可访问、未绕行。代码关系用 blob 对比，不用「GitHub fork 按钮」 | 未克隆 BaaRai / failsafe 全树做路径级对比 |
| 基础 2 架构 | planner/worker/mainagent、PostgreSQL、拦截、hostd、流量 | `agent/tools_insert.go`、`server/server.go`、`intercept/intercept.go`、`hostd/server.go`、`traffic/traffic.go`、`db/task_scope_guard.go` | 单进程控制面 + 同用户执行；范围守卫只管资产写回 | 未画拓扑全表（本单未启用） |
| 基础 3 代码安全 | 监听、设密、token 日志、环境继承、拦截默认集、hostd、容器、更新 | 见 `findings.json` 各条路径与行号 | 高 2、中 6、低 3。均为静态确认，未动态验证 | 未证明可从公网完成登录或初始化 |
| 基础 4 功能与使用 | README 宣称对照实现 | README 第 70、148、273、532、546、638–649 行与代码计数 | 逐项标已实现/部分/未见实现，全部未实测 | 未跑通一条任务或报告导出 |
| 基础 5 编译与部署 | Dockerfile、compose、CI、README 硬件与端口 | 文件内版本号与端口；未执行构建 | 要求已摘录，标未实测，不得称为可部署 | 未编译、未 `docker compose config` 之外的渲染执行；本单只读了 YAML 原文 |
| 基础 6 / 供应链 a–h、7a、7b | 锁文件、replace、镜像、CI、OSV | `go.mod`、`go.sum`、`web/package-lock.json`、`mcp-servers/fofa/uv.lock`、工作流、2026-12-15 00:16 香港时间 OSV `querybatch` | 见 `supply-chain.md`。7a：已查询版本未返回 `MAL-`，不是已证明无恶意。7b：若干选中版本有公告，影响面未核实 | `skills/api-recon/scripts/package-lock.json`（86 个包条目）未查 OSV；运行时 `latest` 下载未取字节；镜像层未拉 |
| 差异：保留/改/增/删 | 递归路径 + blob 哈希 | `/tmp` 中只读克隆的 RuoJi6 树与本仓 `git ls-tree -r` | 相对 `e6ec569`：相同 263、内容不同 296、仅对照侧 41、仅 Pojun 433 | 未对 296 个内容不同文件逐份做语义 diff |
| 差异：原版高危在本基准的状态 | 监听与免令牌、环境继承、root 与挂载、get.docker.com / NodeSource | `e6ec569` 与 `253a8eea` 的对应行，对照本基准 | 免令牌与 get.docker.com 管道已改；其余仍在或只部分缓解。见报告第 6 节列表 | 未在运行中的系统上复核 |
| 本单未启用 | 拓扑全表、部署方案、性能、许可证深挖、私库留存、动态验证 | 派工文本 | 未做，未写成已做 | 整模块未启用 |
| 旧材料 | PR #1（`2230279b`）与 PR #2（`44a36480`） | 只读了分支上的文档标题与条目，作为要复核的线索 | 每条结论在本基准重新取证。不把 `44a36480` 的「已改回环」写入本基准结论 | 未把旧报告当证据 |
