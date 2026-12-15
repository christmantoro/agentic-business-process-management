# Agentic Business Process Management (Agentic BPM)

Research and implementation of a framework that helps businesses **redesign their business processes**, and then decide where AI agents should help run them.

> **Business Outcome → Process Improvement → Agentic Automation**
>
> Not the other way around.

Most AI-agent projects start by asking *"Which agents should we build?"* This project starts by asking *"Which business problem needs solving, and what result do we want?"* Agents are the last step. Before them come a clear understanding of the problem and a better process. We sell business improvement, not an AI agent rollout.

---

## Table of Contents

- [Why This Project](#why-this-project)
- [The Framework: 12 Stages](#the-framework-12-stages)
- [Three Layers](#three-layers)
- [Outcome vs Output vs Activity](#outcome-vs-output-vs-activity)
- [Worked Example: B2B Lead Generation](#worked-example-b2b-lead-generation)
- [Research Scope](#research-scope)
- [Implementation Scope](#implementation-scope)
- [Roadmap](#roadmap)
- [Repository Structure](#repository-structure)
- [Contributing](#contributing)
- [License](#license)

---

## Why This Project

Companies adopt AI agents and see little change in revenue, cost, cycle time or quality, for three common reasons:

1. **Automating a broken process.** An agent that runs a bad process faster gives you bad results faster.
2. **No baseline.** Without current-state numbers, nobody can show that an improvement happened.
3. **Unclear accountability.** Nobody decided which decisions need a human, so agents get either too much freedom or so little that they add nothing.

Agentic BPM fixes this with a methodology in which every agent traces back to a measured business gap, a known root cause and a redesigned process.

---

## The Framework: 12 Stages

| # | Stage | Focus | Key Question |
|---|---|---|---|
| 1 | **Pain** | Business Problem | What is the biggest problem the business faces? |
| 2 | **Impact** | Business Impact | How does the problem affect revenue, cost, time or quality? |
| 3 | **Outcome** | Desired Result | What business result do we want to achieve? |
| 4 | **Baseline** | Current Performance | How does the process perform today? |
| 5 | **Gap** | Performance Gap | What is the difference between today and the target? |
| 6 | **Root Cause** | Problem Analysis | Why does the gap exist? |
| 7 | **Process** | Process Discovery | How does the business process actually run today? |
| 8 | **Output** | Expected Deliverables | What must each process step produce? |
| 9 | **Improvement** | Process Optimization | What should be changed, removed or automated? |
| 10 | **Agentic Design** | Agent Architecture | Which activities can AI agents perform? |
| 11 | **Governance** | Human Accountability | Which decisions require human approval? |
| 12 | **Measurement** | Performance Measurement | How do we measure whether the improvement worked? |

---

## Three Layers

The 12 stages fall into three layers, and each layer has one end goal.

### 1. Business Discovery: *what is wrong, and what do we want?*

`Pain → Impact → Outcome → Baseline → Gap → Root Cause`

**End goal:** We understand which business problem needs to be solved.

### 2. Process Engineering: *how is the work done, and how should it be done?*

`Process Discovery → Process Mapping → Output Definition → Process Improvement → Workflow Redesign`

**End goal:** We have a better business process.

### 3. Agentic Implementation: *how does technology help run the new process?*

`Agentic Design → Agent Assignment → Human-in-the-loop → System Integration → Performance Measurement`

**End goal:** We have a measurable improvement in business performance.

```
┌──────────────────────┐   ┌──────────────────────┐   ┌──────────────────────┐
│  BUSINESS DISCOVERY  │──▶│ PROCESS ENGINEERING  │──▶│AGENTIC IMPLEMENTATION│
│  Pain · Impact       │   │ Discovery · Mapping  │   │ Agent Design         │
│  Outcome · Baseline  │   │ Output · Improvement │   │ Human-in-the-loop    │
│  Gap · Root Cause    │   │ Workflow Redesign    │   │ Integration · Metrics│
└──────────────────────┘   └──────────────────────┘   └──────────────────────┘
        ▲                                                         │
        └──────────────── Measurement feeds new baseline ─────────┘
```

---

## Outcome vs Output vs Activity

The framework keeps these three terms apart:

| Term | Meaning | Example |
|---|---|---|
| **Outcome** | The business result we want | Higher conversion rate |
| **Output** | What a process step produces | A qualified lead, ready for follow-up |
| **Activity** | The work that produces the output | Collecting information, validating needs, lead scoring |

Agents perform **activities** and produce **outputs**. The business judges them by **outcomes**.

---

## Worked Example: B2B Lead Generation

A B2B company struggles to generate qualified leads.

| Stage | Example |
|---|---|
| Pain | Many leads never get a follow-up |
| Impact | Lost revenue opportunities |
| Outcome | More qualified leads and a higher conversion rate |
| Baseline | 500 leads/month, only 40% followed up |
| Gap | 60% of leads get no follow-up |
| Root Cause | No system for lead assignment or follow-up |
| Process | Lead capture → Qualification → Assignment → Follow-up |
| Output | Qualified lead, lead profile, follow-up record |
| Improvement | Standardize qualification and follow-up |
| Agentic Design | Lead Qualification Agent, Follow-up Agent |
| Governance | Sales manager handles escalations and approvals |
| Measurement | Response time, qualification rate, conversion rate |

**Note:** we do **not** start by building a Lead Qualification Agent. First we find out *why* 60% of leads get no follow-up. The cause may be a poor assignment process rather than a lack of AI.

---

## Research Scope

Questions this project investigates:

- **Methodology:** How do established BPM methods (BPM lifecycle, Lean, Six Sigma DMAIC, process mining) map onto the 12 stages, and what changes once agents enter the process?
- **Agent suitability:** Which criteria decide whether an activity suits an AI agent, a deterministic automation, or a human? Examples: volume, variability, judgment required, cost of error.
- **Human-in-the-loop design:** Which approval, escalation and audit patterns keep a human accountable without making the human a bottleneck?
- **Measurement:** Which leading and lagging indicators show that an agentic redesign improved business performance?
- **Case studies:** Apply the framework to real processes such as lead generation, procurement, customer support, invoicing and onboarding.

---

## Implementation Scope

Planned deliverables that turn the framework into tools a consultant or business team can use:

| Deliverable | Layer | Description |
|---|---|---|
| Discovery templates | Business Discovery | Structured worksheets for Pain → Root Cause, with baseline and gap calculations |
| Process mapping kit | Process Engineering | As-is / to-be process templates (BPMN-compatible) with outputs per step |
| Agent suitability matrix | Agentic Implementation | Scoring model for which activities to give to agents, automation or humans |
| Governance playbook | Agentic Implementation | Decision-rights matrix (RACI for humans and agents), escalation rules, audit trail |
| Reference agents | Agentic Implementation | Example agents for the worked examples (e.g. lead qualification, follow-up) |
| Measurement dashboard | Measurement | KPI tracking from baseline through post-improvement |

---

## Roadmap

- [x] Define the 12-stage framework and its three layers ([framework](framework/README.md) · [Bahasa Indonesia](framework/README.id.md))
- [x] Framework docs: gates, improvement order, agent suitability, governance levels
- [x] Core 12-stage question bank
- [x] Department question banks: Sales, Customer Service, Finance (AP)
- [x] Industry overlay: B2B Services
- [x] First playbook: B2B Services · Sales · Lead Generation (illustrative numbers)
- [ ] Validate the lead generation playbook with real client data
- [ ] Literature review: BPM, Lean/Six Sigma, process mining, agentic AI
- [ ] More departments: HR, Procurement, Operations, Marketing
- [ ] More industry overlays (e.g. manufacturing, retail/distribution, financial services, healthcare)
- [ ] Visual illustrations: framework overview, 3-layer flow, agent workflow per playbook
- [ ] Process engineering templates (as-is / to-be, BPMN)
- [ ] KPI library and measurement dashboard
- [ ] Reference agent implementation for the first playbook

---

## Repository Structure

```
.
├── README.md
├── framework/                     # The method
│   ├── README.md                  # 12 stages, 3 layers, gates, improvement order
│   ├── README.id.md               # Same, in Bahasa Indonesia
│   ├── agent-suitability.md       # Stage 10: agent vs automation vs human scoring
│   └── governance.md              # Stage 11: autonomy levels L0–L4, decision rights
├── questions/                     # "Asking the right questions"
│   ├── README.md                  # How core + department + industry combine
│   ├── core/12-stage-questions.md # Universal questions per stage
│   ├── departments/               # sales, customer-service, finance-ap, _template
│   └── industries/                # b2b-services, _template
├── playbooks/                     # End-to-end worked examples (industry × department)
│   ├── _template.md
│   └── b2b-services/sales-lead-generation.md
└── templates/
    └── discovery-worksheet.md     # Blank worksheet for stages 1–6
```

### How to Use

1. Read the [framework](framework/README.md).
2. Build a discovery script from [question banks](questions/README.md): core + department + industry overlay.
3. Run discovery with the [worksheet](templates/discovery-worksheet.md).
4. Write up the engagement as a playbook from the [playbook template](playbooks/_template.md). See the [lead generation playbook](playbooks/b2b-services/sales-lead-generation.md) for a finished example.

---

## Contributing

Contributions are welcome, especially:

- Real-world process examples and case studies
- Research references on BPM, process improvement and agentic systems
- Improvements to the templates and the scoring model

When proposing an agent, show the chain behind it: **Pain → Gap → Root Cause → Improved Process → Agent**. An agent without that chain is out of scope.

---

## License

This work is licensed under the [Creative Commons Attribution 4.0 International License](LICENSE) (CC BY 4.0). You may use, share and adapt it, including commercially, as long as you credit **Anthony Christmantoro** ([www.anthony.id](https://www.anthony.id/)), link to the license and say if you made changes.
