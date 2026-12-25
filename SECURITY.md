# Security Policy

## Supported versions

Security fixes are made against the latest version on the default branch. Older
versions are not guaranteed to receive security updates.

## Reporting a vulnerability

Please report suspected vulnerabilities privately. Use the **Report a
vulnerability** option on this repository's **Security** tab if it is available.
If private vulnerability reporting is not enabled, contact the repository
maintainer privately through GitHub. Do not report security issues in public
issues, discussions, or pull requests.

When reporting, include the affected version or commit, steps to reproduce,
potential impact, and any relevant logs or proof of concept. Remove credentials,
tokens, personal data, and other sensitive information before sharing. If you
used `gh secure --dry-run`, you may include its relevant output, after checking
it for secrets.

Please allow the maintainer a reasonable amount of time to investigate and
coordinate a fix before publicly disclosing the issue. No response time or
resolution timeline is guaranteed.

## Scope

Reports may include vulnerabilities in this repository's Flask application or
its authentication and session-handling integration with Okta. This project is
an example application; its README's production deployment and security
considerations should be reviewed before using it in a production environment.
