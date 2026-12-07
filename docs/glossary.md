# AI TrustBOM — Glossary

Terms as used in the roadmap, MVP, MVP+1, MVP+1.1, and commercial plan. MVP+2 through MVP+5 specifications are paused references under `documentation/paused/`.

Working product name in these docs: **AI TrustBOM** (CLI remains `trustbom`). Not a registered brand.

---

Implementation and release status: launch ledger.
This glossary defines terms, not progress.

## Actors (quick)

| Term | Who |
|---|---|
| **Engineer / platform** | Builds the product AI; runs the Action; maintains `manual.yml` |
| **Trust** | At the **vendor** (the company that sells the AI-powered product, our customer; not the AI model provider): allowed to publish how the product uses AI |
| **Buyer / procurement** | At the **vendor’s customer** (bank, enterprise): reads the pack |
| **Founder** | Us: sells and builds the scanner |
| **Current commercial offer** | License-free basic commands with no time limit; 30-day no-card trial of paid commands, then $499/month or $4,990/year per GitHub owner. See the commercial plan for terms and the launch ledger for availability |

---

## A–Z

**Action (GitHub Action)**  
Docker-free composite Action (root and `init`-generated) that installs an exact pinned `trustbom` npm version, runs on
`pull_request` and scans, comments, and gates (read-only). The nested generated install action holds
the pin; `init --upgrade` updates unedited marked files when a newer CLI runs.
An internal npm registry can be selected with `npm_config_registry` in the
calling workflow.

**AI addendum / vendor questionnaire**  
Spreadsheet or portal the buyer sends (“which models, where, training, oversight”). The commercial trigger. Our **starter questionnaire** is a small canonical subset; the buyer’s file is usually longer.

**AI system**  
One customer-facing (or declared) application of AI, e.g. Hearth Assist. Mapped to a `path` and `trust/system.yml`. A company may have several; see **portfolio**.

**AI TrustBOM**  
The product: maintain a cited record from supported repository evidence and explicit declarations; flag relevant changes against the approved record. Merge enforcement depends on configured repository protections. Approved exports render that record.

**Annex III / high-risk**  
EU AI Act category for certain use cases (e.g. employment, credit). The scanner may emit a **draft** classification; only Trust’s `approvals.yml` states a human view. The scanner never treats “not high-risk” as fact.

**Approval / sign**  
Recording in git that a specific **graph hash** may be published. Implemented as `trust/approvals.yml` plus **CODEOWNERS**. Not a checkbox on a CI job; the current product has no hosted approval button. Anyone with write access may author a proposal (by hand or with `trustbom propose`); it becomes an approval only when a CODEOWNER with the Trust role, who is not its author, approves and merges the pull request. A single Trust reviewer cannot approve their own PR. `approved_by` and `approved_at` are unverified claims; the GitHub review and merge record are authoritative.

**approved graph commit**  
The oldest commit of the contiguous default-branch first-parent run whose graph and approval carry the same `approved_graph_sha`. Derived at read time, never stored in `trust/approvals.yml`; recorded in generated output as `approved_graph_commit`. A graph baseline, not a decision stamp.

**`approved_graph_sha`**  
Hash of the **system graph** (stable fields, not `scanned_at`) that Trust approved in Git. The PR **gate** compares the branch graph to this value.

**AI asset** *(MVP+1.2)*  
A tracked prompt or agent-definition file, recorded in the graph by path and SHA-256 only; content is never stored. Found by the `ai-assets` detector pack or declared in `ai_assets:` in `trust/manual.yml`. Any change to the hash needs re-approval.

**Article 50**  
EU AI Act transparency duties (e.g. disclose that the user is interacting with AI). Detected or declared as draft; copy may live at `article_50_copy_path`.

**ARR (ending)**  
Signed annual run-rate at a point in time (e.g. month 12). Distinct from **cash in year** (invoices actually collected).

**Artifact**  
File the tool emits: `card.json`, `card.md`, questionnaire YAML/CSV, HTML site, PDF, SARIF. Related outputs (Features 10, 13, 14): a CycloneDX file, a pack `manifest.json` and a static trust page directory. Availability is tracked in the launch ledger.

**Coverage statement** *(Feature 09)*
The part of the graph and every report that lists the detector packs installed, the ecosystems found with and without detector support, excluded paths and the limits of the method. Unsupported ecosystems are reported as unknown, never as absence of AI.

**CycloneDX ML-BOM export** *(Feature 10)*
A CycloneDX 1.6 JSON rendering of the same approved graph for the buyer's supply-chain tooling. A renderer, not a second source of truth.

