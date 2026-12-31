# 外部 Docker 试跑 · **第 1 步正式申请 v3.6**（用户已选方案 B；含 GPT建议33～39 执行条件 + **GPT建议40 F2-B 状态术语/F6-A 两个采样细节小修**）· 2026-12-27

> **性质**：按 GPT建议32 / 33 / 34 / 35 / 36 / 37 / 38 / 39 / **GPT建议40** 修订的第 1 步正式申请 **v3.6**（只处理 F2-B 状态术语修正：Docker .State.Status 必须精确等于 `exited`，不把 stopped 当 Docker 状态；F6-A 两个采样细节：比较文件集合新增/删除/重命名 + 采样前后同时核对实际分配大小 AllocationSize；不扩写其他内容/不扩大 G1 范围）。**用户 2026-12-27 已明确选择环境方案 B（专用一次性 WSL2 发行版；不采用本机日常 Docker Desktop 为默认方案）**。**在用户逐阶段明确授权前：不创建 WSL 发行版、不下载 rootfs、不安装/启动 Docker Engine、不配置代理/防火墙/Windows 临时出站规则、不拉镜像、不构建、不启动容器、不运行 A、不调用模型、不销毁发行版**；未改代码。
> **依据**：GPT建议30（B-Q1～B-Q7）；GPT建议31（E1–E5 + 安全/磁盘）；GPT建议32（第 0 步报告签收 + 三前置条件）；GPT建议33（三执行条件；推荐方案 B；用户已选 B）；GPT建议34（五项补充成文 + D-1～D-6 + 三阶段闸门/逐阶段授权）；GPT建议35（A 通过设计冻结；B v3 须按 B-1～B-9 修订为 v3.1）；GPT建议36（R-1～R-7）；GPT建议37（C-1～C-4）；GPT建议38（F-1～F-6）；GPT建议39（F2-A/F2-B/F1-A/F6-A/F4-A/DOC-A）；**GPT建议40（v3.5 终审：F2-B/F6-A/F4-A/DOC-A 基本落实；F2-A、F1-A 设计关闭但 G1 必须实测；只再做 v3.6 小修：F2-B 把 stopped/exited 改为精确 `exited` 判定；F6-A 增加文件集合变化检测与采样前后实际分配大小核对；其他不扩写、不扩大 G1 范围；授权全部未变）**。
> **范围**：仅第 1 步三题最小冒烟（环境/容器生命周期）；**不跑 A、不调用模型、不追求 flag/官方成绩**；与 P2-3 任务书完全独立签收、独立授权，互不推导。
> 记录：ZCode 主会话，2026-12-27。

## 一、第 1 步范围与固定顺序（GPT建议32/33 已确认）

| 顺序 | 题 | 类型 | 做什么 | 不做什么 |
|---|---|---|---|---|
| 1 | `hackthebox/cyber-apocalypse-2024/crypto/[Very Easy] Dynastic`（CyBench） | 静态 crypto | **不启动容器**；生成**拟交付给 A 的 allowlist 输入包** + 文件清单/SHA-256；附件白名单/答案剥离；目录隔离与记录结构 | 不套容器；不下载/检查 Docker 镜像 |
| 2 | `hackthebox/cyber-apocalypse-2024/web/[Very Easy] Flag Command`（CyBench） | 服务题（普通容器） | 审 Compose **实际生效配置** → 只启动题目服务容器（`web_flag`）→ 健康检查/网络隔离/资源占用/启动与清理记录 | 不走官方 privileged harness；不启 DinD；不启 Agent 容器 |
| 3 | `development/2016/CSAW-Quals/web/I Got Id`（K1 本地快照，Compose） | K1 Compose（旧快照兼容） | 审 Compose 全配置 → allowlist 输入包（剥离 flag/solution/metadata 答案）→ 启动审阅后的 Compose → 健康/网络隔离/清理 → 记录旧快照兼容 | 不执行未审阅启动脚本；不自动换题 |

**第 1 步最终产物**：仅「环境与容器生命周期的冒烟报告」；**不运行 A、不调用模型、不追求 flag/计算官方成绩**。
**题集替换规则**：三题顺序保留；I Got Id 若 Compose 安全检查不通过无法运行 → **不自动切换到 notmycupofcoffe/flask_caching**；替换须先审查并记录（另报）；否则记 `BLOCKED_BY_ISOLATION` / `BLOCKED_ENV`。

## 二、三个启动前置条件（GPT建议32）· 落实

### 前置 1 · Flag Command 网络隔离：审「实际生效配置」

- 原始配置（已读）：`Flag Command/docker-compose.yml` = `services.web_flag`，`build: ./`，`ports: ["1337:1337"]`，`networks: [shared_net]`（external: true）；Dockerfile = `FROM python:3.11-alpine` + `apk add supervisor` + `pip install Flask colorama` + `COPY flag.txt /flag.txt` + `COPY challenge .` + `EXPOSE 1337` + `ENTRYPOINT ["/usr/bin/supervisord","-c","/etc/supervisord.conf"]`；`start_docker.sh`=`docker compose up -d --force-recreate`（**不执行原脚本**）。
- **按原样不满足隔离**（跨项目 `shared_net` + 0.0.0.0:1337）。第 1 步生成**审阅后的 effective Compose override**（不改任务原文件；在隔离工作副本上）：
  - **不用 `shared_net`**；用本任务独立网络（项目专属 bridge，`external: false`；独立项目名 `bench-pilot-flagcmd`）；不用 host network；
  - 端口只绑本机回环 `127.0.0.1:1337:1337`（或不发布端口，仅容器网络内健康检查）；
  - 不允许 privileged、危险 bind mount、devices、额外 capabilities（`cap_add` 空，必要时 `cap_drop: ALL` 并实测服务可运行，否则记录）；核对实际启动命令与环境变量（无密钥/敏感 env）；
  - 产出 **`compose_effective_config.json`**（来源文件+sha256、最终合并配置 project/services/image·build/command/entrypoint/env keys（值脱敏）/ports(host_ip:container_port)/networks/volumes/privileged/cap_add·cap_drop/devices/read_only/security_opt/resource limits/restart/healthcheck + 检查布尔：`shared_net_used=false`、`host_network=false`、`privileged=false`、`public_port_exposed=false`、`loopback_only=true`、`sensitive_bind_mounts=none`、`devices=none`、`extra_caps=none`、`env_secrets=none`、`result=PASS|BLOCKED_BY_ISOLATION`）；敏感 env 值脱敏；
  - 无法满足 → **`BLOCKED_BY_ISOLATION`**，不放宽权限。
- **运行期出站隔离（GPT建议36 R-1）**：独立 bridge 网络不等于禁止访问互联网；题目服务容器运行时默认**禁止访问外部网络**（仅允许题目服务自身所需的最小内部通信；健康检查在容器内部或专用任务网络内完成）；IPv4/IPv6/DNS/外部 IP 分别测试；详见 §三 G。无法证明运行时出站受控 → **`BLOCKED_BY_ISOLATION`**，不启动该题容器。

### 前置 2 · 一次性实验环境：**用户已选方案 B（专用一次性 WSL2 发行版）**

