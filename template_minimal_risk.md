# AI System Documentation: [System Name]

> **Document type**: EU AI Act — Minimal Risk AI System Record
> **Company**: [COMPANY_NAME]
> **Product / feature**: [product or feature name]
> **Version**: 0.1
> **Last updated**: [date]
> **Owner**: [team/person responsible]
> **Approver**: [name — must be a human; document stays Draft until this is set]
> **Status**: Draft *(update to Under Review / Approved only after human sign-off)*
> **Next review date**: [date + 12 months — or earlier if a reclassification trigger event occurs]

---

## 1. System Identification

| Field | Value |
|---|---|
| AI System Name | |
| Internal ID / Reference | |
| Product / Feature | |
| Version / Release | |
| Deployment environment | ☐ Cloud ☐ On-premise ☐ Hybrid |
| Geography of deployment | |
| Organisation role | ☐ Provider ☐ Deployer ☐ Both |
| Third-party AI provider (if any) | |

---

## 2. Purpose and Functionality

### 2.1 Business Purpose
[Describe the problem this AI system solves and its intended benefit.]

### 2.2 Functional Description
[Describe what the system does technically: input data → processing → output. Include model type if known.]

### 2.3 Inputs
| Input | Type | Source | Contains Personal Data? |
|---|---|---|---|
| | | | ☐ Yes ☐ No |

### 2.4 Outputs
| Output | Type | How Used | Human Review Before Action? |
|---|---|---|---|
| | | | ☐ Yes ☐ No ☐ N/A |

### 2.5 Human Oversight
[Describe what human review or override mechanisms exist.]

---

## 3. Risk Assessment

### 3.1 EU AI Act Classification
- **Risk tier**: Minimal Risk
- **Rationale**: [Explain why, with article references — e.g. "(Art. 5, Annex III §4, §5 checks all negative; Art. 50 not applicable — no conversational interface)"]
- **Annex III categories checked and excluded**: [List which categories were considered and why they do not apply]

### 3.2 Known Limitations and Risks
| Risk | Likelihood | Mitigating Measure |
|---|---|---|
| False positive / incorrect output | | |
| Data quality dependency | | |
| Model drift over time | | |

---

## 4. Data Governance

### 4.1 Data processed
[Describe the categories of data the AI processes.]

### 4.2 Personal data
- Contains personal data: ☐ Yes ☐ No
- If yes, GDPR legal basis: ____________
- Data Processing Agreement in place with AI sub-processor: ☐ Yes ☐ No ☐ N/A
- GDPR Art. 22 (automated decision-making) applicable: ☐ Yes ☐ No
- If yes, safeguard implemented: ____________

### 4.3 Data retention
[How long is data retained by the AI system or its sub-processors?]

---

## 5. Third-Party AI Services

| Service | Provider | Purpose | Provider AI Documentation |
|---|---|---|---|
| | | | |

---

## 6. Partner and Customer Obligations

[If distributing via channel partners, describe pass-through obligations here.
If direct to end customers, adjust accordingly. Delete this section if internal use only.]

- Partners must inform end customers of AI-assisted features during product onboarding
- Partners must not configure the AI system outside its documented intended use
- Organisation's terms and Data Processing Agreement must be passed through to end customers

---

## 7. Change Log

> Every new task created for this model must produce a corresponding entry in this log before
> the change is deployed. Each entry must answer: does this change affect the model's risk
> classification, data inputs, output scope, or affected persons? If yes, trigger a
> reclassification review.

| Date | Task / Ref | Change description | Classification impact? | Author |
|---|---|---|---|---|
| | — | Initial creation | N/A | |

---

## Open Items

*Remove this section when all items are resolved. Document must not move from Draft to Under Review until this table is empty.*

| # | Section | Open question | Required by | Assigned to |
|---|---|---|---|---|
| | | | | |

---

*Regulation (EU) 2024/1689 · Minimal Risk — no mandatory AI Act obligations currently apply*
*High-risk obligations apply from 2 December 2027 (Annex III systems) — per Digital Omnibus provisional agreement, 7 May 2026*
