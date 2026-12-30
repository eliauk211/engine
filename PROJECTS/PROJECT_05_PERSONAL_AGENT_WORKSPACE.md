# 项目五：Personal Agent Workspace（个人 Agent 工作台）

> 所属阶段：第五阶段（第 121–145 天）里程碑 M1 + 第六阶段（第 146–180 天）里程碑 M2。
> 技术栈：React + TypeScript、Node.js + NestJS、PostgreSQL、Prisma、官方模型 SDK/API、手写 Agent Runtime、Qdrant、MCP、Jest / Supertest / Playwright（按需）、Docker、GitHub Actions、Kubernetes 基础。

## 一、项目背景

这是整门课的最终项目：把前四个阶段的成果——任务系统、AI 任务助手、手写 Agent Runtime、知识 Agent——整合为一个真实可用的产品。第五阶段完成生产化（M1），第六阶段完成产品发现、验证、迭代和最终交付（M2）。

产品定位：一个面向个人用户的 Agent 工作台，用户可以管理任务、维护个人知识库、与 Agent 对话，Agent 通过工具、知识检索和外部 MCP 工具完成用户的请求。

## 二、业务需求

- 用户注册、登录，管理自己的会话、任务、知识库和设置。
- 用户可以创建会话，与 Agent 对话；Agent 的回答流式展示。
- Agent 使用手写 Runtime、Harness、Tool Registry：能调用任务工具、知识检索工具、MCP 工具。
- Agent 有 Memory（短期与长期）与 Checkpoint（可恢复）。
- 用户可以管理 Skill（启用/停用、查看版本）。
- 用户可以维护个人知识库：导入文档、检索并让 Agent 引用。
- 支持 MCP 工具接入。
- 每次执行有 Trace、Evaluation 记录和成本记录。
- 产品有可观测的指标，并用真实用户反馈迭代。

## 三、功能范围

### 里程碑 M1（第五阶段，第 121–145 天）：生产级 Agent 服务

| 编号 | 功能 | 说明 |
|---|---|---|
| M1-1 | 测试分层 | 单元、集成、E2E（按需 Playwright） |
| M1-2 | 结构化日志 | 请求 ID、用户 ID、事件类型；脱敏 |
| M1-3 | Metrics 与 Tracing | 请求、错误率、延迟、Token、成本；Agent 轨迹 |
| M1-4 | 可靠性 | 幂等、重试、超时、限流、基础熔断 |
| M1-5 | 队列与故障恢复 | 后台任务、重试、死信 |
| M1-6 | 容器化 | Dockerfile、docker compose（应用 + PostgreSQL + Qdrant） |
| M1-7 | 配置与密钥 | 环境变量 / Secret；不入代码与镜像 |
| M1-8 | Kubernetes 基础部署 | Deployment、Service、ConfigMap、Secret、Ingress、健康检查 |
| M1-9 | 发布与回滚 | 滚动更新、回滚 |
| M1-10 | CI/CD | GitHub Actions：lint、测试、构建镜像 |

### 里程碑 M2（第六阶段，第 146–180 天）：产品设计与独立交付

| 编号 | 功能 | 说明 |
|---|---|---|
| M2-1 | 需求发现与访谈 | 至少 3 名潜在用户访谈或同等真实使用证据 |
| M2-2 | 需求验证表 | 区分已验证需求与假设；选择高频、明确的问题 |
| M2-3 | MVP 与产品边界 | 明确做什么、不做什么 |
| M2-4 | 产品指标 | 可观测、可测量 |
| M2-5 | 用户流程与前端 | React + TypeScript：登录、对话、流式、任务、知识库 |
| M2-6 | 架构文档与 ADR | 覆盖所有核心组件与取舍 |
| M2-7 | 成本评估 | 单次与规模成本模型；预算控制 |
| M2-8 | 完整功能 | 用户/会话/权限、对话与流式、Runtime/Harness/Tool Registry、Skill/Memory/Checkpoint、RAG、MCP、Trace/Evaluation/成本 |
| M2-9 | 部署上线 | 部署、反馈收集 |
| M2-10 | 迭代 | 基于指标与反馈至少一次迭代 |
| M2-11 | 最终验收与总复盘 | 归档 |

### 明确不做

- 团队协作、多租户计费、复杂权限模型（除非验证需求明确需要）。
- Service Mesh、复杂集群调优。
- 无收益的 Multi-Agent；只有第四阶段对照实验证明有收益时才采用。

## 四、非功能需求

- 可部署、可重复部署；环境可重复搭建。
- 关键路径有自动化测试；CI 必须跑测试。
- Agent 执行可追踪：每步有事件、耗时、Token、成本。
- 故障可恢复：队列重试、死信可查、Checkpoint 可恢复。
- 安全：密钥分离、用户数据隔离、Prompt Injection 防护、MCP 工具权限。
- 成本可控：记录成本，有预算上限。