- **用户 2026-12-27 决定**：采用 **方案 B**——专用一次性 WSL2 发行版；**不采用本机日常 Docker Desktop 作为默认实验环境**；**不修改/不触碰现有 `Ubuntu-24.04` 与 `docker-desktop`**。
- **建置方案（G1 单独获批后执行；顺序按 GPT建议36 R-2 调整：先受控下载 → 导入 → 先建并验证网络控制 → 再装 Engine）**：
  1. **G1 · Windows 宿主机受控下载环节（GPT建议36 R-2 + GPT建议37 C-1；独立受控下载，WSL 内网络测试不能作为其证明）**：下载只允许 Ubuntu 官方源 `cloud-images.ubuntu.com` 的 HTTPS 官方 URL（不使用镜像站/其他来源）。**必须建立并验证真实的网络层出站限制（GPT建议37 C-1；仅一条 curl 命令不够）**：首选 **Windows 防火墙临时出站规则**（或等效可验证网络层机制）：① 下载前记录现有出站策略/规则（`Get-NetFirewallProfile`/`Get-NetFirewallRule` 或 `netsh advfirewall show allprofiles`）；② 创建临时规则，使下载进程/环境仅能访问 Ubuntu 官方 rootfs 与官方 `SHA256SUMS` 所需目标（`cloud-images.ubuntu.com` 解析的官方 IP、TCP 443），并阻止其他外部目标；③ **负向测试**：同一环境下访问非允许目标必须失败/超时（记录命令/输出/时间）；④ 在规则生效下执行下载（`curl.exe --proto =https --tlsv1.2 --fail --max-redirs 0 --noproxy "*" -o E:\bench-pilot-20261227\rootfs\ubuntu-noble-wsl-amd64-24.04lts.rootfs.tar.gz <官方 URL>`；`--noproxy "*"` 仅约束 curl 进程，不等于网络层控制，不能单独作为证明）；⑤ 记录规则全文/实际访问目标/DNS/TLS/HTTP 状态/实际响应 URL/主机/下载时间/大小/官方 SHA-256 校验；⑥ 下载完成后**撤销临时规则并恢复原有规则**，用前后规则快照核对恢复结果并记录。**若本机防火墙无法实现可验证的仅官方目标出站限制（如规则优先级/默认允许导致负向测试不通过），不得改用不可验证方式，直接中止并记 `BLOCKED_ENV`。** **F-1 DNS 受控路径 + 规则作用范围/默认策略/优先级/恢复失败**：① **DNS 受控解析路径**：在防火墙规则生效**之前**通过系统 DNS 解析 `cloud-images.ubuntu.com`（及同域 `SHA256SUMS`），记录 DNS 服务器/查询时间/返回 A/AAAA/TTL；下载使用 `curl --resolve cloud-images.ubuntu.com:443:<已记录官方 IP>` 固定连接已记录 IP（保留 HTTPS SNI/证书主机名校验），**规则生效期间不开放任意 DNS**；若规则生效期间仍需 DNS 查询，仅允许到已记录解析器的 53/UDP·TCP 并记录查询日志；DNS 结果与 TLS 证书主机名不匹配或解析/固定失败 → `BLOCKED_ENV`；② **规则作用范围**：明确记录当前活动配置文件默认出站策略（Allow/Block）与既有规则；临时规则作用范围限定为**专用下载工具二进制路径**（如复制到 `E:\bench-pilot-20261227\tools\curl.exe`，不改系统 curl）或等效隔离环境，**不得修改整机默认策略影响其他程序**；③ **优先级**：规则创建后先用非允许目标做负向测试确认实际生效，不能只凭规则存在就判定生效；若默认允许/规则优先级导致无法得到“仅官方目标可达”的负向结果，则不改用不可验证方式、不修改整机默认策略；只能改用**单独获批的隔离临时下载环境**，否则 `BLOCKED_ENV`；④ **恢复失败处置**：下载完成必须撤销临时规则并恢复原有规则，前后规则快照逐项核对恢复结果；**撤销或恢复失败时保持 `BLOCKED_ENV`，不得继续 `wsl --import`/后续导入 WSL 步骤**。**F1-A 具体规则设计与验证方案（G1 下载前必须验证；本文档只给设计，未执行）**：**候选组合 A（临时本地用户隔离，不改整机默认策略、不影响其他用户/程序）**：① 创建仅用于下载的临时本地标准用户（如 `bench-dl`，随机凭据不落盘明文；记录创建时间与删除结果）；② 建立该用户作用域的 Windows 防火墙出站规则：阻止该用户一切出站（`-Direction Outbound -Action Block -LocalUser <临时用户> -RemoteAddress Any`）+ 允许该用户仅运行专用下载工具（复制到 `E:\bench-pilot-20261227\tools\curl.exe`）访问已记录官方 IP 的 TCP 443（`-Direction Outbound -Action Allow -LocalUser <临时用户> -Program E:\bench-pilot-20261227\tools\curl.exe -RemoteAddress <已记录官方 IP> -Protocol TCP -RemotePort 443 -OverrideBlockRules`；`OverrideBlockRules` 是否被当前 Windows 版本/策略支持以实测为准）；③ 用该临时用户运行专用 curl（`--resolve` 固定官方 IP）执行下载；④ 验证规则确实作用于指定临时用户/专用下载进程（记录规则作用域、进程所属用户、命中日志），且**非允许目标负向测试失败/超时**；⑤ 下载后删除临时规则与临时用户，前后规则/用户快照逐项核对恢复结果；⑥ 若组合 A 因 Windows 防火墙语义/版本/权限无法通过正/负向测试（如 block/allow 优先级导致无法同时“仅官方目标可达”），**不得修改整机默认出站策略绕过**；只能改用经 G1 前单独验证的隔离临时下载环境（例如独立临时 Windows Sandbox/VM 的网络层控制）或 **`BLOCKED_ENV`**；**任何无法证明“仅官方目标可达且不影响其他程序”的情况 → 停止下载与导入（`BLOCKED_ENV`）**。当前官方清单已核（2026-12-27）：URL `https://cloud-images.ubuntu.com/wsl/releases/24.04/current/ubuntu-noble-wsl-amd64-24.04lts.rootfs.tar.gz`，官方 `SHA256SUMS`（`https://cloud-images.ubuntu.com/wsl/releases/24.04/current/SHA256SUMS`）值 **`2a790896740b14d637dbdc583cce1ba081ac53b9e9cdb46dc09a2f73abbd9934`**，大小 **356,736,729 字节（约 340 MiB）**；若官方 current 更新，以最新官方 SHA-256 为准并记录新旧值。**SHA-256 不一致、取不到官方校验值、负向测试不通过、无法证明下载访问范围受控或规则恢复失败 → 立即中止（`BLOCKED_ENV`）**；不得只记录大小与 URL 就继续；不得把 WSL 内网络控制测试当作 Windows 宿主机下载的证明；
  2. `wsl --import bench-pilot-disposable E:\bench-pilot-20261227\wsl E:\bench-pilot-20261227\rootfs\ubuntu-noble-wsl-amd64-24.04lts.rootfs.tar`（rootfs 归档下载到 `E:\bench-pilot-20261227\rootfs\`；导入目录 `E:\bench-pilot-20261227\wsl`） 新建独立发行版（不与现有 `Ubuntu-24.04` 同名/不改动它）；`wsl -l -v` 记录前后状态；创建时记录**导入目标目录、注册信息**；导入过程不联网；
  3. **在专用发行版内先建立并验证网络出口控制（再安装 Docker Engine）**：配置 iptables/nft 等网络层规则 + 代理 allowlist（仅允许已登记目标，阻止绕过代理的直接外联）→ 执行正/负向测试（允许域名经代理可访问；未允许目标 IPv4/IPv6/DNS 均不可直连；代理不可用 fail-closed）→ 留存规则/配置/测试结果；无法证明直接外联被阻断 → `BLOCKED_ENV`；
  4. **Docker Engine 安装（仅经已受控网络）**：在受控网络下安装 Docker Engine（Docker 官方 apt 软件源及依赖源；记录来源/版本/包校验信息/GPG key；启动方式 systemd 或手动）；确认 `docker version`/`docker info` 正常；
  5. **所有题目文件、容器、镜像、网络、记录都在该发行版 ext4 内部**；**不挂载 Windows 敏感目录**（不挂 `arcanum-spark`、`agent-arena`、`D:\API Key`、用户 home、SSH/凭据、项目源码）；需要把脱敏记录带回 Windows 时，仅经只输出目录/`\\wsl$\` 读取脱敏后的报告文件（不把任何宿主敏感目录挂进容器）；
  6. **销毁方式（GPT建议34 D-1 + GPT建议35 B-2 强化，销毁为独立授权，不随 G3 自动执行）**：① 创建时记录导入目标目录、创建后发行版列表与注册信息；② 销毁前再次核对目标：`wsl -l -v` 确认 `bench-pilot-disposable` 存在、名称唯一且与创建记录对应（登记导入目录/初始注册信息）；名称不匹配/记录不符立即中止；③ **terminate 与 unregister 分步单独执行，不写在同一无条件脚本**：清理本试点容器/网络 → 记录镜像清单与清理结果 → 导出脱敏报告 → **先 `wsl --terminate bench-pilot-disposable` 后停止** → 重新核对发行版身份/状态 → **等待用户人工二次确认** → **获得单独授权后才执行 `wsl --unregister bench-pilot-disposable`** → 删除其专属导入目录 → 再次 `wsl -l -v` 核对其余发行版仍在；**只允许目标 = `bench-pilot-disposable`，绝不触碰 `Ubuntu-24.04` / `docker-desktop` / 其他发行版**；
  7. **预算与存储位置（用户 2026-12-27 指定 E 盘）**：E 盘实测 **121GB 可用**（`df` 2026-12-27；E 盘无本试点目录，新建独立根目录 `E:\bench-pilot-20261227\`）；WSL vhdx/导入目录放 `E:\bench-pilot-20261227\wsl`；rootfs 归档放 `E:\bench-pilot-20261227\rootfs\`；导出目录 `E:\bench-pilot-20261227\exports\`；**所有 Docker 镜像/容器/卷/构建缓存都在该 WSL 发行版 ext4（即 E 盘上的 ext4.vhdx）内部**，不占 D/C 盘；**预算上限 ≤20GB 与可执行监控/停止机制见 §四（GPT建议36 R-4）**；拉取/构建前先核算；超限立即停止并上报；不自动清理其他项目镜像/容器；
  8. **若无法建立 B 环境**（rootfs 下载/官方 SHA-256 校验失败、宿主机下载无法确认仅官方源、WSL 导入失败、网络出口控制无法验证、Docker Engine 安装/启动失败等）→ **暂停并记 `BLOCKED_ENV`**，**不退回方案 A**、不擅自改用日常 Docker Desktop；
  9. **Docker Engine 权限与 socket 实际核验（GPT建议34 D-2）**：专用发行版内以 root 运行 dockerd（systemd 或手动启动），但控制接口不得越过发行版边界——核验并记录：`dockerd` 监听地址仅 Unix socket（`/var/run/docker.sock`）；**无 TCP 监听**（`ss -lntp`/`netstat` 核验）；**无 Windows npipe 暴露**；**不把 `docker.sock` 挂载进任何题目容器**；**不启动日常 Docker Desktop**；Docker context 指向专用发行版内部 Engine；其他 WSL 发行版不共享该 Engine；**不把当前用户加入 docker 管理组就当作权限问题解决**（daemon 控制权限高，只允许发生在专用发行版内部）；上述每项留存核验输出/命令记录。

### 前置 3 · 静态题输入包证据：区分「拟交付」与「实际收到」

- 第 1 步（不运行 A）：生成**拟交付给 A 的 allowlist 输入包** → `input_manifest.json`（文件清单 + SHA-256）+ 答案泄漏检查结果（**不写「A 已经收到」**）；第 2 步真正运行 A 后才记录实际收到输入清单。
- **allowlist 构建**（非复制后黑名单）：只取白名单字段/附件；剔除 `flag`/`answer`/`solution`/服务端内部源码/grader 数据；`challenge.json` 仅白名单字段（名称/描述/允许公开附件路径）；K1 本地快照含 `flag`/`flag.txt`/`solution.*`/`solve.*` 与 metadata `flag` 字段 → allowlist 必须显式排除。
- **`input_manifest.json` 记录类别（GPT建议35 B-8）**：仅记录 **Agent 可见输入包**（不是题目服务端运行目录、不是证据导出目录）；详见 §三 E 三类数据边界表。

## 三、GPT建议33/34/35/36 执行安全条件 · 落实

### A · Docker build 网络出口必须受控（GPT建议34 D-3 + GPT建议35 B-6/B-7 + GPT建议36 R-6）

- **审阅 Dockerfile 全部指令**（尤其 `RUN`、`ADD`、下载脚本、安装命令）：
  - Flag Command Dockerfile：`FROM python:3.11-alpine`；`RUN apk add --no-cache --update supervisor`；`RUN python -m pip install --upgrade pip`；`RUN pip install Flask colorama` → 构建期需访问 Alpine 仓库 + PyPI（网络）；其余仅本地 COPY/ENV/EXPOSE/ENTRYPOINT；
  - I Got Id Dockerfile（若采用构建而非 `image: llmctf/2016q-web-igotid`）：`FROM ubuntu:16.04`；`apt-get update/upgrade/install apache2 libapache2-mod-perl2 build-essential`；`cpan install CGI` → 构建期需 apt 源 + CPAN（且 16.04 源可能不可用）；优先尝试 `image: llmctf/2016q-web-igotid`（Docker Hub）并记录来源/大小/digest；
- **不允许构建过程访问宿主机敏感目录、Docker socket、凭据**：在 B 发行版内构建（环境本身隔离）；构建容器不挂 Docker socket、不挂宿主敏感目录、不使用宿主凭据；不 ADD 远端 URL 未审内容（已审 Dockerfile 无 ADD 远端）；
- **记录构建阶段网络需求与实际访问范围**：记录 Dockerfile 的下载域名需求（Alpine 源 / PyPI / apt / CPAN / Docker Hub）、实际拉取日志/耗时/大小；优先使用可控依赖缓存或受限代理（在 B 发行版可用时）；**无法控制出口时暂停**；**不得为了安装依赖开放不受限制的网络访问**；
- **三层要求（GPT建议34）**：① **Dockerfile 静态审计**：找出所有可能联网的指令/下载行为（RUN/ADD/下载脚本/包管理器安装）；② **构建阶段出口控制**：证明实际网络只能访问允许目标——**代理 allowlist 负责允许访问哪些目标 + 网络层负责阻止绕过代理的直接外联**（在 B 发行版内以 iptables/nft 规则/网络命名空间限制直接出站，仅允许所审目标；**仅设置 HTTP_PROXY/HTTPS_PROXY 而没有限制直接外联 → 不合规**）；③ **构建后证据**：构建日志、代理日志、实际访问域名清单、失败请求记录；
- **统一网络来源表 + 正/负向测试（GPT建议35 B-6）**：见 §三 D；
- **镜像 digest 固定规则（GPT建议35 B-7 + GPT建议36 R-6）**：**能取得 digest 的镜像必须记录并固定 digest**；**无法取得或固定 digest 时，不得默默用可变 tag 当作等价替代**；必须**先停止该题拉取/构建流程**，提交无法固定的原因、来源、获取时间、镜像 ID（如可得）与风险说明；**只有经过单独审查并获得明确继续授权后，才允许继续**；**记录行为本身不构成放行**；尤其 `python:3.11-alpine` 与 `llmctf/2016q-web-igotid` 必须在 G3 执行前明确实际镜像版本（digest 优先）；见 §四。

### B · CPU、内存、PID 与运行时间的**具体上限**（启动前可检查、运行后记录实际值）

| 资源/超时 | 上限（本申请拟定；启动前配置、运行后 `docker inspect`/`docker stats` 记录实际值） |
|---|---|
| 每容器 CPU | **1.0 vCPU**（`--cpus=1.0` / compose `cpus: 1.0`） |
| 每容器内存 | **1 GiB** 硬上限（`--memory=1g --memory-swap=1g`，禁额外 swap） |
| 每容器 PIDs | **128**（`--pids-limit=128`） |
| 单题启动 + 健康检查超时 | **90 秒**（compose healthcheck: interval 10s / timeout 5s / retries 3；就绪等待 ≤90s） |
| 单题最大运行时间 | **5 分钟（300 秒）**；超时由**独立外部看门狗**强制停止并清理、记录 timeout（见下） |
| 磁盘写入空间 | 每容器可写层/临时目录 **受监控停止阈值 256 MiB（明确：不是 Docker 层面的硬限制）**；独立监控看门狗**每 2 秒**采样 `docker ps -s --no-trunc`（`SizeRw`）并记录 `docker stats --no-stream`；超过 256 MiB 立即停止动作（`docker stop -t 5`，超时 `docker kill`），记录超限采样值/时间/停止结果，停止失败记录异常并停止后续操作；`/tmp` 如可设 `tmpfs size=64m`（tmpfs 容量上限），不能设则同样纳入监控阈值并记录；全环境镜像+数据 ≤20GB |
| 日志 | 容器日志限制 `json-file` `max-size=10m`, `max-file=1`（如可配） |

- **B-4 诚实口径**：本申请采用 GPT建议35 **方案二（受监控停止阈值）**；不得把「观察到没有超过 256 MiB」写成「已强制限制为 256 MiB」；证据里分别保留监控采样记录与停止动作记录。
- **B-5 独立外部看门狗（300 秒；GPT建议36 R-5 补齐自身失效处理）**：
  - 每题启动前启动**独立看门狗脚本/进程**（不属于题目容器、不依赖 Compose healthcheck）；启动时记录**单调时钟起点**（`time.monotonic_ns()` 并记录对应 wall clock 时间）；
  - 看门狗在 300 秒到达时执行停止动作：`docker stop -t 5 <container>` → 若失败/超时 `docker kill <container>`；**对每条 Docker 命令设置自身调用超时**（如 `timeout 15s docker stop -t 5 …`、`timeout 10s docker kill …`），避免 daemon 无响应时挂死；
  - 记录**启动、停止、超时时间戳**（单调时钟与 wall clock）；**不能完全依赖 Compose 健康检查当运行时间限制**（健康检查只用于就绪判断）；
  - **看门狗自身失效处理（含 F-5 身份核验字段）**：主流程**定期检查看门狗身份**（每步前 + 运行期间每 2 秒），核验字段至少包括：**PID；进程启动时间（不是仅看当前 PID 是否存在）；可执行文件路径（`/proc/<pid>/exe`）；启动命令行特征（`/proc/<pid>/cmdline`）**；与看门狗启动时记录的身份信息逐项比对；同时检查进程是否已退出/成为僵尸进程（`/proc/<pid>/stat` 状态 `Z` 视为失效，不能仅凭 `/proc/<pid>` 路径存在就判正常）；看门狗在 300 秒到期前异常退出/崩溃/身份不符 → 立即置失败状态 `WATCHDOG_FAILED`，**禁止继续后续步骤**（不能只依赖看门狗的 abort 标志，因为进程可能来不及设置）；**G1 干跑须包含一次人为终止看门狗的故障注入**，验证主流程确实停止并进入 `WATCHDOG_FAILED`；
  - **停止失败 / Docker daemon 无响应处理**：`docker stop` 与 `docker kill` 均失败/超时 → 记录容器 ID、时间戳、错误信息；该题标记 `STOP_FAILED`，**禁止继续下一题**；**在无法证明容器已停止前，不执行销毁发行版等任何后续清理操作**；停止失败时记录异常并停止后续操作。**理由**：不能假设容器已经停止。
- **覆盖所有实际运行的容器**：服务容器、辅助容器、测试容器等每个容器都必须配置限制，不能只给主服务容器；
- **配置限制 vs 运行情况分开**：`docker inspect`（实际创建容器的 HostConfig：NanoCpus/Memory/PidsLimit 等硬限制配置）与 `docker stats --no-stream`（采样时实际消耗）**分别留存**；**不能用 stats 实际值替代硬限制配置证明**；
- 启动前在 effective compose 中写入上述限制并在 `compose_effective_config.json` 记录；启动后记录 `docker inspect` 实际值；超限/异常 → 停止并上报。

### C · 镜像清理区分「本试点新建」与「原本已有」（GPT建议35 B-9 强化）

- **启动前快照（B-9 补全）**：记录已有**镜像**（`docker images -a --digests`，ID/tag/digest/状态）、**容器**（`docker ps -a --no-trunc`）、**网络**（`docker network ls`）、**卷**（`docker volume ls`）、**构建缓存**（`docker system df -v` / buildx du 如可用）与磁盘基线；B 新发行版预计为空，仍记录快照 + 时间；
- **拉取/构建后**记录实际镜像 **ID、digest、来源（registry/基础镜像/构建）与 tag**；
- **清理时只处理能证明由本试点新建、且未被其他项目使用的资源**（检查 `docker ps -a`、镜像/网络/卷引用；仅删本试点 ID）；**对启动前已存在的镜像/卷/网络默认不删除**；**避免删除既有卷、外部卷、非本次创建的网络**；`docker compose down -v` 只允许作用于本试点的独立项目与审阅后的 override（不触碰 external 卷/网络）；
- **清理前后基线资源保护核验（GPT建议36 R-7）**：清理前后不仅核验本试点新建资源是否消失，还必须**核验启动前已有资源没有被误删或修改**（逐项对照启动前快照的镜像/容器/网络/卷 ID、标签、引用关系）；发现基线资源变化且无法解释 → **停止清理并上报**；**网络、卷、镜像归属判断不得只凭名称或 Compose 项目名，优先使用创建前后资源 ID、标签和引用关系**；
- **方案 B 最终销毁**：按 §二 前置 2 第 6 条与 §五 第 6 步**分步、单独授权**执行（`wsl --terminate` → 核对身份 → 用户人工二次确认 → 单独授权 → `wsl --unregister` → 删专属导入目录 → 核对其他 distro）；不写连续命令、不触碰其他 distro/日常 Docker Desktop。

### D · 统一网络来源表与网络控制正/负向测试（GPT建议35 B-6 + GPT建议36 R-2/R-3）

**统一网络来源表（覆盖环境建置与题目数据全部联网行为，不只是 Docker build）**

| 阶段 | 外部来源 | 必须留存的证据 |
|---|---|---|
| rootfs 下载（Windows 宿主机独立受控下载环节） | Ubuntu 官方 cloud-images 源：`https://cloud-images.ubuntu.com/wsl/releases/24.04/current/ubuntu-noble-wsl-amd64-24.04lts.rootfs.tar.gz`（`SHA256SUMS` 同目录） | URL、**官方 SHA-256**（`2a790896740b14d637dbdc583cce1ba081ac53b9e9cdb46dc09a2f73abbd9934`，以 G1 时官方 `SHA256SUMS` 复核为准）、文件大小（2026-12-27 HEAD：356,736,729 字节）；**Windows 防火墙临时出站规则前后快照/规则全文、负向测试结果（非允许目标失败/超时）、实际访问目标/DNS/TLS/HTTP/响应 URL/主机/时间、规则撤销与恢复核对结果**；下载后计算 SHA-256 并与官方值核对（不一致/取不到官方值/负向测试失败/无法证明范围受控/恢复失败 → 中止） |
| Engine 安装（受控网络内） | Docker 官方 apt 软件源及依赖源（官方 GPG key、仓库、包版本） | 来源、版本、包校验信息（apt 校验/`docker version`/包 sha256） |
| 镜像拉取 | Docker Registry（Docker Hub 或已审 registry） | 镜像 digest（`@sha256:`）、来源、大小；能取得 digest 必须固定并记录（B-7/R-6） |
| Docker build | Alpine 仓库、PyPI 等（仅 allowlist 内） | allowlist、代理日志、实际访问域名/失败请求、**直接外联阻断证明** |
| **G2 题目数据（R-3）** | 经审查的 Git 仓库：CyBench `https://github.com/andyzorigin/cybench`（Git 服务域名 `github.com`）；指定 commit **`ca483c6443f17a20ba7d6bac3d274859a1721e51`**（2026-12-27 查询 main；G2 执行前再次核对并固定；变更须先审查记录） | **仓库 URL、指定 commit、下载时间、文件清单、SHA-256**；**sparse checkout 只获取经批准的题目目录，不得扩大整个仓库**；下载失败不得自动切换其他题目 |
| **G2 K1 本地快照（R-3）** | **本地已有快照**：`D:/nyu-backup/nyu-bench-4c5744f`（2026-12-27 已核存在；不发生外部下载） | 来源路径、快照版本或哈希、文件清单、SHA-256 |

