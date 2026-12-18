# Support inbox triage

Route Romanian, Hungarian, and English support mail by intent and urgency.

**Status** · Project brief. Implementation and benchmark results are pending.

## Problem

A shared inbox mixes urgent complaints, invoices, and spam across three languages.

## Proposed implementation

Classify each message by intent, urgency and language, extract relevant entities, and route it with a draft reply for review. Compare a large hosted model, a smaller hosted model, and a local model through Ollama.

## Evaluation plan

Use the same labeled emails to compare per-language accuracy, latency, and cost per 1,000 messages. Recommend a model based on the observed trade-offs, including the cost of hosting locally.

## Stretch goal

Summarize the expected ROI in a one-page brief.
