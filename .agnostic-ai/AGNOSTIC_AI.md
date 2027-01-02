# phel-log

Logging library for [Phel](https://phel-lang.org/): configuration is one map, appenders and formatters are data. It works with Monolog handlers and PSR-3.

## Layout

```
src/phel/log.phel        namespace phel.log: cross-file declarations and the loader
src/phel/log/            level, event, format, appender, monolog, config, processors, core
src/php/PsrLogger.php    PSR-3 adapter, the only PHP class
tests/log/<topic>-test.phel   tests per topic; tests/e2e-test.phel runs whole scenarios
examples/                scripts that `composer smoke` runs
docs/                    user docs: config, appenders, Monolog, PSR-3
```

## Commands

- `composer test`: every test. One test while working: `vendor/bin/phel test --filter=<name>`.
- `composer format`: format Phel source. `composer format:check` is the CI gate.
- `composer lint`: unused names and shadowed core functions are errors (`phel-lint.phel`).
- `composer smoke`: runs the examples end to end. CI runs it too.

## Git

- Conventional commits: `feat:`, `fix:`, `ref:`, `chore:`, `docs:`, `test:`, `ci:`. No AI mention.
- User-facing changes update `## [Unreleased]` in `CHANGELOG.md` and the page in `docs/` that covers them.
- Releases go through `./release.sh`, first with `--dry-run`. The real run pushes and publishes, so wait for the user's go.

Edit specs under `.agnostic-ai/`, then run `agnostic-ai sync`. Never edit `CLAUDE.md`, `AGENTS.md`, `.claude/`, `.codex/` or `.agents/` by hand. Paths in the specs are relative to the repository root.
