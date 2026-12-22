# Go Micro 架构研究

## 合同与基线

### 研究合同

- **目标**：为接手负责人、架构师、安全负责人和技术尽调人员建立全仓库工程视图；为功能开发者、集成方、数据工程师和 AI 工程师提供模块级入口、边界与验证证据。
- **范围**：`go-micro` 全项目。优先阅读接口、核心实现、装配、状态与负向测试；生成代码和文档站静态资源只做代表性核对，不逐行复述。
- **读者**：接手负责人、架构师、安全负责人、技术尽调人员，以及功能开发者、集成方、数据工程师、AI 工程师。
- **授权**：只读业务代码，只在 `docs/research/` 新增研究材料；可运行通过安全审查的标准测试；不读取或输出凭证，不调用真实外部账户、支付、Provider 或生产服务，不推送、部署或发布。
- **默认预算**：Round 1 45 分钟、Round 2 120 分钟、Round 3 45 分钟，不额外扩轮。预算耗尽时在所在轮次按门禁收尾，不以单模块结论冒充全项目结论。
- **停止条件**：需要读取真实凭证、调用真实外部服务、修改业务代码、执行破坏性脚本或扩大授权时，暂停对应事项并记录；其余可静态验证的研究继续。
- **验收**：三轮产物、固定提交与 dirty 状态、覆盖矩阵、关键边界与证据、真实验证记录、未确认事项和唯一下一步均可追溯。

### 固定基线

| 项目 | 值 |
|---|---|
| 仓库 | `github.com/micro/go-micro`（本地工作副本） |
| 上游 / 社区远端 | `https://github.com/micro/go-micro.git` / `https://github.com/micro-community/go-micro.git` |
| 分支 | `master`，跟踪 `origin/master` |
| 完整 commit | `e577a1cef9e9cbf8f22c82391bcda705a046ae00` |
| 研究开始时间 | 2026-12-22 15:46:54 CST |
| 初始工作树 | 干净；无 dirty 或 untracked 文件 |
| Go 模块 | `go-micro.dev/v6`，`go 1.26.0`，`toolchain go1.26.11`（`go.mod:1-5`） |
| 实测工具链 | `GOTOOLCHAIN=go1.26.11` |

本文所有源码判断均以 `e577a1cef9e9cbf8f22c82391bcda705a046ae00` 为基线。证据标签使用：**文档声明、源码确认、测试设计、本地实测、外部验收**。外部验收不在本次授权范围内。

### 执行安全检查

- 已检查 `AGENTS.md`、`Makefile`、`.github/workflows/tests.yaml`、`.github/workflows/end-to-end.yml` 和 Agent 测试入口。
- `make test` 为 `go test -v ./...`；CI 还包含 race/coverage、独立 etcd、Windows 和本地端到端 harness。完整集成的外部依赖不自动纳入本轮。
- Round 1 选定测试只使用 fake provider、内存 registry/store 和进程内实现；不读取真实 Provider key，不连接真实外部服务。
- `make proto`、`make fmt`、`make clean`、release/docker、live provider、Kind/etcd 等具有生成文件、删除、外部状态或外部服务可能性的入口未执行。

## 范围与覆盖矩阵

| 维度 | 涉及模块/范围 | 状态 | 证据 | 边界、风险与未确认 |
|---|---|---|---|---|
| 基线与项目地图 | Go module、核心包、CLI、测试入口 | 完整 | `go.mod:1-5`；`README.md:1-15`；`Makefile:33-47` | 包级覆盖；生成文件与静态资源只抽样 |
| 核心垂直链路 | `agent`、`model`、`store`、流式 API | 完整 | 本文“核心垂直链路”及 4 项本地实测 | 仅 fake provider 与内存后端；真实 Provider/网络 RPC 未验收 |
| 产品能力 | Services、Agents、Apps、CLI、Gateways | 完整 | `micro.go:54-82`；`service/service.go:18-46`；`app/app.go:27-56`；`cmd/micro/main.go:13-30` | 发布版与当前源码能力已分开；生产旅程未验收 |
| 运行时与集成 | client/server、registry、broker、transport、plugins、gateways | 完整 | `service/options.go:55-79`；`app/app.go:81-175`；`cmd/defaults/defaults.go:1-51` | 外部插件只静态核对；真实连接未验收 |
| 数据与恢复 | store、events、agent memory、checkpoint、session | 完整 | `store/file.go:61-149`；`store/scope.go:3-41`；`agent/run/run.go:73-159` | 跨记录事务、通用恢复演练和外部持久化未确认 |
| AI Capability | agent、model、tools、approval、memory、tasks、observability | 完整 | `model/capabilities.go:12-47`；`model/retry.go:132-213`；`agent/options.go:57-148` | 真实模型质量、Provider 成本和外部支付未验收 |
| 安全控制 | auth、approval、session、gateway、wrapper、供应链 | 完整 | `auth/rules.go:9-80`；`wrapper/auth/server.go:44-108`；`gateway/a2a/pushsecurity.go:12-58` | 配置错误与供应链风险单列；未做渗透或线上验收 |
| 外部验收 | 真实 Provider、生产部署、支付、外部数据服务 | 受阻 | 用户授权明确排除 | 本次不执行，不标记为通过 |

