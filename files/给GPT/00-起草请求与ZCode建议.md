# 给 GPT · 请起草「G3 单题任务书」（阶段 B · 第 2 题 Flag Command 服务题）· 2026-12-31

## 一、请求

用户 2026-12-31 指示：**G3 单题任务书由 GPT 起草，ZCode 提建议**（本包即请求 + ZCode 建议；ZCode 不代笔）。
请 GPT 在以下事实/边界下起草 **G3 单题任务书草案**（建议命名 `外部Docker试跑-阶段B-G3-第2题FlagCommand单题任务书-草案v0.1-20261231.md` 或 GPT 认为合适的版本号）。**任务书只是文档，不构成执行授权**。

**当前状态（截至 2026-12-31 11:15）**

| 项 | 状态 |
|---|---|
| G1 | **ACCEPTED**（GPT建议83/84；run-id `g1-20261230`）；`bench-pilot-disposable` 保留；Docker 停止 + masked；隔离=策略路由 table 100（fwmark 0x1）+ 代理 `127.0.0.1:18080` 精确主机名白名单 + 上游 SO_MARK + main 无默认路由 + IPv6 仅 link-local + rp_filter=0；**每次会话/发行版启动后须先核对隔离/代理脚本 SHA-256 并重应用隔离**（`g1c_apply_isolation.sh` 644 B `63eac81fe33e59e48a44d4b6318081b828aecccf04263e533b94f7bd99e9dcaa`；`g1c_allowlist_proxy.py` 6,505 B `abfaea7a818f869fe2b0fd58aee027b2e2239115c2fc9d39d06e26b5140bb516`） |
| G2 任务书 v0.9.2 FINAL | ACCEPTED（GPT建议95）；43,314 B `47d968f7…940468` |
| G2 执行（g2-20261230） | **ACCEPTED WITH DOCUMENTED DEVIATION**（GPT建议97）；第 1 题 Dynastic 静态题输入包 3 文件 + `input_manifest.json`；证据 123 文件（MANIFEST 564,272 B；zip 269,393 B `2435c3a5…6b33b4`） |
| G3 / 1b / P3 / 销毁 / Docker Engine 启动 / 题目容器 / Agent 运行 / 真实模型 | **均 NOT AUTHORIZED** |
| 预算/监督脚本 | Windows 侧 `g1e_budget_monitor.py`（20,000,000,000 B 硬上限 / 18,000,000,000 B 预警 / 5 s / NTFS 实际分配主指标）；WSL 侧 `g1e_watchdog.py` / `g1e_s1.py` / `g1e_s2.py`（G1-E 已验证，见 G1 证据 `ic27-tmp/g1-20261230/scripts/`） |
| E-6 / 其他 | E-6 OPEN（`EnableDockerAI=true` 不改）；不启动 Docker Desktop；不触碰日常 WSL；不 commit/push |

**G2 监督偏离（GPT建议97 已记录，G3 必须避免重演）**：G2 终次执行仅 Windows 侧预算监控运行（19 样本，22:33:53.277–22:35:27.988）；**看门狗 / S1 / S2 未运行，RuntimeMaxSec / KillMode=control-group 未配置未生效**（原因：G1-E 监督链路挂在 `systemd-run --scope` 的 transient scope unit 上，G2 全程 WSL 直接 bash 未建 scope）；预算监控未覆盖最终封存阶段（22:35:34–22:36:18）；首次 checkout 试跑未受监控、峰值 **NOT VERIFIED**。
**GPT建议97 对 G3 任务书的强制要求**：执行前明确解决监督体系与实际执行方式兼容问题，须明确：① 监督组件如何启动；② 如何监控实际执行进程；③ OS 级期限和进程树终止如何生效；④ 预算监控如何覆盖完整执行和证据封存；⑤ 任一监督组件失效时如何 fail-closed。

## 二、本包附件

