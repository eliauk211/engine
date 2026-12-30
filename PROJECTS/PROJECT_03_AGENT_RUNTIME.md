# 项目三：手写单 Agent Runtime

> 所属阶段：第三阶段（第 56–90 天）。验收时间点：第 90 天（里程碑 M3）。
> 技术栈：Node.js + TypeScript（嵌入 NestJS 项目），PostgreSQL（Checkpoint、Memory 持久化），项目二的 LLM Gateway 与 Tool Calling。

## 一、项目背景

前两阶段已经有了可靠的业务后端和工程化的模型调用。本项目要求**不依赖现成 Agent 框架**，从零实现一个最小可用的单 Agent Runtime，把 Agent 的每个核心机制用代码实现出来：循环、工具注册与权限、状态机、事件、Harness、上下文管理、记忆、检查点、Skill 和异常控制。这是整个课程的技术核心。

## 二、业务需求

- 一个 Agent 会话可以接收用户任务，反复调用模型和工具，直到完成任务或达到终止条件。
- Agent 能使用已注册的工具（至少包含项目一的 create_task、list_tasks 等）。
- 工具调用前必须经过参数校验与权限策略；越权或危险操作被拒绝。
- Runtime 的每次状态变化都产生事件；事件形成可查询的执行轨迹。
- 运行时受 Harness 约束：迭代次数、Token、费用、时间预算；超时、取消可中断执行。
- 执行状态可持久化为 Checkpoint；中断后能从 Checkpoint 恢复继续。
- Agent 有短期记忆（会话内）和长期记忆（跨会话）；记忆按用户隔离。
- Skill 可以从目录动态发现、加载、调用、组合，并有版本记录。
- 任何异常（循环失控、预算耗尽、工具失败、超时、取消）都有确定的状态与结果。

## 三、功能范围

### 必须实现

| 编号 | 功能 | 说明 |
|---|---|---|
| F1 | Agent Loop | 思考 → 工具调用 → 观察 → 再思考；无框架 |
| F2 | Tool Registry | 注册、发现、元数据、参数 Schema 校验 |
| F3 | 工具权限策略 | 按用户/角色限制工具；参数范围；危险操作确认 |
| F4 | 生命周期状态机 | IDLE / RUNNING / WAITING_TOOL / PAUSED / COMPLETED / FAILED / CANCELLED |
| F5 | 事件机制 | 结构化事件；执行轨迹 |
| F6 | Harness | 上下文装配、策略约束、预算、超时、中断与恢复 |
| F7 | Context Manager | 窗口预算、裁剪、摘要、固定信息保留 |
| F8 | Memory | 短期 / 长期；写入、检索、遗忘、用户隔离 |
| F9 | Checkpoint | 持久化与恢复 |
| F10 | Skill 系统 | 定义、发现、加载、调用、组合、版本 |
| F11 | 异常控制 | 循环上限、预算耗尽、工具失败、超时、取消 |
| F12 | 测试 | 覆盖上述机制与异常 |

### 明确不做

- 多 Agent 协作（第四阶段对照实验后再决定）。
- 向量检索、RAG、MCP（第四阶段）。
- 完整的前端界面。

## 四、非功能需求

- 不引入 LangChain、LangGraph 或任何现成 Agent 框架来实现核心循环。
- Runtime 与模型、工具、存储解耦：模型走 Gateway 接口，工具走 Tool 接口，存储走 Repository 接口，便于测试。
- 测试不依赖真实模型：可用 FakeModel / FakeTool。
- 状态、事件、Checkpoint 均可查询。
- 用户隔离：工具、记忆、会话都按用户隔离。

## 五、系统架构

```
        ┌──────────────────────────── Harness ────────────────────────────┐
        │ 上下文装配 · 执行环境 · 策略约束 · 预算(迭代/Token/费用/时间) · 超时 · 中断恢复 │
        │                                                                 │
        │   ┌──────────────────────── Agent Runtime ────────────────────┐    │
        │   │  StateMachine  ──  AgentLoop(ReAct)                        │    │
        │   │      │                 │                                   │    │
        │   │      ▼                 ├── LLMGateway (项目二)             │    │
        │   │  EventBus              ├── ContextManager                  │    │
        │   │      │                 ├── ToolExecutor ── ToolRegistry    │    │
        │   │      ▼                 │                    └ PermissionPolicy │
        │   │  TraceStore            ├── Memory                        │    │
        │   │                        └── SkillLoader                   │    │
        │   └───────────────────────────────────────────────────────────┘    │
        └─────────────────────────────────────────────────────────────────┘
                │ 读写
                ▼
           PostgreSQL（sessions / messages / checkpoints / memories / traces / skills 元数据）
```

