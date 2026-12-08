# `trustbom gate`

## Synopsis

```text
trustbom gate [--baseline <path>] [--path <glob>] [--fail-on <severity>] [--portfolio] [--github-rules] [--verbose]
```

## Purpose

The gate reads `trust/card.json` and also previews a scan of the checkout in
memory, writing nothing. When the card's graph differs from that scan, the gate
fails with a **stale card** blocker; run `trustbom scan` and commit the result. If
the preview scan cannot run (for example a tracked input was deleted from the
working tree), the gate exits 2 because it cannot show the card is fresh. For a
card written by `scan --path <glob>`, pass the same `--path` so the preview uses the same scope. The stale-card fix then names `scan --path`; `propose` has no `--path`, so a scoped card is refreshed with a scoped `scan`.

Compares the current graph against the full fingerprint recorded as
`approved_graph_sha` in `trust/approvals.yml` (default path; override with
`--baseline`), and against the graph at the approved graph baseline commit derived
from default-branch first-parent history. When the default branch cannot be proven
(for example a shallow clone, or a detached pull-request checkout with neither
`origin/HEAD` nor a fetched `refs/remotes/origin/<base>` matching `GITHUB_BASE_REF`)
the gate still evaluates the hash, findings, waivers and rejections but reports no baseline diff. It reports, in plain language:

- how many conditions currently block the PR;
- the semantic differences (added/removed models, tools, MCP servers,
  classification changes) between the current graph and the approval; the
  PR comment's **What changed** section also shows the
  `path:line` evidence for each difference, says **No change** when the
  approved version matches, and summarises a **First record** when the
  default branch has no approved version yet. Fingerprints sit in a
  collapsed **Technical details** block. When the comment asks for
  `trustbom propose`, it gives the exact command (with `--system`, and the
  `--high-risk` and `--article-50` decisions for a first sign-off) and names
  the Action's `trustbom` version with a link to the install page, because a
  different local version can detect different evidence; local `gate` output
  omits the version note;
- each blocking condition and the concrete way to resolve it: correct the
  change, add a reasoned manual declaration, fix the finding, add a
  time-bounded waiver, resolve a rejection, or have Trust approve the graph.

The terminal prints a short summary: the result line, the approval status, the
reason the gate is blocked, the findings by severity, the blockers (five, or all
with `--verbose`, each with its fix) and at most three next steps. `--verbose`
adds the full fingerprint, the semantic differences, every finding and the
"how to resolve" detail. The terminal summary never uses Markdown.

The same assessment is appended to the local, Git-ignored `trust/card.md`
(without changing `card.json` or its hash), whose
[Approval section](scan.md#approval-status-in-cardmd) uses this command's
approval lookup. The PR-comment Markdown described above is what the GitHub
Action posts; `gate` itself does not print it. See
[github-action.md](../github-action.md) for running this automatically on
every pull request.
## Options

| Option | Meaning |
| --- | --- |
| `--baseline <path>` | Repository-relative approval file path (default `trust/approvals.yml`). |
| `--path <glob>` | The glob the card was scanned with (`scan --path`), so the freshness check uses the same scope. Not valid with `--portfolio`. |
| `--fail-on <severity>` | Minimum finding severity that requires a waiver (default `medium`). |
| `--portfolio` | Evaluate each portfolio system against its own approval. |
| `--verbose` | Print every blocker with its fix, the full fingerprint, the semantic differences, every finding and the resolution detail. |
| `--github-rules` | Also read GitHub (through `gh`) and report the enforcement level; a level below `enforced` is a finding and only a `violation` fails the gate. Needs `gh` and a token; off by default so the gate stays offline. See [`github-rules`](github-rules.md#check-the-enforcement-level). |

```powershell
trustbom gate --baseline trust/approvals.yml --fail-on medium
```

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | The gate passed (or an explicit draft break-glass soft pass). |
| `1` | Parser or usage error. |
| `2` | Operational or argument failure (for example an invalid `--fail-on`, or Git or input failures). |
| `3` | Policy failure (`CliExitCodes.GateFailed`). |

## License

Free, single-system or portfolio. `gate` never checks a license.

## Example

In a freshly scanned repository whose approval file is still the unsigned
template (real output, trimmed):

```powershell
trustbom gate
```

```text
Gate failed
Not approved - Needs information
The gate is blocked because this repository has no approved version yet.
  1 model, 0 tools, 0 MCP servers
  2 findings: 2 medium
To resolve (2)
  [medium] region-unknown: The deployment region for openai could not be determined.
  [medium] subprocessor-undeclared: Provider 'openai' has no declared subprocessor.
Next steps
  1. Declare the region for 'openai' under models: in trust/manual.yml (provider, model_id, region, reason)
  2. Add 'openai' to trust/subprocessors.yml, or list the path under not_in_scope: in trust/manual.yml if it is a false positive
  3. Resolve the items above, then run 'trustbom propose'
```

Exit code `3`. After the findings are resolved and the approval is merged to
the default branch, the same command reports:

```text
Gate passed
Approved
The current version matches its approval and has no blocking policy conditions.
  2 models, 0 tools, 0 MCP servers
  0 findings
```
On a feature branch that holds a matching proposal, the status is
**Proposed, not approved** until the proposal merges to the default branch.

Exit code `0`.

## Common errors

- **`Gate failed` with "no approved version yet"**: no signed `trust/approvals.yml` entry exists yet.
  Run [`propose`](propose.md).
- **Unwaived findings at or above `--fail-on`**: fix the finding, add a reasoned
  manual declaration or a time-bounded waiver.
- **No baseline diff reported**: the default branch cannot be proven (shallow
  clone, or a detached checkout without `origin/HEAD`); run
  `git remote set-head origin -a`.
- **Non-empty `rejections`**: the gate fails until they are resolved.

## See also

- [`propose`](propose.md)
- [GitHub Action](../github-action.md)
- [Enforcement levels](../enforcement-levels.md)
- [Reducing review friction](../reducing-review-friction.md)
