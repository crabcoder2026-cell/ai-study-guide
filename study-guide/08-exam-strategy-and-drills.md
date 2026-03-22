# Exam strategy — tactics, timing, traps (AIF-C01)

## Exam mechanics (use them to your advantage)

- **65 questions / 90 minutes** → ~**83 seconds** per question average.  
- Only **50** count; **15** are unscored and **unmarked**. Treat every item as scored.  
- **No penalty** for guessing; **blank = wrong**.  
- **Compensatory scoring:** a strong Domain 3 can offset a weaker Domain 4—but don’t intentionally skip ethics/security.

### Question types — playbook

| Type | Tactic |
|------|--------|
| **Multiple choice** | Eliminate **one modality mismatch** and **one responsibility mismatch** first. |
| **Multiple response** | Each correct option must stand alone; beware “partially true” options. |
| **Ordering** | Sketch the **dependency chain** (can’t monitor before deploy; can’t deploy before evaluate). |
| **Matching** | Pair **obvious** matches first to reduce combinatorics. |

---

## A repeatable 4-pass answering method

1. **First pass (45–50 min):** answer all “easy wins”; flag uncertain.  
2. **Second pass (20–25 min):** multi-step scenarios + matching/ordering.  
3. **Third pass (10–15 min):** flagged items; pick best evidence-based choice.  
4. **Final (5 min):** verify **unanswered** = none; sanity-check **ordering** items.

---

## Scenario reading — underline these cues

- **Latency:** real-time vs nightly  
- **Data sensitivity:** PII, HIPAA/financial wording (even if not legal advice—**controls** matter)  
- **Freshness:** hourly updates vs static  
- **Modality:** audio/image/pdf/text  
- **Stakeholder:** auditor vs developer vs support lead  
- **Outcome type:** number vs category vs cluster vs generated text

---

## Domain-specific trap clusters

### Domain 1

- Confusing **regression vs classification**  
- Ignoring **batch vs real-time**  
- Overusing **SageMaker** for API-solvable tasks

### Domain 2

- Choosing **pre-training** for business facts  
- Claiming GenAI **guarantees truth**

### Domain 3

- **Fine-tuning** when **RAG** is indicated by doc freshness  
- **High temperature** for compliance answers  
- Mixing **BLEU/ROUGE** with **business KPIs**  
- Assuming **agents** are safer (often **more** risk)

### Domain 4

- Thinking **accuracy** implies **fairness**  
- Replacing IAM with **Guardrails**

### Domain 5

- **Config vs CloudTrail** confusion  
- Using **Macie** for API auditing

---

## If you know nothing — educated guessing heuristics

1. Prefer answers that mention **grounding** when the scenario needs **private docs**.  
2. Prefer **least privilege** / **encryption** / **logging** together—not lone “encrypt everything.”  
3. For metrics, match **task type** (summarization→ROUGE family, translation→BLEU family, semantics→BERTScore).  
4. For governance questions, separate **Artifact** (AWS reports) from **Audit Manager** (your control evidence).

---

## 14-day crunch schedule (two weeks)

| Day | Focus |
|-----|-------|
| 1 | Domain 1 + 20 mixed questions |
| 2 | Domain 2 + service speed drill (`07`) |
| 3–5 | Domain 3 deep + workbook Part A (`11`) |
| 6 | Domain 4 + responsible AI flashcards (`09`) |
| 7 | Domain 5 + draw your security diagram |
| 8 | Mixed exam + error log |
| 9 | Domain 3 again (weak areas only) |
| 10 | Timed 50Q |
| 11 | Matching/ordering-only practice |
| 12 | Full 65Q timed (any reputable source) |
| 13 | Glossary + traps (`08` + `09`) |
| 14 | Light review; no new topics |

---

## After every practice exam — log this template

- **Missed topic:** (e.g., RAG vs fine-tune)  
- **Root cause:** misread / forgot service / metric mismatch / governance confusion  
- **Fix:** one paragraph rewrite in your own words  
- **Retest date:** schedule spaced repetition

---

## Exam day checklist

- [ ] Sleep > 6 hours  
- [ ] ID / proctor requirements confirmed  
- [ ] Watch time; don’t spend 6 minutes on one matching set  
- [ ] For multi-select: **select all that apply** means partial credit is **zero** if any required option missing

You’re not optimizing for perfection—you’re optimizing for **consistent reasoning** under time pressure.
