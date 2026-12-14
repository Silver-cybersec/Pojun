# Pojun 只读静态审计（ARTEX 二开对照）

- 被审仓库：https://github.com/Silver-cybersec/Pojun （fork，parent 为 https://github.com/chu0119/Pojun ）
- 基准 SHA：`2230279b7e6eef1fdf2b008dda06664782e3b9c4`
- 提交时间：2026-11-19 05:42:12 香港时间（Asia/Hong_Kong，UTC+8）
- 作者栏：xingchuan `<chu0119@users.noreply.github.com>`
- 说明：`security(v0.4.89): B1 会话吊销+二次确认 / B9 hostd 拒绝降级 / B8 mihomo URL 强校验 / F5/F6 llm 池记账 / #21.2 脚本正文可见性`
- 查询时间：2026-12-15 00:06–00:16 香港时间
- 链接前缀：`https://github.com/Silver-cybersec/Pojun/blob/2230279b7e6eef1fdf2b008dda06664782e3b9c4/`

方法是只读静态：读源码、锁文件、git 对象和公开元数据，并对 OSV 做只读批量查询。未安装依赖、未构建、未起容器、未拉镜像层、未对任何目标发请求。**未做动态验证，不得称为已验证可部署。** 未执行 pstack 或同类对抗性运行复核。

上游 `main` 在开工时为 `08e40a3a0016a264928a246e50351aa4432f5c19`（2026-12-14 23:02:02 香港时间），比本基准新 148 个提交。00:12 香港时间再次查询，上游 `main` 变为 `f94f06c0d71b0a67af54db66d865c01b655900fe`（2026-12-15 00:09:25 香港时间，说明为 selfupdate 镜像域名），领先变为 **149**。fork 的 `main` 仍是本基准，领先 0。`merge-base` 就是本基准，不是 GitHub compare 在历史分叉上的误报。这 149 个提交一律**未审计**。`git diff --dirstat` 显示改动集中在 `server/`（约 17.6%）、`agent/`（约 12%）、`db/`（约 10.2%）、`docs/`、多语言 `screenshots/`，并出现本基准没有的 `c2/`、`egress-guard/`、`honeyguard/`、`telemetry/`、`opsec/`、`payload/`、`i18n/`、`eval/` 等目录。不把其中的修复或回退写进下面的结论。

## 总结论

Pojun 在这个提交上是一套仍指向 chu0119/Pojun 发版的 AGPL-3.0 自主渗透平台：控制面、调度和命令执行在同一个操作系统用户里，容器镜像没有 `USER`。相对 v0.3.15，首次设密改成必须持有 setup token，但 token 会进启动日志，而且默认监听所有网卡。自定义工具和 `job_start` 继承进程环境，并且不在默认拦截名单里。hostd 不接受自由命令，但套接字没有应用层身份校验。与 RuoJi6/ARTEX 的 `e6ec569` 有 263 个路径的 blob 完全相同，README「已无代码级关联」与这个事实并列时不能当成依赖和代码都已切断。

发现：**高 2、中 6、低 3**。条目在 `findings.json`。供应链在 `supply-chain.md`。

| 编号 | 级别 | 一句话 |
|---|---|---|
| PJ-H1 | 高 | `job_start` 与自定义工具继承进程环境，且默认不进拦截；注释写已纳入 `local_exec` 摘除名单，源码名单里没有 |
| PJ-H2 | 高 | hostd 套接字无应用层鉴权；宿主机单元把属组设成运行用户，容器入口以 root 启动且不传属组 |
| PJ-M1 | 中 | 默认 `-addr :8787`，compose 发布 `8787:8787`；回连监听绑所有网卡 |
| PJ-M2 | 中 | setup token 明文写入启动日志，初始化接口在鉴权豁免前缀下 |
| PJ-M3 | 中 | 默认只有 11 个工具名进拦截；研判与人工审批超时可以放行；兜底裁判默认关 |
| PJ-M4 | 中 | 资产分类查询失败时写回放行；这道闸门不管 shell |
| PJ-M5 | 中 | 安装与镜像跟随 `latest`、管道执行远程脚本；发布校验和与构建同流程，未见签名 |
| PJ-M6 | 中 | 镜像无 `USER`，compose 绑定 `./data` 与 `./skills`；已读 compose 无 docker.sock、无 privileged |
| PJ-L1 | 低 | 吊销缓存读失败时沿用旧值并拨快刷新时间 |
| PJ-L2 | 低 | 少数 SSE 路径接受查询串 token |
| PJ-L3 | 低 | 记录代理的 `Open` 没有口令参数 |

