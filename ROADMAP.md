# 学习路线图（180 天）

> 本文件是课程天数与学习单元的**唯一权威来源**。所有阶段文档、项目文档中的天数、单元编号都与本文件一致。

## 一、总览

| 阶段 | 名称 | 天数 | 起止天 | 阶段项目 | 文档 |
|---|---|---|---|---|---|
| 第一阶段 | 后端工程与系统设计 | 30 | 第 1–30 天 | 多用户任务管理后端 | [PHASE_01_BACKEND.md](PHASES/PHASE_01_BACKEND.md) |
| 第二阶段 | LLM 应用工程 | 25 | 第 31–55 天 | AI 任务助手 | [PHASE_02_LLM.md](PHASES/PHASE_02_LLM.md) |
| 第三阶段 | Agent 核心与 Runtime | 35 | 第 56–90 天 | 手写单 Agent Runtime | [PHASE_03_AGENT_RUNTIME.md](PHASES/PHASE_03_AGENT_RUNTIME.md) |
| 第四阶段 | Agent 高级能力与生态 | 30 | 第 91–120 天 | 知识 Agent | [PHASE_04_AGENT_ADVANCED.md](PHASES/PHASE_04_AGENT_ADVANCED.md) |
| 第五阶段 | 生产级工程与部署 | 25 | 第 121–145 天 | 生产级 Agent 服务（Personal Agent Workspace M1） | [PHASE_05_PRODUCTION.md](PHASES/PHASE_05_PRODUCTION.md) |
| 第六阶段 | 产品设计与独立交付 | 35 | 第 146–180 天 | Personal Agent Workspace 最终交付（M2） | [PHASE_06_PRODUCT.md](PHASES/PHASE_06_PRODUCT.md) |
合计：30 + 25 + 35 + 30 + 25 + 35 = **180 天**。平均每天约 1.5 小时，总投入约 270 小时。延期最多 30 天（即最晚 210 天内完成），延期不改变天数分配，只顺延日历日期。

## 二、最终能力目标

1. 独立设计和实现完整的后端业务系统。
2. 掌握 LLM 应用工程。
3. 理解并手写最小可用 Agent Runtime。
4. 掌握 Tool Calling、Memory、Skill、Checkpoint、Harness 等 Agent 核心机制。
5. 掌握 RAG、MCP、Agent Evaluation 和必要的 Multi-Agent 技术。
6. 能将 Agent 系统工程化、部署和监控。
7. 能独立发现需求、验证问题、设计并交付一个 AI 产品。

## 三、贯穿全课程的学习单元编号规则

每个学习单元用 `P{阶段号}-U{序号}` 表示（如 `P1-U1`），对应阶段文档中的同编号单元。每天通常推进一个单元；较大的单元占 2 天及以上，表中“天数”列即该单元的合计天数。阶段末的“项目整合 / 验收 / 复盘”也占用天数并计入合计。

## 四、第一阶段：后端工程与系统设计（第 1–30 天，共 30 天）

| 单元 | 天数 | 学习内容 | 产出 |
|---|---|---|---|
| P1-U1 | 1 天 ✅ 知识讲解已完成，作业待提交 | 后端系统架构与请求处理流程：HTTP 请求生命周期、Controller / Service / Repository 分层、DTO | 任务一、任务二、任务三（见 SESSION_STATE） |
| P1-U2 | 3 天 | NestJS 工程结构：Module、Provider、Dependency Injection、目录组织 | 项目骨架 |
| P1-U3 | 2 天 | Guard、Pipe、Interceptor、Exception Filter；DTO 与参数校验（class-validator） | 统一校验与错误响应 |
| P1-U4 | 2 天 | REST API 设计：资源命名、状态码、分页、幂等性（Idempotency Key） | API 契约文档 |
| P1-U5 | 3 天 | PostgreSQL 数据建模：表、关系、约束、索引；Prisma Schema；原生 SQL 对照 | 数据模型 + 迁移 |
| P1-U6 | 2 天 | SQL 查询与优化基础：执行计划、EXPLAIN、常见索引失效 | 查询优化记录 |
| P1-U7 | 2 天 | ACID、事务隔离级别、PostgreSQL 隔离级别行为 | 事务 Demo |
| P1-U8 | 4 天 | 乐观锁、悲观锁、并发竞态；`SELECT ... FOR UPDATE`、版本号、唯一约束防重 | 并发场景实现与测试 |
| P1-U9 | 2 天 | 身份认证、授权、RBAC、用户数据隔离 | 认证授权模块 |
| P1-U10 | 2 天 | 每日任务创建数量限制（事务 + 锁 / 计数表）、边界场景 | 业务规则实现 |
| P1-U11 | 2 天 | 单元测试与集成测试：Jest、Supertest、测试数据库 | 测试套件 |
| P1-U12 | 3 天 | 项目收尾：代码审查、修复、文档 | 可验收项目 |
| P1-U13 | 2 天 | 阶段验收（按 PHASE_ACCEPTANCE_TEMPLATE）、阶段复盘、知识沉淀 | 验收记录 |
| **小计** | **30 天** | | |

