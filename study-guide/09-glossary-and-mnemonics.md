# Glossary & mnemonics (AIF-C01)

Use this file for **spaced repetition**. Each entry is written to be **exam-precise**, not academically exhaustive.

---

## Core AI / ML

| Term | Definition |
|------|------------|
| **Artificial intelligence (AI)** | Systems performing tasks involving perception, language, reasoning, or decision support—often via ML. |
| **Machine learning (ML)** | Learn patterns from data to generalize to new inputs. |
| **Deep learning** | ML using deep neural networks; strong for unstructured data. |
| **Model** | Learned function (architecture + parameters). |
| **Training** | Fit parameters to data. |
| **Inference** | Run model on new data (batch or real-time). |
| **Supervised learning** | Labeled examples; classification/regression. |
| **Unsupervised learning** | No labels; clustering/density structure. |
| **Reinforcement learning** | Learn via rewards from interactions. |
| **Overfitting** | High variance; memorizes training noise. |
| **Underfitting** | High bias; too simple to capture signal. |
| **Precision** | Of positive predictions, fraction correct. |
| **Recall** | Of actual positives, fraction found. |
| **F1** | Harmonic mean balancing precision/recall. |
| **AUC-ROC** | Ability to rank positives above negatives across thresholds. |

**Mnemonic — Precision vs Recall:** *Precision is “trust the alarms.” Recall is “catch all the crooks.”*

---

## Data

| Term | Definition |
|------|------------|
| **Structured data** | Tables/records with defined schema. |
| **Unstructured data** | Text, images, audio, video, PDF blobs. |
| **Labeled data** | Includes target/annotation for supervised training. |
| **Embedding** | Vector representation of semantic similarity. |
| **Feature** | Model input signal (classical ML); still useful vocabulary. |
| **Concept drift** | World changes; model staleness grows. |

---

## GenAI / FM

| Term | Definition |
|------|------------|
| **Generative AI (GenAI)** | Models that synthesize new content (text/code/media). |
| **Foundation model (FM)** | Large pretrained model adaptable via prompts/RAG/tuning. |
| **LLM** | Large language model (text FM). |
| **Token** | Billing/processing unit of text. |
| **Context window** | Max conditioned tokens. |
| **Chunking** | Splitting documents for embedding/RAG. |
| **Temperature** | Sampling randomness; high = creative/varied. |
| **Hallucination** | Confident incorrect/unsupported output. |
| **Prompt injection** | Untrusted input alters intended instructions. |
| **Jailbreak** | Bypass safety policies via crafted prompts. |
| **RAG** | Retrieve evidence → augment prompt → generate. |
| **Agent** | FM orchestrates tools/steps to complete tasks. |
| **RLHF** | Train with human preference feedback for alignment. |
| **Instruction tuning** | Fine-tune to follow instructions/refusals. |
| **Distillation** | Transfer behavior from large teacher to smaller model. |

**Mnemonic — RAG vs Fine-tune:** *RAG = **read the manual** each time. Fine-tune = **change habits** permanently.*

---

## Evaluation metrics (text)

| Metric | Idea |
|--------|------|
| **BLEU** | n-gram overlap; translation-ish. |
| **ROUGE** | overlap; summarization-ish. |
| **BERTScore** | semantic similarity using embeddings. |

---

## Responsible AI

| Term | Definition |
|------|------------|
| **Fairness** | Equitable outcomes across relevant groups/contexts. |
| **Bias (social)** | Systematic disadvantage rooted in data/process. |
| **Robustness** | Stable under noise/adversarial inputs. |
| **Transparency** | Understandable internals or process visibility. |
| **Explainability** | Post-hoc reasons for predictions/outputs. |
| **Model Card** | Documented model metadata: use cases, limits, eval. |

---

## Security & governance

| Term | Definition |
|------|------------|
| **Least privilege** | Minimum permissions required. |
| **Encryption at rest** | Data stored encrypted (e.g., KMS-backed). |
| **Encryption in transit** | TLS/private connectivity. |
| **PrivateLink** | Private connectivity to AWS services without public internet. |
| **CloudTrail** | API activity auditing. |
| **Config** | Resource configuration history/compliance. |
| **Audit Manager** | Automates collection of audit evidence. |
| **Artifact** | AWS compliance reports download portal. |
| **Data lineage** | Trace data origins and transformations. |
| **Data catalog** | Metadata registry for discovery/governance. |

---

## Quick “if you see this word…” routing

| Word in stem | Think first |
|--------------|-------------|
| nightly / batch | batch inference; ETL; cheaper latency tradeoff |
| milliseconds | real-time inference; smaller prompts; caching |
| cite policy | RAG/KB; low temperature |
| hourly updates | RAG refresh; not monthly retrain |
| who accessed API | CloudTrail |
| config drift | Config |
| PII in S3 | Macie |
| human review | A2I |
| bias metrics / explain | Clarify |
| production drift | Model Monitor |
| customer safety | Guardrails (+ app security) |

---

## 60-second nightly ritual

Cover the **right column** and recall definitions for **10 random rows**. Missed terms go into tomorrow’s first 10.
