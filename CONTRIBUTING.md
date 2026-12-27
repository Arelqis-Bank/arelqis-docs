# Contributing to Arelqis Bank
# TESTE
## 1. Scope

This document describes the contribution workflow for the Arelqis Bank repositories. It applies to maintainers and anyone who is granted permission to contribute.

Arelqis Bank is a fictional software engineering project. It is not a real bank or payment institution and must not be used to process real funds or sensitive customer information.

## 2. Before starting

- Check the repository README and relevant architecture decision records (ADRs).
- Search existing issues and pull requests to avoid duplicating work.
- For significant changes, discuss the proposed approach before implementation.
- Keep changes aligned with the service's bounded context and data ownership.

## 3. Development workflow

1. Update your local `main` branch.
2. Create a branch following [BRANCHING.md](BRANCHING.md).
3. Implement one focused change.
4. Add or update tests where behavior changes.
5. Run the relevant build, tests, formatting, and static analysis.
6. Update documentation and API/event contracts when applicable.
7. Open a pull request targeting `main`.

Do not commit directly to `main`.

## 4. Pull requests

Every change must be submitted through a pull request, except for explicitly documented repository bootstrap or recovery procedures performed by an authorized maintainer.

A pull request should:

- Explain the problem and the proposed solution.
- Describe relevant design or behavioral changes.
- Include tests and their results.
- Identify API, event, database migration, configuration, and documentation impacts.
- Call out security, privacy, compatibility, or operational considerations.
- Link related issues or ADRs when applicable.

Use the repository's pull request template.

## 5. Quality expectations

Before requesting a merge:

- Ensure the project builds successfully.
- Ensure relevant automated tests pass.
- Add regression tests for bug fixes where practical.
- Avoid committing generated files unless the repository requires them.
- Avoid unrelated formatting or refactoring changes.
- Do not introduce credentials, tokens, private keys, or personal data.
- Do not weaken security controls merely to make a pipeline pass.

The repository's CI checks are authoritative for merge eligibility. A local successful run does not replace required CI checks.

## 6. Reviews and approvals

Pull requests must have all required automated checks passing and all review conversations resolved.

When additional collaborators are available, changes should receive at least one approval from someone other than the author. For a single-maintainer workflow, repository rules must be configured so that approval requirements do not make merging impossible. Automated checks and the pull request process still apply.

Authors should respond to review feedback constructively and update the pull request with focused commits.

## 7. Commit guidance

Write clear, concise commit messages that describe the change. Prefer imperative wording and keep commits focused.

Examples:

```text
Add customer registration endpoint
Validate transfer idempotency key
Document ledger posting rules
```

A stricter commit-message convention may be adopted later through a separate decision.

## 8. Security issues

Do not report suspected vulnerabilities in public issues or pull requests. Follow [SECURITY.md](SECURITY.md).

## 9. Questions

For project-specific questions, use the repository's issue tracker or the communication channel designated by its maintainers.