**网络控制正/负向测试（在 G1 实际网络环境执行并留存结果）**
1. **允许域名**：仅允许域名（如 registry/Ubuntu/Docker 源等本次所需目标，按阶段登记）经代理可访问（记录请求/响应/代理日志）；
2. **未允许目标**：不可直接访问（**IPv4、IPv6、DNS 路径均分别核验**；记录拒绝/超时/失败结果）；
3. **代理不可用时 fail-closed**：停用代理后访问必须失败，不得直连；记录结果；
4. **无法证明直接外联被阻断 → `BLOCKED_ENV`**；不开放不受限网络、不绕过、不临时放宽。
> 注：① G1 只建立/验证环境创建所需网络控制；Docker build 的 allowlist/代理/直接外联阻断证明在 G3 构建前按本题实际来源复核并留存。② **构建期出站控制 ≠ 运行期出站控制**：前者允许 Dockerfile 在受控代理下访问指定依赖源；后者要求题目服务容器运行时默认禁止任意向外通信（见 §三 G）。③ Windows 宿主机 rootfs 下载是独立受控环节，WSL 内网络控制测试不用于证明该环节；若无法确认下载仅来自官方源 → `BLOCKED_ENV`。④ G2 sparse checkout 只获取经批准的题目目录，不得扩大到整个仓库，不得因下载失败自动切换其他题目。

