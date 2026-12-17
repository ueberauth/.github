# Contributing

Thanks for helping out! This guide applies to every Ueberauth repository that does not have its own
`CONTRIBUTING.md`. Check the repository's README and any `.agents/PROJECT.md` for project-specific notes.

By taking part you agree to follow our [Code of Conduct](https://github.com/ueberauth/.github/blob/master/CODE_OF_CONDUCT.md).

## Before you start

- **Bugs and small fixes:** open a pull request directly.
- **Larger changes** (new public API, behavior changes, replacing a dependency): open an issue first so we can agree
  on the approach before you spend time on it.
- **Security problems:** do not open an issue. Follow the [security policy](https://github.com/ueberauth/.github/blob/master/SECURITY.md).

## Making a change

1. Fork the repository and create a topic branch from the default branch.
2. Install dependencies and make sure the tests pass before you change anything, for example `mix deps.get && mix test`.
3. Make your change with tests that cover it. Run the formatter and linters the project uses
   (`mix format`, and `mix credo` if the project has a `.credo.exs`).
4. Update documentation and examples affected by the change.
5. Push to your fork and open a pull request against the default branch.

## Pull requests

- Title the pull request using [Conventional Commits](https://www.conventionalcommits.org/), for example
  `fix: handle missing state cookie` or `feat: add timeout option`. Pull requests are usually squash merged, so the
  title becomes the commit message.
- Explain what changed and why, and link the issue it fixes.
- Keep each pull request focused on one change.
- Do not bump the version in `mix.exs` or edit `CHANGELOG.md`; releases are handled by the maintainers.

Maintainers review pull requests as time allows. If yours has had no response in a couple of weeks, a polite
comment on it is welcome.
