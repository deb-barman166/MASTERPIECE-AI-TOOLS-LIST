# Arize AI

**Website:** arize.com
**Category:** AI/ML Observability Platform (Developer/Enterprise Tool)
**Status:** Active

---

## Overview

Arize is an AI observability platform for monitoring machine learning models and LLM applications in production — detecting drift, bias, hallucinations, and performance degradation after a model is deployed, rather than only during development. Founded by engineers from Uber's and TubiTV's ML infrastructure teams.

## Core Features

- Real-time monitoring for both traditional ML models (classification, regression, NLP) and LLM/agent applications
- Drift detection, bias monitoring, data quality signals
- LLM-specific tooling: hallucination detection (comparing outputs against retrieved context/source documents), prompt/response tracing, token usage tracking
- Root-cause investigation workflow with slicing/segmentation (e.g. isolate performance issues by cohort, region, device)
- Built on OpenTelemetry (OTEL) — vendor-agnostic instrumentation, works with LangChain, LlamaIndex, custom agents, or raw API calls
- Alerts integrated into Slack, PagerDuty, or custom workflows
- Open-source companion project: **Arize Phoenix**, for local/self-hosted LLM tracing and evaluation
- Reported scale: 1 trillion+ spans and 50M+ evaluations processed per month

## Primary Use Cases

- ML/AI engineering teams operating production models needing to catch issues (drift, bias, failures) before they cause real-world harm
- Teams building RAG pipelines or LLM-powered products needing hallucination detection
- Fraud detection, recommendation engine, and churn-model monitoring at scale

## Pricing

Reported starting around $99/month for an "Essential" tier, with a free trial and an open-source self-hosted option (Arize Phoenix) available for teams wanting to avoid vendor lock-in — confirm current tiers at arize.com/pricing.

## Pros

- Enterprise-proven with a notably strong customer list (DoorDash, Uber, Reddit, Booking.com, PepsiCo, Siemens, and government/defense clients reported)
- Genuinely open-standards approach (OpenTelemetry-based, open-source eval library) rather than a closed proprietary format
- Covers both classic ML observability and newer LLM/agent-specific needs in one platform

## Cons / Limitations

- Built for production-grade teams with mature MLOps practices — can feel heavy/overkill for small projects or teams without dedicated ML engineering resources
- Requires engineering-led setup: SDK/API instrumentation, schema definition, metric/monitor configuration — not a plug-and-play consumer tool

## Similar / Alternative Tools

- Weights & Biases (W&B)
- Datadog (for general observability, with some LLM monitoring features)
- LangSmith (LangChain's own observability tool)

## Source Notes

- **Verification:** Verified via web search on Jul 17, 2026.
- **Last checked:** 2026-07-17

---
*Profile generated as part of the AI Tools Directory project. Flag inaccuracies for correction.*
