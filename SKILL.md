---
name: ai-documentation
description: >
  Generate structured EU AI Act compliance documentation for AI systems built or deployed
  by any organisation. Use this skill whenever the user wants to document an AI feature,
  AI system, or AI-powered workflow — including machine learning models, LLM integrations,
  automation pipelines, or any AI capability in a product or internal system. Also use when
  the user pastes or uploads a meeting transcript discussing an AI implementation and wants
  to convert it into formal compliance documentation. Triggers on phrases like "document
  this AI feature", "write AI Act docs", "turn this transcript into documentation",
  "EU AI Act compliance doc", "AI register entry", "create AI system documentation for",
  or any request to produce structured markdown for an AI system under EU AI Act requirements.
---

# EU AI Act Documentation Skill

Produces structured, wiki-ready Markdown documentation for AI systems developed or deployed
by any organisation, in compliance with Regulation (EU) 2024/1689 (the EU AI Act).

---

## Prompt Triggers — What to Output for Common Requests

When the user sends any of the phrases below, output the corresponding content exactly as defined in this skill. Do not summarise, paraphrase, or add additional commentary unless asked.

| If the user says... | Output |
|---|---|
| "Give me the interview questions" / "interview questions" | The full **Reproducible Interview Questions** section below |
| "Give me the Minimal Risk template" / "blank Minimal Risk template" | The full **TEMPLATE: Minimal-Risk AI System** section below |
| "Give me the Limited Risk template" / "blank Limited Risk template" | The full **TEMPLATE: Limited-Risk AI System** section below |
| "Give me the High Risk template" / "blank High Risk template" | The full **TEMPLATE: High-Risk AI System** section below |
| "Give me the process guide" / "how does this process work" | The full **Reproducible Process Guide** section below |
| "Give me the company config" / "blank company config" | Tell the user the `company_config.md` file is included in the toolkit download and direct them to fill it in before starting |

---

## Setup

Before generating documentation, check whether a `company_config.md` file has been provided.
If it has, read it first and use the values defined there wherever company-specific placeholders
appear (e.g. [COMPANY_NAME], [COMPANY_LEGAL_NAME], [AI_REGISTER_LOCATION]).

If no config file is present, use the placeholders as-is and note at the top of the output
that the user should complete the company_config.md before finalising the document.

---

## Quick Reference: Key Regulatory Facts

| Item | Detail |
|---|---|
| Regulation | Regulation (EU) 2024/1689 — OJ L 2024/1689, 12 July 2024 |
| In force | 1 August 2024 |
| High-risk AI obligations apply | 2 December 2027 (Annex III systems) — per Digital Omnibus provisional agreement, 7 May 2026; pending formal adoption |
| Art. 50 transparency obligations apply | 2 August 2026 (chatbot disclosure, emotion recognition, deepfake labelling); Art. 50(2) watermarking delayed to 2 December 2026 per Digital Omnibus |
| Enforcement authority | EU AI Office (GPAI); National Competent Authorities per Member State |
| Max penalty | €35M or 7% global turnover (prohibited AI); €15M or 3% (high-risk violations) |

---

## Citation Style — EU AI Act References

All references to the EU AI Act within documentation must follow the **concise official citation style** below.

### Rules

- Always abbreviate **Article** as **Art.** (e.g. `Art. 3(1)`, `Art. 5`, `Art. 50`)
- Always use **§** for Annex III paragraphs (e.g. `Annex III §4`, `Annex III §5`)
- Group related checks into a single bracketed summary at the end of a justification sentence
- Use the phrase **"checks all negative"** when all relevant prohibited/high-risk checks were evaluated and none matched
- Use **"not applicable"** for obligations that were considered but do not apply, with a short reason

### Citation patterns

| Situation | Format |
|---|---|
| All prohibited + high-risk checks clear | `(Art. 5, Annex III §4, §5 checks all negative)` |
| Specific high-risk check cleared with reason | `(Annex III §5 check negative — model operates at company level, not natural person level)` |
| Transparency obligation does not apply | `(Art. 50 not applicable — no conversational interface)` |
| Combined justification close | `(Art. 5, Annex III §4, §5 checks all negative; Art. 50 not applicable — no conversational interface)` |
| AI system definition reference | `Art. 3(1)` |
| Serious incident reporting reference | `Art. 73` |
| Human oversight obligation reference | `Art. 14` |
| Data governance obligation reference | `Art. 10` |
| Accuracy and robustness obligation reference | `Art. 15` |

### Example justification (Minimal Risk)

