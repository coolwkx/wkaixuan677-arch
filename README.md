# 你好，我是 wkx

**Agent 工程 · 大模型评测 · Browser/GUI Agent 可靠性**

我关注的是 Agent 如何可靠地完成真实任务，以及如何用执行轨迹、状态验证和可复现的评测来证明结果。个人项目主要围绕可靠运行时、评测工具链和业务应用展开。

[技术博客](https://coolwkx.github.io/tech-blog/) · [论文笔记](https://github.com/coolwkx/ai-paper-daily) · [实验依据](EXPERIMENT_EVIDENCE.md) · [GitHub](https://github.com/coolwkx)

## 代表项目

| 项目 | 解决的问题 | 查看与验证 |
| --- | --- | --- |
| **[Agent Eval Studio](https://github.com/coolwkx/agent-eval-studio)** · Python / SQLite | 本地可视化评测平台：多轮任务沙箱、执行轨迹与失败归因、回归对比、人工盲标与一致性校准。默认离线，无需 API Key。 | [启动说明](https://github.com/coolwkx/agent-eval-studio#readme) · [测试](https://github.com/coolwkx/agent-eval-studio/blob/main/tests/test_studio_v4.py) · [CI](https://github.com/coolwkx/agent-eval-studio/actions) |
| **[Agent Eval Lab](https://github.com/coolwkx/agent-eval-lab)** · TypeScript / Node.js | 轨迹评测 CLI：证据校验、多标签失败归因、严格配对 A/B、McNemar 检验和任务级 Bootstrap。 | [架构](https://github.com/coolwkx/agent-eval-lab/blob/main/docs/ARCHITECTURE.md) · [实验卡](https://github.com/coolwkx/agent-eval-lab/blob/main/docs/HARD_SUITE_EXPERIMENT_CARD.md) · [CI](https://github.com/coolwkx/agent-eval-lab/actions) |
| **[Browser Agent Runtime Lite](https://github.com/coolwkx/browser-agent-runtime-lite)** · TypeScript / Playwright | Browser Agent 最小运行时：任务契约、规划执行、目标证据验证、有限恢复和 Memory 门控，避免把正常退出误当作任务成功。 | [演示与源码](https://github.com/coolwkx/browser-agent-runtime-lite#readme) · [架构](https://github.com/coolwkx/browser-agent-runtime-lite/blob/main/docs/ARCHITECTURE.md) · [案例](https://github.com/coolwkx/browser-agent-runtime-lite/blob/main/docs/CASE_STUDIES.md) · [CI](https://github.com/coolwkx/browser-agent-runtime-lite/actions) |
| **[Open Source Research Agent](https://github.com/coolwkx/open-source-research-agent)** · TypeScript / Node.js | 开源项目调研 Agent：显式计划、受限只读工具、证据引用审查与有限重规划。公开版默认使用确定性策略，可选读取 GitHub 公共仓库元数据。 | [架构](https://github.com/coolwkx/open-source-research-agent/blob/main/docs/ARCHITECTURE.md) · [运行说明](https://github.com/coolwkx/open-source-research-agent#readme) · [CI](https://github.com/coolwkx/open-source-research-agent/actions) |
| **[Tongpin Workbench（同频工作台）](https://github.com/coolwkx/tongpin-workbench)** · Electron / JavaScript | Windows 多 Agent 协作工作台，支持任务分工、群聊接力、文件差异与命令审批、Token 计量。 | [功能与源码](https://github.com/coolwkx/tongpin-workbench) |

## 界面与演示

| Agent Eval Studio · 多轮沙箱与实时业务态 | Agent Eval Studio · 5 站因果定位与双层归因 |
| :---: | :---: |
| ![Agent Eval Studio 多轮沙箱](https://raw.githubusercontent.com/coolwkx/agent-eval-studio/main/docs/screenshots/01-workbench-chat.png) | ![Agent Eval Studio 因果透视](https://raw.githubusercontent.com/coolwkx/agent-eval-studio/main/docs/screenshots/02-causal-xray.png) |

| Agent Eval Studio · 同句跨版本回归对比 | Agent Eval Studio · 批量统计与版本横评 |
| :---: | :---: |
| ![Agent Eval Studio 同句对比](https://raw.githubusercontent.com/coolwkx/agent-eval-studio/main/docs/screenshots/03-before-after-diff.png) | ![Agent Eval Studio 批量横评](https://raw.githubusercontent.com/coolwkx/agent-eval-studio/main/docs/screenshots/04-batch-eval-diff.png) |

<details>
<summary>更多演示：Browser Runtime · Eval Lab · Research Agent · PII 脱敏时间轴</summary>
<br/>

| Browser Agent Runtime Lite | Agent Eval Lab |
| :---: | :---: |
| ![Browser Agent Runtime Lite 演示](https://raw.githubusercontent.com/coolwkx/browser-agent-runtime-lite/main/docs/demo.gif) | ![Agent Eval Lab 演示](https://raw.githubusercontent.com/coolwkx/agent-eval-lab/main/docs/demo.gif) |

| Open Source Research Agent | Agent Eval Studio · 调用记录与 PII 自动脱敏 |
| :---: | :---: |
| ![Open Source Research Agent 演示](https://raw.githubusercontent.com/coolwkx/open-source-research-agent/main/docs/demo.gif) | ![Agent Eval Studio PII 脱敏](https://raw.githubusercontent.com/coolwkx/agent-eval-studio/main/docs/screenshots/05-pii-masking-trace.png) |

</details>

## 工程主线

```mermaid
flowchart LR
    R["可靠执行<br/>Browser Runtime"] --> L["轨迹与统计评测<br/>Eval Lab"]
    L --> S["可视化诊断与人工校准<br/>Eval Studio"]
    R --> A["业务应用<br/>Research Agent · Tongpin"]
    S -. "问题反馈与回归" .-> R
```

## 受控实验与结论

以下来自个人原型的受控配对实验。保留正向与负向结果，并区分统计口径。

| 实验 | 结果 | 结论与边界 |
| --- | --- | --- |
| 系统 A/B：36 条任务 × 3 轮配对（216 次执行） | 成功率 81/108 → 106/108（75.00% → 98.15%）；三轮 Token 降幅均值 30.48% | 首轮 exact McNemar p=0.0078，任务级 Bootstrap 95% CI +11.11～+36.11 pp。仅代表该受控任务集。 |
| Memory：30 条未见任务 × 3 轮配对 | 成功率 98.89% → 97.78%（p=1.0）；Token -3.28%，发现 2 次负迁移 | 没有观察到成功率增益；经验注入需要验证、降权与退出机制。 |
| Multi-Agent：12 条单目标 Hard，修复后完整复跑 | Single 12/12，Multi 12/12；Multi Token 约为 Single 的 2.55 倍 | 当前条件下多 Agent 没有额外成功率收益，且开销更高。 |
| Multi-Agent：6 条复合多步任务 | Single 2/6，Multi 6/6 | 小样本机制验证，值得进一步扩大测试，不代表总体提升。 |

完整实验设计、分母、统计口径与局限见 [EXPERIMENT_EVIDENCE.md](EXPERIMENT_EVIDENCE.md)。公开仓库提供机制演示、合成样例与汇总数字校验；原型的私有原始轨迹未公开，不能将公开演示等同于原实验复现。自动 Judge 的独立真人复核、开放网页与跨模型泛化仍待进一步验证。

## 其他项目与知识沉淀

| 仓库 | 内容 |
| --- | --- |
| [order-analysis-agent-evals](https://github.com/coolwkx/order-analysis-agent-evals) | 数据库工具调用与订单分析，参数校验、故障注入和边界任务评测 |
| [yiban-customer-service](https://github.com/coolwkx/yiban-customer-service) | 客服工作台原型，人工接管、知识版本与审计 |
| [query-copilot](https://github.com/coolwkx/query-copilot) | 本地编码对话副驾，Query 改写、回答检查与脱敏摘要 |
| [ai-career-copilot-skill](https://github.com/coolwkx/ai-career-copilot-skill) | 事实约束的技术成长与面试辅助 Skill |
| [claude-code-deepseek-setup](https://github.com/coolwkx/claude-code-deepseek-setup) | Windows 上的 Claude Code / DeepSeek 配置工具 |
| [ai-paper-daily](https://github.com/coolwkx/ai-paper-daily) | Agent、评测、Memory、GUI Agent 论文精读与工程笔记 |
| [tech-blog](https://github.com/coolwkx/tech-blog) | Python、NLP、大模型和 Agent 技术学习博客 |

## 技术与工程习惯

- **技术栈**：Python、TypeScript、JavaScript、Node.js、Playwright、SQLite、MySQL、Electron、GitHub Actions。
- **评测方法**：任务与验收标准设计、Trajectory / Evidence、失败归因、配对统计、人工一致性校准与回归验证。
- **工程原则**：先有证据再下结论；区分模型、工具、环境与评测器错误；保留失败记录；优先采用可复现、可审计的本地实验。

## 联系

[GitHub @coolwkx](https://github.com/coolwkx) · [技术博客](https://coolwkx.github.io/tech-blog/) · [coolwkx@163.com](mailto:coolwkx@163.com)

> 以上为个人公开研究、学习及工具项目，不含公司内部代码、提示词、真实账号、私有轨迹或生产数据，不代表公司内部部署成果。
