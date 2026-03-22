# Practice questions with answers (AIF-C01)

**How to use this bank**

- Attempt **cold** first; then read explanations even if correct—exams reuse **reasoning patterns**.  
- For **multiple-response** items, this bank marks **[MR]** and states **all** correct options.

*Note: These are original study questions aligned to the public exam guide; they are not copied from any AWS exam.*

---

## Domain 1 — AI/ML fundamentals

### Q1

A retailer wants to predict **exactly how many units** of SKU-42 will sell next week using past sales and promotions. Which learning task best describes this goal?

A. Binary classification  
B. Regression  
C. Clustering  
D. Reinforcement learning  

**Answer: B** — Numeric quantity prediction is **regression** (supervised). Classification would predict buckets; clustering finds groups without that target.

---

### Q2 **[MR]**

Which statements about **inference** are generally true? (Select TWO.)

A. Batch inference is appropriate when results are needed in milliseconds for a website click.  
B. Real-time inference is commonly used for interactive user experiences.  
C. Inference is the phase where model parameters are learned from a training dataset.  
D. Batch inference can efficiently score large datasets on a schedule.  
E. Inference always requires GPUs in AWS.  

**Answer: B, D** — A is false (batch is not for millisecond UX). C describes **training**. E is false (many CPU/low-latency patterns exist; also oversimplified).

---

### Q3

A bank has a deterministic rule set approved by regulators: “If transaction amount > X and country in denylist → decline.” Which approach is most appropriate?

A. Train a deep learning model on historical declines.  
B. Implement the rules in application logic with auditing.  
C. Use clustering to discover fraud segments.  
D. Use an LLM to explain declines to customers only.  

**Answer: B** — Deterministic regulatory logic should be **explicit**; ML might assist *around* it, but the stem demands the specific outcome logic.

---

### Q4

A marketing team has **no labels** and wants to discover **natural customer groupings** for campaigns. Which approach fits best?

A. Supervised classification  
B. Logistic regression  
C. Unsupervised clustering  
D. Reinforcement learning  

**Answer: C** — No labels + “segments” → **clustering**.

---

### Q5 **[MR]**

Which AWS services map best to these modalities? Match each need to a **primary** service (choose THREE correct pairings).

Needs: (1) speech→text, (2) image labels, (3) PDF form extraction.

A. Transcribe for (1)  
B. Rekognition for (2)  
C. Textract for (3)  
D. Polly for (1)  
E. Translate for (3)  

**Answer: A, B, C** — Polly is text→speech (opposite). Translate is language translation.

---

### Q6

A fraud team cares more about **catching every fraud attempt** even if analysts review more false alarms. Which metric emphasis is most aligned?

A. Maximize precision only  
B. Maximize recall for the fraud class (with acceptable operational cost)  
C. Maximize BLEU  
D. Maximize AUC only and ignore operations  

**Answer: B** — “Catch them all” language → **recall** emphasis (often paired with review workflows).

---

### Q7

Put these ML lifecycle steps in a typical **correct order** for a custom model deployment:

A. Monitor production performance  
B. Evaluate on a holdout set  
C. Train an initial model  
D. Deploy a model endpoint  

**Answer: C → B → D → A** — Train, evaluate, deploy, monitor.

---

## Domain 2 — GenAI fundamentals

### Q8

Which statement best describes **tokens** in LLM workloads?

A. Tokens are always full sentences.  
B. Tokens influence cost and context limits because models process text as token sequences.  
C. Tokens are only used during training, not inference.  
D. Tokens refer exclusively to API keys.  

**Answer: B**

---

### Q9

A company’s internal policies change **multiple times per day**. The assistant must answer using the **latest** policy text. Which adaptation strategy is most appropriate **initially**?

A. Pre-train a new foundation model on policy PDFs  
B. Retrieval Augmented Generation (RAG) with frequent index updates  
C. Lowering temperature to 0 for all answers  
D. Switching from text to audio modality  

**Answer: B** — Freshness + private docs → **RAG** refresh beats full retraining cycles for this exam narrative.

---

### Q10 **[MR]**

Which are common **limitations** of GenAI for enterprise assistants? (Select THREE.)

A. Hallucinations  
B. Potential nondeterminism  
C. Guaranteed perfect compliance without controls  
D. Possible prompt injection risks  
E. Always cheaper than all classical NLP systems at any scale  

**Answer: A, B, D** — C and E are false absolutes.

---

### Q11

Which AWS offering is best described as a **managed API and toolset** for multiple foundation models and knowledge bases?

A. Amazon Macie  
B. Amazon Bedrock  
C. AWS Artifact  
D. Amazon Inspector  