产品自身的扫描、回连和漏洞验证是功能，不单列成漏洞。上表只记对部署者或宿主机的控制缺口。

## 1. 概览与源

结论：被审树就是派工写的那个提交；它是 chu0119/Pojun 的 fork，不是 RuoJi6/ARTEX 的 GitHub fork，和 Autumn-27 定版提交也没有共同祖先。

- 开工核对：本地 HEAD、`origin/main` 都是 `2230279b`。父提交 `b42b8540771733ff00acc696177efed04ddb3696`。
- 规模：跟踪文件 992 个；`.go` 582 个，合计约 15.1 万行（`wc`）；另有 tsx/ts/md。语言以 Go 为主，前端在 `web/`。存储说明写 PostgreSQL。
- 本 fork：API 创建时间 2026-11-19 09:15:58 香港时间（`2026-11-19T01:15:58Z`），`fork=true`，parent `chu0119/Pojun`。查询时星标 0、fork 数 0。仓库 `pushed_at` 为 2026-11-26 11:31:49 香港时间，对应其他分支（含既有审计 PR），不是 `main` 又前进了。
- 上游 chu0119/Pojun：API `fork=false`，创建于 2026-10-10 02:15:13 香港时间。查询时星标 852、fork 数 480。许可字段 AGPL-3.0。
- 根 `LICENSE` 是 GNU AGPL-3.0 正文。`web/LICENSE` 是 MIT，版权行写 2024 年 Mohammed Arham Khan。这是文件内容，不是法律意见。许可证深挖本单未启用。
- `main` 可达历史 843 个提交。作者计数：xingchuan 822、FldBudin 18、Conly-Zy 2、guaidao2 1。没有名为 Autumn-27 的作者。最早提交 `f15953e`（2026-07-26 16:27:45 香港时间，原始时区 `-0400` 的 04:27:45）说明为「chore: ARTEX 初始化」，作者也是 xingchuan。

### 谱系

- Autumn-27/ARTEX：本次 `gh api repos/Autumn-27/ARTEX` 返回 404。**不可访问、未绕行。**
- RuoJi6/ARTEX：`fork=false`。查询时 `main` 为 `c556195791832f207986059bbac46abf7737696e`（2026-12-09 14:18:36 香港时间）。星标 3907、fork 数 2272。描述写其维护者是原仓库开发者并继续开源版本。与本基准无共同提交（本基准与 `f15953e` 在该仓 commits API 为 422）。
- 派工所称「已审基准」`253a8eeac3b278cd4ff383674a31a0edcc34e143` 在 RuoJi6 上存在，提交说明是 `chore(release): prepare v0.3.31 release notes`，作者栏 ji ruo，时间 2026-11-23 18:44:27 香港时间（`2026-11-23T10:44:27Z`）。它是 RuoJi6 上较晚的一笔提交，不是 Autumn-27 的定版提交。
- 派工基线 `e6ec56999175509551a1e43a3ee3b053d0941bd9`：说明 `docs(changelog): 定版 0.3.15`，作者栏 Autumn-27，时间 2026-10-07 20:54:02 香港时间。RuoJi6、BaaRai/ARTEX、failsafe-security/artex 以及本 fork 都能按 SHA 取到这个对象。GitHub compare 对本 fork `main` 返回 **No common ancestor**。本地 `merge-base --is-ancestor` 为否，`git branch --contains` 为空。它在对象库里，不在可达 `main` 的父链上。
- RuoJi6 的 tag `v0.3.15` 是附注标签，剥开后是 `a91b27feb7168c1486f827559bc48a589a920012`（2026-10-09 09:03:33 香港时间，ji ruo，`fix(release): retain upstream version 0.3.15`）。与 `e6ec569` 的 blob 对比：相同 591、内容不同 9、仅 tag 侧新增 `selfupdate/github_test.go`。路径差 10，与派工「相差 10 个文件」一致。这 10 个路径是 `.dockerignore`、`.env.example`、`.github/workflows/release.yml`、`CHANGELOG.md`、`Dockerfile`、`README.md`、`docker-compose.yml`、`install.sh`、`selfupdate/github.go` 与新增测试。`server/auth.go` 与 `server/customtool.go` 不在这 10 个里面。
- **本仓自己的** tag `v0.3.15` 不是上面两个。`git ls-remote` 剥开为 `08c9b479c8f0f6535638f027b90c68f4b4b68788`（2026-10-10 02:33:55 香港时间，xingchuan，README 与镜像源说明）。它是本基准的祖先；`f15953e` 又是它的祖先。自该 tag 到本基准有 381 个提交。与 `e6ec569` 的短统计是 140 个文件、+295/−246 行，树哈希不同。`docs/项目交接文档.md` 写 tag 指向 `2e59e96`，本次 ls-remote 对不上。交接文档是【官方自述】，当前 tag 以 ls-remote 为准。
- BaaRai/ARTEX、failsafe-security/artex：API 均为 `fork=false`。两者都能读到 `e6ec569`。failsafe 能读到 `a91b27fe`，BaaRai 不能。两者都不能读到本基准或 `f15953e`。`253a8eea` 在这两仓的 commits API 为 422。未做路径级全树对比，标未覆盖。
- 代码级关系用 blob，不用 fork 按钮：本基准相对 `e6ec569`（600 个路径）相同 263、内容不同 296、仅对照侧 41、仅本基准 433（本基准 992 个路径）。相对 `253a8eea`（811 个路径）相同 209、内容不同 350、仅对照侧 252、仅本基准 433。

