# Contributing to Runovel projects

Thank you for contributing. Repository-specific contribution instructions take
precedence when they exist.

## Workflow

1. Open or reference an issue when the scope needs discussion.
2. Create a short-lived branch such as `feat/short-name`, `fix/short-name`,
   `docs/short-name`, or `chore/short-name`.
3. Make focused changes and add tests appropriate to the project.
4. Update documentation and release notes when behavior changes.
5. Submit a pull request. Changes to protected branches must use pull requests.

Do not commit passwords, tokens, API keys, private keys, operational
credentials, production configuration, customer data, or unredacted logs.

Infrastructure and networking tests must be isolated. They must not
unexpectedly change a contributor or CI runner's routes, firewall, DNS,
interfaces, system services, packages, or remote infrastructure. Clearly mark
tests that require root access, containers, virtual machines, or disposable
environments.

## Review expectations

Pull requests should be small enough to review, explain compatibility and
security effects, pass required checks, and resolve reviewer conversations.
Maintainers may ask for project-specific validation before merge.
