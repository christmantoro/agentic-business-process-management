# Governance Model (Stage 11)

Agents perform activities, but humans stay accountable for outcomes. Stage 11 makes that explicit.

## Autonomy Levels

| Level | Name | Agent Does | Human Does | Use When |
|---|---|---|---|---|
| **L0** | Human only | Nothing | Everything | Legal or ethical accountability, high empathy |
| **L1** | Assist | Prepares information, drafts, recommends | Decides and acts | Agent is new, or stakes are high |
| **L2** | Approve | Acts after the human approves | Approves or rejects each action | Error is costly or irreversible |
| **L3** | Act & review | Acts on its own | Reviews samples or exceptions afterwards | Error is low cost and reversible, and quality is proven |
| **L4** | Autonomous | Acts within guardrails | Monitors KPIs and audits periodically | High volume, low risk, stable performance |

**Default:** start new agents at L1 or L2. Promote them one level at a time, only after measured quality meets the agreed threshold.

## Decision-Rights Matrix

For each decision in the to-be process:

| Decision | Agent Role | Human Owner | Autonomy Level | Escalation Trigger | Promotion Criteria |
|---|---|---|---|---|---|
| *Qualify inbound lead* | *Scores + routes* | *Sales manager* | *L3* | *Score in grey zone (40–60)* | — |
| *Send first follow-up email* | *Drafts + sends* | *Sales rep* | *L2 → L3* | *Enterprise account* | *Fewer than 2% of drafts edited over 4 weeks* |

## Guardrails Checklist

- [ ] Each agent has a named human owner
- [ ] Escalation triggers are defined and tested
- [ ] All agent actions are logged (input, output, reasoning, timestamp)
- [ ] There is a kill switch or fallback to the manual process
- [ ] Access is limited to the minimum data and systems needed
- [ ] There is a review cadence (weekly while L1–L2, monthly at L3–L4)
- [ ] Regulatory constraints are checked against the industry overlay
