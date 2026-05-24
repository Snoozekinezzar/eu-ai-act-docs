# EU AI Act Documentation Process Guide

> **Document type**: Internal Process Guide
> **Scope**: EU AI Act compliance documentation for AI systems built or deployed by your organisation
> **Last updated**: [date]
> **Status**: Draft

---

## What This Process Is

Every AI system your organisation builds or deploys needs to be documented for internal governance and EU AI Act compliance. This guide explains how to do that — from the initial developer interview through to a completed, wiki-ready document.

The process is built around four components that work together:

| Component | What it is | Where it lives |
|---|---|---|
| **company_config.md** | Your organisation's details — fill this in once | Root of this toolkit folder |
| **Interview questions** | A set of 15 questions to ask the model owner in a recorded meeting | `interview_questions.md` in this toolkit |
| **Meeting transcript** | The recorded output of that meeting | Downloaded from your meeting tool |
| **Claude + SKILL.md** | Synthesises the transcript into a completed document | claude.ai with `SKILL.md` installed |
| **Templates** | The structured EU AI Act documentation formats | `template_minimal_risk.md`, `template_limited_risk.md`, `template_high_risk.md` |

---

## Setup — Do This Once

1. **Fill in `company_config.md`** — add your company name, legal name, address, key contacts, and tools. Claude reads this to populate company-specific fields across all documents.

