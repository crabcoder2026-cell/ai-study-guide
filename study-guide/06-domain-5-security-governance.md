# Domain 5 — Security, Compliance, and Governance for AI Solutions (14%)

**Official tasks:** (5.1) secure AI systems · (5.2) governance & compliance

Think in **layers**: **identity**, **network**, **data protection**, **application**, **AI-specific threats (prompt injection)**, and **audit evidence**.

---

## Task 5.1 — Explain methods to secure AI systems

### 5.1.1 Shared responsibility (AI-flavored)

- **AWS responsibility:** security **of** the cloud (facilities, hypervisor, managed service protections per service).  
- **Customer responsibility:** security **in** the cloud—**IAM**, data classification, app code, **prompt handling**, VPC configuration, key management, logging.

> **Exam highlight:** If sensitive prompts/logs exist, **customer** must enforce encryption, retention, and access policies correctly.

### 5.1.2 Identity and access (foundation)

| Control | What it does for AI workloads |
|---------|-------------------------------|
| **IAM users/roles/policies** | Least privilege to invoke Bedrock/SageMaker, read S3 training data, write logs |
| **Resource policies** | Service-specific access boundaries (conceptual) |
| **Temporary credentials** | Prefer roles over long-lived keys |

**Agent scenarios:** tools/APIs must have **minimal** permissions; avoid “one role to rule them all.”

### 5.1.3 Encryption and secrets

| Service | Role |
|---------|------|
| **AWS KMS** | Customer-managed keys for encryption at rest; audit use of decrypt |
| **Secrets Manager** | Store/rotate API keys, DB credentials used by apps/agents |

**In transit:** TLS for API calls; consider **PrivateLink** where required.

### 5.1.4 Data discovery and privacy

- **Amazon Macie:** discover **PII/sensitive data** in S3; supports data security governance for training datasets and exports.

### 5.1.5 Network isolation patterns

- **Amazon VPC:** segment workloads; control egress.  
- **AWS PrivateLink:** private connectivity to AWS APIs without internet traversal—common enterprise requirement.  
- **Security groups / NACLs:** restrict ports and sources (high-level).

### 5.1.6 AI-specific application threats

| Threat | Example | Mitigations (exam-level) |
|--------|---------|---------------------------|
| **Prompt injection** | Hidden instruction in user email body | Sanitize, separate trusted instructions, tool allowlists |
| **Data exfiltration via tools** | Agent posts secrets to external URL | Tool restrictions, egress controls, secrets hygiene |
| **Model inversion / membership inference** | Attacker probes model (advanced; recognition) | Access controls, rate limits, monitoring |
| **Poisoned corpora** | Bad docs in KB | Provenance, access control, scanning |

### 5.1.7 Secure data engineering practices

- **Data quality checks** before training or indexing  
- **Access control** on raw, curated, and labeled datasets  
- **Privacy-enhancing** patterns (minimization, controlled aggregates—high level)  
- **Integrity:** detect tampering; validate pipelines

### 5.1.8 Lineage, cataloging, model documentation

- **Data lineage:** trace data from source through transformations to model inputs.  
- **Data catalog** (Glue Data Catalog conceptually): discoverability + governance metadata.  
- **SageMaker Model Cards:** tie governance to **model** artifacts (overlap Domain 4).

### 5.1.9 Traditional security pillars still tested

- **Threat detection** (guard duty style thinking—less emphasized in-scope list but “threat detection” appears as theme)  
- **Vulnerability management** → **Amazon Inspector** for workload scanning (in-scope)  
- **Infrastructure protection** → patching, hardened AMIs, least privilege compute

---

## Task 5.2 — Governance and compliance regulations

### 5.2.1 Evidence and audit services (match the question)

| Service | What evidence it helps produce |
|---------|--------------------------------|
| **AWS CloudTrail** | **Who called which API when** (management events; data event patterns depend on config) |
| **AWS Config** | **Configuration history** and compliance rules over time |
| **AWS Audit Manager** | Continuous **audit evidence** collection mapped to controls |
| **AWS Artifact** | Download **AWS compliance reports** (SOC, ISO, etc.) |
| **AWS Trusted Advisor** | Best-practice checks (cost/security/fault tolerance/service limits) |
| **AWS Well-Architected Tool** | Structured reviews including operational excellence and security pillars |

> **Exam highlight:** “Prove API calls” → **CloudTrail**. “Show resource config drift” → **Config**. “Prepare for external audit” → **Audit Manager** + **Artifact**.

### 5.2.2 Data governance strategies

- **Lifecycle policies:** how long prompts/logs/artifacts live  
- **Residency:** where data may be stored/processed (region constraints)  
- **Retention & legal hold** concepts  
- **Monitoring/observation:** detect misuse and model quality decay (tie to Model Monitor)

### 5.2.3 Governance operating model (process, not tools alone)

- Written **policies** for acceptable use of GenAI  
- **Review cadence** for models, datasets, and prompts  
- **Training** for staff on phishing/injection risks  
- Frameworks such as **Generative AI Security Scoping Matrix** (exam-mentioned example) to scope risk domains

---

## Domain 5 — worked scenarios

**Scenario — “Auditor asks how we know who invoked Bedrock last month.”**  
- Enable and retain **CloudTrail** logs appropriately; restrict log tampering via IAM; centralize to a security account (conceptual).

**Scenario — “Training bucket might contain customer PII we forgot.”**  
- Run **Macie**; classify data; tighten IAM; encrypt with **KMS**; minimize data.

**Scenario — “Lambda calls OpenAI key—key leaked in Git.”**  
- Move secret to **Secrets Manager**, rotate, audit access, use least privilege.

**Scenario — “Need ISO report for our vendor questionnaire.”**  
- **AWS Artifact**.

---

## Domain 5 — distractor playbook

| Trap | Why wrong |
|------|-----------|
| “Config logs API calls” | That’s **CloudTrail**’s primary story |
| “Macie secures VPC routing” | Macie focuses on **sensitive data discovery** in S3 |
| “Encryption solves prompt injection” | App-layer controls needed |

---

## Domain 5 — self-check

1. **CloudTrail vs Config** in one sentence each.  
2. Name **three** places encryption keys are managed (**KMS**) in an AI pipeline.  
3. Why **PrivateLink** for Bedrock access in a bank scenario?  
4. Which service fetches **AWS compliance artifacts**?  
5. What governance artifact documents model limitations?

**Answer key (brief):** (1) Trail=API activity; Config=config state/drift. (2) S3 datasets, model artifacts, logs—any valid three. (3) keep traffic private/off public internet. (4) Artifact. (5) Model Cards.

---

## Domain 5 — rapid review checklist

- [ ] IAM least privilege for models/agents  
- [ ] KMS + Secrets Manager split  
- [ ] Macie use case  
- [ ] CloudTrail / Config / Audit Manager / Artifact  
- [ ] Prompt injection + tool scope  
- [ ] Data lifecycle/residency/retention language

Next: `07-aws-services-reference.md`.