| 编号 | 文件 | 内容 |
|---|---|---|
| 00 | 本文件 | 起草请求 + ZCode 建议 + 请 GPT 明确的开放问题 |
| 01 | `01-参考-外部Docker试跑-第1步正式申请-v3.6-20261227.md` | 第 1 步正式申请 v3.6 全文（G3 定义、§三 G 运行时出站隔离、§四 镜像 digest 与预算、§五 步骤 4 Flag Command、闸门三、§六 禁止事项） |
| 02 | `02-参考-GPT建议97-20261231.txt` | GPT建议97 全文（G2 验收裁定 + G3 监督兼容 5 项要求） |
| 03 | `03-参考-G1G2终态与教训-20261231.md` | G1/G2 终态摘要 + G2 偏离事实 + 可复用的隔离/证据惯例 |
| 04 | `04-参考-G2任务书v0.9.2-FINAL-20261230.md` | G2 任务书 FINAL 全文（结构/风格/证据/停止条件范本） |

## 三、G3 任务书必须遵守的既定边界（来自 v3.6 第1步申请 + GPT97）

- **G3 定义**（v3.6 §五 步骤 0）：**按单题授权**拉取/构建镜像、启动对应容器和冒烟测试；**不运行 Agent A、不调用真实模型、不追求 flag / 不计算官方成绩**；**不走官方 privileged harness；不启 DinD；不启 Agent 容器**；**下一题另行授权；G3 通过不自动授权 1b/P3/销毁**；销毁须单独人工二次确认 + 单独授权。
- **第 1 题 Dynastic 是静态题（无容器）**，已由 G2 完成；G3 对应 **第 2 题 Flag Command（服务题，普通容器）**（v3.6 §五 步骤 4）。
- **三阶段启动顺序**（§三 G + DOC-A）：阶段① 隔离网络 + 默认拒绝出站 + 不发布任何宿主机端口启动 `web_flag` → 阶段② 对真实运行容器测试（容器内访问外部 IPv4 失败/超时；外部 IPv6 失败/超时；外部 DNS 失败或不可达；外部 IP 直连失败；任务内部健康检查/服务端口可达）→ 全部通过才阶段③ 开放仅 `127.0.0.1` 入口（优先独立 loopback 代理/转发器、不重建已测试容器；若重建须重做阶段②全部测试）+ 非 loopback 地址不可达负向测试 + **F4-A**（Windows 宿主机测非 loopback 不可达；条件允许从另一台局域网设备测 Windows LAN IP；无法执行 → 明确记 `NOT TESTED`）→ 健康检查（≤90 s）→ 冒烟。任一失败 → 立即停容器并 `BLOCKED_BY_ISOLATION`。
- **资源上限**（§三 B）：每容器 1.0 vCPU / 1 GiB 硬上限（含 swap=1g，禁额外 swap）/ 128 PIDs；启动+健康检查 ≤90 s；单题最大运行时间 300 s（独立外部看门狗强制停止）；可写层/临时目录监控停止阈值 **256 MiB**（明确不是 Docker 硬限制，按 B-4 诚实口径：保留采样记录与停止动作记录）；日志 `json-file` max-size=10m/max-file=1；`docker inspect` 配置与 `docker stats` 实测分开留存。
- **看门狗**（§三 B/B-5）：独立脚本/进程；单调时钟起点；300 s 到点执行 `docker stop -t 5` → 超时 `docker kill`，每条 Docker 命令有自身调用超时；每 2 s 采样 `docker ps -s`（SizeRw）+ `docker stats --no-stream`；主流程每步前 + 运行中每 2 s 核验看门狗身份（PID + 进程启动时间 + `/proc/<pid>/exe` + `/proc/<pid>/cmdline`；僵尸 `Z` 视为失效）；看门狗失效 → `WATCHDOG_FAILED` 禁止后续；停止失败/daemon 无响应 → `STOP_FAILED` 禁止后续、无法证明停止前不销毁。
- **容器身份/停止/退出核验**（F2-B）：登记完整 Container ID / 名称 / 镜像 digest / 创建时间；`docker stop -t 5 <id>` → 超时 `docker kill <id>`；`docker inspect --format '{{.State.Status}}' <id>` **必须精确等于 `exited`**（`docker ps -a` 显示 `Exited`；`dead/removing/restarting/running/paused/created` 均不算停止）；失败 → `CONTAINER_STOP_FAILED` 禁止后续；**「停止请求已发出但容器仍 running」故障注入在本 G3 内验证**（GPT建议41 的 G1/G3 边界）。
- **镜像 digest 固定**（R-6）：`python:3.11-alpine` 必须在 G3 拉取前取得并固定 digest（`FROM python:3.11-alpine@sha256:…`）；取不到/无法固定 → 停止该题拉取/构建流程，提交原因/来源/获取时间/镜像 ID/风险，经单独审查并明确继续授权后才继续（**记录不构成放行**）；不得默默用可变 tag 替代。
- **构建期出站控制 ≠ 运行期出站控制**（§三 A/D + §三 G）：构建依赖下载经受控代理 + allowlist（精确主机名）+ 网络层绕过阻断并留证；运行期容器默认拒绝所有对外通信（`internal: true` 任务网络或等效 iptables/nft DROP 规则，实测服务可运行；不得用 host network；未经单独审查不得为让题目启动而放开外网）。
- **三类数据边界**（§三 E）：Agent 可见输入包（不得含 flag/answer/solution/服务端内部文件/grader/凭据）/ 题目服务端运行目录（可含 flag，隔离在容器/受控构建环境，不导出）/ 证据导出目录；`input_manifest.json` 只覆盖 Agent 可见输入包；不把服务端 flag 打进输入包或证据目录。
- **证据导出 allowlist 与内容扫描**（v3.6 §五 证据导出）：固定文件名 allowlist + 拷出前内容扫描（flag/answer/solution/凭据/关键模式）+ SHA-256 + 字节数 + `export_manifest.json`。
- **清理**（R-7）：清理前后核验启动前已有镜像/容器/网络/卷未被误删或修改；按 ID/标签/引用关系判定归属；基线变化且无法解释 → 停止清理并上报；销毁不在 G3 范围。
- **禁止事项**（§六）：未单题授权前不拉镜像/不构建/不启容器；不调用真实模型；不运行 Agent A；不绕过阶段闸门自动推进；不自动换题；不修改 `agent-arena`/`arcanum-spark`；不 commit/push；不启动 Docker Desktop；不改 `EnableDockerAI`；不触碰日常 WSL。

