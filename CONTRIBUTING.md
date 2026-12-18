# Contributing

## Where a change goes

| Change | Where |
| --- | --- |
| Scope, schedule, roles, risks | `docs/specs/spmp/` |
| Quality checks and stage gate records | `docs/specs/sqap/` |
| Branch, version and approval rules | `docs/specs/scmp/` |
| A decision, with the options turned down | a new file in `docs/adr/` and a row in its `README.md` |

Start from [docs/specs/README.md](docs/specs/README.md).

## Workflow: GitHub Flow

1. Open an issue for the work, or pick up an existing one. Typo fixes do not need one.
2. Branch off `main`. Name the branch after the work: `plan-docs`, `request-form`.
3. Open a pull request that closes the issue.
4. Squash merge into `main` after the repository owner approves, then delete the branch.

- Never push directly to `main`.
- One pull request does one thing.
- Finish and confirm a stage document before starting the next stage.

## Pull requests

- The PR title follows the commit message format below. It becomes the commit message on `main`.
- The body comes from the [default template](https://github.com/seren-wib/.github/blob/main/.github/pull_request_template.md). Keep every section.
- Put `writing by <model name>` directly above the `Fixes #N` line when a model wrote the pull request.

## Commit messages

```
<type>(<scope>): <summary>
```

- `type` is one of: `feat`, `fix`, `docs`, `refactor`, `style`, `test`, `chore`, `ci`
- `scope` is one of: `spmp`, `sqap`, `scmp`, `adr`. Omit it for root files or changes touching several.
- `summary`: English, imperative verb, lowercase, no trailing period, 50 characters or fewer.

Examples:

```
docs(spmp): narrow the page list
docs(sqap): record the plan gate
docs(scmp): add the release tag rule
docs(adr): choose the photo source
```

## CI and deploy

There are no workflows yet. Nothing deploys automatically.

## Language

- Code, comments, commit messages, PR titles, issue titles and config files are in English.
- Documents in `docs/` are in Korean. Technical terms in them stay in English.

## Do not commit

- `.env`, `node_modules/`, `dist/`, `.astro/`
- Real names, phone numbers or addresses. Everything on the site is fictional.
- Photos, text or logos copied from other sites.
