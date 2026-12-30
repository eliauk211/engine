# 学习路线图（180 天）

> 本文件是课程天数、学习单元与能力层级的**唯一权威来源**。所有阶段文档、项目文档中的天数、单元编号和层级都与本文件一致。
> 能力层级定义见 [CURRICULUM_RULES.md](CURRICULUM_RULES.md) 第三节。

## 一、总览

| 阶段 | 名称 | 天数 | 起止天 | 阶段项目 | 文档 |
|---|---|---|---|---|---|
| 第一阶段 | 后端工程与系统设计 | 30 | 第 1–30 天 | 多用户任务管理后端 | [PHASE_01_BACKEND.md](PHASES/PHASE_01_BACKEND.md) |
| 第二阶段 | LLM 应用工程 | 25 | 第 31–55 天 | AI 任务助手 | [PHASE_02_LLM.md](PHASES/PHASE_02_LLM.md) |
| 第三阶段 | Agent 核心与 Runtime | 35 | 第 56–90 天 | 手写单 Agent Runtime | [PHASE_03_AGENT_RUNTIME.md](PHASES/PHASE_03_AGENT_RUNTIME.md) |
| 第四阶段 | Agent 高级能力与生态 | 30 | 第 91–120 天 | 知识 Agent | [PHASE_04_AGENT_ADVANCED.md](PHASES/PHASE_04_AGENT_ADVANCED.md) |
| 第五阶段 | 生产级工程与部署 | 25 | 第 121–145 天 | 生产级 Agent 服务（Personal Agent Workspace M1） | [PHASE_05_PRODUCTION.md](PHASES/PHASE_05_PRODUCTION.md) |
| 第六阶段 | 产品设计与独立交付 | 35 | 第 146–180 天 | 面向真实需求的 MVP（Personal Agent Workspace M2） | [PHASE_06_PRODUCT.md](PHASES/PHASE_06_PRODUCT.md) |

合计：30 + 25 + 35 + 30 + 25 + 35 = **180 天**。平均每天约 1.5 小时，总投入约 270 小时。延期最多 30 天（即最晚 210 天内完成），延期不改变天数分配，只顺延日历日期。

## 二、能力层级与学习成果

全课程每个知识点都标注层级，含义如下（完整定义见 [CURRICULUM_RULES.md](CURRICULUM_RULES.md)）：

| 层级 | 名称 | 学习成果要求 |
|---|---|---|
| P0 | 核心必会 | 必须通过实际编码、测试或项目验收证明掌握。能做出来、能解释取舍、能通过测试。 |
| P1 | 进阶实践 | 理解原理并完成有限 Demo，能说明适用场景和设计取舍；不要求达到生产级。 |
| P2 | 扩展了解 | 理解主要概念和技术方案，能判断是否适合项目；不要求独立实现完整系统。 |

约束：

- 不是所有知识点都是 P0；阶段表中“层级”列为该单元的**最高要求**，混合内容在“学习内容”中注明。
- P0 内容优先保证时间；时间不足时先压缩 P1 的 Demo 范围，再考虑 P2 只做讲解，不删除 P0。
- P1/P2 不作为最终项目验收的硬性前置条件，除非真实需求明确需要。

### 各阶段主要层级的补充说明

阶段表已逐单元标注层级；这里再按知识块给出一个快速总览（细化见各阶段文档）：

- 第一阶段：核心（P0）为分层、NestJS 模块与注入、校验与错误处理、REST 与幂等、建模、事务与并发、认证与数据隔离、测试；P1 为 EXPLAIN 优化、隔离级别深入、RBAC、cursor 分页、Interceptor；P2 为缓存、消息队列等（第一阶段不要求）。
- 第二阶段：核心（P0）为模型调用、Prompt、结构化输出、工具调用、SSE、Gateway、成本与失败记录；P1 为 Token 成本估算、多模型切换与限流；P2 为模型微调等（不要求）。
- 第三阶段：核心（P0）为 Loop/ReAct、Tool Registry、服务端权限、状态机、Harness、Checkpoint（含恢复与副作用）、异常控制；P1 为事件记录、Context Manager、Memory、声明式 Skill；P2 为 Skill 组合与复杂版本管理、动态代码执行。
- 第四阶段：核心（P0）为 Embedding、Qdrant 基础、RAG 最小流程、权限过滤、检索评估、MCP Client、服务端权限校验、注入风险与基础防护、执行结果评估；P1 为切片策略比较、Reranking、Resources/Prompts、回归测试完善、Multi-Agent 对照实验；P2 为复杂 Multi-Agent、大规模检索优化、高级编排、LangGraph 深入。
- 第五阶段：核心（P0）为单元与集成测试、结构化日志、基础错误率/延迟/轨迹、超时/重试/幂等、Docker 与 Compose、密钥管理、基础 CI/CD、至少一次部署；P1 为 Metrics/Tracing、按需队列与死信、K8s 基础部署与回滚；P2 为复杂熔断、深度 K8s 运维、Service Mesh、复杂分布式可靠性。
- 第六阶段：核心（P0）为需求发现、访谈、验证、MVP、核心流程、MVP 开发、部署与反馈；P1 为成本模型；P2 为扩展功能与产品化增强。