【官方自述】README 来源声明写：接手已删除的 Autumn-27/ARTEX v0.3.15，保留双图、planner/worker、MITM、审批门，重建文档、CI、norma fork、Docker 源，并称「与原项目已无代码级关联」。交接文档还写保留了原作者完整 git 历史。代码证据是：可达 `main` 上没有 Autumn-27 这个作者名；与定版提交无共同祖先；同时仍有 263 个路径与 `e6ec569` 字节相同；`go.mod` 仍 `require github.com/Autumn-27/norma`，再用 replace 指到 `github.com/chu0119/Norma v0.4.4`。

## 2. 架构

结论：一个 Go 进程同时是控制台、调度器和命令执行者；PostgreSQL 保存任务与凭据；Docker 默认再把该进程放进没有 `USER` 的镜像，并挂上数据目录和技能目录。

- `cmd/pojun`：HTTP 与记录代理。默认地址见 PJ-M1。`GET /api/health` 只返回 `ok`/`status`（`server/server.go` 第 1089–1090 行）。版本在需登录的 `/api/version`。`/api/auth/*` 与 `/api/health` 不走 JWT（`server/auth.go` 第 314 行）。
- 登录用户名固定为 `POJUN` 或旧名 `ARTEX`（`server/auth.go` 第 528 行）。口令至少 8 个字符，bcrypt 保存。JWT 为 HS256，主体 `POJUN`，7 天（第 26、238–248 行）。密钥在 `jwt.key`，注释写要从可浏览的数据目录迁出。
- `agent/`：`WorkerTools` 含 `http_request`、`session_login`、`job_start`、`listener_*`、`poc_scaffold` 等（`agent/tools_insert.go` 第 709–767 行）。Bash/Read/Write 来自 replace 后的 norma，本单未读该模块。
- 拦截：`intercept/` 规则 + 可选模型裁判 + ask。默认工具集见第 3 节。`guard` 在工具调用前执行。
- 双图：资产与探索数据在 PostgreSQL。写回前按 own/source/foreign 分类（`db/task_scope_guard.go`）。失败策略见 PJ-M4。
- `goal_met`：仍有未达成目标时直接返回错误（`agent/tools.go` 第 1810 行）。该中文错误在 `e6ec569` 的 `agent/tools.go` 中检索不到。
- 流量：`traffic.Open(dir, addr)`。证据正文按长度与 SHA-256 校验（`evidence/store.go` 第 54–56、79–83 行）。
- 回连：`listener` 在所有网卡上 `Listen`。
- hostd：Unix 套接字上的安装助手，见 PJ-H2。
- 更新：`selfupdate.Repo` 为 `chu0119/pojun`，主机白名单加 SHA256SUMS。
- 模型调用的工具输出会回到模型上下文。这是产品数据流，不是另一条隐藏外联。仓内 Go 代码未发现默认开启的 OTLP 导出（检索 `otlp`/`OTEL_` 无匹配）。`vulnintel` 会访问 NVD、CISA KEV 与 GitHub Advisory，这是情报同步，不是遥测开关。