**Data store / retrieval component** *(MVP+1.2)*  
A vector store or search index (for example pinecone or pgvector) detected from a dependency, or declared in `data_stores:` in `trust/manual.yml` with the data it indexes, whether customer data is indexed, and retention. An undeclared one raises `retrieval-undeclared`. Retrieval is declare-and-detect only; chunking, embeddings and index contents are not inspected.

**Data-handling declaration** *(Feature 12)*
A manual, cited declaration per AI provider of prompt retention, training use and deletion path in `trust/manual.yml`. The scanner never infers these; unspecified values are `unknown`.

**Framework alignment** *(Feature 11)*
A versioned mapping of selected NIST AI RMF, ISO/IEC 42001 and EU AI Act items to graph evidence or declarations, with statuses `evidenced`, `declared`, `not_covered`, `not_applicable` and `organizational`. The vendor's declared view, not certification, and never a score.

**Pack manifest** *(Feature 13)*
`manifest.json` listing the SHA-256 of every file in an approved pack with `approved_graph_sha` and `approved_graph_commit`; checked offline by `trustbom verify`. Integrity evidence, not approval.

**Baseline**  
The last **approved** graph (on `main`) against which a PR is diffed.

**Break-glass**  
Time-bounded override in `approvals.yml` so `main` can merge in an incident. Does **not** mark the pack approved for **export** / share.

**Buyer**  
See **procurement**.

**Canonical questions**  
The small fixed set in MVP `questionnaire.yml` (use AI? which models? training? region? oversight? high-risk draft? prompt logging? kill switch if declared). **Aliases** in `question-map.yml` map a buyer’s wording onto these.

**Card (`card.md`, `card.json`)**  
Human Markdown and machine JSON for one **AI system**. JSON is the source of truth; Markdown is a renderer.

**CODEOWNERS**

GitHub file assigning reviewers to protected paths including `trust/approvals.yml`
and portfolio approvals. A matching entry only helps when branch rules actually
require CODEOWNER review and a distinct write-capable reviewer exists. The
graded result is the **enforcement level** (`enforced`,
`audited`, `violation` or `unverified`) from `trustbom github-rules check`; see
the [enforcement levels guide](enforcement-levels.md).

**`trustbom answer`**

MVP+1 command: fill a buyer **CSV** from the approved graph using canonical questions and aliases; leftover rows go to **unmatched**.

**`trustbom export`**

Emit the **approved** pack for sending. Refuses draft/break-glass-only states. Branch checkouts still export **main’s** approved pack unless `--draft`.

**`trustbom init`**

Scaffold `trust/`, sample CODEOWNERS, and the workflow file.

**`trustbom pack`**

MVP+1: combine several systems in a **portfolio** into one cover sheet + per-system cards.

**`trustbom publish`**

MVP+1: static HTML (and PDF) of the approved pack.

**`trustbom scan`**

Build the graph from the workspace. Does not fail the build by itself; the **gate** does.

**Cash in year**  
Money invoiced and collected in the calendar year. H2-weighted in the year-one plan besides design-partner packs.

**Changelog**  
MVP+1: diff of two graphs (usually last two approved graph baselines)—added/removed models, tools, region, eval flips.

**Cite / evidence**  
File path (and line when known) that justifies a graph row or questionnaire answer. No row without evidence or a **manual** declaration.

**Classification (draft)**  
Scanner opinion: high-risk draft and Article 50. Always labelled draft until `approvals.yml`.

**CLI**  
C# command-line tool (`trustbom …`, also `tbom` in the npm/script
routes). Same engine as the Action. The .NET global-tool route requires the
.NET SDK; self-contained binaries do not. Distribution availability is
recorded in the launch ledger.

**Script installer (Feature 08.5)**
Linux/macOS `scripts/install.sh` (`--base-url` or `--release-dir`) and Windows
`scripts/install.ps1` (`-BaseUrl` or `-ReleaseDir`) consume a matching RID
archive and `SHA256SUMS`, verify its SHA-256 checksum before installing
`trustbom` and a `tbom` shim, and default to `$HOME/.local/bin` (overridable
with `--install-dir` / `-InstallDir`). No hosted base URL is assumed: the caller
passes one. The selected archive host is GitHub Releases in the public
`resolveinterim/aitrustbom-releases` repository. Publication is tracked only
in the launch ledger; local assets are not proof of a public release.

**CODEOWNERS**  
GitHub file that assigns owners to paths such as `trust/approvals.yml`. Branch protection must require the review; GitHub review and merge history is authoritative, not approver metadata in YAML.