模块边界：

| 模块 | 职责 | 不负责 |
|---|---|---|
| Runtime | 驱动状态机与循环 | 预算策略、上下文裁剪策略 |
| Harness | 约束与保障：预算、超时、策略、上下文装配 | 具体循环细节 |
| ContextManager | 构造模型输入、裁剪、摘要 | 调用模型 |
| ToolRegistry / Executor | 工具注册、校验、执行 | 决定是否允许（权限策略负责） |
| PermissionPolicy | 是否允许该用户调用该工具及参数 | 执行工具 |
| Memory | 记忆读写 | 决定何时记（Runtime/Harness 决定） |
| CheckpointStore | 保存与恢复状态 | 业务幂等 |
| SkillLoader | 发现与加载 Skill | 执行 Skill（Runtime 执行） |
| EventBus | 发布与记录事件 | 决定流程 |
| StateMachine | 合法状态转移 | 判断业务完成 |

## 六、数据库设计

### agent_sessions

| 字段 | 说明 |
|---|---|
| id (uuid, PK) | 会话 ID |
| user_id (uuid, FK) | 所属用户 |
| status | idle / running / paused / completed / failed / cancelled |
| created_at / updated_at | |

### agent_checkpoints

| 字段 | 说明 |
|---|---|
| id (uuid, PK) | |
| session_id (FK) | 会话 |
| step | 步骤序号 |
| state | 状态机的状态 |
| messages (jsonb) | 截至当前的上下文消息 |
| pending_tool_call (jsonb, null) | 待执行的工具调用 |
| budget_used (jsonb) | 迭代、Token、费用、时间用量 |
| created_at | |

索引：`(session_id, step)`。

### agent_messages

| 字段 | 说明 |
|---|---|
| id (uuid, PK) | |
| session_id (FK) | |
| role | system / user / assistant / tool |
| content (jsonb) | 消息内容 |
| created_at | |

### agent_memories

| 字段 | 说明 |
|---|---|
| id (uuid, PK) | |
| user_id (FK) | 用户隔离 |
| kind | short_term / long_term |
| content | 记忆内容 |
| source_session_id | 来源会话 |
| expires_at (null) | 过期时间 |
| created_at | |

索引：`(user_id, kind)`。

### agent_traces

| 字段 | 说明 |
|---|---|
| id (uuid, PK) | |
| session_id (FK) | |
| seq | 序号 |
| event_type | step_started / llm_call / tool_call / tool_result / state_changed / error / completed |
| payload (jsonb) | 事件数据（含耗时、Token 等） |
| created_at | |

### skills

| 字段 | 说明 |
|---|---|
| id (uuid, PK) | |
| name | Skill 名 |
| version | 版本 |
| path / definition (jsonb) | 定义与位置 |
| enabled | 是否启用 |
| created_at | |

## 七、API 设计

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | /agent/sessions | 创建会话 |
| POST | /agent/sessions/:id/run | 运行（可流式返回事件） |
| POST | /agent/sessions/:id/cancel | 取消 |
| GET | /agent/sessions/:id | 会话状态 |
| GET | /agent/sessions/:id/trace | 执行轨迹 |
| GET | /agent/sessions/:id/checkpoints | 检查点列表 |
| POST | /agent/sessions/:id/resume | 从最近 Checkpoint 恢复 |
| GET | /agent/tools | 当前用户可用工具列表 |
| GET | /agent/skills | 可用 Skill 列表 |

事件（与 Runtime 事件对应）：`step_started`、`llm_call`、`tool_call`、`tool_result`、`state_changed`、`context_trimmed`、`error`、`completed`。

## 八、关键技术难点

### 1. 无框架的 Agent Loop

- 自己组织消息列表、模型调用、工具调用、观察回填、终止判断。
- 终止：模型给出最终答复且无工具请求；或达到迭代上限；或预算耗尽；或取消；或不可恢复错误。
- 不能相信模型说“完成了”，要结合状态和观察。

### 2. 状态机

完整状态转移表（示例）：

| 当前状态 | 事件 | 下一状态 |
|---|---|---|
| IDLE | run | RUNNING |
| RUNNING | 模型请求工具 | WAITING_TOOL |
| RUNNING | 模型给出最终答复 | COMPLETED |
| RUNNING | 错误 / 超时 / 预算耗尽 | FAILED |
| RUNNING | cancel / pause | CANCELLED / PAUSED |
| WAITING_TOOL | 工具执行完成 | RUNNING |
| WAITING_TOOL | 工具失败且可恢复 | RUNNING（错误回传模型） |
| WAITING_TOOL | 工具失败且不可恢复 | FAILED |
| PAUSED | resume | RUNNING |
| PAUSED | cancel | CANCELLED |
| 任意非终态 | timeout | FAILED |
| COMPLETED / FAILED / CANCELLED | 任何 | 拒绝（非法转移） |

