# Guards

Each guard turns one recurring kind of mess into a failing check. Pick by the mess you actually found; a check nobody needs is clutter too. The tools below are examples - prefer what the project already uses. Every tool here has false positives and blind spots, so treat their output as candidates and confirm before deleting.

## Structure

**Mess**: code in the wrong layer, modules reaching into each other's internals, single-use code piling up in catch-all folders.

- Boundary rules:
  - JS/TS: `eslint-plugin-boundaries`, `import/no-restricted-paths`, or `dependency-cruiser` (needs a rule set and a failing severity).
  - Python: `import-linter` contracts, run with `lint-imports`.
  - Go: `internal/` packages; `depguard` in golangci-lint.
  - JVM: ArchUnit tests.
- A **code map**: one doc listing each top-level module and what it owns, plus a small test that fails when a module directory has no row or a row names a missing directory. It catches added and removed modules only; drifting descriptions are left to review.

## Docs

**Mess**: history, plans and reports next to current docs; rotting links; committed screenshots.

- A **hygiene test** failing on archive, plan, task or report folders in the docs tree, and on image files outside the folders the project allows them in. Adjust to the project: a tutorial or design-system repository may legitimately keep images.
- A **local link and anchor check** over maintained Markdown: `lychee --offline --include-fragments` (anchors are not checked without the second flag), or a short script resolving relative paths and heading anchors. Leave external links out of CI. Exclude unmaintained material explicitly, with a comment saying why.
- Docs that describe code contracts (APIs, schemas) are better generated from or checked against the code than synced by hand.

## Dead code and dependencies

**Mess**: unused files, exports, functions and packages; packages used but not declared.

- JS/TS: `knip` for files, exports and dependencies. Configure entry points it cannot infer (scripts, serverless entries, extra test configs) and comment each exception. By default it does not report unused exports of entry files, so a published package needs its public API reviewed separately.
- Python: `vulture` (confidence-scored, expect false positives), `deptry` (DEP001 missing, DEP002 unused dependencies), `ruff` rule F401.
- Go: `deadcode` (reachability from `main` packages, so it does not suit a pure library), `staticcheck` U1000, `go mod tidy -diff` (Go 1.23+).
- Rust: `cargo machete` (heuristic), `cargo +nightly udeps` (needs nightly). `-D warnings` in CI turns every warning into an error, not just dead code.
- Elsewhere: the compiler's unused warnings promoted to errors in CI.

Results hold only for the platforms, architectures and build tags analyzed; run them for every variant you ship. These tools also miss references made through reflection, names built at run time, framework conventions and some type-only syntax, and none of them sees consumers outside the repository.

## Remote state

**Mess**: database functions, tables, routes, buckets or jobs nothing uses; environments that drift apart.

- For a database built from migrations, in CI:
  - Compute reachability from real entry points (application code, scheduled jobs, external clients you have listed) rather than "referenced by anything", which lets two unused objects keep each other alive. Triggers and policies count only when the table they belong to is itself reached.
  - Count only runtime code as a caller, not tests, allow-lists or comments. List names code builds at run time explicitly.
  - Compare full signatures and schemas, not bare names.
  - Route anything whose use cannot be established to manual review instead of failing or passing it.
- Assert retired objects stay gone after the migration chain.
- Seed legacy data before the migrations that transform it and assert the result, so a backfill stays tested after its helper is removed.
- Separately, compare each live environment's applied migrations and objects with the repository before releases: a database rebuilt from migrations cannot show objects added by hand.

## CI and workflow

**Mess**: CI so slow people stop waiting; a red default branch; flaky tests that teach everyone to rerun.

- Split CI into parallel jobs (static checks, sharded unit tests, integration, browser) so the slowest job sets the time.
- Require the exact commit or build being released to have passed the required checks, even if merges do not wait for CI.
- Flaky tests: keep the failure evidence and look for races, timing boundaries and leaks first. If a test must be quarantined, record the cause and the condition for bringing it back. Delete it only when the behavior it covers is gone or covered elsewhere.
- A pull request template field: "long-lived facts changed" (product, design, decisions, specs, glossary), answered "none" when nothing changed.

## Config and secrets

**Mess**: one file shared by consumers that should not see each other's secrets, so server keys reach test artifacts or test passwords reach the app.

- Where the project keeps secrets in local files: one file per consumer, named for it, git-ignored, with a committed example listing variable names only. Avoid names the framework or test runner loads automatically unless intended. Projects using a central secret manager follow that instead.
- Tests that read credentials redact them from output and artifacts.