对应项目：[PROJECT_01_TASK_SYSTEM.md](PROJECTS/PROJECT_01_TASK_SYSTEM.md)。

## 五、第二阶段：LLM 应用工程（第 31–55 天，共 25 天）

| 单元 | 天数 | 学习内容 | 产出 |
|---|---|---|---|
| P2-U1 | 2 天 | Token、Context Window、消息角色；成本与延迟的基本估算 | 模型调用基线笔记 |
| P2-U2 | 2 天 | 模型 API 调用：官方 SDK、请求参数、错误类型 | 最小调用 Demo |
| P2-U3 | 3 天 | Prompt Engineering：系统提示、少样本、输出约束、失败模式 | Prompt 版本记录 |
| P2-U4 | 3 天 | Structured Output 与 Schema 校验（Zod / JSON Schema），模型输出不符时的处理 | 结构化输出模块 |
| P2-U5 | 3 天 | Tool Calling：工具定义、参数 Schema、调用-返回循环、错误回传 | 工具调用 Demo |
| P2-U6 | 3 天 | SSE 流式输出：服务端推送、客户端消费、断连处理 | 流式接口 |
| P2-U7 | 3 天 | 模型适配层与 LLM Gateway：统一接口、多模型切换、超时、有限重试、限流、成本管理 | Gateway 模块 |
| P2-U8 | 3 天 | 项目整合：AI 任务助手（分析任务 → 分类/标题/计划 → 流式 → 工具创建任务 → 成本与失败记录） | 项目验收 |
| P2-U9 | 3 天 | 测试、代码审查、阶段验收与复盘 | 验收记录 |
| **小计** | **25 天** | | |

对应项目：[PROJECT_02_AI_TASK_ASSISTANT.md](PROJECTS/PROJECT_02_AI_TASK_ASSISTANT.md)。

## 六、第三阶段：Agent 核心与 Runtime（第 56–90 天，共 35 天）

| 单元 | 天数 | 学习内容 | 产出 |
|---|---|---|---|
| P3-U1 | 2 天 | Agent 基本概念：与普通 LLM 调用的区别、适用场景 | 概念笔记 |
| P3-U2 | 3 天 | Agent Loop 与 ReAct：思考-行动-观察循环，终止条件 | 最小循环 Demo |
| P3-U3 | 3 天 | Tool Registry：工具注册、发现、元数据、参数校验 | Tool Registry |
| P3-U4 | 3 天 | 工具权限策略：谁能调用、允许的参数范围、危险操作确认 | 权限策略模块 |
| P3-U5 | 3 天 | Runtime 生命周期与状态机：IDLE / RUNNING / WAITING_TOOL / PAUSED / COMPLETED / FAILED / CANCELLED | 状态机实现 |
| P3-U6 | 2 天 | Runtime 事件机制：事件类型、订阅、日志与轨迹来源 | 事件总线 |
| P3-U7 | 4 天 | Harness：上下文装配、执行环境、策略约束、预算、超时、中断和恢复 | Harness 模块 |
| P3-U8 | 3 天 | Context Manager：上下文窗口预算、裁剪、摘要、固定信息保留 | 上下文管理实现 |
| P3-U9 | 3 天 | Memory：短期 / 长期记忆，写入、检索、遗忘 | Memory 模块 |
| P3-U10 | 2 天 | Checkpoint：持久化执行状态、恢复、断电续跑 | Checkpoint 实现 |
| P3-U11 | 4 天 | Skill：定义、发现、加载、调用、组合、版本管理 | Skill 系统 |
| P3-U12 | 2 天 | 异常控制：循环上限、预算耗尽、工具失败、超时的处理 | 异常测试 |
| P3-U13 | 1 天 | 项目整合与审查 | 手写 Runtime 验收 |
| **小计** | **35 天** | | |

对应项目：[PROJECT_03_AGENT_RUNTIME.md](PROJECTS/PROJECT_03_AGENT_RUNTIME.md)。

## 七、第四阶段：Agent 高级能力与生态（第 91–120 天，共 30 天）

| 单元 | 天数 | 学习内容 | 产出 |
|---|---|---|---|
| P4-U1 | 2 天 | Embedding：向量、相似度、模型选择与成本 | 向量检索 Demo |
| P4-U2 | 2 天 | Qdrant：集合、写入、过滤、检索、权限过滤 | Qdrant 接入 |
| P4-U3 | 3 天 | RAG：文档切片策略、召回、重排 | 检索管道 |
| P4-U4 | 3 天 | 检索效果评估：评估集、召回率 / 命中率、坏例分析 | 评估记录 |
| P4-U5 | 3 天 | MCP Client / Server：Tools、Resources、Prompts | MCP 集成 |
| P4-U6 | 3 天 | Guardrails、Prompt Injection、防止越权和数据泄露 | 防护策略 |
| P4-U7 | 3 天 | Agent Evaluation：轨迹评估、成功标准、回归集 | 评估机制 |
| P4-U8 | 3 天 | Multi-Agent 模式及成本、延迟比较；LangGraph 原理与适用场景 | 对照实验报告 |
| P4-U9 | 3 天 | 知识 Agent 项目整合 | 项目验收 |
| P4-U10 | 5 天 | 代码审查、测试补齐、阶段验收与复盘 | 验收记录 |
| **小计** | **30 天** | | |

