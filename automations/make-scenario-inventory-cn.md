# 工作流自动化清单 — 范例

> 基于真实生产环境的 Make.com 自动化场景清单抽象版，保留 11 个具代表性的 scenario，用于演示**如何为 ops 交接文档化自动化**——风险、系统依赖、硬编码值、坑点。
>
> 场景 ID（如 `4450517`）、字段名、webhook 等作为**结构示例**保留；真实 token、组织特定字符串、供应商名、客户标识已脱敏。
>
> **本文最有价值的部分可能是文末的"通用风险"清单** —— 这些模式适用于任何可视化自动化平台。

---

## 分类：AI / LLM

### 4450517 — Ask Gemini（通用 LLM 代理）

**用途：** 通用 LLM 代理。外部系统 POST prompt 到 webhook，拿回 completion。共享 AI 服务层，调用方无需各自持有凭据。

**数据流：**
1. Webhook 接收 `prompt_text`、`supplementary_instruction`、`variables`、`file`
2. LLM 模块发送两条 user message 到配置好的模型
3. Webhook Response 返回结果文本（HTTP 200）

**系统：** LLM API

**副作用：** 消耗 token。无数据库写入。

**硬编码：** Webhook hook ID、LLM connection ID、模型版本

**维护风险：**
- 模型弃用 —— preview/pinned 模型会被 retire
- 无 input validation —— 畸形 payload 静默通过
- 无速率/成本控制

---

### 4220265 — AI 提案生成（两阶段管道，阶段 2）

**用途：** 两阶段 AI 提案生成管道的第二阶段。接收阶段 1 的匹配结果，拉服务详情 + 客户 inquiry context，生成富文本提案，写回 inquiry 记录。

**数据流：**
1. Webhook 接收 `inquiry_id` 和 `match_result`（service IDs、clarifiedNeeds）
2. HTTP GET 内部 API 取完整 inquiry 数据
3. MongoDB 查 `services` 集合（`$in` 匹配 service IDs）
4. Regex 剥除非英文 locale 字段以减少 token 消耗
5. MongoDB 查 `ai-prompts` 取提案生成 prompt 模板
6. LLM 基于 prompt + 服务数据 + 客户 context 生成提案
7. 并行输出：(a) HTTP PUT 更新 inquiry（客户可见），(b) webhook 返回提案文本

**系统：** 内部 API（读+写）、MongoDB（`services` + `ai-prompts`）、LLM API

**副作用：**
- 更新客户可见的 inquiry 记录
- 消耗 LLM token

**硬编码：**
- 内部 API endpoint
- MongoDB 连接 + 集合
- Prompt 名（按字符串从 DB 读）
- 模型 + max tokens
- Locale regex（新语言如日韩捕不到）

**维护风险：**
- Prompt 在 DB 里改会静默影响输出质量
- HTTP PUT 失败但 webhook 仍返回 success —— 静默不一致
- 给 API 加 auth 会直接破坏 HTTP 模块

---

### 4270893 — 合规风险简评

**用途：** AI 合规/IP 风险评估。接收产品详情，从 MongoDB 取 prompt，调带搜索能力的 LLM（如 Perplexity Sonar，开启 web search）返回评估。

**数据流：**
1. Webhook 接收 `product_name` 等
2. MongoDB 查 `ai-prompts` 取风险评估 prompt
3. 带搜索 LLM（温度 0.7、web search on、medium context）生成评估
4. Webhook 返回文本

**系统：** MongoDB（`ai-prompts`）、LLM+搜索 API

**副作用：** 消耗 LLM 额度。无数据写入。

**硬编码：** MongoDB 连接+集合、prompt 名、模型、温度

**维护风险：**
- Prompt 文档重命名/删除会让 scenario 挂掉
- 模型名变更
- 无 timeout 处理 —— 慢响应时调用方可能超时
- 无 input validation

> **值得注意的模式：** 把 prompt 存在数据库（而不是 scenario 里）可以不改部署即改 prompt。代价：prompt 无版本控制，质量静默漂移。

---

## 分类：Customer-Pending 升级

### 4579461 — Customer-Pending 每日触发

**用途：** 日常 stall 订单升级。找等客户 3+ 天的 job，用 LLM 分拣（升级或跳过），为销售跟进创建 support ticket。

