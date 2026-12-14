# 供应链

- 仓库：https://github.com/Silver-cybersec/Pojun
- 基准：`2230279b7e6eef1fdf2b008dda06664782e3b9c4`
- 查询时间：2026-12-15 00:16 香港时间（Asia/Hong_Kong，UTC+8）
- OSV：`https://api.osv.dev/v1/querybatch`，只读。未运行 `go list`、未 `npm ci`、未安装依赖、未拉镜像层。
- 结论用语只使用：未发现问题 / 可疑 / 已确认 / 未核实。查询未命中不等于已证明无恶意。

## 总述

本基准的 Go 与前端锁文件指向公开注册表，并有校验和；另有一条 `replace` 把已删除风险中的 norma 指到维护者 fork，且该 tag 对象与仍可访问的 Autumn-27/Norma `v0.4.4` 相同。构建与安装脚本仍跟随 `latest`、管道执行远程脚本，镜像没有 digest。OSV 对已查询的锁定版本没有返回 `MAL-` 编号；有多条普通漏洞公告，影响面未做可达性判断。

## 7a 依赖是否恶意

结论：对本次提交给 OSV 的版本，未发现问题（没有 `MAL-` 编号）。这不是对整棵依赖树或运行时下载的无恶意证明。

- 已查询：`go.sum` 去重后的 Go 版本 86 条、`web/package-lock.json` 的 npm 包 766 个、`mcp-servers/fofa/uv.lock` 的 PyPI 包 36 个。返回的漏洞编号里没有 `MAL-`。
- 包名：直接依赖是常见库（pgx、jwt、Next、React 等）。未见把知名包换一个字母的目录名。未逐个对照全部传递依赖的注册表维护者，传递层仿冒标未核实。
- 安装钩子：`web/package.json` 的 `prepare` 是 `husky`。锁文件里 `hasInstallScript` 只命中 `node_modules/sharp`（原生模块安装脚本）。未执行这些脚本，脚本内容标未核实。
- 非官方源：`web/package-lock.json` 的 `resolved` 主机只有 `registry.npmjs.org`。未发现 `.npmrc` 或 npmmirror。Dockerfile 默认 `PIP_INDEX_URL=https://pypi.org/simple`、`DEBIAN_MIRROR=deb.debian.org`，可用构建参数改成其他镜像，默认不是国内镜像。`uv.lock` 的源是 `https://pypi.org/simple`。
- 运行时另行下载的 nuclei、Playwright、hosttools 的 GitHub `latest`、Homebrew 安装脚本：字节未取，是否恶意标未核实。
- `skills/api-recon/scripts/package-lock.json` 有 86 个包条目，本次批量未提交给 OSV，标未核实。

## 7b 已知漏洞

结论：已确认若干**清单选中版本**被 OSV 命中。公告描述的是上游缺陷，本单未判断这些代码路径在本产品里是否可达，影响面标未核实。不得把命中写成「已经能在部署里利用」。

查询把 `go.sum` 里每个版本都问了一次，包括只出现在 `*.go.mod` 校验行、并未被 `go.mod` 选中的旧版本。下面「选中」指 `go.mod` 的 require 行。未运行 `go list -m all`。

### Go（选中版本）

| 模块 | go.mod 版本 | 角色 | OSV 编号（摘要） |
|---|---|---|---|
| `github.com/klauspost/compress` | v1.18.6 | 直接 | GO-2026-5841 / CVE-2026-63209（s2 越界）；GO-2026-6865 / CVE-2026-116591（zstd 两块帧 panic） |
| `golang.org/x/crypto` | v0.55.0 | 直接 | GO-2026-5932（openpgp 子包不再维护）；GO-2026-6354 / CVE-2026-78662、GO-2026-6355 / CVE-2026-56855（ssh 通道死锁 DoS） |
| `golang.org/x/net` | v0.58.0 | 直接 | GO-2026-6603、6610、6611、6612、6617、6860、6866、7051 等（HTTP/2 与 html/IDNA 的拒绝服务或内存问题，编号对应 CVE-2026-78659、78660、78669、78663、97032、97045、97044 等） |
| `github.com/andybalholm/brotli` | v1.2.1 | 间接 require | GO-2026-6888（特制流解压时过量分配） |

