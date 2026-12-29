# Contributing

## How to contribute

- Bug: open an issue with the steps to reproduce, what you expected, what happened, and your browser and OS.
- Feature: open an issue first and agree on the scope before writing code.
- Typo or small docs fix: open a pull request directly.

## Workflow

1. Branch off `main`. Name the branch after the work: `request-form`, `fix-header-link`.
2. Write the test first, then the code.
3. Open a pull request with `Closes #N`. One pull request does one thing. Never push directly to `main`.
4. Squash merge after the repository owner approves.

Nothing deploys automatically.

## Code style

- Tests: start the test name with the requirement ID, e.g. `FR-03`.
- Code and comments are in English. Comments say why, not what.

## Commit messages

`<type>(<scope>): <summary>`, also used for the pull request title. Example: `docs(spmp): narrow the page list`.

- `type`: `feat`, `fix`, `docs`, `refactor`, `style`, `test`, `chore`, `ci`
- `scope`: `spmp`, `sqap`, `srs`, `sdd`, `stp`, `sip`, `adr`. Omit it when a change touches several.
- `summary`: English, imperative, lowercase, no trailing period, 50 characters or fewer.

## Documentation

Update the document in the same pull request as the code. Start from [docs/specs/README.md](docs/specs/README.md).

- Requirement: `srs.md`. Design: `sdd.md`. Test: `stp.md`. Scope or schedule: `spmp.md`. Decision: `docs/adr/`.

## Do not commit

- `.env`. Add new keys to `.env.example` instead.
- `node_modules/`, `dist/`, `.astro/`
- Real names, phone numbers or addresses. Everything on the site is fictional.
- Photos, text or logos copied from other sites.
