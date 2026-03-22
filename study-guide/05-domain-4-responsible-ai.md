# Domain 4 — Guidelines for Responsible AI (14%)

**Official tasks:** (4.1) responsible development · (4.2) transparency & explainability

This domain rewards **vocabulary + mitigations**: you can recognize **what broke**, **who is harmed**, and **which AWS tool or process** reduces the risk.

---

## Task 4.1 — Responsible AI development

### 4.1.1 Responsible AI pillars (expanded)

| Theme | What exam scenarios sound like | Positive signals |
|-------|-------------------------------|------------------|
| **Fairness & inclusivity** | Model worse for a demographic; unequal loan suggestions | Balanced data, subgroup evaluation, human review for high impact |
| **Robustness** | Fails on typos/adversarial prompts | Testing, monitoring, input validation |
| **Safety** | Toxic outputs, self-harm instructions, dangerous instructions | Guardrails, refusal policies, escalation paths |
| **Privacy** | PII in outputs/logs | Encryption, minimization, Macie, access control |
| **Veracity / truthfulness** | fabricated facts | Grounding (RAG), citations discipline, evaluation |
| **Accountability** | “who approved this?” | Model cards, audit logs, ownership |

### 4.1.2 Amazon Bedrock Guardrails (high-probability service)

Know Guardrails as **policy layer** for GenAI apps:

- Content filters (violence, hate, sexual, insults—categories at concept level)  
- **Denied topics** (keep model away from restricted domains)  
- **PII handling** patterns (block/mask depending on configuration intent)  
- Works alongside **model choice**—not a replacement for IAM or secure app design

> **Exam highlight:** Customer-facing chat with compliance needs → **Guardrails** is a frequent correct *component*.

### 4.1.3 Model selection beyond accuracy

- **Environmental sustainability:** larger models and endless retraining have **energy/compute** footprint—enterprises may prefer efficient models + caching.  
- **Open vs proprietary:** licensing, transparency, maintenance burden.

### 4.1.4 Legal & trust risks (GenAI)

| Risk | Why it matters |
|------|----------------|
| **IP infringement** | Training data or outputs may collide with copyrights/trademarks—legal review |
| **Discriminatory outputs** | Regulatory and reputational harm |
| **Hallucinations in decisions** | Wrong medical/legal/financial guidance |
| **Loss of trust** | One viral failure reverses adoption |

### 4.1.5 Dataset characteristics

- **Diversity & representativeness:** reduces blind spots  
- **Balance:** avoid majority-class domination  
- **Curation & provenance:** know sources and rights  
- **Label quality:** errors propagate to harmful behavior

### 4.1.6 Bias vs variance (ethics + performance)

- **High bias (underfit):** simplistic decisions; can disproportionately hurt groups if wrong simplifying assumptions.  
- **High variance (overfit):** brittle; may fail on underrepresented subgroups not seen in training.

**Subgroup analysis:** compare metrics **per segment** (region, language, device, age band—whatever is ethical/legal to use in your domain).

### 4.1.7 AWS tools for monitoring, bias, and human oversight

| Tool | Primary purpose |
|------|-----------------|
| **SageMaker Clarify** | Bias metrics and **feature importance / explanations** (model behavior analysis) |
| **SageMaker Model Monitor** | **Drift** and quality monitoring in production |
| **Amazon A2I** | **Human review** workflows for low-confidence or sensitive predictions |

> **Exam highlight:** “Human reviewers for edge cases” → **A2I**. “Explain why this approval was denied” → **Clarify**/explainability direction. “Data drift broke performance” → **Model Monitor**.

---

## Task 4.2 — Transparency and explainability

### 4.2.1 Transparent vs explainable (exam loves this contrast)

| Idea | Meaning |
|------|---------|
| **Transparent model** | Internally interpretable (simple structure; easy rules)—often weaker on complex perception tasks |
| **Explainable ML** | Provide **explanations** for complex models (SHAP-style feature attribution is common narrative; no math on exam) |

### 4.2.2 Artifacts and evidence

- **SageMaker Model Cards:** document **intended use, limitations, evaluation results, ethical considerations**—governance artifact.  
- **Open-source licensing clarity:** transparency includes **what you’re allowed to ship**.  
- **Open weights/models:** more inspectable, not automatically “safer.”

### 4.2.3 Tradeoffs

- More transparency can **aid attackers** (prompt extraction) or **compete with secrecy**—exams like “there is a tradeoff.”  
- Strong safety filters may reduce **debuggability** unless logging is carefully designed.

### 4.2.4 Human-centered explainability

Explanations should help the **user** act correctly: actionable, contextual, not a dump of raw logits.

---

## Domain 4 — worked scenarios

**Scenario — “Loan assistant chatbot shows different tone by zip code.”**  
- Issue: **fairness / potential discrimination**.  
- Actions: subgroup eval, review training data, human oversight for adverse decisions, policy constraints, possibly pause feature.

**Scenario — “Model cites nonexistent regulations.”**  
- Issue: **veracity / hallucination**.  
- Actions: RAG with authoritative corpus, require citations, human review for legal, evaluation harness.

**Scenario — “We need auditors to see model limitations.”**  
- Artifact: **Model Cards** + evaluation reports + change logs.

---

## Domain 4 — distractor playbook

| Trap | Fix |
|------|-----|
| “Guardrails replaces IAM” | No—different layer |
| “Open model = compliant” | Licensing + evaluation still required |
| “Accuracy alone proves fairness” | Check **subgroups** |

---

## Domain 4 — self-check

1. Map **Clarify / Model Monitor / A2I** to distinct problems.  
2. List **five** responsible AI themes.  
3. What is a **Model Card** for?  
4. Give an example where **transparency** conflicts with **security**.  
5. Why is **subgroup analysis** used?

**Answer key (brief):** (1) Clarify=bias/explainability; Monitor=drift/quality; A2I=human review. (2) fairness, safety, robustness, privacy, veracity, accountability—any five. (3) Document intended use, limits, eval. (4) revealing internals aids misuse. (5) detect disparate impact across groups.

---

## Domain 4 — rapid review checklist

- [ ] Themes → mitigations  
- [ ] Guardrails use cases  
- [ ] Clarify vs Monitor vs A2I  
- [ ] Model Cards  
- [ ] Transparent vs explainable

Next: `06-domain-5-security-governance.md`.