**Cover sheet**  
Portfolio front page: org, list of systems, rolled-up providers/regions/subprocessors.

**Customer**  
Ambiguous in speech. Prefer: **vendor** (pays us), **buyer** (pays the vendor, reads the pack). Tutorials may say "our customer" for the buyer.

**Delta**  
Graph change vs baseline: `+` / `-` / `~` models, tools, MCP, data flows, classification fields. Wording-only Markdown changes are not a delta.

**Deployer**  
AI Act-style role: uses a third-party model in a system Hearth (the vendor) defines. Typical SaaS copilot. Contrast **GPAI provider** (trains/publishes a general-purpose model)—usually false in our ICP.

**Detector / pack**  
YAML (plus lockfile readers) that turns manifests and config into **evidence**. Shipping a new SDK is a pack drop, not an AST. **Pack version** is recorded on the scan.

**DPA**  
Data processing agreement. Paths listed in `trust/subprocessors.yml`; we do not host legal signing.

**Draft (watermark)**  
Pack or card not backed by a current approved hash. Must not be sent as the live customer pack.

**Engineer / platform**  
Vendor developers who add models/tools and keep CI green. They do not publish to buyers unless they also wear the Trust hat.

**Entitlement / license**  
The commercial right to run paid AI TrustBOM operations for one GitHub owner
(vendor organization or user namespace), during a 30-day trial or paid
subscription. Free commands need no entitlement. Paid operations are approved
`export`, all `publish`/`pack`/`answer` modes, `drift`, and Action steps that
invoke them; `export --draft` and `readiness` are free. CLI/Action enforcement
is separate from Trust's graph approval.
The approved launch issuance model uses one license-service-issued key shared
securely across the owner's engineers and paid CI steps, with separate
user-scoped leases and no seat/machine cap. Trial timing is per GitHub owner,
not per engineer; individual credentials/revocation are outside launch scope.

**Free tier**
The approved license-free boundary: all `init` modes, single/portfolio
`scan`/`gate` for any system count, `readiness`, `propose`,
`export --draft`, license management and the Action
scan/gate PR comment/check. Free product commands work without a
license check/diagnostic, key prompt or network call after trial expiry, with no
exception for `init`. The only network exceptions are the explicit license
management commands (`activate`, `refresh`, `request-trial`), the
paid-command key prompt and a paid command's lease request. The
network-boundary decision
allows explicit activation/refresh network access; management reports
state/operational errors without `license-*` identifiers, failure exit `2`.
Plain `license` and `license status` stay offline. Implementation and approval
progress belongs to the launch ledger.

**MVP+1.1**
The active pre-launch phase for explicitly accepted additions to shipped MVP
and MVP+1. Includes commercial license enforcement, buyer-answer drift alerts,
reviewed answer reuse, evidence coverage/review readiness, a minimal CLI
banner, semantic versioning with main-branch build numbers, and an approval
authoring command with review-control check (Feature 07), and standalone
distribution (Feature 08: self-contained binaries, npm/npx, Docker-free Action).
Features 09-14 add report fidelity, CycloneDX, framework alignment,
data-handling declarations, pack integrity/verification and a static trust
page. Progress is tracked in the launch ledger. Bounded vendor-side
workbook reuse is pulled forward explicitly;
MVP+2 through MVP+5 otherwise remain paused.

**Buyer-answer drift alert**
An MVP+1.1 report identifying reviewed, explicitly supplied answer
versions whose cited semantic graph dependencies changed. It requests review,
notifies no buyer automatically, and does not prove a legal commitment.

**Reviewed answer reuse**
MVP+1.1 matching of new buyer questions to versioned reviewed answers.
Suggestions remain drafts until reviewed in Git; source approval and evidence
must still be valid at export.

**Evidence coverage / review readiness**
An MVP+1.1 checklist of evidence, approval, finding, and freshness gaps
against an explicit requirement set. It is not a compliance score or proof of
exhaustive AI discovery.

**Eval gate / eval results**  
MVP: presence of eval workflows. MVP+1: scores from a CI artifact (`evals.yml` pointer). The scanner does not run evals.

**Evidence map**  
A paused MVP+2 design for a thin table derived from the same graph—not a current product surface or a full ISO/AI Act library.

**Export**  
The sendable bundle of approved artifacts. See `trustbom export`.

**Finding**  
Issue id (e.g. `AIC-104`, `model-id-undeclared`). Severity; may **block** the gate unless **waived**.

**Founder**  
Builder and seller of AI TrustBOM.

**Fusion**  
Merging detector evidence into one graph: dedupe models/tools, prefer **manual** over inferred when both exist, record `source`.

