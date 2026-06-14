# 01 · Feature list and acceptance criteria

Each feature has a stable ID. `plan/milestones.md` sequences them. Acceptance criteria are the definition of done. Where a number is shown, it must reproduce from `spec/04-calculations.md`.

Severity vocabulary everywhere: `critical`, `high`, `medium`, `low`. Exposure vocabulary: `internet`, `partner`, `internal`. Data class: `pii`, `financial`, `internal`, `public`.

---

## Overview (view: Overview)

### F-OV-01 KPI band
Four headline KPIs: composite risk index, exploitable criticals on internet-facing assets, median time to fix a critical, scan coverage.
- AC1: each KPI shows current value and delta versus the first period in range
- AC2: composite risk index uses CALC-RISK-INDEX; coverage shows scanned/total repos and the active scanner set
- AC3: time range toggle (90 days, FY) re-computes deltas

### F-OV-02 Prioritization funnel
Five-stage funnel: open findings, in deployed services, reachable at runtime, on attack paths, act now (reach Tier 1 data). Log-scale band heights.
- AC1: each stage count comes from CALC-FUNNEL stage filters
- AC2: hovering a stage shows count and the filter description
- AC3: stage 3 (reachable) is corroborated by Defender runtime evidence where available

### F-OV-03 Composite risk trend
Weekly composite risk index time series with an FY target reference line and an annotation for the first full DAST sweep.
- AC1: series is the stored weekly snapshot of CALC-RISK-INDEX
- AC2: target line renders at the configured FY target
- AC3: range toggle switches between trailing 13 weeks and full FY

### F-OV-04 Act now list
The findings that sit on open attack paths reaching Tier 1 data, with KEV badge where applicable and ticket status.
- AC1: list = findings where `on_attack_path AND reaches_tier1 AND status != resolved`
- AC2: each row links to its ticket; KEV rows carry the badge
- AC3: ordered by severity then path age

### F-OV-05 Quiet stats and SCA/secret strip
Severity-split SCA counts, secrets in code (verified active, total, revoked YTD), automation rate, SLA compliance, exploitable-advisory pointer.
- AC1: SCA counts split critical/high/medium/low from `sca_finding`
- AC2: verified-active secret count = secrets where `verified AND status=active`
- AC3: automation rate uses CALC-AUTOMATION-RATE; SLA compliance uses CALC-SLA-COMPLIANCE

---

## Projects (view: Projects)

### F-PR-01 Project scoping
Projects are derived from the `project` GitHub custom property. A picker lists projects with repo counts. Everything on the view is scoped to the selected project.
- AC1: project set = distinct non-null `project` property values
- AC2: switching project re-scopes KPIs, correlation, repos, findings, tickets
- AC3: per-project state (newly opened tickets in session) is isolated

### F-PR-02 Scoped KPIs and review header
Project risk index, open criticals, open attack paths, runtime-confirmed count, plus next review date.
- AC1: project risk index = CALC-RISK-INDEX scoped to project repos
- AC2: review date comes from `project.next_review`

### F-PR-03 Code-to-runtime correlation (Venn)
Two-set diagram: reachable code findings vs Defender runtime observations, with the intersection drawn as a true lens and exclusive counts in each zone.
- AC1: code = count of reachable code findings in scope; runtime = count of Defender runtime findings in scope; both = intersection per CALC-RUNTIME-JOIN
- AC2: exclusive zones render `code - both` and `runtime - both`; the three regions are mutually exclusive and sum to the union
- AC3: lens, caption, and any "Runtime confirmed" chip open the runtime-confirmed list (F-PR-06)

### F-PR-04 Since-last-review deltas
What improved and what is new since the previous review date.
- AC1: deltas computed by comparing current finding/path state against the snapshot at `project.last_review`
- AC2: each delta tagged improved or new-risk

### F-PR-05 Findings and ticket workbench
Two panels: actionable findings without a ticket (with an Open ticket action), and tickets with live status.
- AC1: untracked = actionable findings in scope where no linked ticket exists
- AC2: Open ticket creates a Jira ticket, links it, moves the row to the tickets panel, appends to `audit_log`
- AC3: tickets panel shows id, finding, status (synced from Jira), owner, last update
- AC4: criticals are auto-ticketed at detection; the empty state reads that everything actionable is ticketed

