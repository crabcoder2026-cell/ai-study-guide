# Domain 2 — Fundamentals of GenAI (24%)

**Official tasks:** (2.1) GenAI concepts · (2.2) capabilities/limitations/model selection · (2.3) AWS infrastructure & services for GenAI

GenAI on this exam is **not** “prompt tricks only”—it is **how FMs work at a conceptual level**, **business tradeoffs**, and **which AWS building blocks** reduce time-to-value.

---

## Task 2.1 — Explain basic concepts of GenAI

### 2.1.1 Core vocabulary (expanded)

| Term | What to know for the exam |
|------|----------------------------|
| **Token** | Unit of text processing; drives **billing**, **latency**, and **context limits**. More tokens = more compute. |
| **Context window** | Max tokens the model can condition on at once; large docs may need **chunking** + **RAG**. |
| **Chunking** | Split documents with overlap strategy (concept) so each chunk fits retrieval/embeddings. |
| **Embedding** | Dense vector representing semantic similarity; “close in vector space ≈ similar meaning.” |
| **Vector database / index** | Stores embeddings for **nearest-neighbor retrieval** (RAG). |
| **Prompt** | Instruction + optional examples + retrieved context. |
| **Foundation model (FM)** | Broad pretrained model adapted via prompting/RAG/fine-tuning (Domain 3). |
| **Transformer** | Architecture using **attention**; enables parallel training and long-range dependencies (no math required). |
| **Multimodal model** | Inputs/outputs span types (text+image, etc.). |
| **Diffusion model** | Common generative approach for **images** (high-level). |
| **Hallucination** | Confident but incorrect or unsupported content (Domain 2–4 crossover). |

### 2.1.2 GenAI use cases the exam likes

- Summarization, drafting, rewriting, translation  
- Code assistance (developer productivity)  
- **Grounded Q&A** over enterprise knowledge (usually RAG in Domain 3)  
- Image generation/editing (brand/marketing scenarios with safety caveats)  
- Customer support **assist** (not “replace policy” without controls)  
- Search augmentation (semantic retrieval)

### 2.1.3 Foundation model lifecycle (ordering + narrative)

Memorize this **story**:

1. **Data selection & governance** (rights, quality, representativeness)  
2. **Model selection** (provider/model family, modality)  
3. **Pre-training** (massive, expensive, not what most enterprises “do from scratch”)  
4. **Adaptation**: prompting, **RAG**, **fine-tuning**, tool use/agents  
5. **Evaluation** (automatic + human + business KPIs)  
6. **Deployment** (routing, caching, guardrails)  
7. **Feedback loop** (tickets, thumbs up/down, retraining/RAG updates)

> **Exam highlight:** If an answer suggests a company should **pre-train** to add proprietary facts, it is usually wrong—**RAG** or **fine-tuning** narratives fit better depending on freshness/grounding needs (Domain 3 deepens this).

---

## Task 2.2 — Capabilities, limitations, and selecting models

### 2.2.1 Advantages (why enterprises pilot GenAI)

| Advantage | Explanation |
|-----------|-------------|
| **Adaptability** | Same base model supports many tasks via prompts/tools. |
| **Speed to prototype** | Faster first draft than building classical NLP stacks for some tasks. |
| **User experience** | Natural language interfaces, assistants. |
| **Automation leverage** | Drafting, classification assist, extraction assist (often paired with validation). |

### 2.2.2 Limitations / risks (use these to eliminate wrong answers)

| Issue | Exam phrasing cues | Mitigation direction (high-level) |
|-------|-------------------|-----------------------------------|
| **Hallucination** | “fabricated citations,” wrong policy | Grounding (RAG), citations discipline, human review |
| **Nondeterminism** | different outputs each run | Lower temperature / system prompts / caching where applicable |
| **Interpretability** | “why did it say that?” | Explainability tooling, logging, simpler decomposition |
| **Privacy leakage** | PII in prompts/logs | Redaction, KMS encryption, data boundaries, Guardrails |
| **Cost at scale** | token bills | Caching, smaller models, batching, provisioned throughput where appropriate |
| **Toxic/unsafe content** | customer-facing | Guardrails, moderation, policy layers |
| **IP concerns** | generated code/text | Legal review, licensing awareness, enterprise terms |

### 2.2.3 Model selection checklist (scenario scanning)

When reading a question, scan for:

- **Modality** (text-only vs multimodal)  
- **Languages** (multilingual requirement)  
- **Latency** (interactive vs batch)  
- **Context length** (entire policy manual vs short FAQ)  
- **Grounding** (static site vs daily-changing docs)  
- **Compliance** (data residency, logging, human review)  
- **Cost predictability** (spiky vs steady traffic)

> **Exam highlight:** “Must reflect updates within an hour” → not “train monthly”; think **RAG index refresh** or **tooling**, not static weights.

