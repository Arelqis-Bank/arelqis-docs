# Branching Strategy

## 1. Purpose

This document defines the branch naming conventions and pull request workflow used across the Arelqis Bank repositories.

The project uses a lightweight, trunk-based workflow: `main` is the stable integration branch, and changes are developed in short-lived branches that are merged through pull requests.

## 2. Permanent branches

| Branch | Purpose |
|---|---|
| `main` | Stable, reviewed, and validated code. |

There is no permanent `develop` branch. Avoid creating additional long-lived branches unless a documented technical or release requirement justifies them.

## 3. Branch naming

Use lowercase English words, hyphens between words, and a descriptive name. Do not include spaces, accents, or personal names.

| Prefix | Use |
|---|---|
| `feature/` | New functionality |
| `fix/` | Non-urgent bug fixes |
| `hotfix/` | Urgent fixes requiring expedited handling |
| `docs/` | Documentation changes |
| `refactor/` | Code restructuring without intended behavior changes |
| `test/` | Test additions or changes |
| `ci/` | CI/CD and automation changes |
| `build/` | Build tooling and dependency configuration |

Examples:

```text
feature/customer-registration
feature/account-creation
fix/transfer-validation
hotfix/token-validation
docs/architecture-overview
refactor/account-mapping
test/ledger-entry-validation
ci/sonar-analysis
build/upgrade-spring-boot
```

## 4. Working workflow

1. Start from the latest `main`.
2. Create a short-lived branch using one of the approved prefixes.
3. Make focused changes and run the relevant checks locally.
4. Push the branch and open a pull request targeting `main`.
5. Ensure required CI checks pass and all review conversations are resolved.
6. Merge using the repository's configured merge strategy.
7. Delete the branch after merging.

Keep branches small and short-lived. If work becomes too large for one pull request, split it into smaller, independently reviewable changes.

## 5. Keeping a branch up to date

Before merging, ensure the branch includes the latest changes from `main`. Use the repository's configured update method (merge or rebase) and resolve conflicts locally.

Do not force-push shared branches. If rewriting the history of your own branch is necessary, use `--force-with-lease`, never plain `--force`, and only when doing so will not disrupt collaborators.

## 6. Hotfixes

A `hotfix/*` branch is still created from the latest `main` and merged through a pull request. The expedited process does not waive required automated checks or security review.

## 7. Releases

Release tags and release automation may be introduced when the project defines a versioning and deployment policy. Until then, do not create a permanent `release/*` branch by default.

## 8. Related documents

- [Contributing](CONTRIBUTING.md)
- [Pull request template](.github/PULL_REQUEST_TEMPLATE.md)
- [Security policy](SECURITY.md)
