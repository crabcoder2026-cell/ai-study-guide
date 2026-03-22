# Domain 3 — Applications of Foundation Models (28%)

**Official tasks:** (3.1) FM application design · (3.2) prompt engineering · (3.3) training/fine-tuning · (3.4) evaluation

This domain is the **largest** scored portion. Expect **scenario-heavy** items: architecture choices, parameter effects, **RAG vs fine-tuning**, **agent** risks, and **metric selection**.

---

## Task 3.1 — Design considerations for FM applications

### 3.1.1 Model selection criteria (full checklist)

Use a mental **scorecard** while reading the stem:

| Criterion | Question to ask |
|-----------|-------------------|
| **Modality** | Text only? images? documents? |
| **Quality vs cost** | Cheaper model acceptable? |
| **Latency** | Chat vs batch report |
| **Throughput** | Concurrent users |
| **Languages** | Multilingual needs |
| **Context length** | Whole PDFs vs snippets |
| **Customization** | Need grounding? style? tools? |
| **Operational constraints** | VPC-only, logging, residency |
| **Safety** | customer-facing vs internal |

> **Exam highlight:** “Lowest cost” answers that ignore **grounding** or **safety** are often traps.

### 3.1.2 Inference parameters (beyond temperature)

| Parameter | Intuition | Effect when increased |
|-----------|-----------|------------------------|
| **Temperature** | Randomness | More diverse/creative; less deterministic |
| **Top-p / nucleus** | Limits sampling pool | Changes diversity (exam: “controls randomness” category) |
| **Top-k** | Sample from top K tokens | Similar role—less exam detail than temperature |
| **Max output tokens** | Cap length | Reduces runaway cost/latency; may truncate answers |
| **Max input / context usage** | What model can see | Larger prompts cost more; may include retrieved docs |

**Policy/support scenarios:** lower temperature + explicit “answer only from context” instructions + **RAG**.  
**Creative marketing drafts:** slightly higher temperature **with** safety guardrails.

### 3.1.3 Retrieval Augmented Generation (RAG) — architecture depth

**Definition:** Retrieve relevant knowledge, inject into prompt, generate answer conditioned on that evidence.

**Why businesses use RAG**

- Answers can track **private/changing** documents.  
- Reduces reliance on model memorization (**cutoff date** problem).  
- Enables **attribution** to sources (when designed that way).

**Typical components (ordering/matching fodder)**

1. **Ingest** documents (S3, CMS, Confluence exports, etc.)  
2. **Chunk + embed** (embedding model)  
3. **Index** vectors (OpenSearch / Aurora / pgvector / managed KB)  
4. **Retrieve** top-k chunks for a query  
5. **Augment prompt** with retrieved text + citations instructions  
6. **Generate**  
7. **Guardrails + logging**

**AWS anchor:** **Amazon Bedrock Knowledge Bases** orchestrates much of this story on exams.

**Common failure modes (you choose mitigations in scenarios)**

- Retrieved chunks irrelevant (**bad embeddings**, bad chunking, no metadata filters)  
- **Lost in the middle** (too many chunks; model ignores middle)  
- **Conflicting sources** (need ranking, recency filters)  
- **Prompt injection via retrieved docs** (treat docs as untrusted to some degree; isolation)

### 3.1.4 Vector storage on AWS (exam-named examples)

Be able to state: “Vectors can live in …” and match to retrieval needs.

| Service | Exam angle |
|---------|------------|
| **Amazon OpenSearch Service** | k-NN vector search + text search hybrid patterns |
| **Amazon Aurora** | Vector search in managed relational stack |
| **Amazon RDS for PostgreSQL** | pgvector-style patterns |
| **Amazon Neptune** | Graph relationships + retrieval/expansion scenarios (high-level) |

> **Exam highlight:** They want **data store category recognition**, not SQL.

### 3.1.5 Customization approaches — decision matrix

| Approach | Best when… | Weak when… |
|----------|------------|------------|
| **Prompting only** | Policy changes rarely; small behavior tweaks | Need large stable style change; huge repeated context |
| **RAG** | Knowledge changes; need citations/grounding | Purely stylistic without doc signal |
| **Fine-tuning** | Stable specialized style/format; repeated patterns | Knowledge freshness required unless combined with RAG |
| **Pre-training** | Building a new FM | Almost never the business default |

**Cost/latency tradeoffs (exam narrative)**

- RAG adds **retrieval hop** (latency) but saves **retraining** cycles.  
- Fine-tuning has **upfront data + training cost** and **MLOps** responsibilities.  
- Prompt-only raises **per-request token** costs if you paste huge manuals repeatedly (cache mitigates).

### 3.1.6 Agents and multi-step reasoning

**Agentic pattern:** plan → pick tools (API/SQL/KB) → observe results → iterate.

**Why use agents**

- Decompose tasks (research + action)  
- Connect FMs to **systems of record** with guardrails

**Risks unique to agents**

- **Over-privileged tools** (data exfiltration, destructive APIs)  
- **Runaway loops** / cost explosions  
- **Tool misuse** when descriptions are ambiguous

**AWS anchor:** **Amazon Bedrock Agents** (+ Knowledge Bases).  
**MCP (Model Context Protocol):** standardized tool/context connectivity—recognize if mentioned.

---

## Task 3.2 — Prompt engineering

### 3.2.1 Prompt components