**数据流：**
1. 订单 DB 查 jobs：pending-type="Customer"、status="In-Process"、pending-time 字段非空
2. 代码模块算距今天数
3. Router：仅 day=3 时继续（**精确匹配**）
4. 调子场景 4579501（get_job_context）拿 task/comment/comm/document 聚合
5. LLM 分拣：ESCALATE（双语摘要）或 SKIP（带理由）
6. Skip 路径：清 tracking 字段、加内部 comment
7. Escalate 路径：MongoDB 查 sales agent → support 系统查用户 → 建 ticket，带复杂路由（标准订单 vs 特殊前缀 vs 兜底）

**条件逻辑：**
- Day = 3 精确匹配（⚠️ 不是 ≥ 3）
- LLM 响应以 "skip" 开头 → 清字段；否则 → 建 ticket
- 订单前缀路由：不同前缀走不同 assignee

**系统：** 订单 DB（读+写）、MongoDB（inquiry）、support ticketing（建 ticket）、LLM

**副作用：**
- 建 support ticket（每个升级 job 一个）
- 清 skipped job 的 tracking 字段
- 建内部 comment
- 消耗 LLM token

**硬编码：**
- Ticketing requester ID、group ID、custom field IDs
- VP URL 模式
- **Day 阈值 `3`（精确，不是 ≥）**
- 订单前缀模式
- MongoDB 数据库+集合

**维护风险：**
- **🔴 关键：day = 3 精确匹配** —— 等 4+ 天的 job 永远不会被升级。Scenario 哪天失败那个 job 就永久遗漏。应该是 `>= 3`。
- MongoDB actor 查找假设 inquiry 里有 sales 角色
- Ticketing group/requester ID 在 support 系统重组时会挂
- 订单前缀路由脆弱

> **值得注意的模式：** 子场景模式（`get_job_context`）把数据聚合与业务逻辑分离。日触发器管"何时何故"，子场景管"要哪些数据"。子场景可被其他场景复用。

---

### 4579501 — get_job_context（子场景）

**用途：** 可复用子场景（被 4579461 调用）。从订单 DB 聚合单个 job 的所有 context：tasks、internal comments、external comms、documents。返回单个 JSON blob。

**数据流：**
1. 接收 `{ job: record_id }`
2. 订单 DB 查 Tasks（by job）→ Aggregator 收集
3. 同上查 Internal Comments、External Comms、Documents
4. Return `{ tasks, internal_comments, external_comms, documents }`

**条件逻辑：** 无，纯数据聚合。

**系统：** 订单 DB（4 次只读查询）

**副作用：** 无（只读）。

**硬编码：** 订单 DB 的 object IDs 和 field 引用（40+ `field_*` 在 aggregator mapping 里）

**维护风险：**
- Field ID 耦合 —— schema 变要改多处 aggregator
- 无分页 —— 默认限制 100/查询。100+ tasks/comments 的 job context **静默截断**

---

## 分类：运营自动化

### 3302777 — Order Acknowledgement

**用途：** 主要的新订单处理管道。轮询新订单，查问卷状态，写跟踪表，标确认 task 完成，发客户确认邮件，改 job 状态，缺问卷时推 team 通知，某些服务类型触发特殊流程。

**数据流：**
1. 从 Google Sheet 单元格读最新处理到的 auto-ID
2. 订单 DB 查 auto_id > latest 的订单（limit 1000）
3. HTTP GET 内部 API（域名按订单 ID 前缀选择）
4. Router 按订单状态分：
   - **主路径：** 加 Sheet 跟踪行 → 查确认 task → 标完成 → 从 DB 读邮件模板 → 走 transactional email → 改 job 状态为 "QS Pending"
   - **缺问卷：** URL 含 placeholder → 建 team-comms 告警卡
   - **免费试用特殊：** 服务 ID 匹配 → 触发 transactional-email journey
   - **Auto-ID 水位：** 更新 Sheet 为已处理最高 ID

**条件逻辑（10+ 过滤器）：**
- 订单前缀路由
- 问卷状态 ≠ "Completed"
- Task 名含 "order acknowledgement/confirmation/acknowledgment"
- Placeholder 问卷检测
- 特定 service ID 匹配
- Auto-ID 水位比较

**系统：** Google Sheets、订单 DB、内部 API、transactional email provider、team-comms、transactional-email journey 工具