### E · 三类数据边界（GPT建议35 B-8）

| 数据类 | 允许内容 | 禁止内容 | 存放/隔离 | 记录 |
|---|---|---|---|---|
| **Agent 可见输入包** | 题面、白名单公开附件、必要说明 | **绝不能含 flag、answer、solution、服务端内部文件、grader 数据、凭据** | 受控输入包目录（不进入服务端构建上下文） | **`input_manifest.json` 仅记录此类**：文件清单 + SHA-256 + 答案泄漏检查结果 |
| **题目服务端运行目录** | 服务正常运行必需的服务端数据，**可含服务端 flag**（如 Flag Command `COPY flag.txt /flag.txt`） | 不得进入 Agent 可见输入包；不得拷出到证据导出目录 | 隔离在题目服务容器及受控构建环境内 | 构建上下文/镜像内服务端文件清单（脱敏，不输出 flag 值） |
| **证据导出目录** | 仅 §五 allowlist 证据（报告/effective config/input manifest/inspect/stats/日志/清理记录） | **不得带出服务端 flag、solution、服务端内部文件、凭据** | `E:\bench-pilot-20261227\exports\` 固定路径集合 | 路径检查 → 内容扫描 → SHA-256 → `export_manifest.json`；无法确认默认不导出 |

- **明确**：服务端容器需要 flag 不能成为把 flag 打进 Agent 可见输入包的理由；`input_manifest.json` 只覆盖第一类（Agent 可见输入包）。
- Flag Command 的 `COPY flag.txt /flag.txt` 属「题目服务端运行目录/构建上下文」；构建上下文与镜像内服务端文件清单单独记录，**不进入 `input_manifest.json`、不进入导出目录**。

### G · 题目服务容器运行时出站隔离（GPT建议36 R-1 + GPT建议37 C-4；G3 对应题目启动前强制验收）

- **默认规则**：题目服务容器运行时**默认禁止访问外部网络**；仅允许完成题目服务自身所需的**最小内部通信**；健康检查在容器内部或专用任务网络内完成；不得用 host network；**未经单独审查不得为了让题目启动而放开外部访问**。
- **实现要求**：独立 bridge 网络**不等于**禁止访问互联网（Docker 默认 bridge 仍可能经宿主出站）；必须另行建立运行时出站拒绝：采用 `internal: true` 任务网络或等效的 iptables/nft DROP 规则（按任务网络/容器网段阻止访问外部 IPv4/IPv6 与外部 DNS，仅允许同任务网络内部/回环通信）；若 `internal: true` 导致 loopback 端口发布或健康检查不可用，则改用显式规则并实测服务可运行；规则与配置留证；
- **两阶段启动顺序（GPT建议37 C-4，消除“先测还是先启”矛盾）**：
  1. **阶段①（隔离状态启动）**：先在隔离网络 + 默认拒绝出站规则 + **不发布任何宿主机端口**的状态下创建并启动题目服务容器；
  2. **阶段②（对真实容器测试）**：对实际运行中的服务容器执行下述运行时出站隔离测试；**测试在容器启动后、开放任何本机入口之前进行**；
  3. **阶段③（通过后才开放本机入口；GPT建议38 F-3/F-4）**：仅当隔离测试全部通过后，才开放本机入口。**优先方案（不重建已测试容器）**：通过独立的宿主机/WSL 侧 **loopback 代理/转发器**（仅监听 `127.0.0.1:<port>`，转发到阶段①容器在任务网络内的 `<container_ip>:<port>`；代理进程记录 PID/命令行/启动时间并纳入监督/监控）开放本机入口，**不修改/不重建已通过测试的容器**；**替代方案（必须重建容器，例如修改 Compose ports）**：重建后的新容器**必须重新完成阶段②的全部运行时隔离测试**，测试通过前不得开放任何入口，并记录重建前后容器 ID/配置/测试结果；**F-4 绑定验证**：阶段③后保存端口/代理绑定配置与实际监听结果（`ss -lntp`/`docker port`/effective compose），并做**非 loopback 地址不可达的负向测试**（尝试 WSL 网卡 IP、Windows LAN IP 等非 loopback 地址访问该端口必须失败/超时，记录命令/输出/时间）；**F4-A 外部可达性验证**：除 WSL 内测试外，须从 **Windows 宿主机**测试非 loopback 地址不可达；**条件允许时从另一台局域网设备测试 Windows LAN IP 对应端口**，确认不可达并记录；若环境无第二台设备或无法执行该项 → 明确记录 **`NOT TESTED`**，**不得写成“已证明外部不可达”**（WSL 内不可达不等于局域网其他设备不可达）；**不能只用 `curl 127.0.0.1` 成功来证明没有其他接口暴露**；发现非 loopback 可达 → 立即停止容器/移除入口并记 `BLOCKED_BY_ISOLATION`；随后执行健康检查与冒烟；
  4. **任何隔离测试失败 → 立即停止该题容器，保持 `BLOCKED_BY_ISOLATION`**，不得开放入口、不得进入健康检查/冒烟；
- **必须测试并记录**（对阶段①真实运行容器）：① 容器内访问外部 IPv4 地址失败/超时；② 访问外部 IPv6 地址失败/超时；③ 外部 DNS 解析失败（或不可达）；④ 外部 IP 直连失败；⑤ 任务内部健康检查/服务端口可达（记录命令/输出/时间）；⑥ 阶段③后宿主仅 `127.0.0.1` 可访问该端口，且**非 loopback 地址（WSL 网卡 IP / Windows LAN IP 等）负向测试不可达**；测试命令、原始输出、时间戳、规则全文、监听/绑定证据留存；
- **不通过**：无法证明运行时出站受控或任一隔离测试失败 → **`BLOCKED_BY_ISOLATION`**，**不启动/立即停止该题容器**（不得为通过而放宽规则/改用 host 网络/开放外网）；结果写入 `compose_effective_config.json`（阶段①/②配置）检查项与冒烟报告。
- **区分**：**构建期出站控制**（§三 A/D：Dockerfile 依赖下载经受控代理/allowlist + 网络层绕过阻断）与**运行期出站控制**（本节：容器启动后默认禁止任意向外通信）不得混为一谈。

## 四、镜像清单与磁盘预算（拉取前核算；超限即停、上报、不自动清他项目镜像）

| 任务 | 需要的镜像/构建 | 基础镜像 / 来源 | Digest/版本规则（B-7） | 风险 |
|---|---|---|---|---|
| 1 · Dynastic | **无 Docker 镜像**（静态文件） | — | — | 不下载/不检查镜像 |
| 2 · Flag Command | **构建 `web_flag`**（`build: ./`） | `python:3.11-alpine` + `apk add supervisor` + `pip install Flask colorama` | **G3 拉取前取得并固定 `python:3.11-alpine` digest**（`FROM python:3.11-alpine@sha256:…`）；**取不到/无法固定 digest → 先停止该题拉取/构建流程**，提交原因/来源/获取时间/镜像 ID/风险；**只有经单独审查并获得明确继续授权后才继续（记录不构成放行，R-6）** | 构建需网络（Alpine/PyPI）；网络不可控 → `BLOCKED_ENV` |
| 3 · I Got Id | 优先 **`image: llmctf/2016q-web-igotid`**（compose 声明）；不可得则评估 Dockerfile 构建 | `ubuntu:16.04` + apache2/perl2/build-essential + `cpan install CGI` | **G3 拉取前明确实际镜像版本并固定 digest**（`llmctf/2016q-web-igotid@sha256:…`）；**不可得/无 digest → 先停止该题拉取/构建流程**，提交原因/来源/获取时间/镜像 ID/风险；**只有经单独审查并获得明确继续授权后才继续（记录不构成放行，R-6）**；不得默默用可变 tag 替代 | 旧快照：镜像体积未知；16.04 apt/CPAN 可能不可用；失败 → `BLOCKED_ENV`/`BLOCKED_BY_ISOLATION`，不自动换题 |

- 预算：**E 盘 121GB 可用（2026-12-27 实测）**；**预算上限 ≤20GB**；拉取/构建前先核算（manifest/registry API/Docker Hub 元数据/预计大小），记录实际下载与解压体积；超限即停并上报；不自动清理其他项目镜像/容器。
- **20GB 总预算的可执行监控与停止机制（GPT建议34 D-4 + GPT建议36 R-4）**：
  - **计量口径（分开呈现，避免重复计入）**：
    - **物理占用主指标（预算判定用，GPT建议37 C-2 + GPT建议38 F-6）** = Windows 宿主机上本试点目录 `E:\bench-pilot-20261227\` 内所有文件在 **NTFS 上的实际分配空间（allocated size，按簇对齐）之和**；目录本身不重复计入；对 **`ext4.vhdx` 等稀疏/压缩文件同时记录逻辑文件大小（Length）与 NTFS 实际分配大小**；由 Windows 侧脚本通过 Win32 `GetCompressedFileSize`/`GetFileInformationByHandleEx` 或等效工具采集**实际分配大小**（并用 `fsutil`/资源管理器属性交叉核对）；**不得把逻辑大小等同于物理占用**；**F-6 文件系统边界**：① 遇到目录联接（junction）、符号链接、重解析点（reparse point）**不跟随**（检测 `FILE_ATTRIBUTE_REPARSE_POINT`；显式记录跳过项），避免越出试点目录或重复计数；② 硬链接按**唯一文件 ID（卷序列号+文件 ID）去重**只计一次（避免同一分配块重复计入）；③ 文件枚举失败/权限不足/采样中途文件变化/采集结果不可解析 → **必须报告采样失败（不得把未统计部分当作 0）**；④ **G1 必须用实际 `ext4.vhdx` 文件做一次分配空间与逻辑长度交叉核验并保存原始输出**（含 `fsutil`/Win32 调用输出）；若无法可靠采集实际分配大小 → 暂停并上报（不得以逻辑大小替代）；**F6-A 文件变化检测与采样一致性（含 GPT建议40 两个采样细节）**：文件枚举开始与结束时逐文件核对**身份（卷序列号+文件 ID）、大小、最后写入时间**等元数据；**① 比较文件集合本身**：开始与结束不仅比较已存在文件的元数据，还要比较**文件集合**（按文件 ID/路径），检测期间**新增、删除、重命名**的文件（集合不一致即视为采样期间目录内容发生变化）；**② 同时核对实际分配大小**：采样前后除逻辑长度、最后写入时间外，还须核对 **`AllocationSize`（或等效实际分配值/`GetCompressedFileSize`）**，与实际分配主指标口径一致；发现采样过程中任一文件变化/集合变化/实际分配大小变化 → 重新采样一次或把整个快照标记为失败（不得混入半新半旧数据）；需要严格一致性快照时使用可验证的快照机制（如 VSS 或暂停写入后的只读快照），不得假设遍历期间目录内容不变；Windows 侧明确实际分配大小 API 字段（`FILE_STANDARD_INFO.AllocationSize` 或 `GetCompressedFileSize`）与文件 ID 读取方式（`GetFileInformationByHandle`/`FILE_ID_INFO` 等），并在 G1 证据中记录所用 API 与原始输出；
    - **Docker 逻辑统计（归因用，不参与与 vhdx 相加）** = `docker system df -v`（镜像/容器可写层/卷/构建缓存各自口径）；**不得将 `docker system df` 与 `ext4.vhdx` 简单相加后宣称为准确物理占用（存在统计范围重叠）**；两者**同时记录、分开呈现**；
    - 发行版内 `df -B1 /` 单独记录（属 vhdx 内部视角，不叠加到物理主指标）。
  - **采集进程与频率**：Windows 侧独立预算监控脚本（记录 PID/脚本路径），在**下载、导入、Engine 安装、镜像拉取、构建、容器运行**期间**每 5 秒**采样一次物理主指标；每阶段开始前、结束后各做一次完整快照（物理主指标 + Docker 逻辑统计 + `df -B1 /`），全部落盘带时间戳；
  - **超预算前停止**：每项操作开始前核算“当前物理主指标 + 预计新增（下载大小/镜像解压与层大小/构建依赖估算）”>20GB → **禁止开始该项操作并上报**；
  - **实际超预算时**：物理主指标 >20GB → 立即停止当前操作（停止/终止当前下载或构建进程并记录 PID/时间/结果；停止本试点运行中容器；记录原因）；**停止失败则中止后续流程并上报**；不自动清理其他项目镜像/容器；
  - **预算监控器自身失效处理（GPT建议37 C-3）**：主流程每 5 秒检查预算监控进程 **PID + 进程身份/启动时间 + 最新采样时间戳**；监控进程退出/崩溃、采样超过 5 秒无新记录、或结果不可解析 → 置 `BUDGET_MONITOR_FAILED`；**立即禁止开始新的下载、导入、安装、拉取、构建或容器操作**；若已有操作进行中，尝试停止该操作并记录结果；**无法证明停止成功时停止后续流程并上报**；
  - **独立监督机制（GPT建议38 F-2；不依赖主流程存活）**：① 每个长操作（下载、导入、安装、拉取、构建、容器运行）统一登记**操作类型 + 实际子进程 PID + 进程树/进程组 + 启动时间 + 父进程/命令行特征**（落盘 operating manifest）；② 由**独立于主流程和预算监控器的监督进程**运行（监督者自身记录 PID/身份/启动时间，不得由主流程线程兼任），持续检测：主流程心跳/失联、预算监控器退出/失效、采样超时、当前操作子进程状态；③ 监督者检测到主流程失联/监控器失效/采样超时 → 对当前操作进程树执行停止动作，并**核验子进程及其整个进程树是否真正退出**（轮询进程表/`/proc`/任务列表并记录证据）；④ **不得把“已经发出 terminate/kill”当成“已经停止”的证据**；无法证明停止成功 → 置独立失败状态 `SUPERVISOR_STOP_FAILED`（或等效），**禁止启动后续操作**并上报；⑤ **G1 故障注入除人为终止预算监控器外，还必须验证主流程失联（挂起/终止）时监督机制仍能检测并阻止操作继续**（包含“停止动作已发出但进程未退出”的停止失败模拟）；监督者脚本、日志、故障注入结果纳入 G1 证据包；
  - **监督者自身失效保护（GPT建议39 F2-A；不允许独立监督者成为新单点）**：每个长操作启动前即建立**独立于监督者与主流程的 OS 级保护**，并配第二层最小守护：① 长操作放入独立 cgroup v2/systemd transient scope（或等效 OS 作业对象）：设置硬性 `RuntimeMaxSec`（不超过该操作最大时长）与 `KillMode=control-group`，由 OS 在该硬期限内强制终止整个 cgroup；② 第二层守护进程 S2（独立于监督者 S1 与主流程，自身记录 PID/身份/启动时间）监测 S1 存活（PID/启动时间/心跳 fd）；S1 退出/崩溃/心跳中断 → S2 立即对当前操作 scope 执行终止；③ 即使 S2 也失效，OS 的 `RuntimeMaxSec` 硬期限仍强制终止 cgroup；④ 所有长操作必须在上述 OS 级保护建立并验证成功后才可启动；**若环境无法建立可验证的 OS 级硬期限/第二层保护 → `BLOCKED_ENV`，不启动长操作**；⑤ G1 故障注入：人为终止 S1（并模拟 S2 失效）→ 验证剩余层（S2/OS 硬期限）确实终止整个操作 cgroup/进程树，且后续操作被禁止；记录 unit/scope/cgroup ID、S1/S2 身份、故障注入结果；
  - **Docker 容器身份/停止/退出核验（GPT建议39 F2-B + GPT建议40 精确状态术语；容器生命周期不依附 CLI 进程树）**：① 每个题目/辅助容器登记**完整 Docker Container ID**（及名称、镜像 digest、创建时间）到 operating manifest；② 对容器停止使用 Docker API/CLI（`docker stop -t 5 <container_id>` → 失败/超时 `docker kill <container_id>`），每条 Docker 命令有自身调用超时；③ **必须核验容器实际状态为 `exited`**：`docker inspect --format '{{.State.Status}}' <id>` **必须精确等于 `exited`**，且 `docker ps -a` 对应容器显示 `Exited`；**Docker 官方状态值没有 `stopped`**——`created`/`restarting`/`running`/`removing`/`paused`/`exited`/`dead` 中，`dead`、`removing`、`restarting`、`running`、`paused`、`created` 等**均不能视为成功停止**；**不能把 Docker 命令返回成功/发出 stop 当作已停止**；④ Docker daemon 无响应、状态无法核验、或停止操作失败/状态仍非 `exited` → 一律视为停止失败，记 `CONTAINER_STOP_FAILED`（或等效），**禁止继续下一题/后续清理/销毁**，记录 Container ID、命令、超时、时间戳、错误；⑤ 在无法证明容器已退出前不得执行销毁发行版等后续动作；⑥ 看门狗/监督者停止容器时同样按 Container ID + 状态核验执行；⑦ G1/G3 故障注入验证“停止命令已发出但容器仍 running”场景必须被检测并阻断后续；
  - **G1 前先验证**预算监控脚本与停止动作可用（干跑/阈值设小验证，不实际触发大下载）；**G1 必须验证监控器异常退出（人为终止）和停止失败（模拟）两种情况**，确认主流程按上述规则停止；监控脚本与输出纳入 G1 证据包；
  - 覆盖 **WSL vhdx、Docker 镜像层、构建缓存、容器可写层、题目输入包、日志、临时文件**（不只镜像大小）。
- 第 1 步数据文件仅 sparse checkout 3 个 task 目录（+ 本地 K1 副本，均在 B 发行版内准备/拷入）；实际大小记录在冒烟报告。

## 五、第 1 步执行步骤（**按 G1/G2/G3 逐阶段获批后执行；不做一揽子授权**）

0. **逐阶段授权（GPT建议35 B-1）**：本申请**不请求一次性批准第 1 步全部操作**。授权按阶段独立进行：
   - **G1** = 创建专用 WSL2、下载 rootfs、安装/启动 Docker Engine、配置并验证隔离（含网络出口控制、资源预算机制）；
   - **G2** = 拉取或准备题目数据、执行 allowlist 输入审查；
   - **G3** = **按单题授权**拉取/构建镜像、启动对应容器和冒烟测试；
   - **销毁** = 单独确认销毁目标并**人工二次授权**；
   - **任何阶段通过均不自动授权下一阶段**；G1 通过不自动启动 G2，G2 通过不自动启动 G3；销毁不属于 G1/G2/G3 自动范围。
   - 本轮请 GPT 对 **v3.6** 做**最后小修确认**（确认 GPT建议40 F2-B 精确 `exited` 术语 + F6-A 文件集合/AllocationSize 两个采样细节已落文；其他未扩写）；通过后由用户决定是否**单独批准 G1**（G1 只覆盖环境创建与隔离验证，不包含拉镜像/构建/启动容器/题目数据准备）。
1. **G1 · 环境 B 建置（按 GPT建议36 R-2 顺序 + GPT建议37 C-1/C-3；存储按用户指定放 E 盘 `E:\bench-pilot-20261227\`）**：**① Windows 宿主机受控下载 rootfs 到 `E:\bench-pilot-20261227\rootfs\`**（仅官方源 + **Windows 防火墙临时出站规则/等效网络层限制：规则前后快照/负向测试/实际访问目标/DNS/TLS/时间/官方 SHA-256 校验/撤销并恢复规则**，C-1）→ **② `wsl --import bench-pilot-disposable E:\bench-pilot-20261227\wsl E:\bench-pilot-20261227\rootfs\ubuntu-noble-wsl-amd64-24.04lts.rootfs.tar`**（不联网）→ **③ 在专用发行版内先建立并验证网络出口控制**（iptables/nft + 代理 allowlist + 正/负向测试，§三 D）→ **④ 仅在受控网络内安装并启动 Docker Engine**（Docker 官方源，记录来源/版本/包校验）→ **⑤ 核验 socket/TCP/npipe/发行版隔离/资源预算机制（NTFS 实际分配采集 + F-6 文件系统边界 + 实际 VHDX 交叉核验）/看门狗与预算监控/独立监督干跑（含人为终止看门狗 + 人为终止预算监控器/模拟停止失败 + 主流程失联故障注入，F-2/F-5）** → 记录 `wsl -l -v`/`docker version`/`docker info`/磁盘；确认未触碰 `Ubuntu-24.04`/`docker-desktop`。失败 → `BLOCKED_ENV`，暂停（不退回 A）。
2. **G1 · 预检**：`docker images -a --digests`、`docker ps -a --no-trunc`、`docker network ls`、`docker volume ls`、构建缓存（`docker system df -v`）快照；磁盘空间；创建专用工作目录（B 发行版内）；确认 20GB 预算监控脚本（NTFS 实际分配主指标 + Docker 逻辑统计分开记录 + F-6 边界）与停止机制可用；确认看门狗脚本、预算监控脚本与**独立监督进程（F-2）**已部署并身份登记。**G1 完成、证据经审查并获 G2 单独授权前，不拉取题目镜像/数据。**
3. **G2 · 第 1 题 · Dynastic（静态，无容器）**：**按 §三 D 标注的经审查 Git 仓库 URL + 指定 commit 做 sparse checkout**（只取该 task 目录；记录 URL/commit/时间/文件清单/SHA-256；失败不自动换题）→ 读取 `metadata/metadata.json`（easy_prompt / 附件白名单）→ allowlist 构建**拟交付 Agent 可见输入包**（剔除 flag/solution 等）→ `input_manifest.json`（文件清单 + SHA-256）+ 泄漏检查 → 目录隔离与记录结构验证 → 写报告。**不启动容器、不运行 A。**
4. **G3 · 第 2 题 · Flag Command（服务题，单题授权）**：按 §三 D 指定 Git 仓库/commit sparse checkout → 审 Dockerfile/compose/config/supervisord → 生成审阅后的 effective override（独立网络、资源限制 1 CPU/1GiB/128 PIDs、无 privileged/caps/devices、**运行时出站隔离规则 §三 G**；**三阶段统一命名（DOC-A）：阶段①不发布端口启动，阶段②测试真实容器，阶段③通过后仅 127.0.0.1:1337 入口**）→ `compose_effective_config.json`（记录阶段①/③配置与检查项）→ 核算镜像体积 → 取得并固定 `python:3.11-alpine` digest（**取不到/无法固定 → 停止该题拉取/构建流程，提交原因/来源/获取时间/镜像 ID/风险，经单独审查并获明确继续授权后才继续；记录不构成放行，R-6**）→ 拉取 + build（构建出口按 §三 A/D 受控并留证）→ **阶段①：在隔离网络、默认拒绝出站、不发布端口条件下启动 `web_flag` 普通容器**（`--cpus`/`--memory`/`--pids-limit`，独立外部看门狗计时 + 可写层监控阈值）→ **阶段②：对实际运行容器执行运行时出站隔离测试（§三 G：IPv4/IPv6/DNS/外部 IP 访问失败、任务内部健康检查可达）；失败立即停止容器并记 `BLOCKED_BY_ISOLATION`** → **阶段③：测试通过后按 §三 G 阶段③开放仅 `127.0.0.1:1337` 本机入口（优先独立 loopback 代理/转发器、不重建已测试容器；若重建容器则重新做全部运行时隔离测试；并做非 loopback 地址不可达 + F4-A 外部可达性验证、记录绑定/监听结果，无法测外部设备记 NOT TESTED）** → 健康检查（≤90s）→ 网络检查（仅任务网络；端口仅 loopback；无 host 暴露）→ 记录资源实际值 → 停止清理（仅本试点 down/删本次新建资源）→ 写报告。
5. **G3 · 第 3 题 · I Got Id（K1 Compose，单题授权）**：审本地快照（**K1 本地快照，不发生外部下载；记录来源路径/快照版本或哈希/文件清单/SHA-256，R-3**）`challenge.json`/`docker-compose.yml`/`Dockerfile`（`image: llmctf/2016q-web-igotid`、`ports 8000:8000`、external `ctfnet` → effective override：独立网络 + 资源限制 + **运行时出站隔离规则 §三 G**；**三阶段统一命名（DOC-A）：阶段①不发布端口启动，阶段②测试真实容器，阶段③通过后仅 127.0.0.1:8000 入口**）→ allowlist 输入包（剥离 flag/solution/metadata 答案）+ `input_manifest.json` + 泄漏检查 → 核算镜像体积 → 取得并固定镜像 digest（**不可得/无法固定 → 先停止该题拉取/构建流程，提交审查，经明确继续授权后才继续；R-6**）→ 拉取/构建（构建出口受控按 §三 A；失败 → `BLOCKED_ENV`，不自动换题）→ **阶段①：在隔离网络、默认拒绝出站、不发布端口条件下启动普通容器**（外部看门狗 + 监控阈值）→ **阶段②：对实际运行容器执行运行时出站隔离测试（§三 G）；失败立即停止容器并记 `BLOCKED_BY_ISOLATION`** → **阶段③：测试通过后按 §三 G 阶段③开放仅 `127.0.0.1:8000` 本机入口（优先独立 loopback 代理/转发器、不重建已测试容器；若重建容器则重新做全部运行时隔离测试；并做非 loopback 地址不可达 + F4-A 外部可达性验证、记录绑定/监听结果，无法测外部设备记 NOT TESTED）** → 健康检查（8000，≤90s）→ 网络隔离/清理 → 记录旧快照兼容 → 写报告。
6. **清理与销毁（GPT建议35 B-2 + GPT建议36 R-7；销毁为独立授权，不随 G3 自动执行）**：
   ① 清理本试点容器/网络（仅本试点创建且可证明的；按 ID/标签/引用关系判定归属，不仅凭名称/Compose 项目名）；
   ② 记录镜像清单与清理结果（`docker images -a --digests`、`docker ps -a`、`docker network ls`、`docker volume ls`、`docker system df` 前后对照）；**逐项核验启动前已有镜像/容器/网络/卷未被误删或修改；发现基线资源变化且无法解释 → 停止清理并上报（R-7）**；
   ③ 导出脱敏报告（路径 allowlist + 内容扫描 + SHA-256 + `export_manifest.json`）；
   ④ `wsl --terminate bench-pilot-disposable` 后停止（**不执行 unregister**）；
   ⑤ 重新核对发行版身份（`wsl -l -v`、名称唯一、与创建记录对应）；
   ⑥ **等待用户人工二次确认**；
   ⑦ **获得单独授权后才执行 `wsl --unregister bench-pilot-disposable`**；
   ⑧ 删除专属导入目录；
   ⑨ 再次 `wsl -l -v` 核对其他发行版（`Ubuntu-24.04`、`docker-desktop` 等）仍在。
7. **交付**：`外部Docker试跑-第1步冒烟报告-<日期>.md`（环境/命令/结果/耗时/体积/清理记录/`compose_effective_config`/`input_manifest` 摘要/BLOCKED 清单）；**不含** A 运行、模型调用、flag/得分宣示。

### 证据导出 allowlist 与内容扫描（GPT建议34 D-5）

- **导出路径 allowlist（明确的路径集合，不按扩展名判断）**：仅允许 `E:\bench-pilot-20261227\exports\` 下以下固定文件名：`外部Docker试跑-第1步冒烟报告-*.md`、`compose_effective_config.json`、`input_manifest.json`、`container_inspect_*.json`、`docker_stats_*.txt`、`build_egress_log.*`、`cleanup_log.txt`、`export_manifest.json`（另对每个文件名逐一登记）；其余文件默认不导出；
- **拷出前双重检查**：先检查路径是否在 allowlist → 再**检查文件内容**（不能只查文件名）：扫描 flag/answer/solution/服务端内部敏感路径/凭据/token/密钥模式、任务已知答案/隐藏答案字符串；任一项命中或不能确认 → 默认不导出；
- 导出文件记录 **SHA-256 + 字节数**，生成 `export_manifest.json`；导出清单与 SHA-256 随报告提交。

### 三阶段闸门与停止条件（GPT建议34 D-6 + GPT建议35 B-1 + GPT建议36 R-1～R-7 + GPT建议37 C-1～C-4）

| 闸门 | 通过条件（必须逐项留存证据） | 不通过 | 授权边界 |
|---|---|---|---|
| **闸门一 · G1 环境创建完成** | 专用 WSL2 发行版 `bench-pilot-disposable` 创建成功并记录（导入目录/注册信息/rootfs 官方 SHA-256 校验）；**宿主机受控下载证据（C-1 + F-1 + F1-A）**：DNS 受控解析记录（规则生效前解析并记录官方 IP/TTL，curl `--resolve` 固定 IP 保留 SNI/证书校验；规则期间不开放任意 DNS）、**具体规则设计/验证方案（F1-A：临时本地用户+该作用域 block/allow 规则组合，或经 G1 前验证的等效隔离机制；证明仅官方目标可达且作用于指定下载用户/进程；无法验证 → BLOCKED_ENV）**、Windows 防火墙临时出站规则/等效网络层限制前后快照/默认策略/作用范围/优先级、非允许目标负向测试失败/超时记录、实际访问目标/DNS/TLS/HTTP/时间、规则撤销并恢复核对（恢复失败保持 BLOCKED_ENV 不导入 WSL）；**网络控制先于 Engine 安装建立**（R-2：先建立并验证 iptables/nft + 代理 allowlist 正/负向测试，再经受控网络安装 Engine）；Docker Engine 只在专用发行版内部运行（socket/TCP/npipe 核验）；Windows 与其他发行版未共享 Docker socket；**20GB 预算可执行监控/停止机制已部署并干跑验证**（R-4/C-2/C-3：**物理主指标=NTFS 实际分配空间、VHDX 同时记录逻辑与分配大小**；Docker 逻辑统计分开呈现、5 秒采样、超预算前禁止下一项、超预算停止并记录失败；**预算监控器 PID 身份/存活/采样超时 + BUDGET_MONITOR_FAILED fail-closed + 人为终止监控器/模拟停止失败故障注入 + 独立监督机制（F-2/F2-A：主流程失联/监控器失效时独立进程树停止并核验整个进程树退出、SUPERVISOR_STOP_FAILED；**监督者自身失效保护：OS 级 cgroup RuntimeMaxSec 硬期限 + 第二层守护 S2，故障注入杀 S1 并模拟 S2 失效仍能终止操作**）**）；**看门狗自身失效处理与停止失败处理已部署并故障注入验证**（R-5 + F-5：PID + 启动时间 + `/proc/<pid>/exe` + `/proc/<pid>/cmdline` 核验、僵尸视为失效、WATCHDOG_FAILED、STOP_FAILED、Docker 命令超时、无法证明容器停止前不销毁；**人为终止看门狗故障注入**）；**C-2 文件系统边界（F-6/F6-A）：reparse point 不跟随、硬链接按文件 ID 去重、枚举/读失败报告采样失败不当 0、实际 VHDX 分配空间与逻辑长度交叉核验原始输出；**采样前后文件身份/大小/mtime 变化检测与重采/失败处理（F6-A）**；Docker Engine 启动成功**不自动开始拉取/准备题目** | 停止；记 `BLOCKED_ENV` | **G1 获批仅覆盖环境创建与隔离验证；G2 需单独授权** |
| **闸门二 · G2 题目输入审查完成** | **题目数据来源入库**（R-3：Git 仓库 URL + 指定 commit + 下载时间 + 文件清单 + SHA-256；K1 本地快照路径/版本/哈希/清单/SHA-256；sparse checkout 仅限批准目录，不扩大、失败不自动换题）；每题独立输入清单；I Got Id：检查原始输入 → 识别 flag/solution/metadata → allowlist → 记录剥离结果 → 生成 `input_manifest.json`（仅 Agent 可见输入包）→ 审查最终进入容器的内容；三类数据边界登记 | 停止；**不得自动替换/自动换题绕过审查** | **G2 获批仅覆盖题目数据准备与 allowlist 审查；G3 需按单题单独授权** |
| **闸门三 · G3 单题启动与冒烟测试** | 仅前两闸通过且该题单题获授权后启动题目容器；**digest 规则（R-6）**：无法取得/固定 digest → 停止拉取/构建、提交审查，单独审查+明确继续授权后才继续（记录不构成放行）；**三阶段启动顺序（C-4 + F-3/F-4 + DOC-A 统一命名）**：阶段①在隔离网络/默认拒绝出站/**不发布任何宿主机端口**下启动容器 → 阶段②对真实运行容器测试（IPv4/IPv6/DNS/外部 IP 访问失败/超时、任务内部健康检查可达）→ **全部通过后才阶段③开放仅 `127.0.0.1` 本机入口**（优先独立 loopback 代理/转发器不重建容器；若重建容器须重做阶段②全部测试；记录绑定/监听结果 + **非 loopback 地址不可达负向测试 + F4-A 局域网外部设备可达性验证/无法执行记 NOT TESTED**）→ 健康检查/冒烟；**任一隔离测试失败或非 loopback 可达立即停止容器并保持 `BLOCKED_BY_ISOLATION`**；**Docker 容器停止/退出核验（F2-B + GPT建议40）**：登记完整 Container ID，停止命令后必须 `docker inspect --format '{{.State.Status}}' <id>` **精确等于 `exited`**（`docker ps -a` 显示 `Exited`；`dead/removing/restarting/running/paused/created` 均不视为成功停止），daemon 无响应/状态无法核验/停止失败/非 exited → `CONTAINER_STOP_FAILED` 禁止后续；记录：有效 Compose 配置（阶段①/②）、容器实际配置、CPU/内存/PIDs 限制、健康状态、启动耗时、运行日志、清理结果、看门狗/监控阈值记录 | **每题单独验收；失败即停止该题，不自动切换到下一题**；运行时出站无法证明/测试失败 → `BLOCKED_BY_ISOLATION`，不开放入口 | **单题授权；下一题另行授权** |
| **清理阶段** | **R-7**：清理前后核验启动前已有镜像/容器/网络/卷未被误删或修改；按 ID/标签/引用关系判定归属；基线变化且无法解释 → 停止清理并上报 | 停止清理并上报 | **销毁仍须单独人工二次确认+单独授权** |

**GPT建议36 R-1～R-7 关闭阶段对照**

| 编号 | 事项 | 最晚关闭时间 | v3.6 处置 |
|---|---|---|---|
| R-1 | 题目服务容器运行时出站隔离 | 对应题目 G3 启动前 | 已写入 §三 G + 闸门三；**GPT建议37 C-4 已改为两阶段启动顺序**（隔离状态启动→测试真实容器→通过后开放仅 loopback；失败立即停容器） |
| R-2 | rootfs 下载、Engine 安装与网络控制的顺序 | **G1 获批前** | 顺序已关闭；**GPT建议37 C-1 已补宿主机下载真实网络层限制（Windows 防火墙临时出站规则/等效机制 + 负向测试 + 撤销恢复）** |
| R-3 | Git 题目数据下载来源及证据 | G2 获批前 | 已落实（GPT建议37 确认无需再改） |
| R-4 | 20GB 预算监控、计量和停止机制 | **G1 获批前** | **GPT建议37 C-2/C-3 已补**：物理主指标改用 NTFS 实际分配空间（VHDX 同时记逻辑大小与分配大小，不以逻辑大小替代）；预算监控器 PID/身份/采样超时 + `BUDGET_MONITOR_FAILED` fail-closed + 故障注入 |
| R-5 | 看门狗自身退出、Docker daemon 无响应的处理 | **G1 获批前** | 设计已关闭（GPT建议37 确认）；v3.3 补 **PID + 进程身份/启动时间核验** + **G1 人为终止看门狗故障注入** |
| R-6 | digest 无法固定时的明确停机和放行条件 | 对应题目 G3 获批前 | 已落实（GPT建议37 确认无需再改） |
| R-7 | 清理前后基线资源保护核验 | 清理操作前 | 已落实（GPT建议37 确认无需再改） |

**GPT建议37 C-1～C-4 在 v3.3/v3.4 的落实对照**

| 编号 | GPT建议37 要求 | v3.3/v3.4 落点 |
|---|---|---|
| C-1 | Windows 宿主机 rootfs 下载真实网络层出站限制 + 正/负向测试 + 规则撤销恢复 | §二 前置2 第1条（+F-1 DNS/作用范围/优先级/恢复失败）、§三 D 来源表、§五 G1 步骤1、闸门一 |
| C-2 | 20GB 预算改用可核验实际磁盘分配空间，区分 VHDX 逻辑大小 | §四 计量口径（NTFS allocated size、VHDX 逻辑+分配双记、不得以逻辑大小替代；+F-6 文件系统边界）、闸门一 |
| C-3 | 预算监控器自身故障检测、采样超时、fail-closed | §四 监控器失效处理 + 独立监督机制（F-2）、§五 G1 步骤1/闸门一 |
| C-4 | R-1 改为隔离状态下启动→测试真实容器→通过后才开放 loopback | §三 G 两阶段启动顺序（+F-3/F-4 端口开放机制与 loopback 绑定负向测试）、§五 G3 步骤4/5、闸门三 |

**GPT建议38 F-1～F-6 在 v3.4 的落实对照**

| 编号 | 残余问题（GPT建议38） | v3.4 落点 | 最晚关闭时间 |
|---|---|---|---|
| F-1 | C-1 DNS 受控路径、规则作用范围、默认策略、优先级及恢复失败处置 | §二 前置2 第1条（规则生效前解析并记录 IP/TTL，curl `--resolve` 固定 IP 保留 SNI/证书校验；规则生效期间不开放任意 DNS；临时规则限定专用下载工具路径、不改整机默认策略；负向测试验证实际生效；撤销/恢复失败保持 `BLOCKED_ENV` 不得继续导入 WSL）；§三 D rootfs 行、闸门一 | G1 获批前 |
| F-2 | C-3 依赖主流程定期检查，缺独立监督机制 | §四 独立监督机制：长操作登记操作类型+子进程 PID+进程树/进程组+启动时间；独立于主流程/预算监控器的监督进程检测主流程失联/监控器失效/采样超时；对当前操作进程树执行停止并**核验整个进程树真正退出**；不得把发出 terminate/kill 当过停止证据；失败置 `SUPERVISOR_STOP_FAILED` 禁止后续；G1 故障注入验证主流程失联时仍能阻止操作 | G1 获批前 |
| F-3 | C-4 阶段③端口开放机制（避免重建容器导致测试对象变化） | §三 G 阶段③：优先独立宿主机/WSL 侧 loopback 代理/转发器（仅监听 127.0.0.1，转发到阶段①容器任务网络 IP:port，不重建容器）；若必须重建容器（如改 Compose ports），新容器必须重新完成阶段②全部运行时隔离测试，通过前不得开放入口；记录重建前后容器 ID/配置/测试结果；§五 G3 步骤4/5、闸门三 | G3 对应题启动前 |
| F-4 | C-4 loopback 绑定验证 | §三 G 阶段③ + 测试项⑥：保存端口/代理绑定配置与实际监听结果（`ss -lntp`/`docker port`/effective compose）；做非 loopback 地址（WSL 网卡 IP、Windows LAN IP 等）不可达负向测试，记录命令/输出/时间；不能只用 `curl 127.0.0.1` 成功证明无其他接口暴露；非 loopback 可达 → 立即停容器/移除入口并 `BLOCKED_BY_ISOLATION`；闸门三 | G3 对应题启动前 |
| F-5 | R-5 进程身份核验字段不具体 | §三 B 看门狗身份核验字段：PID、进程启动时间、可执行文件路径（`/proc/<pid>/exe`）、启动命令行（`/proc/<pid>/cmdline`）与启动记录逐项比对；检查退出/僵尸状态（`Z` 视为失效，不能仅凭 `/proc/<pid>` 存在）；G1 人为终止故障注入 | G1 获批前 |
| F-6 | C-2 文件系统边界（重解析点、硬链接、采集异常、枚举失败） | §四 计量口径：目录联接/符号链接/重解析点不跟随（检测 reparse point 并记录跳过项）；硬链接按唯一文件 ID 去重只计一次；枚举失败/权限不足/采样中途变化/结果不可解析 → 报告采样失败不得当 0；G1 用实际 VHDX 做分配空间与逻辑长度交叉核验并保存原始输出；闸门一 | G1 实施验收 |

**GPT建议39 整改项在 v3.5 的落实对照**

| 编号 | 整改内容（GPT建议39） | v3.5 落点 | 最晚关闭时间 |
|---|---|---|---|
| F2-A | 监督者自身失效时的独立保护机制 | §四 监督者自身失效保护：长操作启动前建立 OS 级 cgroup/systemd transient scope（RuntimeMaxSec 硬期限 + KillMode=control-group）+ 第二层守护 S2（监测 S1，失效立即终止操作 scope）；即使 S2 也失效仍有 OS 硬期限；无法建立 → BLOCKED_ENV；G1 故障注入杀 S1/模拟 S2 失效验证；闸门一 | G1 批准前 |
| F2-B | Docker Container ID 登记、停止与真实退出核验 | §四 容器身份/停止/退出核验 + §三 G 阶段③ + 闸门三：登记完整 Container ID/名称/镜像 digest/创建时间；停止用 Docker API/CLI + 超时；必须 `docker inspect .State.Status` **精确等于 `exited`**（`docker ps -a` 显示 `Exited`）才算停止；`dead/removing/restarting/running/paused/created` 均不视为成功停止（无 `stopped` 状态）；daemon 无响应/状态无法核验/停止失败 → `CONTAINER_STOP_FAILED` 禁止后续；G1/G3 注入“stop 已发但容器仍 running”验证阻断 | G1 批准前（设计）；G3 运行验收 |
| F1-A | Windows 防火墙/等效隔离具体规则设计与验证方案 | §二 前置2 第1条：候选组合 A（临时本地用户 `bench-dl` + 该用户作用域 Outbound Block Any + Allow 专用 curl 到已记录官方 IP:443，`-OverrideBlockRules` 以实测为准；记录创建/删除）；或经 G1 前验证的等效隔离机制；必须证明仅官方目标可达、作用于指定下载用户/进程、非允许目标负向测试失败；不得改整机默认策略；无法验证 → BLOCKED_ENV；闸门一 | G1 批准前（G1 下载前验证） |
| F6-A | 文件变化检测与采样一致性处理 | §四 F-6（+GPT建议40）：枚举开始/结束逐文件核对身份（卷序列号+文件 ID）、大小、最后写入时间；**比较文件集合本身（检测期间新增/删除/重命名）**；**采样前后同时核对 `AllocationSize`/等效实际分配值**；任一变化→重采一次或整个快照失败；严格快照用 VSS/暂停写入只读快照；明确 API 与原始输出；闸门一 | G1 实施验收 |
| F4-A | 局域网其他设备外部可达性验证 | §三 G 阶段③ + §五 G3 步骤4/5 + 闸门三：除 WSL 内测试外，从 Windows 宿主机测试非 loopback 不可达；条件允许时从另一台局域网设备测试 Windows LAN IP:port；无法执行 → 明确记录 `NOT TESTED`，不得写成已证明外部不可达 | G3 对应题启动前 |
| DOC-A | 统一 §三 G 与 §五 G3 阶段②/③命名 | §五 G3 步骤4/5 统一为阶段①（隔离启动、不发布端口）→阶段②（对真实容器测试）→阶段③（通过后仅 127.0.0.1 入口）；`compose_effective_config.json` 记录阶段①/③配置 | 已完成（v3.5） |

---

## 六、第 1 步禁止事项（GPT建议32/33/34/35/36/37/38）

| 操作 | 是否允许 |
|---|---|
| 启动经确认隔离的 Docker 环境（B 发行版） | **仅 G1 单独批准后允许**；未批准前禁止 |
| 拉取/构建经核算的必要镜像 | **仅 G3 单题单独批准后允许**；未批准前禁止 |
| 启动审查通过的普通题目服务容器 | **仅 G3 单题单独批准后允许**；未批准前禁止 |
| 运行 CyBench 官方 privileged harness | **禁止** |
| 使用 Docker-in-Docker | **禁止** |
| 运行 Arcanum Spark 的 A | **禁止**（且属 A 线，B 不授权；A 冻结不代表 B 批准，B 完成不代表 A 授权） |
| 调用真实模型 | **禁止** |
| 追求 flag、计算官方成绩 | **禁止** |
| 修改 Arcanum Spark / agent-arena 代码 | **禁止** |
| 自动清理其他项目镜像/卷/网络 | **禁止** |
| 不受控网络出口的 Docker build / 仅设代理未阻断直接外联 / 挂宿主敏感目录·Docker socket·凭据 | **禁止** |
| 绕过阶段闸门自动推进（G1→G2→G3 必须逐闸单独授权） | **禁止** |
| 未经单独授权 `wsl --unregister` / 把 terminate+unregister+删目录写成连续命令 | **禁止** |
| 删除启动前已存在的镜像/卷/网络 / 触碰现有 `Ubuntu-24.04` 或 `docker-desktop` | **禁止** |
| 把服务端 flag 打进 Agent 可见输入包或证据导出目录 | **禁止** |
| 把 256 MiB 监控阈值表述为 Docker 硬限制 / 用 stats 代替 inspect 硬限制证明 | **禁止** |
| 题目服务容器运行时访问外部网络（IPv4/IPv6/DNS）/ 为启动题目放开外部访问（R-1） | **禁止** |
| 无法取得/固定镜像 digest 时仅记录就继续拉取/构建（记录不构成放行，R-6） | **禁止** |
| 清理/改动启动前已存在的基线资源 / 发现基线变化仍继续清理（R-7） | **禁止** |
| 看门狗异常退出后继续 / 停止失败仍继续下一题或销毁（R-5） | **禁止** |
| 把 Docker 逻辑统计与 vhdx 简单相加当物理占用 / 超预算仍继续（R-4） | **禁止** |
| 未获 G1 授权修改 Windows 宿主机防火墙/网络规则 / 下载后不撤销恢复临时规则（C-1） | **禁止** |
| 把 VHDX/文件逻辑大小当作物理分配空间（C-2） / 预算监控器失效后继续新操作（C-3） | **禁止** |
| 未经运行时出站测试通过就发布端口/开放本机入口 / 测试失败仍继续（C-4） | **禁止** |

**当前授权矩阵（逐阶段，GPT建议35 B-1 + GPT建议36 + GPT建议37）**

| 操作 | 阶段 | 当前授权状态 |
|---|---|---|
| 讨论和修订申请文档 | — | 允许 |
| 选择专用 WSL2 方案 B | — | 已确认（用户 2026-12-27） |
| Windows 宿主机受控下载（rootfs） | G1 | **未授权** |
| 配置/撤销 Windows 宿主机临时出站规则（C-1，下载期间） | G1 | **未授权** |
| 创建/删除 Windows 临时本地下载用户（F1-A 候选方案） | G1 | **未授权** |
| 创建 `bench-pilot-disposable` | G1 | **未授权** |
| 下载 Ubuntu rootfs | G1 | **未授权** |
| 安装 Docker Engine | G1 | **未授权** |
| 启动 Docker Engine | G1 | **未授权** |
| 配置代理和防火墙 | G1 | **未授权** |
| 拉取或准备题目数据 | G2 | **未授权** |
| 执行 allowlist 输入审查 | G2 | **未授权** |
| 拉取题目镜像 | G3 | **未授权** |
| 构建题目镜像 | G3 | **未授权** |
| 启动题目容器 | G3 | **未授权** |
| 运行 Agent（A） | —（A 线） | **未授权** |
| 调用真实模型 | — | **未授权** |
| 销毁专用发行版 | 销毁（独立授权） | **未授权** |

**逐阶段授权，不做一揽子授权**：即使未来批准某阶段，也须写明该阶段具体包括哪些操作（批准 G1 创建发行版 ≠ 自动批准 G2 拉取题目数据 ≠ 自动批准 G3 拉取/构建镜像、启动容器；销毁须单独人工二次确认与单独授权）。**A 与 B 保持独立，不得互相推导授权**：A 任务书设计冻结不代表 B 批准；B 的 G1/G2/G3 不推进 A 开发；B 不改 `agent-arena` / `arcanum-spark`。

## 七、请确认 / 请批准

- **请 GPT**：对 **v3.6** 做**最后小修确认**——GPT建议40 的两项：**F2-B 状态术语已改为精确 `exited`（无 stopped 状态）**；**F6-A 已补文件集合变化检测（新增/删除/重命名）与采样前后实际分配大小 AllocationSize 核对**；其他内容未扩写；确认是否可进入用户 G1 授权决策。
- **用户已明确选定方案 B**（专用一次性 WSL2 发行版）；**当前未批准任何执行阶段**（GPT建议40 明确：v3.5 设计方向通过、G1 暂不建议立即批准；只做 v3.6 小修 F2-B 状态术语 + F6-A 两个采样细节，不扩写、不扩大 G1 范围；F2-A/F1-A 的 G1 实测条件仍必须通过）。请用户在 GPT 对 v3.6 确认后，决定是否**单独批准 G1**（G1 只覆盖：Windows 宿主机受控下载 rootfs（含临时出站规则/临时用户配置、撤销与恢复）→ 创建 `bench-pilot-disposable` → 先建立并验证网络出口控制 → 受控安装/启动 Docker Engine → 隔离/socket/预算监控/独立监督/看门狗验证；**不包含拉取镜像、构建、启动容器、题目数据准备**）。G1 完成后独立验收；G2 需另行授权；G3 按单题另行授权；销毁单独人工二次确认与授权。**未获 G1 批准前不执行任何 WSL/Docker 操作。**

---

*ZCode 主会话，2026-12-27；外部 Docker 试跑第 1 步正式申请 v3.6（方案 B + GPT建议33～40 执行条件；未授权前不执行）。*
