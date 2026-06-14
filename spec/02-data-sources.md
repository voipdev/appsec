# 02 · Data sources

Every external source, the exact fields the dashboard needs, the access path, and the auth model. Sources are reached only by sync jobs (`spec/05-sync-pipelines.md`), never at request time.

Auth principle: Azure Workload Identity (federated, no static secrets) for all Azure and ACR access. GitHub App installation token for GitHub. Jira via a service connection. KEV/EPSS are public feeds over egress through the NAT Gateway.

---

## S1 · GitHub Enterprise Cloud

Primary source for repositories, metadata, engineering activity, and build posture. Org is on GitHub Enterprise Cloud with Okta SAML SSO.

Access: GitHub App (installation token), least-privilege permissions: Contents (read), Metadata (read), Pull requests (read), Administration (read for properties and settings; read-write only on the metadata-write path), Actions (read), Custom properties (read-write).

Fields needed:

| Purpose | Endpoint | Fields |
|---|---|---|
| Repo inventory | `GET /orgs/{org}/repos` | name, id, default_branch, visibility, archived, pushed_at |
| Metadata (system of record) | `GET /orgs/{org}/properties/values`, `PATCH /orgs/{org}/properties/values` | tier, exposure, data_class, owner, project, sast_enabled, dast_enabled |
| Metadata schema | `GET/PUT /orgs/{org}/properties/schema` | property definitions, allowed values, required flag |
| Commits / LOC | `GET /repos/{o}/{r}/commits`, `GET /repos/{o}/{r}/stats/contributors` | author, date, additions, deletions |
| Pull requests | `GET /repos/{o}/{r}/pulls?state=all` | author, merged_at, created_at, number |
| Languages | `GET /repos/{o}/{r}/languages` | language byte counts |
| Build posture | `.github/workflows/*` via Contents, repo settings | action pins, `pull_request_target` triggers, runner labels |
| Push protection / secret events | secret scanning + push protection APIs | blocked-push events, alert validity |

Webhook (preferred over polling for freshness):
- `custom_property_values` -> metadata changed
- `push`, `pull_request` -> engineering activity and new-code gate
- `repository` -> created/archived

Define metadata schema as custom properties: `tier` (single-select 1/2/3), `exposure` (single-select internet/partner/internal), `data_class` (single-select pii/financial/internal/public), `owner` (string or single-select team), `project` (string), `sast_enabled` (true/false), `dast_enabled` (true/false). Mark tier/exposure/data_class effectively required via governance, but the dashboard must tolerate unset values and surface them.

---

## S2 · Scanners (existing platform output)

The scan execution plane produces normalized findings. Consume its output store or result API. Do not re-run scanners.

| Scanner | Per-finding fields needed |
|---|---|
| SCA | package, ecosystem, installed_version, fixed_version, advisory_id (CVE/GHSA), severity, direct_or_transitive, repo, manifest_path |
| SAST | rule_id, message, file, line, severity, repo, cwe |
| DAST | rule_id, endpoint, method, severity, repo, evidence |
| Secret (TruffleHog) | detector_type, file, line, in_git_history (bool), verified (bool), first_commit_sha, first_seen, repo. Never the secret value. |
| License | package, license_id (SPDX), repo, distribution_context |

All findings normalize into `finding` plus a typed satellite table (`sca_finding`, `secret_finding`, `license_finding`). Verified secret means the credential authenticated against its provider; persist the flag, not the credential.

SBOM: the SCA pass emits an SBOM per repo (SPDX and/or CycloneDX). It carries the dependency graph and declared licenses including transitive and container-layer packages. This feeds the supply chain index and license evaluation.

---

## S3 · Microsoft Defender for Cloud

Source of runtime evidence for the code-to-runtime correlation. Query via Azure Resource Graph (`securityresources` table), not the portal.

Fields needed (container vulnerability sub-assessments and exposure):
- assessed image digest
- CVE id and affected package and version
- the running resource (AKS cluster, namespace, workload) and image repository
- exposure signal (internet-facing workload, exposed endpoint)

Access: Azure Workload Identity with Security Reader on the relevant subscriptions. ARG query paginated, run on sweep cadence.

The join that produces `runtime_confirmed` needs CVE plus package plus image digest. See CALC-RUNTIME-JOIN and S4.

---

## S4 · ACR build provenance

Closes the repo-to-image gap so a Defender observation on an image digest maps back to a repo and commit.

Fields needed: image repository, tag, digest, and the source commit / build that produced it. Source from ACR metadata and the Azure DevOps build that pushed the image (build tags or an OCI provenance/attestation if present).

Access: Azure Workload Identity, AcrPull plus pipeline metadata read.

Persist as `image_build (digest, repo, commit_sha, built_at)`. Without this, runtime correlation degrades to package-name matching, which is weaker. Treat provenance as required for high-confidence correlation.

---

## S5 · CISA KEV feed

Known Exploited Vulnerabilities catalog. Public JSON.

Field needed: the set of CVE ids in the catalog (plus date added). Used to set `finding.kev` and to halve SLA windows.

Access: public HTTPS over NAT egress. Refresh nightly. Cache the catalog; mark findings by membership.

---

## S6 · EPSS feed (FIRST.org)

Exploit Prediction Scoring System. Public CSV/API.

Field needed: CVE id -> probability (0..1). Used to set `finding.epss` and to inform prioritization thresholds.

Access: public HTTPS over NAT egress. Refresh nightly.

---

## S7 · Jira

Ticket system of record. The dashboard opens tickets and reflects their status; it does not own ticket state.

Fields needed:
- create: project key, issue type, summary, description (with finding link and evidence), labels, severity field
- read/sync: issue key, status, assignee, updated

Access: service connection (OAuth or a scoped token held by the control plane, not exposed to the browser). Status sync on cadence plus webhook if available.

---

## S8 · Deployment context (reachability and exposure)

Determines which repos are deployed, which services are internet-facing, and which findings are reachable. Sources, in order of preference:
1. Deploy manifests in the GitOps config repo (what is actually deployed, to which cluster, with which ingress)
2. Service mesh or ingress config (internet-facing determination, service-to-service edges)
3. Defender exposure signal (S3) as corroboration

Fields needed: repo -> deployed (bool), service -> internet_facing (bool), service-to-service edges (for attack-path graph), endpoint exposure.

This source set powers the funnel stages 2-4 and attack-path detection. Where signals are missing, degrade gracefully and mark confidence.

---

## S9 · Registry proxy / package firewall (existing control)

Source for F-SC-03. Consume the quarantine and block log from the registry proxy that fronts package installs.

Fields needed: package, version, reason (typosquat/new/suspicious-installer), action (quarantined/blocked), timestamp.

---

## Source-to-feature map

| Feature area | Sources |
|---|---|
| Overview aggregates | S1, S2, S3, S5, S6, S8 |
| Projects + runtime correlation | S1 (project), S2, S3, S4, S7, S8 |
| Findings + exploit intel | S2, S5, S6, plus PR-check log from S1 |
| Attack paths | S2, S8 |
| Supply chain | S2 (SBOM), S1 (build posture), S9 |
| Remediation | S2, S5, S7, internal SLA + exceptions |
| Engineering | S1 |
| Inventory + repo detail | S1, S2 |
| AI inventory | S2 (AI detection pass over code) |