## 三、贯穿全课程的学习单元编号规则

每个学习单元用 `P{阶段号}-U{序号}` 表示（如 `P1-U1`），对应阶段文档中的同编号单元。每天通常推进一个单元；较大的单元占 2 天及以上，表中“天数”列即该单元的合计天数。阶段末的“项目整合 / 验收 / 复盘”也占用天数并计入合计。

## 四、贯穿活动：需求观察（从第二阶段开始）

从第二阶段（第 31 天）起，到第五阶段结束，每周从当天的 1.5 小时学习时间内预留约 30 分钟，做**需求观察**，不额外增加投入：

- 记录工作、生活中的重复问题。
- 观察现有产品的不足。
- 记录真实用户的使用场景。
- 形成并更新待验证的问题清单。

记录写入 [REQUIREMENTS_LOG.md](REQUIREMENTS_LOG.md)。第二至第五阶段只做积累，不要求创业、商业化或大规模访谈；第六阶段再集中完成需求验证、MVP 决策和开发。若某周时间紧张，可合并到下周补记，但不得完全跳过。

## 五、第一阶段：后端工程与系统设计（第 1–30 天，共 30 天）

| 单元 | 天数 | 层级 | 学习内容 | 产出 |
|---|---|---|---|---|
| P1-U1 | 1 天 ✅ 知识讲解已完成，作业待提交 | P0 | 后端系统架构与请求处理流程：HTTP 请求生命周期、Controller / Service / Repository 分层、DTO | 任务一、任务二、任务三（见 SESSION_STATE） |
| P1-U2 | 3 天 | P0 | NestJS 工程结构：Module、Provider、Dependency Injection、目录组织 | 项目骨架 |
| P1-U3 | 2 天 | P0 | Guard、Pipe、Exception Filter、DTO 与参数校验（class-validator）；Interceptor 为 P1 | 统一校验与错误响应 |
| P1-U4 | 2 天 | P0 | REST API 设计：资源命名、状态码、offset 分页、幂等性（Idempotency Key）；cursor 分页为 P1 | API 契约文档 |
| P1-U5 | 3 天 | P0 | PostgreSQL 数据建模：表、关系、约束、索引；Prisma Schema；原生 SQL 对照 | 数据模型 + 迁移 |
| P1-U6 | 2 天 | P1 | SQL 查询与优化基础：EXPLAIN、常见索引失效；有限 Demo + 优化记录 | 查询优化记录 |
| P1-U7 | 2 天 | P0 | ACID、事务与事务边界；隔离级别行为（深入理解隔离级别为 P1） | 事务 Demo |
| P1-U8 | 4 天 | P0 | 乐观锁、悲观锁、并发竞态；`SELECT ... FOR UPDATE`、版本号、唯一约束防重 | 并发实现与测试 |
| P1-U9 | 2 天 | P0 | 身份认证、授权、用户数据隔离（P0）；RBAC 模型（P1） | 认证授权模块 |
| P1-U10 | 2 天 | P0 | 每日任务创建数量限制（事务 + 锁 / 计数表）、边界场景 | 业务规则实现 |
| P1-U11 | 2 天 | P0 | 单元测试与集成测试：Jest、Supertest、测试数据库 | 测试套件 |
| P1-U12 | 3 天 | P0 | 项目收尾：代码审查、修复、文档 | 可验收项目 |
| P1-U13 | 2 天 | P0 | 阶段验收（按 PHASE_ACCEPTANCE_TEMPLATE）、阶段复盘、知识沉淀 | 验收记录 |
| **小计** | **30 天** | | | |