## 项目地图

**文档声明**：Go Micro 是构建 services 和 agents 的 Go 框架，提供 RPC、发现、消息、存储、配置和 HTTP/MCP gateway，组件以可替换 Go interface 为边界（`README.md:3-8`）。

| 层 | 主要包 | 初步职责 |
|---|---|---|
| 公共 API 与生命周期 | `micro.go`、`options.go`、`service/`、`app/`、`wait.go` | service/agent/app 构造、选项和共享生命周期 |
| Agent 执行 | `agent/`、`agent/run/`、`agent/proto/` | Ask/Stream、会话、工具、审批、任务、计划、检查点和恢复 |
| 模型与工具 | `model/`、`model/*`、`internal/toolmeta/` | Provider 抽象、重试、能力注册、服务发现为工具、用量与流式调用 |
| RPC 与传输 | `client/`、`server/`、`transport/`、`codec/`、`selector/` | 请求/流、编解码、选择、连接与传输 |
| 平台原语 | `registry/`、`broker/`、`events/`、`store/`、`config/`、`cache/`、`auth/` | 发现、消息、事件、状态、配置、缓存和认证授权 |
| 外部协议 | `gateway/api/`、`gateway/mcp/`、`gateway/a2a/`、`web/` | HTTP、MCP、A2A、Web 边界 |
| CLI 与生成器 | `cmd/micro/`、`cmd/protoc-gen-*`、`cmd/usage/` | 开发、运行、检查、聊天和代码生成入口 |
| 扩展 | `plugin/`、`wrapper/`、`debug/`、`logger/`、`metadata/`、`health/` | 外部存储/注册/消息扩展、横切控制、观测与健康 |
| 验证与示例 | `internal/harness/`、`*_test.go`、`examples/` | 单元、集成、mock conformance、零到一和端到端契约 |

**范围说明**：以上是基于全部 tracked Go 文件的包级索引，不代表每个包已完成 Round 2 深读。生成 protobuf 只用于确认接口和装配，不作为独立架构结论来源。

## 核心垂直链路

### 链路选择

选择 **Agent StreamAsk / Ask 与持久化审批恢复**，因为它横跨公共 API、模型、工具、身份与授权上下文、会话数据、外部副作用、流式返回和故障恢复，是当前 services + agents 产品的核心抽象。

### 入口 → 身份 → 执行 → 数据 → 外部副作用 → 返回与恢复

1. **公共入口与流式包装**
   - `agent.StreamAsk` 检查实现能力并委托具体 Agent（`agent/stream.go:51-62`）。
   - 具体实现启动带取消的 goroutine，发送 tool/token/done 事件；`Close` 取消执行并等待结束（`agent/stream.go:88-110`、`agent/stream.go:300-327`）。
   - `askWithStreamEvents` 包装工具处理器并进入 `askLocked`（`agent/stream.go:138-164`）。**[源码确认]**

2. **模型、工具与身份信息装配**
   - `setupWithToolHandler` 创建 Provider、工具处理器和默认/自定义 memory（`agent/agent.go:179-227`）。
   - registry endpoints 被映射为 LLM-safe 工具名并稳定排序，执行时通过 client RPC 调用（`model/tools.go:77-145`、`model/tools.go:148-182`）。
   - 每次执行分配子 RunID，保留 ParentID、Flow、Step、Dispatch、Trigger 等血缘并注入 context（`agent/agent.go:441-467`）。
   - RPC session 使用 `Micro-Session` 元数据；session ID 不是访问凭证，host 必须负责授权（`agent/session.go:15-29`）。审批恢复同样明确不提供身份策略（`agent/approval.go:52-55`）。**[源码确认]**

3. **模型与工具执行**
   - `askLocked` 发现工具、记录用户消息、创建检查点并调用 `model.GenerateWithRetry`，同时传递模型超时、重试、退避和 token handler（`agent/agent.go:418-477`、`agent/agent.go:493-510`）。
   - Provider 调用和工具 RPC 都可能产生外部副作用；在框架内，工具结果通过 `ToolResult` 返回，拒绝以 `Refused` 表示（`model/tools.go:151-194`）。
   - Agent 控制端点不得重新暴露给模型作为工具（`agent/handler.go:143-153`）。**[源码确认]**

