# 项目二：AI 任务助手

> 所属阶段：第二阶段（第 31–55 天）。验收时间点：第 55 天（里程碑 M2）。
> 技术栈：在项目一基础上增加：官方模型 SDK/API、NestJS SSE、Zod（或等价 Schema 校验）。
> 层级定义见 [CURRICULUM_RULES.md](../CURRICULUM_RULES.md) 第三节；本项目以 P0 为必达目标，P1 做有限 Demo 或说明。本阶段开始每周约 30 分钟需求观察（见 [REQUIREMENTS_LOG.md](../REQUIREMENTS_LOG.md)）。

## 一、项目背景

项目一有了可靠的任务 API 后，本项目在它之上加入大模型能力：用户用自然语言描述一件事，AI 助手分析后生成任务分类、标题和计划，通过工具调用创建任务，并流式返回过程。目的是把模型调用工程化：Prompt、结构化输出、工具调用、流式输出、适配层、超时重试限流和成本记录。

## 二、业务需求

- 已登录用户输入一段自然语言描述（例如“下周三前给团队做一次季度复盘分享”）。
- AI 助手分析描述，输出：任务分类（category）、标题（title）、计划（plan，步骤列表）。
- 用户可以看到分析和生成过程（流式输出），不满意可取消。
- 助手通过工具调用把任务创建到用户自己的任务列表（复用项目一的 Service，走同样的校验、权限和每日上限）。
- 每次模型调用记录：模型、Token、成本、耗时、成功/失败状态、失败原因。
- 模型调用异常（超时、限流、非法输出、工具参数错误）有明确处理和用户可见错误。

## 三、功能范围

### 必须实现

| 编号 | 功能 | 层级 | 说明 |
|---|---|---|---|
| F1 | 任务分析 | P0 | 输入描述 → 分类、标题、计划 |
| F2 | 结构化输出 | P0 | 输出符合 Schema 并校验；非法输出有处理 |
| F3 | 流式输出 | P0 | SSE 推送分析过程与结果 |
| F4 | 工具调用 | P0 | 定义 create_task 工具；参数校验；调用项目一 Service 创建任务 |
| F5 | 模型适配层 / LLM Gateway | P0 | 统一接口；超时、有限重试、成本记录；多模型切换 / 限流为 P1 |
| F6 | 调用记录 | P0 | 记录 Token、成本、耗时、成功/失败状态 |
| F7 | 失败处理 | P0 | 非法输出、模型错误、超时、工具参数错误可恢复或明确失败 |
| F8 | 测试 | P0 | 覆盖上述异常路径 |
| F9 | Token / 成本估算基线 | P1 | 估算一次调用并记录 |
| F10 | 多模型切换、限流 | P1 | 至少一项有限 Demo 或说明 |

> P0 必须实现并通过测试；P1 为有限 Demo + 说明。

### 明确不做

- 多轮自主 Agent 循环（第三阶段）。
- RAG、MCP（第四阶段）。
- 前端界面（第六阶段；本阶段可用简单客户端或 curl 消费 SSE）。

## 四、非功能需求

- 模型密钥只通过环境变量注入。
- 模型调用只在 Gateway / Service 中发起，Controller 不直接调用模型。
- 重试只针对可重试错误，且有上限和退避。
- 流式输出有取消与断连处理。
- 工具创建任务复用项目一的 Service，不绕过权限与每日上限。
- 调用记录可查询、可汇总（按用户、按请求）。

## 五、系统架构

```
Client (SSE)
  │
  ▼
AssistantController  ──►  AssistantService
                              │
                    ┌─────────┼──────────────┐
                    ▼         ▼              ▼
              PromptBuilder  LLMGateway   ToolExecutor(create_task)
                              │              │
                              ▼              ▼
                       模型提供方 SDK   TasksService (项目一)
                                             │
                                             ▼
                                         PostgreSQL

LLMCallLog 表：记录每次调用
```

| 组件 | 职责 |
|---|---|
| AssistantController | SSE 连接、调用 Service、推送事件 |
| AssistantService | 编排分析流程、结构化输出、工具调用循环（简单版） |
| PromptBuilder | 组装 Prompt（版本化） |
| LLMGateway | 封装模型调用：统一接口、超时、重试、限流、成本 |
| ToolExecutor | 解析工具请求、校验参数、调用 TasksService |
| LLMCallLog Repository | 持久化调用记录 |

## 六、数据库设计

新增表（在项目一基础上）：

### llm_call_logs

| 字段 | 类型 | 约束 | 说明 |
|---|---|---|---|
| id | uuid | PK | |
| user_id | uuid | FK → users.id | 发起用户 |
| request_id | uuid | NOT NULL | 一次业务请求的关联 ID |
| provider | text | NOT NULL | 模型提供方 |
| model | text | NOT NULL | 模型名 |
| purpose | text | NOT NULL | 如 analyze_task / create_task_tool |
| prompt_tokens | integer | NULL | |
| completion_tokens | integer | NULL | |
| total_tokens | integer | NULL | |
| cost_usd | numeric | NULL | 估算成本 |
| latency_ms | integer | NULL | |
| status | text | NOT NULL | success / failed |
| error_type | text | NULL | timeout / rate_limit / invalid_output / tool_error 等 |
| retry_count | integer | NOT NULL, DEFAULT 0 | |
| created_at | timestamptz | NOT NULL | |

