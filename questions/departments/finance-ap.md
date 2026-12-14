# Department: Finance (Accounts Payable)

## Scope

- **Typical processes:** invoice receipt, data capture, PO/receipt matching (3-way match), approval, payment scheduling, vendor inquiries, month-end accruals
- **Primary outcomes:** lower processing cost, on-time payment, fewer errors and less fraud, better cash management
- **Common KPIs:** cost per invoice, invoice cycle time, first-pass match rate, exception rate, late payment penalties, early-payment discounts captured, duplicate payments
- **Common systems:** ERP/accounting system, email inbox, OCR/document capture, banking portal, approval workflow tools

## Typical Pains (hypotheses to test)

- Invoices arrive in many formats and are typed in by hand
- Approvals stall in someone's inbox
- Mismatches between invoice, PO and goods receipt take days to resolve
- Late payments damage vendor relationships or trigger penalties
- The team spends hours answering "when will I be paid?" emails

## Questions by Stage

### Discovery (Stages 1–6)

| Stage | Question | Why it matters | Evidence to collect |
|---|---|---|---|
| Pain | Which part of AP causes the most overtime: data entry, matching, approvals, or vendor inquiries? | Locates the pain | Team interview, overtime records |
| Impact | How much is lost to late payment penalties and missed early-payment discounts? | Financial impact | Payment history, vendor terms |
| Baseline | How many invoices per month, and what is the cost and cycle time per invoice? | Baseline | ERP reports, headcount |
| Baseline | What percentage of invoices match on the first pass? | Quality baseline | Exception reports |
| Root Cause | What are the top reasons for match exceptions? | Root cause by category | Exception log analysis |
| Root Cause | Where do approvals wait the longest, and why? | Approval bottleneck | Approval timestamps |

### Process Engineering (Stages 7–9)

| Stage | Question | Why it matters | Evidence to collect |
|---|---|---|---|
| Process | Through which channels do invoices arrive (email, paper, portal), and who receives them? | Intake fragmentation | Channel volumes |
| Process | How are exceptions handled, by whom, and with what communication? | Exception flow | Walkthrough |
| Output | What fields must be captured for an invoice to be posted? | Output definition | ERP posting requirements |
| Output | What does a complete approval record need for audit? | Audit-ready output | Audit requirements |
| Improvement | Can approval thresholds and routing be simplified? | Fewer approvals | Delegation of authority policy |
| Improvement | Can vendors be required to use a single channel or format? | Eliminate variability | Vendor communication plan |

### Agentic Implementation (Stages 10–12)

| Stage | Question | Why it matters | Evidence to collect |
|---|---|---|---|
| Agentic Design | What share of invoices are unstructured (PDF, scan, email body)? | Extraction agent scope | Invoice samples |
| Agentic Design | Can an agent read POs and receipts, and draft entries in the ERP? | Integration feasibility | ERP API access |
| Governance | Which actions must never be automated (payment release, vendor bank detail changes)? | Fraud control | Internal control policy |
| Governance | What segregation-of-duties rules apply? | Compliance | SoD matrix, auditor input |
| Measurement | How will we track error and duplicate rates after automation? | Guardrail | Exception and duplicate reports |

## Common Agent Patterns (only after Discovery and Process Engineering)

| Agent | Activities | Typical Autonomy | Human Owner |
|---|---|---|---|
| Invoice Extraction Agent | Reads invoices, extracts fields, validates format | L3 | AP lead |
| Matching Agent | Performs 3-way match, explains exceptions | L3 | AP lead |
| Exception Resolution Agent | Drafts queries to vendors/requesters, tracks replies | L2 | AP clerk |
| Vendor Inquiry Agent | Answers payment status questions from ERP data | L3 | AP lead |
| Payment Release | — (kept human for fraud control) | L0 | Finance manager |
