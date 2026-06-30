# Terrabase Assessment Video Script

This file is a simple 5 to 7 minute speaking script for presenting the project to a hiring manager.

## 1. Opening Introduction

Hello, my name is Praveen Sanpada.

I am a Software Development Specialist with 4+ years of experience in backend engineering, AI systems, scalable APIs, and cloud-native applications.

My main areas of work are Python, FastAPI, Node.js, React, databases, LLM systems, RAG pipelines, vector search, and production-grade backend systems.

Currently, I work as a Senior Software Engineer at Vinfotech, where I build AI-driven microservices, RAG systems, real-time ML workflows, computer vision pipelines, and scalable backend platforms.

Before that, I worked at Magnet Brains and Auriga IT, where I built backend services, full-stack applications, REST APIs, data pipelines, and automation systems.

I am also pursuing my M.Tech in Artificial Intelligence and Data Science from IIT Patna, which helps me combine software engineering with AI and machine learning concepts.

In this video, I will walk through my Terrabase backend assessment project: **AI Usage Metering and Quota Service**.

I will explain the product idea, backend architecture, quota system, usage metering logic, provider abstraction, failure handling, concurrency-safe quota checks, and then I will demonstrate the APIs using Swagger.

## 2. Project Overview

This project is a backend-only FastAPI service for AI usage metering and quota management.

The main idea is simple:

When users generate AI text, the system should track how many tokens were used, calculate billable credits, check whether the user has enough quota, and store usage history correctly.

In real AI products, every LLM request has a cost. So the backend should answer questions like:

```text
Is this user allowed to generate?
How much quota is remaining?
How many credits should be charged?
What happens if the provider fails?
What happens if actual usage is higher than estimated?
```

This service handles all of those cases.

The backend is built with:

```text
FastAPI
Pydantic
SQLAlchemy
SQLite
Pytest
Uvicorn
```

By default, it uses a deterministic mock AI provider, so the project can run locally without needing an external API key.

It also supports optional OpenAI integration when environment variables are configured.

## 3. How To Run

The project can be started from the root folder.

The easiest way is:

```bash
./setup_and_run.sh
```