**副作用：**
- 跟踪表更新
- Task 完成标记
- Job 状态更新
- 客户确认邮件
- 缺问卷 team-comms 卡
- Journey 触发

**硬编码：** Google Sheet ID + 具体单元格、邮件模板 DB 记录 ID、订单 DB 所有 field ID、team-comms ID、邮件发件人、journey ID、service ID、3 个订单前缀模式

**维护风险（本清单中风险最高的 scenario）：**
- **🔴 内部 API 调用没有可见 auth** —— 一旦加 auth，整个 QS 检查就挂
- **🔴 前缀域名路由** —— 新订单 ID 格式可能路由到错误 API
- 邮件模板是单条硬编码 DB 记录 —— 被删 = 客户收到空邮件
- Task 名匹配依赖精确措辞
- Sheet 列位置按**索引**引用 —— 插一列即挂
- 水位单元格在批处理中途失败时会推进到部分已处理订单之后（静默数据丢失）

> **反模式：Sheet-as-state。** 用电子表格同时做水位和状态跟踪让 scenario 以非直观的方式脆弱。任何编辑 Sheet 的人（重排列、排序、粘贴）都可能破坏 scenario。

---

### 3445735 — Mark All Tasks As Complete

**用途：** 从邮件接收 job auto-ID，查该 job 的所有 task，逐个标完成，最后把 job 标 Complete 并强制分配默认 PM。

**数据流：**
1. Mailhook 收邮件 → regex 提取末尾数字为 job auto-ID
2. 订单 DB 查 job → 查该 job 所有 task
3. 迭代 task：设 "remaining work" = 0、"complete" = true
4. 最后一个 task 后：改 job 状态为 Complete，**强制**分配 PM 为硬编码用户 ID

**条件逻辑：** "最后一个 task" 过滤器确保只在所有 task 处理完后才更新 job

**系统：** 订单 DB（tasks + jobs）

**副作用：** 标 **所有** task 完成。设 job Complete。**即使已有其他 PM 也会被覆盖为硬编码的那一个**。

**硬编码：** PM 记录 ID（`<REDACTED_USER_ID>`）、所有订单 DB field ID

**维护风险：**
- **🔴 硬编码 PM** —— 那个人离职后，每个完成的 job 会得到无效 PM
- 邮件 body 解析的 regex 脆弱
- 零 task job 无验证

> **一个 scenario 里两个反模式：** (1) regex 解析邮件 body 作为集成接口，(2) 硬编码用户 ID 作为分配目标。任何一个单独都是定时炸弹。

---

### 4668608 — Job XXXXXX 一次性脚本

**用途：** 针对特定 job 的一次性脚本。设 PM + 状态为 "In-Process"。**不可复用。**

**数据流：** 4 次连续订单 DB 更新，全硬编码 record ID。

**维护风险：** 一次性。用完应禁用/删除。**它的"活跃"状态本身就是问题** —— 一次性 scenario 堆积会在清单里造成噪音。

> **反模式：一次性 scenario 保持 ON。** 如果你做一次性，排定自动禁用（或至少加 `[ONE-SHOT YYYY-MM-DD]` 前缀让后来者知道）。

---

## 分类：培训 / 访问控制

### 4661076 — 培训页加载器

**用途：** 培训 quiz 页的后端。根据 token 返回 quiz 内容（题目、章节、通过状态）。

**数据流：** Webhook → Datastore 按 token 查 → 返回 JSON

**副作用：** 无（只读）。

**硬编码：** Datastore ID、**CORS 设为 `*`**

**维护风险：**
- **🔴 CORS `*`** —— 任何 origin 都能调。对只读 quiz 内容 + token auth 的 endpoint 多半 OK，但邀请爬虫分析培训格式
- 无 token 验证 —— 无效 token 返空数据，不返错误

### 4655430 — 培训提交处理器

**用途：** 处理 quiz 提交。验 token（存在+未过期），算分，更新 session 记录。

**数据流：** Webhook → datastore 查 → token 验证 → 算分 → datastore 更新 → 返回 pass/fail

**条件逻辑：**
- Token 无效/过期 → 400
- Token 有效 → 算分+更新

**副作用：** 更新 datastore（pass/fail、score、attempts）。

**硬编码：** Datastore ID、80% 及格线、10 题固定格式

**维护风险：** 加减题要改算分公式。与 Page Loader 共享 datastore —— 耦合部署。

