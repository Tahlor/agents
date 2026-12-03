# agents

> Maintenance note: This repository is a preserved public snapshot. Taylor maintains the canonical, consolidated agent guidance separately; existing public procedures and links remain available here. Updates to the canonical guidance are not automatically mirrored here.

Reusable agent prompts and review procedures.

The goal of this repository is to preserve hard-won checks and operating rules so recurring tasks do not depend on an agent remembering prior failures or inheriting the reasoning of the agent that produced the work.

## Prediction delivery

### `prediction_delivery/blind_model_delivery_auditor.md`

A blind, output-only reviewer for client prediction/data deliveries. It deliberately avoids implementation context, producer explanations, previous-release reasoning, receipts, and manifests so it can independently inspect what a client would actually receive.

It checks package/parse integrity, semantic column alignment, missingness, cross-tabs, confidence coverage, value plausibility, delimiter/quoting/field-shift problems, duplicates, reading order, grouping, anomalous rows, and other output-only surprises.

Known historical failure modes are kept as mandatory regression checks inside the auditor itself. Current examples include:

- duplicate client-facing records, including duplicates that are not byte-identical because metadata/confidence differs;
- records emitted in the wrong reading order;
- syntactically valid files whose values are shifted into the wrong columns;
- unexpectedly blank or nearly blank fields;
- confidence/value mismatches and suspicious confidence fallbacks.

See [`prediction_delivery/blind_model_delivery_auditor.md`](prediction_delivery/blind_model_delivery_auditor.md).

## Convention

Organize reusable procedures by task/domain, then give each prompt or procedure a descriptive filename. Durable lessons from failures should be added to the relevant procedure as explicit regression checks, not left only in issue history or project-specific notes.
