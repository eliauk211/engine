# engine

AI 全栈与 Agent 工程课程仓库：从后端工程基础出发，逐步构建 LLM 应用、Agent Runtime、RAG/MCP 与生产化部署能力，最终独立交付一个解决真实问题的 AI 产品。

## 从这里开始

- 课程总览：本文件下方「课程概览」；逐日安排与能力层级见 [ROADMAP.md](ROADMAP.md)
- 当前学习状态：[SESSION_STATE.md](SESSION_STATE.md)
- 真实进度：[PROGRESS.md](PROGRESS.md)
- 教学规范：[CURRICULUM_RULES.md](CURRICULUM_RULES.md)
- 导师总指令：[MASTER_PROMPT.md](MASTER_PROMPT.md)
- 知识地图：[KNOWLEDGE_MAP.md](KNOWLEDGE_MAP.md)
- 需求观察记录：[REQUIREMENTS_LOG.md](REQUIREMENTS_LOG.md)

## 目录结构

课程文档的存放位置：

```
engine/
├── README.md                 # 本文件：课程入口
├── MASTER_PROMPT.md          # AI 导师每次授课使用的总指令
├── STUDENT_PROFILE.md        # 学习者背景、能力基线与约束
├── ROADMAP.md                # 180 天路线图、能力层级与里程碑
├── KNOWLEDGE_MAP.md          # 知识地图：知识点 → 层级 → 状态 → 证据
├── PROGRESS.md               # 真实学习进度（只记录已发生的事实）
├── REVIEW_QUEUE.md           # 待复习 / 待补知识队列
├── SESSION_STATE.md          # 当前学习位置、已布置作业、下一步
├── CURRICULUM_RULES.md       # 教学规范、层级定义与课程维护规则
├── REQUIREMENTS_LOG.md       # 第二至第五阶段的需求观察记录
├── PHASES/                   # 六个阶段文档
│   ├── PHASE_01_BACKEND.md
│   ├── PHASE_02_LLM.md
│   ├── PHASE_03_AGENT_RUNTIME.md
│   ├── PHASE_04_AGENT_ADVANCED.md
│   ├── PHASE_05_PRODUCTION.md
│   └── PHASE_06_PRODUCT.md
├── PROJECTS/                 # 五个项目文档
│   ├── PROJECT_01_TASK_SYSTEM.md
│   ├── PROJECT_02_AI_TASK_ASSISTANT.md
│   ├── PROJECT_03_AGENT_RUNTIME.md
│   ├── PROJECT_04_KNOWLEDGE_AGENT.md
│   └── PROJECT_05_PERSONAL_AGENT_WORKSPACE.md
├── TEMPLATES/                # 四个模板
│   ├── DAILY_LEARNING_TEMPLATE.md
│   ├── KNOWLEDGE_NOTE_TEMPLATE.md
│   ├── CODE_REVIEW_TEMPLATE.md
│   └── PHASE_ACCEPTANCE_TEMPLATE.md
├── lessons/                  # 课堂笔记与作业存档
│   └── 01-backend-engineering/
├── project/                  # 实战项目源代码
│   ├── apps/
│   ├── packages/
│   └── docs/ADR/
├── resources/                # 实际使用过的参考资料
└── learning/                 # 早期初始化占位文档（已被本课程文档取代，仅作历史参考）
```

说明：课程文档（README、状态文档、PHASES、PROJECTS、TEMPLATES）在仓库根目录及各子目录；`learning/` 是早期占位文档，不作为进度依据。

## 课程概览

