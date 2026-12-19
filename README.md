# raven-log

[![CI](https://github.com/martian56/raven-log/actions/workflows/ci.yml/badge.svg)](https://github.com/martian56/raven-log/actions/workflows/ci.yml)

A leveled logger for Raven. Four levels, a minimum-level filter, colored tags
when you want them, and an optional name to mark which part of the app a line
came from. It's just `lib.rv`, no dependencies.

## Install

```toml
[dependencies]
"github.com/martian56/raven-log" = "v0.11.0"
```

## Usage

For a quick script, the package-level functions log through a shared logger set
to Info:

```rust
from "github.com/martian56/raven-log" import info, warn, error

fun main() {
    info("server started")
    warn("disk almost full")
    error("connection refused")
}
```

When you want your own settings, build a `Logger` and chain the configuration.
Each call hands back a configured copy, so a `Logger` is just a value you can
pass around:

```rust
from "github.com/martian56/raven-log" import Logger, Level

fun main() {
    let log = Logger.new().named("api").level(Level.Debug)
    log.debug("handling GET /users")
    log.info("200 OK in 4ms")

    // No color, and only Warn and above:
    let q = Logger.new().colored(false).level(Level.Warn).named("worker")
    q.info("this one is dropped")
    q.warn("retrying job 42")
}
```

Lines go to standard output as `[LEVEL] name: message`. The name and its colon
are left off when the logger doesn't have one. The level tag is colored when
stdout is a terminal and `NO_COLOR` is unset, so output redirected to a log
file stays plain; `.colored(true)` or `.colored(false)` overrides that. This
needs Raven 3.3.0 or newer.

## Levels

`Debug`, `Info`, `Warn`, `Error`, in that order. A logger drops anything below
its minimum, so a `Warn` logger stays quiet about `Debug` and `Info`.

## API

### `Logger`

| Method | Description |
|--------|-------------|
| `Logger.new()` | A logger at `Info`, unnamed, colored on a terminal |
| `log.level(min)` | A copy with a new minimum level |
| `log.named(name)` | A copy tagged with `name` |
| `log.colored(on)` | A copy with color on or off |
| `log.debug(msg)` / `info` / `warn` / `error(msg)` | Log at that level |
| `log.log(level, msg)` | Log at an explicit level |
| `log.enabled(level)` | Would a message at `level` be emitted? |
| `log.render(level, msg)` | The line it would print, without printing it |

### Package-level functions

`debug`, `info`, `warn`, and `error` each log through the shared default logger.
For anything other than its defaults, use a `Logger`.

### `Level`

The enum behind it all. It derives `Eq`, `Ord`, and `ToString`, so you can
compare levels directly. `level.label()` gives the padded tag (`"INFO "`) and
`level.color()` the ANSI escape.

## Requirements

Needs Raven 3.0.0 or newer. `@derive(Ord)` is what puts the levels in order.

## License

MIT
