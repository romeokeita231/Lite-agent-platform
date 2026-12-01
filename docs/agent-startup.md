# Agent 启动手册

给在本仓库里干活、需要把平台真正跑起来的 agent 读的完整启动手册。它替代口头摸索，
不是面向人类演示者的 quickstart（那一份是 `docs/demo-quickstart.md`）。

读法：先看第 1 节确认边界，再按第 2 节选一条启动路径，最后用第 6 节的判据自证成功。
任何一条命令失败，直接跳到第 8 节，不要靠重试碰运气。

---

## 1. 动手前必须知道的仓库事实

| 事实 | 含义 |
| --- | --- |
| 集成分支是 `spec/platform-v1` | 本地 `main` 陈旧（缺 `internal/`），不得作为基线 |
| 远程写通道是 `ssh://git@ssh.github.com:443/romeokeita231/Lite-agent-platform.git` | HTTPS remote 走 `gh-proxy.com`，没有写权限 |
| `gh` 推断不出本仓库 | 每条 `gh` 命令都要带 `-R romeokeita231/Lite-agent-platform` 或设 `GH_REPO` |
| 唯一支持的 shell 是 Windows PowerShell 5.1 | 用 `powershell.exe`，不是 `pwsh`；没有 heredoc、没有三目运算符 |
| 仓库的父目录不是 git repo | 不得 `git add` 本目录之外的任何东西 |
| 凭据只存在于环境变量 | `.env*` 已忽略；不要把 key、token 写进 URL、日志或提交 |
| `dist/`、`*.exe`、`data/` 已忽略 | 构建产物不要提交 |

语言约定：文档中文；代码、注释、标识符、测试名、提交信息英文。

### 需要理解的最小模型

- 平台是**执行循环的拥有者**：它逐步驱动 run，每步落一个 Checkpoint，Span 与 Checkpoint
  同事务；进程死掉后从账本恢复。
- 业务逻辑在 Policy 一侧。平台每步 `POST {policy_url}/internal/policy/decide`，带 HMAC 签名。
- run 状态只有 `queued` / `running` / `waiting_human` / `completed` / `failed` / `cancelled`；
  终态原因单独记录。
- 这就是为什么启动一个"能跑通"的栈至少需要三样东西：PostgreSQL、平台进程、一个 Policy。

依据：`docs/adr/0001`、`0006`、`0009`、`0012`、`0022`、`0024`。本手册与 ADR 冲突时以 ADR 为准。

---

## 2. 选哪条启动路径

| 路径 | 适用场景 | 需要 | 起几个进程 |
| --- | --- | --- | --- |
| A. Docker Compose | 最省事；改代码后想整体验证 | Docker Desktop | 3 个容器 |
| B. 直接跑二进制 | 改 Go 代码、要调试、要看日志 | Go 1.26 + 可写 PostgreSQL | 2 个进程 + 数据库 |
| C. demo zip | 验证发布形态；机器上没有 Go/Docker | Windows amd64 + VC++ 运行时 | 1 个命令托管全部子进程 |

三者默认都占用 8080/9090/9091，所以**同时只能跑一条**。切换路径前先停掉上一条；
非要用不同端口并存，就同时改 `HTTP_ADDR`、`POLICY_ADDR`、`METRICS_ADDR`。

---

## 3. 路径 A：Docker Compose

```powershell
Copy-Item .env.example .env
docker compose up --build
```

启动后：

- `db`：`pgvector/pgvector:pg16`，数据在 `pgdata` 卷。**不映射宿主机端口**，只能用容器网络或
  `docker compose exec db psql` 访问。
- `platform`：先执行 `platform seed` 再 serve，监听 `:8080`；metrics 单独监听
  `127.0.0.1:9091`（compose 显式映射为 loopback）。
- `policy-example`：监听 `:9090`，同时充当 OpenAI 兼容模型 stub（`/v1/chat/completions`）与
  演示工具端点（`/demo/tool/echo`、`/demo/tool/slow`）。

compose 覆盖的关键参数：`STEP_TIMEOUT=5s`、`MAX_STEP_ATTEMPTS=3`、`TENANT_CONCURRENCY=1`、
`MODEL_BASE_URL=http://policy-example:9090/v1`。

seed 的默认租户 key 来自 `.env.example`：`demo-a-api-key`、`demo-b-api-key`。seed 幂等，
重复执行只更新不重复插入；明文 key 只在 seed 输出里出现一次。

停止（保留数据）：`docker compose down`；连数据一起清：`docker compose down -v`。

