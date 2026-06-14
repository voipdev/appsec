# 07 · Frontend structure and reference mapping

The reference `reference/codeguard-executive-dashboard.html` is the functional source of truth for the UI. It is one self-contained file: a CSS design system in `<style>`, the markup for all nine views, and a single IIFE `<script>` holding mock data arrays plus render functions. Your production build preserves its behaviour and visual language while replacing mock arrays with API responses and inline renders with components.

## Reference file anatomy

- ~1700 lines, one file, no build step, only an external font CDN with system fallbacks.
- Layout: dark ink left sidebar (9 nav items) plus a light content area. Single light executive theme.
- Design tokens live as CSS variables at `:root` (`--ink`, `--cobalt`, `--crit/high/med/low`, `--good`, spacing via consistent radii, `IBM Plex Sans/Mono`). Reuse these exact tokens in production so the look is identical.
- Each view is a `<section class="view" id="view-*">`; nav toggles the `.on` class. Views: overview, projects, findings, paths, supply, remed, ai, eng, inventory.

## Mock data arrays -> live sources

Replace each top-level const with the matching API response (`spec/06-api-contracts.md`). The shapes were designed to map cleanly.

| Reference const | Replaced by | Notes |
|---|---|---|
| `REPOS` | GET /inventory `.repos` | object per repo: name, tier, exposure, data, owner, web(has_http), crit/high, risk, sast/dast, meta, sca[c,h,m,l], secT/secV, lic |
| `RDETAIL` | GET /inventory/{repo} | per-repo secrets/sca/lic detail |
| `PROJECTS` | GET /projects + /projects/{p} | kpis, deltas, repos, venn{code,run,both,exp}, findings[] with why[] and tk |
| `LIBS`, `QUICK` | GET /supply/lookup | dependency index |
| `NODES`, `PATHS` | GET /attack-paths `.graph`/`.paths` | graph nodes + path chains |
| `DEVS` | GET /engineering/contributors/{id} | per-developer detail |
| `AGING`, `AUTOR` | GET /remediation | aging buckets, automation trend |
| risk series in `renderRisk` | GET /overview `.risk_trend` + `.target` | weekly metric_snapshot |
| `SYN_SCORED` (synthetic heat tiles) | GET /inventory `.heatmap` | real 179-repo risk list; drop the synthetic generator |

## Render functions -> components

Each `render*`/`select*`/`open*` function becomes a component or hook. Behaviour to preserve exactly:

- `renderFunnel` log-scale band heights; hover tooltips per stage.
- `renderRisk` target reference line + first-DAST-sweep annotation + range toggle.
- `renderVenn` true lens geometry. The intersection is a path built from both circle radii (two arcs, both sweep-flag 1). Exclusive zones show `code-both` and `runtime-both`. Caption grid beneath. Lens, caption, and any "Runtime confirmed" chip open the runtime-confirmed modal (`openRtModal`).
- `renderHeat` risk-colored tiles sorted desc; unscored tiles distinct (dashed).
- `renderInventory` new columns: SCA C/H/M/L quad, secrets (verified chip), license; DAST shown not-applicable when `!web`; repo names link to `openRepo`.
- `openRepo` repo detail page (summary header + 4 KPIs + secrets/SCA/license sections), with a back action and the settings gear.
- `openSettings`/save: SAST/DAST toggles (DAST disabled when `!web`) + tier/exposure/data/owner; save calls PATCH endpoints and re-renders.
- `renderWork`/`openTicket` the untracked-findings + tickets workbench; Open ticket calls POST ticket endpoint, moves the row, updates counts.
- `openRtModal` runtime-confirmed list, reached from chip/lens/caption.
- `renderDevList`/`selectDev` contributor master-detail.

## Production component tree (suggested)

```
app/
  layout.tsx              sidebar + topbar (range toggle, sweep status)
  overview/page.tsx       KPIBand, Funnel, RiskTrend, ActNow, StatStrip
  projects/page.tsx       ProjectPicker, ProjectKPIs, CorrelationVenn, ReviewDeltas, Workbench, RuntimeModal
  findings/page.tsx       SourceCards, OpenedResolved, SeverityDist, FixLeverage, ExploitIntel, NewCodeGate
  attack-paths/page.tsx   PathStats, PathList, PathGraph
  supply/page.tsx         DependencyLookup, BuildPosture, PackageFirewall, SbomVex
  remediation/page.tsx    RemKPIs, Aging, SlaPolicy, AutomationTrend, Exceptions, AutonomyGuardrails
  ai-inventory/page.tsx   AiKPIs, AiBom
  engineering/page.tsx    EngKPIs, LocTrend, Languages, Contributors, ActiveRepos
  inventory/page.tsx      Heatmap, Filters, RepoTable, RepoDetail, SettingsModal
components/charts/        Funnel, RiskTrend, Venn, Aging, AutomationTrend, Sparkline, Heatmap, PathGraph (SVG, no chart lib needed; reference draws raw SVG)
lib/api.ts                typed clients for /api/v1/*
```

Server components fetch from the Go API; the interactive widgets (Venn, funnel, graph, modals, filters, settings) are client components. Charts are hand-drawn SVG in the reference and need no charting dependency; port the SVG math directly (it is already responsive via `viewBox`).

## Behaviour parity checklist (port these interactions)

1. Nav switches views; range toggle only on Overview.
2. Funnel/Venn/sparkline/heat tooltips on hover.
3. Inventory filters incl. missing-metadata and no-owner.
4. Repo name -> detail; back returns to list; gear opens settings from list or detail.
5. Settings save updates table + heat map live; DAST blocked on non-HTTP repos.
6. Project switch re-scopes everything and isolates session ticket state.
7. Open ticket moves a finding to the tickets panel and updates counts.
8. Runtime-confirmed chip/lens/caption opens the evidence modal.
9. Esc/backdrop closes modals.

## Visual rules to keep

- No em dashes in any string.
- Numbered steps on flow arrows; orthogonal connectors in diagrams.
- Minimal formatting density; whitespace over chrome. The page is board-facing.
- Keep the single light theme and the IBM Plex + cobalt/ink palette.
