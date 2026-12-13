# Agent-forge

A record of a discussion between Ramesh, a software engineer and tech lead, and Claude, about where software engineering is heading as AI writes more of the code, and how to build production-grade AI agents.

The full write-up is in [`index.html`](index.html).

## Topics covered

1. **Should an experienced engineer stay in software?**
   Yes. As code gets cheaper to write, value moves to system design, architecture, reliability and the harness around software, which is where tech-lead experience already counts.

2. **If AI learns from every architect, how do humans stay relevant?**
   AI learns general patterns, but humans keep the edge in:
   - **Context**: the company's real systems, constraints and people
   - **Judgement**: trade-offs with real budgets and risks
   - **Accountability**: owning and defending a design when it fails
   - **Trust**: clients and teams want an experienced person signing off

3. **What if those roles go to AI agents?**
   Some work will be automated. The durable role is the engineer who **directs** the agents: deciding what to build, owning risk and answering for results.

4. **What kind of agents?**
   Mostly agents you build yourself, with the right skills, tools and application knowledge, and more and more autonomous agents. The engineer designs them, gives them context and guardrails, and reviews their work, like a tech lead with a team.

5. **Is reviewing AI code and PRs the future job?**
   Partly. AI writes the code, the engineer reviews it and opens a PR, and humans plus AI reviewers check it. The bigger value is around that: clear specs and architecture before, tests and CI that catch mistakes automatically, and ownership of what happens in production.

## The production agent harness

There is no perfect agent that can do any task. A solid production harness has these layers:

| # | Layer | What it means |
|---|-------|---------------|
| 1 | Clear scope | One well-defined job, a tight system prompt, only the tools it needs, each with least-privilege permissions |
| 2 | Guardrails on both ends | Validate inputs (for example against prompt injection), check outputs, and require human approval for risky actions such as payments or deletes |
| 3 | Evals | A test set of real tasks with expected outcomes, run on every prompt or model change; track success rate, cost and latency |
| 4 | Observability and limits | Log every step, tool call and decision; cap loops, spend and time |
| 5 | Security and rollout | Sandboxed execution, secrets kept out of the agent's context, gradual rollout to a small user group first |
| 6 | Memory with care | Short-term context per task; store long-term only facts you've vetted, keep each user's data separate, and let stale memories expire |
| 7 | Fallbacks | When a tool fails or the agent is unsure, retry, escalate to a person, or stop safely instead of guessing |
| 8 | Feedback loop | Review failures weekly and turn them into new eval cases |

### What a mature setup adds

- **Versioning** of prompts, tools and models so you can roll back
- **Red-teaming** to find weak spots before attackers do
- **Cost control** per task and per user
- **Audit trails** for compliance
- **Production-driven evals** that grow from real failures

## Takeaway

Code is getting cheap; judgement, context and accountability are not. Become the engineer who designs, directs and safeguards AI agents.

---

*Summarised from a voice conversation with Claude, December 2026.*
