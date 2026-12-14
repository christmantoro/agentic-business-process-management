# Agent Suitability Matrix (Stage 10)

Use this in stage 10 to decide, for each activity in the **to-be** process, who or what should perform it.

## Step 1: Score Each Activity

Score every criterion 1 (low) to 5 (high).

| Criterion | Question | Pushes Toward |
|---|---|---|
| **Volume** | How often does the activity happen? | High → automation or agent |
| **Input structure** | Are inputs structured (forms, fields) or unstructured (email, documents, calls)? | Structured → automation; unstructured → agent |
| **Rule clarity** | Can the logic be written as clear rules? | Clear → automation; fuzzy → agent or human |
| **Data availability** | Is the needed data digital and accessible? | Low → fix the data first |
| **Cost of error** | What happens if it is done wrong? | High → human approval |
| **Reversibility** | Can a mistake be undone easily? | Low → human approval |
| **Relationship / empathy** | Does it rely on trust, negotiation or emotion? | High → human |

## Step 2: Decide the Executor

| Pattern | Executor |
|---|---|
| High volume, structured input, clear rules | **Deterministic automation** (rules, RPA, integration) |
| High volume, unstructured input, fuzzy rules, low cost of error | **AI agent** (autonomous) |
| Unstructured input, fuzzy rules, high cost of error or low reversibility | **AI agent + human approval** |
| High relationship/empathy, or accountability required by law | **Human** (an agent may assist) |
| Low data availability | **Fix the data/process first**, then score again |

## Step 3: Record It

| Activity | Output | Vol | Struct | Rules | Data | Error cost | Revers. | Empathy | Executor | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| *Score inbound lead* | *Lead score* | 5 | 2 | 3 | 4 | 2 | 5 | 1 | *AI agent* | *Rubric set by sales lead* |
| *Approve discount > 15%* | *Approved quote* | 2 | 4 | 3 | 5 | 4 | 2 | 3 | *Human* | *Agent drafts justification* |

## Agent Spec (one per agent)

Each agent that comes out of the matrix gets a short spec:

```
Agent name:
Purpose (which gap it closes):
Activities performed:
Inputs (source systems):
Outputs (and where they go):
Tools / integrations:
Autonomy level (see governance.md):
Escalation triggers:
KPIs it influences:
```