**Gate / PR gate**  
Check `AI TrustBOM`: fail when the branch graph differs from `approved_graph_sha`, or when medium+ findings lack waivers, or when **rejections** remain.

**GitHub App**  
A paused MVP+2 design for an optional runner that would clone a PR and run the same scan without writing `approvals.yml`.

**GPAI**  
General-purpose AI model (e.g. Claude via Bedrock). Vendors in our ICP are usually **deployers** of GPAI, not GPAI providers.

**Graph / system graph**  
Typed inventory: models, tools, MCP servers, declared data flows, evals, findings, draft classification. Stored as `card.json`. Hashed for approval.

**Growth** (historical)  
Former MVP+1 use-case label and early name for the portfolio setup; renamed
**portfolio** in 1.0.4. It was never a separate paid tier or SKU. See
**Portfolio**.

**Hash**  
See `approved_graph_sha`.

**High-risk**  
See **Annex III**.

**HTML pack / site**  
Self-contained `export/site` from `trustbom publish`. First **non-dev artifact** that is not git. Not a hosted app.

**ICP**  
Ideal customer profile: UK/EU/US B2B SaaS, ~15–150 engineers, GitHub Actions, customer-facing LLM feature, selling to enterprise/regulated buyers.

**Immutable share**  
A paused MVP+2 design for a pack URL that freezes the approved snapshot issued to a buyer. Share links are not part of the current product.

**Free trial**
A 30-day entitlement to the paid commands for one GitHub owner,
running from when the owner-operated license service issues the trial key,
with no payment details. The key is requested when the first paid command
prompts for a license key or a trial request (email, GitHub owner and client
version, sent after a privacy notice; the key is emailed, never returned, and
the email address is not stored), or with
`license request-trial` (D28; no trial web page). Abuse controls: one trial
per GitHub owner, email delivery as verification, a per-IP limit and a global
daily cap. The GitHub owner is a client assertion, so owner-name squatting of
a trial is an accepted MVP risk that the operator can reset, addressed by the
license terms. Expiry does not disable free commands; paid commands will
return `4`, `license-expired`. Buying requires an elected paid subscription,
not an automatic charge, and issues a new paid key. Availability and
validation are tracked in the launch ledger.

**License service**
The small owner-operated Azure Function (D30 simple license model)
with three endpoints: it returns signed leases valid for at most 30 days
(signed with an ES256 key held in Azure Key Vault), emails trial keys, and
processes only Paddle's `transaction.completed` webhook (signature-verified,
idempotent) to email a new paid key on first purchase and extend access to the
paid-through date plus 7 days. Reissue, revocation, rebinding, extension and
trial reset are an audited operator console, not an API. Stores no email or
IP addresses. During an outage developer machines keep their cached
lease and paid CI steps are blocked.

**Paddle**
The payment provider and merchant of record: the legal seller that handles tax
collection and remittance, invoices and chargebacks. Seller-account approval
is tracked in the launch ledger.

**Lockfile**  
`package-lock.json`, `pnpm-lock.yaml`, `uv.lock`, `Cargo.lock`, `*.csproj`, etc. Primary detector input. Not `node_modules`.

**Manual overlay (`trust/manual.yml`)**  
Human-declared models, tools, data classes, policy facts the scanner cannot see. Required `reason`. Completeness comes from overlay + signature, not perfect parsing.

**Mapper / question-map**  
`trust/question-map.yml` plus shipped aliases: regex/keywords from buyer phrasing → canonical question id. MVP+1; no LLM required.

**MCP**  
Model Context Protocol. The current product inventories supported tracked configuration such as `mcp.json`; it does **not** enforce tool allow/deny.

**Model binding**  
Graph node: provider, model id, region if known, evidence.

**MVP / MVP+1 / MVP+2**  
MVP and MVP+1 are shipped and form the current product scope: MVP provides the single-system git-native scan, approval, gate, and export flow; MVP+1 adds portfolio, questionnaire mapping, static packs, and expanded evidence. MVP+2 and later phases are paused reference specifications, not current capabilities. See roadmap.

**Org home**  
A paused MVP+2 web UI design for Trust to list systems, hashes, and packs. It is not a current product surface or a second approval log.

**Overlay**  
See **manual overlay**.

**Pack (noun)**  
The bundle sent to a buyer (Markdown/YAML, later HTML/PDF/CSV, later share link). Also a **detector pack** (YAML rules)—disambiguate by context.

**Platform**  
See **engineer**.