4. **持久化审批与拒绝路径**
   - pending 审批需要 checkpoint；审批决定先持久化，再执行保存的原始工具调用（`agent/approval.go:63-118`）。
   - 恢复时验证 run、approval ID、pending/paused 状态；批准的工具必须仍然可用，否则失败（`agent/approval.go:72-99`、`agent/approval.go:145-188`）。
   - 测试设计覆盖批准、拒绝、错误 ID、暂停恢复、存储失败 fail-closed，以及保存后 Provider 取消（`agent/approval_test.go:15-180`）。**[测试设计 + 本地实测]**

5. **数据归属与恢复**
   - 默认会话状态位于 `store.Scope(s, "agent", name)`；命名 session 使用 `agent_sessions` 和 `sha256(json(name,id))` 作为 scope（`agent/session.go:92-101`）。
   - 历史记录读取键为 `history`，兼容旧 JSON 格式并显式返回存储错误（`agent/session.go:62-89`）。
   - checkpoint 在每次执行开始、失败、暂停和完成时保存；已完成 run 直接返回持久化响应，未完成 run 复用已完成工具结果继续（`agent/checkpoint.go:82-140`、`agent/checkpoint.go:272-307`）。**[源码确认]**

6. **返回、取消与不重放**
   - 流式路径按顺序发出工具开始/结束、token 和 done；完成后的 checkpoint 恢复不重放模型，已完成工具不重复执行（`agent/stream.go:17-43`、`agent/checkpoint.go:90-140`）。
   - `TestResumeStreamAskDoesNotReplayCompletedTool` 验证流中断后恢复时工具执行次数仍为 1（`agent/stream_test.go:198-277`）。**[测试设计 + 本地实测]**

### 核心链路边界

| 边界 | 所有者 | 跨边界契约 | 允许与禁止路径 | 执行点 | 失败表现 | 验证证据 |
|---|---|---|---|---|---|---|
| Agent ↔ Model Provider | `agent`、`model` | Request/Response、Stream、retry policy | 允许配置的 Provider；未知 Provider 拒绝 | `agent/agent.go:179-207`、`agent/agent.go:500-510` | 错误分类、checkpoint 状态、操作提示 | fake provider 定向测试；真实 Provider 未验收 |
| Agent ↔ Tool/Service | `model.Tools`、registry/client | ToolCall/ToolResult、registry endpoint、RPC | 允许发现的服务 endpoint；Agent 控制端点禁止回喂 | `model/tools.go:77-182`；`agent/handler.go:143-153` | 工具错误结果、审批拒绝、checkpoint 恢复 | StreamAsk 与审批测试 |
| Agent ↔ Session/Checkpoint Store | Agent host、store 实现 | scoped store、history、Run/StepRecord | 默认与命名 session 隔离；session ID 不充当授权 | `agent/session.go:15-101`；`agent/checkpoint.go:50-67` | 存储错误显式返回；审批保存失败禁止执行 | 审批与恢复测试；外部持久化后端未验收 |
| 调用者 ↔ Agent Stream | 调用方、Agent | events、context cancel、Close | Close 后禁止迟到事件写入关闭 channel | `agent/stream.go:300-359` | 取消、EOF、执行错误 | StreamAsk 工具事件与恢复测试 |

## 维度、边界与关键方案

### 产品能力

| 主体/角色 | 当前实现与用户旅程 | 权限与生命周期 | 证据 |
|---|---|---|---|
| Service 开发者 | `micro.NewService` 注入 name，注册 handler/subscriber，`Start` 非阻塞或 `Run` 等待 signal/context；CLI 提供 scaffold、run、call、inspect 等入口 | Service 持有 client/server/store；Before/AfterStart/Stop 形成生命周期；AfterStart 失败触发 Stop | `micro.go:54-67`；`service/service.go:18-46`、`service/service.go:128-229`；`cmd/micro/main.go:17-30` |
| Agent 宿主/开发者 | `micro.NewAgent` 选择 Provider、Services、Prompt，可直接运行或通过 `service.Handle(agent)` 共享 RPC 与生命周期 | 宿主决定模型凭证、工具范围、审批身份和存储；Agent 注册 Chat/Interaction/Sessions/Tasks/Schedules | `micro.go:70-101`；`agent/handler.go:14-74`、`agent/handler.go:77-123` |
| 应用集成方 | `app.New` 组合 services、agents、broker、registry 和 Web；默认内存发现、内存 broker 和 loopback 地址 | App 统一启动、逆序停止并拥有 broker 连接；重复名称和未知 Provider 在启动前拒绝 | `app/app.go:27-56`、`app/app.go:81-175`、`app/app.go:204-262` |
| 外部调用方 | 可经 RPC、HTTP API、MCP 或 A2A 使用服务/Agent；Agent 也可直接监听 A2A | HTTP/MCP/A2A 各有独立 listener 与关闭路径；远程 MCP 的认证由部署者配置 | `gateway/api/gateway.go:19-40`；`gateway/mcp/option.go:11-53`；`agent/agent.go:745-769` |
| CLI/发布使用者 | 发布说明以 v6.18.0 为基准；当前源码额外标明 `--type agent/app` 和浏览器 app scaffold | 当前源码能力不能冒充已发布能力 | `README.md:18-48`，标签为**文档声明** |