## 五、系统架构

```
┌──────────────────────── 前端 (React + TypeScript) ─────────────────────────┐
│ 登录/注册 · 会话列表 · 对话与流式输出 · 任务 · 知识库 · Skill · 设置        │
└───────────────────────────────┬───────────────────────────────────────────┘
                                │ HTTP / SSE
┌───────────────────────────────▼───────────────────────────────────────────┐
│                         NestJS 应用（模块化）                              │
│  AuthModule · UsersModule · SessionsModule · TasksModule                   │
│  AssistantModule · AgentModule · KnowledgeModule · McpModule               │
│  SkillModule · EvaluationModule · ObservabilityModule · QueueModule        │
│                                                                           │
│  AgentHarness → AgentRuntime(手写) → ToolRegistry / ContextManager /       │
│                 Memory / Checkpoint / EventBus / SkillLoader              │
│  LLMGateway（超时、重试、限流、成本）                                     │
│  RagRetriever → Embedding + Qdrant                                         │
│  MCP Client → 外部 MCP Server                                              │
└───────────────────────────────┬───────────────────────────────────────────┘
                                │
       ┌────────────┬───────────┼────────────┬─────────────┐
       ▼            ▼           ▼            ▼             ▼
 PostgreSQL     Qdrant     MCP Servers   队列/Worker    可观测性(日志/指标/追踪)
```

模块边界与取舍写入 ADR，例如：

- ADR：为什么手写 Runtime 而不是直接使用 LangGraph。
- ADR：为什么采用 / 不采用 Multi-Agent。
- ADR：为什么选择当前的切片与检索策略。
- ADR：为什么选择当前的部署方式（Docker + K8s 基础）。

## 六、数据库设计

在项目一至四的基础上整合，主要包括：

- `users`、`tasks`（项目一）
- `llm_call_logs`、`assistant_requests`（项目二）
- `agent_sessions`、`agent_messages`、`agent_checkpoints`、`agent_memories`、`agent_traces`、`skills`（项目三）
- `knowledge_documents`、`knowledge_chunks`、`evaluation_cases`、`evaluation_runs`、`mcp_servers`（项目四）

产品化新增/调整：

- `conversations` / `conversation_messages`（如果与会话模型不同，需说明与 `agent_sessions` 的关系）。
- `user_settings`：预算上限、启用的 MCP Server、启用的 Skill。
- `product_events`（可选）：记录产品指标相关事件（如会话开始、任务创建、反馈提交）。
- `feedback`：用户反馈记录（M2 需要）。

所有用户数据表带 `user_id` 并建立索引；按用户过滤是默认查询条件。

## 七、API 设计

核心接口（在已有基础上整合）：

| 模块 | 接口示例 |
|---|---|
| 认证 | POST /auth/register、POST /auth/login、GET /auth/me |
| 会话 | POST /agent/sessions、GET /agent/sessions、POST /agent/sessions/:id/run（SSE）、POST /agent/sessions/:id/cancel、POST /agent/sessions/:id/resume |
| 轨迹 | GET /agent/sessions/:id/trace |
| 任务 | 沿用项目一 |
| 知识库 | POST /knowledge/documents、GET /knowledge/documents、DELETE /knowledge/documents/:id |
| MCP | GET /mcp/servers、POST /mcp/servers、PATCH /mcp/servers/:id |
| Skill | GET /agent/skills、PATCH /agent/skills/:id |
| 评估 | POST /evaluation/retrieval、POST /evaluation/agent、GET /evaluation/runs |
| 成本 | GET /usage/costs |
| 反馈 | POST /feedback（M2） |

SSE 事件：`status`、`delta`、`tool_call`、`tool_result`、`context_trimmed`、`error`、`done`。

## 八、关键技术难点

### 1. 生产化整合

- 把项目二、三、四的模块整合进一个服务，模块边界清晰。
- 统一错误格式、统一日志与追踪。
- 幂等：创建会话、执行任务、工具副作用。
- 队列：长耗时任务（文档索引、评估运行）走队列。

### 2. 可观测性

- 一次对话 = 一条 Trace：包含模型调用、工具调用、检索、裁剪、状态变化、耗时、Token、成本。
- Metrics：请求量、错误率、P95 延迟、Token 用量、成本、Agent 成功率。
- 告警思路：错误率阈值、成本阈值。

### 3. 部署与回滚

- 多服务依赖：应用、PostgreSQL、Qdrant。
- 健康检查与启动顺序。
- Kubernetes 基础清单；滚动更新与回滚。
- 密钥通过 Secret / 环境变量。