对应项目：[PROJECT_01_TASK_SYSTEM.md](PROJECTS/PROJECT_01_TASK_SYSTEM.md)。

## 六、第二阶段：LLM 应用工程（第 31–55 天，共 25 天）

| 单元 | 天数 | 层级 | 学习内容 | 产出 |
|---|---|---|---|---|
| P2-U1 | 2 天 | P1 | Token、Context Window、消息角色；成本与延迟的基本估算；开始每周需求观察 | 模型调用基线笔记 |
| P2-U2 | 2 天 | P0 | 模型 API 调用：官方 SDK、请求参数、错误类型 | 最小调用 Demo |
| P2-U3 | 3 天 | P0 | Prompt Engineering：系统提示、少样本、输出约束、失败模式 | Prompt 版本记录 |
| P2-U4 | 3 天 | P0 | Structured Output 与 Schema 校验（Zod / JSON Schema），模型输出不符时的处理 | 结构化输出模块 |
| P2-U5 | 3 天 | P0 | Tool Calling：工具定义、参数 Schema、调用-返回循环、错误回传 | 工具调用 Demo |
| P2-U6 | 3 天 | P0 | SSE 流式输出：服务端推送、客户端消费、断连处理 | 流式接口 |
| P2-U7 | 3 天 | P0 | 模型适配层与 LLM Gateway：统一接口、超时、有限重试、成本管理；多模型切换 / 限流为 P1 | Gateway 模块 |
| P2-U8 | 3 天 | P0 | 项目整合：AI 任务助手（分析任务 → 分类/标题/计划 → 流式 → 工具创建任务 → 成本与失败记录） | 项目验收 |
| P2-U9 | 3 天 | P0 | 测试、代码审查、阶段验收与复盘 | 验收记录 |
| **小计** | **25 天** | | | |

持续活动：P2-U1 起每周约 30 分钟需求观察，记录到 [REQUIREMENTS_LOG.md](REQUIREMENTS_LOG.md)。

对应项目：[PROJECT_02_AI_TASK_ASSISTANT.md](PROJECTS/PROJECT_02_AI_TASK_ASSISTANT.md)。

## 七、第三阶段：Agent 核心与 Runtime（第 56–90 天，共 35 天）

| 单元 | 天数 | 层级 | 学习内容 | 产出 |
|---|---|---|---|---|
| P3-U1 | 2 天 | P1 | Agent 基本概念：与普通 LLM 调用的区别、适用场景 | 概念笔记 |
| P3-U2 | 3 天 | P0 | Agent Loop 与 ReAct：思考-行动-观察循环、终止条件；独立实现最小循环 | 最小循环实现 + 测试 |
| P3-U3 | 3 天 | P0 | Tool Registry：注册、发现、元数据、参数 Schema 校验、返回结构与错误处理 | Tool Registry + 测试 |
| P3-U4 | 3 天 | P0 | 工具权限策略：服务端执行权限检查、参数范围、危险操作确认 | 权限策略 + 测试 |
| P3-U5 | 3 天 | P0 | Runtime 状态机：IDLE / RUNNING / WAITING_TOOL / PAUSED / COMPLETED / FAILED / CANCELLED 的合法转移 | 状态机 + 测试 |
| P3-U6 | 1 天 | P1 | Runtime 事件机制：基本事件记录，形成执行轨迹 | 事件记录 |
| P3-U7 | 4 天 | P0 | Harness：上下文装配、执行环境、策略约束、预算、超时、取消与恢复 | Harness + 测试 |
| P3-U8 | 2 天 | P1 | Context Manager：基本上下文预算、裁剪、固定信息保留 | 上下文管理 + 测试 |
| P3-U9 | 2 天 | P1 | Memory：短期上下文 + 简单持久化记忆、用户隔离 | Memory + 测试 |
| P3-U10 | 4 天 | P0 | Checkpoint：保存、中断、重新加载、恢复继续；已成功工具不无条件重复执行，副作用工具的执行记录 / 幂等键 | Checkpoint + 恢复测试 |
| P3-U11 | 3 天 | P1 | Skill：声明式 Markdown / 配置文件的发现、加载、调用；组合与复杂版本管理为 P2；不执行不可信任意代码 | 声明式 Skill Demo |
| P3-U12 | 2 天 | P0 | 异常控制：循环上限、超时、工具失败、预算耗尽 | 异常测试 |
| P3-U13 | 3 天 | P0 | 整合与验收：可运行、可测试、可恢复的最小单 Agent Runtime | 手写 Runtime 验收 |
| **小计** | **35 天** | | | |