```
**Justification**: The model produces internal forecasts and does not affect any natural
person's rights, employment, or access to services (Art. 5, Annex III §4, §5 checks all negative).
Output is consumed exclusively by internal staff and is not exposed to end customers
(Art. 50 not applicable — no conversational interface).
```

---

## Workflow: Two Entry Points

### Entry Point A — Direct documentation request
User describes an AI feature or system verbally or in writing.
→ Proceed to [Step 1: Classify the AI system].

### Entry Point B — Meeting transcript
User provides a meeting transcript (copied text or uploaded file) about an AI implementation.
→ First run Transcript Extraction, then proceed to Step 1.

---

## Transcript Extraction

When given a meeting transcript, extract the following before writing any documentation.
Work through the transcript systematically and produce a structured extraction block:

```
EXTRACTION BLOCK
================
AI System Name:          [what is the AI feature/system discussed?]
Business Purpose:        [what problem does it solve?]
How It Works:            [technical description — model type, data inputs, outputs]
Data Used:               [what data is processed? personal data? invoice data? employee data?]
Decision Made:           [what does the AI decide or recommend? does a human review it?]
Users/Affected Persons:  [who uses it? who is affected by its outputs?]
Deployment Context:      [cloud? on-prem? embedded in a product? internal tool?]
Third-party AI services: [any external AI APIs or models used?]
Known Risks Mentioned:   [any risks, edge cases, or concerns raised in the meeting?]
Open Questions:          [anything unresolved or unclear from the transcript?]
```

Present this extraction block to the user and ask them to confirm or correct it before proceeding
to generate the full documentation. Do not generate the documentation until confirmed.

---

## Open Items Convention

If any interview question cannot be answered from the transcript or direct knowledge:
- Do **NOT** leave the field blank, skip it, or mark it as N/A without explanation
- Do **NOT** invent or assume an answer
- Mark it explicitly in a dedicated **Open Items** table at the bottom of the generated document

**Open Items table format** (add at the bottom of any generated document where gaps exist):

| # | Section | Open question | Required by | Assigned to |
|---|---|---|---|---|
| 1 | Section 4 | GDPR legal basis for personal data in training set | Legal compliance | DPO / Legal |
| 2 | Section 6 | Acceptable error rate threshold not yet defined | Business decision | Model owner + business stakeholder |

This table must be fully resolved before the document status can move from **Draft** to **Under Review**.

---

## Step 1: Classify the AI System

Before writing documentation, determine the EU AI Act risk tier. Ask the user for any missing information.

### 1a. Is it an AI system at all?

Per Art. 3(1), an AI system must: be machine-based, operate with varying autonomy, infer from
inputs, and generate outputs (predictions, content, recommendations, decisions). Simple rule-based
logic (e.g. static matching rules, threshold filters with no learned component) is **not** an AI system
under the Act.

**If not an AI system**: Document it as a "Rule-based Automated Process" (no AI Act obligations apply).
**If it is an AI system**: Continue.

### 1b. Risk tier checklist

Work through this in order — stop at the first match:

**UNACCEPTABLE RISK (Art. 5 — Prohibited)**
- Real-time remote biometric identification in public spaces for law enforcement
- Social scoring of individuals by public authorities
- Subliminal manipulation or exploitation of vulnerabilities
- Emotional inference in workplace/educational settings (except safety/medical)

→ If any match: **STOP. This system cannot be deployed. Escalate to Legal immediately.**

**HIGH RISK (Art. 6–51, Annex III)**
Check if the system falls into any Annex III category:
- **Employment / worker management** (Annex III §4): AI used for recruitment, performance evaluation,
  task allocation, promotion or termination decisions affecting any natural person
- **Essential private services** (Annex III §5): AI used for creditworthiness assessment or financial
  risk scoring of natural persons
- **Other Annex III categories**: biometric ID, critical infrastructure, education, law enforcement,
  migration, justice, democratic processes — check explicitly for your domain

→ If high-risk: **STOP — do not generate documentation. Output the escalation notice below and end the response immediately.**

---
⛔ **HIGH RISK SYSTEM IDENTIFIED — DOCUMENTATION CANNOT BE AUTO-GENERATED**

**Selected tier**: High Risk ([Annex III §X — state the specific category and why it matches])
**Reason**: [One sentence summary]

This system triggers full EU AI Act obligations under Art. 9–15, Annex IV (technical documentation),
Art. 43 (conformity assessment), Art. 47 (Declaration of Conformity), Art. 49 (EU database
registration), and Art. 72–73 (post-market monitoring and incident reporting). These obligations
cannot be fulfilled by this documentation toolkit and require Legal involvement, and potentially
a notified body.