**当前与规划**：本研究只把固定 commit 的实现称为当前能力。`README.md:38-40` 明确区分发布版与源码能力；`store.Record.Expiry` 的“改为 timestamp”仍只是源码 TODO（`store/store.go:47-48`），不能视为已实现的迁移计划。未读取外部 Issue，不引入无源码依据的路线图。

### 运行时与集成

- **接口与装配**：`client.Client` 覆盖 unary/stream/publish，`server.Server` 覆盖 handler/subscriber/start/stop（`client/client.go:17-29`、`server/server.go:18-38`）。Service 默认每个实例独立 client/server/store/cache，registry/transport 等仍可共享（`service/options.go:55-79`）。
- **依赖替换**：CLI 通过 blank import `cmd/defaults` 注册 NATS、RabbitMQ、Consul、etcd、Kubernetes、Redis、Postgres、MySQL 等；库用户可省略该导入以减少依赖和二进制体积（`cmd/defaults/defaults.go:1-13`、`cmd/defaults/defaults.go:35-51`）。这是依赖裁剪边界，不代表这些外部实现已通过本次连通性验证。
- **进程内与网络路径**：`service.Local()` 可开启同进程 unary fast-path，默认关闭，非共存服务仍走网络（`service/options.go:110-120`）。性能结论未做 benchmark。
- **生命周期与故障隔离**：Service 的 AfterStart 失败会 Stop；App 启动失败进入统一清理，正常停止按逆序关闭组件，且 sharedBroker 防止单个 server 提前断开共享连接（`service/service.go:128-168`；`app/app.go:95-104`、`app/app.go:204-262`）。`internal/test/app` 实测通过。
- **协议与关闭**：HTTP API 使用独立 mux/listener，Stop 有 5 秒上限（`gateway/api/gateway.go:69-107`、`gateway/api/gateway.go:130-137`）；MCP 与 service 生命周期绑定，并设置 ReadHeader/Idle timeout（`gateway/mcp/option.go:15-53`；`gateway/mcp/mcp.go:668-671`）。
- **扩展指南**：集成方应优先实现现有小接口并通过 Option 注入，而不是修改 process-global 默认值；多组件同进程时使用 `store.Scope` 和 App 的共享资源装配。外部插件需独立验证凭证、连接、TLS、重试和关闭语义。

### 数据与恢复

| 数据/所有者 | 权威存储与键/scope | 事务、TTL、删除与恢复 | 证据与缺口 |
|---|---|---|---|
| 通用 KV | `store.Store`；默认 file store 为 `dir/database/table.db`，bucket `data` | 单键 bbolt Update；Expiry 在读取/List 时过滤，不等于立即物理删除；Close 关闭所有 handle | `store/store.go:19-53`；`store/file.go:61-72`、`store/file.go:103-149`、`store/file.go:212-283` |
| Service 状态 | `store.Scope(store, "service", name)` | Scope 每次调用注入 database/table，避免全局 Init 竞争；共享后端不等于共享表 | `service/service.go:95-108`；`store/scope.go:3-41` |
| Agent 默认记忆 | `agent/<name>` 的 `history`、`plan` 等记录 | 默认 store-backed；内存只用于显式选择或测试；保存错误不能被当成空历史 | `agent/session.go:62-101`；`agent/memory.go:219-264` |
| Agent 命名会话 | `agent_sessions/sha256(json(name,id))` | session ID 限长 128 字节且同 ID 请求串行；session ID 不是访问凭证 | `agent/session.go:15-59`、`agent/session.go:92-142` |
| Run/Checkpoint | `flow/<scope>`，record key 为 RunID，JSON 保留 v6 layout | Save/Load/Delete/List；完成 run 直接读响应，失败 run 复用工具结果；List 跳过单个 Load 失败记录，可能导致损坏 run 不可见 | `agent/run/run.go:55-96`、`agent/run/run.go:99-159`；`agent/checkpoint.go:90-140` |
| Events | 默认 memory store；event key 为 `topic/id`，TTL Store 使用 `topic/id/hour` | 支持 offset/replay 和 TTL；TTL Store 可每小时 Snapshot，但源码未提供通用恢复协调或恢复演练 | `events/memory.go:51-105`；`events/store.go:14-33`、`events/store.go:80-127` |

**判断**：数据隔离依赖 scoped handle，而不是跨组件全局表设置。bbolt 提供单键事务，但源码没有跨记录、跨 store 或跨服务分布式事务；Exactly-once 副作用也不能从 checkpoint 推断，恢复依赖工具标识、输入和实现幂等性。未发现通用备份/恢复状态机，生产灾备仍需单独设计和验收。

### AI Capability

