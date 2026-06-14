# Plan · Milestones, task graph, acceptance gates

Execute milestones in order. Each lists its dependency, the tasks, and the gate that must pass before moving on. Tasks are sized for an agent to implement and self-verify against `spec/01-features.md` acceptance criteria. A milestone is done when its gate is green and the matching reference view behaves identically on live data.

Legend: `[F-*]` feature, `[Jn]` sync job, `[CALC-*]` formula, `[GET/POST/PATCH ...]` endpoint.

---

## M0 · Foundations
Depends on: nothing.
Tasks:
1. Stand up the Go service skeleton on AKS behind VPN ingress; health and auth (Okta SSO) middleware.
2. Create PostgreSQL migrations for the full `spec/03-data-model.md` schema.
3. Implement `sync_run` and `audit_log` plumbing; reuse the scan-plane idempotency helper.
4. Wire Azure Workload Identity for ACR/Defender access; GitHub App auth for S1.
Gate: migrations apply clean; a no-op `sync_run` records and is idempotent on rerun; auth blocks anonymous; `audit_log` append works.

## M1 · Inventory and findings ingestion
Depends on: M0.
Tasks:
1. `[J1]` repo + metadata sync (webhook + nightly reconcile) -> `repo`.
2. `[J2]` findings ingestion -> `finding` + satellites; resolve-on-absence; reject secret values.
3. `[CALC-RISK-SCORE]` compute on metadata/finding change.
4. `[GET /inventory]`, `[GET /inventory/{repo}]`.
5. `[PATCH metadata]`, `[PATCH scanners]` (GitHub-first writes, DAST guard), audited.
6. Frontend: Inventory view + repo detail + settings modal on live data `[F-IN-01..04]`.
Gate: repo table, heat map, repo detail, and settings save all match the reference; DAST cannot be enabled on non-HTTP repos; metadata edits write GitHub then mirror; unscored repos surface in the filter.

## M2 · Overview
Depends on: M1, plus M3-runtime not required (funnel stage 3 corroboration degrades gracefully).
Tasks:
1. `[J3]` deployment context -> deployed/reachable flags.
2. `[CALC-FUNNEL]`, `[CALC-RISK-INDEX]`, `[CALC-NOISE-SUPPRESSION]`.
3. `[J11]` weekly risk-index snapshot; configure FY target.
4. `[GET /overview]`.
5. Frontend: KPI band, funnel, risk trend, act-now, stat strip `[F-OV-01..05]`.
Gate: every Overview number reproduces from formulas; funnel filters correct; trend renders target line; range toggle recomputes.

## M3 · Findings
Depends on: M1; M6 optional for fix-leverage base-image grouping.
Tasks:
1. `[J6]` KEV/EPSS enrichment -> flags + SLA recompute.
2. `[CALC-FIX-LEVERAGE]`, `[CALC-INTRODUCTION-RATE]`, source rollups, opened/resolved series.
3. PR-check event ingestion for the new-code gate.
4. `[GET /findings/summary]`.
5. Frontend: source cards, opened/resolved, severity, fix leverage, exploit intel, new-code gate `[F-FN-01..06]`.
Gate: fix-leverage groups close the stated counts; KEV/EPSS counts correct; introduction rate matches formula.

## M4 · Supply chain
Depends on: M1.
Tasks:
1. `[J7]` build `package_usage` from SBOM + advisories; `build_posture`; firewall counts.
2. `[GET /supply/lookup]`, `[GET /supply/posture]`.
3. Frontend: dependency lookup, build posture, package firewall, SBOM/VEX `[F-SC-01..04]`.
Gate: lookup returns correct repos/versions/status for a seeded package; advisory banner fires on affected ranges; posture counts populate.