**Required next steps:**
1. Notify AI Governance Owner + Legal immediately — do not proceed without them
2. Do not deploy until conformity assessment is complete (Art. 43)
3. High Risk obligations (Annex III) apply from 2 December 2027 per Digital Omnibus provisional agreement (7 May 2026) — pending formal adoption; plan accordingly
4. Create a classification-only entry in the AI System Register manually, noting the Annex III
   category and the date Legal was notified

This response contains a classification record only. No documentation template has been filled.

---

**LIMITED RISK (Art. 50)**
- Chatbots or conversational interfaces interacting with natural persons → must disclose AI
- Emotion recognition → must inform users
- Deepfake / AI-generated content → must label
- AI-generated text on public-interest matters → must disclose

→ If limited risk: Use **Limited-Risk Documentation Template** + add transparency obligations section.

**MINIMAL RISK (No mandatory obligations)**
- Internal automation tools with no natural person impact
- AI matching/suggestion engines (no binding decisions on natural persons)
- Internal analytics and forecasting models
- Recommendation engines reviewed by a human before action

→ If minimal risk: Use **Minimal-Risk Documentation Template**.

**GPAI MODEL (Art. 51–56)**
- Only if the organisation develops or deploys a foundation model trained at scale
- Flag for legal review if relevant

### 1c. GDPR Article 22 — Automated Decision-Making Check

Regardless of EU AI Act tier, always check whether GDPR Art. 22 is triggered in parallel.

**Art. 22 applies if ALL three of the following are true:**
- The AI system makes a **decision** (not just a recommendation)
- The decision is based **solely on automated processing** — no human in the loop
- The decision produces a **legal or similarly significant effect** on a natural person (e.g.
  restricting access to a service, employment impact, financial consequences for an individual)

→ If Art. 22 applies: the natural person has the right to human review, an explanation, and to
contest the decision. This must be implemented and documented regardless of EU AI Act tier.
Flag it explicitly in the Data Governance section of the documentation with the specific
Art. 22 safeguard in place.

---

## Reclassification Trigger Events

A completed document must be re-evaluated **immediately** — without waiting for the scheduled
Next Review Date — if any of the following occur. The model owner is responsible for flagging
trigger events to the AI Governance owner. The review must be completed before the change
is deployed to production.

| Trigger | Why it matters |
|---|---|
| Model inputs change — especially if personal data is introduced | New data types can shift natural person impact and GDPR exposure |
| Output affects a different audience (e.g. internal → external, company → natural person) | The most common route from Minimal to High Risk |
| Output changes from recommendation to decision (e.g. restricting access, automating an action) | Directly affects Art. 5 prohibited / Annex III High Risk classification |
| New geographies added to deployment | Different national enforcement contexts may apply |
| New task created for the model in the project management tool | Any task touching model scope, data, or output requires a change log entry and classification re-evaluation before deployment |
| A related system is added that affects the pipeline | Combined pipeline classification may differ from individual component classification |
| The system becomes customer-facing or partner-facing after being internal only | Exposure to natural persons changes the Art. 50 and Annex III analysis |

---

## Step 2: Select and Fill the Correct Template

Use the appropriate template below based on the classification from Step 1.
Replace all [PLACEHOLDER] values with actual content from the transcript or company_config.md.

---

### TEMPLATE: Minimal-Risk AI System

```markdown
# AI System Documentation: [System Name]

> **Document type**: EU AI Act — Minimal Risk AI System Record
> **Company**: [COMPANY_NAME]
> **Product / feature**: [product or feature name]
> **Version**: [doc version]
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

[If the organisation distributes via channel partners, describe pass-through obligations here.
If direct to end customers, adjust accordingly. Delete this section if internal use only.]

- Partners must inform end customers of AI-assisted features during product onboarding
- Partners must not configure the AI system outside its documented intended use
- Organisation's terms and Data Processing Agreement must be passed through to end customers

---

## 7. Change Log

> Every new task created for this model in [DEVOPS_TOOL] must produce a corresponding entry
> in this log before the change is deployed. Each entry must answer: does this change affect
> the model's risk classification, data inputs, output scope, or affected persons?
> If yes, trigger a reclassification review.

| Date | Task / Ref | Change description | Classification impact? | Author |
|---|---|---|---|---|
| | — | Initial creation | N/A | |
```

---

### TEMPLATE: Limited-Risk AI System

