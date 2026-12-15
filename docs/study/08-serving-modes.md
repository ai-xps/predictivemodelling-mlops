# 08 — Serving modes

## Plain picture

Online API: low-latency request/response. Batch: score a table on a schedule. Managed endpoint: cloud hosts the model with ops trade-offs. Choose one primary mode from the use case.

## When this holds

Phase 0 has a workload assumption (latency, volume, cost ceiling).

## Numeric sketch (illustration, not a result from this project)

If decisions are made overnight on yesterday’s rows, batch may suffice. If a UI needs <200 ms (illustrative target — **not set** for this project), online matters. Building all three doubles ops without evidence.

## Usual trap

Picking Kubernetes or a managed ML endpoint for the name on a CV before a local batch job works.

## Sibling practice

HIP one AWS App Runner path: one bounded deploy, measured, tear-down friendly.

## Phase that must demonstrate it

Phases 0 and 5. Mode **not chosen**. [../adr/0003-stack-not-chosen.md](../adr/0003-stack-not-chosen.md). **specified, not built.**
