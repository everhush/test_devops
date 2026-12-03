# Prototype auto-merge sandbox

Disposable synthetic fixtures only. No production credentials, deployments or applicant data. Do not treat this as production approval.

## Candidate workflow

Copy [prototype-auto-merge.yml](.github/workflows/prototype-auto-merge.yml) into the trusted default branch of a designated repository only after its isolation audit. The gate is enabled in this sandbox; elsewhere both repository variables must be set: PROTOTYPE_AUTOMERGE_ENABLED=true and PROTOTYPE_AUTOMERGE_REPOSITORY=owner/name. Leave disabled until reviewed.

- Targets existing branches matching the generic prototype-* naming pattern (simple alphanumeric suffix with dots, underscores and hyphens). It never creates or updates refs directly; only the PR squash merge API is used, with the expected head SHA.
- Validates authenticated author ID/login, complete paginated file list, candidate merge tree, both rename paths, file modes, case collisions, ownership of existing submissions and size limits. Requires a nonempty README.md in PROTOTYPE/<login>/; this checks presence, not whether instructions actually work.
- Runs on the default branch, scheduled every ten minutes (subject to GitHub scheduling delays), manual dispatch, and trusted main/master workflow-file updates. No PR code checkout, dependency installation or external actions. The former pull_request_target event is blocked by default for public repositories as of 2026-12-02; no event-policy override is needed for this polling approach.
- The API token uses contents:write and pull-requests:read. No PAT, production secrets or deployment environment is needed.
- A merged PR is a submission receipt, not approval or selection.

## Required before rollout

Protect default branch workflow edits. Protect prototype-* creation, deletion, force pushes and direct writes; configure a reviewed sole-writer/bot policy compatible with squash merging. The YAML does not grant or enforce these repository-level restrictions. The merge API supports an expected head SHA, not an atomic expected base SHA, so independent base writers must be excluded. Keep ordinary development protections intact. Audit all CI, PR integrations, scanners, apps and webhooks at each repository. Keep submission branches free of workflows and exclude them from ordinary build, test, scan and deployment events. Test actual fork submissions using a separate account and verify no external integration executes. Do not copy to production until all these checks pass. Disable production processing by clearing PROTOTYPE_AUTOMERGE_ENABLED.

## Sandbox evidence

- PR #1: valid imxade submission, squash merged by github-actions[bot].
- PR #2: root README change, blocked by path policy.
- Missing target: GitHub rejects PR creation with HTTP 422.
- Acceptance run: https://github.com/everhush/test_devops/actions/runs/47075226944
- Secondary accounts could not open same-repository PRs because they lacked collaborator access; a fork-based test is still required.
