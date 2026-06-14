# 04 · Calculations

Deterministic definitions. Every number in the UI traces to one of these or to a stored column. Implement exactly. Where the reference HTML uses a simplified placeholder, the production formula here governs and is noted.

Severity weights used throughout (tune in config, these are defaults):
```
W_severity = { critical: 10, high: 6, medium: 3, low: 1 }
W_exposure = { internet: 1.0, partner: 0.7, internal: 0.4 }
W_data     = { pii: 1.0, financial: 1.0, internal: 0.5, public: 0.2 }
```

---

## CALC-RISK-SCORE (per repo, 0..100, higher = worse)

Only computed when `metadata_complete = true`. Else `risk_score = null` (repo renders as unscored).

```
raw = sum_over_open_findings( W_severity[sev]
        * (1 + 1.0*runtime_confirmed + 0.5*on_attack_path + 0.5*kev) )
ctx = W_exposure[exposure] * W_data[data_class]
score = round( 100 * (1 - exp( -k * raw * ctx )) )      # k tuned so a typical Tier1 internet repo lands 70-95
```
Saturating exponential keeps scores in range without a hard clamp distorting the top. Recompute on any finding or metadata change for the repo.

Note: the reference HTML uses `min(95, 20 + crit*25 + high*4)` as a stand-in when a repo first becomes scored. Replace with the above.

Heat-map color bands (F-IN-01): `>=70 critical`, `50..69 elevated`, `30..49 moderate`, `<30 low`, `null = unscored`.

---

## CALC-RISK-INDEX (portfolio or project, 0..100, higher = worse)

Exposure-weighted mean of repo risk scores over scored repos in scope.
```
index = round( sum( risk_score_r * W_exposure[exposure_r] )
               / sum( W_exposure[exposure_r] ) )
```
Stored weekly to `metric_snapshot(metric='risk_index', scope=...)`. The Overview trend and the project KPI both read this. The FY target line is a configured constant.

---

## CALC-FUNNEL (five stages, counts)

Successive filters over open findings in scope.
```
stage1 open           = count(status=open)
stage2 deployed       = count(open AND deployed)
stage3 reachable      = count(open AND deployed AND reachable)        # reachable corroborated by runtime where available
stage4 on_attack_path = count(open AND on_attack_path)
stage5 act_now        = count(open AND on_attack_path AND reaches_tier1)
```
`deployed`, `reachable` from S8 deployment context. `on_attack_path`, `reaches_tier1` from CALC-ATTACK-PATH. Band heights are log scale; values are the counts.

---

## CALC-NOISE-SUPPRESSION (Findings, F-FN-03)

Share of raw findings that never reach an engineer queue because context rules suppress them (undeployed, unreachable, dev-only dependency).
```
suppression_rate = 1 - (stage2_deployed_total / stage1_open_total)   # over all sources
```
Report as a percentage. The reference shows ~94%.

---

## CALC-RUNTIME-JOIN (sets the runtime_confirmed flag; F-PR-03, F-PR-06)

A code finding is runtime-confirmed when the same vulnerability is observed running.

High-confidence path (preferred):
```
runtime_confirmed = exists runtime_evidence re where
    re.cve = finding.advisory_id_cve
  AND re.package = sca_finding.package
  AND re.digest IN ( select digest from image_build where commit_sha in repo's deployed commits )
```
Provenance (image_build, S4) closes digest -> repo. Without provenance, fall back to `cve + package + image_repo matches repo` and mark lower confidence.

Venn sets for a project:
```
code  = count(open AND reachable AND source in (sca,sast,dast))     # reachable code findings
runtime = count(distinct runtime_evidence in scope)                  # Defender observations mapped to scope
both  = count(open AND runtime_confirmed in scope)
code_only = code - both
runtime_only = runtime - both
```
The three regions are mutually exclusive. `runtime_only` is dominated by OS/base-image CVEs that have no corresponding source finding; attribute them to the base-image layer in the UI.

---

## CALC-ATTACK-PATH (F-AP-02, drives reaches_tier1)