持续活动：每周约 30 分钟需求观察。

对应项目：[PROJECT_03_AGENT_RUNTIME.md](PROJECTS/PROJECT_03_AGENT_RUNTIME.md)。

## 八、第四阶段：Agent 高级能力与生态（第 91–120 天，共 30 天）

| 单元 | 天数 | 层级 | 学习内容 | 产出 |
|---|---|---|---|---|
| P4-U1 | 2 天 | P0 | Embedding 基本原理：向量、相似度、模型选择与成本 | 向量检索 Demo |
| P4-U2 | 2 天 | P0 | Qdrant 基础操作：集合、写入、过滤、按用户身份的权限过滤 | Qdrant 接入 |
| P4-U3 | 3 天 | P0 | RAG 最小完整流程：文档导入、切片、Embedding、检索、组装上下文、带引用回答；不同切片策略的比较为 P1 | 检索管道 |
| P4-U4 | 3 天 | P0 | 基础检索质量评估：评估集、命中率 / 召回率、坏例分析；Reranking 重排为 P1 | 评估记录 |
| P4-U5 | 3 天 | P0 | MCP Client 接入至少一个 MCP Server；服务端工具权限校验；Resources / Prompts 实践为 P1 | MCP 集成 |
| P4-U6 | 4 天 | P0 | Prompt Injection 风险识别与基础防护；服务端越权检查；五类安全测试 | 防护策略 + 安全测试 |
| P4-U7 | 3 天 | P0 | Agent Evaluation：基本执行结果评估、可重复评估集；更完整回归测试为 P1 | 评估机制 |
| P4-U8 | 2 天 | P1 | 单 Agent 与 Multi-Agent 对照实验（任务完成率、成本、延迟、稳定性）；LangGraph 原理为 P2；复杂 Multi-Agent 架构为 P2 | 对照实验报告 |
| P4-U9 | 3 天 | P0 | 知识 Agent 项目整合 | 项目验收 |
| P4-U10 | 5 天 | P0 | 代码审查、测试补齐、阶段验收与复盘 | 验收记录 |
| **小计** | **30 天** | | | |

持续活动：每周约 30 分钟需求观察。

对应项目：[PROJECT_04_KNOWLEDGE_AGENT.md](PROJECTS/PROJECT_04_KNOWLEDGE_AGENT.md)。

## 九、第五阶段：生产级工程与部署（第 121–145 天，共 25 天）

| 单元 | 天数 | 层级 | 学习内容 | 产出 |
|---|---|---|---|---|
| P5-U1 | 2 天 | P0 | 单元与集成测试：测试分层、边界、可重复运行（Playwright 按需） | 测试分层 |
| P5-U2 | 2 天 | P0 | 结构化日志：请求 ID、用户 ID、事件类型、脱敏 | 日志规范与实现 |
| P5-U3 | 3 天 | P0 / P1 | 基础错误率、延迟、执行轨迹记录（P0）；基础 Metrics / Tracing（P1） | 可观测性基础 |
| P5-U4 | 3 天 | P0 / P1 | 超时、有限重试、幂等（P0）；限流、基础熔断（P1）；复杂熔断策略（P2） | 可靠性模块 |
| P5-U5 | 2 天 | P1 | 队列与故障恢复：理解原理；仅在存在实际异步任务需求时实现队列、重试、死信 | 队列 Demo（按需） |
| P5-U6 | 2 天 | P0 | Docker：镜像、多阶段构建、Docker Compose 本地环境 | Dockerfile + compose |
| P5-U7 | 1 天 | P0 | 环境变量与密钥管理 | 配置规范 |
| P5-U8 | 3 天 | P1 | Kubernetes 基础部署及回滚 Demo（Pod、Deployment、Service、ConfigMap、Secret、Ingress） | 部署清单 |
| P5-U9 | 2 天 | P0 / P1 | 至少一次完整部署、更新与回滚（P0，可基于 Docker）；K8s 滚动更新与回滚（P1） | 发布流程 |
| P5-U10 | 2 天 | P0 | GitHub Actions 基础 CI/CD：lint、测试、构建 | CI 流水线 |
| P5-U11 | 3 天 | P0 | Personal Agent Workspace 里程碑 M1：复用第三、四阶段必要能力，整合为可运行的 Agent 服务 | M1 验收 |
| **小计** | **25 天** | | | |

