<div align="left">

# JiaHao Wang · 王家豪

**AI Agent & Product-Minded Engineer**  
*Turning probabilistic LLMs into reliable, controllable production systems.*

专注于 **AI Agent 架构设计、人机交互范式与全栈生产落地**——既从一线业务与用户体验出发定义产品边界，也用扎实的工程纪律将系统完整交付上线。

[![Location](https://img.shields.io/badge/Shanghai%20%2F%20Hangzhou-18181B?style=flat-square)](#)
[![Focus](https://img.shields.io/badge/AI%20Agent%20%C2%B7%20Product%20Engineering-1D4ED8?style=flat-square)](#selected-works)
[![Email](https://img.shields.io/badge/2198215897%40qq.com-3F3F46?style=flat-square&logo=maildotru&logoColor=white)](mailto:2198215897@qq.com)

</div>

---

### How I Think & Build

- **用产品边界驾驭模型的不确定性**  
  不为了用 AI 而堆模型。先拆解真实业务里的信任盲区与成本结构——用确定性门禁拦住低价值调用，用证据红线、前置拒答与人工确认机制，让 B 端用户敢在关键场景里放心使用 AI。
- **把模糊的生成体验，收敛成可控的交互协议**  
  好的 AI 产品不是“抽盲盒”。通过分层路由、语义歧义澄清、结构化执行协议与失败优雅降级，在速度、Token 成本与用户掌控感之间找到最优平衡。
- **兼具产品直觉与生产级工程纪律**  
  能走到一线访谈用户、写清 PRD 与状态机，也能独立扛起前后端全栈开发、ADR 架构沉淀、自动化回归测试与真实模型 Golden Set 评测，完整打通 `0 → 1 → 稳定运行`。

---

### Selected Works

#### [ShipRAG](https://github.com/bird07717/ShipRAG) — 让 LLM 读完整份手册再回答，而不是对着碎片猜答案
> 面向工程现场的企业级知识库与技术支持问答平台（已部署生产环境）

- **产品洞察**：传统切片 RAG 会把设备手册的操作步骤、适用前提与安全警告切散，导致模型“看片段猜答案”。ShipRAG 重构为 **「检索找对文档 + 隐藏全文双 LLM 读完整手册」**，将查询理解与回答生成彻底解耦。
- **可信与运维体验**：引入确定性零模型门禁、检索前超范围收口、图文混排 SSE 流式交付，以及版本化可回滚索引与独立鉴权 Assistant API，让非技术运营与外部业务都能低门槛接入。
- **工程纪律**：沉淀 **40+ 份 ADR 架构决策记录**、**49 个数据库迁移**、**1,000+ 后端测试**与 **53 个真实模型黄金回归用例**。  
`Python · FastAPI · Vue 3 · TypeScript · PostgreSQL/ParadeDB · Redis/RQ · MinIO`

---

#### [Voice Canvas](https://github.com/bird07717/voice-canvas) — 把语音创作收敛为“可编辑、可反悔”的确定性画布
> 可控式语音绘图 AI Agent（七牛云 × XEngineer 实战作品）

- **交互范式创新**：解决传统文生图“不可控、难局部微调”的痛点，所有自然语言指令统一收敛为结构化 `DrawCommand` 协议；内置语义选择器，支持“左边的树”“最大的气球”等模糊指代，遇歧义主动高亮追问确认。
- **架构权衡与优雅降级**：设计 **本地规则 → 场景模板 → 受 RAG 约束的 Function Calling → 开放创作** 分层路由权衡响应速度与成本；引入 `ScenePlan` 构图约束，SVG 校验失败时无缝复用同一规划降级为可编辑对象，保证创作永不中断。  
`TypeScript · React · Konva · FastAPI · Function Calling · Controlled RAG`

---

#### [DBwork](https://github.com/bird07717/DBwork) — 城市公交客流分析与智能调度 Agent 平台
> 面向真实交通运营场景的双角色 B 端 AI Web 平台

- **业务闭环设计**：拆分“游客免登录自然语言客流洞察”与“管理员线路/班次治理及 AI 调度建议”双视角体验，打通地图可视化、数据分析与智能决策链路。  
`Vue 3 · TypeScript · ECharts · Spring Boot · FastAPI · MySQL · Redis`

---

### Engineering Foundations

除了 AI 应用与产品设计，我同样重视高可靠后端基础设施与工程规范：

- **[GoTaskQueue](https://github.com/bird07717/GoTaskQueue)** — 基于 `Go · Redis Streams · PostgreSQL` 构建的高可靠异步任务队列，完整实现延迟调度、并发消费、失败重试、死信队列（DLQ）与可观测性。
- **[AI Chat Groups](https://github.com/bird07717/ai_chatWeb)** — 基于 `Go · Gin · MySQL · Redis` 的多角色 AI 群聊与文档分析系统，强调清晰分层架构、真实依赖集成测试与 GitHub Actions CI。

---

### Toolkit

| Dimension | Stack & Practices |
| :--- | :--- |
| **AI & Agent** | `Production RAG` · `Function Calling / Tool Use` · `Multi-tier Routing` · `Workflow / Skills` · `Golden Set Eval` · `Prompt & Context Engineering` |
| **Product & Craft** | `一线用户访谈与需求定义` · `交互协议与容错设计` · `B 端状态机与 RBAC 建模` · `ADR 架构决策` · `延迟 / Token 成本权衡` |
| **Full-Stack** | `Python (FastAPI)` · `Go (Gin)` · `Java (Spring Boot)` · `TypeScript` · `Vue 3` · `React` · `SSE / WebSocket` · `Konva` |
| **Data & Infra** | `PostgreSQL / pgvector` · `MySQL` · `Redis / RQ / Streams` · `RocketMQ` · `MinIO` · `Docker Compose` · `GitHub Actions` |

---

<div align="left">

南通大学 2028 届本科（大三），已有两段企业级 AI 研发实习经历（海兰信 · 卓易科技）。  
寻找 **上海 / 杭州** 长期实习（每周 5 天，6 个月+）——欢迎聊聊 **AI Agent 开发 / AI 应用工程 / FDE / 技术型 AI 产品**。

</div>