索引：`(user_id, created_at)`。

### tasks 扩展

- `tasks` 增加 `plan`（jsonb 或 text）字段保存 AI 生成计划。
- `tasks.category` 由 AI 填充。

### assistant_requests（可选）

记录一次分析请求的输入、输出、最终状态，便于追踪。

## 七、API 设计

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | /assistant/analyze | 输入描述，返回 SSE 流（或先创建请求再订阅流） |
| POST | /assistant/analyze/:requestId/cancel | 取消进行中的分析（可选） |
| GET | /assistant/calls | 当前用户的模型调用记录（分页） |

SSE 事件设计：

| 事件 | 数据 |
|---|---|
| `status` | 当前阶段（analyzing / generating / tool_calling） |
| `delta` | 生成的文本增量（如计划内容） |
| `result` | 结构化结果（category、title、plan） |
| `tool_call` | 工具调用请求（名称、参数） |
| `tool_result` | 工具执行结果（创建的任务 ID 或错误） |
| `error` | 错误码与信息（invalid_output、timeout、rate_limit、tool_error 等） |
| `done` | 结束 |

请求体示例：`{ "description": "..." }`。

## 八、关键技术难点

### 1. 结构化输出与校验

- 用 Schema（如 Zod）定义 `{ category, title, plan: string[] }`。
- 模型输出可能是坏 JSON、缺字段、类型错误；必须有校验和失败处理（重试一次或返回明确错误）。
- 业务校验（标题长度、分类合法值）仍在服务端。

### 2. 工具调用

- 定义 `create_task` 工具：参数 `{ title, description, category, plan }`。
- 模型请求调用 → 服务端校验参数 → 调用项目一 `TasksService.create` → 结果回传模型 → 模型给出最终回复。
- 工具失败（如每日上限已满）要如实回传，不能让模型假装成功。
- 工具调用同样受用户身份约束，不能创建到别人名下。

### 3. SSE 流式输出

- NestJS 中通过 `@Sse()` 或直接写响应流实现。
- 断连时取消模型请求；区分“用户取消”与“网络断开”。
- 流式输出与工具调用混合时的顺序管理。

### 4. 模型适配层 / LLM Gateway

- 接口：`generateStructured()`、`stream()`、`callWithTools()`。
- 超时：单次调用上限；重试：只重试 429 / 5xx / 网络超时，指数退避 + 上限；不重试 4xx 校验类错误。
- 限流：按用户或全局并发/频率限制。
- 成本：根据 usage 和价格表计算并记录。

### 5. 失败状态记录

- 每次调用无论成败都写 `llm_call_logs`。
- `error_type` 分类统一，便于统计。

## 九、开发任务拆分

| 任务 | 对应单元 | 层级 | 内容 | 交付物 |
|---|---|---|---|---|
| T1 | P2-U1 | P1 | Token / 成本估算基线 | 基线笔记 |
| T2 | P2-U2 | P0 | 最小模型调用 + 错误处理 | Demo |
| T3 | P2-U3 | P0 | 任务分析 Prompt 两个版本 | Prompt 记录 |
| T4 | P2-U4 | P0 | 结构化输出 Schema 与校验 | 模块 + 测试 |
| T5 | P2-U5 | P0 | create_task 工具与调用循环 | 工具模块 |
| T6 | P2-U6 | P0 | SSE 流式接口 | 流式接口 |
| T7 | P2-U7 | P0 | LLMGateway（超时/有限重试/成本记录）；多模型切换 / 限流为 P1 | Gateway + 测试 |
| T8 | P2-U8 | P0 | 整合 AI 任务助手（P0 功能） | 完整功能 |
| T9 | P2-U9 | P0 | 测试、审查、验收 | 验收记录 |

## 十、测试要求

- 结构化输出：非法 JSON、缺字段、类型错误 → 有处理且不崩溃。
- 模型错误：模拟超时、429、5xx → 有限重试后失败并记录。
- 工具调用：参数缺失/越界 → 校验失败；每日上限已满 → 工具错误回传。
- SSE：正常流、取消、断连。
- 成本记录：每次调用都写入，成功与失败都有记录。
- 不依赖真实模型即可跑通大部分测试（Gateway 可 Mock）。

## 十一、验收标准

**P0（必须通过）**
1. 输入描述后，能生成分类、标题、计划，并通过 Schema 校验。
2. 流式接口能推送 status / delta / result / done 等事件。
3. 工具调用创建的任务出现在当前用户任务列表中，且经过项目一全部规则（校验、隔离、每日上限）。
4. 模型调用经由 Gateway；超时、有限重试、成本记录都有实现。
5. `llm_call_logs` 有真实记录（成功与失败）。
6. 非法输出、超时、429、工具参数错误有测试。
7. 密钥通过环境变量管理。
8. 代码审查通过，阶段验收记录完成。

**P1（Demo 与说明）**
9. Token / 成本估算基线已写。
10. 多模型切换或限流：至少完成一项有限 Demo，或说明未采用的理由。

> 阶段内每周约 30 分钟需求观察，记录到 [REQUIREMENTS_LOG.md](../REQUIREMENTS_LOG.md)。

## 十二、可选扩展

- 可切换两个模型提供方，比较输出质量与成本。
- Prompt 版本对比记录。
- 按用户设置每日调用预算。
- 分析结果的缓存（相同描述复用）。

> 可选扩展不影响核心验收。
