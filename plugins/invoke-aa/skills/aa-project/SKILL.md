---
name: aa-project
description: Use for Agentic Auditor (AA) project routing, research operations, evidence intake, metadata extraction, adversarial and disclosure reviews, and summary release.
---

# Agentic Auditor

Match the artifact in the request to its owner. Read the instructions in the selected checkout and confirm its Git revision. A packaged worker can be older than the repository default branch.

| Task | Repository and first source |
| --- | --- |
| Prepare PBC (Provided By Client) requests, map supporting evidence, or review suggestions | `aa-pbc-workbench`. Start with `AGENTS.md` and `docs/CONTEXT.md`. Use the operator guide for review, template alignment and exports. Use the architecture and run-and-test guides for code changes. |
| Issue an SME work package, preview a returned review, or apply it | `aa-pbc-workbench` owns issuance and acceptance. Read the workbench's SME handoff and export guides and the companion's `CONTRACT.md`. For a returned `sme-reviews_*.json` file, use Galaxy's **Returned SME reviews** preview. Match the package ID and checksum to the issued copy. Inspect the pending import and preserve per-PBC review history when accepting it. Use the operator guide to distinguish direct SME coverage, template peers and earlier accepted versions when generating reviewed-data exports. |
| Import an issued package, record a subject matter expert's edits, or export their review | `aa-sme-review` imports an issued `explore-sme-package_*.json` file and keeps the attributed review journal. Read `README.md` and `CONTRACT.md`. For a protocol or shared-editor change, test the round trip across both repositories with a synthetic package, including adaptive samples and review provenance. |
| Work on a Lab question or multi-part study | Read the question folder's `QUESTION.md` and the workbench's `aa-lab` skill. For a study, also read `aa-lab-study`. Locate these under `backend/features/lab/skills/` or, in older checkouts, `review/skills/`. Follow the question's data scope and result format. |
| Process documents, diagnose a research run, or review its outputs | `aa-research-team`. Read `AGENTS.md`, the **Current root worker** section in `README.md`, the target operations guide, and the selected launcher's `main.py`. Identify the worker before choosing commands. |

## Identify the research worker

The current **PDF worker** has `src/agents.py`, `src/pii_worker.py`, `src/summarize.py` and `src/metadata.py`. It renders completed PBC and KSD results as PDFs. PBC processing is name-only. KSD summaries receive cleanup and source-aware final review, and document evidence also feeds private metadata research. Completed PDFs, failed candidates, the metadata catalog and optional review records have separate destinations. See [AA research operations](references/research-operations.md) for discovery, verification and safe startup. The root launcher can install dependencies and start a run if invoked for help.

The **legacy graph worker** has `src/cli.py`, `src/sources.py`, and `src/research_release.py`. Read the parser and configuration in the exact packaged revision. Revisions share these modules and can differ in settings, flags and return formats. Use the following guides for graph artifacts:

- [evidence intake](references/evidence-intake.md) for input selection, extraction coverage, and handling review.
- [metadata extraction](references/metadata-extraction.md) for field and system metadata.
- [adversarial review](references/adversarial-review.md) for challenging a research claim or orchestration plan.
- [disclosure review](references/disclosure-review.md) for pseudonymization and private lookup review.
- [summary release](references/summary-release.md) for the reviewed JSON return and its release checks.

Use synthetic fixtures for local round trips. Keep source materials and private lookups in the workspace approved for them. Verify the selected worker's output contract before treating an artifact as eligible for transfer.