```markdown
# AI System Documentation: [System Name]

> **Document type**: EU AI Act — Limited Risk AI System Record
> **Company**: [COMPANY_NAME]
> **Product / feature**: [product or feature name]
> **Version**: [doc version]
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
- **Risk tier**: Limited Risk
- **Rationale**: [Explain why Limited Risk applies — e.g. "System interacts directly with natural persons via automated response; users may not know they are interacting with AI (Art. 50(1) triggered). Art. 5, Annex III §4, §5 checks all negative."]
- **Annex III categories checked and excluded**: [List which categories were considered and why they do not apply]

### 3.2 Known Limitations and Risks
| Risk | Likelihood | Mitigating Measure |
|---|---|---|
| Incorrect or misleading output to user | | |
| Data quality dependency | | |
| Model drift over time | | |

---

## 3b. Transparency Obligations (Art. 50)

> **This section is mandatory for Limited Risk systems.**

| Obligation | Applicable? | Implementation |
|---|---|---|
| Inform users interacting with chatbot/AI that it is AI (Art. 50(1)) | ☐ Yes ☐ No | [e.g. "Banner displayed at start of interaction: 'This response was generated by AI'"] |
| Inform persons subject to emotion recognition (Art. 50(2)) | ☐ Yes ☐ No | |
| Label AI-generated images/audio/video as AI-generated (Art. 50(3)) | ☐ Yes ☐ No | |
| Disclose AI-generated text on public-interest matters (Art. 50(4)) | ☐ Yes ☐ No | |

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

[If distributing via channel partners, partners must implement the Art. 50 transparency
disclosure in their customer-facing interface — this is a legal obligation, not optional.
Adjust or delete this section if distributing directly or internal use only.]

---

## 7. Change Log

> Every new task created for this model in [DEVOPS_TOOL] must produce a corresponding entry
> in this log before the change is deployed. Each entry must answer: does this change affect
> the model's risk classification, data inputs, output scope, or affected persons?
> If yes, trigger a reclassification review.

| Date | Task / Ref | Change description | Classification impact? | Author |
|---|---|---|---|---|
| | — | Initial creation | N/A | |
```

---

### TEMPLATE: High-Risk AI System

