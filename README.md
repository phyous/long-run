# long-run

A [GitHub Copilot CLI](https://docs.github.com/en/copilot/github-copilot-in-the-cli) skill that orchestrates complex, multi-hour coding tasks using a **planner→generator→evaluator** architecture.

Use when building full applications, large features, multi-sprint projects, or any task too complex for a single session.

## How It Works

The skill separates generation from evaluation — inspired by the GAN (Generative Adversarial Network) insight that tuning a standalone evaluator to be skeptical is tractable, while making a generator self-critical is not.

```
┌──────────┐     ┌──────────────┐     ┌──────────────┐
│  Planner │────▶│  Generator   │────▶│  Evaluator   │
│          │     │  (per sprint)│     │  (skeptical)  │
│ Expands  │     │ Builds one   │     │ Tests against │
│ prompt → │     │ feature at   │     │ contract,     │
│ full spec│     │ a time       │     │ grades work   │
└──────────┘     └──────┬───────┘     └──────┬───────┘
                        │                     │
                        │    FAIL? ◀──────────┘
                        │    Fix + re-evaluate
                        ▼
                   Next Sprint
```

**Three agents, clear roles:**

1. **Planner** — Expands a brief user prompt into a full product spec, feature list (JSON), and sprint plan
2. **Generator** — Builds features one at a time per sprint, commits after each, writes self-evaluation
3. **Evaluator** — Skeptical QA engineer that tests against the sprint contract, grades on 4 dimensions, and fails anything below threshold

## Key Design Decisions

- **Sprint contracts** — Generator proposes testable criteria, Evaluator reviews before work starts (max 2 negotiation rounds)
- **Context resets** — For large projects (6+ features), each sprint gets a fresh Generator agent with a clean context window, eliminating "context anxiety" and premature wrap-up
- **File-based handoff** — Agents communicate via files (`spec.md`, `feature-list.json`, `progress.md`, sprint artifacts). Survives context resets, inspectable by humans
- **JSON for tracking** — Models are less likely to corrupt JSON entries vs Markdown checkboxes
- **Grading thresholds** — Functionality ≥8, Code Quality ≥7, Completeness ≥8, Robustness ≥6. Below any threshold = sprint fails and iterates

## Installation

Copy the `skills/long-run/` directory to your Copilot CLI skills folder:

```bash
cp -r skills/long-run ~/.claude/skills/long-run
```

Then invoke it in Copilot CLI:

```
/long-run build a full-stack todo app with auth, real-time sync, and AI categorization
```

## Two Tiers

| Tier | Features | Context Strategy | Max Fix Iterations |
|------|----------|------------------|--------------------|
| **Standard** | 1–5 | Single generator session | 2 per sprint |
| **Extended** | 6+ | Fresh generator per sprint | 3 per sprint |

## Artifacts Produced

| File | Purpose |
|------|---------|
| `spec.md` | Full product specification |
| `feature-list.json` | Feature tracking with pass/fail status |
| `sprint-plan.md` | Sprint ordering and grouping |
| `progress.md` | Running build narrative |
| `sprints/sprint-N-proposal.md` | Generator's implementation plan |
| `sprints/sprint-N-contract.md` | Agreed acceptance criteria |
| `sprints/sprint-N-self-eval.md` | Generator's self-assessment |
| `sprints/sprint-N-eval.md` | Evaluator's test results and scores |
| `completion-report.md` | Final build summary |

## Background & References

This skill applies the architecture described in Anthropic's engineering guides on building effective harnesses for long-running AI agents:

- **[Building effective agents: Harness design for long-running applications](https://www.anthropic.com/engineering/harness-design-long-running-apps)** — The primary reference. Introduces the planner→generator→evaluator pattern, sprint contracts, GAN-inspired separation of concerns, and context reset strategies for Extended-tier tasks.
- **[Building effective agents: Harness architecture for tool-using LLMs](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)** — The companion guide covering tool-use patterns, error recovery, and agent loop design.

Key insights from these papers that shaped this skill:

1. **Separate generation from evaluation** — A standalone evaluator prompted to be skeptical catches bugs that self-evaluating generators miss
2. **Context resets over compaction** — A fresh agent with structured handoff artifacts beats a fatigued agent with summarized history
3. **File-based communication** — Agents write files, other agents read them. More reliable than passing state through prompts
4. **Sprint-scoped contracts** — Negotiated acceptance criteria before implementation prevents scope creep and vague deliverables
5. **Iterative fix loops** — Failed sprints get targeted fix iterations rather than full rebuilds

## License

MIT