- **Provider 与能力**：`model.Model` 统一 Generate/Stream；Provider 注册表决定当前 build 能力，CapabilityMatrix 明确不代表厂商宣传能力（`model/model.go:13-25`、`model/model.go:233-253`；`model/capabilities.go:12-47`）。
- **上下文与记忆**：默认是 store-backed 有界历史，支持 deterministic compaction/retrieval；recall 有独立上限。默认实现不是向量数据库，语义/向量后端需通过 Memory 接口替换（`agent/options.go:88-104`、`agent/options.go:357-401`；`agent/memory.go:181-216`）。
- **自主执行与停止条件**：MaxSteps、默认 LoopLimit=3、审批、工具超时、模型超时和可选重试共同约束执行；模型/工具重试默认均为 1，避免隐式重复副作用（`agent/options.go:57-86`、`agent/options.go:151-169`）。
- **预算与支付**：MaxSpend 在执行/支付前拒绝超预算工具，失败预约可回滚；Payer 和 x402 支付由独立 wrapper 处理。测试使用 mock payer 和本地 HTTP fixture，未发生真实支付（`agent/guardrails_test.go:99-168`、`agent/guardrails_test.go:190-317`）。
- **人工审批**：支持即时 ApproveTool 和 durable Approval；pending 需要 checkpoint，身份策略由宿主提供。Agent 控制端点禁止作为模型工具回喂（`agent/approval.go:29-60`；`agent/handler.go:143-153`）。
- **失败降级与重试**：Provider 错误分为 canceled/timeout/rate_limited/unavailable/auth/configuration/provider；仅 transient 错误重试，调用方取消优先，已有可见输出时不重放（`model/retry.go:84-140`、`model/retry.go:142-213`、`model/retry.go:268-325`）。
- **主动执行与恢复**：Agent host 启动 tasks/schedules 生命周期，停止 host 会停止后台工作；checkpoint 支持启动时 pending 恢复（`agent/handler.go:125-140`；`agent/agent.go:364-404`）。
- **可观测性与评估**：OTel 为可选；默认 `TraceInputs=false`，避免把原始 prompt 写入 span/timeline；Usage 记录 token。fake/mock conformance 可验证协议和工具语义，真实模型质量、成本和 Provider SLA 不在本次验收范围（`agent/options.go:131-142`；`model/model.go:54-73`；`agent/conformance_test.go:25-35`）。

### 安全控制

| 威胁/边界 | 当前控制与拒绝路径 | 验证证据 | 剩余风险/所有者 |
|---|---|---|---|
| 未认证 RPC / 越权 endpoint | AuthHandler 提取 Bearer、Inspect token、Rules.Verify；缺失/无效返回 401，越权返回 403；规则无匹配默认 forbidden | `wrapper/auth/server.go:44-113`；`wrapper/auth/server_test.go:30-47`；Auth/JWT 测试通过 | 后续修复后 nil Auth 在受保护 endpoint 返回 500 且 handler 不执行；部署者仍需显式配置 Rules，SkipEndpoints 只用于明确公共路径 |
| Agent session/审批越权 | session ID 不是凭证；ResumeApproval 明确要求调用方提供身份策略 | `agent/session.go:15-16`；`agent/approval.go:52-55` | host 必须做 agent、session、run 和 reviewer 授权，框架未提供完整身份系统 |
| 模型自主副作用 | MaxSteps、LoopLimit、Approval、预算、工具范围、控制端点过滤 | Agent guardrail 与 durable approval 本地实测通过 | 工具本身有真实副作用；重试幂等、目标授权和参数校验由宿主负责 |
| A2A push SSRF / DNS rebinding | 默认仅 http/https，拒绝 loopback/private/link-local/multicast/unspecified，dial 时复查解析 IP，并处理 IPv6 嵌入地址 | `gateway/a2a/pushsecurity.go:12-58`、`gateway/a2a/pushsecurity.go:172-209`；A2A 测试通过 | 自定义 AllowPushURL 将信任决策交给运营方；代理与重定向策略仍需部署复核 |
| 浏览器/协议滥用 | MCP Origin 检查、AuthFunc、scope、token bucket、circuit breaker、HTTP timeouts | `gateway/mcp/origin.go:9-23`；`gateway/mcp/ratelimit.go:8-51`；MCP 负向测试通过 | 默认便利 listener 与远程认证 listener 必须区分；生产暴露面未验收 |
| 凭证与 Prompt 泄漏 | Provider key 通过 Option/环境解析；TraceInputs 默认 false；测试只使用虚构 key | `agent/options.go:151-188`、`agent/options.go:131-138` | 日志、自定义 wrapper 和持久化历史可能包含敏感内容，需数据分类与保留策略 |
| 供应链与发布 | Go module 版本和 go.sum 固定；库用户可裁剪默认插件；release 使用 GoReleaser 和 Docker 多平台构建 | `go.mod`；`cmd/defaults/defaults.go:1-13`；`.github/workflows/release.yml:8-52` | Release 有 contents/packages/attestations 写权限，Actions 以版本标签而非 commit SHA 固定；未执行发布或证明验证 |
| 许可证与产物元数据 | 根 README 声明 Apache 2.0 | `README.md:60-62` | `.goreleaser.yaml:127` 的 OCI license 写为 MIT，与 Apache-2.0 声明不一致；按用户决定保留差异，本次不修改 |