### 4. 需求验证与产品指标

- 区分已验证需求与假设；每个功能可追溯到需求验证表。
- 指标示例：周活跃用户数、会话完成率、任务创建数、知识库使用率、平均每次会话成本、用户反馈评分。
- 必须真实采集并展示。

### 5. 成本评估

- 按模型价格与平均 Token 计算单次会话成本。
- 规模估算：日活 × 会话数 × 单次成本。
- 预算：按用户/按会话上限；超限提醒或拒绝。

## 九、开发任务拆分

### 里程碑 M1（P5-U1 至 P5-U11）

| 任务 | 对应单元 | 内容 | 交付物 |
|---|---|---|---|
| T1 | P5-U1 | 测试分层补齐 | 测试套件 |
| T2 | P5-U2 | 结构化日志 | 日志实现 |
| T3 | P5-U3 | Metrics / Tracing / Agent 轨迹 | 可观测性模块 |
| T4 | P5-U4 | 幂等、重试、超时、限流、熔断 | 可靠性模块 |
| T5 | P5-U5 | 队列与故障恢复 | 队列 |
| T6 | P5-U6 | Docker 与 compose | Dockerfile + compose |
| T7 | P5-U7 | 配置与密钥规范 | 配置文档 |
| T8 | P5-U8 | K8s 基础清单 | 清单 |
| T9 | P5-U9 | 更新与回滚 | 发布流程 |
| T10 | P5-U10 | GitHub Actions CI/CD | 流水线 |
| T11 | P5-U11 | M1 整合与验收 | M1 验收记录 |

### 里程碑 M2（P6-U1 至 P6-U10）

| 任务 | 对应单元 | 内容 | 交付物 |
|---|---|---|---|
| T12 | P6-U1 | 候选问题清单 | 问题清单 |
| T13 | P6-U2 | 至少 3 名潜在用户访谈或同等真实使用证据 | 访谈记录 |
| T14 | P6-U3 | 需求验证表 | 验证表 |
| T15 | P6-U4 | MVP 与产品边界、指标 | MVP 文档 |
| T16 | P6-U5 | 用户流程与前端原型 | 原型 |
| T17 | P6-U6 | 架构文档与 ADR | 文档 |
| T18 | P6-U7 | 成本模型 | 成本模型 |
| T19 | P6-U8 | 完整功能开发 | 可部署产品 |
| T20 | P6-U9 | 部署上线与反馈 | 上线记录 + 反馈 |
| T21 | P6-U10 | 迭代、最终验收、总复盘 | 最终验收 |

## 十、测试要求

- 单元：业务规则、工具权限、预算、上下文裁剪。
- 集成：认证、会话、对话、工具创建任务、知识库检索、MCP 调用。
- E2E（按需 Playwright）：登录 → 对话 → 流式输出 → 任务/知识库结果。
- 可靠性：幂等、重试、超时、限流、熔断、队列重试/死信。
- 安全：用户隔离、Prompt Injection、MCP 工具权限。
- 可观测性：轨迹包含每一步。
- CI 必须运行测试。

## 十一、验收标准

### M1（第五阶段）

1. 测试分层完整；CI 通过 lint、测试、构建。
2. 结构化日志含请求 ID、用户 ID、事件类型，不含密钥。
3. Metrics 与 Tracing 可采集；Agent 轨迹含耗时、Token、成本。
4. 幂等、重试、超时、限流、基础熔断有实现和测试。
5. 队列可重试、失败进死信可查。
6. Docker 镜像与 compose 可用；K8s 基础部署成功；滚动更新与回滚可用。
7. 密钥来自环境变量或 Secret。
8. 阶段验收记录完成。

### M2（第六阶段，最终验收）

1. 至少 3 名潜在用户访谈记录或同等真实使用证据。
2. 需求验证表区分已验证需求与假设；所选问题高频、明确。
3. MVP 范围、产品边界、可观测指标明确。
4. 前端可用：登录、会话、对话与流式输出、任务、知识库。
5. 后端功能完整：Runtime、Harness、Tool Registry、Skill、Memory、Checkpoint、RAG、MCP、Trace、Evaluation、成本。
6. 架构文档与 ADR 完整。
7. 成本模型有估算；运行时有成本记录与预算。
8. 产品可部署、可使用；关键路径有测试。
9. 有真实用户反馈与至少一次基于反馈/指标的迭代记录。
10. 最终验收记录与总复盘归档。

## 十二、可选扩展

- 多语言界面。
- 分享会话（只读）。
- 用户自定义 Skill 上传。
- 简单用量看板。
- 邮件/消息通知。

> 可选扩展只在核心验收通过后做。
