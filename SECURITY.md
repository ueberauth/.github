# Security policy

This policy applies to every repository in the organization that does not have its own `SECURITY.md`.

## Reporting a vulnerability

Please do not open a public issue, discussion, or pull request for a security problem.

Report it privately through GitHub: open the **Security** tab of the affected repository and choose
**Report a vulnerability**. Only the maintainers can see the report.

If you cannot use GitHub and the project is a package published on Hex.pm, you can report to the
[Erlang Ecosystem Foundation CNA](https://cna.erlef.org/contact), which can assign CVE identifiers and help
coordinate disclosure.

A useful report says which package and version you tested, where the problem is in the code, how to reproduce it, and
what an attacker could do with it. A small failing test is ideal. Please use placeholder values, never real
credentials, secrets, or personal data.

## Supported versions

Security fixes are made to the latest release of each package. Older versions are not patched; if you cannot upgrade,
tell us why in your report so we understand your situation. We follow
[Elixir's compatibility and deprecation policy](https://hexdocs.pm/elixir/compatibility-and-deprecations.html) and
support only recent Elixir versions.

## What to expect

The maintainers will acknowledge the report, work with you on a fix, and credit you in the advisory if you wish.
Please give us reasonable time to release a fix before disclosing the issue publicly.
