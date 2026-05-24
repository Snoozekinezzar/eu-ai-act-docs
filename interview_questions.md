# AI Developer Interview — Essential Questions
## EU AI Act Minimum Requirements
### Designed for recorded meetings with transcript enabled

> After the meeting, download the transcript and upload it to Claude alongside your
> `company_config.md` with the prompt:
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
