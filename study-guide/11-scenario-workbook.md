# Scenario workbook — worked cases (AIF-C01)

Each scenario below is **longer than a typical exam item** but trains the **same decision muscles**. After reading the “solution,” close the page and **re-derive** the answer in 3–5 sentences.

---

## Part A — Architecture & FM design

### Scenario A1 — Policy chatbot with hourly updates

**Situation:** A healthcare payer deploys an internal chatbot answering **policy and benefits** questions. Policies PDFs change **multiple times per day**. Answers must **cite** the section. Users are employees, not patients, but PHI must not be pasted into prompts.

**Constraints:** Sub-3s median response; English only; VPC-only egress preferred.

**Ask:** Choose adaptation + AWS components at a high level.

**Recommended reasoning**

- **Adaptation:** **RAG** (Knowledge Base) because knowledge changes frequently and citations matter. Fine-tuning weights for hourly PDF edits is usually the wrong economics/freshness story.  
- **FM access:** **Amazon Bedrock** model + **Knowledge Base** on S3-stored docs with ingestion pipeline updates.  
- **Safety/governance:** **Guardrails** (content + PII protections where appropriate), **KMS** encryption, **IAM** least privilege, **CloudTrail** logging.  
- **Network:** **PrivateLink** if required to keep traffic private.  
- **Human process:** define what counts as an authoritative doc; prevent user pastes of PHI (client-side + policy).

**Trap answers:** “Pre-train on PDFs” / “Only raise temperature for accuracy.”

---

### Scenario A2 — Multilingual contact center summarization

**Situation:** Calls are in **8 languages**. You need transcripts, then **English summaries** for supervisors nightly.

**Ask:** Propose a managed service path.

**Recommended reasoning**

- **Transcribe** for audio→text (language identification/auto).  
- **Translate** to English if summarization pipeline is English-centric (exam scenarios vary—either multilingual model or translate-first is acceptable if consistent).  
- Summaries via **Bedrock** (GenAI) with **Guardrails**; store artifacts in **S3**; metrics in **CloudWatch**.  
- **Batch** processing fits nightly volume.

**Trap answers:** Using **Polly** (wrong direction) or **Textract** for audio.

---

### Scenario A3 — “Just make the model memorize our 400-page handbook”

**Situation:** Exec wants to paste the entire handbook into every prompt “so it’s always accurate.” Traffic is 500k queries/day.

**Ask:** Explain why this is risky and propose better patterns.

**Recommended reasoning**

- **Cost/latency:** huge prompts explode **tokens** and latency.  
- **Maintenance:** handbook updates require prompt changes everywhere.  
- **Grounding quality:** model may still hallucinate even with long prompts.  
- **Better:** **RAG** with chunking + evaluation + caching for stable system instructions.  
- **Security:** repeated sensitive text in logs increases exposure—control retention/redaction.

---

### Scenario A4 — Agents that file IT tickets

**Situation:** Bedrock Agent can **create tickets** via API and read a **KB**. Some tickets contain **privileged escalation** paths.

**Ask:** What security measures matter most?

**Recommended reasoning**

- **Least privilege IAM** for ticket API role (no broad admin).  
- **Allowlisted tools** and strict schemas for ticket fields.  
- **Human approval** for high-risk categories (tie to **A2I** conceptually if predictions/actions need review).  
- **Logging** with **CloudTrail** for AWS-side activity + app audit logs.  
- **Prompt injection** defenses because ticket content may be adversarial.

**Trap answer:** “Agents are safe because LLMs are smart.”

---

## Part B — Responsible AI & evaluation

### Scenario B1 — Fairness regression after retraining

**Situation:** After monthly retrain, **overall accuracy improved**, but **Spanish-language** intent classification worsened.

**Ask:** What do you do first in an exam-style “best practice” response?

**Recommended reasoning**

- Treat as **subgroup performance** issue.  
- Use **evaluation** separating cohorts; inspect **data drift** and labeling for Spanish.  
- Tools direction: **SageMaker Model Monitor** (drift) + **Clarify** (bias/explainability themes) where applicable.  
- Roll back deployment if risk unacceptable; fix data before shipping.

---

### Scenario B2 — Model Card skeptic

**Situation:** A PM says Model Cards are paperwork with no value.

**Ask:** Give business reasons for Model Cards.

**Recommended reasoning**

- They document **intended use** and **limitations**, reducing misuse.  
- Accelerate **audit** conversations and cross-team handoffs.  
- Align **evaluation evidence** with deployment decisions.  
- Pair with monitoring for **continuous** governance—not a one-time stamp.

---

## Part C — Security, compliance, governance

### Scenario C1 — Auditor questions

**Situation:** An auditor asks for: (1) configuration history of S3 buckets, (2) record of Bedrock API invocations, (3) AWS SOC reports.

**Ask:** Which AWS services/features map to each request?

**Recommended reasoning**

1. **AWS Config** (resource configuration timeline/rules)  
2. **AWS CloudTrail** (API activity; ensure appropriate trail configuration for data events if needed—exam stays conceptual)  
3. **AWS Artifact** (AWS compliance artifacts)

**Trap:** Answering **Artifact** for (1) or (2).

---

### Scenario C2 — Sensitive training data discovery

**Situation:** Data scientists uploaded unknown CSV dumps to an **S3** bucket for experimentation.

**Ask:** How do you discover PII at scale?

**Recommended reasoning**

- **Amazon Macie** for sensitive data discovery in S3.  
- Follow with **classification**, **encryption** with **KMS**, **IAM** tightening, retention policies.  
- Add **preventive** controls: pre-approved datasets, sandbox accounts.

---

### Scenario C3 — Secrets in prompts

**Situation:** Developers paste **database passwords** into debugging prompts in a GenAI IDE assistant.

**Ask:** Name mitigations.

**Recommended reasoning**

- **Secrets Manager** / **Parameter Store** for secrets; never embed in prompts.  
- **Training** and linting; **DLP** style controls where available.  
- **Logging redaction** and strict **retention**; incident review.  
- Treat prompts as **sensitive** data.

---

## Part D — Exam-speed drills (5-minute cap each)

**Drill D1:** In 10 lines, sketch RAG data flow from PDF upload to answer.  
**Drill D2:** List **four** differences between CloudTrail and Config without looking.  
**Drill D3:** Give **three** reasons fine-tuning might be chosen over RAG alone.  
**Drill D4:** Give **three** reasons RAG might be chosen over fine-tuning alone.

**Example answers (brief)**

- **D3:** stable house style; repeated structured format; domain phrasing where retrieval is noisy; reduce long context repetition (sometimes).  
- **D4:** fresher docs; citations; cheaper than retraining cycles for knowledge updates; less need for huge labeled pairs.

---

## How to turn this workbook into pass confidence

1. For each scenario, write your answer **before** reading the solution.  
2. If wrong, add a **single sentence** rule to your personal cheat sheet.  
3. Revisit **wrong scenarios** after 48 hours (spaced repetition).

Return to `10-practice-questions-with-answers.md` after finishing Part A–C.
