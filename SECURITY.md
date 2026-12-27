# Security Policy

## 1. Project scope

Arelqis Bank is a fictional digital banking platform created for software engineering study and portfolio purposes.

It does not provide real banking services, hold deposits, execute real transfers, connect to the Brazilian payment infrastructure, or authorize the use of real customer or payment data.

All financial flows and PIX-related behavior in this project must remain simulated unless the project scope is formally changed and the legal, regulatory, security, and operational implications are independently assessed.

## 2. Supported versions

Security fixes are applied to the latest maintained version of each repository's default branch (`main`). Older versions are not guaranteed to receive security updates unless explicitly stated in that repository.

## 3. Reporting a vulnerability

Please do not disclose suspected vulnerabilities in public issues, discussions, pull requests, or social media.

If GitHub private vulnerability reporting is enabled for the repository, use the repository's **Security → Advisories → Report a vulnerability** workflow.

If private vulnerability reporting is not available, contact the repository maintainer privately through the contact method published in the GitHub organization profile. Do not include exploit details or sensitive data in a public issue while requesting contact.

The project currently has no guaranteed security response SLA. Reports will be reviewed as soon as reasonably possible.

## 4. What to include

A useful report includes, where safe:

- Affected repository, component, and version or commit.
- A concise description of the suspected issue and its potential impact.
- Reproduction steps or a minimal proof of concept that does not access real systems or data.
- Relevant logs or screenshots after removing secrets and personal information.
- Any suggested mitigation.

Do not test against systems, accounts, or infrastructure that you do not own or have explicit permission to assess.

## 5. Handling and disclosure

The maintainer will assess the report, determine affected components, and coordinate a fix and disclosure where appropriate.

Please allow reasonable time for investigation and remediation before any public disclosure. Do not publish exploit code or details that could put users or third parties at risk.

## 6. Secrets and sensitive data

Never commit passwords, API keys, access tokens, private keys, certificates, database credentials, production secrets, or personal data.

If a secret is exposed:

1. Revoke or rotate it immediately.
2. Identify where it was used and assess potential access.
3. Remove it from the repository and relevant history where appropriate.
4. Review logs and access records.
5. Report the incident privately to the maintainer.

Deleting a secret from the latest commit does not make an exposed credential safe. Treat it as compromised and rotate it.

## 7. Security baseline

Repositories should, where supported by the GitHub plan and repository visibility:

- Enable the dependency graph and Dependabot alerts.
- Enable Dependabot security updates.
- Use least-privilege GitHub Actions token permissions.
- Store automation secrets in GitHub's secrets facilities, never in source code.
- Require pull requests and successful CI checks before merging into `main`.
- Review dependency and container image updates.
- Keep security-sensitive configuration and documentation current.