### 3. Harness 与预算

- 四种预算：最大迭代次数、Token 上限、费用上限、时间上限。
- 每次模型调用、工具调用前检查预算；耗尽即终止并记录原因。
- 超时：整体超时 + 单次调用超时。
- 中断：用户取消信号传递给循环与模型流。
- 恢复：从 Checkpoint 恢复后继续，预算与步骤续接。
- 策略约束：危险工具调用前需要确认或禁止。

### 4. Context Manager

- 预算分配：系统提示与工具 Schema 固定保留；历史消息按时间与相关度裁剪；旧消息摘要。
- 裁剪事件进入轨迹。
- 估算 Token（可近似）。

### 5. Memory

- 短期：当前会话消息；长期：跨会话摘要/事实。
- 写入时机：会话结束、用户显式要求、关键信息。
- 检索：长期记忆按用户 + 关键词/相关性（本阶段可先关键词，第四阶段接向量）。
- 遗忘：过期、用户删除、隐私清理。

### 6. Checkpoint 与幂等

- 保存时机：每次状态转移或每个步骤后。
- 恢复：从最后 Checkpoint 继续；已完成的工具调用不重复执行（记录已执行步骤 / 幂等键）。
- 讨论：恢复后副作用重复的问题与处理。

### 7. Skill

- 定义格式（如 Skill 目录下的 `SKILL.md` + 元数据）：名称、版本、说明、需要的工具、提示、示例。
- 发现：扫描 skills 目录或注册表；按需加载，避免全部进上下文。
- 调用：加载后作为工具或提示片段被 Runtime 使用。
- 组合：多个 Skill 协作的规则。
- 版本：每次变更有记录，可回滚。

## 九、开发任务拆分

| 任务 | 对应单元 | 内容 | 交付物 |
|---|---|---|---|
| T1 | P3-U1 | Agent 适用场景清单 | 笔记 |
| T2 | P3-U2 | 最小 Agent Loop（FakeModel 可测） | Loop + 测试 |
| T3 | P3-U3 | Tool Registry + 参数校验 | Registry + 测试 |
| T4 | P3-U4 | 权限策略 | Policy + 测试 |
| T5 | P3-U5 | 状态机 | StateMachine + 测试 |
| T6 | P3-U6 | 事件总线与轨迹 | EventBus + Trace |
| T7 | P3-U7 | Harness（预算/超时/中断/恢复） | Harness + 测试 |
| T8 | P3-U8 | Context Manager | 上下文管理 + 测试 |
| T9 | P3-U9 | Memory | Memory + 测试 |
| T10 | P3-U10 | Checkpoint 与恢复 | Checkpoint + 测试 |
| T11 | P3-U11 | Skill 系统 | Skill + 测试 |
| T12 | P3-U12 | 异常控制 | 异常测试 |
| T13 | P3-U13 | 整合、审查、验收 | 验收记录 |

## 十、测试要求

- 用 FakeModel / FakeTool 实现不依赖网络的测试。
- 循环：正常完成、达到迭代上限、预算耗尽、取消。
- 工具：合法调用、非法参数、越权调用、执行失败。
- 状态机：合法转移、非法转移被拒。
- 事件：每步都有对应事件，轨迹完整。
- Context Manager：超长上下文触发裁剪，固定信息保留。
- Memory：写入、检索、删除、用户隔离。
- Checkpoint：保存后中断，恢复继续；不重复已完成的副作用。
- Skill：动态发现、加载、调用、组合、版本记录。
- 超时：整体超时与单次调用超时。

## 十一、验收标准

1. Agent Loop 无现成框架依赖，代码可读、可测。
2. 至少 3 个工具注册；参数校验生效。
3. 权限策略：越权调用被拒绝并有轨迹记录。
4. 状态机完整；非法转移被拒。
5. 事件机制产出完整执行轨迹，可查询。
6. Harness 预算（迭代/Token/费用/时间）生效；超时可中断；取消可生效。
7. Context Manager 在超长上下文时裁剪并保留固定信息。
8. Memory 可写入、检索、删除，用户隔离。
9. Checkpoint 可持久化与恢复；恢复不重复副作用。
10. Skill 可动态加载、调用、组合、版本记录。
11. 异常测试全部通过。
12. 代码审查通过，阶段验收记录完成。

## 十二、可选扩展

- 流式输出事件（SSE）。
- 基于向量的长期记忆检索（第四阶段做）。
- 多模型策略（按任务选择模型）。
- Skill 的依赖声明与冲突检测。

> 可选扩展不影响核心验收。
