# Department: Customer Service

## Scope

- **Typical processes:** ticket intake, triage and routing, resolution, escalation, follow-up, feedback collection
- **Primary outcomes:** customer satisfaction, retention, cost to serve
- **Common KPIs:** first response time, resolution time, first contact resolution (FCR), CSAT, backlog, cost per ticket, escalation rate
- **Common systems:** helpdesk/ticketing, live chat, WhatsApp, phone/IVR, knowledge base, CRM

## Typical Pains (hypotheses to test)

- Slow first response, especially outside office hours
- The same questions get answered manually again and again
- Tickets bounce between teams before reaching the right one
- Agents can't find answers in the knowledge base
- Escalations lack context, so customers repeat themselves

## Questions by Stage

### Discovery (Stages 1–6)

| Stage | Question | Why it matters | Evidence to collect |
|---|---|---|---|
| Pain | What do customers complain about most: speed, accuracy, or having to repeat themselves? | Defines which pain matters | CSAT comments, reviews |
| Impact | How many customers churn after a bad support experience? | Links service to revenue | Churn vs ticket history |
| Baseline | What are the first response time and resolution time, by channel? | Channel-level baseline | Helpdesk reports |
| Baseline | What share of tickets are repetitive questions? | Deflection potential | Ticket category analysis |
| Root Cause | Why do tickets get reassigned? | Routing quality | Reassignment logs |
| Root Cause | Is the knowledge base complete, current and trusted by staff? | Knowledge gap vs process gap | KB audit, staff survey |

### Process Engineering (Stages 7–9)

| Stage | Question | Why it matters | Evidence to collect |
|---|---|---|---|
| Process | How does a ticket move from intake to closure, and where does it wait? | As-is flow | Ticket lifecycle timestamps |
| Process | What information must be gathered before a ticket can be resolved? | Intake design | Resolution checklist |
| Output | What does a well-documented resolved ticket look like? | Output standard | Sample tickets |
| Output | What must an escalation hand-off contain? | Avoids customers repeating themselves | Escalation template |
| Improvement | Which ticket types could be solved by self-service or better product/docs? | Eliminate demand | Top-10 ticket reasons |
| Improvement | Can routing be decided by category and customer tier rules? | Standardize/automate | Routing rules |

### Agentic Implementation (Stages 10–12)

| Stage | Question | Why it matters | Evidence to collect |
|---|---|---|---|
| Agentic Design | Which ticket types have clear, documented answers? | Safe automation scope | KB coverage per category |
| Agentic Design | Can an agent access order, account and ticket history? | Context for resolution | System/API inventory |
| Governance | Which actions (refunds, credits, account changes) need human approval? | Decision rights | Refund/credit policy |
| Governance | How will customers reach a human when they want one? | Trust + compliance | Escalation path design |
| Measurement | How will we check that automation doesn't lower CSAT? | Guardrail metric | CSAT for agent vs human tickets |

## Common Agent Patterns (only after Discovery and Process Engineering)

| Agent | Activities | Typical Autonomy | Human Owner |
|---|---|---|---|
| Triage Agent | Classifies, tags priority, routes tickets | L3–L4 | Support lead |
| FAQ Resolution Agent | Answers documented questions from the KB | L3 | Support lead |
| Reply Drafting Agent | Drafts replies for human agents | L1 | Support agent |
| Escalation Summary Agent | Summarizes history and context on escalation | L4 | Tier-2 lead |
| Knowledge Gap Agent | Finds recurring questions missing from the KB | L1 | KB owner |
