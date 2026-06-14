# 05 · Sync pipelines

Jobs that populate the data model from sources. All reads in the API hit the model; only these jobs reach sources. Every job is idempotent on a stated key and records a `sync_run` row.

Async discipline: reuse the existing scan control-plane pattern. A trigger returns 202 with background context; the worker is idempotent and safe to retry. For steady state (few repos changed per day) prefer in-process async workers over per-run Kubernetes Jobs; reserve Jobs for full-portfolio sweeps. This mirrors the established CodeGuard control-vs-execution split.

Idempotency: each job writes `sync_run.idempotency_key`. Re-running with the same key is a no-op or a safe upsert. Findings upsert on a natural key (repo + source + advisory/location signature) so the same finding is never duplicated across sweeps.

---

## J1 · Repo and metadata sync (S1)

Trigger: `custom_property_values` and `repository` webhooks (delta), nightly full reconcile.
Idempotency key: `repo-sync:{org}:{sweep_id}` for full; `repo-meta:{repo}:{gh_event_id}` for delta.
Writes: `repo` (inventory + metadata mirror), recompute `metadata_complete`, enqueue CALC-RISK-SCORE for the repo.
Notes: GitHub custom properties are the system of record. The dashboard mirror is read-cache. The metadata-write path (F-IN-03) writes GitHub first, then mirrors.

## J2 · Findings ingestion (S2)

Trigger: scan completion events from the execution plane, per repo.
Idempotency key: `findings:{repo}:{scan_run_id}`.
Writes: upsert `finding` + typed satellite (`sca_finding`/`secret_finding`/`license_finding`). Mark findings absent from the latest successful scan as `resolved` with `resolved_at`. Persist SBOM reference.
Guard: secret findings store location + verified flag only. Reject any payload carrying a secret value.

## J3 · Deployment context (S8)

Trigger: GitOps config repo change, plus nightly.
Idempotency key: `deploy-ctx:{sweep_id}`.
Writes: `repo.deployed`, `repo.internet_facing`, `service_edge`. Then set `finding.deployed`, `finding.reachable` for affected findings.

## J4 · Attack-path detection

Trigger: after J2 + J3 for a sweep.
Idempotency key: `attack-paths:{sweep_id}`.
Writes: `attack_path`, and finding flags `on_attack_path`, `reaches_tier1` per CALC-ATTACK-PATH. Close paths whose weakness finding resolved.

## J5 · Runtime correlation (S3 + S4)

Trigger: nightly (Defender refresh cadence), after J2.
Idempotency key: `runtime:{sweep_id}`.
Steps:
1. ARG query Defender container sub-assessments -> upsert `runtime_evidence`
2. Refresh `image_build` provenance from ACR + ADO
3. Apply CALC-RUNTIME-JOIN -> set `finding.runtime_confirmed`
Writes: `runtime_evidence`, `image_build`, `finding.runtime_confirmed`.

## J6 · Exploit enrichment (S5 + S6)

Trigger: nightly.
Idempotency key: `enrich:{date}`.
Writes: `finding.kev` (KEV membership by CVE), `finding.epss` (EPSS score by CVE). Then recompute `finding.sla_due` (KEV halves window) and re-evaluate `sla_breached`.

## J7 · Supply chain index (S2 SBOM + advisories + S9)

Trigger: after J2, plus nightly advisory refresh.
Idempotency key: `supply:{sweep_id}` / `firewall:{date}`.
Writes: `package_usage` (one row per repo+package+version, with latest/fixed and status), `build_posture` (from S1 workflows/settings), package-firewall counts from S9.

## J8 · Engineering rollups (S1)

Trigger: nightly.
Idempotency key: `eng:{month}:{repo}`.
Writes: `developer`, `contribution` (monthly net_loc/commits/prs/reviews/lang_breakdown per CALC-NET-LOC). Active-repo and active-developer counts derive from `contribution` at read time or a small rollup.

## J9 · AI detection (S2 code pass)

Trigger: per repo on scan.
Idempotency key: `ai:{repo}:{scan_run_id}`.
Writes: `ai_component`, `source=ai` findings for F-AI-02 checks.

## J10 · Ticket sync (S7)

Trigger: nightly + Jira webhook if available.
Idempotency key: `tickets:{date}` / `ticket:{jira_key}:{updated}`.
Writes: `ticket.status`, `owner`, `jira_updated_at`. The create path is a write action (F-PR-05), not this job; this job only reflects status.

## J11 · Metric snapshots

Trigger: weekly (risk index) and monthly (automation rate, SLA compliance, per-source counts, LOC).
Idempotency key: `snapshot:{metric}:{scope}:{period}`.
Writes: `metric_snapshot`. Also writes `review_snapshot` at each project review boundary for F-PR-04 deltas.

## J12 · Exception lifecycle

Trigger: hourly.
Idempotency key: `exceptions:{hour}`.
Action: deactivate exceptions past `expires_at`, reopen their findings, append `audit_log`. While active, an exception suppresses the finding from act-now and SLA breach.

---

## Ordering within a sweep

```
J1 (repos/meta) ─┐
J2 (findings) ───┼─► J3 (deploy ctx) ─► J4 (attack paths) ─┐
                 │                                          ├─► J11 (snapshots)
                 └─► J6 (enrich) ─► (sla)                   │
J5 (runtime) ────────────────────────────────────────────-─┘
J7, J8, J9 run after J2 independently. J10, J12 run on their own cadence.
```

Each job degrades gracefully when an upstream signal is missing (e.g. no provenance -> lower-confidence runtime match) and records that in `sync_run.notes`.
