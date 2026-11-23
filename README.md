# CodeAI Adaptive Learning Engine

**An AI tutor that gives every student in a coding class their own path to mastery, so teachers don't have to differentiate by hand.**

Built for **Breaking Barriers 2026 (AWS)**. Full-stack and fully deployed on AWS during the event, with a Bedrock AgentCore tutor agent, Guardrails-based safety, and a teacher dashboard.

![AWS](https://img.shields.io/badge/AWS-Bedrock%20%7C%20AgentCore%20%7C%20CDK-FF9900?logo=amazonaws&logoColor=white)
![Rails](https://img.shields.io/badge/Rails%207.1-API-CC0000?logo=rubyonrails&logoColor=white)
![React](https://img.shields.io/badge/React%2018-MUI%207%20%2B%20TS-61DAFB?logo=react&logoColor=black)
![Python](https://img.shields.io/badge/Python-Strands%20Agent-3776AB?logo=python&logoColor=white)
![Postgres](https://img.shields.io/badge/Aurora-PostgreSQL%20%2B%20pgvector-4169E1?logo=postgresql&logoColor=white)

---

## The problem

Every classroom has struggling, on-pace and advanced students at once, and teachers can't personalize for all of them in real time. 84% of high schoolers use AI, but only 16% learn about it in school.

## What it does

1. **Places** each student with a short diagnostic, one placement per concept (CSTA-aligned, Stage 0–3).
2. **Builds a roadmap** that is guaranteed to reach "Meeting" (Stage 2) on every required concept.
3. **Validates** each submission against the rubric using deterministic probes plus a Bedrock rubric evaluation.
4. **Routes** the student to the next authored level. Rules pick the allowed options and the AI chooses among them, so every decision can be explained to a teacher.
5. **Coaches** with **Bit**, an AI tutor agent that gives hints without handing over answers.
6. **Keeps scores backstage.** Students only see coaching and progress. Teachers see stages, evidence and each student's path.

## Highlights

- **Agentic AI tutor on Amazon Bedrock AgentCore Runtime.** A Strands agent with curriculum tools, Cognito JWT inbound auth, and ADOT tracing in AgentCore Observability.
- **Safety first.** Content filtering runs on student input and model output and fails closed (Bedrock Guardrails + PII policy). Every check goes to an audit log that teachers can see, and no student text is stored in it.
- **LLM-as-judge quality gate.** AI-generated practice is filtered, scored against a quality rubric, and falls back to human-approved content. AI-assisted authoring checks that quoted provenance actually appears in the source.
- **RAG with a Bedrock Knowledge Base** on Aurora pgvector (Titan v2 embeddings), so no always-on OpenSearch bill.
- **Graceful degradation.** A model abstraction with a fallback model, then authored hints, then a non-adaptive path if Bedrock is down.
- **Scale-to-zero, NAT-free infrastructure.** Lambda (Rails via Lamby), Aurora Serverless v2 at 0 ACU with the Data API, and private S3 behind CloudFront OAC, with KMS everywhere. Idle cost is about $0.
- **Infrastructure as code + keyless CI/CD.** A single AWS CDK (TypeScript) stack, deployed by GitHub Actions through OIDC with a least-privilege role scoped to `main`.
- **Teacher tools.** Class dashboard, side-by-side student paths, evidence with rubric output, insights, assignments that work with the adaptive engine, a safety report, and a content review queue.

## Architecture

```mermaid
flowchart LR
  B[Browser] --> CF[CloudFront] --> SPA[React SPA · private S3]
  B -->|Cognito JWT| API[Rails API · Lambda]
  API --> ENG[Diagnostic · Roadmap · Validator · Router]
  ENG --> GR[Bedrock Guardrails] --> BR[Bedrock models]
  API --> BIT[Bit tutor · AgentCore Runtime]
  BIT --> KB[Bedrock Knowledge Base]
  API --> DB[(Aurora Serverless v2 · Data API)]
  KB --> DB
```

## Repo layout

| Path | What |
|---|---|
| [`web/`](web) | React 18 + MUI 7 + TypeScript (Vite): student lesson and teacher dashboard |
| [`api/`](api) | Rails 7.1 API: adaptive engine, validator, routing, safety, authoring |
| [`agent/`](agent) | Bit tutor: Python Strands agent on Bedrock AgentCore |
| [`infra/`](infra) | AWS CDK v2 stack: Cognito, Aurora, Lambda, S3/CloudFront, Bedrock, KB |
| [`scripts/`](scripts) | Deploy, demo seeding, benchmark, agent tracing |
| [`BRD`](BRD-CodeAI-Adaptive-Learning-Engine-MVP.md) / [`Design`](DESIGN-CodeAI-Adaptive-Learning-Engine-MVP.md) | Business requirements and technical design docs |

## Run locally

```bash
# Frontend with an in-browser mock API (no AWS needed)
cd web && npm install && npm run dev        # http://localhost:5173

# API (Docker): see api/README.md
# Deploy everything to AWS: see infra/README.md and scripts/deploy-all.sh
```

## Team

Built by **Demirhan Celik** with Tanushree Saraf and the workshop team at Breaking Barriers 2026.
