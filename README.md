# CodeGuard Dashboard · Build bundle

This bundle is the specification and execution plan for the CodeGuard application security intelligence dashboard, plus the interactive reference implementation that defines its behaviour.

## Contents

```
AGENTS.md                         Entry point for a coding agent. Read first.
README.md                         This file.
spec/
  00-overview.md                  System context, stack, boundaries, non-goals
  01-features.md                  Feature list (F-* ids) with acceptance criteria
  02-data-sources.md              External sources, fields, auth model
  03-data-model.md                PostgreSQL schema (canonical model)
  04-calculations.md              Deterministic formulas (CALC-*)
  05-sync-pipelines.md            Sync jobs (Jn), cadence, idempotency
  06-api-contracts.md             Backend endpoints feeding the UI
  07-frontend-structure.md        How the reference HTML maps to production
plan/
  milestones.md                   Phased delivery, task graph, acceptance gates
reference/
  codeguard-executive-dashboard.html   Interactive mockup, functional source of truth
```

## How to use it

For a coding agent: open `AGENTS.md`, then build in the order set by `plan/milestones.md`. Each feature in `spec/01-features.md` has acceptance criteria; each number has a formula in `spec/04-calculations.md`; each value is populated by a job in `spec/05-sync-pipelines.md` and served by an endpoint in `spec/06-api-contracts.md`.

For a human reviewer (architecture review, board context): read `spec/00-overview.md` and `spec/01-features.md`, then open the reference HTML in a browser to see the intended product.

## The thesis the product serves

A finding only matters if it is in deployed code, reachable at runtime, on a path to data that matters, and ideally corroborated by runtime observation. The dashboard makes that funnel visible and turns the small surviving set into tracked, often auto-remediated work, then governs the automation that does it.

## Build target

Go control plane on private AKS, Next.js dashboard, PostgreSQL canonical model, Argo CD delivery from a GitOps config repo, Azure Workload Identity for all Azure access, Okta SSO for humans. Sync jobs reach sources; the API serves only the model.

## Reference implementation status

The HTML mockup is feature-complete across nine views with mock data and working interactions (filters, settings, ticketing, project scoping, runtime-confirmed correlation, repo detail). It is the behavioural contract for the frontend. Replace its mock data arrays with the API responses in `spec/06-api-contracts.md`; preserve its layout, interactions, and visual tokens.