---

## 4. 路径 B：直接跑二进制

### 4.1 准备 PostgreSQL

compose 的 `db` 不发布宿主机端口，所以 B 路径必须另起一个可写 PostgreSQL。两种做法：

```powershell
# 本机已装 PostgreSQL，直接用它的端口（示例 5433）
# 或者用容器只做数据库
docker run -d --name lap-pg -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=platform -p 5433:5432 pgvector/pgvector:pg16
```

迁移在平台进程启动时自动执行（advisory lock + `schema_migrations`），不需要手工建表。

### 4.2 启动 Policy

平台需要一个可达的 Policy。**`POLICY_URL` 的默认值是 `http://policy-example:9090`，那是 compose
内部的主机名，在本机不可解析**，所以 B 路径必须显式设置。

```powershell
$env:POLICY_ADDR   = ':9090'
$env:POLICY_SECRET = 'demo-policy-secret'
go run ./cmd/policy-example
```

### 4.3 seed 并启动平台

另开一个 PowerShell 窗口：

```powershell
$env:DATABASE_URL          = 'postgres://postgres:postgres@127.0.0.1:5433/platform?sslmode=disable'
$env:POLICY_URL            = 'http://127.0.0.1:9090'
$env:MODEL_BASE_URL        = 'http://127.0.0.1:9090/v1'
$env:POLICY_SECRET_DEMO     = 'demo-policy-secret'
$env:POLICY_SECRET_TOOL_SLOW = 'demo-policy-secret'
$env:POLICY_SECRET_HUMAN    = 'demo-policy-secret'

go run ./cmd/platform seed
go run ./cmd/platform
```

seed 会打印一行 JSON，包含 `policy_url`、两个租户的 `id` 与 `api_key`、以及各自的 agent 名单。
若没有设 `DEMO_API_KEY_A`/`B`，seed 会随机生成并只在这里打印一次。

agent 的 HMAC secret 不存库，只存变量名 `secret_env`，运行时从平台进程环境读取。上表三个变量
与 seed 写入的 agent 一一对应：`demo`/`quick` → `POLICY_SECRET_DEMO`，`tool-slow` →
`POLICY_SECRET_TOOL_SLOW`，`human` → `POLICY_SECRET_HUMAN`。

### 4.4 只想验证平台本身

如果暂时不启动 Policy，用 agent `quick`：它在 step 0 就返回 `done`，但**仍然需要 Policy 可达**
（平台会先问 Policy）。要完全绕开 Policy，做不到——这是 ADR 0006 的边界，不要试图改代码绕过。

---

## 5. 路径 C：demo zip

### 5.1 构建

```powershell
powershell -File scripts/build-demo.ps1
```

- 首次运行会下载钉住的 EDB PostgreSQL 16.4 归档到 `dist/cache/`（约 338,727,828 B，SHA-256 固定）。
  缓存命中则不再下载；校验失败会直接报错，不会静默使用坏包。
- 输出：`dist/lite-agent-platform-demo-<version>.zip`。
- 脚本会裁剪 PostgreSQL，只保留 `bin/`、`lib/`、`share/`（去掉 `share/locale/`），并校验
  `THIRD-PARTY-NOTICES.txt` 引用的路径确实存在于内层 `postgres.zip`。notice 里写错路径会让构建失败。

### 5.2 运行

解压到**仓库之外**的任意目录（demo 拒绝把数据目录放进 git 工作树），然后：

```powershell
.\platform.exe demo
```

它会依次：解压内置 PostgreSQL 到 `%LOCALAPPDATA%\LiteAgentPlatform\demo`、`initdb`（仅首次）、
启动 Postgres、迁移、seed、把 `policy-example.exe` 作为子进程拉起，最后 serve HTTP 与观察台。

就绪时打印：

```
demo stack ready
console: http://127.0.0.1:8080/console
tenant demo-a api key: ...
tenant demo-b api key: ...
```