| 阶段 | 名称 | 天数 | 阶段项目 | 主要交付 |
|---|---|---|---|---|
| 第一阶段 | 后端工程与系统设计 | 30 | 多用户任务管理后端 | 分层清晰、权限隔离、并发正确的任务系统 |
| 第二阶段 | LLM 应用工程 | 25 | AI 任务助手 | 工程化的模型调用、结构化输出、工具调用、SSE、Gateway |
| 第三阶段 | Agent 核心与 Runtime | 35 | 手写单 Agent Runtime | 可运行、可测试、可恢复的最小单 Agent Runtime |
| 第四阶段 | Agent 高级能力与生态 | 30 | 知识 Agent | RAG、MCP Client 接入、安全测试、评估、Multi-Agent 对照实验 |
| 第五阶段 | 生产级工程与部署 | 25 | 生产级 Agent 服务（Personal Agent Workspace M1） | 测试、日志、可观测性基础、超时/重试/幂等、Docker、CI/CD、至少一次部署 |
| 第六阶段 | 产品设计与独立交付 | 35 | 面向真实需求的 MVP（Personal Agent Workspace M2） | 需求验证后的 MVP、部署、真实反馈、迭代 |
| **合计** | | **180 天** | | |

平均每天约 1.5 小时，总投入约 270 小时；允许最多延期 30 天（最晚 210 天内完成）。

## 技术栈

React + TypeScript、Node.js + NestJS、PostgreSQL、Prisma（同时掌握原生 SQL）、官方模型 SDK/API、先手写 Agent Runtime 再学 LangGraph、Qdrant、MCP、Jest / Supertest / Playwright（按需）、Docker、GitHub Actions、Kubernetes 基础。详见 [ROADMAP.md](ROADMAP.md) 与 [CURRICULUM_RULES.md](CURRICULUM_RULES.md)。

## 能力层级（P0 / P1 / P2）

每个知识点都标注层级，完整定义见 [CURRICULUM_RULES.md](CURRICULUM_RULES.md) 第三节：

| 层级 | 含义 | 要求 |
|---|---|---|
| P0 核心必会 | 项目核心路径会用到、出错会导致数据错误/安全问题/功能失败 | 必须编码 + 测试 + 项目验收 |
| P1 进阶实践 | 提升质量或效果，可在有限范围验证 | 理解原理 + 有限 Demo + 说明取舍 |
| P2 扩展了解 | 概念性、选型性或只有特定规模才需要 | 理解概念 + 判断是否适合项目，不要求实现 |

不是所有知识都是 P0；先完成 P0，再投入 P1；P2 只要求理解与判断。

## 使用方式

- 每次学习前读 [SESSION_STATE.md](SESSION_STATE.md)，确认当前位置、上次作业和下一步。
- 每次学习按 [MASTER_PROMPT.md](MASTER_PROMPT.md) 的六步流程推进：课程导读 → 知识讲解 → Demo 演示 → 实践任务 → 代码审查与总结 → 知识沉淀。
- 交作业后按 [TEMPLATES/CODE_REVIEW_TEMPLATE.md](TEMPLATES/CODE_REVIEW_TEMPLATE.md) 审查；未提交或未通过审查不算完成。
- 每次学习结束用 [TEMPLATES/DAILY_LEARNING_TEMPLATE.md](TEMPLATES/DAILY_LEARNING_TEMPLATE.md) 记录，用 [TEMPLATES/KNOWLEDGE_NOTE_TEMPLATE.md](TEMPLATES/KNOWLEDGE_NOTE_TEMPLATE.md) 写知识笔记。
- 每阶段末按 [TEMPLATES/PHASE_ACCEPTANCE_TEMPLATE.md](TEMPLATES/PHASE_ACCEPTANCE_TEMPLATE.md) 验收。
- 从第二阶段起每周约 30 分钟做需求观察，记录到 [REQUIREMENTS_LOG.md](REQUIREMENTS_LOG.md)。
- 重要技术决策记入 `project/docs/ADR/`。

## 当前进度

- 当前阶段：第一阶段——后端工程与系统设计（第 1 天 / 共 30 天）。
- 已完成：第一节课知识讲解（后端系统架构与请求处理流程：Controller、Service、Repository、DTO）。
- 待提交：任务一、任务二、任务三。未提交不得标记为完成。
- 下一步：提交任务一、任务二 → 学习 NestJS 工程结构与依赖注入 → 完成任务三。
