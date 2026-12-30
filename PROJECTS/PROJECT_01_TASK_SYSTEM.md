# 项目一：多用户任务管理后端

> 所属阶段：第一阶段（第 1–30 天）。验收时间点：第 30 天（里程碑 M1）。
> 技术栈：Node.js + NestJS、PostgreSQL、Prisma、Jest、Supertest。
> 层级定义见 [CURRICULUM_RULES.md](../CURRICULUM_RULES.md) 第三节；本项目以 P0 为必达目标，P1 做有限 Demo 或说明。

## 一、项目背景

这是整个课程的基础项目。后续所有 AI 与 Agent 项目都会在它的 API、数据模型、权限体系和测试之上扩展（第二阶段的 AI 任务助手直接调用它创建任务）。目标是用一个真实业务系统，把分层架构、校验、数据库建模、事务并发、权限隔离和测试练扎实。

## 二、业务需求

- 用户注册并登录，获得访问令牌。
- 登录用户可以创建、查看、修改、删除自己的任务。
- 每个任务属于且只属于一个用户；用户之间数据完全隔离。
- 每个用户每天最多创建 100 个任务；超过上限时创建失败并返回明确错误。
- 并发请求下，每日上限不能被突破。
- 任务标题、描述等输入必须校验。
- 创建接口支持幂等（同一幂等键重复提交不产生重复任务）。

## 三、功能范围

### 必须实现

| 编号 | 功能 | 层级 | 说明 |
|---|---|---|---|
| F1 | 用户注册 | P0 | 邮箱 + 密码；密码哈希存储 |
| F2 | 用户登录 | P0 | 返回访问令牌；认证失败返回 401 |
| F3 | 任务 CRUD | P0 | 创建、按 ID 查询、列表（offset 分页）、更新、删除 |
| F4 | 用户权限隔离 | P0 | 所有任务查询与操作都限定当前用户；越权返回 404 或 403 |
| F5 | 每日创建上限 | P0 | 每用户每日最多 100 个任务；并发安全 |
| F6 | 参数校验 | P0 | DTO + 校验；错误统一格式 |
| F7 | 幂等创建 | P0 | Idempotency Key 支持 |
| F8 | 自动化测试 | P0 | 单元测试 + 集成测试 |

> 层级定义见 [CURRICULUM_RULES.md](../CURRICULUM_RULES.md) 第三节。本项目 P1 内容（EXPLAIN 优化、隔离级别深入、RBAC、Interceptor、cursor 分页）见阶段文档 [PHASE_01_BACKEND.md](../PHASES/PHASE_01_BACKEND.md)，只做有限 Demo 或说明。

### 明确不做（本阶段范围外）

- 前端界面。
- AI 分类（第二阶段）。
- 团队协作、共享任务。
- 缓存、消息队列。

## 四、非功能需求

- 所有用户资源查询必须带用户归属条件。
- 每日上限必须在并发下正确（并发测试证明）。
- 错误响应格式统一：`{ code, message, details? }`。
- 分页列表有稳定排序。
- 测试可在本地数据库上重复运行。
- 密钥通过环境变量配置。
- 密码不明文存储、不出现在日志中。

## 五、系统架构

```
Client
  │ HTTP
  ▼
NestJS
  ├── AuthModule       (注册、登录、认证 Guard)
  ├── UsersModule      (用户数据)
  ├── TasksModule      (任务 CRUD、每日上限)
  │     ├── Controller  只做 HTTP 转换
  │     ├── Service     业务规则、事务边界
  │     └── Repository  持久化（Prisma / 原生 SQL）
  └── Common           (DTO 校验管道、异常过滤器、响应拦截器)
  │
  ▼
PostgreSQL
```

分层职责：

| 层 | 职责 | 不该做 |
|---|---|---|
| Controller | 接收请求、调用 Service、转换响应 | 写业务规则、直接访问数据库 |
| Service | 业务规则、事务边界、调用 Repository | 处理 HTTP 细节、拼 SQL |
| Repository | 数据访问、查询封装 | 业务规则判断 |
| Guard | 认证、身份解析 | 业务规则 |
| Pipe / DTO | 输入校验与转换 | 业务规则（如上限） |
| Exception Filter | 统一错误响应 | 业务逻辑 |

