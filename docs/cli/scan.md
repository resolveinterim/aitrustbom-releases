# `trustbom scan`

## Synopsis

```text
trustbom scan [--out <dir>] [--path <glob>] [--portfolio] [--verbose]
```

## Purpose

Inspects the tracked lockfiles, manifests, allowlisted configuration, and
`trust/manual.yml`, then writes into `trust/`:

- `trust/card.json`: the deterministic system graph (the source of truth)
- `trust/card.md`: a human-readable system card citing file evidence
- `trust/questionnaire.yml`: fixed-question answers cited to the graph
- `trust/findings.sarif`: findings as SARIF 2.1.0 for code-scanning UIs

Commit only `card.json`. The other three files are derived from it, so
[`init`](init.md) adds them to `.gitignore`; the generated workflow attaches
them to each pull-request run instead.

When the new graph differs from the existing `card.json` only in `commit`,
`scanned_at` and `cli_version`, the scan leaves `card.json` untouched and
leaves `card.json` out of its `Wrote` line and prints
`No changes detected; trust/card.json is up to date.`, so a rescan after an
unrelated commit leaves `git status` clean.
Those three fields therefore record the last graph change, not the last scan;
the fingerprint excludes them either way. Any other difference, a missing or
unreadable `card.json`, or a `--path` scan rewrites it. The three derived files
are always rewritten. `scan --portfolio` applies the same rule to each system.
In a portfolio, prompt and agent files outside every system's path (for example
a root `AGENTS.md`) are recorded in every system's `ai_assets`, so editing one
changes every system's graph hash.

