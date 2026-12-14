# Department: Sales

## Scope

- **Typical processes:** lead capture, lead qualification, lead assignment, follow-up, proposal/quotation, deal closing, account handover
- **Primary outcomes:** revenue growth, conversion rate, sales cycle length
- **Common KPIs:** lead response time, lead-to-opportunity rate, win rate, sales cycle (days), pipeline value, follow-up coverage
- **Common systems:** CRM, marketing automation, email, WhatsApp/chat, quotation tools

## Typical Pains (hypotheses to test)

- Leads are not followed up, or are followed up too late
- Reps spend their time on low-quality leads
- No shared definition of a "qualified lead"
- Proposals take too long to prepare
- Pipeline data in the CRM is incomplete or out of date

## Questions by Stage

### Discovery (Stages 1–6)

| Stage | Question | Why it matters | Evidence to collect |
|---|---|---|---|
| Pain | Where do deals get lost most often: before contact, after the first call, or at the proposal? | Locates leakage in the funnel | Funnel report by stage |
| Pain | Do sales and marketing agree on what a qualified lead is? | Misalignment is a common root pain | Written definitions (if any) |
| Impact | What is the average deal value, and how many deals are lost each month to slow or missing follow-up? | Puts a value on the leak | CRM won/lost data |
| Baseline | What is the median time from lead capture to first contact? | Response time drives conversion | CRM timestamps |
| Baseline | What percentage of leads gets at least one follow-up? Three? | Follow-up coverage | Activity logs |
| Root Cause | How are leads assigned today: rules, round-robin, or whoever grabs them? | Assignment is often the real cause | Assignment rules, interviews |
| Root Cause | How much of a rep's week goes to admin versus selling? | Capacity problem vs process problem | Time study, rep survey |

### Process Engineering (Stages 7–9)

| Stage | Question | Why it matters | Evidence to collect |
|---|---|---|---|
| Process | Which channels do leads come in through, and do they all end up in the CRM? | Lost leads at intake | Channel list vs CRM sources |
| Process | What information does a rep need before the first call, and where do they get it? | Research effort | Rep walkthrough |
| Output | What does a "ready-to-call" lead record contain? | Output definition for qualification | Sample lead records |
| Output | What should a follow-up record contain for a manager to coach from it? | Output quality | CRM activity samples |
| Improvement | Can qualification criteria be written as a scoring rubric? | Enables standardization | Draft rubric |
| Improvement | Which follow-up steps can be templated by segment? | Standardization | Email/message templates |

### Agentic Implementation (Stages 10–12)

| Stage | Question | Why it matters | Evidence to collect |
|---|---|---|---|
| Agentic Design | Which lead data comes in unstructured (form free text, emails, chats)? | Agent candidates for enrichment and qualification | Input samples |
| Agentic Design | Can an agent read and write the CRM through an API? | Integration feasibility | CRM API docs |
| Governance | Which messages must never be sent without a rep's review (pricing, contracts, key accounts)? | Approval boundaries | Sales policy |
| Governance | What discount or commitment level needs manager approval? | Decision rights | Approval matrix |
| Measurement | How will we attribute conversion changes to the redesign, not to seasonality? | Valid measurement | Control group or before/after design |

## Common Agent Patterns (only after Discovery and Process Engineering)

| Agent | Activities | Typical Autonomy | Human Owner |
|---|---|---|---|
| Lead Enrichment Agent | Researches company/contact, fills CRM fields | L3–L4 | Sales ops |
| Lead Qualification Agent | Scores against the rubric, routes to rep or nurture | L3 | Sales manager |
| Follow-up Agent | Drafts and sends sequenced follow-ups, logs activity | L2 → L3 | Assigned rep |
| Proposal Drafting Agent | Builds a first proposal draft from discovery notes | L1 | Rep + manager |
| Pipeline Hygiene Agent | Flags stale deals and missing fields | L3 | Sales manager |