### 关键边界总表

| 边界类型 | 所有者 | 跨边界契约 | 允许与禁止路径 | 执行点 | 失败表现 | 验证证据 | 当前与规划 |
|---|---|---|---|---|---|---|---|
| 职责：Service/Agent/App | 各组件宿主 | Handler、Option、Start/Stop | App 统一装配；未知 Provider/重复名禁止 | `app/app.go:81-175` | 启动清理、逆序停止 | `internal/test/app` 通过 | 当前实现 |
| 接口/协议：RPC/HTTP/MCP/A2A | client/server 与 gateway | Request/Response、Stream、JSON-RPC、push | 认证/scope/Origin/SSRF 规则内允许 | `client/client.go:17-29`；`gateway/mcp/origin.go:9-23` | 401/403、协议错误、关闭与超时 | Auth/A2A/MCP/API 测试通过 | 当前实现；外部连通未验收 |
| 进程/部署：共享资源 | Service/App host | 独立实例与共享 registry/broker | 可选 Local fast-path；共享 broker 由 App 拥有 | `service/options.go:110-120`；`app/app.go:257-262` | 启动失败统一清理 | App 生命周期测试通过 | 当前实现 |
| 信任/权限：模型到工具 | Agent host、reviewer | ToolCall、ApprovalDecision、Refused | 未审批、超预算、控制端点和越界 delegate 禁止 | `agent/approval.go:63-118`；`agent/handler.go:143-153` | fail-closed、paused、预算拒绝 | 审批/guardrail 测试通过 | 当前实现；身份策略由宿主补充 |
| 数据归属：session/checkpoint | store owner 与 Agent | scoped database/table、history、RunID | 跨 scope 不共享；session ID 不授权 | `store/scope.go:3-41`；`agent/session.go:92-101` | 存储错误、损坏记录可能不可见 | store/run 测试通过 | 当前实现；通用灾备未建立 |
| 故障：Provider/工具/网络 | model、Agent、client | retry policy、timeout、checkpoint | 仅 transient 且未产生可见输出时重试；工具重试需显式开启 | `model/retry.go:142-213`；`agent/checkpoint.go:272-307` | RetryError、run failed/paused、恢复不重放 | model/agent 测试通过 | 当前实现；外部故障未验收 |
| 演进：发布与源码 | 维护者/发布负责人 | README 版本边界、Go module、OCI metadata | 当前源码能力不冒充已发布能力 | `README.md:18-48`；`.goreleaser.yaml:105-136` | 用户误用未发布特性、许可证元数据偏差 | 静态核对 | 当前文档声明；发布元数据需修正 |

## 架构决策索引

| 决策 | 所属章节 | 价值与影响 | 源码/专题位置 |
|---|---|---|---|
| Services 与 Agents 共享可替换接口和生命周期 | 项目地图 | 降低集成成本；实现替换成为主要扩展点 | `README.md:3-8`；`agent/handler.go:14-74` |
| 服务 endpoint 可发现为模型工具 | 核心垂直链路 | 将既有 RPC 能力纳入 Agent；同时扩大模型副作用边界 | `model/tools.go:35-45`、`model/tools.go:77-182` |
| 审批决定先于副作用持久化 | 核心垂直链路 | 支持重启恢复并避免未授权执行 | `agent/approval.go:63-118`；审批测试 |
| 会话与 checkpoint 分离并按 scope 隔离 | 核心垂直链路 | 支持多会话和恢复；授权仍由 host 负责 | `agent/session.go:15-101`；`agent/run/run.go:73-91` |
| 已完成工具结果用于恢复而非重放 | 核心垂直链路 | 降低重复副作用风险；依赖稳定的调用标识与存储 | `agent/checkpoint.go:272-307`；`agent/stream_test.go:198-277` |
| App 统一拥有共享资源与停止顺序 | 运行时与集成 | 避免组件各自断开共享 broker 造成关闭竞态；启动失败统一清理 | `app/app.go:81-104`、`app/app.go:204-262` |
| Scope 注入代替全局表配置 | 数据与恢复 | 同进程多组件可共享后端而保持表隔离，降低全局竞争 | `store/scope.go:3-41`；`service/service.go:95-108` |
| 模型与工具重试默认关闭 | AI Capability / 故障边界 | 把重复副作用的选择显式交给调用方；transient 分类统一运维处理 | `agent/options.go:65-86`；`model/retry.go:142-213` |
| CLI 插件通过可选 blank import 装配 | 运行时与集成 / 供应链 | 保留 CLI 默认体验，同时允许库用户裁剪外部依赖 | `cmd/defaults/defaults.go:1-13`；`cmd/micro/main.go:13-16` |
| 发布能力、源码能力与产物元数据分别核对 | 安全控制 / 演进边界 | 防止把源码能力误当发布能力；发现 OCI license 不一致 | `README.md:18-48`；`.goreleaser.yaml:105-136` |