`gopkg.in/yaml.v3` 选中版本是 v3.0.1。OSV 命中的是 `go.sum` 里仅有 go.mod 校验行的 `v3.0.0-20200313102051-9f266ea9e77c`（GHSA-hp87-p4gw-j4gq），不把它记成已编译版本。`golang.org/x/sys` 选中 v0.47.0；被命中的 v0.6.0 同样只出现在 go.mod 校验行。

`github.com/golang-jwt/jwt/v5` v5.3.1、`github.com/jackc/pgx/v5` v5.10.0 在本次查询中没有返回条目。这只说明这次查询未命中。

x/crypto 与 x/net 的公告指向具体子包。本单未确认二进制是否引用 `openpgp` 或 `ssh`，标未核实。

### npm（锁文件中的版本，节选直接依赖与命中面较宽的传递依赖）

直接依赖被命中的有：

- `next@16.2.9`：OSV 返回多条，包括 GHSA-2464-fhr4-w9xw、GHSA-2xp9-vwfh-vxw4（公告摘要写 Image Optimization 未认证远程代码执行）、GHSA-673q-mjm6-r5xr、以及若干缓存与服务端动作条目。本仓前端按 `NEXT_EXPORT=1` 做静态导出。这些公告多描述 Next 服务端。静态导出是否还包含对应接口，本次未核实，不写成「页面已可被利用」，也不写成「静态导出故不受影响」。
- `zod@4.4.3`：GHSA-mrhx-c7xc-m3w5 / CVE-2023-54404（校验超大集合时内存耗尽）。锁文件里另有传递的 `zod@3.25.76`，同一编号。

本次查询未返回 `react@19.2.7` 的条目。这只说明这次查询未命中。

传递依赖命中（锁文件版本，未做可达性）：`@hono/node-server@1.19.14`、`@modelcontextprotocol/sdk@1.29.0`、`baseline-browser-mapping@2.10.40`、`body-parser@2.3.0`、`brace-expansion@5.0.7`、`browserslist@4.28.4`、`cross-spawn@7.0.6`、`fast-uri@3.1.3`、`hono@4.12.27`、`ip-address@10.2.0`、`js-yaml@4.3.0`、`minimatch@10.2.5`、`nanoid@3.3.15`、`postcss@8.4.31` 与 `postcss@8.5.16`、`postcss-selector-parser@7.1.4`、`proxy-addr@2.0.7`、`qs@6.15.3`、`sharp@0.34.5`、`source-map-js@1.2.1`、`systeminformation@5.31.11`、`undici@7.28.0`。完整编号在查询结果中，此处不逐条展开公告正文。

### PyPI（仅 `mcp-servers/fofa/uv.lock`，不是主服务的 Python 环境）

| 包 | 锁版本 | 编号 |
|---|---|---|
| mcp | 1.29.0 | GHSA-5h93-6whr-6q8j、GHSA-84m7-p3x7-pcfv、GHSA-qx49-fqc8-xw99、GHSA-rwrf-2pqf-9j8j、GHSA-w4fh-qvv9-3v23 |
| pyjwt | 2.13.0 | GHSA-2gx3-rcp4-g85q 等 8 条 |
| python-dotenv | 1.1.0 | GHSA-mf9w-mj56-hr94、PYSEC-2026-2270 |
| anyio | 4.9.0 | GHSA-5p39-cfhj-2xmp、GHSA-82r6-8w77-94w6 |
| certifi | 2025.4.26 | GHSA-6q48-6c7w-9gw2、PYSEC-2026-4320 |

