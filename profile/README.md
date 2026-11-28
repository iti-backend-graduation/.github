# Banque Misr Internal Banking Operations Copilot

A Java backend capstone that demonstrates a document-grounded AI copilot and a supervisor-controlled service-request workflow. It is a **training simulation**: it uses synthetic data and does not connect to Banque Misr systems or perform real banking transactions.

[Source repository](https://github.com/iti-backend-graduation/graduation-project) · [API examples](https://github.com/iti-backend-graduation/graduation-project/tree/main/copilot/postman) · [Evaluation report](https://github.com/iti-backend-graduation/graduation-project/blob/main/copilot/eval/report.md)

## What it does

- Answers employee questions using approved Markdown and PDF documents, with source citations.
- Refuses unsupported questions and asks for clarification when evidence is ambiguous.
- Uses hybrid semantic and keyword retrieval, then checks generated answers against cited evidence.
- Prepares simulated service requests for employee submission; supervisors can approve, reject with a reason, or edit and approve.
- Records request history, approval decisions, simulated execution outcomes, correlation IDs, and AI token usage.
- Enforces authentication, role permissions, request ownership, and approval gates on the server.

## Implementation

The project is a **modular Spring Boot monolith**: one application and deployment, organized into identity, knowledge ingestion, retrieval, copilot agents, service requests, approvals, and audit modules.

| Area | Implementation |
|---|---|
| Language and framework | Java 21, Spring Boot 4.1.2, Spring MVC |
| Data | PostgreSQL 16, pgvector, Spring Data JPA, Flyway |
| AI | Spring AI 2.0.2 with Google Gemini chat and embeddings |
| Security | Spring Security, JWT authentication, role-based authorization |
| Quality and operations | Maven Wrapper, JUnit 5, Mockito, Testcontainers, Docker Compose, Spring Boot Actuator |

Retrieval combines pgvector cosine similarity with PostgreSQL full-text search using Reciprocal Rank Fusion. The copilot uses typed retrieval and policy-check agents; service-request preparation cannot submit, approve, or execute requests. The approval workflow supports duplicate-execution protection and an auditable lifecycle:

```text
DRAFT -> PENDING_APPROVAL -> APPROVED -> EXECUTED
                       \-> REJECTED
```

## Corpus and evaluation

The synthetic knowledge base contains **16 documents** (15 Markdown and 1 PDF). Because Markdown has no fixed page count, a checked-in script renders it with a documented Chrome print layout: **75 rendered Markdown pages + 1 PDF page = 76 pages**.

The latest recorded real-Gemini evaluation (28 November 2026) exercised 21 copilot cases:

| Measure | Result |
|---|---:|
| Retrieval Hit@1 / Hit@5 | 12/13 / 13/13 |
| Expected answers | 13/13 |
| Correct refusals / clarifications | 7/7 / 1/1 |
| Expected-source citations / valid citations | 13/13 / 13/13 |
| Grounded answers (Gemini judge) | 13/13 |
| Separate clarification probe | 12/12 outcomes across two runs |

These are results from the documented evaluation runs, not a guarantee of identical future model output. The live evaluation requires Docker and a locally configured Gemini API key. Request authorization, rejection, edit-and-approve, and duplicate-execution behavior is covered separately by database-backed workflow integration tests.

## Run locally

Requirements: Java 21 and Docker Compose. From the repository:

```powershell
cd copilot
Copy-Item .env.example .env
# Set JWT_SECRET (at least 32 characters) and GEMINI_API_KEY in .env.
docker compose up --build -d
Invoke-RestMethod http://localhost:8080/actuator/health/readiness
```

Stop the services with `docker compose down`. To run the application directly, start PostgreSQL with `docker compose up -d db`, then run `.\mvnw.cmd spring-boot:run` on Windows or `./mvnw spring-boot:run` on macOS/Linux. Run the default test suite with `.\mvnw.cmd test` or `./mvnw test`.

The Postman collection includes 44 requests for authentication, document ingestion, copilot answers, service requests, approvals, and operations. Configure the local document paths in Postman before running upload requests.

For corpus measurement, run `python eval/render_markdown_corpus.py` from `copilot/`. For live Gemini evaluation commands and detailed results, see the [evaluation report](https://github.com/iti-backend-graduation/graduation-project/blob/main/copilot/eval/report.md).

## Scope and limitations

This repository is an educational example, **not a production banking system**. It uses synthetic training data and simulated execution. A real deployment would require independently designed identity and access management, secrets handling, network controls, operational monitoring, and security review. Do not use real customer data or commit secrets.
