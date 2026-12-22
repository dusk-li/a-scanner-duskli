<!-- version: 1.0.0 -->
# Current PR Contract

This contract constrains implementation scope for the active PR. Update
it when scope is explicitly amended. If a requested action falls outside
approved scope, stop and escalate before proceeding.

## Goal
Prevent issue-controlled JavaScript execution in the review-request workflow
and reduce exposure of checkout credentials without disrupting result publication.

## Non-goals
Do not change other workflows, scanner behavior, or triggers.

## Approved scope
Update and validate the review-request workflow, then push a branch and open
a pull request as requested.

## Forbidden scope
Do not deliberately trigger workflows, merge the pull request, retrieve workflow
logs, or handle potentially exposed credentials.

## Architectural constraints
Preserve issue handling, comments, scanning, and data-repository pushes.

## Security constraints
Treat issue content as data, not code. Do not persist checkout credentials or
print tokens. Scope the data token to the steps that need it.

## Files expected to change
`.github/workflows/on-review-request.yml` and this contract.

## Tests / validation
Run local workflow syntax and focused behavioral checks, including a simulated
issue-controlled URL, local push, and mocked authentication.

## Stop conditions
Stop on unexpected conflicting worktree changes or exposure of sensitive data.

## Escalation triggers
Escalate remote changes beyond the approved branch and pull request, or changes
to triggers, scanner behavior, or other workflows.

## Context reset notes
Revert the workflow and this contract to roll back. Merging and deployment
require separate user authorization.