主程序没有 `requirements.txt` / `Pipfile`。Dockerfile 与 `docker/install-tools.sh` 在构建时 `pip install` 工具，那些版本不在本锁文件里，标未核实。

## （a）依赖清单与锁文件

结论：Go 与前端有锁；FOFA MCP 有 `uv.lock`；主程序没有 Python 锁。间接依赖出现在 `go.sum` 与 npm 锁的 `node_modules` 中。

- `go.mod` + `go.sum`：直接与间接模块都有 h1。`go.sum` 约 75 个模块路径。
- `web/package-lock.json`：lockfileVersion 3。OSV 按其中 766 个包版本查询。
- `mcp-servers/fofa/pyproject.toml` 有版本范围；同目录 `uv.lock` 有文件哈希。
- `skills/api-recon/scripts/package-lock.json`：存在，未纳入本次 OSV 批量。
- 无仓库根 `requirements.txt`。无 `.gitmodules`。

## （b）版本钉、校验和、git/URL 直装

结论：已入库的 Go/npm/uv 依赖有版本与校验和。构建期和文档推荐的安装路径大量不钉死。

- Go：`go.mod` 钉版本；唯一 `replace` 见下文。
- npm 锁：`resolved` + `integrity`。`package.json` 本身用 `^` 范围，以锁文件为准。
- 不钉死的位置：README 的 `releases/latest/download/install.sh`；`install.sh` 默认 `VERSION=latest`；Dockerfile 的 nuclei `releases/latest`、`@playwright/mcp@latest`、`@playwright/cli@latest`、`playwright@latest`；compose 的 `${POJUN_TAG:-latest}`。
- 产品 zip：`install.sh` 用同一 Release 的 `SHA256SUMS` 做 `sha256sum -c`。脚本在被管道执行之前没有自己的摘要。
- 未见 `go.mod` 里的任意 git commit URL 直装（除 replace 到一个打过 tag 的模块）。

## （c）仿冒包、安装钩子、非官方源

结论：已读的锁文件未发现非官方注册表。安装钩子见 7a。仿冒包名在传递依赖上标未核实，在直接依赖上未发现问题。

## （d）镜像

结论：标签未固定到 digest。未拉取镜像层，不得写成层内容已确认安全。

- `docker-compose.yml`：`postgres:16-alpine`；应用镜像默认 `ghcr.io/chu0119/pojun`，标签默认 `latest`。无 digest。
- `Dockerfile`：`golang:1.26-bookworm`、`python:3.11-slim-bookworm`。无 digest。
- CI 的 postgres 服务：`postgres:16`。无 digest。
- 发布工作流把 tag 与 `latest` 一起推到 GHCR；若配置了 Docker Hub 密钥再推第二份。密钥来自 Actions secrets，工作流只判断是否非空，不打印值。

## （e）子模块、下载脚本、运行时拉取、自更新

结论：无 git 子模块。存在多处远程脚本与运行时下载。自更新有主机白名单和 SHA256SUMS，源仓库写死为上游。

- 无 `.gitmodules`。
- 管道或远程脚本：README / 发布说明中的 `curl … install.sh | bash`；Dockerfile `curl … setup_20.x | bash`；`install.sh` 在缺少 Homebrew 时执行 `https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh`。本基准 `install.sh` 在缺少 docker 时退出，并指向 Docker 文档，**没有** `get.docker.com`。
- 运行时：`vulnintel` 默认主机包括 `services.nvd.nist.gov`、`www.cisa.gov`、`api.github.com`；nuclei 模板由同步器 git 拉取（Dockerfile 注释）；hosttools 配方里有 GitHub `releases/latest`；mihomo Release 安装在校验文件缺失时仍安装，自定义 URL 必须带 sha256（`mihomo/install_sources.go` 第 173 行）。
- 自更新：`selfupdate/github.go` 第 20 行 `Repo = "chu0119/pojun"`，可用 ldflags 覆盖，不是运行时配置。允许的主机是 GitHub 相关域名。`FetchVerifiedZip` 比对 SHA256SUMS。本 fork 的默认更新通道仍是 chu0119/Pojun，不是 Silver-cybersec/Pojun。

