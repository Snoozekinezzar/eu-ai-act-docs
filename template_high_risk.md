# AI System Documentation: [System Name]

> **Document type**: EU AI Act — High-Risk AI System Technical File
> **Company**: [COMPANY_NAME]
> **Product / feature**: [product or feature name]
> **Version**: 0.1
> **Last updated**: [date]
> **Owner**: [team/person responsible]
> **Approver**: [name — Legal sign-off mandatory]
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
| Annex III Category | [e.g. "§4 — Employment, workers management"] |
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

> Every new task created for this model must produce a corresponding entry in this log before
> the change is deployed. Each entry must answer: does this change affect the model's risk
> classification, conformity status, data inputs, output scope, or affected persons?
> If yes, trigger a reclassification review and reassess conformity assessment.

| Date | Task / Ref | Change | Author | Conformity re-assessment required? |
|---|---|---|---|---|
| | — | Initial creation | | N/A |

---

## Open Items

*Remove this section when all items are resolved.*

| # | Section | Open question | Required by | Assigned to |
|---|---|---|---|---|
| | | | | |

---

*Regulation (EU) 2024/1689 · High Risk — full obligations apply · Annex III systems: 2 December 2027 (Digital Omnibus provisional agreement, 7 May 2026 — pending formal adoption)*