**Answer: B**

---

### Q12

A team wants **fast prototyping** of a simple GenAI UI for a workshop (not production). Which option most closely matches **PartyRock’s** positioning?

A. Long-term regulated production assistant  
B. Learning-oriented playground for quick GenAI app experiments  
C. VPC routing appliance  
D. Database vector index  

**Answer: B**

---

## Domain 3 — Foundation models

### Q13

A support bot must **strictly follow** an internal troubleshooting guide and avoid creative guesses. Which pair of controls is **most** exam-aligned?

A. High temperature + no grounding  
B. RAG over the guide + lower temperature + refusal behavior for missing context  
C. Fine-tune on Wikipedia + high temperature  
D. Batch inference only for chat users  

**Answer: B**

---

### Q14 **[MR]**

Which items are valid **inference parameter** effects? (Select TWO.)

A. Increasing temperature often increases randomness/diversity of outputs.  
B. Max output tokens caps the length/cost exposure of a completion.  
C. Temperature changes the S3 storage class automatically.  
D. Max tokens eliminates the need for guardrails.  

**Answer: A, B**

---

### Q15

Which AWS data services are explicitly listed in the exam guide as examples associated with **storing embeddings / vector patterns**?

A. Amazon OpenSearch Service  
B. Amazon Aurora  
C. Amazon RDS for PostgreSQL  
D. Amazon Neptune  
E. All of the above  

**Answer: E** — The official guide lists these as examples; know the **set**, not a single “only one.”

---

### Q16

A workflow must call APIs to create tickets, query a KB, and retry on failure. Which concept best describes this?

A. Batch ETL only  
B. Agentic orchestration  
C. S3 lifecycle policy  
D. Macie classification job  

**Answer: B**

---

### Q17

Which risk rises **most** when an FM agent is given **broad IAM permissions** to many enterprise APIs?

A. Improved safety through autonomy  
B. Data exfiltration or destructive actions via tool misuse  
C. Automatic regulatory compliance  
D. Guaranteed factual grounding  

**Answer: B**

---

### Q18

Which metric is most associated with **summarization** evaluation in exam narratives?

A. BLEU  
B. ROUGE  
C. BERTScore only for audio transcription  
D. CloudTrail events per second  

**Answer: B** — BLEU more translation-leaning; BERTScore is semantic similarity (also valid in some items—read the stem).

---

### Q19 **[MR]**

Which are **good practices** for prompt engineering in production? (Select TWO.)

A. Use vague instructions to let the model be creative in banking disclosures.  
B. Version and template prompts; iterate with evaluations.  
C. Log prompts containing secrets for debugging without controls.  
D. Tell the model to answer from context and specify behavior when context is insufficient.  

**Answer: B, D**

---

### Q20

What does **RLHF** primarily communicate in exam language?

A. Using reinforcement learning to replace GPUs with CPUs  
B. Aligning model outputs with human preferences/feedback  
C. Encrypting prompts with KMS  
D. Creating VPC subnets automatically  

**Answer: B**

---

## Domain 4 — Responsible AI

### Q21

A model’s accuracy is high overall, but errors concentrate on a non-English language cohort. What practice is most appropriate?

A. Stop measuring language-specific performance  
B. Subgroup evaluation and targeted data/process fixes  
C. Increase temperature for that cohort  
D. Delete audit logs to reduce bias findings  

**Answer: B**

---

### Q22

Which AWS service is most associated with **human review** of model predictions in production workflows?

A. Amazon A2I  
B. Amazon Polly  
C. AWS Budgets  
D. Amazon Translate  

**Answer: A**

---

### Q23

Which artifact best documents **intended use, limitations, and evaluation** for stakeholders?

A. CloudTrail event  
B. SageMaker Model Card  
C. S3 Glacier vault lock policy  
D. Amazon Lex bot alias  

**Answer: B**

---

### Q24 **[MR]**

Which tools pair well with **bias/explainability** vs **production drift** monitoring? (Select TWO.)

A. SageMaker Clarify for bias/explainability themes  
B. SageMaker Model Monitor for drift/quality monitoring  
C. AWS Artifact for prompt injection testing  
D. Macie for subnet routing  

**Answer: A, B**

---

## Domain 5 — Security & governance

### Q25

Which service provides **API call history** for accountability (“who invoked the model API”) **in AWS**?

A. AWS Config  
B. AWS CloudTrail  
C. Amazon Macie  
D. AWS Artifact  

**Answer: B**

---

### Q26

A security team needs **configuration change history** of AWS resources for compliance. Which service fits best?

A. CloudTrail  
B. AWS Config  
C. Amazon Textract  
D. Amazon Kendra  

