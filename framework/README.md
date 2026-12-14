# Agentic BPM Framework

🌐 **English** · [Bahasa Indonesia](README.id.md)

The method behind every question bank and playbook in this repository.

## Core Principle

> **Business Outcome → Process Improvement → Agentic Automation**

1. Define the business result first.
2. Fix the process second.
3. Add agents last, and only where they close a measured gap.

## The 12 Stages

| # | Stage | Layer | Key Question | Stage Output |
|---|---|---|---|---|
| 1 | Pain | Discovery | What is the biggest problem the business faces? | Problem statement |
| 2 | Impact | Discovery | How does it affect revenue, cost, time or quality? | Impact estimate (in money or hours) |
| 3 | Outcome | Discovery | What business result do we want? | Target outcome + KPI |
| 4 | Baseline | Discovery | How does the process perform today? | Baseline metrics |
| 5 | Gap | Discovery | What is the difference between today and the target? | Quantified gap |
| 6 | Root Cause | Discovery | Why does the gap exist? | Validated root causes |
| 7 | Process | Engineering | How does the work actually run today? | As-is process map |
| 8 | Output | Engineering | What must each step produce? | Output definition per step |
| 9 | Improvement | Engineering | What should be removed, simplified, standardized or automated? | To-be process map |
| 10 | Agentic Design | Implementation | Which activities can agents perform? | Agent suitability matrix + agent specs |
| 11 | Governance | Implementation | Which decisions need a human? | Decision-rights matrix |
| 12 | Measurement | Implementation | Did the improvement work? | KPI dashboard, compared with baseline |

Every stage produces an output, and the next stage uses it. Do not skip a stage. If the data for one is missing, record it as an assumption and validate it later.

## Three Layers

| Layer | Stages | End Goal | Gate to Next Layer |
|---|---|---|---|
| **1. Business Discovery** | 1–6 | We understand which problem needs solving | Gap is quantified and the root cause is validated with evidence |
| **2. Process Engineering** | 7–9 | We have a better process | Stakeholders have agreed the to-be process, and it works without agents |
| **3. Agentic Implementation** | 10–12 | We have a measurable improvement | KPIs move against the baseline |

**Gate rule:** the to-be process must make sense *on paper without any AI* before agent design starts. If it only works because of agents, the process has not really been fixed.

## Key Definitions

| Term | Meaning | Example |
|---|---|---|
| **Outcome** | The business result we want | Higher conversion rate |
| **Output** | What a process step produces | A qualified lead, ready for follow-up |
| **Activity** | The work that produces the output | Gathering info, validating needs, scoring |
| **Agent** | Software that performs activities with some autonomy | Lead Qualification Agent |
| **Human-in-the-loop** | A point where a human approves, corrects or takes over | Sales manager approves discounts |

## Improvement Order (Stage 9)

Look at each activity in the as-is process and try these options in this order:

1. **Eliminate**: does this step need to exist at all?
2. **Simplify**: can it have fewer handoffs, fields or approvals?
3. **Standardize**: can it follow one clear rule or template?
4. **Automate**: can deterministic software (rules, integrations) do it?
5. **Agentify**: does it need judgment over unstructured input? If so, consider an agent.
6. **Keep human**: does it need accountability, empathy or a high-stakes judgment?

Agents come late in the list on purpose.

## Supporting Documents

- [Agent Suitability Matrix](agent-suitability.md): scoring each activity for agent vs automation vs human (stage 10)
- [Governance Model](governance.md): autonomy levels and decision rights (stage 11)

## How the Question Banks Fit

The framework says *what* to find out. The question banks in [`../questions`](../questions) say *how to ask it* in a specific context:

```
Core questions (12 stages, universal)
   + Department questions (Sales, Finance, Customer Service, ...)
   + Industry overlay (regulation, KPIs, systems, typical pains)
   = Discovery script for one engagement
```