### F-PR-06 Runtime-confirmed list
A modal listing exactly which findings are confirmed in runtime for the project, with the Defender evidence trail and ticket status.
- AC1: list = findings where `runtime_confirmed = true` in scope
- AC2: each row shows workload reference (cluster/namespace/workload), what Defender observed, and ticket chip or "No ticket yet"
- AC3: reconciles to the Venn intersection count; any remainder is explained as base-image/OS-layer CVEs

---

## Findings (view: Findings)

### F-FN-01 Per-scanner rollups
Five source cards (SCA, SAST, DAST, license, secrets) with current count, delta, and a sparkline.
- AC1: counts and deltas per source from `finding` grouped by `source`
- AC2: sparkline is the stored monthly count series

### F-FN-02 Opened vs resolved
Monthly opened vs resolved across all sources.
- AC1: opened = findings with `first_seen` in month; resolved = findings with `resolved_at` in month

### F-FN-03 Severity distribution and noise-filtered stat
Open findings by severity, plus the share of raw findings suppressed by context rules.
- AC1: suppression rate = CALC-NOISE-SUPPRESSION

### F-FN-04 Fix leverage
Backlog grouped by the remediation that closes it (base image rebuild, package upgrade, dependency removal, secret rotation), with counts closed and repos affected.
- AC1: grouping uses CALC-FIX-LEVERAGE
- AC2: rows show fix state (auto-PR open/staged, proposed, in progress)

### F-FN-05 Exploit intelligence
KEV count, EPSS-at-or-above-threshold count, enrichment cadence.
- AC1: KEV count = findings with `kev = true`; EPSS count = findings with `epss >= 0.5`
- AC2: KEV findings carry a halved SLA (see F-REM-02)

### F-FN-06 New-code gate
PRs blocked this month, of which secrets/criticals, and the introduction rate per 100 PRs with trend.
- AC1: introduction rate = CALC-INTRODUCTION-RATE
- AC2: counts come from the PR-check event log

---

## Attack paths (view: Attack paths)

### F-AP-01 Path stats
Open paths, paths reaching Tier 1, closed in last 30 days, median open age, monitored entry points.

### F-AP-02 Path list and trace
Selectable list of Tier 1 paths; selecting one traces entry point -> exposed service -> data reached on a graph, labelling the weakness.
- AC1: a path = a chain `entry -> service -> asset` where the service has a reachable finding and the asset is classified data
- AC2: path detection uses CALC-ATTACK-PATH
- AC3: selecting a path highlights its nodes and edges, dims the rest

---

## Supply chain (view: Supply chain)

### F-SC-01 Dependency lookup
Type a library, get every repo running it and at what version, with vulnerability status and an advisory banner when applicable.
- AC1: index covers all repos; lookup returns repo, version, direct/transitive, status (current/outdated/vulnerable)
- AC2: advisory banner shows when a known advisory affects installed versions in scope
- AC3: results reconcile installed vs latest vs fixed version

### F-SC-02 Build pipeline posture
Unpinned third-party Actions, `pull_request_target` misuse, PATs pending OIDC migration, self-hosted runner exposure.
- AC1: signals come from the GitHub Actions workflow and settings sync

### F-SC-03 Package firewall
Quarantined packages this period, split by reason (typosquat, brand-new, suspicious installer), blocked installs.
- AC1: counts from the registry-proxy quarantine log

### F-SC-04 SBOM and VEX
SBOM currency per repo, formats, VEX statements published.
- AC1: SBOM currency = repos with an SBOM generated on the latest sweep / total
- AC2: VEX count = published not-exploitable determinations

---

## Remediation (view: Remediation)

### F-REM-01 Remediation KPIs
Criticals fixed within SLA, closures fully automated, open SLA breaches, active exceptions.

### F-REM-02 SLA engine
Per-finding SLA from a severity-by-exposure matrix; KEV halves the window; clock starts at detection; breaches auto-escalate.
- AC1: due date = CALC-SLA-DUE
- AC2: a breached finding sets `sla_breached` and triggers escalation routing to the owning team lead
- AC3: compliance percentage = CALC-SLA-COMPLIANCE

