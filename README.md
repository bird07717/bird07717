<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
    <img alt="JiaHao Wang - AI Agent & Product Engineer" src="./assets/banner-light.svg" width="100%" />
  </picture>
</div>

<br />

### Engineering × Product — 双核能力

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>AI Agent 与全栈工程深度</strong><br />
      <sub>把概率性的大模型变成稳定、可观测、可回滚的生产系统</sub>
      <br /><br />
      • <b>生产级 RAG 架构</b>：文档级双路召回、隐藏全文双 LLM 解耦、版本化索引治理与模型身份指纹校验<br />
      • <b>可控 Agent 编排</b>：分层意图路由、Function Calling / 受控 RAG 约束、AI Skills 与企业 Workflow 落地<br />
      • <b>全栈与工程纪律</b>：<code>Python / Go / Java / TypeScript</code> 端到端交付、ADR 决策沉淀、千级自动化测试与 Golden Set 回归评测
    </td>
    <td width="50%" valign="top">
      <strong>AI 产品思维与业务闭环</strong><br />
      <sub>从真实一线痛点出发定义产品边界，拒绝“为了套壳而 AI”</sub>
      <br /><br />
      • <b>需求洞察与方案定义</b>：深入产线与业务方访谈，独立完成 PRD、交互原型、B 端状态机与 RBAC / 多租户建模<br />
      • <b>AI 交互范式与容错</b>：确定性零模型门禁、前置拒答红线、语义歧义高亮追问确认与失败优雅降级<br />
      • <b>商业权衡与指标驱动</b>：平衡首字延迟、Token 成本与可信体验，围绕真实业务周期与评测指标持续迭代
    </td>
  </tr>
</table>

---

### Selected Works · 代表作策展

<table>
  <tr>
    <td colspan="2" valign="top">
      <b><a href="https://github.com/bird07717/ShipRAG">ShipRAG</a></b> &nbsp;·&nbsp; <em>让 LLM 读完整份手册再回答，而不是对着几段碎片猜答案</em>
      <br />
      <sub>面向工程现场的企业级知识库与技术支持问答平台（已部署生产环境）</sub>
      <br /><br />
      <b>产品设计</b> — 切中长篇设备手册切片 RAG“断章取义、丢失操作前提与警告”的现场痛点；引入确定性门禁拦截寒暄（零模型消耗）、检索前超范围收口、人工确认门禁、图文混排 SSE 流式溯源，以及独立鉴权 Assistant API，让业务方低门槛接入并敢于信任。<br />
      <b>技术实现</b> — 设计「检索找对文档 + 隐藏全文双 LLM 读完整手册」链路，构建 RQ 异步版本化可回滚索引与模型指纹校验；沉淀 <b>40+ ADR 架构决策记录</b>、<b>49 个数据库迁移</b>、<b>1,000+ 后端测试</b>与 <b>53 条真实模型黄金回归集</b>。<br /><br />
      <code>Python</code> <code>FastAPI</code> <code>Vue 3</code> <code>TypeScript</code> <code>PostgreSQL / ParadeDB</code> <code>Redis / RQ</code> <code>MinIO</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/bird07717/voice-canvas">Voice Canvas</a></b><br />
      <sub>可控式语音绘图 AI Agent · 七牛云实战作品</sub>
      <br /><br />
      <b>产品交互</b> — 解决传统文生图“抽盲盒、难局部微调”痛点；所有语音指令收敛为可编辑、可回溯的 <code>DrawCommand</code> 协议，语义选择器支持“左边的树”等模糊指代并在歧义时高亮追问确认。<br /><br />
      <b>技术架构</b> — 设计「本地规则 → 场景模板 → 受 RAG 约束 Function Calling → 开放创作」分层路由权衡速度与成本；引入 <code>ScenePlan</code> 构图约束，SVG 校验失败时复用同一规划无缝降级为可编辑对象。<br /><br />
      <code>TypeScript</code> <code>React</code> <code>Konva</code> <code>FastAPI</code> <code>Controlled RAG</code>
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/bird07717/DBwork">DBwork</a></b><br />
      <sub>城市公交客流分析与智能调度 Agent 平台</sub>
      <br /><br />
      <b>产品闭环</b> — 面向真实城市公交运营场景设计双角色体验：游客端免登录即可通过自然语言助手洞察线路与客流；管理端闭环治理线路、车辆、班次数据并获取 AI 调度建议。<br /><br />
      <b>技术架构</b> — 前后端与 AI 微服务三端解耦（Vue 3 + Spring Boot + FastAPI），结合 ECharts、腾讯地图 GL、MySQL 与 Redis 实现实时可视化分析与智能决策。<br /><br />
      <code>Vue 3</code> <code>Spring Boot</code> <code>FastAPI</code> <code>MySQL</code> <code>Redis</code> <code>ECharts</code>
    </td>
  </tr>
</table>

### Engineering Foundations · 底层工程底座

<table>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/bird07717/GoTaskQueue">GoTaskQueue</a></b><br />
      <sub>高可靠分布式异步任务队列引擎</sub><br /><br />
      基于 <code>Go · Redis Streams · PostgreSQL</code> 实现任务提交、延迟调度、Worker 并发消费、失败重试、死信队列（DLQ）与全链路可观测性，验证高可靠后端基础设施功底。
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/bird07717/ai_chatWeb">AI Chat Groups</a></b><br />
      <sub>工程化多角色 AI 群聊与文档分析系统</sub><br /><br />
      基于 <code>Go · Gin · MySQL · Redis</code> 构建的分层架构应用，完整覆盖会话隔离、多格式文档分析、Token 统计、真实依赖集成测试与 GitHub Actions CI 流水线。
    </td>
  </tr>
</table>

---

<div align="center">
  <sub>
    南通大学 2028 届本科（大三） · 两段企业级 AI 实习经历（海兰信 · 卓易科技）<br />
    求职意向：<b>AI Agent 开发 / AI 应用工程 / FDE / 技术型 AI 产品（实习）</b> · <b>上海 / 杭州 / 深圳</b> · 每周 5 天，可实习 6 个月+<br /><br />
    <a href="mailto:2198215897@qq.com"><b>2198215897@qq.com</b></a> &nbsp;·&nbsp; <a href="https://github.com/bird07717?tab=repositories"><b>All Repositories</b></a>
  </sub>
</div>