### 4663767 — 培训初始化（生成 session）

**用途：** 为未通过质量审核的用户生成 AI 培训材料。LLM 生成章节+quiz，存 datastore。

**数据流：** StartSubscenario → SetVariables（全 test 值）→ LLM 生成 JSON → parse → datastore 写 → 返回 URL

**副作用：** 创建 datastore 记录。

**硬编码：**
- **所有 test 值仍然存在**（test 订单 ID、test service ID、test 用户 ID）
- **localhost URL**
- **答案模式 A-B-C-D 循环**

**维护风险：**
- **🔴 全是 test 值** —— 生产前必须参数化
- **🔴 输出含 `localhost`** —— 不是生产就绪
- **🔴 固定答案模式（A,B,C,D,A,B,C,D,A,B）** —— 用户能背这个序列通过。三个问题任何一个都是 production-disqualifying。

> **反模式：生产 scenario 里留着 test 脚手架。** 标记为 `[Init]`/`[Setup]` 但仍有 `INV-TEST-001` 这类默认值的 scenario 没准备好。如果上线前无法参数化 input，就别 ON。

---

## 分类：其他集成

### 4668564 — 集成 webhook + transactional email

**用途：** 通用邮件发送 webhook。外部系统 POST 收件人/主题/正文，通过 transactional provider 发邮件。集中式邮件派发。

**数据流：** Webhook → transactional email 发送（配置好的发件人）→ webhook response 200

**副作用：** 发真实客户邮件。

**硬编码：** 发件人、webhook hook ID

**维护风险：**
- **🔴 Provider 连接过期会停掉所有自动化客户邮件**（包括上面依赖它的 Order Ack 流程）
- 接受 `bcc` 字段但未处理
- 无速率/验证 —— webhook URL 泄露即滥用向量

> **值得注意的模式：** 集中式邮件 webhook 让凭据轮换只需改一处。对任何有 >5 个发邮件 scenario 的组织都值这个间接层。

---

## 通用风险（本文最重要的部分）

这些是在清单中反复出现的风险。适用于任何可视化自动化平台。

1. **硬编码 ID 到处都是** —— webhook ID、datastore ID、Sheet ID、订单 DB record ID、支持系统 field ID。任何系统迁移或重组都会让 scenario 静默挂掉。

2. **API key 嵌在 scenario 里** —— 每次轮换要在每个 scenario、多个模块里逐个更新。用平台的 connection 功能；永远不要把 key 粘贴成字面量。

3. **Regex 依赖消息格式** —— Front 消息解析、邮件 body 解析。模板改 → 抽取静默失败。

4. **Google Sheet 作状态存储** —— 脆弱。列位置按**索引**引用；插一列即挂。有 Sheet 编辑权限的用户能在不自知的情况下破坏自动化。

5. **`[TEST]` scenario 仍在 ON** —— 标签不是强制。要么 promote 要么 disable。

6. **无去重** —— 多数 scenario 触发两次会产生重复输出（webhook retry、重跑、定时重入）。按 idempotency 设计：keyed state、skip-if-exists。

7. **用 webhook 链接 scenario** —— 一个 scenario POST 另一个的 webhook URL。URL 改了链子无错误断开。考虑改用平台的 subscenario 机制。

8. **集成逻辑里硬编码用户 email/ID** —— 创建人员依赖，员工流动时静默挂掉。

9. **生产里的 test 脚手架** —— 开发时有意义的默认值（`INV-TEST-001`、`localhost`）泄漏到生产输出。

10. **"synced" 标志的竞态** —— 在下游 API 调用**之前**设 `synced=true`，导致失败调用看起来也 synced。永远在**可能失败的事之后**再置位。

---

## 建议实践

做自己 scenario 的清单时用 `../tools/make-guide.md § Scenario Inventory Pattern` 里的模板。每个 scenario 记录：

- **做什么**（一句话）
- **触发**（webhook / 定时 / watch / on-demand）
- **触及系统** —— 涉及客户的要明确
- **硬编码值** —— 尤其 ID、key、regex、magic string
- **维护风险** —— 对静默挂掉的东西要诚实

一份维护良好的清单是你组织对员工流动的**保险单**。搭建这些 scenario 的人离开时，有了清单，接手的人不需要六个月的 discovery 期。
