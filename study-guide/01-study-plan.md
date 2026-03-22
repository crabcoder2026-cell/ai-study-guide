# Study plan — complete track (AIF-C01)

## Outcome you are building

By exam day you should be able to:

1. **Classify** a business problem into ML task types and **justify** when ML or GenAI is inappropriate.  
2. **Select** adaptation patterns (prompt-only, RAG, fine-tune) from constraints (data privacy, freshness, cost, latency).  
3. **Map** requirements to **in-scope AWS services** without confusing adjacent tools.  
4. **Identify** responsible-AI and security/governance controls **by purpose**, not buzzwords alone.

---

## Domain weighting → effort allocation

| Domain | Scored % | Minimum deep passes | Suggested problem sets |
|--------|----------|---------------------|-------------------------|
| 1 | 20% | 2 | Domain 1 + mixed “modality/services” |
| 2 | 24% | 2 | GenAI limits + AWS GenAI mapping |
| **3** | **28%** | **3+** | RAG vs tune, prompts, agents, eval metrics |
| 4 | 14% | 2 | Tools: Guardrails, Clarify, Monitor, A2I, Model Cards |
| 5 | 14% | 2 | IAM/KMS/Trail/Config/Macie/Audit |

**Rule:** If you are short on time, cut **re-reading** Domains 1–2—not **Domain 3 drills**.

---

## 10-week “complete guide” pass (recommended if starting from zero)

### Weeks 1–2 — Domain 1 + AWS vocabulary

- Read `02-domain-1-ai-ml-fundamentals.md` fully; complete embedded **self-checks**.  
- Build a **two-column sheet**: *Business outcome* → *ML task type*.  
- Memorize **precision/recall tradeoff** in plain English (see Domain 1).  
- Lab optional: Skill Builder **SageMaker** overview (no implementation exam).

**Milestone:** 10 scenario outcomes → correct task type ≥ 8/10.

### Weeks 3–4 — Domain 2

- Read `03-domain-2-genai-fundamentals.md`; add **FM lifecycle** diagram (your own hand-drawn).  
- Drill: **3 advantages / 5 disadvantages** of GenAI from memory.  
- Compare **Bedrock vs JumpStart vs Q** using `07-aws-services-reference.md`.

**Milestone:** Explain **why pre-training is usually irrelevant** for a typical enterprise pilot.

### Weeks 5–7 — Domain 3 (double weight mentally)

- Week 5: RAG architecture, vector stores on AWS, inference parameters.  
- Week 6: Prompt engineering + risks (injection/jailbreak) + agent patterns.  
- Week 7: Fine-tuning vs other adaptation; evaluation metrics + business KPIs.  
- Complete **`11-scenario-workbook.md` Part A** (RAG/tuning).

**Milestone:** 15 “pick the approach” questions ≥ 12/15 correct (`10-practice-questions-with-answers.md` Domain 3 section).

### Week 8 — Domains 4–5 together

- Responsible AI is easier if you tie each **theme** to **one AWS tool**.  
- Security: draw **data path** from user → model → logs; mark encryption + IAM + audit.

**Milestone:** Flash drill: 20 tools → one-sentence purpose in <25 minutes.

### Week 9 — Integration + weak-area repair

- Full read of `09-glossary-and-mnemonics.md`.  
- Re-do **missed** items from `10-practice-questions-with-answers.md`.  
- Complete `11-scenario-workbook.md` Part B (security + responsible AI).

### Week 10 — Exam conditioning

- Two **timed** 50-question sessions (use any reputable practice exams **plus** this repo’s bank).  
- Review **ordering** and **matching** mechanics in `08-exam-strategy-and-drills.md`.  
- Stop learning new niche topics 48 hours before sitting.

---

## 4-week compression (intensive)

- **Week 1:** Domain 1–2 + `07` services skim.  
- **Week 2:** Domain 3 only (all sections) + workbook Part A.  
- **Week 3:** Domains 4–5 + workbook Part B.  
- **Week 4:** `09` glossary + full practice + two timed runs.

---

## Daily block templates

### 90-minute “deep” block

- **0–20 min:** Active recall (no notes): definitions + one scenario write-up.  
- **20–60 min:** Read **one major section** of the domain chapter; annotate **only** traps and service names.  
- **60–85 min:** 12–20 practice questions; log errors by **reason** (wrong modality / wrong adaptation / wrong governance tool).  
- **85–90 min:** Add **3 cards** to your personal “mistake deck.”

### 30-minute “maintenance” block

- 10 min glossary (`09`) + 20 min mixed questions (`10`).

---

## Readiness rubric (honest self-score)

Rate 1–5 each; target **4+** on all before booking.

| Skill | 1 | 3 | 5 |
|------|---|---|---|
| Task type selection | Guessing | Usually right on easy scenarios | Stable on ambiguous wording |
| AWS service mapping | Confuses adjacent tools | Right for common cases | Right under pressure + time limit |
| RAG vs fine-tuning | Vague | Right with hints | Explains tradeoffs unprompted |
| Security/governance | Names random services | Matches purpose to tool | Fixes multi-step audit scenario |
| Responsible AI | Slogans only | Tools + themes | Chooses mitigations for injection/hallucination |

---

## What to do the day before

- Skim `09-glossary-and-mnemonics.md` + your mistake deck only.  
- Sleep > cramming.  
- Confirm exam policy (ID, online proctor rules if applicable).

You are ready when scenarios feel **boringly familiar**—that repetition is the point.