## 六、数据库设计

### users

| 字段 | 类型 | 约束 | 说明 |
|---|---|---|---|
| id | uuid | PK | 用户 ID |
| email | text | UNIQUE, NOT NULL | 登录邮箱 |
| password_hash | text | NOT NULL | 密码哈希（bcrypt / argon2） |
| created_at | timestamptz | NOT NULL, DEFAULT now() | 创建时间 |

### tasks

| 字段 | 类型 | 约束 | 说明 |
|---|---|---|---|
| id | uuid | PK | 任务 ID |
| user_id | uuid | FK → users.id, NOT NULL | 所属用户 |
| title | text | NOT NULL | 标题 |
| description | text | NULL | 描述 |
| status | text | NOT NULL, CHECK / ENUM | todo / doing / done |
| category | text | NULL | 分类（第二阶段由 AI 生成） |
| created_at | timestamptz | NOT NULL | 创建时间 |
| updated_at | timestamptz | NOT NULL | 更新时间 |
| version | integer | NOT NULL, DEFAULT 1 | 乐观锁版本号（P1-U8 使用） |

### 索引与约束

- `tasks(user_id, created_at)` 复合索引：支持按用户分页查询与每日统计。
- `tasks(user_id, idempotency_key)` 唯一约束（或单独幂等表）：防止重复创建。
- 可选：`task_daily_counters(user_id, day, count)` 用于每日上限（见关键技术难点）。
- 外键 `ON DELETE CASCADE`：删除用户时清理任务。

### 原生 SQL 对照要求

- 至少写出并解释：按用户分页查询、每日任务计数、带版本号的更新。
- 每个复杂 Prisma 查询必须能对应到 SQL。

## 七、API 设计

| 方法 | 路径 | 说明 | 成功状态码 |
|---|---|---|---|
| POST | /auth/register | 注册 | 201 |
| POST | /auth/login | 登录 | 200 |
| GET | /auth/me | 当前用户 | 200 |
| POST | /tasks | 创建任务 | 201 |
| GET | /tasks | 任务列表（分页） | 200 |
| GET | /tasks/:id | 任务详情 | 200 |
| PATCH | /tasks/:id | 更新任务 | 200 |
| DELETE | /tasks/:id | 删除任务 | 204 |

请求与响应约定：

- 创建任务请求体：`{ title, description?, category?, idempotencyKey? }`。
- 分页参数：`page`、`pageSize`（或 cursor）；`pageSize` 有上限。
- 认证：`Authorization: Bearer <token>`。
- 错误响应：`400` 校验失败、`401` 未认证、`403` 无权访问、`404` 资源不存在或不属于当前用户、`409` 幂等冲突或上限冲突、`429` 可选限流。
- 幂等：同一用户重复提交相同 `idempotencyKey`，返回已创建任务，不产生新任务。
- 每日上限：超过 100 时返回明确错误码（如 `DAILY_TASK_LIMIT_EXCEEDED`）。

## 八、关键技术难点

### 1. 每天最多 100 个任务应放在哪一层

- **结论方向**（由学习者先分析，任务一）：这是业务规则，应放在 **Service 层**（并在事务内执行）；Controller 不做规则判断，Repository 只做数据访问。
- 原因：规则可能在多个入口复用（如第二阶段 AI 工具调用也走 Service）；Controller 难测试；放在 Repository 会与数据访问耦合。
- DTO / Pipe 做输入格式校验，不承担业务上限判断。

### 2. 并发下如何保证上限

- 单纯“先查数量再插入”在并发下会突破上限。
- 方案 A：事务 + 对用户计数行加锁。例如 `task_daily_counters(user_id, day, count)`，事务内 `SELECT ... FOR UPDATE`，检查 count < 100，插入任务并递增计数，提交。
- 方案 B：对用户行加锁（`SELECT ... FOR UPDATE`）后统计当日数量再插入，串行化同一用户的创建。
- 方案 C：唯一约束兜底（如每天第 101 个无法占用唯一槽位），作为保险。
- 要求：选一种主方案实现，并说明其他方案的取舍；必须用并发测试验证。

### 3. 幂等创建

- 同一 `idempotencyKey` 唯一约束；捕获冲突后返回已存在任务。
- 幂等键作用域：按用户。