对应项目：[PROJECT_04_KNOWLEDGE_AGENT.md](PROJECTS/PROJECT_04_KNOWLEDGE_AGENT.md)。

## 八、第五阶段：生产级工程与部署（第 121–145 天，共 25 天）

| 单元 | 天数 | 学习内容 | 产出 |
|---|---|---|---|
| P5-U1 | 2 天 | 测试体系：单元、集成、E2E（Jest、Supertest、按需 Playwright） | 测试分层 |
| P5-U2 | 2 天 | 结构化日志 | 日志规范与实现 |
| P5-U3 | 3 天 | Metrics、Tracing 与 Agent 可观测性（执行轨迹、成本、延迟） | 可观测性模块 |
| P5-U4 | 3 天 | 幂等、重试、超时、限流、基础熔断 | 可靠性模块 |
| P5-U5 | 3 天 | 队列与故障恢复（后台任务、失败重试、死信） | 任务队列 |
| P5-U6 | 2 天 | Docker：镜像、多阶段构建、compose 本地环境 | Dockerfile |
| P5-U7 | 1 天 | 环境变量与密钥管理 | 配置规范 |
| P5-U8 | 3 天 | Kubernetes 基础对象：Pod、Deployment、Service、ConfigMap、Secret、Ingress | 部署清单 |
| P5-U9 | 2 天 | 部署、更新和回滚（滚动更新、健康检查） | 发布流程 |
| P5-U10 | 2 天 | GitHub Actions 与 CI/CD | CI 流水线 |
| P5-U11 | 2 天 | Personal Agent Workspace 里程碑 M1：把已有能力整合为生产级 Agent 服务 | M1 验收 |
| **小计** | **25 天** | | |
Kubernetes 只要求掌握基础部署，不要求专业运维能力；不深入 Service Mesh 或复杂集群调优。
对应项目：[PROJECT_05_PERSONAL_AGENT_WORKSPACE.md](PROJECTS/PROJECT_05_PERSONAL_AGENT_WORKSPACE.md) 里程碑 M1。

## 九、第六阶段：产品设计与独立交付（第 146–180 天，共 35 天）

| 单元 | 天数 | 学习内容 | 产出 |
|---|---|---|---|
| P6-U1 | 3 天 | 需求发现：问题来源、机会判断 | 问题清单 |
| P6-U2 | 3 天 | 用户调研：访谈提纲、至少 3 名潜在用户访谈或同等真实使用证据 | 访谈记录 |
| P6-U3 | 2 天 | 目标用户分析与问题验证：区分已验证需求与假设 | 需求验证表 |
| P6-U4 | 3 天 | MVP 定义与产品边界：高频、明确的问题，可观测指标 | MVP 范围文档 |
| P6-U5 | 3 天 | 用户流程与交互设计（React + TypeScript 前端） | 用户流程 + 原型 |
| P6-U6 | 3 天 | 架构设计：Runtime、Harness、Tool Registry、Skill、Memory、Checkpoint、RAG、MCP | 架构文档 + ADR |
| P6-U7 | 3 天 | 成本评估与模型调用预算 | 成本模型 |
| P6-U8 | 10 天 | 开发：用户/会话/权限、对话与流式输出、Agent 核心能力、RAG 个人知识库、MCP、Trace/Evaluation/成本、测试 | 可部署产品 |
| P6-U9 | 3 天 | 部署上线与用户反馈收集 | 上线记录 + 反馈 |
| P6-U10 | 2 天 | 迭代与最终验收、总复盘、知识地图收尾 | 最终验收 |
| **小计** | **35 天** | | |

对应项目：[PROJECT_05_PERSONAL_AGENT_WORKSPACE.md](PROJECTS/PROJECT_05_PERSONAL_AGENT_WORKSPACE.md) 里程碑 M2。

## 十、里程碑检查点

| 里程碑 | 时间点 | 验收依据 |
|---|---|---|
| M1 后端任务系统 | 第 30 天 | PROJECT_01 验收标准 + 阶段验收记录 |
| M2 AI 任务助手 | 第 55 天 | PROJECT_02 验收标准 + 阶段验收记录 |
| M3 手写 Agent Runtime | 第 90 天 | PROJECT_03 验收标准 + 阶段验收记录 |
| M4 知识 Agent | 第 120 天 | PROJECT_04 验收标准 + 阶段验收记录 |
| M5 生产级 Agent 服务 | 第 145 天 | PROJECT_05 里程碑 M1 验收标准 + 阶段验收记录 |
| M6 Personal Agent Workspace | 第 180 天 | PROJECT_05 里程碑 M2 验收标准 + 最终验收 |

## 十一、范围控制

- 不优先学习：Service Mesh、复杂集群调优、自训练模型、大范围框架调研、与本课程项目无关的新技术。
- Multi-Agent 只有通过第四阶段对照实验证明有收益才在最终项目中采用。
- 延期规则：最多顺延 30 天；延期期间不删减单元，只调整节奏。