**Portfolio (`trust/portfolio.yml`)**  
Several AI systems under one **Trust**: a list of **systems** (paths or artifact
inputs) that `trustbom pack` combines. It is a setup, not a plan or SKU:
portfolio scan and gate are free for any number of systems; delivery and
answering use the organization license. See
[Portfolio in one repository](portfolio-one-repository.md).

**Procurement**  
People at the **buyer** org who run security/AI reviews. They receive the pack. They never sign `approvals.yml`.

**Prompt logging finding**  
Heuristic (e.g. `console.log(messages)`) that may indicate prompt bodies in logs. A **finding**, not proof of a data-flow node.

**Provider** (AI provider)  
The model supplier or API: Anthropic, OpenAI, Bedrock, Azure OpenAI, Vertex, Google and so on. Not the **vendor**, which is the company that builds and sells the AI-powered product.

**PR comment**  
Markdown the Action/App posts: hash, draft classification, delta, findings, how to approve.

**Questionnaire (starter)**  
Our YAML of canonical questions with cites. Not the buyer’s Excel.

**Questionnaire SKU (Team + first questionnaire)**  
Commercial add-on: software plus a **short paid onboarding** to help the vendor map *their* first buyer sheet. The product still generates answers; **Trust at the vendor** (not the founder by default) owns the send. Founder time is optional and invoiced.

**Rejection**  
`approvals.yml` entry: must-fix; the gate stays red until the code or overlay changes.

**Region**  
Inference location if found in config/IaC (e.g. `eu-central-1`). Unknown → finding `region-unknown`.

**Repo (vendor’s)**  
Source we scan. Distinct from **pack repo** (optional repo that only assembles artifacts from several remotes).

**Role (AI Act)**  
AI Act concept: typically deployer + provider of an **AI system** to users, not GPAI provider. The graph does not record a role; Trust's approval covers `high_risk` and `article_50` only.

**SARIF**  
Optional machine findings for GitHub code annotations.

**Scan**  
See `trustbom scan`.

**Share link**  
A paused MVP+2 design for a time-limited, optional-passcode URL for procurement. No share-link service is included in the current product.

**Shadow / untracked system**  
A repository with AI lockfile hits but no `trust/system.yml`. Listing these through an org home is a paused MVP+2 design, not current behavior.

**Source (`manual` \| `inferred`)**  
Whether a graph row came from overlay or detectors.

**Starter questionnaire**  
See **canonical questions**.

**Subprocessor**  
Third party processing data (e.g. AWS Bedrock). `trust/subprocessors.yml`: party, purpose, location, DPA path. Missing row while a provider is in the graph → finding.

**System**  
See **AI system**.

**`system.yml`**  
Name, description, customer-facing name, optional Article 50 copy path, optional `scan: false`.

**System card**  
The disclosure document (`card.md`) and, loosely, the whole pack for one system.

**Team**  
Not a separate tier in the current commercial offer. One license covers the CLI and GitHub Action for one GitHub owner (organization or user account), with no per-seat charge.

**Tool binding**  
Graph node for an agent tool: name, effect (`read` \| `write` \| `send` \| `unknown`), evidence.

**Trust**  
Actor at the **vendor**: an existing team member authorized to tell customers how the product uses AI and independently review the exact record through Git. This need not be a new hire or department; titles vary, including founder/CTO, engineering, security, Legal, DPO, or whoever handles security questionnaires. Not procurement at the buyer. Declared approver metadata is not the authoritative GitHub review history. See also **Trust UI**.

**Trust Center**  
Industry name for a public/gated assurance site (Vanta, SafeBase). The current product sends an approved pack; a hosted Trust Center or share link is not included.

**Trust UI / org home**  
A paused MVP+2 design for a hosted Trust-facing product frontend. No hosted org home is included in the current product.

**`trust/`**  
Directory in the vendor repo for system, manual, approvals, portfolio, maps, subprocessors, eval pointers.

**Unmatched**  
Buyer questions `trustbom answer` could not map. Trust fills these or adds an alias. Soft-fail exit in CI.

**Vendor**  
The company that builds and **sells** the AI-powered product to the buyer; it **pays us**, and its engineers and Trust are our users. In its own repository the vendor is "we". Not the **AI provider** (Google, OpenAI, Anthropic and so on), which supplies a model the vendor uses. Tutorials say "our company" and "our customer"; guides say "your company" and "your customer" instead.

**Waiver**  
Time-bounded acceptance of a finding in `approvals.yml` (`until`, `reason`, `by`). Expired waivers fail the gate.

**Workflow (reusable)**  
MVP+1 GitHub reusable workflow: scan / pack / publish / answer so portfolio repos copy less YAML.