```markdown
# AI System Documentation: [System Name]

> **Document type**: EU AI Act — High-Risk AI System Technical File
> **Company**: [COMPANY_NAME]
> **Product / feature**: [product or feature name]
> **Version**: [doc version]
> **Last updated**: [date]
> **Owner**: [team/person responsible]
> **Approver**: [name — Legal sign-off mandatory for High Risk]
> **Status**: Draft *(High Risk documents require Legal approval before moving to Approved)*
> **Next review date**: [date + 12 months — or earlier if a reclassification trigger event occurs]
> **⚠️ HIGH RISK — Full AI Act obligations apply (Art. 9–15, 26, 43, 47, 48, 49)**

> ⚠️ **This template is for use by Legal and AI Governance only.**
> High Risk systems must not be deployed until a conformity assessment (Art. 43) is complete
> and a Declaration of Conformity (Art. 47) has been issued.
> High Risk obligations apply from **2 December 2027** for Annex III systems (per Digital Omnibus provisional agreement, 7 May 2026 — pending formal adoption).

---

## 1. System Identification

| Field | Value |
|---|---|
| AI System Name | |
| Internal ID / Reference | |
| Product / Feature | |
| Annex III Category | [specify exact category, e.g. "§4 — Employment, workers management"] |
| Version / Release | |
| Deployment environment | ☐ Cloud ☐ On-premise ☐ Hybrid |
| Organisation role | ☐ Provider ☐ Deployer ☐ Both |
| Third-party AI provider (if any) | |
| Notified Body (if required) | ☐ N/A ☐ Required: [name] |

---

## 2. Purpose and Functionality

### 2.1 Business Purpose
[Full description of intended purpose.]

### 2.2 Functional Description
[Technical description: architecture, model type, training approach, inference mechanism.]

### 2.3 Intended Use
[Specify: who uses it, in what context, under what conditions.]

### 2.4 Reasonably Foreseeable Misuse
[Document known ways the system could be misused.]

### 2.5 Inputs and Outputs
| | Type | Source | Personal Data | Sensitive Data |
|---|---|---|---|---|
| **Inputs** | | | ☐ Yes ☐ No | ☐ Yes ☐ No |
| **Outputs** | | | ☐ Yes ☐ No | ☐ Yes ☐ No |

---

## 3. Risk Management System (Art. 9)

> Must be a continuous, iterative process throughout the system lifecycle.

### 3.1 Risk identification
[List all known and foreseeable risks.]

### 3.2 Risk evaluation
| Risk | Severity | Likelihood | Risk Level |
|---|---|---|---|
| | High/Med/Low | High/Med/Low | |

### 3.3 Risk mitigation measures
[For each risk above, describe the measure adopted to eliminate or reduce it.]

### 3.4 Residual risk acceptance
[Document residual risks accepted and the justification.]

### 3.5 Review schedule
[How often is the risk assessment reviewed? Who is responsible?]

---

## 4. Data and Data Governance (Art. 10)

### 4.1 Training data
| Dataset | Source | Size | Bias assessment performed? | Quality criteria met? |
|---|---|---|---|---|
| | | | ☐ Yes ☐ No | ☐ Yes ☐ No |

### 4.2 Validation and testing data
[Describe validation datasets and testing approach.]

### 4.3 Bias and fairness
[Describe bias detection measures and outcomes.]

### 4.4 Personal data in training
- Used: ☐ Yes ☐ No
- If yes, legal basis under GDPR: ____________
- Bias-detection exemption applied (Art. 10(5)): ☐ Yes ☐ No

---

## 5. Technical Documentation (Art. 11, Annex IV)

### 5.1 General description
[System overview, capabilities, limitations.]

### 5.2 Design and development process
[Development methodology, tools, frameworks used.]

### 5.3 Validation and testing performed
[Describe test procedures, datasets, metrics, and results.]

### 5.4 Standards applied
[List any harmonised standards or common specifications applied.]

### 5.5 Performance metrics
| Metric | Value | Measured on |
|---|---|---|
| Accuracy | | |
| Recall / Precision | | |
| False positive rate | | |
| False negative rate | | |

---

## 6. Record-Keeping and Logging (Art. 12)

- Automatic logging enabled: ☐ Yes ☐ No ☐ Partial
- Log retention period: ____________
- Logged events: ☐ Each use period ☐ Input data ☐ Validation results ☐ Outputs ☐ Human oversight actions

---

## 7. Transparency to Deployers (Art. 13)

Instructions for use provided to deployers covering:
- ☐ Provider identity and contact details
- ☐ Capabilities and limitations
- ☐ Performance in specific population groups or settings
- ☐ Known circumstances posing risks
- ☐ Human oversight measures
- ☐ Expected operational lifetime
- ☐ Maintenance requirements

---

## 8. Human Oversight (Art. 14)

### 8.1 Oversight design
[Describe how the system is designed to allow human oversight.]

### 8.2 Oversight personnel
[Who is assigned oversight responsibility? What training is required?]

### 8.3 Override capability
- Humans can disregard/override output: ☐ Yes ☐ No
- Stop/interrupt function available: ☐ Yes ☐ No

---

## 9. Accuracy, Robustness and Cybersecurity (Art. 15)

- Accuracy levels documented: ☐ Yes ☐ No
- Robustness to input errors tested: ☐ Yes ☐ No
- Adversarial attack resilience assessed: ☐ Yes ☐ No
- Cybersecurity measures in place: [describe]

---

## 10. Conformity Assessment (Art. 43)

- Assessment type: ☐ Provider self-assessment ☐ Third-party notified body
- Assessment date: ____________
- Standards applied: ____________
- Result: ☐ Conformant ☐ Non-conformant ☐ In progress

---

## 11. EU Declaration of Conformity (Art. 47)

- DoC issued: ☐ Yes ☐ No ☐ In progress
- DoC reference number: ____________
- Issued by: [COMPANY_LEGAL_NAME], [COMPANY_ADDRESS]

---

## 12. Registration (Art. 49)

- Registered in EU AI database: ☐ Yes ☐ No ☐ In progress
- Registration date: ____________
- Registration ID: ____________

---

## 13. Post-Market Monitoring (Art. 72)

- Monitoring plan in place: ☐ Yes ☐ No
- Data collection method: ____________
- Review frequency: ____________
- Serious incident reporting procedure: [describe]

---

## 14. Serious Incident Reporting (Art. 73)

| Incident type | Reporting deadline | Report to |
|---|---|---|
| General serious incident | 15 days | Market surveillance authority of Member State |
| Death | 10 days | Market surveillance authority of Member State |
| Serious security breach | 3 days | Market surveillance authority of Member State |

Internal escalation path: [describe]

---

## 15. Partner and Customer Obligations (Art. 26 pass-through)

[If distributing via partners, partners must:]
- Use the system in accordance with the provider's instructions for use
- Ensure human oversight is performed by trained personnel
- Monitor operation and report serious incidents to the provider and relevant authority
- Register their use in the EU database if their specific use case differs from the provider's registration

[Adjust or delete this section if distributing directly to end customers.]

---

## 16. AI Literacy (Art. 4)

- Internal staff trained: ☐ Yes ☐ No ☐ In progress
- Partner training available: ☐ Yes ☐ No ☐ In progress
- End-customer documentation provided: ☐ Yes ☐ No

---

## 17. Change Log

> Every new task created for this model in [DEVOPS_TOOL] must produce a corresponding entry
> in this log before the change is deployed. Each entry must answer: does this change affect
> the model's risk classification, conformity status, data inputs, output scope, or affected
> persons? If yes, trigger a reclassification review and reassess conformity assessment.

| Date | Task / Ref | Change | Author | Conformity re-assessment required? |
|---|---|---|---|---|
| | — | Initial creation | | N/A |
```

