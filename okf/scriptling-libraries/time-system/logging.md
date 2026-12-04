---
description: Python-style logging, backed by structured slog-based loggers.
generated:
    by: scriptling-website/okf.py
resource: https://scriptling.dev/reference/libraries/time-system/logging/
sources:
    - resource: https://scriptling.dev/reference/libraries/time-system/logging/
status: stable
tags:
    - libraries
    - logging
title: logging
type: API Reference
---
# logging

The `logging` library provides Python-style logging functionality, compatible with the basic Python `logging` interface. It uses the [paularlott/logger](https://github.com/paularlott/logger) library under the hood with `slog` integration. Reach for it instead of `print()` whenever a script's output needs levels, structured output, or to flow through the embedder's own logging pipeline.

## Available Functions

| Function | Description |
|----------|-------------|
| `getLogger(name=None)` | Return the logger with this name, the same object on every call. `None` (or `"root"`) is the root logger. |
| `basicConfig(**kwargs)` | Set the root logger's level. See [`basicConfig`](#basicconfigkwargs) for which keywords are honoured. |
| `debug(msg, *args, **kwargs)` | Log at `DEBUG` with the root logger. |
| `info(msg, *args, **kwargs)` | Log at `INFO` with the root logger. |
| `warning(msg, *args, **kwargs)` | Log at `WARNING` with the root logger. `warn()` is an alias. |
| `error(msg, *args, **kwargs)` | Log at `ERROR` with the root logger. |
| `critical(msg, *args, **kwargs)` | Log at `CRITICAL` with the root logger. `fatal()` is an alias. |
| `exception(msg, *args, **kwargs)` | Log at `ERROR` with the exception being handled as the structured field `exception` (`"ValueError: bad input"`). Call it in an `except` block. |
| `log(level, msg, *args, **kwargs)` | Log at an integer level. |
| `getLevelName(level)` | The name of a level number (`20` gives `"INFO"`), or the number of a level name. Unknown values give `"Level <value>"`. |

Logger objects returned by `getLogger()` have the same logging methods (`debug`, `info`, `warning`, `warn`, `error`, `critical`, `fatal`, `exception`, `log`), plus:

| Method / attribute | Description |
|--------------------|-------------|
| `setLevel(level)` | Set this logger's level, as an int or a level name such as `"DEBUG"`. |
| `getEffectiveLevel()` | The logger's level, else that of its nearest dotted parent (`"a"` for `"a.b"`), else the root's. |
| `isEnabledFor(level)` | Whether a message at `level` passes this logger's effective level. |
| `name` | The logger's name. |
| `level` | The logger's own level (`0`, `NOTSET`, unless set). |

Every logging call formats `msg % args` when arguments are given, as Python does (`log.info("x=%s", x)`); a single dict argument fills `%(key)s` fields. A message that does not fit its arguments is logged with the arguments and the formatting error appended, not raised. The keyword `exc_info=True` (or an exception object) adds that exception to any level's output as the `exception` field, `extra={...}` adds the dict's items as structured fields, and `stack_info`/`stacklevel` are accepted and ignored.

## Constants

| Constant | Description |
|----------|-------------|
| `logging.NOTSET` | No level set (`0`). |
| `logging.DEBUG` | Debug level (`10`). |
| `logging.INFO` | Info level (`20`). |
| `logging.WARNING` | Warning level (`30`). |
| `logging.WARN` | Alias for `WARNING` (`30`). |
| `logging.ERROR` | Error level (`40`). |
| `logging.CRITICAL` | Critical level (`50`). |
| `logging.FATAL` | Alias for `CRITICAL` (`50`). |

## Example

```python
import logging

logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")
log = logging.getLogger(__name__)

log.debug("hidden: below the INFO level set above")
log.info("processing %d items from %s", 3, "queue")

try:
    int("abc")
except ValueError:
    log.exception("could not parse")   # adds exception="ValueError: invalid literal ..."

db = logging.getLogger("app.db")
logging.getLogger("app").setLevel(logging.WARNING)
print(db.getEffectiveLevel())          # 30, inherited from "app"
print(db.isEnabledFor(logging.INFO))   # False
print(logging.getLogger("app") is logging.getLogger("app"))  # True
```

### `basicConfig(**kwargs)`

Configures the root logger once: later calls do nothing unless `force=True`, as in Python. It accepts Python's keywords, but the host decides where and how log output is written, so only `level` has an effect:

- `level`: sets the root logger's level (int or level name). Script loggers with no level of their own inherit it.
- `format`, `datefmt`, `style`, `stream`, `filemode`, `encoding`, `errors`: accepted and ignored. The output format and destination are the host logger's. An invalid `style` still raises `ValueError`.
- `filename`, `handlers`: raise `ValueError` when given a value other than `None`. The library never opens files or installs handlers, so a script that expects a log file finds out at once rather than losing its output.
- Any other keyword raises `ValueError`, as in Python.

## Environment Isolation

Each Scriptling environment gets its own logger instance:

- Multiple environments can have different loggers without interfering with each other.
- Loggers can have different output destinations, levels, and formats.
- The logger instance is tied to the environment it was registered with.

```go
// Environment 1
p1 := scriptling.New()
logger1 := logslog.New(logslog.Config{Writer: os.Stdout}).WithGroup("app1")
logging.Register(p1, logger1)

// Environment 2 (different logger)
p2 := scriptling.New()
logger2 := logslog.New(logslog.Config{Writer: someOtherWriter}).WithGroup("app2")
logging.Register(p2, logger2)
```

## Configuration

The default logger is configured with level `INFO`, console (human-readable) format, and output to stdout. The root logger (module-level functions and `getLogger()`) writes through the host logger directly; a named logger writes through `logger.WithGroup(name)`, shown as a nested group in the output, e.g. `[scriptling.componentName]` when the host logger's own group is `scriptling`.

Levels set by a script (`basicConfig(level=...)`, `setLevel()`) only filter on top of the host logger's level: a message must pass both, so a script can make its logging quieter but never louder than the host allows. They are kept per interpreter and never change the host logger, so other interpreters, including clones and background tasks, start with no script-side levels. Until a script sets one, every level is `NOTSET` and the host logger alone decides what is shown.

## Using with the `scriptling` CLI

When running scripts via the `scriptling` CLI, the `logging` library is automatically wired to the CLI's own logger. Two flags control both the server's internal logging and any output produced through `logging.*`/`logger.*` calls in scripts:

| Flag | Environment Variable | Config Path | Values | Default |
|------|----------------------|--------------|--------|---------|
| `--log-level` | `SCRIPTLING_LOG_LEVEL` | `log.level` | `trace`, `debug`, `info`, `warn`, `error` | `info` |
| `--log-format` | `SCRIPTLING_LOG_FORMAT` | `log.format` | `console` (coloured), `json` | `console` |

These flags apply to every execution mode (script file, `--code`, `--interactive`, `--server`, `--mcp-tools`, `--mcp-exec-script`, `--lint`).

```bash
# Show debug output while running a script
scriptling --log-level debug app.py

# JSON-formatted logs for ingestion into a log aggregator
scriptling --log-level info --log-format json --server :8000 app.py

# Via environment variables (useful for .env files or container deployments)
SCRIPTLING_LOG_LEVEL=debug SCRIPTLING_LOG_FORMAT=json scriptling --server :8000 app.py
```

When `--log-level debug` is set, the HTTP and MCP servers emit additional diagnostics such as incoming requests, dispatched handlers, MCP tool invocations, and WebSocket lifecycle events.

The same options can be set in `scriptling.toml`:

```toml
[log]
level = "debug"
format = "json"
```

Priority order (highest to lowest): command-line flag, environment variable, config file, default.

## Python Compatibility

Compared to Python's `logging` module, this is a simplified implementation focused on scripts writing log messages; the host owns configuration and output:

- `basicConfig()` only sets the root level; `format`, `datefmt`, `style` and `stream` are ignored, and `filename` and `handlers` raise `ValueError` (see [`basicConfig`](#basicconfigkwargs)).
- No handlers, formatters, filters or `logging.config`: output always goes through the host logger, in its format.
- The default root level is `NOTSET` (`0`) rather than Python's `WARNING`, so `getEffectiveLevel()` returns `0` and `isEnabledFor()` returns `True` until a script sets a level; the host logger then decides (`INFO` by default).
- `CRITICAL` is written at the host logger's `error` level, and levels below `INFO` at its `debug` level.
- `exception()` and `exc_info=True` record the exception as a structured `exception` field holding `Type: message`, not a traceback appended to the message. The exception is found through the calling scope, as a bare `raise` finds it, so call `exception()` in the `except` block itself: a helper function called from an `except` inside another function does not see it. With no exception the field is left out, where Python appends `NoneType: None`.
- Logging calls return `True` rather than `None`.
- Named loggers inherit levels from their dotted parents, but there is no propagation to parent handlers and no `disabled` or `propagate` attributes.

Log messages integrate with Scriptling's output capture system alongside `print()` and other script output.

## See Also

- [sys](https://scriptling.dev/okf/scriptling-libraries/time-system/sys.md): Access argv and stdin
- [secrets](https://scriptling.dev/okf/scriptling-libraries/math-numbers/secrets.md): Generate tokens, separate from logging concerns
