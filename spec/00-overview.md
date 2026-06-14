# 00 · System overview

## Purpose

CodeGuard is an application security intelligence platform that continuously scans the repository portfolio and prioritizes findings by real-world exploitability rather than raw severity. This dashboard is the executive and operational surface over that platform. Primary audiences: security leadership, engineering leadership, and the board. Secondary: per-project security reviews run by the security team with service owners.

The differentiating thesis, which every feature serves: a finding only matters if it is in deployed code, reachable at runtime, on a path to data that matters, and ideally corroborated by runtime observation. The dashboard makes that funnel visible and turns the small surviving set into tracked, often auto-remediated work.

## Scope of this build

In scope:
- Aggregation, correlation, scoring, and trend computation over scanner output and context signals
- Nine views: Overview, Projects, Findings, Attack paths, Supply chain, Remediation, AI inventory, Engineering, Inventory (with per-repo detail)
- A small set of write actions: open ticket, edit repo metadata, toggle SAST/DAST, accept exception
- Sync jobs that populate the canonical data model from sources

Out of scope (provided by the existing platform, consume only):
- The scanners themselves (SCA, SAST, DAST, secret, license engines)
- Repository cloning and the scan execution plane
- The autonomous remediation executor (this dashboard surfaces and governs it, does not implement the executor)

## Non-goals

- Not a ticketing system. Tickets live in Jira. The dashboard opens and reflects them.
- Not a SIEM. Sumo Logic or equivalent owns audit at the org level. The dashboard keeps its own action `audit_log` for platform actions only.
- Not a real-time console. Data refreshes on sweep cadence (daily full, plus event-driven deltas). Sub-minute freshness is not a requirement.

## System context

```
GitHub Enterprise Cloud ─┐
Scanners (SCA/SAST/DAST/ │
  secret/license)        │
Microsoft Defender ──────┼──► Sync jobs ──► PostgreSQL ──► Go API ──► Next.js dashboard
ACR build provenance     │     (idempotent)   (canonical      (read   (reference HTML
KEV / EPSS feeds         │                     model)          model)   defines behaviour)
Jira ────────────────────┘
```

Reads never touch sources. Sources are reached only by sync jobs. The API serves the data model.

## Key platform facts to respect

- Repos under management: ~179 at time of writing. Design for low thousands.
- SCA, secret, and license scanning run on every repo. SAST is opt-in per repo. DAST applies only to repos with an HTTP surface.
- Metadata (tier, exposure, data class, owner, project) is set as GitHub custom properties and is the system of record. Risk scoring requires it; unscored repos are surfaced, not hidden.
- The scan control plane already separates control from execution and uses a 202 plus background-context async pattern with per-repo idempotency in a `scan_runs` table. Sync jobs follow the same discipline.
