<div align="center">

# JobPulseAI

**Autonomous LLM data pipeline turning live market signals into structured curriculum for [SkillMap](https://github.com/moh-it8356/SkillMap).**

[![Phase: Architecture & Build](https://img.shields.io/badge/Phase-Architecture%20%26%20Build-F59E0B?style=flat-square)](#build-tracker)
[![Stack: Python • Local LLM](https://img.shields.io/badge/Stack-Python%20%E2%80%A2%20Local%20LLM-3776AB?style=flat-square&logo=python&logoColor=white)](#model--system-specification-card)
[![Target: SkillMap](https://img.shields.io/badge/Target-SkillMap-0F172A?style=flat-square)](https://github.com/moh-it8356/SkillMap)
[![License: MIT](https://img.shields.io/badge/License-MIT-10B981?style=flat-square)](./LICENSE)

</div>

JobPulseAI is an active engineering blueprint and build-phase pipeline designed to eliminate manual database seeding for career-readiness platforms. Built around local Python workers, open-source LLM inference, and strict schema validation, it converts raw job postings and course listings into structured skills, milestones, and course mappings for [SkillMap](https://github.com/moh-it8356/SkillMap).

---

## The Shift: Manual Curation vs. JobPulseAI

| Manual Workflow (Before) | JobPulseAI Engine (After) |
| :--- | :--- |
| **Skill Discovery:** Ad-hoc scanning of job boards that falls behind rapidly shifting tech stacks. | **Skill Discovery:** Automated ingestion of raw job descriptions to capture emerging industry skills. |
| **Milestone Mapping:** Hand-authored learning steps with inconsistent scope and difficulty tiers. | **Milestone Mapping:** Structured LLM extraction of ordered learning milestones and canonical tiers. |
| **Course Linking:** Manual searching and entry of course links across fragmented platforms. | **Course Linking:** Automated normalization and pairing of curated course metadata to skill nodes. |
| **Database Updates:** Error-prone manual seeding with high risk of schema drift and duplicates. | **Database Updates:** Schema-validated, idempotent batch upserts synced directly into SkillMap. |

---

## Data Transformation Preview

**Raw Input**

```text
Role: Backend Platform Engineer — We rely heavily on FastAPI for async microservices, OpenAPI docs, and Pydantic validation.
Candidates should know ASGI deployment with Uvicorn, dependency injection patterns, and JWT auth middleware.
Course Pairing: "Async Python Microservices with FastAPI" (Intermediate) — covers routing, Pydantic v2, and containers.
```

**Structured Output**

```json
{
  "skill_name": "FastAPI",
  "category": "Backend Engineering",
  "tier": "Intermediate",
  "milestones": [
    "Build async REST endpoints and OpenAPI specifications",
    "Implement Pydantic validation models and dependency injection",
    "Configure JWT auth middleware and Uvicorn ASGI deployment"
  ],
  "recommended_courses": [
    {
      "title": "Async Python Microservices with FastAPI",
      "tier": "Intermediate",
      "focus": "Routing, Pydantic v2, and container deployment"
    }
  ]
}
```

---

## Pipeline Blueprint

```mermaid
sequenceDiagram
    participant DS as Data Sources
    participant IW as Ingestion Worker
    participant LLM as Local LLM Extractor
    participant SV as Schema Validator
    participant DB as SkillMap DB

    DS->>IW: Fetch raw job postings & course listings
    IW->>IW: Strip noise, deduplicate & normalize text
    IW->>LLM: Dispatch cleaned context payload
    LLM-->>SV: Return structured JSON candidate
    SV->>SV: Enforce Pydantic types & canonical taxonomy
    SV->>DB: Execute idempotent batch upsert
    DB-->>SV: Confirm sync & record count
```

---

## Model & System Specification Card

| Component | Planned Specification |
| :--- | :--- |
| **Inference Strategy** | Open-source / locally runnable LLM (Ollama / Hugging Face Transformers) — zero paid API lock-in |
| **Extraction Paradigm** | Structured JSON generation with deterministic schema constraints |
| **Validation Layer** | Pydantic strict type checking & duplicate/canonical skill deduplication |
| **Target Storage** | Relational sync compatible with SkillMap (SQLite / PostgreSQL) |
| **Execution Mode** | Scheduled batch ingestion & idempotent upserts |

---

## Engineering Principles

> **Deterministic Over Probabilistic Outputs** — Every LLM response passes strict JSON schema validation before touching downstream storage.

> **Local-First & Zero-Wrapper Architecture** — Extraction runs on locally hostable open-source models with zero paid API wrapper dependencies.

> **Idempotent Sync Safety** — Repeated batch runs safely reconcile canonical skills and courses without duplicating SkillMap entries.

---

## Build Tracker

| Stage | Focus Area | Status |
| :--- | :--- | :--- |
| `01` | SkillMap Schema Contract & Canonical Taxonomy | 🟢 Scoped |
| `02` | Raw Job & Course Ingestion Workers | 🟡 In Design |
| `03` | Local LLM Extraction & Strict JSON Validation | ⚪ Queued |
| `04` | Automated SkillMap Sync & Evaluation Suite | ⚪ Queued |

---

Part of the [SkillMap](https://github.com/moh-it8356/SkillMap) ecosystem · Licensed under the [MIT License](./LICENSE).
