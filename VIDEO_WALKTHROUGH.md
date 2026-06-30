# Video Walkthrough Script

## Introduction

Hi, my name is Praveen Sanpada. In this walkthrough, I’ll demonstrate my backend-only FastAPI implementation of the AI Usage Metering and Quota Service. The goal is to show how the service handles AI generation, usage metering, per-user quota limits, credit multipliers, historical records, failure cases, and concurrency-safe quota checks.

## Presenter Profile

Name: Praveen Sanpada  
Role: Senior Software Engineer, AI & Backend  
Email: praveensanpada@gmail.com  
Phone: +91-7225854655  
LinkedIn: linkedin.com/in/praveen-sanpada-933975170  
GitHub: github.com/praveensanpada

I am a Senior Software Engineer focused on AI and backend systems, with 4+ years of experience building scalable AI platforms, distributed systems, microservices, and cloud-native applications. My core work includes Python, FastAPI, LLM systems, RAG pipelines, REST APIs, cloud services, and production-grade backend architecture.

Education:

- M.Tech in AI & Data Science, Indian Institute of Technology Patna, CGPA 8.93/10, 2024-2026.
- B.Tech in Computer Science, Poornima University, Jaipur, CGPA 8.35/10, 2018-2022.

Relevant experience:

- Senior Software Engineer at Vinfotech Pvt. Ltd., building AI-driven microservices, RAG pipelines, and real-time ML and computer vision workflows.
- Software Engineer at Magnet Brains, building AI-enabled backend services, modular REST APIs, and optimized data pipelines.
- Associate Software Engineer at Auriga IT, building full-stack applications and automating backend workflows.

## Video Goal

Show the backend running locally, demonstrate Swagger endpoints, create quota configs, generate text, inspect usage, show quota rejection and failure handling, and finish with tests passing. The walkthrough should highlight backend engineering quality, clean service-layer design, reliable quota accounting, and production-aware decisions.

## Pre-recording Checklist

- Virtual environment is active.
- Dependencies are installed.
- `.env` exists from `.env.example`.
- No stale `usage_metering.db` data is needed for the demo.
- Terminal is open at the repository root.
- Browser is ready for Swagger at `http://localhost:8000/docs`.

## Exact Terminal Commands

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload
pytest
```

## Swagger Demo Flow

1. Open `http://localhost:8000/docs`.
2. Call `GET /health`.
3. Create a normal user quota.
4. Generate text for the normal user.
5. Check usage summary.
6. Check usage records.
7. Create a low quota user and show quota exceeded.
8. Demonstrate provider failure prompts.
9. Run tests.

## Demo Data

Normal user:

```json
{
  "monthly_quota_credits": 1000,
  "credit_multiplier": 1.5,
  "is_active": true
}
```

Low quota user:

```json
{
  "monthly_quota_credits": 10,
  "credit_multiplier": 2,
  "is_active": true
}
```

Inactive user:

```json
{
  "monthly_quota_credits": 100,
  "credit_multiplier": 1,
  "is_active": false
}
```

Overage user:

```json
{
  "monthly_quota_credits": 100,
  "credit_multiplier": 2,
  "is_active": true
}
```

## Time-based Speaking Script

0:00 - 0:20 introduction  
Use the exact introduction above. Briefly mention that the project matches your AI and backend experience with FastAPI, quota systems, provider abstraction, and reliable usage accounting.

0:20 - 0:50 problem summary  
Explain that modern AI products need accurate metering because LLM usage has a real cost. This service meters AI generation usage against user-specific quotas, estimates usage before generation, records actual usage after generation, supports credit multipliers, and preserves historical snapshots for billing correctness.

0:50 - 1:20 architecture overview  
Show the folders: API routes, services, repositories, schemas, database models, provider abstraction, and tests. Explain that the API layer handles validation and routing, the service layer handles quota and metering rules, repositories isolate SQLAlchemy database access, and the provider layer supports the deterministic mock provider plus optional OpenAI integration. Mention that there is no frontend because Swagger is used for backend demonstration.

1:20 - 1:40 start server and open Swagger  
Run:

```bash
uvicorn app.main:app --reload
```

Open:

```text
http://localhost:8000/docs
```

1:40 - 2:10 create user quota  
Call `PUT /api/v1/users/user_123/quota` with the normal user payload. Explain the monthly quota, credit multiplier, active flag, and why the API is versioned under `/api/v1` while legacy unversioned routes remain available.

2:10 - 2:50 successful generation  
Call `POST /api/v1/generate` with:

```json
{
  "user_id": "user_123",
  "prompt": "Write a short product description"
}
```

Show generated text, token usage, billable credits, and remaining credits.
Mention that the mock provider is deterministic, which makes the service easy to test and review without relying on an external provider.

2:50 - 3:20 check usage  
Call `GET /api/v1/users/user_123/usage`. Explain used credits and remaining credits.

3:20 - 3:50 check usage records  
Call `GET /api/v1/users/user_123/usage-records`. Point out estimated tokens, actual tokens, billable credits, status, quota snapshot, and multiplier snapshot.
Explain that snapshots are important because old billing records must not change when a user's quota or multiplier is updated later.

3:50 - 4:20 quota exceeded demo  
Create `low_quota_user` with low quota. Call `POST /api/v1/generate` and show `402 quota_exceeded`. Explain that rejected estimates do not create usage records.

4:20 - 4:40 failure handling  
Use prompt `fail_before_usage` to show provider failure with no charge. Use prompt `fail_after_usage` to explain partial usage charging and `failed_partial` records.
Connect this to production AI systems, where provider failures may happen before or after usage is known.

4:40 - 4:55 tests  
Run:

```bash
pytest
```

Show the test suite passing.
Mention that the tests cover the backend contract, metering logic, failure behavior, provider selection, historical snapshots, API versioning, legacy route compatibility, and concurrency locking.

4:55 - 5:00 closing  
Summarize that the backend supports quota configuration, deterministic generation, usage tracking, historical snapshots, overage handling, provider failures, versioned APIs, backward-compatible legacy routes, and concurrency-safe checks.

## Success Generation Demo

Use the normal user and prompt:

```json
{
  "user_id": "user_123",
  "prompt": "Write a short product description"
}
```

Expected behavior: `200`, status `success`, generated text, usage block, and reduced remaining credits.

## Usage Tracking Demo

Use `GET /api/v1/users/user_123/usage` after generation and show that used credits increased.

## Usage History Demo

Use `GET /api/v1/users/user_123/usage-records` and show newest-first immutable records.

## Quota Exceeded Demo

Use a low quota user and a normal prompt. The estimate should exceed remaining credits and return `402 quota_exceeded`.

## Overage Explanation

Overage happens when estimated credits are allowed, but actual credits exceed the remaining credits available before generation. The record status becomes `overage` and remaining credits are returned as `0`.

## Provider Failure Explanation

`fail_before_usage` simulates no usage being available, so no charge is recorded. `fail_after_usage` simulates partial usage, so a `failed_partial` record is created and partial usage is charged.

## Tests Passing Demo

Run:

```bash
pytest
```

Mention that tests cover quota APIs, generation, usage records, metering formulas, provider failures, provider selection, snapshots, overage, and concurrency.

## What Not To Show

- Do not show any frontend because none exists.
- Do not show real OpenAI keys.
- Do not edit files during the recording.
- Do not rely on external provider calls for the main demo.

## Final Submission Checklist

- Server runs with `uvicorn app.main:app --reload`.
- Tests run with `pytest`.
- Swagger opens at `http://localhost:8000/docs`.
- README, design notes, API docs, and walkthrough script are present.
- The project remains backend-only.
