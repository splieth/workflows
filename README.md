# workflows

The CI pipeline all my repos share. Each repo has the same small
`.github/workflows/ci.yml`, distributed by repo-manager, which calls
[`pipeline.yml`](.github/workflows/pipeline.yml) here.

The pipeline doesn't know any language. It installs a toolchain and runs make
targets, so every repo needs a Makefile with this interface (repo-manager
distributes one with defaults per language):

| Target | Runs | Notes |
|---|---|---|
| `setup` | before everything else | install dependencies |
| `lint` | on every PR and push | formatting, linters, type checks |
| `test` | on every PR and push | unit tests |
| `build` | on every PR and push | |
| `smoke` | on every PR and push, and after each deploy | `STAGE=local` in the check, the deployed stage after a deploy |
| `e2e` | on every PR and push | |
| `deploy` | on push to main, or manually | `make deploy STAGE=<stage>` |

`make steps` prints the targets a repo has configured. The pipeline skips
the others, so a repo without e2e tests simply has no E2E step.

## Jobs

`check` runs everything up to `e2e` and is the required status check in
every repo (`ci / check`). `deploy` runs after a green `check` on main, in a
GitHub environment named after the stage, and then runs `smoke` against it.

## Toolchain

With a `mise.toml` (or `.tool-versions`), [mise](https://mise.jdx.dev)
installs everything. Without one, the toolchain is set up from the files in
the repo root: `go.mod`, `pyproject.toml`/`uv.lock` (uv), `package.json`
(Node, `.nvmrc` if present), `Gemfile`, `pom.xml`/`gradlew` (Java 21). Repos
that keep their code in subdirectories need a `mise.toml`.

## Per-repo settings

Repo variables, all optional:

- `CI_RUNS_ON`: runner, e.g. `macos-latest` for Swift
- `DEPLOY_RUNS_ON` (iOS apps): runner for the `deploy` job alone, so the check can stay on Linux while the release needs a Mac
- `DEPLOY_STAGE`: stage for deploys from main (default `prod`)

The `deploy` job gets every secret of the repo as an environment variable
of the same name. Stage-specific secrets go into the GitHub environment of
that stage.
