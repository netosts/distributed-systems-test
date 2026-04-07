# 🧪 Distributed Systems Test

## 🏢 Context

You are working on a growing SaaS platform that allows users to upload and process datasets.

Due to increasing scale, the system must support **asynchronous job processing** so users don’t have to wait for long operations to complete.

Your task is to design and implement a **Job Processing System** that handles these workloads reliably.

---

## 🎯 Objective

Build a backend service where users can:

- Submit data processing jobs
- Have them processed asynchronously
- Track job status
- View a processing summary

Think of this as a **production-ready feature**, not a prototype.

---

## ⚙️ Technical Requirements

- Language: **Python**
- Framework: **FastAPI**
- Queue system: **Redis**
- Concurrency: **asyncio (required)**
- Everything must be written in **English**

---

## 📥 Job Submission

### Endpoint

```
POST /jobs
```

### Example Request

```json
{
  "job_type": "process_contacts",
  "payload": {
    "records": [
      { "email": "a@test.com", "name": "A" },
      { "email": "b@test.com", "name": "B" },
      { "email": "a@test.com", "name": "Duplicate" },
      { "name": "Missing Email" }
    ]
  }
}
```

### Expected Response

```json
{
  "job_id": "uuid",
  "status": "pending"
}
```

---

## ⚙️ Job Processing

- Jobs must be processed **asynchronously**
- The API **must not block**
- Use **Redis as a queue**
- Worker must run as a **separate process**

---

## 🧠 Processing Rules

For each job:

- Deduplicate records by **email**
- Validate records:
  - Missing email → invalid

- Count results:

### Expected Summary

```json
{
  "total": 100,
  "processed": 80,
  "duplicates": 10,
  "invalid": 10
}
```

---

## 📊 Job Status Endpoint

### Endpoint

```
GET /jobs/{job_id}
```

### Example Response

```json
{
  "status": "completed",
  "summary": {
    "total": 100,
    "processed": 80,
    "duplicates": 10,
    "invalid": 10
  }
}
```

---

## 💾 Persistence

Store:

- Job metadata (id, status, timestamps)
- Processing results

You may use:

- PostgreSQL
  **or**
- Redis (simpler approach)

---

## ⚠️ Reliability Requirements (Core of the Test)

This is the most important part.

---

### 🔁 Retries

- Failed jobs must be retried automatically
- Maximum: **3 attempts**

---

### ♻️ Idempotency

- The same job must **not produce duplicated side effects**
- Reprocessing should lead to the **same final result**

---

### 💥 Failure Simulation

You must simulate real-world instability:

```python
if random.random() < 0.2:
    raise Exception("Random failure")
```

Examples to consider:

- Worker crashes mid-processing
- Job fails halfway

---

### 📜 Logging

Log at least:

- Job started
- Job failed
- Retry attempts
- Job completed

---

### ⚡ Concurrency

Your worker must:

- Process **multiple jobs concurrently**
- Use `asyncio` correctly

Be prepared to answer:

> What happens if 10,000 jobs are submitted?

---

## ⭐ Optional Enhancements (Strong Signal)

Implement **at least one**:

- Dead-letter queue
- Job prioritization
- Rate limiting
- Backpressure handling
- Progress tracking (%)

---

## 📦 Deliverables

Provide a **public GitHub repository** with:

### README.md

- How to run the project
- System architecture overview

### DECISIONS.md (max ~20–30 lines)

Explain key decisions:

- Why Redis?
- How retries are implemented
- How idempotency is guaranteed

---

## ⏱️ Suggested Time

- **6 to 10 hours total**
- Focus on **correctness + system design**, not perfection

---

## 📊 Evaluation Criteria

### Functional Correctness (30%)

- Jobs processed correctly
- Summary is accurate

### Distributed Systems Thinking (30%)

- Retries
- Idempotency
- Async processing

### Robustness (20%)

- Handles failures properly
- No system crashes

### Code Quality (10%)

- Clean structure
- Readable code

### Engineering Maturity (10%)

- Logging
- Trade-offs explained
- Good decisions

---

## 🧠 What We’re Evaluating (Hidden Layer)

We are NOT just testing code.

We are testing if you think like an engineer:

- What happens if Redis goes down?
- What if a job is processed twice?
- What if the worker crashes mid-task?
- How would this scale?

---

## 🚀 Final Note

You are encouraged to use AI tools, as long as:

- You fully understand your implementation
- You can explain every decision
