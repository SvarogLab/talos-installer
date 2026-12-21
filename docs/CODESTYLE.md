# Code style

## Workflows

`actionlint` passes. A third-party action is pinned by commit SHA with its version in a comment. A
value from the workflow context reaches a `run` step through `env`, never inline.

## Markdown

`markdownlint-cli2` with `.markdownlint-cli2.jsonc` passes.

## Commits

Conventional commits; `cliff.toml` turns their subjects into `CHANGELOG.md`.
