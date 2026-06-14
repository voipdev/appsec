# 03 · Data model

Canonical PostgreSQL schema. All views read from here. Types are indicative; an agent may map to the project's migration conventions. Enums use the vocabularies in `spec/01-features.md`.

Conventions: `id` is uuid pk unless noted. `*_at` are `timestamptz`. Soft state via status columns, not deletes, except where a source hard-deletes. Every write-action table change appends to `audit_log`.

---

## Core

### repo
```
id, gh_id, name, default_branch, visibility, archived bool, has_http_surface bool,
deployed bool, internet_facing bool, pushed_at,
-- metadata mirror (system of record is GitHub custom properties)
tier int null, exposure enum null, data_class enum null, owner text null, project text null,
sast_enabled bool, dast_enabled bool,
risk_score int null,            -- CALC-RISK-SCORE, null when unscored
metadata_complete bool,         -- tier && exposure && data_class all set
last_scan_at,
created_at, updated_at
```
Indexes: project, owner, (metadata_complete), (risk_score desc).

### finding
The normalized parent for every finding regardless of source.
```
id, repo_id fk, source enum(sca|sast|dast|secret|license|ai),
severity enum, title text, advisory_id text null, cwe text null,
status enum(open|in_progress|resolved|accepted), 
-- context flags, set by sync/correlation jobs
deployed bool, reachable bool, on_attack_path bool, reaches_tier1 bool,
runtime_confirmed bool, kev bool, epss numeric null,
-- lifecycle
first_seen, resolved_at null, sla_due null, sla_breached bool,
fix_group_id fk null,           -- CALC-FIX-LEVERAGE grouping
created_at, updated_at
```
Indexes: (repo_id), (source), (severity), (status), (runtime_confirmed), (kev), (on_attack_path, reaches_tier1), (sla_due).

### sca_finding (1:1 with finding where source=sca)
```
finding_id fk, package text, ecosystem text, installed_version text,
fixed_version text null, direct bool, manifest_path text
```

### secret_finding (1:1 where source=secret)
```
finding_id fk, detector_type text, file text, line int,
in_git_history bool, verified bool, first_commit_sha text,
secret_status enum(active|revoked|rotating)
-- NO secret value column, ever
```

### license_finding (1:1 where source=license)
```
finding_id fk, package text, license_id text, distribution_context text,
verdict enum(denied|flagged|allowed), resolution text
```

### ai_component (where source=ai context)
```
id, repo_id fk, surface text,        -- e.g. 'Claude API', 'Claude Agent SDK', 'GPT-4o'
components text[],                    -- ['system prompt','tools:6','RAG']
check_summary text
```

---

## Supply chain

### package_usage
The dependency index for F-SC-01 lookup. One row per (repo, package, version).
```
id, repo_id fk, package text, ecosystem text, version text,
direct bool, latest_version text, fixed_version text null,
status enum(current|outdated|vulnerable)
```
Index: (package), (package, status).

### sbom
```
id, repo_id fk, format enum(spdx|cyclonedx), generated_at, sweep_id fk
```

### build_posture
```
id, repo_id fk, unpinned_actions int, prt_misuse int, pat_pending_oidc int,
runner_exposure int, evaluated_at
```

### image_build (provenance, S4)
```
id, digest text, image_repo text, commit_sha text, built_at
```
Index: (digest).

### runtime_evidence (S3)
```
id, digest text, cve text, package text, version text,
cluster text, namespace text, workload text, internet_facing bool, observed_at
```
Index: (cve, package), (digest).

---

## Attack paths

### attack_path
```
id, entry enum(internet|partner|vpn), service_repo_id fk, asset text, asset_class enum,
weakness_finding_id fk, status enum(open|closed), opened_at, closed_at null
```

### service_edge (for graph + reachability)
```
id, from_repo_id fk, to_repo_id fk null, to_asset text null, kind text
```

---

## Remediation

### ticket
```
id, finding_id fk, jira_key text, status enum(open|in_progress|in_review|blocked|done),
owner text, opened_by enum(system|user), opened_at, jira_updated_at
```

### exception
```
id, finding_id fk, owner text, justification text, compensating_control text,
created_at, expires_at, active bool
```
Job deactivates and reopens finding at expires_at.

### sla_policy
```
id, severity enum, exposure enum, days int
```
Seed with the matrix in CALC-SLA-DUE. KEV halving is applied at compute time, not stored here.

---

## Engineering

### developer
```
id, gh_login text, display_name text, team text
```

### contribution (monthly rollup per developer per repo)
```
id, developer_id fk, repo_id fk, month date,
net_loc int, commits int, prs_merged int, reviews int, lang_breakdown jsonb
```
Index: (month), (developer_id, month).

---

## Time series and snapshots

### metric_snapshot
Weekly/monthly stored values so trends do not recompute history each load.
```
id, metric text,            -- 'risk_index','automation_rate','open_by_source', etc.
scope text,                 -- 'global' or 'project:atlas'
period date, value numeric, breakdown jsonb null
```
Index: (metric, scope, period).

### review_snapshot (for F-PR-04 deltas)
```
id, project text, taken_at,
findings_state jsonb,       -- counts and ids needed to diff against next review
paths_state jsonb
```

---

## Operations

### scan_runs (reuse existing pattern; referenced for idempotency)
```
id, repo_id fk, scan_type text, sweep_id fk, idempotency_key text unique,
status enum, started_at, finished_at
```

### sync_run (per sync job execution)
```
id, job text, source text, idempotency_key text unique,
status enum(running|ok|partial|failed), cursor text null, started_at, finished_at, notes text
```

### audit_log
```
id, actor enum(system|user), actor_id text null, action text,
target_type text, target_id text, reversible bool, detail jsonb, created_at
```
Every write action and every autonomous action appends here.

---

## Derivation summary (where computed values live)

| Value | Stored on | Computed by |
|---|---|---|
| repo.risk_score | repo | CALC-RISK-SCORE, on metadata or finding change |
| finding context flags | finding | correlation jobs (deployment, reachability, attack-path, runtime) |
| finding.kev / epss | finding | KEV/EPSS enrichment job |
| finding.sla_due | finding | CALC-SLA-DUE on detection or policy change |
| composite risk index series | metric_snapshot | weekly job, CALC-RISK-INDEX |
| automation rate, SLA compliance series | metric_snapshot | monthly job |
| package_usage.status | package_usage | SCA + advisory enrichment |
| runtime_confirmed | finding | CALC-RUNTIME-JOIN |
