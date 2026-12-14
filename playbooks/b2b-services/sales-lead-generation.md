# Playbook: B2B Services · Sales · Lead Generation

**Industry:** [B2B Services](../../questions/industries/b2b-services.md)
**Department:** [Sales](../../questions/departments/sales.md)
**Status:** Draft. All numbers are **illustrative** (taken from the [worked example in the README](../../README.md#worked-example-b2b-lead-generation)) until validated with client data.

---

## Layer 1: Business Discovery

| Stage | Finding |
|---|---|
| 1. Pain | Many leads are never followed up. |
| 2. Impact | Lost revenue opportunities. *Illustrative: 300 unworked leads/month × lead-to-deal rate × average contract value.* |
| 3. Outcome | Primary KPI: lead-to-opportunity conversion rate · Target: set with client · Guardrails: lead quality as rated by reps, unsubscribe/complaint rate |
| 4. Baseline | 500 leads/month; 40% receive any follow-up. |
| 5. Gap | 60% of leads (≈300/month) get no follow-up. |
| 6. Root Cause | No lead assignment or follow-up system. Leads arrive in several channels and nobody owns them. |

**Gate check:** ☑ Gap is quantified ☐ Root cause validated with evidence (*to do: check CRM source data against channel volumes*)

> **Note:** the root cause is about the *process* (assignment and ownership), not about missing AI. Fixing assignment alone may close much of the gap.

---

## Layer 2: Process Engineering

### 7. As-Is Process

```
Lead arrives (web form / email / WhatsApp / event)
   → sits in whichever inbox received it
   → someone forwards it "when they see it"
   → rep calls if they have time
   → outcome rarely logged
```

| Step | Who | System | Wait time | Problem |
|---|---|---|---|---|
| Capture | Whoever receives it | Email, WhatsApp, form | — | Not all channels reach the CRM |
| Assignment | Informal | None | Hours to never | No owner, no rule |
| Qualification | Rep (ad hoc) | Rep's own judgment | — | No shared definition of "qualified" |
| Follow-up | Rep | Email/phone | Days | No cadence and no reminders |
| Logging | Rep (sometimes) | CRM | — | Manager cannot see what happened |

### 8. Outputs

| Step | Output | Quality criteria | Consumer |
|---|---|---|---|
| Capture | Lead record in CRM | All channels, with source and timestamp | Assignment |
| Qualification | Qualified lead + lead profile | Scored against rubric, required fields filled | Rep |
| Assignment | Lead with owner + SLA | Owner set within X minutes | Rep, manager |
| Follow-up | Follow-up record | Each touch logged with outcome and next step | Manager, forecasting |

### 9. To-Be Process

| Change | Type | Rationale |
|---|---|---|
| Route all channels into the CRM | Standardize | One source of truth |
| Define a written qualification rubric with sales leadership | Standardize | Shared definition of "qualified" |
| Assign by rule (segment/region/round-robin) with a response SLA | Automate (rules) | Removes the ownership gap, which is the root cause |
| Fixed follow-up cadence per segment (e.g. 3 touches in 10 days) | Standardize | Consistent coverage |
| Drop manual lead-forwarding emails | Eliminate | Replaced by assignment rule |

```
Lead arrives (any channel)
   → logged in CRM automatically
   → scored against the rubric
   → assigned by rule, SLA timer starts
   → follow-up cadence runs
   → each touch logged → manager dashboard
```

**Gate check:** ☑ Works on paper without AI (rules + cadence + CRM) ☐ Stakeholders agreed

---

## Layer 3: Agentic Implementation

### 10. Agentic Design

| Activity | Executor | Why |
|---|---|---|
| Channel → CRM capture | Automation (integration) | Structured, high volume, clear rules |
| Extract needs from free-text messages | AI agent | Unstructured input |
| Enrich company/contact profile | AI agent | Unstructured web research, low cost of error |
| Score against rubric | AI agent | Rubric needs some judgment; reversible |
| Assign by rule | Automation | Clear rules |
| Draft and send follow-ups | AI agent + rep approval at first | Customer-facing; error hurts the brand |
| Discovery call, negotiation | Human | Relationship and trust |

**Agent specs**

```
Agent name: Lead Qualification Agent
Purpose: Close the qualification part of the follow-up gap
Activities: Extract needs, enrich profile, score against rubric, flag grey-zone leads
Inputs: CRM lead record, form/email/chat text, public company info
Outputs: Lead score, lead profile, routing recommendation → CRM
Tools: CRM API, web search
Autonomy level: L3
Escalation triggers: Score in grey zone; enterprise-size account; missing contact data
KPIs: Qualification rate, time-to-qualify, rep-rated lead quality
```

```
Agent name: Follow-up Agent
Purpose: Close the follow-up gap (60% → target)
Activities: Draft personalized follow-ups per cadence, send, log, detect replies and hand them to the rep
Inputs: Qualified lead profile, cadence template, conversation history
Outputs: Sent messages, follow-up records in CRM, reply alerts
Tools: CRM API, email/WhatsApp API
Autonomy level: L2 → L3 after quality threshold
Escalation triggers: Any reply from the lead; pricing/contract questions; key accounts
KPIs: Follow-up coverage, response time, reply rate
```

### 11. Governance

| Decision | Agent Role | Human Owner | Autonomy | Escalation Trigger |
|---|---|---|---|---|
| Qualify and route lead | Scores + routes | Sales manager | L3 | Grey-zone score, enterprise account |
| Send follow-up message | Drafts (+ sends at L3) | Assigned rep | L2 → L3 | Lead replies; key account |
| Quote price or discount | Prepares context only | Rep / sales manager | L0–L1 | Always human |
| Escalations and exceptions | Summarizes context | Sales manager | L1 | — |

Promotion of the Follow-up Agent from L2 to L3 requires fewer than 2% of drafts edited over 4 weeks (*illustrative threshold; agree with client*).

### 12. Measurement

| KPI | Type | Baseline | Target | Review cadence |
|---|---|---|---|---|
| Lead-to-opportunity rate | Primary | *TBD* | *TBD* | Monthly |
| Follow-up coverage | Leading | 40% | *TBD* | Weekly |
| Median lead response time | Leading | *TBD* | *TBD* | Weekly |
| Qualification rate | Leading | *TBD* | *TBD* | Weekly |
| Rep-rated lead quality | Guardrail | *TBD* | No decrease | Monthly |
| Unsubscribe / complaint rate | Guardrail | *TBD* | No increase | Weekly |

---

## Agent Workflow (To-Be)

```
 [Web form] [Email] [WhatsApp] [Event list]
        │      │        │          │
        └──────┴────┬───┴──────────┘
                    ▼
        (Automation) Capture into CRM
                    ▼
        [Lead Qualification Agent]  ── grey zone / enterprise ──▶ 👤 Sales manager
          extract · enrich · score
                    ▼
        (Automation) Assign by rule + SLA timer
                    ▼
        [Follow-up Agent]  ── L2: draft ──▶ 👤 Rep approves ──▶ send
          cadence · log · detect reply
                    │
            lead replies
                    ▼
               👤 Rep takes over (discovery call, proposal, negotiation)
                    ▼
        📊 Dashboard: coverage · response time · conversion vs baseline
```

## Lessons / Open Questions

- Validate the root cause first. If assignment rules alone close most of the gap, agents may only be needed for enrichment and drafting.
- Who owns the qualification rubric, and how often is it reviewed?
- Which outreach channels are allowed under data protection rules and platform policies (see the industry overlay)?
