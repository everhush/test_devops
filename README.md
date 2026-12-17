# Prototype submission gate: GitHub Actions validation sandbox

This repository tests a reusable GitHub Actions workflow for validating and automatically squash-merging structured prototype submissions. It is intended for maintainers collecting independent contributor submissions through pull requests.

Disposable synthetic fixtures only. No production credentials, deployments or applicant data. Do not treat this as production approval.

## Standardized workflow

Use [prototype-auto-merge.yml](.github/workflows/prototype-auto-merge.yml) on the trusted default branch of repositories after verifying branch protection rulesets and CI isolation. Submission processing is enabled by default. The current workflow does not require the branch API to report `protected: true`, so maintainers must establish and verify repository-level protections separately.

- Targets existing branches matching the generic `prototype-*` naming pattern (simple alphanumeric suffix with dots, underscores and hyphens). It never creates or updates refs directly. Only the PR squash merge API is used, with the expected head SHA, processed FIFO (`sort=created&direction=asc`).
- Validates authenticated author ID/login, complete paginated file list, candidate merge tree, both rename paths, file modes, case collisions, ownership of existing submissions, and standardized limits (**25 MiB** max per file including showcase videos, **50 MiB** max total submission size, **500** max changed files). Requires a nonempty README.md in `PROTOTYPE/<login>/`. This checks presence, not whether instructions actually work.
- Runs on the default branch via PR comment triggers (`issue_comment` on PRs), manual dispatch (`workflow_dispatch`), trusted main/master workflow-file updates, and scheduled reconciliation (`*/10 * * * *` fallback, subject to GitHub scheduling delays). The current workflow also declares `pull_request_target` for matching prototype branches, which depends on the repository's GitHub Actions event policy. No PR code checkout, dependency installation or external actions. Verify active event policy before relying on immediate processing.
- The API token uses `contents:write` and `pull-requests:read`. No PAT, production secrets or deployment environment is needed.
- A merged PR is a submission receipt, not approval or selection.

## Repository protections

Default (`~DEFAULT_BRANCH`) and submission (`refs/heads/prototype-*`) branches are protected via GitHub repository rulesets enforcing pull requests, no force pushes (`non_fast_forward`), and no unauthorized deletions (`deletion`), with `protected: true` verified via the branches API and zero contributor bypass. The YAML does not replace repository-level rulesets. Keep ordinary development protections intact, keep submission branches free of workflows, and exclude `prototype-*` from ordinary build, test, scan and deployment events.

## Sandbox evidence

- PR #1: valid imxade submission, squash merged by github-actions[bot].
- PR #2: root README change, blocked by path policy.
- Missing target: GitHub rejects PR creation with HTTP 422.
- Acceptance run: https://github.com/everhush/test_devops/actions/runs/47075226944
- Secondary accounts could not open same-repository PRs because they lacked collaborator access. A fork-based test is still required.
