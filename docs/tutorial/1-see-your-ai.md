# 1. See your AI

**Why:** before anyone signs anything off, you need to know what AI the
product uses and where that shows up in the code. One command finds it, with
no license, account or setup.

Everything this page produces is a **draft**: what the scan found, which
nobody has checked or approved. A draft can be wrong or incomplete, so you
cannot send it to a customer. Pages 2 to 6 turn a draft into an approved
record (see the [workflow diagram](../workflow-diagram.md)).

## Try it

1. **Scan the repository.** [`trustbom scan`](../cli/scan.md#example) reads
   the files Git tracks, such as `requirements.txt` and `config/models.yaml`,
   and writes what it found to `trust/`:

   **PowerShell / bash:**

   ```sh
   trustbom scan
   ```

   Output:

   ```text
   Scanned abingdon-taxi-solutions (14 tracked files)
   Draft - not approved
     1 model, 0 tools, 0 MCP servers
     2 findings: 2 medium
   Detected (1)
     model  openai/gpt-4o-mini  config/models.yaml:1
   Wrote trust/ (card.json, card.md, questionnaire.yml, findings.sarif)
   Next steps
     1. Review trust/card.md and trust/questionnaire.yml ("unknown" means no evidence was found)
     2. Correct or add facts in trust/manual.yml, then rescan
     3. Start approval: trustbom init
   ```

   It found the OpenAI model that rider support uses, and the line of the
   file it came from.

2. **Read the draft answers.** Open `trust/questionnaire.yml`. It answers
   common customer questions from what the scan found. The first two have
   answers, each with the files that support it:

   ```yaml
   status: "draft (unapproved)"
   questions:
     - id: Q1_do_you_use_ai
       question: "Do you use AI?"
       answer: "yes"
       cite:
         - "config/models.yaml"
         - "requirements.txt"
     - id: Q2_models_and_vendors
       question: "Which models and vendors are used?"
       answer: "openai: gpt-4o-mini"
       cite:
         - "config/models.yaml"
         - "requirements.txt"
     # ...
     - id: Q4_inference_region
       question: "Where does inference run?"
       answer: "unknown"
     # ...
   ```

   The excerpt leaves out other fields and questions, marked `# ...`.
   `unknown` means the repository holds no evidence for that answer. It never
   means "no". Where inference runs, how long the provider keeps data, and
   most other answers need a person to declare them; page 4 does that.

3. **Read the record.** Open `trust/card.md`, the readable version of
   `trust/card.json`. It is marked **draft (unapproved)**, shows the OpenAI
   model with its evidence, and lists the two gaps the scan found: the region
   of the model and the company that processes its data. The
   [`card.md` reference](../cli/scan.md#approval-status-in-cardmd) explains each
   section.

4. **Make a draft for AI-BOM tools.** The free draft export writes a
   [CycloneDX](https://cyclonedx.org/) file that other tools can read, marked
   as an internal draft:

   **PowerShell / bash:**

   ```powershell
   trustbom export --draft --format cyclonedx
   ```

   Output:

   ```text
   Exported draft graph <12 hex characters> to export/ (card.md, questionnaire.yml, trustbom.cdx.json)
     Internal draft - unapproved - not for customer use
   ```

   The 12 characters identify this exact record; `--verbose` adds the full
   64-character fingerprint.

   `export/` is ignored by Git. Do not commit anything yet: keep `trust/` as
   it is, and page 2 commits it with the sign-off files.

## What you now have

A draft record of the AI in the product, with the file and line behind each
fact, and draft answers to a customer's first questions. All of it is marked
draft: nobody has checked it, so you cannot send it to a customer yet. The
scan only sees what tracked files show; [what it can and cannot see](../workflow.md#what-it-can-and-cannot-see)
lists the gaps, such as direct HTTP calls to an AI API.

Next: [2. Set up sign-off](2-set-up-sign-off.md).
