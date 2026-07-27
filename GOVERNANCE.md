# Runovel Repository Governance

## Repository policy

- New repository names use lowercase kebab-case and do not contain personal names.
- The default branch is `main`; protected branches accept changes through pull requests.
- Public maintained repositories enable issues and normally disable wikis and discussions.
- Repository access is team-based; direct individual access is an exception.
- Access reviews are performed quarterly.

## Licensing

- Apache-2.0 is the default for infrastructure, services, and production operational tooling.
- MIT is the default for small libraries, SDKs, templates, and adoption-oriented utilities.
- Other licenses require an explicit, documented decision.
- Every active public repository contains a valid `LICENSE` and SPDX identifier.

Existing project licenses are not changed automatically by this policy.

## Packages and releases

- `ghcr.io/runovelhq/<package>` is the canonical container registry.
- `runovel/<package>` on Docker Hub is a compatibility and discovery mirror.
- Exact version tags are immutable. Production does not deploy `latest` and should pin an exact version and preferably a digest.
- `edge` is reserved for development builds.
- Official production containers target `linux/amd64` and `linux/arm64`.
- Production releases provide applicable checksums, an SPDX JSON SBOM, vulnerability scan results, provenance, and a Cosign keyless signature.

## Documentation

`runovelhq/docs` is the central documentation portal. Versioned technical
documentation remains with each project. The initial portal architecture uses
MkDocs Material and GitHub Pages, with `docs.runovel.com` reserved as the
future custom domain. Wikis are disabled by default; discussions are enabled
only for an active community need.

## Lifecycle

Repositories progress through `incubating`, `active`, `maintenance`,
`deprecated`, and `archived`. Migration closure requires audit,
standardization, CI, security, release continuity, verification, and
operational validation.

## Quarterly access review

An Organization Owner and a second authorized reviewer perform and document an
access review once per calendar quarter. The review covers:

- Organization Owners, Members, Outside Collaborators, and inactive accounts;
- Team membership, Security Manager membership, and direct repository access;
- GitHub Apps, approved OAuth Apps, and fine-grained PAT access where visible;
- deploy keys and organization- or repository-level webhooks;
- organization, repository, environment, and automation secrets and variables;
- repository ownership, confirming that every active repository has a valid
  `owner-team` custom property and matching Team access.

The review record contains only the review date, reviewers, scope, findings,
remediation owner, due date, and completion status. Private member data,
credentials, secret values, recovery information, and sensitive access details
must not be published in this repository. Store any restricted evidence in an
approved private administrative system.

High-risk findings, including a single-Owner condition, unknown direct access,
stale credentials, unowned active repositories, or excessive automation
permissions, require tracked remediation. Emergency access changes are reviewed
again after the incident is closed.
