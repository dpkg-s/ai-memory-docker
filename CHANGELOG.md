# Changelog

本项目的所有重要变更都记录在此文件。

格式遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，
版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## 版本号规则

与两个上游仓（`ai-memory-template` / `ai-memory-web`）**不同轨** —— 本仓只管镜像与编排，
它们的业务迭代不触发本仓版本：

| 变更类型 | 增量 | 示例 |
| --- | --- | --- |
| 修 Dockerfile / compose / 文档 | `+0.0.1` | `1.1.0 → 1.1.1` |
| 新增编排能力（新镜像、新部署形态） | `+0.1` | `1.0.0 → 1.1.0` |

`compose.yaml` 里的 `image:` tag 与本仓 tag 对齐，便于反查「这个镜像跑的是哪份定义」。
镜像自身的版本跟随上游：`ai-memory:<template 版本>`、`ai-memory-web:<web 版本>`。

## [1.3.0] - 2026-12-23

> 主题：**部署默认值先关门**。镜像跟随上游 **3.6.0 / 1.14.0**；compose 默认开启入库审核 `auto` 档；首次启动必须经 `.env` 提供控制台登录凭据，控制台宿主端口默认只绑定 `127.0.0.1`。

### Added

- **compose 默认开启入库审核 `auto` 档**：`ai-memory` 服务新增 `AI_MEMORY_REVIEW_MODE`（默认 `auto`，可由 `.env` 覆盖为 `off` / `all`）。写入先经自动规则审核，需要判断的例外进入审核队列；控制台同时提供独立「审核」页与待审弹窗提醒。
- **子模块与镜像 tag 跟随上游**：`template/` → [v3.6.0](https://github.com/dpkg-s/ai-memory-template/releases/tag/v3.6.0)（其中 `web-console/` → [v1.14.0](https://github.com/dpkg-s/ai-memory-web/releases/tag/v1.14.0)）；`compose.yaml` 的 `image:` 相应改为 `ai-memory:3.6.0` 与 `ai-memory-web:1.14.0`。用本仓构建时需 `docker compose up -d --build` 重建镜像才会带上新代码。

### Security

- 移除 `admin / password` 默认口令。`compose.yaml` 改为从环境变量读取 `AI_MEMORY_WEB_USER` / `AI_MEMORY_WEB_PASSWORD_HASH`（推荐）或 `AI_MEMORY_WEB_PASSWORD`；`Dockerfile.web` 不再把默认账号写进镜像 ENV。
- 控制台宿主端口默认绑定 `127.0.0.1`（环境变量 `AI_MEMORY_WEB_BIND` 可覆盖）。局域网访问需显式设为 `0.0.0.0` 并配置防火墙；远程访问应使用 VPN 或 TLS 入口。
- `.env` 与 `.env.*` 加入 `.gitignore`（保留 `.env.example`），避免部署凭据误提交。

### Upgrade

- 已初始化的 `am-conf` 卷保留原有用户和口令；已有用户表不会被环境变量重置。升级后启动仍需在 `.env` 提供登录凭据（无登录配置时，容器内 Web 服务监听非回环地址会拒绝启动）。
- 原先通过局域网访问的用户需显式设置 `AI_MEMORY_WEB_BIND=0.0.0.0` 并确认防火墙规则。
- 三个数据卷（`vault` / `state` / `am-conf`）结构不变，无需迁移；需重建 / 拉取对应新镜像 tag。

## [1.2.1] - 2026-11-08

> 主题：**镜像跟随上游 3.4.0**。上游把 `security` / `clearance` 从「人工填」改成「写入时自动
> 判定」，并新增 `memory_access_suggest`；镜像内容因此必须重建 —— 不重建的话自动分级与
> 审计工具在容器里不存在，云端仍会按旧行为把新写入落成 `internal / reader`。

### Changed

- `template` 子模块指针提到 `v3.4.0`（`d5c246d`）；`compose.yaml` 的 `ai-memory:` tag 由
  `3.3.1` → `3.4.0`（web 镜像不变，仍 `1.13.0`）。
- 设备侧（lyw-nas / 192.168.10.2）已按同一构建方式重建并切换：`localhost/dpkg-ai-memory:3.4.0-20261108`，
  Quadlet `dpkg-ai-memory.container` 的 `Image=` 同步更新（旧定义备份为 `.bak-20261108`）。

### Fixed（2026-11-19 归档更正）

- **`compose.yaml` 补 `AI_MEMORY_DIR_POLICY: auto`**：容器化之后各客户端只剩一个 HTTP 端点，
  客户端侧的 env 到不了容器进程 ⇒ 这一项回落代码默认 `warn`：新建条目全部落库根，只回一句
  「💡 建议归类」，「自动目录」形同消失（2026-11-11 排查确认，错在部署侧漏配，不是功能回退）。
  部署侧显式设 `auto` 后，新建条目重新自动进入 `故障/` `核验/` 等一级分类目录；
  只作用于**新建**条目，已存在标题的更新仍不搬运 —— 存量需一次性手工归位。
  > 该修复的提交 `2d55e29` 本就在 `v1.2.1` 的祖先链里（代码已随 1.2.1 发布），
  > 此前一直挂在 `[Unreleased]` 只是文档未归档；本轮收编进本节，**不另发 1.2.2**，
  > 以免造一个「零代码变化」的空版本。`.github/release-notes/v1.2.1.md` 里
  > 「本版不含 11-11 的 auto 修复」一句同日更正。

### Notes

- 自动判定**默认不写盘**：`memory_access_suggest()` 不带参数只预览；`apply=True` 才收紧。
- 上游本轮把规则收敛了两轮（文档示例 `token=…`、代码片段 `token = localStorage.getItem(...)`、
  IMEI 脱敏记录都曾被误判），镜像必须带上最终版，否则审计清单会长出一堆假阳性。

## [1.2.0] - 2026-11-05

> 主题：**FNS 同步事件可见**。控制台新增「日志」页，右栏要显示「什么时候上传 / 修改 / 下载了哪条笔记」，
> 而 fns-sync 此前只往 stdout 打日志（控制台容器拿不到，也不该去拿 docker.sock）。这一轮由客户端
> 自己把事件写成 JSONL，控制台只读同一个卷。

### Added

- **fns-sync 落盘同步事件 `sync-events.jsonl`** —— 每次同步动作后追加一行：`t`（unix 毫秒）、`kind`（note / file / setting）、`action`（upload / download / modify / delete / rename）、`path`、`title`、`size`、`detail`。文件与 `state.json` 同目录（`/state` 卷），1 MiB 封顶压到最近 2000 条；写盘失败只记一条告警，**绝不中断同步**。`FNS_SYNC_EVENTS` 可覆盖路径，`off` / `none` / `-` 关闭。
- **`compose.yaml`：`ai-memory-web` 只读挂载 `fns-state:/fns-state`** —— 配合 `AI_MEMORY_WEB_FNS_LOG=/fns-state/sync-events.jsonl`，控制台由此读到同步事件。未启用 `fns` profile 时该卷为空，控制台显示「FNS 事件源未接入」而不是报错。
- **镜像 tag 跟随上游 3.3.1 / 1.13.0**，`template` 子模块指针提到 `v3.3.1`。两个镜像需按新 tag 构建推送：
  `docker build -t ghcr.io/dpkg-s/ai-memory:3.3.1 -f Dockerfile .` 与
  `docker build -t ghcr.io/dpkg-s/ai-memory-web:1.13.0 -f Dockerfile.web .`（再 `docker push`）。
  `pull_policy: missing` 下未推送时 `up -d` 会先尝试拉取而失败，**离线部署请先 `docker load` 对应 tar**。

### Notes

- 事件文件由 **fns-sync 单写、web 只读**：两个写者会让「谁是最后一行」不可知。
- 未启用 `fns` profile 的栈不需要这一卷：绑定是空的、只读，不影响访问日志与其它页面。

## [1.1.2] - 2026-10-27

> 主题：**镜像跟随上游 3.3.0 / 1.12.0**。上游这轮动了服务端的权限模型和控制台的访问控制，镜像内容因此必须重建 —— 不重建的话 `security` / `clearance` 两个新字段不会生效。

### Changed

- **`template` 子模块 → `168d7b7`** —— 服务端 `VERSION` 为 **3.3.0**。该提交比 `v3.3.0` 标签晚一步，唯一差别是把二级子模块指针前移到控制台的 v1.12.0：打 `v3.3.0` 标签时控制台尚未发版，指针只能停在 1.11.3。**指到提交而非标签是有意的** —— 若停在标签上，构建出来的控制台镜像自报 1.11.3，与 `image: ai-memory-web:1.12.0` 名实不符。
- **二级子模块 `web-console` → `v1.12.0`（`e1a9225`）** —— 控制台 `WEB_VERSION` 为 **1.12.0**。
- **`compose.yaml` 两个 `image:` tag 跟随上游** —— `ai-memory:3.3.0`、`ai-memory-web:1.12.0`。

### Note

- 升级只需重建镜像：`docker compose build`。三个数据卷（`vault` / `state` / `am-conf`）不受影响，无需迁移。
- 上游能力变化：服务端新增条目级 `security` / `clearance` 字段与端点分档（`/mcp`、`/mcp/member`、`/mcp/guest`）；控制台新增只读 GET 调用与访问日志卡片。对使用者而言可感知的动作仍然只有「重建」。

## [1.1.1] - 2026-10-22

> 主题：**初始账号摆在门口**。1.1.0 的 README 把 `admin` / `password` 埋在「快速开始」的一条要点里，实际看仓的人会直接滚到 `docker compose up` 就动手 —— 然后卡在登录页翻文档。

### Changed

- **README「快速开始」新增 `### 首次登录的初始账号` 小节** —— 账号口令做成表格，紧跟启动命令；「这是首次启动的种子、不是常驻配置」的语义与 `docker inspect` 能看到明文的警告一并前置。
- **删掉「Web 控制台」小节里重复的那条** —— 改为指向上面那一节，避免同一个事实两处维护。

### Note

- **`template` 子模块 → `v3.1.2`（`ba3a92b`）** —— 只是跟随上游的 CI / 文档改动，镜像内容不变，无需重新 `docker build`。

## [1.1.0] - 2026-10-22

> 主题：**容器定义只有一个家**。1.0.0 只管 MCP 服务端镜像，Web 控制台的 `Dockerfile` /
> `docker-compose.yml` 却留在 `ai-memory-web` 仓里 —— 于是「怎么跑容器」被劈成两半，
> 控制台的 Release 笔记里塞满了 `docker build`、421 陷阱、多架构坑这些本该属于本仓的内容。
> 这一版把控制台镜像与一栈式编排全部收进来，两个上游仓不再持有任何容器定义。

### Added

- **`Dockerfile.web` —— Web 控制台镜像** —— 从 `ai-memory-web` 仓迁入并改写构建上下文：原文件假定自己在控制台仓根（`COPY requirements.txt .`），现在要跨进二级 submodule，改为 `COPY template/web-console/requirements.txt` + `COPY template/web-console/ ./`。其余行为原样保留：
  - `python:3.13-slim` 基座，`pip install -r requirements.txt` 单独成层（改源码不重装 mcp）
  - 非 root 运行，uid `10001`
  - `/config` 为唯一可写目录并声明为卷
  - `EXPOSE 8811`
  - 默认账号 `admin` / `password` 写进镜像 ENV（**首次启动的种子**，见下）
- **`compose.yaml` 改为一栈式两服务** —— 原来只有一个 `ai-memory`，现在加 `ai-memory-web`，并且**用服务名互访**：控制台的 `AI_MEMORY_WEB_MCP` 指向 `http://ai-memory:8700/mcp`。走 compose 内部网络，不绕宿主机回环 ⇒ 不需要 `host.docker.internal`，也不会撞 421（`ai-memory:*` 已写进 MCP 侧 `AI_MEMORY_HTTP_ALLOWED_HOSTS`）。
- **`ai-memory` 服务补 `hostname: ai-memory`** —— Host 白名单里那条 `ai-memory:*` 靠它生效。
- **`.dockerignore` 重写** —— 两个镜像共用同一构建上下文，必须分别放行：`template/*.py` + `template/requirements.txt`（MCP 用）、`template/web-console/`（控制台用），并逐项排除 `template/web-console/` 下的 `.git` / `tests` / `*.tgz` / `Dockerfile` / `docker-compose.yml`。
- **`CHANGELOG.md`（本文件）**。

### Changed

- **README 重写** —— 从「一个镜像的说明」扩成「两个镜像 + 一栈式编排」，新增依赖链示意图、两个镜像的职责表、二级 submodule 升级法、421 的完整成因与放行方式（并注明「用本仓的 compose 就不会撞」）。
- **`compose.yaml` 镜像 tag 跟随上游** —— `ai-memory:3.1.1`、`ai-memory-web:1.11.2`。

### Note

- **默认口令是种子，不是常驻配置** —— 控制台只在 `/config/users.json` 为空时用它建初始管理员，落盘 scrypt 哈希，磁盘上没有明文。一旦在「访问控制」页改过口令，`AI_MEMORY_WEB_USER/PASSWORD` 就再也不起作用 —— 刻意的，否则每次重启都会把口令打回默认值。对外暴露前请先改掉；改不了就删掉 `am-conf` 卷重来。口令以 ENV 形式进镜像层，`docker inspect` 能看到，别当保险箱。
- **探活打 `/api/session`**（公开端点），**不是** `/api/health` —— 开启登录后后者要 401，拿它做 healthcheck 会让容器被反复判死；探针端口读 `AI_MEMORY_WEB_PORT`，改端口不会误判。
- **`--recurse-submodules` 不能省** —— 控制台代码在二级 submodule `template/web-console/` 里，只拉一级的话 `Dockerfile.web` 会在 `COPY` 处报 not found。
- **多架构坑** —— 若本机缓存的 `python:3.13-slim` 是另一种架构，构建会报 `exec /bin/sh: exec format error`；`--platform linux/amd64` 不足以让它重拉，需先 `docker pull --platform linux/amd64 python:3.13-slim`。

## [1.0.0] - 2026-10-22

> 主题：**把容器化定义从模板仓拆出来**。此前 `Dockerfile` / `docker-compose.yml` / `.dockerignore`
> 躺在 `ai-memory-template` 里，和业务代码混在一起；镜像策略一变就要动业务仓的提交历史。这一版独立成仓，只管 MCP 服务端镜像。

### Added

- **`Dockerfile` —— MCP 服务端镜像** —— 只要 `template/*.py` 与 `template/requirements.txt`（`mcp<2` 是硬约束：2.x 把 FastMCP 更名为 MCPServer，装到 2.x 会 import 失败），**不需要** `web-console`。
  - 非 root 运行，uid `10001`
  - `/state` 在镜像里**预建并改属主**（`memory:memory`）—— Docker 首次挂载空命名卷时会连属主一起从镜像目录复制；镜像里没这个目录，挂载点会是 `root:root`，非 root 进程写不进去，而失败症状是「索引静默回落全库扫描」而不是报错。
  - 端口只绑 `127.0.0.1:8700`，局域网看不到 —— 这是既定红线，不是配置疏漏。
  - 白名单缺失时进程 fail-fast 拒绝启动，属有意摩擦。
- **`compose.yaml`** —— `/vault` 与 `/state` 落具名卷，`docker compose down` 不删数据。
- **`.dockerignore`** / **`.gitattributes`** / **`README.md`**。

### Note

- **`AI_MEMORY_HTTP_ALLOWED_HOSTS` 是替换语义，不是追加** —— 只写 `host.docker.internal:8700` 会把宿主自己的回环通道一起关掉，必须带上 `127.0.0.1:*` 与 `localhost:*`。
- **`--network host` 不是访问宿主 MCP 的解药** —— 在 Docker Desktop for Windows/macOS 下它走的是**虚拟机**的网络命名空间，既到不了宿主机 `127.0.0.1`，外部也访问不到容器端口（实测拒连）。
- **421 Invalid Host header 的成因** —— MCP 的 streamable HTTP transport 默认只放行 `127.0.0.1` / `localhost` / `[::1]` 作为 `Host`（防 DNS rebinding）。实测同一 IP:端口只换 Host 头：`127.0.0.1:8700` → 200，`host.docker.internal:8700` → **421**。TCP 是通的，是 MCP 在校验 Host。解法在 MCP 侧放行，不在控制台侧。