范围说明：Kubernetes 只要求基础部署，不要求专业运维能力；不深入 Service Mesh 或复杂集群调优。队列、熔断、K8s 不作为无条件必修的实现项。
持续活动：每周约 30 分钟需求观察。

对应项目：[PROJECT_05_PERSONAL_AGENT_WORKSPACE.md](PROJECTS/PROJECT_05_PERSONAL_AGENT_WORKSPACE.md) 里程碑 M1。

## 十、第六阶段：产品设计与独立交付（第 146–180 天，共 35 天）

| 单元 | 天数 | 层级 | 学习内容 | 产出 |
|---|---|---|---|---|
| P6-U1 | 3 天 | P0 | 需求发现：整理第二至第五阶段持续观察记录，形成候选问题清单并排序 | 问题清单 |
| P6-U2 | 3 天 | P0 | 用户调研：访谈提纲，完成至少 3 名潜在用户访谈或同等真实使用证据 | 访谈记录 |
| P6-U3 | 2 天 | P0 | 目标用户分析与问题验证：区分已验证需求、假设、待验证；允许调整或放弃原方向 | 需求验证表 |
| P6-U4 | 3 天 | P0 | MVP 定义与产品边界：只选一个高频、明确的核心场景；定义可观测指标 | MVP 范围文档 |
| P6-U5 | 3 天 | P0 | 用户流程与交互：MVP 核心流程、前端实现（React + TypeScript） | 用户流程 + 原型 |
| P6-U6 | 3 天 | P0 | 架构设计：复用前五阶段模块，只设计 MVP 必需组件；架构决策记录（ADR） | 架构文档 + ADR |
| P6-U7 | 2 天 | P1 | 成本评估：MVP 范围单次与规模成本估算、预算上限 | 成本模型 |
| P6-U8 | 8 天 | P0 | MVP 开发：复用已有模块，只开发验证核心场景必需的功能；端到端测试 | 可部署 MVP |
| P6-U9 | 4 天 | P0 | 部署上线、真实反馈收集与使用数据记录 | 上线记录 + 反馈 |
| P6-U10 | 4 天 | P0 | 基于反馈 / 指标的迭代，最终验收与总复盘 | 最终验收 |
| **小计** | **35 天** | | | |

对应项目：[PROJECT_05_PERSONAL_AGENT_WORKSPACE.md](PROJECTS/PROJECT_05_PERSONAL_AGENT_WORKSPACE.md) 里程碑 M2。

## 十一、阶段项目与里程碑检查点

| 里程碑 | 时间点 | 验收依据 |
|---|---|---|
| M1 多用户任务管理后端 | 第 30 天 | PROJECT_01 验收标准 + 阶段验收记录 |
| M2 AI 任务助手 | 第 55 天 | PROJECT_02 验收标准 + 阶段验收记录 |
| M3 手写 Agent Runtime | 第 90 天 | PROJECT_03 验收标准 + 阶段验收记录 |
| M4 知识 Agent | 第 120 天 | PROJECT_04 验收标准 + 阶段验收记录 |
| M5 生产级 Agent 服务 | 第 145 天 | PROJECT_05 里程碑 M1 验收标准 + 阶段验收记录 |
| M6 真实需求 MVP | 第 180 天 | PROJECT_05 里程碑 M2 验收标准 + 最终验收 |

## 十二、范围控制

- 先完成 P0，再投入 P1；P2 只要求理解与判断，不要求实现。
- P1/P2 不作为最终项目验收的硬性条件，除非真实需求明确需要。
- 不为了课程形式强行引入队列、熔断或 Kubernetes；若场景没有必要，说明原理和适用条件，使用更简单的实现。
- 不优先学习：Service Mesh、复杂集群调优、自训练模型、大范围框架调研、与本课程项目无关的新技术。
- Multi-Agent 不作为必选架构；第四阶段只做一次简单对照实验，没有明确收益则最终项目使用单 Agent。
- 最终产品方向由真实需求决定：可以仍是 Personal Agent Workspace，可以是其中一个更小的具体应用，可以是垂直 Agent；如果调研证明原方向价值不足，应调整甚至放弃原方向，并记录理由。
- 延期规则：最多顺延 30 天；延期期间不删减 P0 单元，只调整节奏。
