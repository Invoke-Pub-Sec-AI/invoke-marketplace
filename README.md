# Invoke Marketplace

Each shared skill has its own install option in **Plugins → Invoke Marketplace**.

| Skill | Plugin ID |
| --- | --- |
| [Marketplace Maintenance](plugins/invoke-skills/skills/invoke-marketplace/SKILL.md) | `invoke-skills` |
| [Codex PR Review](plugins/invoke-codex-pr-review/skills/codex-pr-review/SKILL.md) | `invoke-codex-pr-review` |
| [Git Workflows](plugins/invoke-git-workflows/skills/git-workflow/SKILL.md) | `invoke-git-workflows` |
| [Summarize a Pull Request](plugins/invoke-summarize-pull-request/skills/summarize-pull-request/SKILL.md) | `invoke-summarize-pull-request` |
| [Invoke CRM](plugins/invoke-crm/skills/invoke-crm-tasks/SKILL.md) | `invoke-crm` |
| [AA Adversarial Review](plugins/invoke-aa-adversarial-review/skills/aa-adversarial-review/SKILL.md) | `invoke-aa-adversarial-review` |
| [AA Disclosure Review](plugins/invoke-aa-disclosure-review/skills/aa-disclosure-review/SKILL.md) | `invoke-aa-disclosure-review` |
| [AA Evidence Intake](plugins/invoke-aa-evidence-intake/skills/aa-evidence-intake/SKILL.md) | `invoke-aa-evidence-intake` |
| [AA Metadata Extraction](plugins/invoke-aa-metadata-extraction/skills/aa-metadata-extraction/SKILL.md) | `invoke-aa-metadata-extraction` |
| [Agentic Auditor](plugins/invoke-aa/skills/aa-project/SKILL.md) | `invoke-aa` |
| [AA Research Operations](plugins/invoke-aa-research-operations/skills/aa-research-operations/SKILL.md) | `invoke-aa-research-operations` |
| [AA Summary Release](plugins/invoke-aa-summary-release/skills/aa-summary-release/SKILL.md) | `invoke-aa-summary-release` |
| [Air University](plugins/invoke-au/skills/au-project/SKILL.md) | `invoke-au` |
| [Git and GitHub Preferences](plugins/invoke-coding-preferences/skills/coding-git-preferences/SKILL.md) | `invoke-coding-preferences` |

## Install or update a skill

Select a skill from the workspace catalog and install it. Existing users of
Git Workflows or Agentic Auditor can refresh those plugins and select any PR
or AA specialist skills they also want. Invoke CRM uses the workspace's
approved CRM connection.

For a local checkout, register the repository and install the desired plugin
by ID. For example, to install the original PR review bot, run:

```sh
codex plugin marketplace add .
codex plugin add invoke-codex-pr-review@invoke-marketplace
```

## Maintain the catalog

Create one plugin directory per skill, keep its scripts and references in the
package, and register its manifest name and local source path in
[the marketplace catalog](.agents/plugins/marketplace.json). Sync the repository
root on the main branch from the workspace Admin Console.

## Review a PR with Codex

In Codex, ask `@Codex PR Review` to use `codex-pr-review` on a GitHub PR URL.
The skill uses your signed-in Codex CLI. It can post inline findings through a
connected GitHub tool or directly with `GH_TOKEN` or `GITHUB_TOKEN` that has
pull request write access. For GitHub App installation tokens, pass the
app's bot login with `--reviewer-login`. Use `--preview` for a review without
posting.

The [GitHub Actions hook](.github/workflows/codex-pr-review.yml) runs the same
reviewer on new and updated non-draft PRs targeting the default branch from
branches in this repository. It runs the reviewer from the trusted base
revision. The hook must be on the default branch and the repository must have
an `OPENAI_API_KEY` Actions secret.
For an existing PR, use the skill locally or rerun its review job. Each run
sends the PR title, description, and complete textual patches to Codex. GitHub
receives inline comments only for findings that resolve to changed lines.

The [review prompt](plugins/invoke-codex-pr-review/skills/codex-pr-review/references/review-prompt.md)
asks Codex to verify a concrete regression and its impact before reporting it.
The runner uses structured output and validates diff anchors before posting.
[Codex review guidance](https://developers.openai.com/blog/custom-code-review-rules-for-codex)
· [Structured reviews with Codex](https://developers.openai.com/cookbook/examples/codex/build_iterative_repair_loops_with_codex)
