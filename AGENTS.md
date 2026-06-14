# AGENTS.md · CodeGuard Dashboard build

You are implementing the CodeGuard application security intelligence dashboard. This file is your entry point. Read it fully before planning.

## What you are building

A read-mostly executive dashboard over an existing AppSec platform. The platform already ingests repositories and runs scanners. Your job is the aggregation, correlation, scoring, and presentation layer plus the small number of write actions (open ticket, edit repo metadata, toggle scanners, accept exception).

A complete interactive reference implementation exists at `reference/codeguard-executive-dashboard.html`. It is a single self-contained HTML file with mock data. It defines the exact intended behaviour, layout, interactions, and visual language. Treat it as the functional source of truth for the frontend. Your production build replaces its mock data arrays with live API responses and its inline script with real components, preserving behaviour.

## How to navigate this bundle

Read in this order:

1. `spec/00-overview.md`: system context, stack, boundaries, non-goals
2. `spec/01-features.md`: every feature with an ID (`F-*`) and acceptance criteria. This is your work checklist.
3. `spec/02-data-sources.md`: every external data source, the exact fields you need, auth model
4. `spec/03-data-model.md`: canonical schema. All views read from this, never from sources directly.
5. `spec/04-calculations.md`: deterministic formulas. Implement these exactly. Numbers in the UI must be reproducible from these definitions.
6. `spec/05-sync-pipelines.md`: the jobs that populate the data model, cadence, idempotency
7. `spec/06-api-contracts.md`: backend endpoints that feed the frontend, request and response shapes
8. `spec/07-frontend-structure.md`: how the reference HTML is organized and how each view maps to live data
9. `plan/milestones.md`: phased delivery, task graph, acceptance gates. Execute in this order.

## Build order (summary)

```
M0 Foundations  -> data model migrations, repo + metadata sync, scan_runs
M1 Inventory    -> repo list, repo detail, scanner config, findings ingestion
M2 Overview     -> aggregates, funnel, composite risk, trend series
M3 Findings     -> per-source rollups, fix leverage, exploit intel, new-code gate
M4 Supply chain -> dependency index, lookup, build posture, SBOM/VEX
M5 Attack paths -> reachability graph, path detection
M6 Runtime      -> Defender correlation, Venn, runtime_confirmed flag
M7 Projects     -> project scoping, review deltas, findings/ticket workbench
M8 Remediation  -> SLA engine, aging, automation rate, exceptions, autonomy audit
M9 Engineering  -> contribution metrics, top contributors
M10 AI inventory-> AI BOM extraction, LLM checks
```

Each milestone is independently demoable. Do not start a milestone before its dependencies in `plan/milestones.md` are green.

## Target stack (align to existing CodeGuard platform, do not introduce alternatives)

- Control plane: Go service on private AKS, behind VPN-only ingress, NAT Gateway egress
- GitOps: Azure DevOps pipelines build, Argo CD deploys from a config repo, images in private ACR
- Frontend: Next.js (TypeScript), server components for data fetch, client components for the interactive widgets
- Datastore: PostgreSQL (the data model in `spec/03-data-model.md`). Time series live in the same DB unless a milestone says otherwise.
- Identity: Azure Workload Identity for all service-to-Azure auth (no static secrets). Okta SAML for human SSO to the dashboard.
- Async work: the 202 plus background-context pattern already used by the scan control plane. Reuse it. Long jobs are idempotent on a documented key.

## Hard rules

1. Views read only from the canonical data model, never from a source API at request time. Sources are reached only by sync jobs.
2. Every sync job is idempotent. State the idempotency key in code comments and match `spec/05-sync-pipelines.md`.
3. Every number rendered in the UI traces to a formula in `spec/04-calculations.md` or a stored column. No ad hoc math in components.
4. No secret values are ever stored or returned. Secret findings store location and metadata only (file, line, detector, verified flag). Never the credential.
5. Write actions are explicit and audited. Opening a ticket, editing metadata, toggling a scanner, and accepting an exception each append to `audit_log`.
6. Autonomous actions obey the guardrails in `spec/01-features.md` F-REM-06. Anything outside the allow-list requires human approval and is logged.
7. No em dashes in any generated copy or UI string. Use commas, parentheses, or the middot.

## Definition of done for any feature

- Acceptance criteria in `spec/01-features.md` pass
- Numbers reproduce from `spec/04-calculations.md`
- Reads come from the data model, populated by a sync job in `spec/05-sync-pipelines.md`
- The corresponding view in the reference HTML behaves identically with live data
- Write paths append to `audit_log`