信任边界：操作者口令 → JWT → 全部登录后 API。模型工具调用 → 同一进程用户执行。容器里该用户是 root。资产写回有范围分类；命令执行不经过这道分类。

## 3. 代码安全

结论：对部署者的主要缺口是「模型能启动的进程继承了含密钥的环境，而且绕过默认拦截」，加上「hostd 只靠套接字文件权限」。默认监听和 token 进日志使设密窗口不只在本机。

故意设计的渗透能力（不单列发现）：宿主工具目录里的扫描与利用类工具、回连监听、HTTP 请求与会话、nuclei。这些是平台功能。风险开始于它们与宿主机密钥、root 权限、默认网卡和高权限套接字连在一起。

分级表见文首。每条的路径、行号和链接在 `findings.json`。同一根因已合并：环境继承与拦截缺口合成 PJ-H1；浮动标签与管道脚本合成 PJ-M5。

已核对、不另开条目的控制：

- 源码中未发现写死的管理员口令、云厂商长期密钥或私钥。测试夹具里的 `AKIA…` 字符串在 `agent/js_audit_ua_test.go`，是假样本。
- 健康检查响应不带产品名和版本。登录有每 IP 与全局失败计数（`server/auth.go` 第 154–161、223 行）。`e6ec569` 与 `253a8eea` 的 `server/auth.go` 没有 `loginGuard`。
- mihomo 自定义 URL 安装缺少 sha256 会拒绝（`mihomo/install_sources.go` 第 173 行）。Release 安装在校验文件缺失时仍安装，并入 PJ-M5。
- hostd 拒绝降到更低版本（`hostd/server.go` 第 741–746 行）。这不代替调用方鉴权。
- `run_script` 只生成命令字符串，真正执行仍要再走 Bash（`agent/tools_script.go` 第 119–171 行）。

## 4. 功能与使用

结论：README 里的主架构在代码中有对应实现；若干计数和「已无代码级关联」与仓库内容不一致。全部未实测。

| 宣称 | 判定 | 依据 |
|---|---|---|
| 从目标到漏洞报告的自主循环、planner/worker | 已实现（代码在，未实测） | `agent/`、`server` 引擎；未运行 |
| 双图与范围分类 | 已实现（代码在，未实测） | `db/task_scope_guard.go`、`agent/tools.go` 闸门 |
| 目标未全部达成不能 `goal_met` | 已实现（代码在，未实测） | `agent/tools.go` 第 1810 行 |
| MITM 流量与证据哈希 | 已实现（代码在，未实测） | `traffic/`、`evidence/store.go` |
| 三层拦截 | 部分 | 规则、裁判、ask 都在；默认集合与超时放行见 PJ-M3。README 第 273 行写 10 条 deny、12 条 judge、1 条 ask；源码是 10 / 13 / 1 |
| 22 个内置技能 | 部分 | `skills/` 下 23 个含 `SKILL.md` 的顶层目录 |
| 66 件宿主工具 | 部分 | `hosttools/hosttools.go` 有 90 个 `Name`。Dockerfile 注释写 catalog 90 项。README 第 70、156、546 行写 66 |
| 宿主一键安装 | 已实现（代码在，未实测） | hostd + `install.sh` 单元 |
| 一键更新 | 已实现（代码在，未实测） | `selfupdate/`，源为 chu0119/pojun |
| 12 任务、295 个确认漏洞、缓存命中率、百度 Agent+ 冠军 | 未见独立证据 | 只出现在 README。冠军的主语在来源声明里是 Autumn-27/ARTEX。无赛方榜、无日志。标【官方自述】，未核实 |
| v0.3.16 以来 700+ 提交、约 5 万行 | 未核实 | 可达历史共 843 个提交；自本仓 tag `08c9b479` 到本基准 381 个。`f15953e..HEAD` 的 `--shortstat` 是 928 个文件、+211358/−12256，口径与「5 万行」不同，未按 v0.3.16 重算 |
| Windows 原生 exe | 未见实现 | README 第 367 行写不支持。发布工作流矩阵含 linux 与 darwin，不含 windows |
| 健康检查回报版本 | 未见实现 | `cmd/pojun/main.go` 第 62–63 行注释如此；`health` 处理函数不返回版本 |

