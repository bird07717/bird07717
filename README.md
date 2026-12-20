<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
    <img alt="JiaHao Wang - AI Agent & Product Engineer" src="./assets/banner-light.svg" width="100%" />
  </picture>
</div>

<br />

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/pillars-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/pillars-light.svg" />
    <img alt="Engineering x Product Dual Core" src="./assets/pillars-light.svg" width="100%" />
  </picture>
</div>

<br />

### Selected Works

#### [ShipRAG](https://github.com/bird07717/ShipRAG) &nbsp;—&nbsp; 让 LLM 读完整份手册再回答，而不是对着碎片猜答案
> 面向工程现场的企业级知识库与技术支持问答平台 · `Python` `FastAPI` `Vue 3` `PostgreSQL/ParadeDB` `Redis/RQ`

- **产品**：针对长手册切片 RAG 断章取义痛点，设计零模型门禁、前置拒答、人工确认与 SSE 图文溯源，通过独立鉴权 API 低门槛接入。
- **技术**：实现「文档级双路召回 + 隐藏全文双 LLM 解耦」与版本化可回滚索引，沉淀 **40+ ADR**、**1,000+ 后端测试**与 **53 条黄金回归集**。

---

#### [Voice Canvas](https://github.com/bird07717/voice-canvas) &nbsp;—&nbsp; 将模糊语音创作收敛为可控画布协议
> 可控式语音绘图 AI Agent（七牛云实战作品） · `TypeScript` `React` `Konva` `FastAPI` `Controlled RAG`

- **产品**：把自然语言收敛为可编辑、可回溯的 `DrawCommand` 协议；语义选择器听懂“左边的树”等模糊指代，歧义时高亮追问确认。
- **技术**：设计「本地规则 → 模板 → 受控 RAG 工具调用」分层路由权衡速度与成本；引入 `ScenePlan` 构图约束，SVG 异常时降级为可编辑对象。

---

#### [DBwork](https://github.com/bird07717/DBwork) &nbsp;—&nbsp; 城市公交客流分析与智能调度 Agent 平台
> 面向真实交通运营场景的双角色 B 端 AI Web 平台 · `Vue 3` `Spring Boot` `FastAPI` `MySQL` `Redis`

- **产品**：拆分“游客免登录自然语言客流洞察”与“管理员线路/班次治理及 AI 调度建议”双视角业务闭环。
- **技术**：前后端与 AI 微服务三端解耦，结合 ECharts 与腾讯地图 GL 实现实时客流可视化与智能调度决策。

---

### Engineering Foundations

- **[GoTaskQueue](https://github.com/bird07717/GoTaskQueue)** — 基于 `Go · Redis Streams · PostgreSQL` 的高可靠异步任务队列（延迟调度 · 失败重试 · 死信队列 · 可观测性）
- **[AI Chat Groups](https://github.com/bird07717/ai_chatWeb)** — 基于 `Go · Gin · MySQL · Redis` 的工程化多角色 AI 群聊与文档分析系统（分层架构 · 集成测试 · GitHub Actions CI）

---

<div align="center">
  <sub>
    南通大学 2028 届本科（大三） · 两段企业级 AI 实习（海兰信 · 卓易科技）<br />
    <b>上海 · 杭州 · 深圳</b> &nbsp;|&nbsp; 每周 5 天，可实习 6 个月+ &nbsp;|&nbsp; <a href="mailto:2198215897@qq.com"><b>2198215897@qq.com</b></a>
  </sub>
</div>