---

## Step 3: Wiki Formatting Notes

All templates above produce valid Markdown compatible with Confluence, Notion, SharePoint,
and most wiki tools. Follow these conventions:

- Use `##` headings for H2 and `###` for H3
- Tables render natively in most Markdown renderers
- Use `> **blockquote bold**` for regulatory callout boxes
- Use `☐` checkboxes for audit trail items
- Status badges (`**Draft / Under Review / Approved**`) should be converted to your wiki's
  native status macro manually after paste
- Place the document in your AI System Register (see company_config.md for location)

---

## Step 4: Quality Checklist

Before presenting documentation to the user, verify:

- [ ] Risk tier correctly determined and justified with reference to specific AI Act articles
- [ ] Organisation's role (Provider and/or Deployer) correctly identified
- [ ] Partner pass-through obligations included if distributing via channel partners
- [ ] All mandatory fields completed or explicitly in Open Items table
- [ ] No personal data, credentials, or confidential business data included verbatim from transcript
- [ ] Article references follow the citation style defined above
- [ ] Document includes version, owner, approver, status, next review date fields
- [ ] If high-risk: all 17 sections present

---

## Common AI Feature Types — Pre-classification Reference

| Feature type | Likely Risk Tier | Key Rationale |
|---|---|---|
| Internal analytics / forecasting model | **Minimal** | No natural person impact; human reviews output |
| Document OCR / data extraction | **Minimal** | Processes documents, not biometric/personal decisions |
| Recommendation engine (human approves) | **Minimal** | Suggestion only; no binding decision on natural persons |
| Fraud / anomaly detection (internal) | **Minimal** | Alerts reviewed by humans; no binding decision |
| Chatbot / conversational AI facing end users | **Limited** | Must disclose AI to user per Art. 50(1) |
| AI auto-response to customers | **Limited** | Natural person receives AI-generated content without necessarily knowing |
| AI scoring individual employees | **High Risk** | Annex III §4 — employment decisions affecting natural persons |
| AI scoring individual creditworthiness | **High Risk** | Annex III §5 — financial risk scoring of natural persons |
| AI restricting access to services for individuals | **Check** | May be High Risk or Limited Risk — depends on whether service is "essential" under Annex III §5 |
| Third-party AI integration (e.g. Azure OpenAI) | **Check** | Organisation is Deployer; third-party is Provider — check use case against Annex III |

---

## Reproducible Interview Questions

When asked to produce the interview questions for a developer session, output the following exactly.

```markdown
# AI Developer Interview — Essential Questions
## EU AI Act Minimum Requirements
### Designed for recorded meetings with transcript enabled

> After the meeting, download the transcript and upload it to Claude with:
> *"Use this transcript to fill in the EU AI Act minimum documentation template."*

---

## PART 1 — What Is This System?
*Establishes identity and whether the AI Act applies at all.*

1. What is the name of this model, which product does it belong to, and did your organisation build it or are you integrating a third-party AI service?

2. What does the model actually do — what data goes in, what comes out, and what type of model is it?

3. Where does it run, and in which countries will it be used?

---

## PART 2 — Risk Classification
*These answers determine which EU AI Act obligations apply. Cannot be skipped.*

4. Does the model's output directly affect a natural person — for example an employee, a debtor, or an individual customer — in a way that could impact their rights, employment, or access to services?

5. Is this model involved in any employment decision — recruitment, performance evaluation, task allocation, or termination — for anyone?

6. Does the model score or assess the creditworthiness or financial risk of an individual person?

7. Does the model interact with end users through a conversational or chatbot interface where they might not know they are talking to AI?

8. Does the model make automated decisions about natural persons with no human review step — for example restricting access, sending communications, or taking actions on their behalf?

> ⚠️ **If the answer to any of questions 4–8 is "yes"**: flag this before continuing and consult Legal.
> This may be a High Risk or Prohibited system. Do not proceed to documentation without Legal input.

---

## PART 3 — Data and Personal Data
*Minimum required to assess GDPR intersection and Art. 10 (High Risk).*

9. Does the training or inference data contain personal data — anything that can identify a natural person, including names, email addresses, user IDs, initials-based work emails, or combinations of attributes that could identify a specific individual? If yes, what is the legal basis under GDPR?

10. Was any bias assessment done on the training data, particularly around protected characteristics like age, gender, or nationality?

---

## PART 4 — Human Oversight
*Art. 14 for High Risk; good practice for all tiers.*

11. Before any action is taken based on the model's output, is there a human review or approval step? Who performs it and can they override the model?

---

## PART 5 — Performance and Limitations
*Art. 15 for High Risk; required for any honest risk assessment.*

12. What are the key performance metrics, and what level of accuracy or error rate is considered acceptable for this use case?

13. What are the most important known limitations or failure modes — situations where the model is likely to be wrong or should not be trusted?

---

## PART 6 — Ownership and Traceability
*Required for any post-market monitoring and incident response under Art. 72–73.*

14. Who is the engineer or team responsible for this model, and who is the business owner accountable for what it does in the product?

15. If the model produces a harmful or incorrect output in production, what is the escalation path and who is notified?

---

*Reference: Regulation (EU) 2024/1689*
```

