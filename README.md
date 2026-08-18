# Hi, I'm Kaixuan Wang 👋

**LLM Agent Developer · Browser Agent Reliability & Evaluation**

Software Engineering undergraduate at Zhengzhou University of Light Industry. I focus on building LLM agents that can **plan, use tools, verify progress, recover from failures, and learn from experience**.

I care about a practical question:

> How do we know an Agent actually completed the user's goal instead of merely stopping?

## 🔭 What I'm working on

### AgentV4 — Evidence-driven Browser Agent Runtime & Evaluation

An independent engineering prototype inspired by Browser Agent evaluation problems observed during an AI research internship: premature termination, repeated actions, goal drift, empty final answers, noisy context, and harmful experience transfer.

```text
Task Contract
     ↓
Plan → Act → Verify → Recover / Replan
  ↑                       ↓
  └──── Experience Memory ┘
              ↓
   Trajectory + Evaluation Evidence
```

Key components:

- **Structured Planning** — plan steps, success criteria, evidence references, and bounded replanning.
- **Tool Calling** — schema-validated browser tools, semantic element references, and action-result verification.
- **Progress Verification** — separates process completion, browser-action completion, and user-goal completion.
- **Recovery** — bounded handling for loops, unchanged pages, browser crashes, access blocks, and incomplete finalization.
- **Experience Memory** — lifecycle-gated retrieval with validation, promotion, deprecation, quarantine, and usage auditing.
- **Agent Evaluation** — deterministic tasks, paired A/B testing, failure taxonomy, trajectory replay, McNemar tests, and bootstrap confidence intervals.

> Public clean-room reference implementation: **[browser-agent-runtime-lite](https://github.com/wkaixuan677-arch/browser-agent-runtime-lite)**. It contains no company code, internal data, credentials, or private trajectories.

## 📊 Verified results

All numbers below come from controlled, paired evaluations. I keep negative findings visible instead of presenting only favorable outcomes.

| Evaluation | Scope | Result |
| --- | --- | --- |
| System-level A/B | 36 deterministic tasks × 3 paired runs = **216 executions** | Success **75.00% → 98.15%** (+23.15 pp); total tokens **−30.48%**; McNemar **p = 0.0078** |
| Memory held-out evaluation | 30 unseen tasks × 3 paired runs = **180 executions** | Success **98.89% → 97.78%**, **p = 1.0**; steps **−4.92%**, tokens **−3.28%**; exposed 2 negative transfers |
| Multi-agent hard-task pilot | 2 hard tasks, 3 repeats per task and condition | Single Agent **0/2 → Multi-Agent 2/2**; promising but explicitly a small-sample result |

The Memory experiment did **not** demonstrate a significant success-rate improvement. Its main engineering value was identifying negative transfer and motivating stricter retrieval and finalization gates.

## 🚧 Current progress

- Running the complete **12-task Hard suite**; results are pending and are not included in the claims above.
- Published **[browser-agent-runtime-lite](https://github.com/wkaixuan677-arch/browser-agent-runtime-lite)** with deterministic local demos, bounded recovery, evidence-gated finalization, tests, and CI.
- Extending evaluation from deterministic fixtures to reproducible real-web tasks.
- Preparing independent human review for Judge calibration.

## 🧰 Tech stack

`TypeScript` · `Node.js` · `Playwright` · `React 18` · `Vite` · `Sharp` · `LLM Tool Calling` · `Multimodal Evidence` · `McNemar Test` · `Bootstrap CI`

## 🧭 Engineering principles

- **Evidence before claims** — every completion decision should point to observable evidence.
- **Failures are first-class data** — infrastructure errors, Agent errors, and evaluation errors must be separated.
- **Memory needs governance** — retrieved experience is not trusted until it is validated and monitored for harm.
- **Reproducibility over demos** — fixed tasks, frozen configurations, paired runs, and auditable reports.

## 📌 Public projects and roadmap

1. **[browser-agent-runtime-lite](https://github.com/wkaixuan677-arch/browser-agent-runtime-lite)** — clean-room plan–act–verify–recover runtime with deterministic local Playwright demos.
2. **agent-eval-lab** — deterministic task set, trajectory evaluator, failure taxonomy, and paired A/B reports.
3. **open-source-research-agent** — a compact real-world Agent for repository research and contribution planning.

## 📫 Contact

- Email: [coolwkx@163.com](mailto:coolwkx@163.com)
- GitHub: [@wkaixuan677-arch](https://github.com/wkaixuan677-arch)

---

<sub>This profile describes an independently developed prototype. It does not claim production deployment or internal company adoption.</sub>