### F-REM-03 Backlog aging
Open findings bucketed 0-7, 8-30, 31-90, 90+ days, stacked by severity.
- AC1: bucket by `now - first_seen`

### F-REM-04 Automation rate trend
Monthly share of findings closed with no human action.
- AC1: CALC-AUTOMATION-RATE per month

### F-REM-05 Exceptions
Accepted risk with owner, compensating control, expiry. Expired exceptions auto-reopen the finding.
- AC1: an active exception suppresses the finding from act-now and SLA breach while in force
- AC2: at `expires_at`, the exception deactivates and the finding reopens; both logged

### F-REM-06 Autonomy guardrails
Policy of what the autonomous executor may do unattended, blast-radius limits, and an audit trail of recent autonomous actions.
- AC1: allow-list (dependency patch PRs behind passing tests, ticket creation/routing, secret revocation requests, base image rebuilds) vs approval-required (code changes beyond manifests, prod config, anything touching Tier 1 data paths)
- AC2: blast radius enforced: max auto-merges per repo per day (configurable), every action reversible, global kill switch
- AC3: every autonomous action appended to `audit_log` with actor=system, reversible flag, and outcome

---

## Engineering (view: Engineering)

### F-EN-01 Activity KPIs
Net LOC this month, active repos (>=1 merged PR in 30d), active developers, median PRs merged per week.

### F-EN-02 Net LOC trend and language breakdown
Monthly net LOC (adds minus deletes, excluding generated/vendored/lockfiles) and language share over trailing 90 days.
- AC1: LOC exclusions defined in CALC-NET-LOC

### F-EN-03 Top contributors with detail
Top 5 by net LOC (30d). Selecting a developer shows net LOC, commits, PRs, reviews, language breakdown, top repos by LOC, and recent focus items.
- AC1: ranking and per-developer stats from `contribution`
- AC2: focus items cross-reference attack paths/tickets the developer is driving
- AC3: panel framing avoids individual surveillance tone; LOC excludes generated code (note shown)

---

## Inventory (view: Inventory, plus repo detail)

### F-IN-01 Portfolio heat map
All repos as risk-colored tiles sorted by risk; unscored repos rendered distinctly.
- AC1: color bands from CALC-RISK-SCORE; unscored repos shown as a distinct tile state

### F-IN-02 Repo table
Per-repo: owner, context (tier/exposure/data), SAST/DAST state, SCA C/H/M/L, secrets, license violations, risk score. Filters: all, Tier 1, internet-facing, holds PII, has criticals, missing metadata, no owner.
- AC1: DAST shown as not-applicable for repos without an HTTP surface
- AC2: missing-metadata and no-owner filters surface governance gaps
- AC3: repo names link to detail

### F-IN-03 Repo settings
Modal to toggle SAST, toggle DAST (disabled when no HTTP surface), and set tier/exposure/data/owner.
- AC1: saving writes GitHub custom properties (system of record) and updates the data model
- AC2: setting all of tier+exposure+data makes the repo scored; clearing any unscored
- AC3: DAST cannot be enabled on a repo without an HTTP surface
- AC4: each save appends to `audit_log`

### F-IN-04 Repo detail
Summary header (owner, context, scanners, last scan) plus four KPIs and three sections: secrets (TruffleHog: type, file:line, verified, first seen, status), SCA (installed vs recommended version, advisory, severity, fix path), license obligations (package, license, policy verdict, resolution).
- AC1: secret rows show exact file and line and the verified flag; never the secret value
- AC2: SCA rows show installed, recommended (fixed), and advisory id with KEV tag where present
- AC3: license rows show the policy verdict (denied for copyleft in distributed code, flagged for weak-copyleft linking review)

---

## AI inventory (view: AI inventory)

### F-AI-01 AI BOM
Inventory of repos using models, agents, MCP servers, and system prompts, extracted from code on each sweep.
- AC1: detection rules in CALC-AI-DETECTION
- AC2: per-repo: AI surface (model/SDK), components (prompt, tools, agent, RAG), and check results

### F-AI-02 LLM-specific checks
OWASP LLM Top 10 oriented checks on AI surfaces: prompt-injection paths, tool permission scope, unpinned model versions, secrets in prompt configs, ungoverned agent egress.
- AC1: findings of `source = ai` flow through the same finding lifecycle, SLA, and ticketing
