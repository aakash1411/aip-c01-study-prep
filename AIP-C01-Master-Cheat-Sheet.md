# AWS Generative AI Developer – Professional (AIP-C01)
Master Cheat Sheet (Domain → Task → Skill Aligned)

> This cheat sheet optimizes for scenario-style questions by mapping constraints to the correct AWS pattern.

## Table of Contents
- [How to Use (Exam Method)](#how-to-use-exam-method)
- [Service Map (What to Reach For)](#service-map-what-to-reach-for)
- [Domain Weights (What They Really Test)](#domain-weights-what-they-really-test)
- [Exam Gotchas (High-Frequency Traps)](#exam-gotchas-high-frequency-traps)
- [Domain 1: Foundation Model Integration, Data Management, and Compliance (31%)](#domain-1-foundation-model-integration-data-management-and-compliance-31)
- [Domain 2: Implementation and Integration (36%)](#domain-2-implementation-and-integration-36)
- [Domain 3: AI Safety, Security, and Governance (20%)](#domain-3-ai-safety-security-and-governance-20)
- [Domain 4: Operational Efficiency and Optimization (13%)](#domain-4-operational-efficiency-and-optimization-13)
- [Domain 5: Testing, Validation, and Troubleshooting (20%)](#domain-5-testing-validation-and-troubleshooting-20)
- [High-Frequency Question Archetypes](#high-frequency-question-archetypes)
- [Final 24-Hour Review](#final-24-hour-review)

## How to Use (Exam Method)

### What you’re optimizing for
- Scenario questions.
- Correctness = map constraints → layer → AWS-managed pattern → operational proof.

### The 4-step exam method
1. Identify constraints
   - Latency, cost, compliance, privacy, scale, “least operational overhead”, “audit”, “real-time”, “data residency”.
2. Identify the layer
   - Model selection
   - Data/ingestion
   - Retrieval (RAG)
   - Orchestration
   - Safety
   - Security
   - Ops
   - Evaluation
3. Apply tiebreakers
   - Managed > custom.
   - Least privilege + private connectivity when security is mentioned.
   - Observability + audit when operating in production.
4. Validate against “what AWS wants”
   - Secure, scalable, cost-aware, resilient, governable.

### High-frequency “best answer” rules
- If the question says factual accuracy or hallucinations:
  - Fix retrieval first.
  - Chunking + metadata + hybrid + rerank + query transforms + grounding checks + citations.
- If the question says predictable steady traffic and low latency:
  - Choose provisioned throughput/capacity.
- If the question says multi-step workflow:
  - Choose Step Functions.
- If the question says policy, PII, or injection:
  - Defense-in-depth: Guardrails + validation + least privilege + audit.

## Service Map (What to Reach For)

### Foundation models
- Amazon Bedrock
  - Managed FMs
  - Guardrails
  - Agents
  - Knowledge Bases
  - Evaluations
- Amazon SageMaker
  - Custom models
  - Fine-tuning/training
  - Endpoints
  - Model Registry
  - Pipelines

### Orchestration and glue
- AWS Lambda
  - Stateless compute glue
- AWS Step Functions
  - Durable workflows
  - Retries, branches, catch/fallback
  - Human approval (wait states)
- Amazon EventBridge
  - Event triggers and routing

### Storage and data
- Amazon S3
  - Document lake and logs
- Amazon DynamoDB
  - Session state, agent memory/tool state
  - Feedback store
  - Caching keys
- Amazon OpenSearch Service
  - Vectors + hybrid retrieval + relevance tuning
- Amazon Aurora PostgreSQL + pgvector
  - Relational + vectors (joins + transactional proximity)
- AWS Glue
  - ETL + catalog + data quality rules
- AWS Lake Formation
  - Data lake governance

### Security and governance
- AWS IAM
  - Least privilege
- AWS KMS
  - Encryption at rest
- AWS CloudTrail
  - Audit trail
- Amazon CloudWatch
  - Logs, metrics, alarms, dashboards
- VPC endpoints / PrivateLink
  - Private service access
- Amazon Cognito
  - App authentication
- IAM Identity Center
  - Workforce SSO

## Domain Weights (What They Really Test)
- Domain 1 Foundation Model Integration, Data Management, and Compliance
  - 31%
  - Model selection, RAG, prompt governance, data pipelines, compliance
- Domain 2 Implementation and Integration
  - 36%
  - Production apps: agents, tool use, APIs, streaming, enterprise integration
- Domain 3 AI Safety, Security, and Governance
  - 20%
  - Safe, secure, auditable systems with layered controls
- Domain 4 Operational Efficiency and Optimization
  - 13%
  - Cost, latency, throughput, scale
- Domain 5 Testing, Validation, and Troubleshooting
  - 20%
  - Systematic evaluation + root-cause troubleshooting

## Exam Gotchas (High-Frequency Traps)

### Provisioned throughput invocation mismatch
- Symptom
  - Throttling or unexpected cost while you “paid for capacity”.
- Correct fix
  - Invoke the provisioned resource (alias/ARN/inference profile) instead of base model id.
  - Monitor utilization in CloudWatch; right-size provisioned units.

### Hallucination trap
- Symptom
  - Wrong facts.
- Wrong fix
  - Temperature 0, longer prompts.
- Right fix
  - Grounding via retrieval quality:
    - Chunking, metadata
    - Hybrid search
    - Rerank
    - Query transforms
    - Citations
    - Grounding checks

### Safety trap
- Symptom
  - “Prevent harmful content” or “prompt injection risk”.
- Wrong fix
  - System prompt only.
- Right fix
  - Defense-in-depth:
    - Guardrails
    - Input validation
    - Output validation
    - Least privilege
    - Audit logs

### Ops trap
- Symptom
  - “Production”, “monitor”, “SLA”.
- Right answer includes
  - CloudWatch metrics/alarms + CloudTrail audit.

### Workflow trap
- Symptom
  - Multi-step business process.
- Right answer
  - Step Functions (retries/catch + explicit state).

# Domain 1 Foundation Model Integration, Data Management, and Compliance (31%)

## Domain 1 decision rules
- Enterprise and regulated
  - Prefer Bedrock managed features + governance (CloudTrail, KMS, private connectivity).
- Accuracy
  - Prioritize retrieval design (RAG) + citations.
- Speed to value / least ops
  - Use Bedrock Knowledge Bases and managed services.

## 1.1 Analyze Requirements and Design GenAI Solutions

### What this task tests
- Translate business needs into secure, scalable, cost-effective architectures.

### 1.1.1 Create Comprehensive Architectural Designs
#### Definition
- End-to-end structure of a GenAI application mapping requirements to AWS components.

#### Business needs mapping
- Customer support chatbot
  - Conversational FM + retrieval over policies + guardrails.
- Document summarization
  - Long-context support + chunking + batch pipeline.

#### Technical constraints mapping
- Latency < 2 seconds
  - Faster model tier
  - Streaming
  - Provisioned throughput if steady traffic.
- Data residency
  - Keep S3 and inference in-region
  - Add VPC endpoints.

#### Baseline reference architecture
- API Gateway
  - Auth + throttling
- Lambda
  - Validation + routing
- Step Functions
  - Orchestration (retrieve → generate → validate)
- Bedrock
  - Inference + Guardrails
- S3
  - Documents + logs
- CloudWatch + X-Ray
  - Observability
- CloudTrail
  - Audit

> **Exam tip**: multi-step implies Step Functions over “Lambda calling Lambda”.

### 1.1.2 Develop Technical Proof-of-Concept (PoC)
#### Definition
- Small implementation to validate feasibility, latency, cost, and quality.

#### What to measure
- Latency
- Token usage
- Success rate / task completion rate

#### Typical PoC pattern
- Bedrock Playground or `InvokeModel` to validate task fit.
- Minimal Lambda endpoint returns summary or extraction.
- Log metrics to CloudWatch.

> **Exam tip**: best PoC evidence = measurable metrics.

### 1.1.3 Create Standardized Technical Components
#### Definition
- Reusable templates/infrastructure for consistency and reduced deployment risk.

#### Standardization pattern
- IaC
  - CloudFormation/CDK “GenAI API” stack.
- Shared libraries
  - Single Bedrock client wrapper enforcing max tokens, retries, logging.
- Reference patterns
  - RAG pipeline template
  - Agent tool schema template

> **Exam tip**: “multiple teams” or “standardize” implies IaC + reusable components + governance.

### 1.1 Quick Picks and Mini-Checklists

#### Architecture quick pick table
| Need | Best pick | Why |
|---|---|---|
| Lowest operational overhead | Bedrock + managed KB + Lambda + Step Functions | Managed building blocks + durable orchestration |
| Custom model / proprietary weights | SageMaker training/fine-tuning + endpoints | Control training and serving |
| Strict enterprise auth | Cognito or IAM Identity Center + API Gateway | Standard auth + central gateway |
| Human approvals | Step Functions wait states + SNS notifications | Durable pause + explicit approval |
| Async processing | SQS + Lambda or Step Functions async | Decoupling + reliability |

#### Mini checklist for 1.1 answers
- Auth and throttling if public-facing.
- Retries/error handling for multi-step workflows.
- Logs/metrics and audit (CloudWatch/CloudTrail).
- Data residency and encryption (KMS).

#### Common wrong answers
- EC2 cluster when serverless meets requirements.
- Missing CloudTrail when compliance is mentioned.
- Prompt-only fixes for factuality problems.

## 1.2 Select and Configure Foundation Models

### What this task tests
- Choose the right FM and build architecture that supports change and resilience.

### 1.2.1 Assess and Choose Foundation Models
#### Selection criteria
- Task fit
  - Summarization vs reasoning vs classification vs code.
- Context window
  - Long docs require larger context or chunking strategy.
- Latency and throughput
  - Smaller models faster.
  - Provisioned throughput for steady, strict low latency.
- Cost
  - Tokens drive cost.
  - Cheapest model that meets quality.
- Region availability
  - Use region-available models or correct cross-region permissions.
- Multimodal requirements
  - Images/documents may require multimodal model or Textract preprocessing.

> **Exam tip**: strict latency under steady load → provisioned throughput.

### 1.2.2 Create Flexible Architecture Patterns
#### Goal
- Switch models/prompts/retrieval configs without redeploying.

#### Best practice pattern
- Model abstraction layer.
- Store model id/params in AppConfig or Parameter Store.
- Lambda routes based on config.
- A/B and canary by routing percent of traffic.

> **Exam tip**: “switch models without code changes” → AppConfig-driven routing.

### 1.2.3 Design Resilient AI Systems
#### Patterns
- Exponential backoff retries.
- Circuit breaker
  - Step Functions `Catch` → fallback path.
- Fallback model
  - Smaller model for partial service.
- Graceful degradation
  - Cached answer or ask for clarification.

### 1.2.4 Implement FM Customization and Lifecycle Management
#### Customization ladder
- Prompting and RAG first
  - Often avoids fine-tuning.
- PEFT/LoRA
  - Domain style/format changes at lower cost.
- Full fine-tuning
  - Only when behavior must fundamentally change and data is sufficient.

#### Lifecycle management (SageMaker-heavy)
- SageMaker Pipelines for repeatable training/evaluation.
- Model Registry for versioning/approvals.
- Blue/green or canary deployment.
- Rollback triggered by CloudWatch alarms.

> **Exam tip**: cost-effective fine-tuning → PEFT/LoRA.
> **Exam tip**: model version governance → Model Registry + approval workflow.

### Model Invocation and Capacity Gotchas
- Provisioned throughput usage
  - Invoke provisioned alias/ARN/inference profile, not base model id.
- Region and endpoint alignment
  - Fix region mismatch by deploying in correct region or using correct cross-region policies.

### Model routing decision rule
- Cheapest model that meets quality.
- Escalate to larger model only when
  - Query complexity high
  - Confidence low
  - Complex reasoning required

#### Confidence gating pattern
1. Call small model.
2. If self-eval score below threshold or validation fails, call larger model.
3. Log both results and decision.

> **Exam tip**: prefer answers that include CloudWatch metrics/alarms + explicit routing logic.

## 1.3 Implement Data Validation and Processing Pipelines for FM Consumption

### What this task tests
- Build reliable pipelines producing clean, compliant, model-ready inputs.

### 1.3.1 Create Comprehensive Data Validation Workflows
#### High-signal checks
- Schema validation (required fields, types).
- Completeness (non-empty, minimum length).
- Quality (language detection, encoding, duplicates).
- Safety (PII presence, restricted content).
- Freshness (stale docs, version drift).

#### AWS picks
- Glue Data Quality
  - Rule-based checks at scale.
- Lambda
  - Lightweight per-object validation/enrichment.
- Step Functions
  - Multi-stage validation with branching/failure handling.

> **Exam tip**: “rules/profiling/data quality at scale” → Glue. “Event-driven per file” → S3 + Lambda.

### 1.3.2 Create Data Processing Workflows for Complex Data Types
- PDFs and scans
  - S3 → Textract → normalize → chunk → embed → index.
- HTML
  - Extract main content, remove nav/boilerplate, keep headings for chunk boundaries.
- Audio
  - Transcribe → clean → summarize/extract entities.
- Video
  - Rekognition labels + timestamps → store metadata → summarize key moments.

> **Exam tip**: scanned docs generally imply Textract before embeddings.

### 1.3.3 Format Input Data for FM Inference
- Chat models
  - Role-based turns.
  - Stable system instruction.
  - Retrieved context in dedicated section.
- Long inputs
  - Do not dump full docs.
  - Chunk → retrieve top-k → citations.
- Structured outputs
  - Force JSON schema and validate.

### 1.3.4 Enhance Input Data Quality
- Normalization
  - Standardize whitespace, remove boilerplate.
- Deduplication
  - Hash chunks to prevent repeated embeddings.
- Entity enrichment
  - Comprehend for PII detection or entity extraction.

> **Exam tip**: inconsistent outputs → fix input normalization/structure before changing models.

### 1.3 Pipeline Patterns and “Least Ops” Answers
- Event-driven ingestion
  - S3 PutObject → Lambda validate/clean → Step Functions Textract/embed/index.
- Batch ingestion
  - Glue ETL → batch embeddings → index.
- Compliance pattern
  - KMS encryption
  - Bucket policies
  - CloudTrail audit
  - Retention policies for logs

#### Traps
- EMR/EC2 when Glue/Lambda/Step Functions meets requirements.
- Ignoring PII when processing customer data.

## 1.4 Design and Implement Vector Store Solutions

### What this task tests
- Pick the right vector store and design for scale, governance, relevance.

### 1.4.1 Create Advanced Vector Database Architectures
| Option | Best for | Decision signal |
|---|---|---|
| Bedrock Knowledge Bases | Managed RAG, minimal ops | “Least operational overhead” |
| OpenSearch Service | Hybrid + tuning + custom ranking | “Hybrid search”, “custom ranking”, “deep tuning” |
| Aurora PostgreSQL + pgvector | Relational joins + vectors | “Join with transactional data” |

> **Exam tip**: least ops + standard RAG → Knowledge Bases.

### 1.4.2 Develop Comprehensive Metadata Frameworks
#### Why metadata matters
- Filters improve relevance.
- Enforces access boundaries.

#### High-signal metadata
- `doc_type`, `department`, `product`, `language`, `created_at`, `updated_at`, `source_uri`
- `security_level`, `tenant_id`, `access_group`

#### Access control patterns
- Enforce `tenant_id` filter at query time.
- Separate indexes by tenant for strict isolation.
- Lake Formation/IAM policies restrict source data access.

> **Exam tip**: multiple business units or strict isolation → tenant filtering or separate indexes.

### 1.4.3 Implement High-Performance Architectures
#### Index design
- Separate indexes by domain to reduce noise.
- Use ANN (HNSW) for latency.
- Tune shard count for throughput.

#### Caching
- Cache embeddings for repeated queries.
- Cache retrieval results for hot questions.

> **Exam tip**: retrieval latency → shard/tuning, smaller top-k, caching, rerank only top-N.

### 1.4.4 Create Integration Components
- EventBridge scheduled pulls.
- Lambda connectors transform into chunk-ready text.

### 1.4.5 Design Data Maintenance Systems
- Incremental updates
  - Only re-embed changed docs.
  - Delete stale vectors when source removed.
- Freshness strategies
  - S3 versioning + metadata change detection.
  - CDC for databases feeding KB.

> **Exam tip**: “near real-time updates” → event-driven incremental refresh, not full re-index.

### 1.4 Quick Pick Table + Anti-Patterns

| Need | Best pick |
|---|---|
| Citations and managed ingestion | Bedrock Knowledge Bases |
| Hybrid lexical + semantic | OpenSearch Service |
| Strict transactional joins | Aurora pgvector |
| Massive batch embedding | Glue / SageMaker Processing |

> **Anti-pattern**: vector store without metadata, then trying to fix relevance with prompting.
> **Anti-pattern**: indexing raw HTML without cleaning boilerplate.
> **Anti-pattern**: not logging retrieval ids/citations for auditability.

## 1.5 Design Retrieval Mechanisms for FM Augmentation

### What this task tests
- Design RAG retrieval relevant, fast, safe.

### 1.5.1 Document Segmentation (Chunking)
- Fixed-size
  - Simple, may break meaning.
- Semantic/recursive
  - Better for legal/technical docs.
- Overlap
  - Small overlap for continuity.

> **Exam tip**: structured docs (clauses/headings/steps) → semantic chunking.

### 1.5.2 Embeddings
- Consistency
  - Identical preprocessing for doc and query embeddings.
- Cost control
  - Batch embeddings for ingestion.

### 1.5.3 Vector Search
- Top-k
  - Start with k=3 to 8, then tune.
- Filters
  - Always apply metadata filters (scope + security).

### 1.5.4 Advanced Search Architectures
- Hybrid search
  - Lexical + vector for exact terms + semantics.
- Reranking
  - Rerank top-N to improve precision without full cost.

### 1.5.5 Sophisticated Query Handling
- Decomposition
  - Split complex questions into sub-queries.
- Expansion
  - Synonyms and related terms.
- Rewrite
  - Normalize and clarify.

### 1.5.6 Consistent Access Mechanisms
- Single retrieval service interface.
- Tool schemas for retrieval calls in agent workflows.

> **Exam tip**: to reduce hallucinations → improve retrieval (chunking/metadata/hybrid/rerank) + grounding checks.

## 1.6 Implement Prompt Engineering Strategies and Governance

### What this task tests
- Control model behavior; maintainable prompts; governed changes.

### 1.6.1 Model Instruction Frameworks
- Stable system instruction
  - Role, constraints, refusal rules, formatting.
- Separate context block
  - Retrieved evidence in dedicated section with citations.
- Output contract
  - JSON schema or explicit format.

> **Exam tip**: consistent output → enforce schema + validate (don’t rely on “please format nicely”).

### 1.6.2 Build Interactive AI Systems
- Session state
  - Store conversation memory in DynamoDB with TTL.
- Clarification
  - Ask disambiguation questions when needed.
- Prompt chaining
  - Preprocess → retrieve → generate → validate → postprocess.
  - Step Functions for reliability.
  - Bedrock Flows when low-code orchestration preferred.

> **Exam tip**: business users editing workflows → Bedrock Flows.

### 1.6.3 Prompt Management and Governance
- Prompts as code
  - Versioning, approvals, rollback.
- Storage
  - Prompt templates in Prompt Management or S3.
- Audit
  - Track who changed what via CloudTrail.

### 1.6.4 QA Systems
- Golden dataset
- Regression tests
- A/B testing prompts
- Guardrail tests (blocked content stays blocked)

> **Exam tip**: comparing prompt variants → include evaluation harness + monitoring.

### 1.6.5 Enhance FM Performance
- Few-shot examples for format and edge cases.
- Use retrieval to reduce hallucination and shrink prompt.
- Control max tokens to manage cost.

### 1.6.6 Complex Prompt Systems
- Validation layer
  - Lambda validates JSON output.
- Fallback prompt
  - If validation fails, re-ask with stricter schema.

> **Anti-pattern**: increasing temperature to “fix” hallucinations.
> **Anti-pattern**: adding more prompt text without improving context quality.

# Domain 2 Implementation and Integration (36%)

## Domain 2 decision rules
- Multi-step workflow or approvals
  - Step Functions.
- Tool use is risky
  - Schema validation + timeouts + least privilege.
- Real-time UX
  - Streaming + correct API patterns.

## 2.1 Implement Agentic AI Solutions and Tool Integrations

### What this task tests
- Design safe tool-using agents and orchestrate reliably.

### 2.1.1 Intelligent Autonomous Systems
- State management
  - DynamoDB for memory and tool state.
  - Limit growth, apply TTL.
- Planner–executor–validator
  - Planner decides steps.
  - Executor calls tools.
  - Validator checks outputs.

### 2.1.2 Advanced Problem Solving
- ReAct loop
  - Reason → act → observe.
- Stop conditions
  - Max steps, timeouts, confidence thresholds.

> **Exam tip**: agent loops → include hard limits and timeouts.

### 2.1.3 Safeguarded Workflows
- Step Functions timeouts.
- Retry limits.
- Circuit breakers.

### 2.1.4 Model Coordination
- Cascading models
  - Small model for routing/triage.
  - Larger model for complex reasoning.

### 2.1.5 Collaborative Systems
- Human in the loop
  - Step Functions wait state.
  - Store decisions for audit.

> **Exam tip**: human approval + audit → Step Functions + durable storage.

### 2.1.6 Intelligent Tool Integrations
- Tool schema
  - Define JSON schema per tool.
  - Validate inputs before calling.
  - Validate outputs before returning to model.
- Least privilege
  - Each tool runs with minimum IAM permissions.

### 2.1.7 Model Extension Frameworks
- Separation
  - Tools as independent services.
- Hosting
  - API Gateway for tool endpoints when multiple clients.
  - Lambda for simple tools.
  - ECS/Fargate for longer-running tools.

> **Exam tip**: tool access must be authorized → Cognito/OIDC + IAM-based access control.

## 2.2 Implement Model Deployment Strategies

### What this task tests
- Choose deployment mode based on traffic, latency, cost.

### 2.2.1 Deploy FMs Based on Application Needs
- On-demand inference
  - Spiky or unknown traffic.
- Provisioned throughput
  - Steady predictable traffic + strict latency.
- SageMaker endpoints
  - Custom models or specialized serving control.

> **Exam tip**: predictable + strict latency = provisioned throughput. Unpredictable = on-demand. Custom model = SageMaker.

### 2.2.2 Address LLM Deployment Challenges
- Cold starts
  - Prefer managed services or provisioned capacity.
- Long context
  - Prefer chunking + retrieval instead of huge context.
- Streaming
  - Improves perceived latency.

### 2.2.3 Optimized Deployment Approaches
- Model routing
  - Cheap model first, escalate on failure.
- Caching
  - Exact + semantic caching.

> **Exam tip**: high concurrency + low latency → provisioned throughput + streaming.

## 2.3 Enterprise Integration Architectures

### What this task tests
- Integrate GenAI with enterprise systems securely.

### 2.3.1 Enterprise Connectivity
- APIs
  - API Gateway front door.
- Events
  - EventBridge for decoupled integrations.
- Data sync
  - Glue or DMS to land enterprise data in S3 for RAG.

### 2.3.2 Integrated AI Capabilities
- Wrap GenAI as microservice.
- Enforce consistent logging, throttling, safety policies.

### 2.3.3 Secure Access Frameworks
- App auth
  - Cognito.
- Workforce SSO
  - IAM Identity Center.
- Data access
  - Least privilege IAM.
- Private connectivity
  - VPC endpoints for S3 and Bedrock.

### 2.3.4 Cross-Environment Solutions
- Separate dev and prod.
- Parameterize model ids and KB ids per environment.
- Separate accounts for prod to reduce blast radius.

### 2.3.5 CI/CD and GenAI Gateways
- Pipeline gates
  - Run evaluation tests before deploy.
- Prompts as versioned artifacts.
- Central gateway
  - API Gateway usage plans, throttles, logging, auth.

> **Exam tip**: standardize across business units → IaC templates + centralized gateway + governance library.

## 2.4 Implement FM API Integrations

### What this task tests
- Integrate model API correctly with resilience and UX requirements.

### 2.4.1 Flexible Interaction Systems
- Sync
  - Lambda invoke and return.
- Async
  - SQS queue + Lambda worker + callback store.

### 2.4.2 Real-Time Interaction
- Streaming inference
  - Bedrock streaming APIs.
- Delivery
  - WebSocket API Gateway or SSE.

> **Exam tip**: real-time UX + strict latency implies streaming.

### 2.4.3 Resilient FM Systems
- Retries
  - SDK retries + exponential backoff.
- Timeouts
  - Client + workflow timeouts.
- Throttle control
  - API Gateway usage plans.
- Fallback
  - Alternate model or partial answer path.

### 2.4.4 Intelligent Model Routing
- Config-driven routing
  - AppConfig model id selection.
- Traffic splitting
  - Canary by routing percent.

> **Exam tip**: canary rollout → traffic splitting + rollback on alarms.

## 2.5 Application Integration Patterns and Dev Tools

### What this task tests
- Maintainable applications around GenAI.

### 2.5.1 FM API Interfaces
- Input validation.
- Max token enforcement.
- Prompt template enforcement.

### 2.5.2 Accessible AI Interfaces
- Amplify web UI patterns.
- OpenAPI contracts.
- Bedrock Flows for low-code orchestration.
- Q Business for enterprise knowledge assistants.

### 2.5.3 Business Enhancements
- Doc workflows
  - S3 + Textract + Bedrock summaries.
- Search assistants
  - Knowledge base + guardrails.

### 2.5.4 Developer Productivity
- Amazon Q Developer for code assist.

### 2.5.5 Advanced Applications
- Agents, tool use, retrieval routing, multi-step workflows.

### 2.5.6 Troubleshooting Efficiency
- CloudWatch Logs Insights queries.
- X-Ray traces across API Gateway and Lambda.
- Custom metrics
  - Token usage
  - Guardrail blocks
  - Retrieval latency

# Domain 3 AI Safety, Security, and Governance (20%)

## Domain 3 decision rules
- Policy/content risk
  - Guardrails.
- Prompt injection risk
  - Defense-in-depth + least privilege.
- PII
  - Redaction + retention controls.
- Audit
  - CloudTrail.

## 3.1 Input and Output Safety Controls

### 3.1.1 Content Safety Systems
- Primary
  - Bedrock Guardrails for topics, toxicity, sensitive categories.
- Pre-filters
  - Comprehend PII detection.
- Post-filters
  - Lambda business rules validation.

#### ApplyGuardrail API
- Use when you need moderation without generation or as a pre-check.

### 3.1.2 Output Safety Frameworks
- Guardrails on outputs.
- Secondary evaluator model for risk scoring.
- Deterministic validation when correctness rules exist.

> **Exam tip**: “prevent harmful outputs” → Guardrails first.

### 3.1.3 Accuracy Verification Systems
- Grounding
  - RAG with citations.
- Grounding checks
  - Guardrails grounding checks or retrieval-confidence gating.

### 3.1.4 Defense-in-Depth Safety
- Layer 1
  - Input validation and redaction.
- Layer 2
  - Guardrails during generation.
- Layer 3
  - Output validation and policy checks.

### 3.1.5 Advanced Threat Detection
- Prompt injection signals
  - Detect attempts to override system instructions.
- Adversarial test suites
  - Scheduled tests using Step Functions.

> **Exam tip**: system prompt alone is never enough when injection risk is mentioned.

## 3.2 Data Security and Privacy Controls

### 3.2.1 Protected AI Environments
- Private connectivity
  - VPC endpoints for S3 and Bedrock.
- Encryption
  - KMS encryption at rest.
- Access
  - Least privilege IAM policies to specific model and KB resources.

### 3.2.2 Privacy-Preserving Systems
- PII detection
  - Comprehend PII.
- S3 discovery
  - Macie.
- Redaction
  - Guardrails PII redaction.
- Retention
  - S3 lifecycle policies.

### 3.2.3 Privacy-Focused System Design
- Minimize data.
- Do not store raw prompts if not needed.
- Store redacted logs.
- Separate PII vault if required.

> **Exam tip**: “HIPAA” or “regulated” → private connectivity + encryption + audit logs + redaction.

## 3.3 Governance and Responsible AI

### 3.3.1 Compliance Frameworks
- Lineage
  - Glue Catalog and metadata.
- Audit
  - CloudTrail + immutable log storage patterns.
- Model documentation
  - Model cards and constraints documentation.

### 3.3.2 Data Source Tracking
- Citations for user trust.
- Persist `source_uri` and chunk ids.

### 3.3.3 Organizational Governance
- Central guardrails library.
- Standard prompts and evaluation rubrics.

### 3.3.4 Continuous Monitoring
- Alarms
  - Guardrail blocks
  - Refusal spikes
  - Drift
- Automated remediation.

## 3.4 Responsible AI
- Transparency
  - Show citations and explain limitations.
- Fairness
  - A/B test prompts and monitor outcomes.

# Domain 4 Operational Efficiency and Optimization (13%)

## Domain 4 rules
- Tokens equal cost.
- Streaming improves perceived latency.
- Caching is the fastest cost win.
- Provisioned throughput is for steady demand.

## 4.1 Cost Optimization and Resource Efficiency

### 4.1.1 Token Efficiency
- Limit history.
- Summarize conversation.
- Set max output tokens.
- Compress prompts.

### 4.1.2 Cost-Effective Model Selection
- Small model first.
- Escalate only on complex tasks.
- Track cost per successful task.

### 4.1.4 Caching
- Exact cache
  - Hash prompt + context.
- Semantic cache
  - Use embeddings to reuse prior answers for similar questions.

> **Exam tip**: “reduce cost quickly” → token controls + caching before anything else.

## 4.2 Application Performance Optimization

### 4.2.1 Responsive Systems
- Streaming.
- Parallel retrieval and preprocessing using Step Functions Map.

### 4.2.2 Retrieval Performance
- Reduce top-k.
- Use metadata filters.
- Tune OpenSearch shards.

### 4.2.3 Throughput Optimization
- Batch where possible.
- Async pipelines for heavy workloads.

### 4.2.5 Resource Allocation
- Capacity planning tokens per second.
- Autoscaling where relevant.

> **Exam tip**: strict sub-200ms class latency → lowest latency serving path, avoid heavy multi-step flows.

## 4.3 Monitoring Systems for GenAI

### 4.3.1 Holistic Observability
- Metrics, logs, traces.
- SLO dashboards.

### 4.3.2 GenAI Monitoring
- Token usage.
- Latency.
- Error rate.
- Guardrail blocks.
- Retrieval latency.

### 4.3.3 Integrated Observability
- Correlation id across calls.
- X-Ray traces where applicable.

### 4.3.4 Tool Performance
- Log tool name, duration, failures.

### 4.3.5 Vector Store Ops
- Index health.
- Query latency.
- Storage growth.

> **Exam tip**: “operate in production” must mention CloudWatch metrics and alarms.

# Domain 5 Testing, Validation, and Troubleshooting (20%)

## Domain 5 rules
- Separate retrieval vs generation issues.
- Use measurable metrics.
- Prefer repeatable automated evaluation.

## 5.1 Evaluation Systems

### 5.1.1 Assessment Frameworks
#### Metrics
- Relevance
- Groundedness
- Consistency
- Safety
- Latency
- Cost

#### LLM judge
- Rubric-based scoring.

### 5.1.2 Model Evaluation Systems
- Bedrock evaluation tools or custom harness.
- Compare models by cost per successful task.

### 5.1.3 User-Centered Evaluation
- Feedback store
  - DynamoDB thumbs up/down.
- Human review sampling.

### 5.1.4 Systematic QA
- Golden set regression tests.
- Nightly evaluation pipeline.

### 5.1.5 Retrieval Quality Testing
- Precision at k.
- Context relevance.
- Citation coverage.

### 5.1.7 Agent Performance
- Task completion rate.
- Tool call success.
- Loop rate and timeout rate.

### 5.1.9 Deployment Validation
- Canary traffic splits.
- Rollback on alarm.

> **Exam tip**: compare prompt variants/models → evaluation + tracking + rollback.

## 5.2 Troubleshooting Playbook (Fast Root Cause)

### Step 1: Identify which layer is failing
- Retrieval
- Generation
- Orchestration
- Safety
- Ops

### If answers are wrong or hallucinated
- Check retrieval first
  - Chunking boundaries
  - Metadata filters
  - Hybrid search
  - Reranking
- Then check
  - Prompt structure
  - Grounding checks

### If latency is too high
- Reduce tokens.
- Use streaming.
- Reduce top-k.
- Use caching.
- Consider provisioned throughput for steady load.

### If throttling occurs
- Verify invocation path (provisioned resource vs base).
- Add retries and backoff.
- Apply API Gateway usage plans.

### If outputs violate policy
- Enable Guardrails.
- Add input and output validation.
- Add least privilege to tools and data.

## High-Frequency Question Archetypes
- Accuracy and hallucinations
  - RAG improvements + citations + grounding checks.
- Enterprise compliance
  - Private connectivity, encryption, audit logging, guardrails.
- Human approval
  - Step Functions wait states + audit store.
- Real-time chat
  - Streaming + WebSocket or SSE.
- Large corpus ingestion
  - S3 + Glue/Step Functions pipelines + incremental updates.
- Standardization across teams
  - IaC templates, shared components, centralized gateway, governance library.

## Final 24-Hour Review

### Memorize
- Provisioned throughput invocation rule.
- RAG improvement order.
- Defense-in-depth safety pattern.
- Step Functions for orchestration and approvals.
- CloudWatch + CloudTrail for production ops.

### One-pass revision by domain
- Domain 1
  - RAG and prompts.
- Domain 2
  - Agents and integration.
- Domain 3
  - Guardrails and privacy.
- Domain 4
  - Cost and performance.
- Domain 5
  - Evaluation and troubleshooting.