## 验证记录

### Round 1 安全窄测试

- **环境**：macOS arm64，`GOTOOLCHAIN=go1.26.11`。
- **命令**：

```sh
GOTOOLCHAIN=go1.26.11 go test ./agent -run '^(TestStreamAskEmitsToolEventsAndFinalTokens|TestDurableApprovalExecutesSavedCallAfterRestart|TestDurableApprovalFailsClosedOnSaveError|TestResumeStreamAskDoesNotReplayCompletedTool)$' -count=1
```

- **结果**：通过，`ok go-micro.dev/v6/agent 0.616s`（工具调用总耗时约 3.6 秒）。
- **覆盖**：工具事件序列、批准/拒绝与重启恢复、审批存储失败 fail-closed、流恢复不重放已完成工具。
- **标签**：本地实测，固定 commit `e577a1cef9e9cbf8f22c82391bcda705a046ae00`。
- **未执行**：真实 Provider、真实 RPC 服务、外部存储、race、完整包测试和全仓库测试；这些不纳入 Round 1 通过结论。

### Round 2 专题实测

以下命令均使用 `GOTOOLCHAIN=go1.26.11`、`-count=1`，仅运行内存后端、fake/mock、`httptest` 和临时目录测试：

```sh
GOTOOLCHAIN=go1.26.11 go test ./store ./agent/run ./events ./service ./app ./auth/... ./wrapper/auth ./gateway/a2a ./gateway/mcp -count=1
GOTOOLCHAIN=go1.26.11 go test ./model -run '^(TestGenerateWithRetry.*|TestClassifyError.*|TestRetryBackoff.*|TestHTTPError.*)$' -count=1
GOTOOLCHAIN=go1.26.11 go test ./agent -run '^(TestMaxStepsStopsActions|TestApproveToolBlocks|TestMaxSpend.*|TestAgentPayer.*|TestNestedTextToolCallArgumentsAreRefused)$' -count=1
GOTOOLCHAIN=go1.26.11 go test ./internal/test/app ./gateway/api -count=1
```

- **结果**：全部通过。`app` 根包和 `wrapper/auth` 显示 `[no test files]`；App 生命周期由 `internal/test/app` 补充验证并通过。
- **覆盖**：KV/file/memory/scope、checkpoint、events、Service/App 生命周期、Auth/JWT/rules、A2A SSRF、MCP origin/auth/scope/rate limit/circuit breaker、模型重试与取消、Agent 步数/审批/预算/支付拒绝和嵌套工具调用防护。
- **标签**：本地实测，固定 commit `e577a1cef9e9cbf8f22c82391bcda705a046ae00`。
- **未执行**：真实 Provider、真实支付、外部存储/注册/消息服务、生产部署、race、全仓库测试。根 `app` 无测试文件不被写成“根包测试通过”，而是明确由 `internal/test/app` 补证。

### Round 3 聚合与扩大验证

- 架构决策索引聚合为 11 项；主文档保持单一入口，未创建重复专题文件。
- 文档静态检查：243 行、163 个源码引用全部存在且行号有效，4 个代码围栏成对；唯一 TODO 字样是已注明来源的 `store.Record.Expiry` 规划证据，没有未解释占位。`git diff --check` 通过。
- `go mod verify`：通过，输出 `all modules verified`。
- 相关包短测试通过：

```sh
GOTOOLCHAIN=go1.26.11 go test -short ./agent ./model ./store ./service ./internal/test/app ./gateway/... ./auth/... -count=1
```

- 全项目短测试命令：

```sh
GOTOOLCHAIN=go1.26.11 go test -short -count=1 ./...
```

  结果为失败：`config/source/cli` 的自定义 CLI 报 `flag provided but not defined: -test.short`，属于 `-short` 与测试入口兼容性问题；`registry.TestMDNS` 同时出现已确认的间歇性失败。其余已执行包通过，不将整体结果写成通过。