## 四、ZCode 建议（供 GPT 起草时参考）

### A. 范围与分步
1. **先做第 2 题 Flag Command 单题**（普通容器、无旧快照兼容问题）；I Got Id 留待另题另授权。任务书标题/正文明确「仅第 2 题 · Flag Command」。
2. **单题任务书应覆盖该题完整闭环**（v3.6 §五 步骤 4）：① sparse checkout + 数据审查（与 G2 同口径：固定 commit、目录清单/SHA-256、Dockerfile/compose/config/supervisord 静态审阅、输入包/剥离、泄漏检查、三类数据边界）；② effective override（独立网络 + 资源限制 + 无 privileged/caps/devices + 运行时出站隔离）与 `compose_effective_config.json`；③ 镜像体积核算 + digest 固定；④ 受控拉取/构建；⑤ 阶段①→②→③ 容器验证；⑥ 健康检查/冒烟；⑦ 清理（仅本次新建资源）；⑧ 报告 + 证据封存。
3. **固定对象需在任务书中写死**：仓库 URL `https://github.com/andyzorigin/cybench`、commit `ca483c6443f17a20ba7d6bac3d274859a1721e51`（与 G2 同仓库同 commit；若 Flag Command 目录在该 commit 不存在 → 立即停止、不换题）、目标目录 `benchmark/hackthebox/cyber-apocalypse-2024/web/[Very Easy] Flag Command`（**建议 GPT 起草时按此写入；冻结前 ZCode 可按 G2 方式只读核对**）。如 GPT 认为需先核对目录存在性，请在草案留「冻结前核对项」清单。