## （f）CI 与发布

结论：未发现 `pull_request_target`。Action 未钉提交 SHA。发布有校验和文件，无签名步骤。CI 文件里有测试库口令，只写位置。

- `ci.yml`：`on.push` 到 `main` 与 `pull_request`。`permissions: contents: read`。`actions/checkout@v5`、`actions/setup-go@v6`、`actions/setup-node@v5`。
- `release.yml`：只在 tag `v*` 上触发。`permissions: contents: write` 与 `packages: write`。使用 `softprops/action-gh-release@v2`、`docker/build-push-action@v6` 等可变标签。`sha256sum *.zip > SHA256SUMS` 与构建在同一工作流，能发现传输损坏，不能代替另一把密钥的签名。未见 cosign / GPG 步骤。
- `macos-install-smoke.yml`：`workflow_dispatch` 与 `install.sh` 路径上的 push。未声明 `permissions`。冒烟版本写成 `v0.4.66`。本次未读仓库的默认 GITHUB_TOKEN 权限，标未核实。
- 测试库口令写在 `.github/workflows/ci.yml` 的 postgres service `env`（约第 19–21 行与第 30 行的 DSN）。不抄录。它是 CI 用的测试口令，不是产品默认管理员口令。

## （g）OSV / GHSA

结论：2026-12-15 00:16 香港时间的只读查询结果即 7a 与 7b。GHSA 编号由 OSV 一并返回，未再单独爬 GHSA 网站。未命中的包不写成已证明无漏洞。

## （h）主要依赖的维护状态

结论：能看到公开推送时间的上游仍在更新；个别公告写明子包不再维护。未对 75 个 Go 模块逐个打开提交历史，其余标未核实。

- `Autumn-27/Norma` 与 `chu0119/Norma`：API 在查询当日仍可访问。`chu0119/Norma` 是前者的 fork，`pushed_at` 为 2026-12-14 15:26:14 香港时间（`2026-12-14T07:26:14Z`）。两边的 `v0.4.4` tag 对象都是 `7714f3d6`，剥开提交 `70d12d96`（tagger 时间 2026-10-13 20:50:16 香港时间）。许可字段为 Apache-2.0。本单未读 Norma 源码。
- `chu0119/Pojun`：查询时 `main` 仍在推送（见报告中的 149 个未审计提交）。
- OSV 对 `golang.org/x/crypto` 的 GO-2026-5932 写明 openpgp 子包不再维护。
- Next、pgx、jwt 的注册表页面维护者状态未逐个打开，标未核实。

## replace 与 fork 型依赖

结论：已确认一条 replace。它把模块路径留在原作者名下，把取包位置改到维护者 fork 的一个与上游 tag 对象相同的版本。

```
replace github.com/Autumn-27/norma => github.com/chu0119/Norma v0.4.4
```

位置：`go.mod` 第 64–66 行。`require` 仍写 `github.com/Autumn-27/norma v0.4.3`。`go.sum` 有 `github.com/chu0119/Norma v0.4.4` 的 h1。注释写明原仓库曾删除、fork 内容等于上游 v0.4.4、fork 内 module 路径保持原样。本次用 GitHub tag 对象核对了「v0.4.4 这个 tag」与 Autumn-27/Norma 相同，没有逐文件审 Norma，也没有确认 v0.4.3 与 v0.4.4 的差异。Bash 等 SDK 工具的实现不在本树，在该模块中。未读该模块，工具运行时行为标未核实。

Autumn-27/ARTEX 本体在本次 API 返回 404，不可访问、未绕行。Norma 仓库没有 404。