The command follows the [CLI output conventions](README.md#output). It prints
a `Scanned` result line, the approval position (see below), the model, tool,
MCP server and finding counts (plus prompt file, agent definition and
retrieval component counts when the repository has any), an `Also found` list of signals those counts
exclude (providers known only from a package, with no model ID, and AI
framework or MCP SDK packages), what blocks a proposal (`To resolve`), the
directory and files it wrote, and one numbered `Next steps` list of at most
three steps. Before [`trustbom init`](init.md) (default `trust/` output and no
`trust/approvals.yml`), the position reads `Draft - not approved`, and the scan
lists what it detected with the file and line it came from; package-only,
framework and suspected signals keep those labels. `--verbose` lists every
detected item and blocker with its fix and prints the graph fingerprint. Do not
copy a fingerprint into an approval by hand; [`trustbom propose`](propose.md)
writes the proposal. Findings never fail the scan itself: only the
[gate](gate.md) enforces policy.

### Progress on large repositories

Each scan phase is announced on stderr. While detection runs, a single stderr
line is rewritten in place (for example
`Detecting AI usage... 120 / 340 package checks`) and erased when detection
ends, so a large repository does not look hung. It appears only when stderr is
an interactive terminal and the `CI` environment variable is unset; with
redirected stderr, pipes or CI nothing extra is written. It never reaches
stdout, `card.json`, the other artifacts or the fingerprint.

### Approval status in `card.md`

`card.md` has an **Approval** section above the classification. It uses the
same approval and default-branch lookup as [`gate`](gate.md), so the two agree:

| Status | When |
| --- | --- |
| **Approved** | The default branch holds an approval whose `approved_graph_sha` matches this graph. The card shows Trust's `high_risk` and `article_50`, the `approved_by` claim and `approved_at`, and drops the `draft (unapproved)` watermark. |
| **Proposed, not approved** | `trust/approvals.yml` in the working tree matches this graph, but no approval of it is found on the default branch (for example on the proposal branch before the merge, or when the default branch cannot be proven). The card shows the proposed values. |
| **Not approved (stale)** | An approval exists, but for a different fingerprint: the graph has changed since. |
| **Not approved** | No approval file, or only the unsigned template or an invalid file. The refinement is **Needs information** while findings, an invalid approval file or a rejection (shown as Trust's rejection) block a proposal, and **Ready for sign-off** when nothing does, so `trustbom propose` would succeed. |

The classification below it is headed **Classification: scanner draft (not a
Trust decision)**: `card.json` always keeps the scanner's values (for example
`high_risk: unknown`), because the approval binds to its hash. `card.md` is a
local view of repository state, not evidence; [`trustbom export`](export.md)
produces the buyer copy. `card.json`, the questionnaire and SARIF do not
depend on the approval status.

`card.json` records a coverage statement: the detector packs and versions
installed, the ecosystems recognised from tracked manifests and lockfiles (with or
without detector support), `not_in_scope` exclusions with their reasons and
the fixed method limits. `card.md`, the questionnaire (`evidence:` per answer
and a top-level `coverage:` list), the HTML/PDF pack and the portfolio pack
render the same statement, and each citation names its detector pack, rule
and, for a dependency, the package and resolved version. The statement says
what was examined; it never claims complete coverage or absence of AI use.
A change to the coverage statement alone changes `graph_sha` but is
informational in the gate; Trust re-approves the new fingerprint to publish
it in approved exports. Detector pack names and versions are shown but are
outside `graph_sha`, so upgrading the CLI does not by itself require
re-approval; only a changed ecosystem, exclusion or detected row does.

Shipped detector packs cover Python (`requirements.txt`, `pyproject.toml`,
`uv.lock`, `poetry.lock`, `Pipfile.lock`), JavaScript/TypeScript, .NET
(`*.csproj`, `packages.lock.json`, and `Directory.Packages.props` versions for
packages a project references),
Java/Kotlin (Maven `pom.xml`, Gradle `build.gradle`, `build.gradle.kts` and
`gradle.lockfile`), Go (`go.mod`, `go.sum`) and Rust (`Cargo.toml`,
`Cargo.lock`), plus provider HTTP endpoints. Ruby and PHP manifests are still
listed in the coverage statement as recognised ecosystems **without**
detector support. Orchestration and agent frameworks and MCP SDKs (for
example LangChain, LangGraph, LlamaIndex, Semantic Kernel, the Vercel AI SDK,
CrewAI, AutoGen, Mastra, LangChain4j and Rig) raise one informational
i-framework-detected finding per package, with every lockfile that names it
as evidence. A framework alone never invents a provider, model, tool or MCP
server, so 
o-models-detected still applies; declare the provider and model
it uses under models: in 	rust/manual.yml. The finding is info, below the
default --fail-on medium, so it does not block the gate.

Dependencies that typically process your data outside the model call:
vector stores and search services (Pinecone, pgvector, Weaviate, Qdrant,
Chroma, Milvus, LanceDB, Redis, MongoDB Atlas, Elasticsearch and OpenSearch)
and observability services (LangSmith, Langfuse, Helicone, Braintrust and
Arize), raise a medium `data-processor-undeclared` finding naming the party. The
scanner never creates a subprocessor row from a dependency: declare the party
in `trust/subprocessors.yml` (or waive the finding) and the declared row, with
its DPA evidence, resolves it exactly like `subprocessor-undeclared`.

The vector stores and search services above also appear as `data_stores` rows
in `card.json`, with a medium `retrieval-undeclared` finding until you declare
`data_stores:` in `trust/manual.yml` (data sources, whether customer data is
indexed, retention). It is raised alongside `data-processor-undeclared`: the
two ask for different declarations. Observability services are not retrieval
rows.

Prompt files (`**/*.prompt.md`, `**/*.prompt.txt`, `**/prompts/**`,
`.github/copilot-instructions.md`, `.github/prompts/**`) and agent-definition
files (`**/AGENTS.md`, `.github/agents/**`, `.github/instructions/**`) are recorded as
`ai_assets` rows with a SHA-256 of their content (line endings normalised to
LF). Content is never copied into any output. Editing one changes the graph
hash, so the gate reports "AI asset content changed; review required" and the
change needs re-approval. Binary or oversized matches raise an
`ai-asset-skipped` finding. If `trust/manual.yml` declares an `ai_assets`
`sha256` that differs from the scanned file, the scanned hash is kept and an
info finding `ai-asset-hash-overridden` says so. A manual `ai_assets` path that
Git does not track is `manual-invalid`, so a scan gives the same result on every clone. A scan whose graph gains matched assets, retrieval
components or an `ai-asset-skipped` finding (findings are part of the hash) produces a
different `graph_sha` than before MVP+1.2 and needs re-approval; other graphs keep theirs.

A `prompts/` directory alone does not make source code an asset. Prompt
matches must have a text/template extension (`.md`, `.txt`, `.prompt`,
`.jinja`, `.jinja2`, `.j2`, or a `.prompt` suffix before the final
extension, such as `.prompt.ts`) or a named `prompt`, `instructions` or
`system_message` string assignment with at least 20 literal characters
including whitespace (underscore-delimited prefixes, an optional
`_template` suffix and Python string prefixes are supported). Version IDs
and validation messages such as `SYSTEM_PROMPT_VERSION` or
`PROMPT_TEXT_MESSAGE` do not qualify. The explicit Copilot instructions file remains included.
This bounded text rule is not a source-code parser: declare other authored
prompt layouts manually. API clients, CRUD helpers, migrations, generated
types, re-exports and formatters are not assets merely because of their path.

To stop a file being treated as a prompt or agent definition (for example a
documentation sample under a `prompts/` folder), exclude it in
`trust/manual.yml`:

```yaml
not_in_scope:
  - path: docs/prompts/**
    reason: Documentation samples, not shipped prompts.
```

An excluded path produces no `ai_assets` row and is listed in the coverage
statement with its reason. The patterns are fixed in the CLI and cannot be
changed; to cover a file they do not match, declare it under `ai_assets:`.

## Options

| Option | Meaning |
| --- | --- |
| `--out <dir>` | Repository-relative directory for generated artifacts (default `trust`). |
| `--path <glob>` | Repository-relative glob limiting the tracked-file inventory; useful in a monorepo where only one application should be covered. |
| `--portfolio` | Scan each system declared in `trust/portfolio.yml`. |
| `--verbose` | Also list every detected item and blocker with its fix, and print the graph fingerprint. |

```powershell
trustbom scan --out trust --path "apps/service/**"
```

### Test material is not used as model or prompt evidence

Files under a directory named `test`, `tests`, `__tests__`, `testdata`,
`cassettes`, `fixtures`, `__fixtures__` or `e2e`, or one that starts with
`test-` or `tests-` or ends with `-test`, `-tests` or `-fixtures` (any depth,
any case; underscore separators such as `tests_end_to_end` and
`integration_tests` also count; `contest/` or `latest/` still count) are not read for model IDs, regions,
endpoints, prompt/agent assets or `provider-endpoint-suspected` findings, because recorded
responses and test data are not evidence of what the product uses. Package
detection, MCP configuration, evaluation gates and the other findings still
read those files. Declare a model used only from such a directory in
`trust/manual.yml`. This is listed under the coverage statement's method
limits.

Files with a `.test` or `.spec` suffix before their extension (for example
`formatMessages.spec.js`) are excluded from these checks too.

### Model catalogs

A file that names 10 or more distinct model IDs (across all providers, including
providers whose package is absent) is treated
as a catalog of models the product offers or knows about, not evidence of the
model it uses. Its model IDs are not counted; the provider still comes from
its package and raises `model-id-undeclared`, so declare the model in use in
`trust/manual.yml`. Smaller files are read as before.

For YAML model tokens inside a mapping with `baseURL`, `base_url` or
`endpoint`, the enclosing endpoint's known provider host takes precedence
over the model vendor's SDK elsewhere in the repository. Nested mappings
inherit the route; sibling routes do not. A concrete recognised model token
and known enclosing endpoint supply the routed provider evidence without
requiring that provider's SDK (including OpenAI-compatible routes).
An endpoint alone still does not declare a model. Unknown or placeholder routes do not fall back to a
vendor inferred from the model name. Declare unsupported routes manually.
Catalog and placeholder suppression remain unchanged.

### Template directories and SDK package names

First-party monorepo directories named `packages` are included. Dependency
copies under `node_modules`, `.nuget`, `vendor`, `vendored`, `third_party`
or `third-party` remain excluded, as do legacy NuGet-style
`packages/<package-id>.<major>.<minor>.<patch>[-suffix]/` directories.
Other build/environment exclusions (`bin`, `obj`, `.venv`, `venv`) are unchanged.

Package manifests and lockfiles under a directory named `templates` or
`template` (any depth, any case) are not read: scaffolding for other projects
is not the product's own dependency set and often holds placeholders that are
not valid TOML or XML, so it raises no `input-unparseable` finding. Model-ID,
region and direct-endpoint checks skip these directories too. A package
name ending in `-sdk` (for example `@anthropic-ai/claude-agent-sdk`) is never
read as a model ID, nor is a match inside a URL (for example the host in
`https://openai-gpt-4-test.openai.azure.com/`).

### Bicep files

`*.bicep` and `*.bicepparam` files are read for OpenAI model IDs (for example
`gpt-5.4-mini`), as for `.env.example`. A provider package is still required.
An Azure OpenAI deployment is reported with the `openai` provider label. A
deployment name that looks like a model ID (for example `gpt-4o-deployment`)
is also reported as a model; correct it in `trust/manual.yml`.

### Malformed tracked inputs

A tracked manifest, lockfile, project file or MCP configuration that cannot be
parsed (invalid XML, JSON or TOML, including a zero-byte project file) raises
one `input-unparseable` finding of severity `error`, citing the path (and the
parser's line when it gives one), instead of failing the scan. The message
names the file and format but not the parser's text, so fix the file with your
own tooling. The file
contributes no models, packages or MCP servers, and the rest of the scan
completes and writes its artifacts. The severity is above the default
`--fail-on`, so `trustbom gate` blocks until you fix the file, list its path
under `not_in_scope:` in `trust/manual.yml` if it is not part of the product
(for example a deliberately broken fixture), or Trust waives the finding by
its ID in `trust/approvals.yml` (a waiver covers every `input-unparseable`
finding). Manifests, lockfiles and configuration over the size limit
(1 MiB, 16 MiB for lockfiles), unreadable or non-UTF-8 files and symbolic links raise the same finding, naming
the reason, and the rest of the scan completes. When the file is a dependency manifest,
lockfile or MCP configuration the finding is `error`; for any other unreadable input, such as a large
catalog or API description, it is `low`, so it appears in the card and the scan summary but does not
block the gate at the default `--fail-on medium`. A tracked file missing from the
working tree still fails the scan. The limit bounds memory and
scan time on hostile or generated files; the finding keeps the gap visible
instead of reading it as "nothing found". Code files (`.js`, `.jsx`, `.ts`,
`.tsx`, `.cs`) over the 1 MiB
limit, typically bundled or vendored libraries, are skipped by the
source-text checks (prompt logging, provider endpoints) rather than raising a finding.

### Declaring what the scanner cannot see

See the [complete `trust/manual.yml` example](../manual-declarations.md) for
every supported field, required companion files and allowed values.

Detection is manifest- and pattern-based, not a runtime proxy: it cannot see
prompt bodies, human-in-the-loop UX, or an undeclared deployment region. The
scanner does not detect tools: `0 tools` and the card's "None declared. Tools are not detected by
scanning." mean none were declared, so declare each one under `tools:` in
`trust/manual.yml`. Add
those facts to `trust/manual.yml` with a `reason` for anything that overrides
an inferred value, and list any deliberately excluded paths (for example
`experiments/**`) under `not_in_scope`. Re-run `trustbom scan` after editing
`trust/manual.yml`; invalid overlay content produces a `manual-invalid`
finding rather than a failed scan. Subprocessors, data handling and CI
evaluation results have their own declarations, described in
[manual declarations](../manual-declarations.md#declaring-subprocessors).

When an allowlisted tracked config or `.env.example` contains a known provider
API URL but neither matching SDK evidence nor a concrete routed model, the scan adds an informational
`provider-endpoint-suspected` finding with the host and file/line. This is
**not** a model declaration. Trust can verify the deployment and add a
reasoned model declaration, for example:

```yaml
models:
  - provider: cohere
    model_id: command-r
    endpoint: https://api.cohere.ai
    reason: Trust verified the direct API deployment.
```

The next scan cites `trust/manual.yml` for the binding and clears the
suspicion for that confirmed host. Generic `transformers` only creates a
Hugging Face binding when an allowlisted model ID and Inference API/endpoint
are both present. Inferred Ollama models carry `self_hosted: true` in
`card.json`; the card labels this scanner classification as a draft for
Trust to verify. A self-hosted model does not require a subprocessor row by
default; Trust can still declare its external hosting provider explicitly.

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Success, even when findings are reported. |
| `1` | Parser or usage error (unknown option). The usage text is printed and nothing is written. |
| `2` | Operational failure, such as a Git or input failure. |

## License

Free, single-system or portfolio, any number of systems. `scan` never checks a
license.

## Example

From a repository with `app/requirements.txt` listing `anthropic==0.40.0`, no
model ID in configuration, no declarations and `trust/approvals.yml` already
created by [`init`](init.md) (`<repository>` stands for the repository name):

```powershell
trustbom scan
```

```text
Scanned <repository> (12 tracked files)
Not approved - Needs information
  0 models, 0 tools, 0 MCP servers
  Also found (not counted above):
    1 provider from packages only, no model ID: anthropic
    Models set in code are not read; declare them in trust/manual.yml
  3 findings: 3 medium
To resolve (3; --verbose shows each fix)
  [medium] model-id-undeclared: The anthropic package is present but no model ID was found in an allowlisted configuration file.
  [medium] no-models-detected: No AI models were detected in tracked repository inputs.
  [medium] subprocessor-undeclared: Provider 'anthropic' has no declared subprocessor.
Wrote trust/ (card.json, card.md, questionnaire.yml, findings.sarif)
Next steps
  1. Declare the model 'anthropic' under models: in trust/manual.yml (provider, model_id, region, reason), or list the path under not_in_scope: in trust/manual.yml if it is a false positive
  2. Declare the product's models under models: in trust/manual.yml; if it uses none, Trust adds a waiver in trust/approvals.yml
  3. Resolve the items above, then run 'trustbom propose'
```

Exit code `0`. The three findings are `model-id-undeclared`,
`no-models-detected` and `subprocessor-undeclared`; declaring the model in
`trust/manual.yml` and the party in `trust/subprocessors.yml` and rescanning
gives `1 model, 0 tools, 0 MCP servers`, `0 findings` and
`Not approved - Ready for sign-off`.

## Common errors

- **`Unrecognized command or argument '--bogus'`**: the parser prints the
  closest option and the usage, writes nothing and exits `1`.
- A `manual-invalid` finding: the overlay in `trust/manual.yml` is invalid; the
  scan still completes and writes a draft.
- An `input-unparseable` finding: a tracked manifest, lockfile or MCP file is
  malformed; see [malformed tracked inputs](#malformed-tracked-inputs).
- `scan` needs at least one commit; `init` does not.

## See also

- [Manual declarations](../manual-declarations.md) and the
  [YAML input reference](../yaml-input-reference.md)
- [`gate`](gate.md), the next command
- [Workflow overview](../workflow.md)
