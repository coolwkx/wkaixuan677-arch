# 你好，我是 wkx 👋

**LLM Agent 工程师 · Agent 评测体系 · Browser / GUI Agent 可靠性 · 本地优先 AI 工具链**

[![Runtime CI](https://github.com/coolwkx/browser-agent-runtime-lite/actions/workflows/ci.yml/badge.svg)](https://github.com/coolwkx/browser-agent-runtime-lite/actions/workflows/ci.yml)
[![Eval Lab CI](https://github.com/coolwkx/agent-eval-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/coolwkx/agent-eval-lab/actions/workflows/ci.yml)
[![Eval Studio CI](https://github.com/coolwkx/agent-eval-studio/actions/workflows/ci.yml/badge.svg)](https://github.com/coolwkx/agent-eval-studio/actions/workflows/ci.yml)
[![Research CI](https://github.com/coolwkx/open-source-research-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/coolwkx/open-source-research-agent/actions/workflows/ci.yml)
[![Tech Blog](https://img.shields.io/badge/Tech%20Blog-online-brightgreen.svg)](https://coolwkx.github.io/tech-blog/)

> **我长期聚焦一个核心工程问题：**
> 如何让 Agent 的每一步执行都绑定**可观察证据**，并在上线前通过**统计显著性 + 因果归因 + 人工校准**证明它真正完成了用户目标，而不是“跑完没有报错”？

**3 分钟快速浏览：** [可视化评测工坊（Eval Studio）](https://github.com/coolwkx/agent-eval-studio) · [统计评测工具链（Eval Lab）](https://github.com/coolwkx/agent-eval-lab) · [可靠浏览器运行时（Runtime Lite）](https://github.com/coolwkx/browser-agent-runtime-lite) · [多 Agent 协作工作台（Tongpin）](https://github.com/coolwkx/tongpin-workbench) · [技术博客](https://coolwkx.github.io/tech-blog/)

---

## 🧭 关于我与研究主线

我专注 **LLM Agent 开发、Agent 评测与大模型应用工程**，习惯以**证据驱动、本地优先、零多余依赖、可复现验证**的方式做系统设计与实验：

- **Agent 评测与可观测**：从命令行轨迹完整性与配对统计（McNemar / Bootstrap / `pass^k` / Wilson CI），延伸到离线可视化多轮沙箱、5 站因果评测透视（双层 MECE 归因）、真盲标 Cohen's Kappa 裁判校准与 CI 质量门禁。
- **Agent 运行时可靠性**：围绕 Browser / GUI 与工具调用场景，设计任务契约（Task Contract）、`Plan → Act → Verify → Recover` 闭环、受治理的经验记忆生命周期、有界恢复与跨域安全边界。
- **多 Agent 与业务应用落地**：探索多模型协作工作台、数据库工具调用分析 Agent 与人工接管客服闭环，强调权限白名单、命令/文件差异审批与可审计性。
- **前沿论文与知识沉淀**：持续追踪 Agent 架构、Agent Eval、Memory 与 GUI Agent 方向核心论文，坚持从消融实验审计与工程映射双重视角沉淀公开笔记。

---

## 🏗️ 工程全景：各项目如何组成完整闭环

我的公开仓库不是零散 Demo，而是围绕 **「可靠执行 ↔ 统计评测 ↔ 因果归因 ↔ 应用落地 ↔ 论文沉淀」** 构建的一套渐进式工程体系：

```mermaid
flowchart TB
    K["论文精读与知识底座<br/>ai-paper-daily · tech-blog"]

    subgraph EXEC["可靠运行时与执行闭环"]
        RT["browser-agent-runtime-lite<br/>Task Contract · Verify · Memory 门控 · 有界恢复"]
        RA["open-source-research-agent<br/>显式规划 · 只读工具 · 引用审查"]
    end

    subgraph EVAL["双层 Agent 评测体系"]
        EL["agent-eval-lab (TS CLI)<br/>轨迹证据 · 严格配对 · McNemar · Bootstrap CI"]
        ES["agent-eval-studio (Python Web)<br/>多轮沙箱 · 5站因果透视 · 盲标 Kappa · PII 脱敏 · CI 门禁"]
    end

    subgraph APP["业务应用与本地优先 AI 工具链"]
        APPS["tongpin-workbench · order-analysis-agent-evals<br/>yiban-customer-service · query-copilot"]
    end

    K --> EXEC
    K --> EVAL
    EXEC --> EVAL
    EXEC --> APP
    EVAL --> APP
```

---

## 🚀 核心代表作

### 1. [Agent Eval Studio](https://github.com/coolwkx/agent-eval-studio) — 离线优先的可视化 Agent 评测工坊（Python 零依赖）
- **定位**：围绕「可观测 → 可复现 → 可定位 → 可归因 → 可修复 → 可验证 → 可进化」闭环打造的一体化本地评测平台，无需 API Key 与 Docker 即可全链路跑通（亦支持可选 BYO-Key 真实模型 `stream: true` 实时透传）。
- **核心能力**：
  - **左聊右画多轮沙箱**：内置广告预算助手、闪购知识库 RAG、外卖售后 SOP 三个状态延续场景，支持故障注入、间接 Prompt 注入与实时业务画面联动；
  - **5 站因果评测透视**：100% 原现场快照复现、分场景节点灯定位、双层 MECE 5 类归因与派单建议、对症修复处方、同句跨版本对比与回归集沉淀；
  - **统计与校准闭环**：无偏 `pass@k` / `pass^k` 与 Wilson 95% CI、隐藏自动裁判分的真盲标队列 + 2×2 混淆矩阵 + Cohen's Kappa 校准、5 类 PII 脱敏、4 个无锁阻塞 SSE 流式接口与 CI 质量门禁；
  - **学测练一体化与可分享打包**：内置 66 题结构化测评引擎与一键导出脱敏分享包 / 单文件战报 HTML。
- **验证入口**：[源码](https://github.com/coolwkx/agent-eval-studio) · [README](https://github.com/coolwkx/agent-eval-studio#readme) · [20 项标准库单测](https://github.com/coolwkx/agent-eval-studio/blob/main/tests/test_studio_v4.py) · [GitHub Actions CI](https://github.com/coolwkx/agent-eval-studio/actions)

### 2. [Browser Agent Runtime Lite](https://github.com/coolwkx/browser-agent-runtime-lite) — 证据驱动的 Browser Agent 最小运行时（TypeScript）
- **定位**：针对 Browser Agent 常见的过早终止、动作循环、目标漂移、空回答与经验负迁移，提炼出的 clean-room 运行时参考实现，提供可重复的本地 Playwright 演示。
- **核心能力**：Task Contract 契约约束、`Plan → Act → Verify → Recover` 显式闭环、区分“进程退出”与“用户目标达成”的证据准入、候选/验证/晋升/降权/过期 Memory 生命周期门控、跨域安全边界与脱敏轨迹输出。
- **验证入口**：[源码](https://github.com/coolwkx/browser-agent-runtime-lite) · [架构说明](https://github.com/coolwkx/browser-agent-runtime-lite/blob/main/docs/ARCHITECTURE.md) · [典型案例](https://github.com/coolwkx/browser-agent-runtime-lite/blob/main/docs/CASE_STUDIES.md) · [中文讲解](https://github.com/coolwkx/browser-agent-runtime-lite/blob/main/docs/INTERVIEW_GUIDE.md) · [v0.3.0](https://github.com/coolwkx/browser-agent-runtime-lite/releases/tag/v0.3.0)

### 3. [Agent Eval Lab](https://github.com/coolwkx/agent-eval-lab) — 可审计的命令行 Agent 评测工具链（TypeScript CLI）
- **定位**：专注离线批量轨迹审计与版本横评的统计评测工具，与 `Agent Eval Studio` 形成「CLI 严格统计检验 + Web 因果诊断与人工校准」双轮互补。
- **核心能力**：JSON / JSONL 轨迹导入、Manifest 与 Schema 校验、多标签失败归因（区分基础设施错误 / Agent 错误 / 评测错误）、严格配对 A/B、exact McNemar 检验与任务聚类 Bootstrap 置信区间。
- **验证入口**：[源码](https://github.com/coolwkx/agent-eval-lab) · [Hard 实验卡](https://github.com/coolwkx/agent-eval-lab/blob/main/docs/HARD_SUITE_EXPERIMENT_CARD.md) · [架构说明](https://github.com/coolwkx/agent-eval-lab/blob/main/docs/ARCHITECTURE.md) · [v0.3.0](https://github.com/coolwkx/agent-eval-lab/releases/tag/v0.3.0)

### 4. [Open Source Research Agent](https://github.com/coolwkx/open-source-research-agent) — 证据约束的开源研究 Agent（TypeScript）
- **定位**：面向开源项目调研场景的轻量 Agent，验证“显式规划 + 受限只读工具 + 引用审查 + 有限重规划”在开放信息采集中的可控性。
- **核心能力**：离线演示与可选只读 GitHub 公共仓库工具双模式，对域名白名单、HTTP 方法、超时、严格取消信号、响应体大小和数据结构全部设限，最终报告强制绑定证据编号。
- **验证入口**：[源码](https://github.com/coolwkx/open-source-research-agent) · [架构说明](https://github.com/coolwkx/open-source-research-agent/blob/main/docs/ARCHITECTURE.md) · [中文讲解](https://github.com/coolwkx/open-source-research-agent/blob/main/docs/INTERVIEW_GUIDE.md) · [v0.3.0](https://github.com/coolwkx/open-source-research-agent/releases/tag/v0.3.0)

### 5. [Tongpin Workbench（同频工作台）](https://github.com/coolwkx/tongpin-workbench) — 多 Agent 协作桌面工作台（Electron / 原生 JS）
- **定位**：微信风格的 Windows 多 Agent 协作聊天工作台（v1.9.0，应用代码零运行时 npm 依赖），探索多模型分工协作与人机审批交互形态。
- **核心能力**：单聊 + 协作群聊 `@` 接力、多厂商 API（OpenAI 兼容 / Anthropic / 千问 / DeepSeek）与本地 Codex 接入、本地文件差异审批与 PowerShell 命令审批、Agent Token 计量与额度快照。
- **验证入口**：[源码与功能说明](https://github.com/coolwkx/tongpin-workbench)

---

## 📊 代表性受控实验与工程结论

以下量化结果来自个人独立完成的 Browser Agent 原型受控配对实验。我坚持**同时公开正面收益与负面发现**，完整统计口径、样本边界与未完成证据清单见 [实验依据说明（EXPERIMENT_EVIDENCE.md）](EXPERIMENT_EVIDENCE.md)。

| 实验项目 | 范围与设计 | 关键结果 | 工程启示 |
| --- | --- | --- | --- |
| **系统级 A/B（3 轮汇总）** | 36 条确定性任务 × 3 轮配对（**216 次执行**） | 成功率 **81/108 → 106/108**（**75.00% → 98.15%**，+23.15 pp）；三轮均值 Token 降幅 **30.48%** | 证据门控 + 有界恢复可同步提升成功率与执行效率 |
| **系统级 A/B（首轮显著性）** | 同实验首轮 36 对配对任务 | **8** 个 fail→pass、**0** 个 pass→fail；exact McNemar **p = 0.0078**；Bootstrap 95% CI **+11.11～+36.11 pp** | 增益具备统计显著性，非随机波动 |
| **Memory 未见任务实验** | 30 条未见任务 × 3 轮配对（**180 次执行**） | 成功率 **98.89% → 97.78%**（**p = 1.0**）；步数 **-4.92%**、Token **-3.28%**；暴露 **2 次负迁移** | 未经治理的经验记忆不会自动涨分，必须建准入与降权门控 |
| **Multi-Agent 单目标 Hard** | 12 条配对任务（`sensenova-6.8-flash-lite`） | 首轮 **10/12**（2 个 `empty_final_answer` 回归）；修复后完整复跑 Single **12/12** vs Multi **12/12**，Multi Token 约为 Single 的 **2.55 倍** | 简单/单目标任务无须默认启用 Multi-Agent，应按难度动态路由 |
| **Multi-Agent 复合多步任务** | 6 条跨页对比与条件分支配对任务 | Single Agent **2/6 → Multi-Agent 6/6**（4 个 fail→pass、0 个 pass→fail） | 协作拆解在长程复合任务中具备机制收益 |

> **诚实边界说明**：上述原型实验基于受控本地任务与单一模型，尚不能直接外推为开放网页或跨模型泛化结论；Browser Agent 真实轨迹的独立真人 Judge 复核仍在持续推进中（人工盲标与 Cohen's Kappa 校准机制已先在 [agent-eval-studio](https://github.com/coolwkx/agent-eval-studio) 完成独立工程化实现）。

---

## 🗂️ 全部公开仓库索引

### 1. Agent 评测与可观测
| 仓库 | 技术栈 | 核心内容 |
| --- | --- | --- |
| **[agent-eval-studio](https://github.com/coolwkx/agent-eval-studio)** | Python (stdlib / SQLite) · Vanilla Web | 零依赖离线可视化评测工坊：多轮沙箱、5 站因果透视、MECE 归因、盲标 Kappa 校准、PII 脱敏、SSE 流式与 CI 门禁 |
| **[agent-eval-lab](https://github.com/coolwkx/agent-eval-lab)** | TypeScript · Node.js | 命令行统计评测工具链：Manifest/Schema 校验、结构化证据绑定、严格配对 A/B、McNemar 与 Bootstrap CI |
| **[order-analysis-agent-evals](https://github.com/coolwkx/order-analysis-agent-evals)** | Python · DeepSeek · MySQL | 数据库工具调用订单分析 Agent 与可复现评测场景：白名单保护、参数校验、故障注入、边界任务与规则评测 |

### 2. Agent 运行时与业务应用
| 仓库 | 技术栈 | 核心内容 |
| --- | --- | --- |
| **[browser-agent-runtime-lite](https://github.com/coolwkx/browser-agent-runtime-lite)** | TypeScript · Playwright | 证据驱动 Browser Agent 运行时：Task Contract、Plan–Act–Verify–Recover、Memory 生命周期门控与跨域安全边界 |
| **[open-source-research-agent](https://github.com/coolwkx/open-source-research-agent)** | TypeScript · Node.js | 证据约束开源研究 Agent：显式采集计划、只读 GitHub 适配器、严格取消、引用审查与有限重规划 |
| **[tongpin-workbench](https://github.com/coolwkx/tongpin-workbench)** | Electron · Vanilla JS | Windows 多 Agent 协作聊天工作台 v1.9.0：多模型协同、群聊 `@` 接力、文件差异与命令审批、Token 计量 |
| **[yiban-customer-service](https://github.com/coolwkx/yiban-customer-service)** | Python | 本地售前客服工作台（顾客端 + 客服端）：规则/模型协同回复、高风险场景人工接管、知识版本核实与审计 |

### 3. 本地优先 AI 工具链与工程效率
| 仓库 | 技术栈 | 核心内容 |
| --- | --- | --- |
| **[query-copilot](https://github.com/coolwkx/query-copilot)** | JavaScript · Local Ollama | 本地优先编码对话副驾 v2.2：零延迟规则预检 + 轻量本地 Qwen 模型的 Query 改写、回答监督与脱敏摘要 |
| **[ai-career-copilot-skill](https://github.com/coolwkx/ai-career-copilot-skill)** | Python · Agent Skill | 面向 Agent / 评测 / RAG / NLP 的事实约束技术成长与求职技能：JD 缺口分析、受限简历改写与模拟面试 |
| **[claude-code-deepseek-setup](https://github.com/coolwkx/claude-code-deepseek-setup)** | JavaScript · PowerShell | Windows 下 VS Code + Claude Code 接入 DeepSeek API 的中文图形化配置脚本与维护指南 |

### 4. 论文精读与技术沉淀
| 仓库 | 形式 | 核心内容 |
| --- | --- | --- |
| **[ai-paper-daily](https://github.com/coolwkx/ai-paper-daily)** | Markdown 论文知识库 | 持续更新的 AI Agent / Agent Eval / GUI Agent 论文精读（覆盖 ReAct、Agent-as-a-Judge、SWE-bench、OSWorld、MAST、τ²-Bench 等，聚焦消融证据审计与工程映射） |
| **[tech-blog](https://github.com/coolwkx/tech-blog)** | [在线站点](https://coolwkx.github.io/tech-blog/) · GitHub Pages | 一站式技术复习博客：Python → 机器学习/深度学习 → NLP → 大语言模型 → AI Agent 与项目实战 |

---

## 🧰 技术栈与工程原则

**公开仓库可直接验证的技术栈**
- **语言与工程**：`Python (3.13 / stdlib / SQLite / SSE)` · `TypeScript` · `JavaScript (Vanilla Web / Electron)` · `Node.js` · `Playwright` · `MySQL` · `GitHub Actions CI`
- **Agent 与评测方法**：`Structured Tool Calling` · `Trajectory Verification` · `MECE Failure Attribution` · `Exact McNemar Test` · `Task-Clustered Bootstrap` · `pass@k / pass^k` · `Wilson 95% CI` · `Cohen's Kappa Judge Calibration` · `PII Masking` · `CI Quality Gate`
- **个人完整原型扩展栈**：`React 18` · `Vite` · `Sharp` · `多模态视觉证据` · `本地 Ollama 模型调度`

**一贯坚持的工程原则**
1. **先有证据，再下结论**：每个完成判断都应能指向可观察证据，拒绝“进程退出即成功”。
2. **把失败当作一等数据**：严格区分基础设施故障、工具/知识层故障、Agent 推理故障与评测器自身误差。
3. **记忆与自动化必须受治理**：经验记忆在验证无害前不自动信任；自动 Judge 在与人工盲标校准前不盲信。
4. **本地可控与可复现优先**：固定任务、冻结配置、配对比较、保留负面实验，并尽可能让核心机制零门槛离线可验。

---

## 📫 联系与交流

- **GitHub**：[@coolwkx](https://github.com/coolwkx)
- **技术博客**：[coolwkx.github.io/tech-blog](https://coolwkx.github.io/tech-blog/)
- **邮箱**：[coolwkx@163.com](mailto:coolwkx@163.com)

---

<sub>**公开边界声明**：本主页列出的公开仓库均为个人独立开发的 clean-room 实现或学习/工具项目，不包含公司代码、内部提示词、真实账号、API Key、私有轨迹或生产业务数据，不宣称已在公司生产环境部署或被内部业务采用。</sub>
