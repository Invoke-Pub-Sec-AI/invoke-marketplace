---
name: git-workflow
description: Use when planning a feature branch, making small commits, or reviewing whether a pull request has a single, easy-to-verify purpose.
---

# Feature branches, commits, and pull requests

## Start from the intended base

Read the repository's contribution guidance and inspect `git status --short --branch`. Use the requested base or the repository's integration branch. If an existing task branch already targets that base, continue there. For new work, use `feature/<feature-name>` for a feature or `bugfix/<name>` for a standalone fix. Choose a short, hyphenated name, such as `feature/invoice-export` or `bugfix/empty-invoice-total`. Create it with `git switch -c <branch> <base>`.

Inspect existing changes with `git diff` and `git diff --cached`. If unrelated changes are already staged or the working edits would overlap, use `git worktree add -b <branch> <new-directory> <base>` to start in a separate checkout. The new worktree has its own index, so committing there preserves the user's staged changes and working files.

## Choose a reviewable unit

Prefer small feature PRs. Give each PR one outcome a reviewer can understand, verify, and merge independently. Keep the implementation, regression tests, and relevant documentation together. Keep fixes to the feature on the same PR, including defects found during review. Put unrelated fixes or cleanup in separate PRs. If a change must build on an unmerged prerequisite, branch from that prerequisite, target it as the PR base, and identify the dependency in the description.

Judge scope by the decisions a reviewer needs to make. Replacing the same outdated word across 80 help pages can be one commit in one PR if every replacement follows the same rule. State the rule in the PR and check for missed or unintended replacements. A separate change to what the instructions tell readers to do deserves its own review.

When committing is in scope, commit as soon as each small, coherent step works. A feature PR can have several commits. For example, first extract an existing formatter without changing its output, then add the requested format with its tests, then document the new format. Each commit should make sense on its own and leave the branch working.

## Stage, verify, and review

- Stage the intended files or use `git add -p` for mixed changes. Inspect `git diff --cached` and `git diff --cached --check` before committing. Leave unrelated staged work for its owner.
- Run the checks that exercise the changed behavior. When committing is in scope, use a message that states the outcome. Confirm the result with `git show --stat HEAD` and `git status --short`.
- Before proposing a PR, inspect `git log --oneline <base>..HEAD` and `git diff <base>...HEAD`. The three-dot diff compares the branch with its merge base. Check staged, unstaged, and untracked work separately because the branch diff only shows commits.
- Describe the purpose, observable change, checks actually run, and any prerequisite PR. For local-only work, prepare the description from local refs. When asked to publish, use `git` for the push and `gh pr create --base <base> --head <branch> --body-file <file>` for the PR.
