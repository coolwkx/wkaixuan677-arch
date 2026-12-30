# 你好，我是wkx👋

**LLM Agent 开发 · Browser / GUI Agent 可靠性与评测**

[![Runtime CI](https://github.com/coolwkx/browser-agent-runtime-lite/actions/workflows/ci.yml/badge.svg)](https://github.com/coolwkx/browser-agent-runtime-lite/actions/workflows/ci.yml)
[![Eval CI](https://github.com/coolwkx/agent-eval-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/coolwkx/agent-eval-lab/actions/workflows/ci.yml)
[![Eval Studio CI](https://github.com/coolwkx/agent-eval-studio/actions/workflows/ci.yml/badge.svg)](https://github.com/coolwkx/agent-eval-studio/actions/workflows/ci.yml)
[![Research CI](https://github.com/coolwkx/open-source-research-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/coolwkx/open-source-research-agent/actions/workflows/ci.yml)

主要关注能够进行**任务规划、工具调用、进度验证、失败恢复、经验学习与因果评测**的 LLM Agent。

**三分钟入口：** [看 Runtime 如何可靠执行](https://github.com/coolwkx/browser-agent-runtime-lite) · [看 Eval Lab 如何做统计评测](https://github.com/coolwkx/agent-eval-lab) · [看 Eval Studio 如何做因果归因与 Judge 校准](https://github.com/coolwkx/agent-eval-studio) · [看 Research Agent 如何落地场景](https://github.com/coolwkx/open-source-research-agent)

我重点研究一个实际问题：

> 如何证明 Agent 真正完成了用户目标，而不是仅仅停止了运行？

## 🔭 当前项目

### Agent：证据驱动的 Browser Agent Runtime 与评测系统

这是一个独立完成的工程原型。项目来源于 AI 研究实习期间观察到的 Browser Agent 评测问题，包括：过早终止、动作循环、目标漂移、最终回答为空、上下文冗余和经验负迁移。

```text
任务契约
   ↓
规划 → 执行 → 验证 → 恢复 / 重规划
 ↑                         ↓
 └─────── 经验记忆 ────────┘
              ↓
        轨迹与评测证据
```

主要模块：

- **结构化规划（Planning）**：维护计划步骤、成功条件、证据引用和有限重规划。
- **工具调用（Tool Calling）**：使用参数约束、语义元素定位和动作结果验证。
- **进度验证（Verification）**：区分进程结束、浏览器动作完成和用户目标完成。
- **失败恢复（Recovery）**：处理循环、页面无变化、浏览器崩溃、访问阻断和最终回答缺失。
- **经验记忆（Memory）**：实现候选、验证、晋升、降权、过期和隔离等生命周期门控。
- **Agent 评测（Evaluation）**：确定性任务、配对 A/B、失败类型分析、轨迹回放、McNemar 检验和 Bootstrap 置信区间。

> 已公开 clean-room 参考实现：**[browser-agent-runtime-lite](https://github.com/coolwkx/browser-agent-runtime-lite)**。仓库不包含公司代码、内部数据、凭据或私有轨迹。

### Agent Eval Studio：离线优先的可视化 Agent 评测工作台

围绕“**可观测 → 可复现 → 可定位 → 可归因 → 可修复 → 可验证 → 可进化**”的评测闭环，在 `agent-eval-lab` 命令行统计评测之外，补齐了交互式多轮沙箱、因果归因透视与人工盲标校准工作台。

- **零第三方依赖离线闭环**：Python 3.13 标准库 + SQLite + 原生 Web，无需 API Key 与 Docker 即可运行，并支持可选接入 OpenAI 兼容模型实时流式透传（`stream: true`）。
- **多轮状态延续沙箱**：内置广告预算助手、闪购知识库 RAG、外卖售后 SOP 三个业务场景，支持故障与间接 Prompt 注入、执行前后业务态联动与同句跨版本对比。
- **5 站因果评测透视**：提供 100% 原现场快照复现、分场景节点灯定位、双层 MECE 5 类归因定责、对症修复处方与回归集沉淀。
- **Judge 校准与质量门禁**：内置隐藏自动裁判分的真盲标队列、2×2 混淆矩阵与 Cohen's Kappa 校准、无偏 `pass@k` / `pass^k` 与 Wilson 95% CI、5 类 PII 脱敏、无锁阻塞 SSE 流式端点与 CI 质量门禁。

> 已公开完整实现：**[agent-eval-studio](https://github.com/coolwkx/agent-eval-studio)**（20 项标准库自动化测试与 GitHub Actions CI 全部通过，仓库不含个人进度与凭据）。

## 📊 已验证结果

以下数据来自个人独立原型的受控配对实验。我会保留负面实验结果，不只展示有利数据；公开的 clean-room 仓库用于验证机制，不包含私有任务和原始轨迹。统计口径与限制见 [实验依据说明](EXPERIMENT_EVIDENCE.md)。

| 实验 | 范围 | 结果 |
| --- | --- | --- |
| 系统级 A/B（3 轮汇总） | 36 条确定性任务 × 3 轮配对，共 **216 次执行** | 成功 **81/108 → 106/108**，即 **75.00% → 98.15%**（+23.15 pp）；三轮各自 Token 降幅的均值为 **30.48%** |
| 系统级 A/B（首轮配对检验） | 同一实验的首轮 36 对任务 | **8** 个 fail→pass、**0** 个 pass→fail；exact McNemar **p = 0.0078**；任务级 Bootstrap 95% CI 为 **+11.11～+36.11 pp** |
| Memory 未见任务实验 | 30 条未见任务 × 3 轮配对，共 **180 次执行** | 成功率 **98.89% → 97.78%**，**p = 1.0**；步数减少 **4.92%**，Token 减少 **3.28%**；发现 2 次负迁移 |
| Multi-Agent 单目标 Hard 首轮 | 12 条配对任务，共 24 个条件级结果 | Single Agent **12/12**，Multi-Agent **10/12**；出现 2 个 `empty_final_answer` 回归 |
| Multi-Agent 定向修复回归 | 对首轮失败的 `hard-02`、`hard-08` 复跑 | 修复后 Multi-Agent **2/2** 通过；这是定向验证，不替代完整 A/B 重跑 |
| Multi-Agent 完整 Hard 复跑 | `sensenova-6.8-flash-lite`，12 条配对任务，共 24 个条件级结果 | Single **12/12**，Multi **12/12**；完整性校验通过、Provider 基础设施失败 0；Multi Token 为 Single 的约 **2.55 倍** |
| Multi-Agent 复合多步任务 | 6 条配对任务 | Single Agent **2/6 → Multi-Agent 6/6**；4 个 fail→pass、0 个 pass→fail |

Memory 实验没有证明成功率得到显著提升。它的主要工程价值是暴露经验负迁移，并推动更严格的检索、晋升和终止门控。

## 🚧 当前进展（截至 2026-12-30）

- 完整 **12 条单目标 Hard** 首轮已经完成：Single Agent 12/12，Multi-Agent 10/12；两个失败项修复后定向回归 2/2 通过；
- 后续完整复跑中 Single 与 Multi 均为 12/12，但 Multi 平均步骤为 5.75（Single 3.08），Token 为 858,477（Single 336,659）；因此当前方向是按任务难度动态启用 Multi-Agent，而不是默认全量启用；
- **Runtime v0.3**：把 Task Contract、不可变 Policy 上下文、Promoted Memory 注入、目标证据验证、有界恢复与脱敏轨迹连成一个可运行闭环；
- **Eval Lab v0.3**：支持 JSON / JSONL 命令行评测、Manifest 与 Schema 校验、多标签失败归因、严格配对、McNemar 和任务聚类 Bootstrap；
- **Eval Studio（2026-12）**：发布 Python 零依赖可视化评测工作台，落地多轮业务沙箱、5 站因果评测透视、双层 MECE 归因、真盲标与 Cohen's Kappa 裁判校准、5 类 PII 脱敏、无锁阻塞 SSE 流式与 CI 质量门禁，通过 20 项标准库单测与干净源码包冷启动验收；
- **Research Agent v0.3**：在离线演示之外增加可选的 GitHub 公共仓库只读工具，并对域名、方法、超时、取消、响应大小和响应结构设限；
- **延伸工程与持续研究（2026-10 ～ 2026-12）**：陆续公开了订单分析 Agent 可复现评测（`order-analysis-agent-evals`）、Windows 多 Agent 协作聊天工作台 v1.9.0（`tongpin-workbench`）、本地售前客服人工接管工作台（`yiban-customer-service`），并在 `ai-paper-daily` 持续归档 Agent 架构、评测基准、Memory 与 GUI Agent 论文精读笔记（含 ReAct、Agent-as-a-Judge、SWE-bench、OSWorld、MAST、τ²-Bench 等）；
- **持续推进中**：将 Browser Agent 评测从受控本地任务扩展到可重复的真实开放网页与跨模型泛化验证，并将盲标人工复核流程应用到真实 Browser Agent 轨迹的自动 Judge 校准中。

## 🧰 技术栈

公开仓库可直接验证：`TypeScript` · `Python (stdlib / SQLite / SSE)` · `Node.js` · `Playwright` · `Electron` · `MySQL` · `结构化工具调用` · `轨迹证据` · `McNemar Test` · `Cohen's Kappa` · `Wilson CI`

个人完整原型还使用：`React 18` · `Vite` · `Sharp` · `LLM Tool Calling` · `多模态证据` · `Bootstrap CI`

## 🧭 工程原则

- **先有证据，再下结论**：每个完成判断都应能指向可观察证据；
- **把失败当作一等数据**：区分基础设施错误、Agent 错误和评测错误；
- **Memory 必须受治理**：经验在完成验证并证明无害前不能被自动信任；
- **可复现优先于演示效果**：固定任务、冻结配置、配对执行并保存可审计报告。

## 📌 公开项目与路线图

| 项目 | 能验证的核心能力 | 入口 |
| --- | --- | --- |
| **Browser Agent Runtime Lite** | Task Contract、Plan–Act–Verify–Recover、Memory 门控、跨域安全边界 | [代码](https://github.com/coolwkx/browser-agent-runtime-lite) · [架构](https://github.com/coolwkx/browser-agent-runtime-lite/blob/main/docs/ARCHITECTURE.md) · [案例](https://github.com/coolwkx/browser-agent-runtime-lite/blob/main/docs/CASE_STUDIES.md) · [v0.3.0](https://github.com/coolwkx/browser-agent-runtime-lite/releases/tag/v0.3.0) |
| **Agent Eval Lab** | 轨迹完整性、结构化证据绑定、严格配对 A/B、失败归因 | [代码](https://github.com/coolwkx/agent-eval-lab) · [实验卡](https://github.com/coolwkx/agent-eval-lab/blob/main/docs/HARD_SUITE_EXPERIMENT_CARD.md) · [架构](https://github.com/coolwkx/agent-eval-lab/blob/main/docs/ARCHITECTURE.md) · [v0.3.0](https://github.com/coolwkx/agent-eval-lab/releases/tag/v0.3.0) |
| **Agent Eval Studio** | 多轮业务沙箱、5 站因果归因透视、盲标 Kappa 校准、SSE 流式与 CI 门禁 | [代码](https://github.com/coolwkx/agent-eval-studio) · [文档](https://github.com/coolwkx/agent-eval-studio#readme) · [20 项单测](https://github.com/coolwkx/agent-eval-studio/blob/main/tests/test_studio_v4.py) · [CI](https://github.com/coolwkx/agent-eval-studio/actions) |
| **Open Source Research Agent** | 显式计划、只读工具、证据引用、Reviewer 与有限重规划 | [代码](https://github.com/coolwkx/open-source-research-agent) · [架构](https://github.com/coolwkx/open-source-research-agent/blob/main/docs/ARCHITECTURE.md) · [v0.3.0](https://github.com/coolwkx/open-source-research-agent/releases/tag/v0.3.0) |

以上四个核心公开仓库均为 clean-room 实现：默认演示不需要 API Key，不包含公司代码、内部任务、私有轨迹或账号数据。它们用于公开验证工程机制，不等同于原始私有实验的复现包。

### 延伸公开工程与研究笔记

- **[order-analysis-agent-evals](https://github.com/coolwkx/order-analysis-agent-evals)**：Python + DeepSeek + MySQL 订单分析 Agent，含工具白名单、参数校验、故障注入、边界任务与规则评测。
- **[tongpin-workbench](https://github.com/coolwkx/tongpin-workbench)**：Windows 多 Agent 协作聊天工作台（v1.9.0，Electron / 原生 JS 无运行时 npm 依赖），支持多模型协同、群聊 `@` 接力、文件差异与命令审批及 Token 计量。
- **[yiban-customer-service](https://github.com/coolwkx/yiban-customer-service)**：本地售前客服工作台（Python），支持规则与模型回复、高风险场景人工接管、知识版本核实与审计。
- **[ai-paper-daily](https://github.com/coolwkx/ai-paper-daily)**：持续更新的每日 AI Agent / Agent Eval / GUI Agent 论文精读知识库（覆盖 ReAct、Agent-as-a-Judge、SWE-bench、OSWorld、MAST、τ²-Bench 等，聚焦消融证据审计与工程落地映射）。

## 📫 联系方式

- 邮箱：[coolwkx@163.com](mailto:coolwkx@163.com)
- GitHub：[@coolwkx](https://github.com/coolwkx)

---

<sub>本主页介绍的是个人独立开发原型，不宣称已在公司生产环境部署或被内部业务采用。</sub>