- 标准全项目测试以 `GOTOOLCHAIN=go1.26.11 go test -count=1 ./...` 复验，整体仍为失败：唯一失败包为 `internal/util/mdns`，`TestServer_Lookup` 在 50ms 查询 / 80ms 等待路径上超时；`registry.TestMDNS` 本轮通过，其余已执行包通过。随后定向运行 `go test ./internal/util/mdns -run '^TestServer_Lookup$' -count=1` 通过，确认该用例在本机具有间歇性。
- 最终构建与静态检查：`GOTOOLCHAIN=go1.26.11 go build ./...` 通过；`GOTOOLCHAIN=go1.26.11 go vet ./...` 通过。
- **Round 3 验证结论**：目标测试、相关包短测试、模块校验、构建和 vet 均通过；全项目 `-short` 与标准测试均保留失败记录，不能宣称全项目测试绿色。当时未决验证风险是 mDNS 时序稳定性及 `-short` 测试入口兼容性；后者已在后续修复，见下节。
- 所有扩大测试均清空 `OPENAI_API_KEY`、`ANTHROPIC_API_KEY`、`ATLASCLOUD_API_KEY`、`GEMINI_API_KEY`、`GROQ_API_KEY`、`MINIMAX_API_KEY`、`MISTRAL_API_KEY`、`TOGETHER_API_KEY`、`OPENROUTER_API_KEY`、`LITELLM_API_KEY`、`MICRO_AI_API_KEY` 和 `GO_MICRO_AGENT_CONFORMANCE_LIVE`，避免真实 Provider 调用；未读取或输出任何凭证值。

## 后续修复与复测

以下修改保持业务基线 commit 不变，在工作树中完成；每项均先验证回归测试按预期失败，再实施最小修复并验证通过。

| 项目 | 修复 | 定向验证 | 全量验证结果 |
|---|---|---|---|
| `config/source/cli` 的 `-short` 兼容性 | 在现有 `TestCliSourceDefault` 的测试 fixture 注册 `test.short` BoolFlag，不把 Go 测试参数加入生产 CLI | 修复前稳定复现 `flag provided but not defined: -test.short`；修复后短测试与普通测试均通过 | 全项目 `-short` 中该包通过 |
| nil-Auth 放行 | 在 `wrapper/auth/server.go` 的 SkipEndpoints 之后、metadata 解析之前拒绝缺失 Provider，返回 500；新增 `TestAuthHandlerRequiresAuthProvider` | 修复前 handler 被错误执行；修复后返回 500 且调用次数为 0，`go test ./wrapper/auth` 通过 | 标准与 `-short` 全套件中该包通过 |
| checkpoint `List` 静默跳过损坏记录 | `agent/run/storeCheckpoint.List` 在任一 Load 失败时立即返回错误；新增有效+损坏记录回归测试 | 修复前返回不完整列表和 nil 错误；修复后返回错误，`go test ./agent/run` 通过 | 标准与 `-short` 全套件中该包通过 |
| mDNS 间歇失败复测 | 未修改 mDNS 实现 | `go test ./internal/util/mdns -run '^TestServer_Lookup$' -count=20` 全部通过 | 全项目 `-short` 中 `registry.TestMDNS` 仍失败；标准全量中 mDNS 通过，间歇性结论不变 |
| OCI license 元数据 | 按用户要求保留 MIT 与 Apache-2.0 声明差异，未修改 `.goreleaser.yaml` | 静态 diff 确认无改动 | 不纳入修复 |

最终扩大验证：

- `go test -short -count=1 ./...`：只剩 `registry.TestMDNS` 间歇失败，`-short` 入口兼容问题已消失。
- `go test -count=1 ./...`：只剩 `cmd/micro/cli/new.TestAppScaffoldBuild` 失败，原因是生成项目执行 `go mod tidy` 时 `goproxy.cn` TLS 握手超时；该用例随后定向复验通过。标准全量中的 mDNS 通过。
- `go build ./...`：通过。
- `go vet ./...`：通过。

## 未确认事项、阻塞与下一步

- 真实 Provider 的模型质量、成本与 SLA，外部数据库/注册/消息实现，生产部署、真实支付和线上行为按授权不验证，不能由 fake/mock 结果外推。
- race detector、独立 etcd、Windows、Kind 和生产环境验证未执行，分别属于扩大测试或外部验收边界。
- `agent/run.List` 静默忽略损坏记录和 AuthHandler 的 nil-Auth 放行已在后续修复；OCI license 差异按用户决定保留。以上均不代表已发生线上事故。
- 生成文件与静态文档站仅做代表性核对，不宣称逐行覆盖；未读取外部 Issue，不引入无依据规划。

**Round 3 门禁结论**：三轮研究已完成。主文档、覆盖矩阵、决策索引、边界、证据和实际失败均可追溯；外部验收按授权列为受阻，不以静态研究或 fake/mock 实测替代。本次未撰写公开文章，因为用户只要求工程研究材料。

**本机状态**：新增 `docs/research/architecture-research.md` 和 `wrapper/auth/server_test.go`；修改 `agent/run/run.go`、`agent/run/run_test.go`、`config/source/cli/cli_test.go`、`wrapper/auth/server.go`。未提交、未推送、未部署、未发布。

**唯一下一步**：由接手负责人决定是否继续消除 mDNS 测试的不稳定性（包括查询重试/等待与失败清理）；其余三个指定问题已修复，OCI license 差异按要求保留。
