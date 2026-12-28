# ui-stream

[![CI](https://github.com/0RAJA/ui-stream/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/0RAJA/ui-stream/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/ui-stream?include_prereleases=true)](https://pypi.org/project/ui-stream/)
[![License: MIT](https://img.shields.io/github/license/0RAJA/ui-stream)](https://github.com/0RAJA/ui-stream/blob/main/LICENSE)

[简体中文](README.md) · [Documentation](docs/README.en.md) · [CI](https://github.com/0RAJA/ui-stream/actions/workflows/ci.yml)

**UI progress for background tasks: live updates, bounded archiving, and result commit before completion notification.**

A break in live progress delivery should not fail a business task. Nor should the UI be told that a task has finished before its result is committed.

ui-stream coordinates these two paths for Python applications that already own background tasks and business storage. **No third-party core dependencies; the host owns storage and the task lifecycle.**

![Task calls Runtime; the host supplies three ports; the UI reads live events and snapshots](docs/diagrams/architecture.en.png)

## Quick start

Use Python ≥3.11 and an activated virtual environment. The installed import name is `ui_stream`:

```sh
python -m pip install ui-stream
```

See one complete execution with the repository's [Counter](examples/counter.py). Install and run it from the **root of the source repository**:

```sh
python -m pip install --no-deps .
python -m examples.counter
```

```python
from ui_stream import StreamPolicy
from examples.counter import make_counter

runtime, channel, store = make_counter(policy=StreamPolicy(checkpoint_event_count=1))
runtime.send(4)
runtime.send(9)
runtime.finish(status="DONE", completion=13)
assert store.snapshot.latest == 9 and store.snapshot.result == 13
```

The progress snapshot is 9; the final business result is 13. Counter uses in-memory storage (lost on process exit) and a custom `DONE` terminal status; the default JSON codec uses `SUCCESS` / `FAILED`.

Want to see disconnects, refreshes, and failure recovery in a browser? Run the [SQLite Demo](demos/sqlite/README.en.md) (macOS/Linux). The repository examples and Demo use dedicated demonstration data and are excluded from wheel/sdist.

## Design principles

- **Separate progress from results:** live publication may degrade, progress buffering is bounded, and progress integrity is independent of business success or failure.
- **Commit before notification:** `finish()` first saves the archive tail, terminal state, and final result through the host's transaction, then attempts completion notification. Commit failures propagate to the host; notification failures after commit do not undo the result.
- **Compose, don't inherit:** Runtime coordinates three interchangeable ports without taking ownership of task execution, domain models, or persistence.

## Connect your application

After creating one execution, assemble `StreamRuntime` with three ports. Runtime inheritance is unnecessary.

| Port | Responsibility |
| --- | --- |
| `EventCodec` | Construct events and encode them for size accounting |
| `LivePublisher` | Publish live events |
| `ArchiveStore` | Save progress in batches and commit the final result atomically |

The host owns scheduling, authorization, transactions, execution ownership checks (fencing stale writers), retries, HTTP, snapshot queries, and reconnect handoff. The core is synchronous and does not guarantee complete event history, lossless reconnects, or exactly-once delivery. If you only need to stream an iterator to a browser, an existing SSE framework is usually sufficient.

[Architecture and integration](docs/architecture.en.md) · [API](docs/api.en.md) · [Choosing a solution](docs/comparison.en.md)

## Installation profiles

| Installation | Purpose and dependencies |
| --- | --- |
| Core wheel | Standard library; Runtime, ports, archive helpers, and synchronous SSE bodies |
| `[json]` | Default JSON events/codecs and Redis-cursor reader; Pydantic ≥2.10,<3 |
| `[redis]` | Adds the Redis live-store adapter; Pydantic ≥2.10,<3 and redis-py ≥3.5.3 |

`0.1.x` patch releases preserve compatibility for documented public APIs, port protocols, and configuration semantics. Incompatible changes use a new `0.x` minor version and include migration guidance.

[Performance charts](docs/performance.en.md) · [Migration](docs/migration.en.md) · [Changelog](CHANGELOG.en.md) · [Contributing](CONTRIBUTING.en.md) · [Security](SECURITY.en.md) · [Releasing](docs/releasing.en.md)

CI covers Python 3.11–3.14 on Linux/macOS plus quality, security, and distribution checks; see [check scope](CONTRIBUTING.en.md#development-checks).
[Full MIT license](LICENSE) · [Provenance and upstream declaration](docs/license.en.md)