---

## Reproducible Process Guide

When asked to produce the process guide, output the following exactly.

```markdown
# EU AI Act Documentation Process Guide

> **Document type**: Internal Process Guide
> **Scope**: EU AI Act compliance documentation for AI systems built or deployed by your organisation
> **Last updated**: [date]
> **Status**: Draft

---

## What This Process Is

Every AI system your organisation builds or deploys needs to be documented for internal governance and EU AI Act compliance. This guide explains how to do that, from the initial developer interview through to a completed, wiki-ready document.

The process is built around four components that work together:

| Component | What it is | Where it lives |
|---|---|---|
| **company_config.md** | Your organisation's details - fill this in once | Root of this toolkit folder |
| **Interview questions** | A set of 15 questions to ask the model owner in a recorded meeting | Ask Claude: "Give me the interview questions" |
| **Meeting transcript** | The recorded output of that meeting | Downloaded from your meeting tool |
| **Claude + SKILL.md** | Synthesises the transcript into a completed document | claude.ai with SKILL.md installed |
| **Templates** | The structured EU AI Act documentation formats | Ask Claude: "Give me the [Minimal/Limited/High Risk] template" |

---

## Setup - Do This Once

1. **Fill in company_config.md** - add your company name, legal name, address, key contacts, and tools. Claude reads this to populate company-specific fields across all documents.

2. **Install SKILL.md in Claude** - follow these steps:
   - Go to claude.ai and sign in
   - Click your profile icon in the bottom left corner
   - Go to Settings
   - Select Skills from the left menu
   - Click Add Skill and upload the SKILL.md file from this toolkit
   - The skill will appear as ai-documentation once installed

3. **Trigger the skill** - in any Claude conversation, type /ai-documentation to activate it. Claude will confirm it is ready. You can then upload your transcript and company_config.md and start the documentation process.

4. **Create your AI System Register** - a dedicated page or folder in your wiki where all completed documents will live.

---

## The Three Templates

| Template | When it applies | Who completes it |
|---|---|---|
| **Minimal Risk** | Internal models, company-level data, no natural persons directly affected | Model owner + governance owner + Claude |
| **Limited Risk** | Any AI that talks to or responds to a natural person | Model owner + governance owner + Claude |
| **High Risk** | Any AI affecting natural persons' employment, credit, or access to services | STOP - escalate to Legal. Claude will not auto-fill this template. |

---

## Step-by-Step Process

### Step 1 - Schedule the interview

Book a recorded meeting with the model owner (engineer / data scientist). Make sure transcription is enabled before the call starts. The meeting typically takes 30-45 minutes.

Ask Claude for the interview questions beforehand:
> "Give me the EU AI Act interview questions"

Send these to the model owner in advance so they can prepare.

### Step 2 - Run the interview

Work through the six parts of the interview questions during the meeting:

- Part 1 - What the system is and who built it
- Part 2 - Risk classification (the most important part - do not skip)
- Part 3 - Data and personal data
- Part 4 - Human oversight
- Part 5 - Performance and known limitations
- Part 6 - Ownership and escalation

If the model owner cannot answer a question, note it as an open item.

> Red flag: If the answer to any Part 2 question is "yes" - stop and consult Legal before continuing. This may be a High Risk system.

### Step 3 - Download the transcript

After the meeting, download the transcript from your meeting tool as a .docx or .txt file.

### Step 4 - Generate the documentation

Open a new Claude conversation and upload:
1. The meeting transcript file
2. Your company_config.md

Then send this prompt:
> "Use this transcript to fill in the EU AI Act minimum documentation template."

Claude will:
1. Extract the key information into a structured Extraction Block and show it to you
2. Ask you to confirm or correct it before continuing
3. Generate the completed documentation in the correct template format

Review the Extraction Block carefully before confirming. This is the checkpoint where errors are cheapest to fix.

### Step 5 - Review the output

Check the generated document for:
- [ ] Risk tier correctly identified and justified with article references
- [ ] No fields left blank without explanation
- [ ] Open Items table present if any questions were unanswered
- [ ] Personal data section completed with GDPR legal basis if applicable
- [ ] Change log present at the bottom
- [ ] Owner and Next Review Date set in the header
- [ ] Approver field present but not yet filled

### Step 6 - Resolve Open Items

If the document contains an Open Items table, resolve all items before moving from Draft to Under Review.

| Open item | Resolved by |
|---|---|
| GDPR legal basis for personal data | DPO / Legal |
| Acceptable error rate / performance threshold | Model owner + business stakeholder |
| Formal escalation path not yet defined | Model owner + department lead |
| Third-party DPA not yet confirmed | Legal / Procurement |

### Step 7 - Publish to your AI System Register

Copy the markdown output and paste it into your wiki. Set Status to Draft.

### Step 8 - Get sign-off

Share the document with the designated approver. The document cannot move to Under Review or Approved without a named human approver signing off. Claude cannot approve documents.

---

## Keeping Documents Up to Date

### Annual review

Every document has a Next Review Date set to 12 months from creation. Add this to your calendar. At review, check whether anything has changed and update the document if needed.

### Task-triggered updates

Whenever a new task is created for an existing model in your project management tool, a change log entry is required before the change is deployed. The entry must answer:

> Does this change affect the model's risk classification, data inputs, output scope, or affected persons?

If yes, trigger a reclassification review before deployment.

### Immediate reclassification triggers

Do not wait for the annual review if any of the following happen:

- Model inputs change, especially if personal data is introduced
- The output starts affecting a different audience (internal to external, company to natural person)
- The output changes from a recommendation to a decision
- New countries are added to the deployment geography
- A related system is added that connects to this model's pipeline
- The system becomes customer-facing or partner-facing after being internal only

---

## What Happens If the System Is High Risk

If the interview reveals a system may be High Risk, Claude will output an escalation notice and stop. It will not generate documentation.

At that point:
1. Forward the escalation notice to Legal and the AI Governance owner
2. Do not deploy the system until Legal has confirmed the path forward
3. Create a placeholder entry in the AI System Register noting the date Legal was notified

The High Risk template (17 sections) is available by asking Claude: "Give me the High Risk template"

---

## Quick Reference - Who Does What

| Step | Responsible |
|---|---|
| Schedule and run the interview | AI Governance owner |
| Answer the interview questions | Model owner (engineer / data scientist) |
| Generate the documentation | AI Governance owner + Claude |
| Resolve GDPR / legal basis open items | DPO / Legal |
| Resolve performance threshold open items | Model owner + business stakeholder |
| Approve the document | Department lead / AI Governance owner |
| Publish to AI System Register | AI Governance owner |
| Flag task-triggered updates | Model owner |
| Escalate High Risk systems | AI Governance owner to Legal |

---

## Useful Prompts for Claude

| What you want | Prompt to use |
|---|---|
| Get the interview questions | "Give me the EU AI Act interview questions" |
| Generate documentation from a transcript | "Use this transcript to fill in the EU AI Act minimum documentation template" |
| Check if a system is High Risk | "What EU AI Act risk tier would this system be?" + describe the system |
| Update an existing document | Upload the existing .md and say "Update section [X] with: [details]" |
| Get a blank template | "Give me the Minimal Risk / Limited Risk / High Risk template" |
| Get this process guide | "Give me the process guide" |

---

*Regulation (EU) 2024/1689 - For internal governance use*
```

---

## Glossary of Key AI Act Terms

| Term | Definition (Art. 3) |
|---|---|
| AI System | Machine-based system with varying autonomy that infers from inputs to generate outputs influencing environments |
| Provider | Entity that develops and places an AI system on the market under its own name |
| Deployer | Entity that uses an AI system under its authority (not for personal non-professional use) |
| High-risk AI | AI system listed in Annex III or used as safety component of Annex II products |
| Serious incident | Event leading to death, serious health damage, rights violation, or serious property damage |
| GPAI model | Model trained with large data using self-supervision at scale, capable of wide range of tasks |
| Natural person | A living individual human being (as distinct from a legal entity / company) |
| Pseudonymisation | Processing personal data so it can no longer be attributed to a specific person without additional information — still personal data under GDPR |
