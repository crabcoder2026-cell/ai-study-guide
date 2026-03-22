# In-scope AWS services — complete reference (AIF-C01)

This reference expands the **official in-scope list** into **what the exam tests**: primary jobs, **common pairings**, **differentiators**, and **trap answers**.

> Official list: [AIF-C01 in-scope services](https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/aif-01-in-scope-services.html) (subject to change).

---

## How to memorize services (method)

For each service, memorize **four hooks**:

1. **Modality** — text / image / audio / tabular / metadata / logs  
2. **Phase** — ingest, transform, train, deploy, monitor, secure, audit  
3. **One-line job** — what it *does*, not marketing adjectives  
4. **Adjacent trap** — the service that *sounds* right but isn’t

---

## Machine Learning (core)

### Amazon Bedrock

- **Job:** Access **foundation models** via API; build GenAI apps with **Knowledge Bases**, **Agents**, **Guardrails**, **evaluations**.  
- **Pairings:** S3 (docs), KMS (encrypt), CloudTrail (API calls), PrivateLink (private access).  
- **Traps:** “Bedrock trains models from scratch for you cheaply” (usually false narrative).

### Amazon SageMaker AI

- **Job:** Full **ML lifecycle**—data prep, training, hosting endpoints, batch transform, monitoring integrations.  
- **Pairings:** Feature Store, Model Monitor, Clarify, endpoints, notebooks.  
- **Traps:** Picking SageMaker when a **single-purpose API** (Textract/Transcribe) fits better.

### Amazon SageMaker JumpStart

- **Job:** **Curated** models, notebooks, and solution templates to start fast—including FM-related accelerators.  
- **Traps:** Confusing with Bedrock—JumpStart is **SageMaker ecosystem hub**, Bedrock is **managed FM API + GenAI tools**.

### Language / speech / vision APIs

| Service | In | Out | Typical scenario |
|---------|----|-----|------------------|
| **Transcribe** | Audio | Text | Call analytics, captions |
| **Polly** | Text | Speech | IVR, read-aloud |
| **Translate** | Text | Text | Multilingual support |
| **Comprehend** | Text | NLP insights | Entity/sentiment/topic |
| **Lex** | User text/voice | Bot dialog acts | IVR/chatbots |
| **Textract** | PDF/images | Structured fields | Invoices, forms |
| **Rekognition** | Image/video | Labels/faces/text in image | Media moderation, CV |
| **Kendra** | Enterprise content | Search answers | Intranet Q&A (often with GenAI patterns) |
| **Personalize** | User/item interactions | Recommendations | Retail/media |
| **Fraud Detector** | Transaction features/history | Fraud scores | Payments risk |

### Other ML listings

- **Amazon Augmented AI (A2I):** Human review loops for model outputs.  
- **Amazon Nova:** AWS **FM family** branding within the Bedrock ecosystem.  
- **Amazon Q Business / Q Developer:** Generative assistants for **enterprise** and **developer** workflows.

---

## Analytics & data platforms

| Service | AI/ML relevance on this exam |
|---------|------------------------------|
| **S3** | Datasets, document corpora for RAG, model artifacts, logs targets |
| **S3 Glacier** | Long-term archival of datasets/backups (cold) |
| **Glue / DataBrew** | ETL and data prep feeding features and curated tables |
| **Lake Formation** | Fine-grained **lake permissions** on top of S3/Glue |
| **OpenSearch Service** | Search + **vector** retrieval patterns |
| **Redshift** | Warehouse analytics; features for BI |
| **EMR** | Big data processing (Spark) for large-scale featurization |
| **QuickSight** | Dashboards for business metrics of AI programs |
| **Data Exchange** | Subscribe to **third-party datasets** (licensed data sourcing) |

---

## Databases & caches (architecture glue)

| Service | Exam angle |
|---------|------------|
| **RDS (PostgreSQL)** | pgvector-style **vector** patterns (exam-named) |
| **Aurora** | Managed relational + **vector search** patterns (exam-named) |
| **DynamoDB** | Low-latency app metadata, session, feature serving patterns |
| **DocumentDB** | JSON document storage for apps |
| **Neptune** | Graph data; **graph+retrieval** narratives |
| **ElastiCache / MemoryDB** | Fast caches for apps/rate limiting/session (supporting) |

---

## Security, identity, compliance

| Service | Job | AI exam tie-in |
|---------|-----|----------------|
| **IAM** | AuthZ for AWS APIs | Model invocation, dataset access, admin |
| **KMS** | Encryption keys | Artifacts, S3, logs |
| **Secrets Manager** | Secrets + rotation | External API keys for agents |
| **Macie** | Sensitive data discovery in **S3** | Training data hygiene |
| **Inspector** | Workload vulnerability management | EC2/containers/Lambda images |
| **Artifact** | Compliance reports | Vendor questionnaires |
| **Audit Manager** | Control evidence | Audit readiness |

---

## Management, networking, compute, cost

| Service | Job |
|---------|-----|
| **CloudWatch** | Metrics, logs, alarms |
| **CloudTrail** | API audit trail |
| **Config** | Resource configuration timeline/compliance |
| **Trusted Advisor** | Account best-practice checks |
| **Well-Architected Tool** | Guided architecture reviews |
| **VPC / CloudFront / PrivateLink** | Network segmentation, CDN, private service access |
| **EC2 / ECS / EKS** | Compute for custom serving, batch, containers |
| **Budgets / Cost Explorer** | Cost visibility |

---

## Pattern library — multi-step architectures (exam storytelling)

### Pattern A — Document Q&A over private PDFs

**Likely mentions:** S3 (docs) → embeddings/index (OpenSearch/Aurora/pgvector) → **Bedrock Knowledge Base** → Bedrock model → **Guardrails** → **CloudTrail** logging.

### Pattern B — Transcribe + summarize (contact center)

**Transcribe** → **Comprehend** (sentiment/entities) → GenAI summarization (Bedrock) → store results in **S3** → dashboard in **QuickSight**.

### Pattern C — High-stakes predictions with human oversight

SageMaker model → low-confidence routing → **A2I** human review → **Model Monitor** drift detection → **Clarify** bias reporting.

### Pattern D — Enterprise audit response

**CloudTrail** + **Config** + **Audit Manager** + **Artifact** (each answers a different auditor question).

---

## Anti-pattern library (common wrong answers)

| Wrong pick | Why it’s usually wrong |
|------------|------------------------|
| **Macie** for API auditing | Use **CloudTrail** |
| **Config** for “who called the API?” | **CloudTrail** |
| **Artifact** for application vulnerability scanning | **Inspector** |
| **Guardrails** instead of IAM fixes | Both layers needed |
| **Fine-tuning** for hourly changing policies | **RAG refresh** usually better |

---

## Speed drill — 60-second mapping (do daily)

Pick a random service from the official list and answer:

- What **modality** or **resource type** does it touch?  
- Is it **security**, **data**, **ML API**, or **governance**?  
- Name the **closest distractor**.

---

## Official PDF cross-check reminder

AWS updates service lists periodically. Before booking, confirm **in-scope** and **out-of-scope** pages in the exam guide PDF.

Next: `08-exam-strategy-and-drills.md` and practice files `09`–`11`.
