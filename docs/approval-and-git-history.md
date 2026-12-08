# Approval and git history

This guide shows how a scan, the graph fingerprint and the approval relate to
commits in git. It explains which commits leave the approval alone, which make
it stale, and how the approved graph commit is found.

## The three parts

- **Graph fingerprint.** `trust/card.json` holds `graph_sha`, a SHA-256 of the
  approval-relevant facts in the graph. It is computed from the tracked files,
  never from a commit, branch or timestamp, so the same content gives the same
  fingerprint on any commit.
- **Approval.** Trust records the fingerprint it reviewed as
  `approved_graph_sha` in `trust/approvals.yml`. The change is reviewed by a
  code owner and merged in git. Automation checks it and never writes it.
- **Approved graph commit.** The commit where the current approved graph began.
  It is derived from the default branch's first-parent history each time and
  is never stored.

## What a commit does to the approval

<p align="center"><img src="images/approval-sha-decision.svg" alt="Decision flow. A commit lands. AI TrustBOM rescans and recomputes the graph fingerprint, then compares it with approved_graph_sha. If equal, for example after a README edit or scan metadata only, the system is still approved and the baseline does not move. If different, for example after a new model or tool, the system is not approved (stale) until Trust re-approves in git, which sets a new baseline." width="60%"></p>

A commit changes the fingerprint only when it changes a fact the approval
covers.

| Changes the fingerprint (re-approval needed) | Leaves it unchanged |
| --- | --- |
| A model, tool, MCP server or data flow added, removed or changed | README, documentation or unrelated code changes |
| A finding added or removed | Evidence line numbers moving within a file |
| A `trust/manual.yml` declaration: controls, data handling, subprocessors, data stores, classification | `generated_at` and `cli_version` |
| A new or different evidence file for a fact | Detector pack names and versions |
| The content hash of a tracked AI asset, such as a prompt file | The wording of `card.md`, the questionnaire or SARIF |
| Coverage: ecosystems, exclusions, method limits | |

Evidence is hashed as file paths only, which is why line moves and CLI upgrades
do not force re-approval. When only scan metadata differs, `trustbom scan`
leaves `card.json` as it is and reports that no changes were detected.

## Walking the history

<p align="center"><img src="images/approval-history.svg" alt="Five default-branch commits, oldest to newest. M1 is the first approval with fingerprint A in the graph and the approval. M2 edits the README and M3 changes scan metadata only, both still A. M4 adds a model and re-approves, so the graph and the approval carry B. M5 is unrelated code and is the tip, still B. The walk starts at M5, matches B, matches B at M4, then stops at M3 because its graph carries A. The oldest commit of the matching run is M4, so the approved graph commit is M4." width="95%"></p>

The resolver starts at the default branch tip and reads `trust/card.json` and
`trust/approvals.yml` at each first-parent commit:

1. The tip must carry an approval, and its graph fingerprint must equal the
   `approved_graph_sha`.
2. It then steps back while both files at the earlier commit carry that same
   fingerprint.
3. The oldest commit of that run is the approved graph commit.

If the tip's graph does not match its approval, there is no approved graph at
that tip. Where the baseline would sit if each commit were the tip:

| Tip | Graph | Approval | Run of matching commits | Approved graph commit |
| --- | --- | --- | --- | --- |
| M1 | A | A | M1 | M1 |
| M2 | A | A | M2, M1 | M1 |
| M3 | A | A | M3, M2, M1 | M1 |
| M4 | B | B | M4 | M4 |
| M5 | B | B | M5, M4 | M4 |

Commits that do not change the fingerprint (M2, M3, M5) extend the run without
moving the baseline. Only a commit that changes both the graph and the approval
to a new fingerprint (M4) starts a new run.

## Checking the commit

The approved graph commit goes out in packs, in `repo@commit` citations in
answers, and in the CycloneDX, HTML and PDF outputs. A buyer rarely has the
vendor's repository, so what they can prove depends on what they can reach:

- **Pack only.** `trustbom verify` checks offline that the files match
  `manifest.json`. The commit is a recorded value the vendor can resolve, but
  the check cannot show it is real.
- **Pack and repository.** `trustbom verify <pack> --repo <path>` re-derives
  the baseline from the repository's first-parent history and confirms the
  manifest's `approved_graph_sha`, `approved_graph_commit` and approval digest.
  Use a clone with full history; a shallow clone cannot prove the baseline.
  This suits a vendor audit, a review under NDA or a signed-pack workflow.
- **Signed pack.** A signature from the vendor's workflow shows who produced
  the pack. See [Verifying a received pack](pack-verification.md).

The commit is a graph baseline, not a decision stamp: it does not record who
approved or when. Approval is the reviewed and merged change to
`trust/approvals.yml`.

## Why the commit is derived, not recorded

The approved graph commit cannot be written into the repository without
creating a loop. It is only known after the pull request merges, so recording it
needs a further commit to the default branch. That commit changes the approved
files, and the commit it records is no longer the latest one. It also needs a
bot to write past the pull-request-only ruleset.

Deriving the commit from history needs no extra commit, bot or stored value, so
nothing can drift. It relies on the repository ruleset (pull requests only, no
bypass, CODEOWNER review on `trust/**`, no force pushes).

## Feature branches and failures

A feature branch is judged against the default branch's approved graph. If it
adds a model, its rescanned fingerprint differs from `approved_graph_sha`, the
check reports it as not approved (stale), and approved export keeps using the
default branch's graph. An explicit, watermarked draft export is the only way to
export the branch's graph before approval.

There is no approved graph commit when no approval exists at the tip or the tip's
graph does not match its approval. It is reported as unprovable, rather than
guessed, when:

- the default branch moves while the baseline is being resolved
- the commit is not on the default branch's first-parent history
- the matching run is longer than 5,000 first-parent commits; see
  [Approved and draft export](approved-export.md) for the fix

The AI TrustBOM ruleset allows merge commits only, so the first-parent line
holds one commit per merged pull request. The baseline derivation itself also
resolves for squash and rebase histories, but the approval audit does not fully
support rebase. See [why merge commits](tutorial/how-approval-is-proven.md#why-merge-commits-and-what-about-squash-or-rebase)
and [enforcement levels](enforcement-levels.md).

## Related

- [How you use AI TrustBOM](workflow.md) and its [workflow diagram](workflow-diagram.md)
- [Approved and draft export](approved-export.md)
- [Review pack history](pack-history.md)