入口：`cmd/pojun` 的 `-addr`、`-data`、`-proxy`；`install.sh` 的 `--mode=binary|docker`；compose 见第 5 节。典型流程（只读归纳，未跑）：安装 → 读日志或 token 文件完成 `/api/auth/init` → 配置 LLM → 建任务 → planner/worker 调工具 → 报告。未实测。

## 5. 编译与部署要求

结论：文档和 CI 写明了 Go、Node、PostgreSQL 与端口。本环境没有编译、没有安装、没有起服务，**不能写成已验证可部署**。

- 构建：`Dockerfile` 注释要求先做出 `dist/<arch>/pojun` 再 `docker build`。CI 用 `go.mod` 的 Go 版本做 `go build` / `go test`，Node 写的是 22，前端 `npm ci` 与 `npm run build:static`。未在本环境执行。
- 版本依据（文件，不是本机 `go version` 的输出）：`go.mod` 为 `go 1.26.3`；CI `node-version: "22"`；compose 与 CI 为 PostgreSQL 16；镜像基础是 `python:3.11-slim-bookworm`；FOFA MCP 要求 Python ≥ 3.10。
- 硬件：README 第 369 行写最低 2 核 4G / 20G 磁盘，推荐 4 核 8G / 60G。这是【官方自述】，未实测。
- 外网：构建要拉模块、npm、apt、NodeSource、nuclei 与若干 GitHub Release。运行期要 LLM 端点（操作者配置），情报同步要 NVD / CISA / GitHub，更新要 GitHub Release。无网时哪些功能仍可用，未实测。
- 端口：8787 控制面，8788 记录代理，Postgres 在 compose 中不发布到宿主机，回连另计。见 PJ-M1。
- 文档与代码不符：工具 66/90、技能 22/23、研判规则 12/13、健康检查注释、来源声明中的「无代码级关联」和「原作者历史仍在可达 main 上」。见第 1、4 节。

## 6. 与 ARTEX 原版／v0.3.15 的差异、优势与改造思路

结论：Pojun 保留了 v0.3.15 的一大块字节级代码，并改了模块名、设密、拦截默认集和安装脚本；同时新增 hostd，且默认监听、环境继承、root 镜像和 NodeSource 管道仍在。优势只写有代码对照的部分。

对照对象（都写明了）：

- v0.3.15 派工基线 `e6ec569`（Autumn-27，2026-10-07 20:54:02 香港时间）。下面的「相对 v0.3.15」除非另说，指这一棵树。
- RuoJi6 tag `v0.3.15` = `a91b27fe`。与 `e6ec569` 只差第 1 节列出的 10 个路径，安全相关的 `auth.go` / `customtool.go` / 默认监听在这两棵树上同一结论。
- RuoJi6 已审基准 `253a8eea`（2026-11-23 18:44:27 香港时间，v0.3.31 说明）。监听、免令牌、`os.Environ`、无 `USER`、`get.docker.com`、NodeSource、8 个默认拦截名，在这棵树上仍然如此（行号见下）。
- 本仓 tag `08c9b479` 是另一对象，只说明它在父链上，不把它的树当成 v0.3.15 正文。

### 按子系统（相对 `e6ec569` 的路径与 blob）

分类按路径前缀，一个文件只进一个类。「其他」含 skills、notify、vulnintel 等未单列前缀。

| 子系统 | 相同 | 内容不同 | 仅 v0.3.15 | 仅 Pojun |
|---|---:|---:|---:|---:|
| 编排与双图（agent、探索/资产库、引擎） | 24 | 42 | 0 | 73 |
| 拦截与审批 | 6 | 10 | 0 | 13 |
| 鉴权 | 0 | 2 | 0 | 5 |
| 执行与自定义工具 | 0 | 2 | 0 | 5 |
| 流量与证据 | 7 | 6 | 0 | 8 |
| 更新与安装 | 0 | 7 | 0 | 7 |
| 部署与镜像 | 0 | 4 | 0 | 4 |
| 前端 | 106 | 80 | 24 | 19 |
| 文档 | 0 | 3 | 0 | 25 |
| go.mod / go.sum | 0 | 2 | 0 | 0 |
| 其他 | 120 | 138 | 15 | 265 |

