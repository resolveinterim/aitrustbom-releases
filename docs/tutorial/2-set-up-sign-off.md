# 2. Set up sign-off

**Why:** a draft is not something you can give a customer. A named person
(Trust) has to approve it before it can be used as evidence, and new AI must
not reach `main` without that approval. This page adds the files that make
that happen on every pull request.

## Try it

1. **Add the sign-off files.** [`trustbom init`](../cli/init.md#example)
   writes the configuration and the GitHub files and changes nothing else:

   **PowerShell / bash:**

   ```sh
   trustbom init
   ```

   Output:

   ```text
   Initialized AI TrustBOM: created 8 files, appended to 1 existing file, preserved 0 existing files
   Run with --verbose to list each file.
   Next steps
     1. Review the generated files and replace the CODEOWNERS examples
     2. Commit them, then run trustbom scan and trustbom gate
     3. Have a repository admin run trustbom github-rules apply to enforce approval review (.github/rulesets/trustbom.json); until then approvals are advisory
   ```

   The files that matter here:

   | File | What it is for |
   | --- | --- |
   | `trust/approvals.yml` | Trust's sign-off. It starts as an unsigned template. |
   | `trust/manual.yml` | Facts a person declares because the files cannot show them. |
   | `.github/workflows/ai-trustbom.yml` | The check that runs on every pull request. |
   | `.github/CODEOWNERS` | Who reviews changes to the sign-off. |
   | `.github/rulesets/trustbom.json` | The rule that makes the review required. Page 9 turns it on. |

   `init` also tells Git to ignore `trust/card.md`, `trust/questionnaire.yml`
   and `trust/findings.sarif`, which every scan rewrites. Only
   `trust/card.json`, the machine-readable record, is committed.

   Do not worry about the files in `trust/` yet; later pages return to the
   three that matter. In one line each: `card.json` is the record the scan builds,
   `manual.yml` holds facts a person declares (page 4) and `approvals.yml`
   holds Trust's sign-off (pages 5 and 6). The
   [glossary](../glossary.md) defines them.

2. **Name the reviewer.** Open `.github/CODEOWNERS` and replace each
   `@legal-trust @platform-security` with your own GitHub username, the login
   you sign in with (shown under your profile picture), with the `@` kept.
   Use your personal username, not the name of an organization that owns the
   fork: a code owner must be a person or a team, and the person needs write
   access to the repository. For example, if your username is `octocat`, each
   line ends with `@octocat`. The file then reads:

   ```text
   # Replace these example teams with your Trust and platform owners.
   /trust/approvals.yml @<your-username>
   /.github/workflows/ai-trustbom.yml @<your-username>
   /.github/actions/trustbom/ @<your-username>
   ```

   In production these are your Trust team and platform owners, not the
   developer. Only the sign-off file needs Trust's review: a change to
   `trust/manual.yml` or anything else in the record no longer matches the
   sign-off in `trust/approvals.yml`, so it cannot be approved without a new
   one.

3. **Scan, then commit and push.** The pull-request check compares each pull
   request with the committed `trust/card.json`, so commit it with the other
   files. The scan reads only files Git tracks, so every fact cites a file
   that is in the repository rather than something on one developer's
   machine. Files you have already committed are tracked, including your
   uncommitted edits to them. A brand-new file is not tracked until you
   `git add` it, which is why the first `git add -A` comes before the scan.
   The pull-request check scans what you commit, so it is unaffected:

   **PowerShell / bash:**

   ```sh
   git add -A
   trustbom scan
   git add -A
   git commit -m "Set up AI TrustBOM"
   git push origin main
   ```

   Output of `trustbom scan`:

   ```text
   Scanned abingdon-taxi-solutions (23 tracked files)
   Not approved - Needs information
     1 model, 0 tools, 0 MCP servers
     2 findings: 2 medium
   To resolve (2)
     [medium] region-unknown: The deployment region for openai could not be determined.
     [medium] subprocessor-undeclared: Provider 'openai' has no declared subprocessor.
   Wrote trust/ (card.json, card.md, questionnaire.yml, findings.sarif)
   Next steps
     1. Declare the region for 'openai' under models: in trust/manual.yml (provider, model_id, region, reason)
     2. Add 'openai' to trust/subprocessors.yml, or list the path under not_in_scope: in trust/manual.yml if it is a false positive
     3. Resolve the items above, then run 'trustbom propose'
   ```

   Now that the sign-off files exist, `scan` reports the status and the gaps.
   Leave them for now: page 4 fills them in the same pull request as the new
   AI. Git on Windows may print line-ending warnings; they are harmless.

   If GitHub refuses the push because the token lacks the `workflow` scope,
   run `gh auth refresh -s workflow`, then `gh auth setup-git`, and push
   again: pushing a file under `.github/workflows/` needs that permission.

## What you now have

`main` holds the sign-off files, the pull-request check and a record that is
**Not approved**. Nothing has run on GitHub yet: the check runs on pull
requests, and you open the first one on the next page.

> **In production.** A developer runs `init` once per repository and a
> platform owner reviews the generated files. Behind an internal npm registry,
> see [offline and mirrored installs](../installing.md#offline-and-mirrored-installs).

Next: [3. Add AI](3-add-ai.md).