- 运行时不需要 Go、Docker 或测试工具链。
- `.\platform.exe demo --reset` 启动前清空数据目录（租户、agent、run、Checkpoint 全清）。
- Ctrl-C 停整个栈，包括 Postgres 与 Policy 子进程。
- 日志在 `DEMO_DATA_DIR\logs\`：`initdb.log`、`createdb.log`、`postgres.log`、`policy.log`。

---

## 6. 启动成功的判据（逐条执行，不要只看"没报错"）

以下命令在任意一条路径上都适用（地址取默认值；改过端口就替换；C 路径的 key 以 `demo stack ready` 输出为准）。
注意 PowerShell 5.1 的 `Invoke-RestMethod`/`Invoke-WebRequest` 在非 2xx 时抛异常，不是返回状态码；
要断言状态码，用 `try/catch` 取 `$_.Exception.Response.StatusCode.value__`。

```powershell
# 1) 存活与就绪
Invoke-RestMethod http://127.0.0.1:8080/healthz        # 期望 200
Invoke-RestMethod http://127.0.0.1:8080/readyz          # 期望 200；503 见第 8 节

# 2) 观察台页面可达（不需要 key）
(Invoke-WebRequest -UseBasicParsing http://127.0.0.1:8080/console).StatusCode   # 期望 200

# 3) metrics 只在独立监听上
(Invoke-WebRequest -UseBasicParsing http://127.0.0.1:9091/metrics).StatusCode    # 期望 200
try { (Invoke-WebRequest -UseBasicParsing http://127.0.0.1:8080/metrics).StatusCode }
catch { $_.Exception.Response.StatusCode.value__ }                               # 期望 404

# 4) 端到端：agent quick 应直接完成
$h = @{ Authorization = 'Bearer demo-a-api-key' }
$agents = Invoke-RestMethod http://127.0.0.1:8080/v1/agents -Headers $h
$quick  = $agents | Where-Object { $_.name -eq 'quick' } | Select-Object -First 1
$body   = @{ agent_id = $quick.id; input = @{ question = 'hi' } } | ConvertTo-Json -Depth 4
$run    = Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8080/v1/runs `
            -Headers $h -ContentType 'application/json' -Body $body
Start-Sleep -Milliseconds 500
$detail = Invoke-RestMethod "http://127.0.0.1:8080/v1/runs/$($run.id)" -Headers $h
$detail.status      # 期望 completed
$detail.output      # 期望包含 answer = quick
```

补充判据：

- 详细的 step 与 span：`GET /v1/runs/{id}/steps`、`GET /v1/runs/{id}/trace`，应各至少一条。
- agent `demo` 会走 model → tool → human，停在 `waiting_human`，需 `POST /v1/runs/{id}/human-input`
  （`step_index` + `input`）才会到 `completed`；这是验证"等待不占进程"的正确方式。
- 跨租户访问应返回 `404 not_found`；用 `demo-b-api-key` 读 `demo-a` 的 run 即可验证。

---

## 7. 测试与 CI 闸门

### 7.1 本地全量

```powershell
go build ./...
go vet ./...
gofmt -l .        # 必须无输出；有输出即视为失败

$env:TEST_DATABASE_URL = 'postgres://postgres:postgres@127.0.0.1:5433/platform?sslmode=disable'
go test ./... -count=1 -p 1
```

- 数据库测试默认跳过，只有设了 `TEST_DATABASE_URL` 才跑。
- 这些测试会**迁移并 truncate** 目标库的 `public` 表，只能指向专用测试库，绝不能指向 demo 或生产库。
- `-p 1` 是因为多个包共用同一个测试库，并行会互相 truncate。

### 7.2 进程级测试

`TestPlatformDemoStartsAndStopsTheWholeStack` 会真的起一整套栈，需要本机可执行的 PostgreSQL 二进制。
缺二进制时该测试会 `Fatalf`（不是 skip），CI 里按名字排除它：

```powershell
go test ./cmd/platform -count=1 -skip '^TestPlatformDemoStartsAndStopsTheWholeStack$'
```

### 7.3 CI 实际跑什么

`.github/workflows/check.yml` 在 push 到 `main`/`spec/platform-v1` 和所有 PR 上执行：

1. `gofmt -l .` 非空即失败；
2. `go vet ./...`；
3. `go build ./...`；
4. `go test ./... -count=1 -skip '^TestPlatformDemoStartsAndStopsTheWholeStack$'`。

本地复现 CI 红，就跑这四条，不要用 `-run` 或 skip 缩小范围来"变绿"。

---

## 8. 故障与处置

| 症状 | 原因 | 处置 |
| --- | --- | --- |
| `port 8080 is already in use` | 另一条启动路径或别的进程占着端口 | 停掉对方；或改 `HTTP_ADDR`。三条路径默认端口互相冲突 |
| `port 9090 is already in use` | 同上 | 停掉；或改 `POLICY_ADDR` |
| `port 5433 is already in use` | demo/本机数据库冲突 | 停掉；或改 `DATABASE_URL` 的端口 |
| 打印 `metrics will not be served` 但进程继续 | metrics 端口被占；这是**警告不是致命错误** | 业务功能不受影响；需要 metrics 就改 `METRICS_ADDR` |
| `initdb` 报缺 `VCRUNTIME`/`MSVCP`/`0xc0000135` | 缺 Visual C++ 运行时 | 安装 [VC++ redist](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) |
| `/readyz` 持续 503 | 数据库不可达、迁移未完成、或进程正在 draining | 查 `DATABASE_URL` 与数据库日志；看平台 stderr |
| `prepare demo data directory: ... is inside the repository` | 数据目录落在 git 工作树内 | 设 `DEMO_DATA_DIR` 到仓库外 |
| 平台连不上 Policy，run 反复重试直到 `policy_unreachable`/`max_retries` | `POLICY_URL` 指向了 compose 内部主机名 | B 路径必须设 `POLICY_URL=http://127.0.0.1:9090` |
| demo 报 `policy-example.exe could not be started` | 可执行文件不在 `platform.exe` 同目录 | 保持 zip 解压后的目录结构，不要单独拷 `platform.exe` |
| seed 输出里没有 key | 设了 `DEMO_API_KEY_A/B` | key 就是你设的值；否则随机生成且只打印一次，丢了只能 `--reset` 重来 |
| 构建 demo 报 checksum/size 不符 | `dist/cache/` 里是坏包或半包 | 删除该文件重跑；脚本不会静默复用坏包 |
| 构建 demo 报 notices 引用了不存在的路径 | `THIRD-PARTY-NOTICES.txt` 写了 `postgres.zip` 里没有的文件 | 修正声明，不要放宽校验 |

---

## 9. 端口、数据与停止

| 端口 | 用途 | 备注 |
| --- | --- | --- |
| 8080 | HTTP API + 观察台 | `HTTP_ADDR` |
| 9090 | 示例 Policy | `POLICY_ADDR` |
| 9091 | Prometheus metrics | 仅 loopback；`METRICS_ADDR` |
| 5433 | demo 内置数据库 | compose 的 `db` 不使用此端口 |

数据位置：

- demo：`%LOCALAPPDATA%\LiteAgentPlatform\demo`，可用 `DEMO_DATA_DIR` 覆盖；子目录 `data/`（PG 数据）、
  `logs/`、`postgres/`（解压后的二进制）。
- compose：`pgdata` 卷。
- 租户数据跨重启保留；`--reset` 或 `docker compose down -v` 才会清空。

停止：compose 用 `docker compose down`；B 路径用 Ctrl-C（平台会先把 `/readyz` 置 503、停止取 run、
给在飞步骤 `STEP_TIMEOUT + 5s`、把未完成 run 重置回 `queued`，最后关 HTTP）；C 路径 Ctrl-C 停全部子进程。

---

## 10. 给 agent 的操作纪律

- **PowerShell 5.1 的数组陷阱**：`@(Invoke-RestMethod ...)` 会把响应整体包成单元素数组，导致
  `Where-Object` 匹配不到。用 `$x = Invoke-RestMethod ...` 后直接管道，或 `$x | ForEach-Object { ... }`。
- **不要用 skip 掩盖失败**：测试失败在复现之前一律视为 bug。报告必须给出确切命令、退出码和完整输出；
  未在工具沙箱之外复现，不得判定为环境问题。
- **测试夹具不要写死 `.exe`**：二进制名按 GOOS 构造（复用 `binaryName`），否则本地绿、Linux CI 红。
- **不要同时起两条路径**：默认端口 8080/9090/9091 冲突，demo 会直接拒绝启动。
- **不要绕过 Policy**：平台必须能问到 Policy 才能推进 run，这是 ADR 0006 的边界。
- **改动最小化**：只做被要求的改动；ADR 是规格，代码与 ADR 冲突时以 ADR 为准，并在输出里指明是哪一条。
- **观察台是只读的**：它能看 run、Checkpoint、Span，能回答 `waiting_human`，但不能创建、编排或发布 agent
  （ADR 0026）。

---

## 11. 相关文档

- `README.md`：项目定位、API 表、配置全表。
- `docs/demo-quickstart.md`：面向最终用户的 zip 使用说明。
- `docs/adr/`：27 份决策记录，是规格。
- `GLOSSARY.md`：术语定义，写 issue/命名时用它。
- `docs/agents/`：issue 跟踪、triage 标签、领域文档约定。