- **保留：** 双图、拦截框架、流量与证据、大量前端文件仍有相同 blob。`e6ec569` 顶层已有 `agent/`、`db/`、`intercept/`、`guard/`、`traffic/`、`evidence/`、`selfupdate/`、`server/`、`skills/`、`web/`。模块当时叫 `github.com/Autumn-27/artex`，入口是 `cmd/artex/main.go`。
- **修改：** `go.mod` 模块改为 `github.com/chu0119/pojun`，并增加 norma 的 replace（`e6ec569` 的 `go.mod` 没有 replace 行）。`cmd/artex` 删除，改为 `cmd/pojun`。`server/auth.go`、`server/customtool.go`、`Dockerfile`、`docker-compose.yml`、`install.sh` 的 blob 都不同。
- **新增：** `hostd/`、`cmd/pojun-hostd`、`cmd/pojun-maint`、`hosttools/`、`mihomo/`、`vault/`、`vulnintel/`、`mcp-servers/`、`listener/` 不在 `e6ec569` 顶层目录中。鉴权侧新增 `server/auth_revoke.go`、`server/auth_init_token_test.go` 等。compose 增加 macOS/Windows 覆盖文件。
- **删除：** `cmd/artex/main.go` 与 `e6ec569` 有而本基准没有的 41 个路径（含一部分旧前端与截图）。`update.sh` 只在对照侧。

`253a8eea` 仍然没有 `hostd/` 目录，入口仍是 `cmd/artex/main.go`，`go.mod` 仍是 `module github.com/Autumn-27/artex`，`go 1.26.10`，无本基准这条 replace。相同 blob 从 263 降到 209，说明 RuoJi6 在 v0.3.31 说明那一笔之前也改过不少与 Pojun 不同的文件。那些 350 个内容不同的文件未逐份打开，只抽了下面的安全路径。

### 优势（有代码或文档证据）

相对 `e6ec569` 与 `253a8eea`，下面这些是源码差异，不是性能或赛果。

- 首次设密必须带 setup token。`e6ec569` 的 `authInit` 在密码为空时直接接受新口令（该文件约第 158–200 行），全库无 `setup-token`。`253a8eea` 的 Go 文件同样没有 `setup-token`。本基准见 `server/auth.go` 第 402–413 行。残留见 PJ-M2，所以这是缓解，不是关闭暴露面。
- 登录失败限流。两棵对照树的 `server/auth.go` 都没有 `loginGuard`。本基准有计数与锁定。
- 全局裁判失败默认从 `allow` 改为 `ask`。`e6ec569` 的 `intercept/intercept.go` 第 316 行是 `defaultJudgeFailAction = "allow"`。本基准第 418 行是 `"ask"`。研判规则自身的超时动作仍是 allow，见 PJ-M3。
- 默认拦截集合从 8 个名字增加到 11 个，多了 `listener_start`、`listener_stop`、`goal_met`。两棵对照树都停在 Bash、WebFetch、web_search、shell_open、shell_send、Write、Edit、MultiEdit（`253a8eea` 的 `intercept/intercept.go` 第 143–147 行）。`job_start` 两边都不在集合里；对照树是否已有 `job_start` 这个工具，未逐符号核对，不把「新增 job_start」写成已证实。
- `goal_met` 在目标未达成时返回明确错误。该文案在 `e6ec569` 的 `agent/tools.go` 中不存在。效果未实测。
- 安装脚本不再执行 `get.docker.com`。`e6ec569` 与 `253a8eea` 的 `install.sh` 第 22 行都是 `curl -fsSL https://get.docker.com | sh`。本基准改为缺少 docker 时退出并指向文档（`install.sh` 第 907–910 行）。
- 会话吊销与 hostd「只从官方 Release 换装、不接收调用方递来的二进制」是新增机制（`server/auth_revoke.go`、`hostd/selfupgrade.go` 第 22–25 行）。吊销的失败路径会放行；套接字仍无应用层鉴权。记为新增约束，不记成风险已经消失。
- norma 的 replace 指到与 Autumn-27/Norma `v0.4.4` 相同的 tag 对象。这降低「只剩一个已删除 URL」的取包单点。是否还有行为差异，未读 Norma 源码，标未核实。

【官方自述】、无独立证据、不记为优势：295 个确认漏洞、12 个任务、56,000+ 次工具调用、缓存命中率、百度 Agent+ 冠军、约 5 万行。冠军写在 Autumn-27/ARTEX 名下。

### 改造思路

【官方自述】