A path is a chain entry -> service -> asset.
```
A finding f puts its repo on an attack path when ALL hold:
  1. f.reachable                                  (runtime-reachable code)
  2. f.repo is internet_facing OR reachable via service_edge from an internet_facing service
  3. there exists a service_edge or data binding from f.repo to a classified asset
reaches_tier1 = the reached asset.asset_class in (pii, financial)   # Tier 1 data classes
```
Path open while the weakness finding is open. Median open age and closed-in-30-days come from `attack_path.opened_at/closed_at`.

---

## CALC-SLA-DUE (F-REM-02)

```
base_days = sla_policy[severity][exposure]      # matrix below
if finding.kev: base_days = ceil(base_days / 2)
sla_due = first_seen + base_days
```
Default matrix (days):
```
              internet  internal(partner uses internal+ or its own column)
critical          7        14
high             30        60
medium           90       120
low             180     best-effort (no due date)
```
`sla_breached = (status=open AND now > sla_due AND not covered by active exception)`. On breach, route escalation to the owning team lead and set the flag.

---

## CALC-SLA-COMPLIANCE (F-REM-01, Overview strip)

Over criticals resolved (or currently within window) in the period:
```
compliance = resolved_within_sla_count / (resolved_within_sla_count + breached_count)
```
Report as percentage. Compute per period for the trend; the headline uses the current period.

---

## CALC-AUTOMATION-RATE (F-REM-04, Overview strip)

Share of findings closed with no human action in the period.
```
automation_rate = auto_closed_count / total_closed_count
```
`auto_closed` = resolved by a finding whose closing ticket/PR was opened_by=system and merged without human commits, plus findings closed by base-image rebuilds attributed to the executor. Stored monthly.

---

## CALC-INTRODUCTION-RATE (F-FN-06)

Leading indicator of newly introduced risk.
```
introduction_rate = (new_critical_findings + new_secret_findings in period)
                    / (prs_merged in period) * 100
```
Per 100 PRs. `new_*` counts findings whose `first_seen` falls in the period and whose introducing commit is in a merged PR.

---

## CALC-FIX-LEVERAGE (F-FN-04)

Group open findings by the single remediation that closes them, rank by count closed.
```
group key options:
  base_image_rebuild:<image>     -> all findings whose package is in that base image layer
  package_upgrade:<pkg>@<fixed>  -> all sca_findings on pkg below fixed_version
  dependency_removal:<pkg>       -> findings on an unused dependency
  secret_rotation:<finding>      -> a verified secret
closes = count(findings in group)
repos  = count(distinct repo in group)
```
Persist the chosen group on `finding.fix_group_id`. Surface fix state from the executor (auto-PR open/staged, proposed, in progress).

---

## CALC-NET-LOC (F-EN-02, F-EN-03)

```
net_loc = sum(additions) - sum(deletions)
exclude paths matching: generated globs (e.g. **/*.pb.go, **/dist/**, **/build/**),
        vendored (**/vendor/**, **/node_modules/**),
        lockfiles (package-lock.json, go.sum, poetry.lock, ...)
```
Computed monthly per developer per repo into `contribution`. Language breakdown from the per-commit file extensions (or `GET languages` weighted by changed bytes).

---

## CALC-AI-DETECTION (F-AI-01)

Static signals over repo source on each sweep:
```
model call:   import/usage of known SDKs (anthropic, openai, google-genai, bedrock, ...)
              or HTTP calls to known model endpoints
agent:        use of agent frameworks/SDKs (Claude Agent SDK, etc.)
mcp server:   MCP server scaffolding / tool registration
system prompt: long string constants assigned to prompt/system roles
rag:          embedding + vector store usage
```
Emit `ai_component` rows and `source=ai` findings for the LLM checks in F-AI-02.

---

## Reproducibility check

For any rendered number, an agent (or auditor) must be able to point to either:
1. a stored column populated by a named sync job, or
2. one formula above with named inputs.

If a UI value cannot be traced this way, it is a bug.
