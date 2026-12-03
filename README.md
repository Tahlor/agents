# agents

> **Historical archive only.** This public repository is not the active global agent handbook or a maintained skill registry. Its existing public procedures are preserved for reference and compatibility. Authorized agents should discover current guidance through their private shared bootstrap; do not add new private operational knowledge here.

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

## Archive policy

Do not use this public archive to maintain new shared agent rules. The preserved procedure remains available at its original path.