- README 来源声明：保留双图、编排、MITM、审批门和基础工具；重建文档、CI、norma fork 与 Docker 源；v0.3.16 之后由现维护者独立演进。
- `docs/项目交接文档.md`：基线是 tag v0.3.15，norma 改走 replace，设计文档重写。该文里的 tag 提交号与本次 ls-remote 不一致，以第 1 节为准。
- 本提交说明与 `db/intercept_builtin_rules.go`、`server/auth.go` 注释：v0.4.89 把会话吊销、hostd 拒绝降级、mihomo URL 校验、setup token 写成对先前审计项的回应。

从代码差异作出的推断（不是作者声明）：入口与模块从 artex 改名为 pojun；把安装权挪到 root 助手而不是给主进程提权；设密从「先到先设」改成一次性 token；拦截集合补上收官和监听器。推断不覆盖未打开的 296 个内容不同文件。

### 原版已知高危在本基准上的状态

| 已知项（在 `e6ec569` 与 `253a8eea` 上均读到） | 在 `2230279b` 上 |
|---|---|
| 默认监听所有网卡（`cmd/artex/main.go` 第 55 行 `-addr :8787`；compose `"8787:8787"`） | **仍在**（`cmd/pojun/main.go` 第 56 行，compose 第 39 行） |
| 首次设密不需要令牌（`authInit` 无 token 检查） | **已改，缓解不完整**：必须带 setup token，但 token 写入启动日志，且接口仍在默认的非回环监听上 |
| 自定义工具 `os.Environ()`，且工具名不在默认拦截集合 | **仍在**（`server/customtool.go` 第 400 行；默认集合仍不含自定义工具名）。`253a8eea` 的对应行是第 401 行 |
| root 镜像与宿主数据挂载（Dockerfile 无 `USER`，compose 挂数据目录） | **仍在**。本基准还以 root 启动 hostd。已读 compose 没有 docker.sock / privileged，这是范围说明，不是修复 |
| `get.docker.com` 管道 | **已不在** `install.sh` |
| NodeSource `curl \| bash` | **仍在**（Dockerfile 第 49 行，脚本为 `setup_20.x`）。`253a8eea` 使用 `setup_22.x`，同样是管道 |

未在两棵对照树里逐行打开、因而不能写成「相对原版已修复」的项目，标未覆盖，不用 README 填空。

## 7. 供应链（摘要）

全文在 `audit/pojun/supply-chain.md`。八项各一句：

- （a）Go 与 `web/package-lock.json`、FOFA 的 `uv.lock` 在库；主程序无 Python 锁；另有一份未查 OSV 的 api-recon 锁。
- （b）锁内有版本和校验和；安装脚本、镜像标签和构建期工具大量跟随 `latest`。
- （c）已读锁文件的注册表是 npmjs 与 PyPI 官方源；`sharp` 带安装脚本；传递依赖是否仿冒标未核实。
- （d）镜像只用标签，没有 digest；层未拉取。
- （e）无子模块；有管道脚本和运行时下载；自更新钉的是 chu0119/pojun 加 SHA256SUMS。
- （f）无 `pull_request_target`；Action 未钉 SHA；发布无签名；CI 文件含测试库口令（不抄录）。
- （g）2026-12-15 00:16 香港时间 OSV 批量查询：无 `MAL-`；选中版本里 compress、x/crypto、x/net、brotli、next、zod 等有公告。
- （h）Norma 两侧 tag 对象仍相同且仓可访问；openpgp 子包被公告写为不再维护；其余模块维护状态未逐个核实。

7a：已查询版本未发现问题（无恶意包编号），不是已证明无恶意。7b：已确认有已知漏洞公告，影响面未核实。

## 8. 本单未启用

拓扑全表、部署方案、性能、许可证深挖、私库留存、动态验证。未做，也未写成已做。

## 9. 未覆盖

- 上游相对本基准的 149 个提交。
- Autumn-27/ARTEX 不可访问。BaaRai 与 failsafe 只做了提交是否存在的 API 探测，没有路径级对比。
- Norma 源码，以及 Bash 等工具在该模块中的实现。
- `e6ec569` 与本基准之间 296 个内容不同文件的逐份语义 diff；`253a8eea` 相对 `e6ec569` 的 214 个内容不同文件；本仓 tag `08c9b479` 相对 `e6ec569` 的 140 个文件。
- 镜像层、运行时 `latest` 下载的字节、`skills/api-recon/scripts/package-lock.json` 的 OSV。
- 任何运行中的监听、登录、初始化、容器用户和 hostd 套接字。未实测即未验证可部署。
- 赛果与 README 中的规模数字。