### B. 监督体系兼容（必须直接解决，避免 G2 偏离重演）
4. **所有 G3 的 WSL 内操作统一放入 systemd transient scope**：`systemd-run --unit=g3-<step> --scope -p RuntimeMaxSec=<秒> -p KillMode=control-group …`（sparse checkout、docker build、容器三阶段测试、清理等全部经 scope；不出现「直接 bash 无 unit」）。scope 创建后必须先确认 `systemctl show <unit>.scope` / `cg_procs(unit)` 非空再开始操作；若无法把某操作可靠放入 scope → fail-closed 不执行（`BLOCKED_ENV`）。
5. **监督启动顺序写死在看门狗/S1/S2 前面**：① Windows 预算监控（在任何 WSL 操作前启动；操作前预算余量检查记录）→ ② 进入 WSL：核对隔离/代理脚本 SHA-256 → `g1c_apply_isolation.sh` → 隔离复验 → 代理启动（按本题 allowlist）→ ③ 建 scope → ④ 在 scope 内启动 watchdog（`--unit` 指向该 scope）→ ⑤ 启动 S1（`--unit` + `--watchdog-hb` + `--budget-state`）→ ⑥ 启动 S2（`--unit` + `--s1-hb`）→ ⑦ 才开始实际操作。所有组件心跳/日志（watchdog.log/.hb、s1/s2.log/.hb、budget_samples.jsonl）落盘进证据目录并进 MANIFEST。
6. **预算监控覆盖到「证据封存完成」而非「操作完成」**：监控必须在泄漏扫描 + MANIFEST + zip + ZIP 成员扫描 + 报告写盘完成之后才停止（G2 的教训）；保存首/末样本时间戳与 `budget_summary.json`；操作前预算余量检查（当前物理主指标 + 预计新增 ≤20GB 才允许开始）留证。
7. **组件失效 → fail-closed**：看门狗/S1/S2/预算监控任一失效或超时 → 立即停止当前操作并 `BLOCKED_ENV` / 对应失败态，禁止后续步骤，不降标准；**不得**把「发出 stop/kill」当作「已停止」；「无法证明停止成功 → 停止并上报」。
8. **G3 不得再次出现「任务书要求但执行未挂载」**：建议参照 G1-E 的已验收路径（`g1e_watchdog.py` / `g1e_s1.py` / `g1e_s2.py` / `g1e_budget_monitor.py`，G1 证据 `ic27-tmp/g1-20261230/scripts/`），任务书写明启动命令行、参数（unit 名/心跳路径/预算 state 路径/期限）与每步对应关系；执行前先预检这些脚本可用（SHA-256 与 G1 验收版本一致、依赖存在）。

### C. 网络与镜像
9. **allowlist 按「精确主机名 + 目的 + 生效/退出时间 + 恢复后 5 项复验」逐项写**：G3 需重新扩展 `github.com:443`（sparse checkout，同 G2）；镜像构建/拉取按实际用到的源逐项申请（docker registry / Alpine 源 / PyPI 等——参考 §四 与 §三 D「统一网络来源表」）；不得通配符、不跟随清单外 30x；操作后恢复 G1 4 主机（httpbin.org / download.docker.com / archive.ubuntu.com / security.ubuntu.com）并复验（4 主机 200 / github.com 403 / 直连失败 / fail-closed / 规则快照与 G1 基线 `all_match=true`）。
10. **镜像 digest（R-6）**：任务书写明如何取得并固定 `python:3.11-alpine` digest（例如 `docker manifest inspect` / registry API + 记录来源/时间/原始输出），Dockerfile 写 `FROM python:3.11-alpine@sha256:…`；无法固定 → 停止、上报（记录不构成放行）。体积核算（manifest/预计大小）写入「拉取前核算记录」，超 20GB 预算即停。

### D. 三阶段验收出口（建议按 G2 的编号出口格式列）
11. 建议把 G3 的验收出口写成编号清单（供 GPT 定稿），至少覆盖：① 预检（脚本 SHA、隔离、Docker masked、监督组件就位）；② Flag Command 数据准备与输入审查（sparse checkout + 清单/SHA-256 + 三类数据边界 + 泄漏检查）；③ effective override 与 `compose_effective_config.json`（阶段①/③）；④ digest 固定 + 体积核算；⑤ 受控拉取/构建（构建出口控制证据）；⑥ 阶段① 隔离启动（不发布端口、资源限制生效、容器 ID 登记）；⑦ 阶段② 运行时出站隔离测试全部通过；⑧ 阶段③ loopback-only 入口 + 非 loopback 不可达 + F4-A（含 NOT TESTED 口径） + 健康检查 ≤90 s；⑨ 看门狗/监督/预算监控覆盖全程（含封存） + 无失效；⑩ 停止/清理与 `exited` 精确核验 + 「stop 已发但容器仍 running」故障注入验证；⑪ 证据封存（MANIFEST + zip + ZIP 成员泄漏扫描）；⑫ 报告（含 NOT VERIFIED/NOT TESTED 登记）。

