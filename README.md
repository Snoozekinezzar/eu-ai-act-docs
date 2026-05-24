# EU AI Act Documentation Toolkit

A Claude-powered toolkit for documenting AI systems under **Regulation (EU) 2024/1689** (the EU AI Act).

Designed for any organisation building or deploying AI in the EU. Fill in one config file, run a structured developer interview, upload the transcript to Claude, and get a complete, wiki-ready compliance document in minutes.

---

## What It Does

- Classifies any AI system against the EU AI Act risk tiers (Minimal, Limited, High Risk, Prohibited)
- Generates structured documentation for Minimal and Limited Risk systems automatically from a meeting transcript
- Includes a hard stop and escalation notice for High Risk systems - documentation for those requires Legal involvement
- Checks GDPR Article 22 (automated decision-making) as a parallel obligation regardless of EU AI Act tier
- Produces output compatible with Confluence, Notion, SharePoint, and any Markdown-based wiki

---

## Quick Start

### 1. Fill in `company_config.md`
Add your company name, legal name, address, key contacts, and tools. Do this once - Claude reads it to populate all documents automatically.

### 2. Install `SKILL.md` in Claude
- Go to [claude.ai](https://claude.ai) and sign in
- Click your profile icon in the bottom left corner
- Go to **Settings**
- Select **Skills** from the left menu
- Click **Add Skill** and upload `SKILL.md`
- The skill will appear as **ai-documentation** once installed

### 3. Trigger the skill
In any Claude conversation, type `/ai-documentation` to activate it. Then upload your transcript and `company_config.md` to get started.

### 4. Schedule a developer interview
Send `interview_questions.md` to the model owner before the meeting. Enable transcription in your meeting tool (Teams, Zoom, Google Meet).

### 5. Generate the documentation
Upload the transcript + `company_config.md` to Claude and send:
> *"Use this transcript to fill in the EU AI Act minimum documentation template."*

Claude will extract the key information, ask you to confirm it, and produce the completed document.

### 6. Publish and get sign-off
Paste the output into your AI System Register. Get a named human approver to sign off before changing the Status from Draft.

---

## Files in This Toolkit

| File | Purpose |
|---|---|
| `company_config.md` | ⭐ Fill this in first - your organisation's details |
| `SKILL.md` | Claude skill - install in your Claude skills folder |
| `interview_questions.md` | 15-question structured developer interview |
| `template_minimal_risk.md` | Blank Minimal Risk documentation template |
| `template_limited_risk.md` | Blank Limited Risk template (includes Art. 50 transparency section) |
| `template_high_risk.md` | Blank High Risk template - 17 sections, for Legal use only |
| `process_guide.md` | Step-by-step process guide |

---

## Risk Tiers at a Glance

| Tier | When it applies | Mandatory obligations |
|---|---|---|
| **Minimal Risk** | Internal tools, no natural persons directly affected | None - documentation is good practice only |
| **Limited Risk** | AI interacting with or responding to natural persons | Art. 50 - must disclose to users that they are interacting with AI |
| **High Risk** | AI affecting employment, credit, or essential service access for natural persons | Full obligations: Art. 9–15, conformity assessment, EU database registration |
| **Prohibited** | Social scoring, subliminal manipulation, real-time biometric ID in public spaces | Cannot be deployed |

> High-risk obligations apply from **2 December 2027** for Annex III systems (per Digital Omnibus provisional agreement, 7 May 2026 - pending formal adoption in the Official Journal).

---

## Important Notes

**This toolkit covers Minimal and Limited Risk systems.**
High Risk documentation requires Legal involvement and potentially a notified body. Claude will output an escalation notice and stop if a High Risk system is detected - the `template_high_risk.md` is provided for Legal to use manually.

**This toolkit does not constitute legal advice.**
Always have your legal counsel validate the risk classification and documentation for systems that may affect natural persons.

**EU AI Act + GDPR interact.**
The toolkit checks for GDPR Article 22 (automated decision-making) as a parallel obligation. If your system makes automated decisions affecting natural persons with no human review, Art. 22 applies regardless of EU AI Act tier.

---

## Requirements

- Access to [Claude](https://claude.ai) (any plan)
- Ability to install Claude skills (Claude Pro or higher, or API access)
- A meeting tool with transcription (Microsoft Teams, Zoom, Google Meet, or similar)

---

## Regulation Reference

**Regulation (EU) 2024/1689** of the European Parliament and of the Council of 13 June 2024 on artificial intelligence (Artificial Intelligence Act), OJ L 2024/1689, 12 July 2024.

- In force: 1 August 2024
- High-risk obligations apply (Annex III): 2 December 2027 *(per Digital Omnibus provisional agreement, 7 May 2026 - pending formal adoption; original date was 2 August 2026)*
- GPAI obligations apply: 2 August 2025
- Full text: [EUR-Lex](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=OJ:L_202401689)
- EU AI Office: [digital-strategy.ec.europa.eu](https://digital-strategy.ec.europa.eu/en/policies/european-approach-artificial-intelligence)

---

## ⚠️ Disclaimer

This toolkit is provided for informational and organisational purposes only. It does not constitute legal advice and does not guarantee compliance with Regulation (EU) 2024/1689 (the EU AI Act), the General Data Protection Regulation (GDPR), or any other applicable law or regulation.

The author makes no representations or warranties - express or implied - that use of this toolkit will result in full legal compliance, satisfy any regulatory audit or enforcement action, or meet the requirements of any specific national supervisory authority.

**Using this toolkit does not make you compliant. It helps you organise your thinking and documentation. Compliance is your responsibility.**

You should always have your organisation's legal counsel, Data Protection Officer, or a qualified EU AI Act specialist review your documentation and risk classifications before relying on them - particularly for any system that may qualify as Limited Risk or higher, or that processes personal data.

The author accepts no liability for any damages, penalties, regulatory findings, or other consequences arising from the use of or reliance on this toolkit, whether direct, indirect, or consequential.

By using this toolkit you accept these terms.

---

## Licence

MIT - free to use, adapt, and share. Attribution appreciated but not required.

---

*Built for practical AI governance. Not a substitute for legal advice.*