**Answer: B** — Trail logs API activity; Config tracks **configuration state** over time.

---

### Q27

Where do you download **AWS compliance reports** (e.g., to satisfy vendor security questionnaires about AWS itself)?

A. AWS Artifact  
B. Amazon Bedrock Guardrails  
C. Amazon Polly  
D. AWS Budgets  

**Answer: A**

---

### Q28

Which service discovers **sensitive data** like PII in **S3** buckets?

A. Amazon Macie  
B. Amazon Rekognition  
C. AWS Audit Manager  
D. Amazon Lex  

**Answer: A**

---

### Q29 **[MR]**

Which controls reduce **prompt injection** impact in a customer-support assistant? (Select TWO.)

A. Treat user content as untrusted; separate system instructions; tool allowlists  
B. Publish admin IAM keys in the browser for easier debugging  
C. Apply guardrails and least-privilege tool permissions for agents  
D. Disable logging so attackers can’t read prompts  

**Answer: A, C** — B and D are anti-patterns.

---

### Q30

A company requires **private connectivity** from their VPC to AWS services without traversing the public internet. Which networking feature is most on-point?

A. Amazon Polly  
B. AWS PrivateLink  
C. Amazon Translate  
D. QuickSight SPICE only  

**Answer: B**

---

## Mixed scenarios (cross-domain)

### Q31

An app ingests uploaded **user documents** into a knowledge base consumed by an FM. Which combination is **most** comprehensive for exam-style “secure + responsible” design?

A. Guardrails + least privilege IAM + monitoring/logging + data validation of uploads  
B. Only increase model size  
C. Only use batch inference  
D. Disable encryption to improve latency  

**Answer: A**

---

### Q32

A team evaluates two summarization models. They report **ROUGE** scores improving, but agents still **mis-summarize** contract clauses dangerously. What is the exam’s intended lesson?

A. Technical metrics can improve while business/legal risk remains; add domain evaluation and controls  
B. ROUGE guarantees legal correctness  
C. Switch to batch inference to fix legal risk  
D. Use Macie for summarization scoring  

**Answer: A**

---

### Q33 **[MR]**

Which statements about **Amazon Bedrock Guardrails** are most accurate? (Select TWO.)

A. Guardrails can help enforce content policies for generative applications.  
B. Guardrails replaces the need for IAM least privilege.  
C. Guardrails may be part of a layered safety approach alongside secure app design.  
D. Guardrails automatically pre-trains foundation models from customer S3 without configuration.  

**Answer: A, C**

---

### Q34

Match the need to the **best** service (single choice each). Need: **enterprise search** across many connectors.

A. Amazon Kendra  
B. Amazon Fraud Detector  
C. AWS Cost Explorer  
D. Amazon Polly  

**Answer: A**

---

### Q35

Which option best explains **distillation**?

A. Compressing a teacher model’s behavior into a smaller student model for efficiency  
B. Encrypting embeddings with KMS only  
C. Translating audio to text  
D. Auditing IAM with Artifact  

**Answer: A**

---

### Q36 **[MR]**

Which activities are **out of scope** for the **target candidate** described in the official exam guide? (Select TWO.)

A. Developing or coding AI/ML models or algorithms  
B. Describing when RAG is appropriate versus fine-tuning at a conceptual level  
C. Implementing full security protocols as a hands-on security engineer expectation  
D. Recognizing CloudTrail’s role in auditing API activity  

**Answer: A, C** — Per exam guide “out of scope job tasks” list (wording may evolve—verify PDF).

---

## Answer summary table

| Q | Ans | Q | Ans |
|---|-----|---|-----|
| 1 | B | 19 | B,D |
| 2 | B,D | 20 | B |
| 3 | B | 21 | B |
| 4 | C | 22 | A |
| 5 | A,B,C | 23 | B |
| 6 | B | 24 | A,B |
| 7 | C,B,D,A | 25 | B |
| 8 | B | 26 | B |
| 9 | B | 27 | A |
|10 | A,B,D | 28 | A |
|11 | B | 29 | A,C |
|12 | B | 30 | B |
|13 | B | 31 | A |
|14 | A,B | 32 | A |
|15 | E | 33 | A,C |
|16 | B | 34 | A |
|17 | B | 35 | A |
|18 | B | 36 | A,C |

---

## Make your own variations (templates)

- Replace **modality** (audio→image) and re-choose services.  
- Swap **freshness** requirement to test RAG vs tuning.  
- Add **auditor** vs **developer** persona to steer CloudTrail vs Bedrock answers.

When you miss a question, copy it into `11-scenario-workbook.md` and rewrite the **correct reasoning** in your own words.