2. **Install `SKILL.md` in Claude** — follow these steps:
   - Go to [claude.ai](https://claude.ai) and sign in
   - Click your profile icon in the bottom left corner
   - Go to **Settings**
   - Select **Skills** from the left menu
   - Click **Add Skill** and upload the `SKILL.md` file from this toolkit
   - The skill will appear as **ai-documentation** once installed

3. **Trigger the skill** — in any Claude conversation, type `/ai-documentation` to activate it. Claude will confirm it is ready. You can then upload your transcript and `company_config.md` and start the documentation process.

4. **Create your AI System Register** — a dedicated page or folder in your wiki (Confluence, Notion, SharePoint, or similar) where all completed documents will live.

---

## The Three Templates

There are three templates, one for each risk tier. Claude selects the correct one automatically based on the interview answers.

| Template | When it applies | Who completes it |
|---|---|---|
| **Minimal Risk** | Internal models, company-level data, no natural persons directly affected | Model owner + governance owner + Claude |
| **Limited Risk** | Any AI that talks to or responds to a natural person (e.g. chatbot, auto-response) | Model owner + governance owner + Claude |
| **High Risk** | Any AI affecting natural persons' employment, credit, or access to services | **STOP — escalate to Legal. Claude will not auto-fill this template.** |

> The High Risk template exists for Legal and AI Governance to use manually. It covers 17 sections including conformity assessment, EU Declaration of Conformity, and EU database registration. It is not part of the standard developer interview workflow.

---

## Step-by-Step Process

### Step 1 — Schedule the interview

Book a recorded meeting with the model owner (engineer / data scientist). Make sure **transcription is enabled** before the call starts. The meeting typically takes 30–45 minutes.

Send the interview questions (`interview_questions.md`) to the model owner in advance so they can prepare.

---

### Step 2 — Run the interview

Work through the six parts of the interview questions during the meeting. The questions cover:

- **Part 1** — What the system is and who built it
- **Part 2** — Risk classification (the most important part — do not skip)
- **Part 3** — Data and personal data
- **Part 4** — Human oversight
- **Part 5** — Performance and known limitations
- **Part 6** — Ownership and escalation

If the model owner cannot answer a question, note it as an open item — do not skip it or leave it blank.

> ⚠️ **Red flag during the interview**: If the answer to any Part 2 question is "yes" — particularly questions about affecting individual employees, scoring natural persons, or restricting access to services — stop and consult Legal before continuing. This may be a High Risk system.

---

### Step 3 — Download the transcript

After the meeting, download the transcript from your meeting tool. Most platforms (Teams, Zoom, Google Meet) allow export as a `.docx` or `.txt` file from the meeting recording or calendar entry.

---

### Step 4 — Generate the documentation

Open a new Claude conversation and upload:

1. The meeting transcript file
2. Your `company_config.md`

Then send this prompt:

> *"Use this transcript to fill in the EU AI Act minimum documentation template."*

Claude will:
1. Extract the key information into a structured **Extraction Block** and show it to you
2. Ask you to confirm or correct it before continuing
3. Generate the completed documentation in the correct template format

**Review the Extraction Block carefully before confirming.** This is the checkpoint where errors are cheapest to fix.

---

### Step 5 — Review the output

Check the generated document for:

- [ ] Risk tier correctly identified and justified with article references (e.g. `Art. 5, Annex III §4, §5 checks all negative`)
- [ ] No fields left blank without explanation
- [ ] Open Items table present if any questions were unanswered
- [ ] Personal data section completed — if the model touches personal data, GDPR legal basis must be filled in (requires DPO / Legal input)
- [ ] Change log present at the bottom
- [ ] Owner and Next Review Date set in the header
- [ ] Approver field present but **not yet filled** — this stays blank until human sign-off

If anything looks wrong, tell Claude directly in the same conversation and it will correct the document.

---

### Step 6 — Resolve Open Items

If the document contains an Open Items table, those items must be resolved before the document can move from **Draft** to **Under Review**.

Common open items and who resolves them:

| Open item | Resolved by |
|---|---|
| GDPR legal basis for personal data | DPO / Legal |
| Acceptable error rate / performance threshold | Model owner + business stakeholder |
| Formal escalation path not yet defined | Model owner + department lead |
| Third-party DPA not yet confirmed | Legal / Procurement |

---

### Step 7 — Publish to your AI System Register

Copy the markdown output and paste it into your wiki. Place it in your AI System Register location (defined in `company_config.md`).

Set the Status field to **Draft**.

---

### Step 8 — Get sign-off

Share the document with the designated approver. The document cannot move to **Under Review** or **Approved** without a named human approver signing off — Claude cannot approve documents.

For Minimal and Limited Risk systems, the approver is typically the department lead or AI Governance owner. For any system touching personal data, the DPO should also review before approval.

---

## Keeping Documents Up to Date

### Annual review

Every document has a **Next Review Date** set to 12 months from creation. Add this date to your calendar. At review, check whether anything has changed and update the document if needed. If nothing has changed, update the date and note it in the change log.

### Task-triggered updates

Whenever a **new task is created for an existing model** in your project management tool, a change log entry is required before the change is deployed to production. The entry must answer:

> *Does this change affect the model's risk classification, data inputs, output scope, or affected persons?*

If yes — trigger a reclassification review before deployment. Bring the relevant section of the existing document back into Claude and ask:

> *"Given this change [describe it], does the risk classification need updating?"*

### Immediate reclassification triggers

Do not wait for the annual review if any of the following happen:

- Model inputs change — especially if personal data is introduced
- The output starts affecting a different audience (internal → external, company → natural person)
- The output changes from a recommendation to a decision (e.g. restricting access, automating an action)
- New countries are added to the deployment geography
- A related system is added that connects to this model's pipeline
- The system becomes customer-facing or partner-facing after being internal only

---

## What Happens If the System Is High Risk

If the interview reveals that a system may be High Risk, Claude will output an escalation notice and stop — it will not generate documentation.

The escalation notice will state:
- Which Annex III category was triggered
- Why it matched
- That Legal must be notified before any further steps

At that point:
1. Forward the escalation notice to Legal and the AI Governance owner
2. Do not deploy the system until Legal has confirmed the path forward
3. Create a placeholder entry in the AI System Register noting the date Legal was notified and the suspected classification

The High Risk template (17 sections) is available in `template_high_risk.md` for Legal to use when they are ready to lead the documentation process.

---

## Quick Reference — Who Does What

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
| Escalate High Risk systems | AI Governance owner → Legal |

---

## Useful Prompts for Claude

| What you want | Prompt to use |
|---|---|
| Get the interview questions | *"Give me the EU AI Act interview questions"* |
| Generate documentation from a transcript | *"Use this transcript to fill in the EU AI Act minimum documentation template"* |
| Check if a described system is High Risk | *"What EU AI Act risk tier would this system be?"* + describe the system |
| Update an existing document | Upload the existing `.md` and say *"Update section [X] with this information: [details]"* |
| Reproduce a blank template | *"Give me the Minimal Risk / Limited Risk / High Risk documentation template"* |

---

## File Reference

| File | What it is |
|---|---|
| `company_config.md` | Your organisation's details — fill in once before using any other file |
| `SKILL.md` | Claude skill file — install in your Claude skills folder |
| `interview_questions.md` | 15-question developer interview sheet |
| `template_minimal_risk.md` | Blank Minimal Risk documentation template |
| `template_limited_risk.md` | Blank Limited Risk template — includes mandatory Art. 50 transparency section |
| `template_high_risk.md` | Blank High Risk template (17 sections) — for Legal / governance use only |
| `process_guide.md` | This file |

---

*Regulation (EU) 2024/1689 · For internal governance use*
