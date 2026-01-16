# AI-agent-LLM-inference-queue-forecasting
“If I submit a request now, how long until my LLM job finishes?”

# LLM Inference Queue ETA System

**Near-Real-Time ETA Prediction for AI Inference Requests**

---

## 1. Problem Statement

Large Language Model (LLM) inference systems operate under limited compute capacity (GPUs). When many users submit requests simultaneously, requests are queued before execution.

Users currently experience:

* Uncertainty about how long their request will wait
* Sudden latency spikes during congestion
* No visibility into system overload

**Goal:**
Build a system that predicts **how long a newly submitted LLM request will wait before execution**, expressed as **clear ETA buckets**, using near-real-time system signals.

---

## 2. High-Level Approach

Instead of predicting ETA directly with a single black-box model, this system decomposes the problem into three interpretable steps:

1. Estimate effective queue position
2. Estimate future processing (throughput) rate
3. Simulate queue consumption forward in time

This mirrors how real-world queueing systems (e.g., airports, call centers, compute clusters) are modeled in production.

---

## 3. Core System Entities

The system is intentionally designed around **three minimal core entities**.

### 3.1 Job

Represents a single LLM inference request.

Key attributes:

* Job ID
* Submission time
* Token count (proxy for job size)
* Priority tier (e.g., free / paid)
* Status (queued, running, completed, cancelled)

---

### 3.2 GPU

Represents compute capacity.

Key attributes:

* GPU ID
* Current utilization
* Availability status (available, busy, offline)
* Active job count

---

### 3.3 Queue (Derived)

The waiting line of jobs.

* The queue is **not stored explicitly**
* It is **derived from events**
* Ordered by priority and submission time
* Continuously changing due to cancellations and completions

---

## 4. Event-Driven Design

The system is **event-driven**. All state is derived by replaying immutable events.

### Core Event Types

* `job_submitted` — a new inference request enters the system
* `job_started` — a job begins execution on a GPU
* `job_completed` — a job finishes execution
* `job_cancelled` — a job is abandoned while waiting
* `gpu_status_update` — GPU capacity or health changes

Events are append-only and represent facts that occurred at a specific time.

---

## 5. Event Time vs Processing Time

A strict distinction is maintained between:

* **Event Time**
  When the event actually occurred in the system
  → used for all feature computation and modeling

* **Processing Time**
  When the event was observed or ingested
  → used only for logging and debugging

All aggregation, state reconstruction, and ML features operate on **event time** to ensure correctness under delays and out-of-order events.

---

## 6. Data Strategy (Hybrid)

Due to the absence of publicly available real LLM inference queue logs, this project uses a **hybrid data strategy**:

* Simulated jobs and GPU clusters
* Governed by realistic system constraints
* Producing historical event logs
* Replayed as near-real-time event streams

This approach models **system behavior**, not user psychology, and reflects industry-standard practices for prototyping private infrastructure.

---

## 7. Near-Real-Time Processing via Time Replay

Historical event logs are replayed in chronological order to simulate live traffic.

Characteristics:

* Preserves bursts, idle periods, and delays
* Supports configurable replay speeds
* Enables realistic online inference without live production traffic

---

## 8. Feature Refresh Interval

System state and features are refreshed at a fixed interval:

* **Refresh interval:** 5 seconds

This aligns with:

* Queue dynamics in inference systems
* Human perception of latency changes
* Stability vs freshness trade-offs

---

## 9. ETA Buckets (Product Decision)

The system outputs **ETA buckets**, not exact timestamps.

| Bucket     | Meaning          | Time Range |
| ---------- | ---------------- | ---------- |
| Instant    | No visible wait  | 0–5 sec    |
| Short      | Slight delay     | 5–30 sec   |
| Delayed    | Noticeable wait  | 30–120 sec |
| Overloaded | System congested | 120+ sec   |

Buckets are chosen for clarity, stability, and user decision-making.

---

## 10. System Architecture (Conceptual)

At a high level:

1. Jobs and GPUs emit events
2. Events are stored as historical logs
3. Logs are replayed as near-real-time streams
4. Queue and GPU state are reconstructed
5. Features are aggregated over event-time windows
6. Two ML models run:

   * **Supply model** → effective queue position
   * **Demand model** → future throughput
7. A deterministic simulation estimates wait time
8. ETA is mapped to a bucket and exposed via API

---

## 11. Design Principles

* Modular over monolithic
* Event-driven over state-driven
* Simulation for decision logic, ML for uncertainty
* Product clarity over raw prediction precision

---

## 12. Current Status

This README represents **v0.1 — system design and data contracts**. Implementation details (data generation, models, simulation, API) will be added incrementally as the system is built.

---

## 13. Out of Scope (for v1)

* Real production LLM traffic
* Distributed GPU orchestration
* SLA enforcement or billing logic
* Multi-region routing

---