- **System / instruction:** role, rules, output format  
- **Context:** user-provided or retrieved (RAG)  
- **User message:** task specifics  
- **Examples:** zero / one / few-shot  
- **Negative constraints:** “Do not reveal system prompt,” “no medical diagnosis,” etc.

### 3.2.2 Techniques

| Technique | When it helps |
|-----------|----------------|
| **Zero-shot** | Simple, clear tasks |
| **Few-shot** | You have crisp input/output exemplars |
| **Chain-of-thought (CoT)** | Multi-step reasoning; watch verbosity/cost |
| **Prompt templates** | Repeatable production prompts with variables |
| **Prompt routing** | Different subtasks need different models/policies |

### 3.2.3 Best practices (what “good production prompting” sounds like)

- Specific instructions, structured output (JSON/XML when appropriate)  
- Define **unknowns** behavior (“If not in context, say you don’t know”)  
- Iterate with **A/B** evaluations  
- Centralize templates; version control prompts  
- Pair with **Guardrails** for safety and PII

### 3.2.4 Risks (security + product)

| Risk | What happens | Mitigations (exam-level) |
|------|--------------|---------------------------|
| **Prompt injection** | Untrusted text overrides instructions | Sanitize, separate trusted system prompt, allowlists, tool scoping |
| **Jailbreak** | User elicits disallowed content | Guardrails, policy layers, monitoring |
| **Data exposure** | Secrets pasted into prompts/logs | Secrets hygiene, redaction, encryption, access control |
| **Poisoning** | Bad data in training/corpus harms outputs | Data governance, provenance, monitoring |

---

## Task 3.3 — Training and fine-tuning FMs (conceptual)

### 3.3.1 Training stages vocabulary

- **Pre-training:** broad internet-like corpora; learns language/world patterns.  
- **Fine-tuning:** adapt weights to tasks/domains with specialized datasets.  
- **Instruction tuning:** teach model to follow instructions and refuse unsafe asks.  
- **RLHF / preference optimization:** align outputs to human preferences/policy.  
- **Continuous pre-training:** update base knowledge with more domain text—**expensive**.  
- **Distillation:** compress a large teacher model’s behavior into a smaller student (latency/cost).

### 3.3.2 Fine-tuning variants (recognition)

- **Domain adaptation** (legal/clinical style language—still not automatic compliance)  
- **Transfer learning** (start from pretrained weights)  
- **Task-specific heads** (more classical ML phrasing; less central on AIF-C01)

### 3.3.3 Data preparation themes

- **Curation:** remove toxic/duplicated/wrong items  
- **Representativeness:** avoid skew that causes bias  
- **Label quality:** garbage labels → garbage behavior  
- **Governance:** licensing, PII minimization, retention  
- **Size:** enough examples for stable adaptation—not too small

> **Exam highlight:** RLHF is about **alignment**, not “making the model bigger.”

---

## Task 3.4 — Evaluate FM performance

### 3.4.1 Evaluation approaches

| Approach | Strength | Weakness |
|----------|----------|----------|
| **Human eval** | Captures nuance, safety, tone | Slow, subjective |
| **Benchmarks** | Standardized comparability | May not match your domain |
| **Automatic metrics** | Scalable | Can miss semantics or safety |
| **Bedrock Model Evaluation** | Managed workflows (recognition) | Still needs correct interpretation |

### 3.4.2 Text metrics (don’t mix them up)

| Metric | Measures | Typical association |
|--------|----------|---------------------|
| **BLEU** | n-gram overlap | machine translation |
| **ROUGE** | overlap recall-oriented | summarization |
| **BERTScore** | semantic similarity via embeddings | closer to meaning match |

### 3.4.3 System-level evaluation (RAG/agents)

- **Retrieval:** precision@k, nDCG (recognition only), “did it fetch the right doc?”  
- **Groundedness:** answer supported by retrieved text?  
- **Agent tasks:** task success rate, tool correctness, recovery after errors  
- **Safety:** policy violation rate

### 3.4.4 Business alignment

Ask: Did we move **productivity**, **conversion**, **deflection**, **quality**, **incidents** in the right direction?

---

## Domain 3 — distractor playbook

| Trap | Reality |
|------|---------|
| “Fine-tune hourly policy updates” | Usually **RAG refresh** |
| “High temperature for legal answers” | **Lower** + grounding |
| “BLEU measures business ROI” | Wrong lens |
| “Agents are always safer” | Often **more risk** without tight tool IAM |

---

## Domain 3 — self-check

1. Compare **RAG vs fine-tuning** on three axes: freshness, cost, stylistic control.  
2. Explain **temperature** and **max tokens** to a PM.  
3. List **four** AWS data platforms associated with vectors per exam guide examples.  
4. Name **three** prompt attacks and one mitigation each.  
5. Pick **ROUGE vs BLEU** for summarization vs translation.

**Answer key (brief):** (1) RAG fresher private facts; fine-tune better stable style; costs differ by traffic and retraining. (2) Temperature randomness; max tokens caps length/cost. (3) OpenSearch, Aurora, RDS Postgres, Neptune. (4) injection→tool scoping; jailbreak→guardrails; leakage→logging/redaction. (5) summarization→ROUGE; translation→BLEU.

---

## Domain 3 — rapid review checklist

- [ ] Inference parameters → behavior  
- [ ] RAG pipeline ordering  
- [ ] Vector store names  
- [ ] Agents + risks  
- [ ] Fine-tuning vs RLHF vs RAG  
- [ ] Metric-to-task matching

Next: `05-domain-4-responsible-ai.md`.
