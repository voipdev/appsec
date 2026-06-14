# 06 · API contracts

The Go control plane exposes these read endpoints (serving the data model) and write endpoints (the four audited actions). The Next.js app consumes them. Shapes are indicative JSON; an agent may codegen types from them. All endpoints require an authenticated session (Okta SSO) and enforce that the caller may see the requested scope.

Base: `/api/v1`. All list endpoints support `?range=90d|fy` where a trend or delta applies. Money/counts are integers; rates are 0..1 floats unless suffixed `_pct`.

---

## Reads

### GET /overview
Feeds F-OV-01..05.
```
{
  kpis: { risk_index:int, risk_index_delta:int,
          exploitable_criticals_internet:int, delta:int,
          mttr_critical_days:float, delta_pct:float,
          coverage:{scanned:int,total:int,scanners:[string]} },
  funnel: [ {stage:string,count:int,desc:string} x5 ],
  risk_trend: [ {period:date,value:int} ], target:int,
  act_now: [ {finding_id,ap_id,repo,title,severity,kev:bool,ticket:{key,status}|null} ],
  strip: { sca:{critical,high,medium,low}, secrets:{verified_active,total,revoked_ytd},
           automation_rate:float, sla_compliance:float, exploitable_libs:int }
}
```

### GET /projects
List for the picker. `GET /projects/{project}` for the scoped view (F-PR-02..06).
```
/projects -> [ {project,repo_count,next_review} ]
/projects/{project} -> {
  kpis:{risk_index,open_criticals,open_paths,runtime_confirmed},
  review:{next,last},
  venn:{code,runtime,both,exposed},
  deltas:[ {type:improved|new_risk,text} ],
  repos:[ {repo,exposure,critical,high,risk} ],
  findings:[ {finding_id,title,repo,severity,why:[{kind,label,evidence?}],ticket:{key,status,owner,updated}|null} ]
}
```
`why.kind in (attack_path, kev, runtime_confirmed, secret, posture)`; `runtime_confirmed` carries `evidence` = workload + observation.

### GET /projects/{project}/runtime-confirmed
Feeds F-PR-06 modal.
```
[ {finding_id,title,repo,severity,workload:{cluster,namespace,workload},observation:string,ticket|null} ]
```

### GET /findings/summary
Feeds F-FN-01..06.
```
{ sources:[ {source,count,delta,spark:[int]} ],
  opened_resolved:[ {month,opened,resolved} ],
  severity:{critical,high,medium,low},
  suppression_pct:float,
  fix_leverage:[ {action,closes,repos,state} ],
  exploit:{kev:int,epss_high:int},
  new_code_gate:{blocked:int,secrets:int,criticals:int,introduction_rate:float,prev:float} }
```

### GET /attack-paths
Feeds F-AP-01..02.
```
{ stats:{open,reach_tier1,closed_30d,median_age_days,entry_points:int},
  paths:[ {ap_id,severity,entry,service,asset,asset_class,weakness,status} ],
  graph:{nodes:[{id,kind,label,sub?}],edges:[{from,to,ap_id}]} }
```

### GET /supply/lookup?q=
Feeds F-SC-01. `GET /supply/posture` feeds F-SC-02..04.
```
/supply/lookup?q=jsonwebtoken -> {
  package,ecosystem,latest,advisory:{id,text,range,note}|null,
  rows:[ {repo,version,dependency:direct|transitive,status} ], more:int }
/supply/posture -> { build:{...}, firewall:{...}, sbom:{current,total,vex} }
```

### GET /remediation
Feeds F-REM-01..06.
```
{ kpis:{sla_compliance,automation_rate,open_breaches,active_exceptions},
  aging:[ {bucket,critical,high,medium,low} ],
  sla_policy:[ {severity,internet,internal} ],
  automation_trend:[ {month,rate} ],
  exceptions:[ {finding,control,owner,expires,expiring_soon:bool} ],
  autonomy:{policy:{allowed:[string],approval:[string],blast_radius:[string]},
            recent:[ {time,action,kind:auto|queued} ]} }
```

### GET /engineering
Feeds F-EN-01..03.
```
{ kpis:{net_loc_month,active_repos,active_repos_total,active_devs,prs_per_week},
  loc_trend:[ {month,k} ], languages:[ {lang,pct} ],
  contributors:[ {id,name,team,net_loc,commits} ],
  active_repos:[ {repo,language,commits,contributors,net_loc,security_status} ] }
GET /engineering/contributors/{id} -> {
  name,team,net_loc,commits,prs,reviews,
  languages:[{lang,pct}], repos:[{repo,loc}], focus:[{date,text,ref?}] }
```

### GET /inventory
Feeds F-IN-01..02. `GET /inventory/{repo}` feeds F-IN-04.
```
/inventory -> {
  heatmap:[ {repo,risk|null} ],
  repos:[ {repo,owner|null,tier|null,exposure|null,data|null,
           sast:bool,dast:bool,has_http:bool,
           sca:{critical,high,medium,low},secrets:{total,verified},license:int,
           risk:int|null,metadata_complete:bool} ] }
/inventory/{repo} -> {
  summary:{repo,owner,tier,exposure,data,sast,dast,has_http,last_scan,risk},
  kpis:{risk,sca_total,secrets,secrets_verified,license},
  secrets:[ {type,file,line,verified,first_seen,status} ],
  sca:[ {package,installed,recommended,advisory,kev:bool,severity,fix_state} ],
  licenses:[ {package,license,verdict,resolution} ] }
```

### GET /ai-inventory
Feeds F-AI-01..02.
```
{ kpis:{repos_using_ai,agents_mcp,system_prompts,open_llm_findings},
  bom:[ {repo,surface,components:[string],checks:{label,severity}} ] }
```

---

## Writes (audited)

Each returns the updated resource and appends `audit_log`.

### POST /findings/{id}/ticket
F-PR-05. Creates a Jira issue, links it.
```
req:  {project_key?, summary?, severity}   # defaults derived from finding
resp: {ticket:{key,status:'open',owner:null}}
side: ticket row created, finding linked, audit_log(action='open_ticket')
```

### PATCH /inventory/{repo}/metadata
F-IN-03. Writes GitHub custom properties first, then mirrors.
```
req:  {tier?,exposure?,data_class?,owner?}
resp: {repo with recomputed metadata_complete, risk_score}
rule: writing GitHub is authoritative; on GitHub failure, do not mirror; return error
side: audit_log(action='edit_metadata')
```

### PATCH /inventory/{repo}/scanners
F-IN-03.
```
req:  {sast?:bool, dast?:bool}
rule: dast may be true only if repo.has_http_surface; else 422
resp: {repo}
side: writes sast_enabled/dast_enabled custom properties; audit_log(action='toggle_scanner')
```

### POST /findings/{id}/exception
F-REM-05.
```
req:  {justification, compensating_control, expires_at, owner}
resp: {exception}
side: finding suppressed from act-now/SLA while active; audit_log(action='accept_exception')
```

---

## Errors and conventions

- 401 unauthenticated, 403 out-of-scope, 422 validation (e.g. DAST on non-HTTP repo), 409 idempotency conflict.
- All list responses are pre-aggregated server-side. The client does no severity math; it renders.
- Timestamps ISO 8601 UTC. The client localizes.