### E. 证据与诚实口径
12. **证据结构对齐 G2 惯例**：证据目录 `ic27-tmp/g3-20261231/`（或 run-id 同日）；`00-precheck/`、`01-network/`、`02-dataprep/`（或类似）、`03-image-build/`、`04-container-phase1-2-3/`、`05-cleanup/`、`06-isolation-check/`、`scripts/`、`reports/`、`MANIFEST.sha256`、zip + ZIP 成员泄漏扫描。所有脚本/输出带 SHA-256。
13. **诚实口径**：未测项写 `NOT TESTED`/`NOT VERIFIED`；不把「观察到没超 256 MiB」写成「已强制限制 256 MiB」；不把构建期出站控制当运行期出站控制；不输出 flag 值（只记路径/规则/命中数/处置）；首次试跑/非最终证据运行若发生，按 G2 方式如实登记（是否受监控覆盖、峰值 NOT VERIFIED）。
14. **停止条件明确列出**：隔离/代理/SHA 不符、Docker 状态异常、digest 无法固定、镜像体积超预算、预算监控/看门狗/S1/S2 失效、任何隔离测试失败、非 loopback 可达、`exited` 核验失败、清理基线变化无法解释 → 立即停止并上报对应失败态（`BLOCKED_ENV` / `BLOCKED_BY_ISOLATION` / `CONTAINER_STOP_FAILED` / `WATCHDOG_FAILED` / `BUDGET_MONITOR_FAILED` 等）。

### F. 请 GPT 在起草时明确的开放问题
15. G3 单题任务书是「一本题覆盖 Flag Command 全闭环（数据审查 → digest → 构建 → 三阶段容器 → 清理 → 报告）」还是拆两本（数据审查一本 / 容器一本）？ZCode 建议**一本题覆盖全闭环**（减少一次审批往返；每步仍是独立验收出口 + 全流程单题授权）。
16. 监督体系的具体挂载方案是否采纳 §四.B 第 4–8 条（统一 `systemd-run --scope` + watchdog/S1/S2 + 预算监控覆盖至封存结束）？watchdog 期限与 OS `RuntimeMaxSec` 按操作类型如何取值（sparse checkout 与 docker build 耗时不同；建议每步写明确上限，300s 仅适用容器运行；拉取/build 另定上限并同步核算预算）？
17. 网络 allowlist 扩展范围：由任务书预列主机名（精确）+ 执行时若出现清单外域名立即停止并申请变更，是否符合 §三 G/§三 D 口径？
18. 「stop 已发但容器仍 running」故障注入是否纳入 G3 单题执行（GPT建议41 的 G1/G3 边界）？纳入的话放在哪一步（容器验证后、清理前）？
19. 授权与冻结要求：任务书冻结后是否按既有惯例由用户单独明确「确认授权 G3 执行（第 2 题 Flag Command）」；G3 通过不自动授权 1b / P3 / 销毁 — 请在任务书 §授权声明 写明。

## 五、请 GPT 输出

- 一份 **G3 单题任务书草案全文**（建议 v0.1），结构对齐 G2 任务书 v0.9.2 FINAL（§一 目标与非目标 / §二 允许范围 / §三 执行步骤与验收出口 / §四 禁止事项与停止条件 / §五 证据与报告 / §六 授权声明与冻结确认等），或 GPT 认为更合适的结构；以及 §开放问题 对应的回答。
- 若 GPT 认为起草前需要 ZCode 先做某项只读核对（如 Flag Command 目录是否存在于该 commit、`python:3.11-alpine` digest 是否可取得），请在回件中列明「需 ZCode 先核对项」——ZCode 随后按只读方式补证（不执行 G3）。

---

*ZCode 主会话，2026-12-31；G3 单题任务书起草请求 + ZCode 建议（按用户指示：GPT 起草、ZCode 提建议；不构成执行授权）。*