### 4. 用户数据隔离

- 所有任务查询/更新/删除条件包含 `user_id = 当前用户`。
- 越权访问按 404 处理（不泄露资源是否存在）或按团队约定 403，需在文档中明确并统一。

### 5. 乐观锁

- 更新任务时使用 `version` 字段，`UPDATE ... WHERE id = ? AND version = ? AND user_id = ?`；失败返回冲突，由调用方重试。
- 说明何时用乐观锁、何时用悲观锁。

## 九、开发任务拆分

| 任务 | 对应单元 | 层级 | 内容 | 交付物 |
|---|---|---|---|---|
| T1 | P1-U1 | P0 | 任务一：每日上限放哪一层 + 并发分析 | 设计说明 |
| T2 | P1-U1 | P0 | 任务二：AI 任务创建模块职责与目录结构 | 设计说明 |
| T3 | P1-U2 | P0 | 搭建 NestJS 工程骨架（Auth、Users、Tasks 模块） | 项目骨架 |
| T4 | P1-U3 | P0 | 统一校验、错误响应、认证 Guard | 校验与错误处理 |
| T5 | P1-U4 | P0 | API 契约文档、分页、幂等设计 | API 文档 |
| T6 | P1-U5 | P0 | Prisma 数据模型与迁移 | Schema + 迁移 |
| T7 | P1-U6 | P1 | 查询与索引验证（EXPLAIN 记录） | 优化记录 |
| T8 | P1-U7 | P0 | 事务 Demo | 事务示例 |
| T9 | P1-U8 | P0 | 乐观锁、悲观锁实现与并发测试 | 并发实现 |
| T10 | P1-U9 | P0 | 注册、登录、认证、数据隔离 | 认证授权 |
| T11 | P1-U10 | P0 | 任务三：实现 `POST /tasks`（校验、保存、返回） | 创建接口 |
| T12 | P1-U10 | P0 | 每日上限实现与并发测试 | 上限实现 |
| T13 | P1-U11 | P0 | 单元测试与集成测试 | 测试套件 |
| T14 | P1-U12 | P0 | 代码审查与修复 | 修复记录 |
| T15 | P1-U13 | P0 | 阶段验收 | 验收记录 |

> 当前进度：T1、T2、T11 对应的作业（任务一、任务二、任务三）已布置未提交；其中任务三需在 P1-U2 之后完成。不得取消或重新布置这三个作业。

## 十、测试要求

- 单元测试：Service 层业务规则（上限判断、幂等处理、用户归属），Repository 可用 Mock。
- 集成测试（Supertest + 测试数据库）：
  - 注册 / 登录成功与失败。
  - 创建任务成功、校验失败、未认证。
  - 用户 A 无法读取/修改/删除用户 B 的任务。
  - 每日上限：并发发起 150 个创建请求，成功数恰为 100（假设当日尚未创建）。
  - 幂等：同一幂等键并发提交，只产生一个任务。
  - 更新任务的乐观锁冲突。
- 关键路径测试必须可重复运行。

## 十一、验收标准

**P0（必须通过）**
1. 注册、登录、`GET /auth/me` 可用，密码哈希存储。
2. 任务 CRUD 可用，所有接口经过参数校验。
3. 用户数据隔离：有测试证明 A 不能访问 B 的任务。
4. 每日上限：有实现、有并发测试、有对方案取舍的书面说明。
5. 幂等创建：有实现和测试。
6. 数据库有主键、外键、唯一约束与索引，Prisma 迁移可执行。
7. 能解释分层职责、每日上限所在层次、锁的选择与事务边界。
8. 单元测试与集成测试通过。
9. 错误响应格式统一。
10. 代码审查通过，阶段验收记录完成。

**P1（Demo 与说明）**
11. 有一份查询优化记录（EXPLAIN 前后对比）。
12. 能解释隔离级别对并发结果的影响。
13. 能说明 RBAC、Interceptor、cursor 分页的适用场景与取舍（实现与否均可）。

## 十二、可选扩展

- 任务标签（多对多关系）。
- 任务筛选与排序参数。
- Refresh Token。
- 限流（按用户）。
- 审计日志。

> 可选扩展只在核心验收通过后做，且不挤占后续阶段时间。