## M5 · Attack paths
Depends on: M2 (deploy context).
Tasks:
1. `[J4]` `[CALC-ATTACK-PATH]` -> `attack_path`, `on_attack_path`, `reaches_tier1`.
2. `[GET /attack-paths]` incl. graph payload.
3. Frontend: path stats, list, trace graph `[F-AP-01..02]`.
Gate: a seeded entry->service->Tier1 chain produces a path; selecting it highlights the trace; act-now on Overview now reflects real paths.

## M6 · Runtime correlation
Depends on: M1; strengthens M2/M5/M7.
Tasks:
1. `[J5]` Defender ARG query -> `runtime_evidence`; ACR/ADO provenance -> `image_build`.
2. `[CALC-RUNTIME-JOIN]` -> `runtime_confirmed` (+ confidence on provenance gap).
3. `[GET /projects/{p}/runtime-confirmed]`.
4. Frontend: Venn lens + caption + runtime-confirmed modal `[F-PR-03,F-PR-06]`.
Gate: Venn sets are mutually exclusive and sum to the union; runtime-confirmed list reconciles to the intersection with base-image remainder explained; modal opens from chip, lens, and caption.

## M7 · Projects
Depends on: M1, M3, M6.
Tasks:
1. Project scoping from the `project` property; `[J11]` review snapshots.
2. `[CALC-RISK-INDEX]` scoped; since-last-review deltas.
3. `[GET /projects]`, `[GET /projects/{p}]`.
4. `[POST /findings/{id}/ticket]` (Jira create, audited); `[J10]` ticket status sync.
5. Frontend: picker, scoped KPIs, deltas, workbench, runtime modal `[F-PR-01..06]`.
Gate: switching project re-scopes all panels; Open ticket creates a Jira issue, links it, moves the row, updates counts, and appends `audit_log`; deltas diff against the last review snapshot.

## M8 · Remediation
Depends on: M3, M7.
Tasks:
1. Seed `sla_policy`; `[CALC-SLA-DUE]`, `[CALC-SLA-COMPLIANCE]`, breach detection + escalation routing.
2. `[CALC-AUTOMATION-RATE]` monthly; aging buckets.
3. Exceptions: `[POST exception]`, `[J12]` expiry/reopen.
4. Autonomy guardrails surface from the executor + `audit_log` `[F-REM-06]`.
5. `[GET /remediation]`; frontend `[F-REM-01..06]`.
Gate: a breached critical escalates and flags; an exception suppresses then auto-reopens at expiry (both logged); automation rate and SLA compliance match formulas; autonomy actions visible and reversible.

## M9 · Engineering
Depends on: M1.
Tasks:
1. `[J8]` contribution rollups `[CALC-NET-LOC]` with exclusions; language breakdown.
2. `[GET /engineering]`, `[GET /engineering/contributors/{id}]`.
3. Frontend: KPIs, LOC trend, languages, contributors master-detail, active repos `[F-EN-01..03]`.
Gate: net LOC excludes generated/vendored/lockfiles; top-5 ranking correct; contributor detail cross-references real tickets/paths.

## M10 · AI inventory
Depends on: M1.
Tasks:
1. `[J9]` `[CALC-AI-DETECTION]` -> `ai_component` + `source=ai` findings.
2. `[GET /ai-inventory]`; frontend `[F-AI-01..02]`.
Gate: AI surfaces detected per repo; LLM-check findings flow through the normal finding lifecycle, SLA, and ticketing.

---

## Cross-cutting acceptance (verify continuously)

- Reads never touch sources; only sync jobs do. (grep the API layer for source clients = none.)
- Every rendered number traces to a formula or stored column.
- Every write appends `audit_log`.
- No secret value is ever stored or returned.
- No em dashes in shipped copy.
- Each milestone is independently demoable on the matching reference view.

## Suggested verification harness

For each milestone, add a fixture set and assert API responses reproduce the reference view's numbers from `spec/04-calculations.md`. For SVG widgets (Venn, funnel, graph), rasterize and pixel-check key regions (the reference lens bug was only catchable visually, not via DOM assertions).