### 2.2.4 Business metrics (map the stakeholder)

| Stakeholder goal | Example metrics |
|------------------|-----------------|
| Revenue | conversion rate, ARPU, cart size |
| Cost | cost per ticket, handle time, automation rate |
| Quality | defect rate, rework rate, human edit distance (conceptual) |
| Engagement | retention, active users |
| Risk | incident count, policy violations caught |

---

## Task 2.3 — AWS infrastructure & technologies for GenAI

### 2.3.1 Platform map (how pieces relate)

- **Amazon Bedrock:** Managed **FM access** + tools for **Knowledge Bases**, **Agents**, **Guardrails**, **evaluations**—the **hub** for many GenAI exam scenarios.  
- **Amazon SageMaker JumpStart:** Curated **models and solution templates**; accelerates ML and FM workflows from a single place (know as “jump start,” not “only for classical ML”).  
- **Amazon Bedrock PartyRock:** **Learning/prototyping** playground for quick GenAI app experiments (not your enterprise production story).  
- **Amazon Q Business:** Generative assistant for **enterprise knowledge** and workflows (positioning: employees ask across data/apps).  
- **Amazon Q Developer:** **Developer** assistant (IDE/internals) for coding and AWS help.  
- **Amazon Bedrock Data Automation:** Moves unstructured content toward **structured** extractions for downstream GenAI/automation (think “make PDFs/emails machine-usable”).  
- **Amazon Nova:** AWS **FM family** name—recognize as AWS’s own models in the Bedrock ecosystem.

### 2.3.2 Why AWS GenAI services win on exams (value props)

- **Lower barrier to entry:** no self-hosting giant GPUs to start.  
- **Faster iteration:** swap models, add KB, add guardrails.  
- **Security building blocks:** IAM, KMS, VPC endpoints/PrivateLink patterns, logging.  
- **Compliance assistance:** artifacts/audit patterns (Domain 5)—customer still configures correctly.

### 2.3.3 Cost & performance tradeoffs (conceptual, not calculator)

| Theme | What to say in an exam |
|-------|-------------------------|
| **On-demand vs provisioned throughput** | Steady high load → provisioned can stabilize latency/cost; bursty → on-demand |
| **Token-based pricing** | Long prompts + long outputs cost more; summarization may save downstream |
| **Region coverage** | Latency to users; data residency constraints |
| **Model size** | Often better quality, slower/more expensive |
| **Caching / prompt caching** | Repeated system instructions cheaper/faster when applicable |

### 2.3.4 Worked scenarios

**Scenario A — “Marketing wants ad copy variations; factual grounding not critical; brand safety required.”**  
- GenAI fits **drafting**.  
- Risks: toxicity/off-brand.  
- Controls: **Guardrails**, style guides in prompts, human approval before publish.

**Scenario B — “Support bot must cite internal policy PDFs updated hourly.”**  
- Needs **fresh grounding** → **RAG/Knowledge Base** pattern (Domain 3).  
- Fine-tuning alone is usually **misaligned** with hourly doc updates.

**Scenario C — “Developers want in-IDE code suggestions on private repos.”**  
- **Q Developer** positioning fits; ensure **enterprise privacy** story in real life—exam tests service **category**.

---

## Domain 2 — distractor playbook

| Trap | Why wrong |
|------|-----------|
| “Always fine-tune for company facts” | Often **RAG** is faster to refresh and more traceable |
| “Pre-train a company FM cheaply” | Usually infeasible; distractor |
| “GenAI guarantees factual answers” | False—**hallucinations** |
| “PartyRock for regulated production” | Prototype/learning, not the enterprise anchor |

---

## Domain 2 — self-check

1. Define **embedding** and **token** without jargon loops.  
2. List **five GenAI risks** and one mitigation each.  
3. Explain **JumpStart vs Bedrock** in two sentences.  
4. When is **provisioned throughput** plausibly preferred?  
5. Name **three** business KPIs unrelated to BLEU/ROUGE.

**Answer key (brief):** (1) embedding = semantic vector; token = billable text unit. (2) hallucination→RAG; PII→encryption+guardrails; cost→cache/small model; toxicity→guardrails; IP→legal. (3) JumpStart = curated models/solutions hub; Bedrock = FM API + GenAI tools like KB/agents. (4) steady high traffic/latency SLO. (5) ROI, handle time, conversion, NPS, etc.

---

## Domain 2 — rapid review checklist

- [ ] FM lifecycle narrative  
- [ ] Token/window/chunking/RAG relationship  
- [ ] Strengths/limits of GenAI for business  
- [ ] Bedrock / JumpStart / Q / PartyRock / Data Automation positioning  
- [ ] Cost/latency tradeoffs at conceptual level

Next: `04-domain-3-foundation-models.md`.
