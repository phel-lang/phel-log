---
description: Use when editing Phel source or tests in phel-log.
globs: src/**,tests/**,examples/**
---

# Phel conventions

- Files in `src/phel/log/` start with `(in-ns phel.log)`. A function used before its file loads gets a `(declare ...)` in `src/phel/log.phel`.
- kebab-case names, `!` for functions with side effects (`set-config!`, `emit!`), `defn-` for everything outside the public API.
- The level macros record the namespace of the caller. Keep them macros.
- An appender is a map with `:name`, `:write!` and the optional `:min-level` and `:formatter`. Add a new one as a function that returns such a map.
- An option that is `nil` takes its default.
- Test namespaces are `phel-log-tests.log.<topic>-test`. Capture events with `log/memory-appender` or `log/with-captured-events`, not from the output.