Manual setup is:

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload
```

The backend runs on:

```text
http://localhost:8000
```

Swagger API docs are available at:

```text
http://localhost:8000/docs
```

To run tests:

```bash
pytest
```

## 4. Architecture Explanation

I kept the architecture clean and practical for a backend assessment.

The main layers are:

- API layer
- Service layer
- Repository layer
- Provider layer
- Database layer
- Schema layer
- Test layer

On the backend, the important folders are:

```text
app/api/routes
app/services
app/repositories
app/schemas
app/db
tests
```

The API layer handles FastAPI routes and request validation.

The service layer contains the main business logic, like quota checks, usage metering, generation flow, provider failure handling, and concurrency locking.

The repository layer isolates SQLAlchemy database access.

The provider layer defines the AI provider abstraction. It includes the mock provider and optional OpenAI provider.

The database layer stores quota configurations and immutable usage records.

The schema layer defines request and response models using Pydantic.

This separation keeps the code maintainable and easy to test.

## 5. Main Features

The main features of this project are:

- Create and update user quota configuration
- Generate AI text
- Estimate token usage before generation
- Enforce monthly quota limits
- Calculate billable credits using credit multipliers
- Store actual token usage after generation
- Track remaining credits
- Store immutable usage history
- Preserve quota and multiplier snapshots
- Handle provider failures
- Support partial usage charging
- Support overage status
- Use versioned APIs under `/api/v1`
- Keep legacy unversioned routes for compatibility
- Use per-user locks for concurrency-safe quota checks
- Include automated tests

## 6. API Endpoints

The primary API routes are:

```text
GET  /health
PUT  /api/v1/users/{user_id}/quota
GET  /api/v1/users/{user_id}/usage
GET  /api/v1/users/{user_id}/usage-records
POST /api/v1/generate
```

The project also supports legacy routes like:

```text
PUT  /users/{user_id}/quota
GET  /users/{user_id}/usage
GET  /users/{user_id}/usage-records
POST /generate
```

This shows backward compatibility while still keeping the main API contract versioned.

## 7. Quota Logic

Each user has a quota configuration.

Example:

```json
{
  "monthly_quota_credits": 1000,
  "credit_multiplier": 1.5,
  "is_active": true
}
```

Here:

```text
monthly_quota_credits
```

means how many credits the user can spend in the month.

```text
credit_multiplier
```

means how many credits each token costs.

The credit calculation is:

```text
billable_credits = total_tokens * credit_multiplier
```

For example, if a request uses 40 tokens and the multiplier is 1.5, then:

```text
40 * 1.5 = 60 credits
```

So the user is charged 60 credits.

## 8. Generation Flow

When the user calls:

```text
POST /api/v1/generate
```

The backend follows this flow:

```text
Load user quota
Calculate current used credits
Calculate remaining credits
Estimate token usage
Reject if estimated credits exceed remaining quota
Call AI provider
Record actual token usage
Calculate billable credits
Return generated text and remaining credits
```

This is important because the system protects quota before calling the AI provider.

If the estimate already exceeds the remaining credits, the request is rejected before provider usage happens.

## 9. Usage History And Snapshots

The service stores immutable usage records.

Each usage record contains:

```text
prompt
generated_text
prompt_tokens
completion_tokens
total_tokens
estimated_tokens
estimated_credits
billable_credits
status
created_at
```

It also stores:

```text
credit_multiplier_snapshot
quota_snapshot
```

This is important for billing correctness.

For example, if a user had a multiplier of 1.5 today and later it changes to 2, old usage records should not change.

Historical records must preserve the quota and multiplier from the time of the request.

## 10. Provider Abstraction

The project uses a provider abstraction for AI generation.

By default, it uses a deterministic mock provider.

This is useful because:

```text
The app can run locally without API keys
Tests are stable
The reviewer can verify behavior easily
The demo does not depend on external network calls
```

The project also supports OpenAI if these values are configured:

```env
AI_PROVIDER=openai
OPENAI_API_KEY=your_api_key
```

But for this assessment, the mock provider is the best default because it keeps the demo reliable.

## 11. Failure Handling

The project handles provider failures carefully.

There are two important cases.

First:

```text
fail_before_usage
```

This simulates a provider failure before usage is available.

In this case:

```text
API returns 502 provider_failed
No usage record is created
No credits are charged
```

Second:

```text
fail_after_usage
```

This simulates a provider failure after partial usage is available.

In this case:

```text
API returns 502 provider_failed
A failed_partial usage record is created
Partial usage is charged
```

This is production-aware behavior because real AI providers can fail before or after usage information is known.

## 12. Overage Logic

The project also supports overage handling.

Overage happens when estimated usage is allowed, but actual usage becomes higher than expected.

Example:

```text
Remaining credits = 60
Estimated credits = 40
Actual credits = 70
```

The request was allowed because the estimate was within quota.

But actual usage crossed the remaining quota.

So the record status becomes:

```text
overage
```

And remaining credits are returned as:

```text
0
```

This keeps accounting accurate.

## 13. Concurrency Safety

The service uses a per-user lock during generation.

The flow is:

```text
Acquire user lock
Load quota config
Calculate current usage
Estimate usage
Reject or allow request
Call provider
Record usage
Release lock
```

This prevents two requests from the same user from spending the same remaining credits at the same time.

Same-user requests are serialized.

Different-user requests can still run independently.

For production, this can be extended using PostgreSQL row-level locks, distributed locks, idempotency keys, or ledger-based accounting.

## 14. Workflow Example 1: Successful Generation

This is the basic successful flow.

First, create quota:

```text
PUT /api/v1/users/user_123/quota
```

Payload:

```json
{
  "monthly_quota_credits": 1000,
  "credit_multiplier": 1.5,
  "is_active": true
}
```

Then call generate:

```text
POST /api/v1/generate
```

Payload:

```json
{
  "user_id": "user_123",
  "prompt": "Write a short product description"
}
```

How I would explain it in the video:

This request checks the user's quota, estimates usage, calls the mock AI provider, records actual token usage, calculates billable credits, and returns generated text with remaining credits.

## 15. Workflow Example 2: Usage Tracking

After generation, call:

```text
GET /api/v1/users/user_123/usage
```

How I would explain it in the video:

This endpoint shows the user's current quota summary. It returns monthly quota, credit multiplier, used credits, remaining credits, and active status.

Then call:

```text
GET /api/v1/users/user_123/usage-records
```

How I would explain it in the video:

This endpoint shows immutable usage history. It is useful for billing, audit logs, debugging, and customer usage dashboards.

## 16. Workflow Example 3: Quota Exceeded

Create a low quota user:

```text
PUT /api/v1/users/low_quota_user/quota
```

Payload:

```json
{
  "monthly_quota_credits": 10,
  "credit_multiplier": 2,
  "is_active": true
}
```

Then call generate:

```json
{
  "user_id": "low_quota_user",
  "prompt": "Write a short product description"
}
```

How I would explain it in the video:

Here, the estimated credits are higher than the remaining quota, so the backend rejects the request with `402 quota_exceeded`.

No usage record is created because the provider was not called.

## 17. Workflow Example 4: Provider Failure

Use this prompt:

```text
fail_before_usage
```

How I would explain it in the video:

This simulates a provider failure before usage is available. The API returns `502 provider_failed`, no usage record is created, and no credits are charged.

Then use this prompt:

```text
fail_after_usage
```

How I would explain it in the video:

This simulates a provider failure after partial usage is available. The backend creates a `failed_partial` record and charges only the partial usage.

This shows that the service handles real-world AI provider failures carefully.

## 18. Demo Flow For Video

Use this order while recording.

### Minute 0:00 To 1:00

Introduce yourself.

Mention:

- 4+ years of backend and AI engineering experience
- Python, FastAPI, Node.js, LLMs, RAG, databases
- current Senior Software Engineer role
- M.Tech AI and Data Science from IIT Patna

Say:

```text
In this video, I will demonstrate my backend-only FastAPI implementation of an AI Usage Metering and Quota Service.
```

### Minute 1:00 To 1:45

Explain the product.

Say:

```text
This service meters AI generation usage against user-specific quotas. It estimates usage before generation, records actual usage after generation, calculates billable credits, handles provider failures, and stores immutable usage history.
```

### Minute 1:45 To 2:30

Show project structure.

Mention:

- API routes
- services
- repositories
- schemas
- database models
- provider abstraction
- tests

Say:

```text
I separated routing, business logic, database access, provider logic, and schemas so the code stays maintainable and testable.
```

### Minute 2:30 To 3:00

Start server and open Swagger.

Run:

```bash
uvicorn app.main:app --reload
```

Open:

```text
http://localhost:8000/docs
```

Call:

```text
GET /health
```

### Minute 3:00 To 3:45

Create user quota.

Call:

```text
PUT /api/v1/users/user_123/quota
```

Payload:

```json
{
  "monthly_quota_credits": 1000,
  "credit_multiplier": 1.5,
  "is_active": true
}
```

Explain monthly quota, multiplier, and active flag.

### Minute 3:45 To 4:30

Show successful generation.

Call:

```text
POST /api/v1/generate
```

Payload:

```json
{
  "user_id": "user_123",
  "prompt": "Write a short product description"
}
```

Explain:

- generated text
- token usage
- estimated credits
- billable credits
- remaining credits

### Minute 4:30 To 5:10

Show usage summary and usage records.

Call:

```text
GET /api/v1/users/user_123/usage
```

Then call:

```text
GET /api/v1/users/user_123/usage-records
```

Explain quota snapshot and multiplier snapshot.

Say:

```text
Snapshots are important because old billing records should not change when a user's quota or multiplier changes later.
```

### Minute 5:10 To 5:50

Show quota exceeded.

Create low quota user:

```json
{
  "monthly_quota_credits": 10,
  "credit_multiplier": 2,
  "is_active": true
}
```

Then call generation and show:

```text
402 quota_exceeded
```

Explain that rejected requests do not create usage records.

### Minute 5:50 To 6:30

Explain failure handling.

Mention:

```text
fail_before_usage
fail_after_usage
```

Say:

```text
If the provider fails before usage is known, no credits are charged. If it fails after partial usage is known, the service creates a failed_partial record and charges partial usage.
```

### Minute 6:30 To 7:00

Run tests and close.

Run:

```bash
pytest
```

Say:

```text
The tests cover quota APIs, generation, usage records, metering formulas, provider failures, provider selection, historical snapshots, API versioning, legacy route compatibility, overage behavior, and concurrency locking.
```

## 19. Closing Statement

To summarize, this project shows my ability to build a production-aware backend service for AI usage metering and quota enforcement.

It includes clean FastAPI architecture, service-layer business logic, SQLAlchemy persistence, Pydantic validation, deterministic AI provider abstraction, quota enforcement, immutable usage records, provider failure handling, overage handling, API versioning, backward-compatible routes, and concurrency-safe generation.

The project is intentionally backend-only because the main focus is API design, reliable metering logic, and backend engineering quality.

Thank you for reviewing my submission.
