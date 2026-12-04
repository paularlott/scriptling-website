---
description: Python-compatible thread pools, run calls concurrently with ThreadPoolExecutor and collect their results through futures.
generated:
    by: scriptling-website/okf.py
resource: https://scriptling.dev/reference/libraries/runtime/concurrent.futures/
sources:
    - resource: https://scriptling.dev/reference/libraries/runtime/concurrent.futures/
status: stable
tags:
    - libraries
    - runtime
    - concurrency
title: concurrent.futures
type: API Reference
---
# concurrent.futures

The `concurrent.futures` library runs calls concurrently on a pool of worker threads, as Python's `concurrent.futures` does. `ThreadPoolExecutor.submit()` schedules a call and returns a `Future`; `map()`, `as_completed()` and `wait()` collect many results. The workers are runtime background tasks, so they share the limits and cancellation of [`scriptling.runtime.background`](https://scriptling.dev/okf/scriptling-libraries/runtime/runtime.md).

```python
from concurrent.futures import ThreadPoolExecutor, as_completed
import time

def fetch(n):
    time.sleep(0.01)          # stands in for I/O
    return n * n

with ThreadPoolExecutor(max_workers=4) as executor:
    futures = {executor.submit(fetch, n): n for n in range(5)}
    results = {}
    for future in as_completed(futures):
        results[futures[future]] = future.result()

print(sorted(results.items()))
```

Expected output:

```text
[(0, 0), (1, 1), (2, 4), (3, 9), (4, 16)]
```

Calls run in the script's own environment, like Python threads: they see and can change its globals and receive their arguments as they are, not copies. The interpreter lock serializes script code, so concurrency pays off where calls wait: `time.sleep`, HTTP requests, subprocesses, database calls and other blocking operations release the lock while they wait.

## Available Functions

| Function | Description |
|----------|-------------|
| `ThreadPoolExecutor(max_workers=None, thread_name_prefix="", initializer=None, initargs=())` | Create an executor running calls on worker threads |
| `executor.submit(fn, /, *args, **kwargs)` | Schedule `fn(*args, **kwargs)` and return a `Future` |
| `executor.map(fn, *iterables, timeout=None)` | Run `fn` over the iterables concurrently; results in input order |
| `executor.shutdown(wait=True, cancel_futures=False)` | Stop accepting work, optionally waiting for it or cancelling what has not started |
| `as_completed(fs, timeout=None)` | Iterate futures as they finish |
| `wait(fs, timeout=None, return_when=ALL_COMPLETED)` | Wait for futures; returns `(done, not_done)` sets |
| `Future` methods | `result()`, `exception()`, `done()`, `running()`, `cancelled()`, `cancel()`, `add_done_callback()` |
| `ProcessPoolExecutor(...)` | Not supported: raises `NotImplementedError` |

| Constant / exception | Description |
|----------------------|-------------|
| `FIRST_COMPLETED`, `FIRST_EXCEPTION`, `ALL_COMPLETED` | `return_when` values for `wait()` |
| `TimeoutError` | Python's built-in `TimeoutError` (as in Python 3.11+); raised when a wait times out |
| `CancelledError` | Raised by `result()` and `exception()` of a cancelled future |
| `BrokenExecutor` | A `RuntimeError` subclass; raised when an `initializer` failed |
| `InvalidStateError` | Raised by `set_result()` / `set_exception()` on a future that is already done |

## Functions

### `ThreadPoolExecutor(max_workers=None, thread_name_prefix="", initializer=None, initargs=())`

Creates an executor. Use it as a context manager: leaving the `with` block calls `shutdown(wait=True)`, so every submitted call has finished afterwards.

**Parameters:**
- `max_workers` (`int` or `None`): Most calls running at once. Default: `min(32, CPUs + 4)`, as in Python.
- `thread_name_prefix` (`str`): Accepted for compatibility; worker threads are not named.
- `initializer` (callable or `None`): Called as `initializer(*initargs)` by each worker as it starts.
- `initargs` (`tuple`): Arguments for `initializer`.

**Raises:** `ValueError` if `max_workers` is not greater than 0.

```python
from concurrent.futures import ThreadPoolExecutor

def setup(name):
    print("worker ready:", name)

with ThreadPoolExecutor(max_workers=1, initializer=setup, initargs=("db",)) as executor:
    print(executor.submit(len, "hello").result())
```

Expected output:

```text
worker ready: db
5
```

### `executor.submit(fn, /, *args, **kwargs)`

Schedules `fn(*args, **kwargs)` and returns a [`Future`](#future) for it. `fn` can be any callable: a function, lambda, bound method or builtin.

**Returns:** `Future`.

**Raises:**
- `RuntimeError` after `shutdown()`, or when no worker can be started because the interpreter's background task limit is already used up.
- `BrokenExecutor` after an `initializer` failed.

```python
from concurrent.futures import ThreadPoolExecutor

def greet(name, punctuation="!"):
    return "hello " + name + punctuation

with ThreadPoolExecutor() as executor:
    future = executor.submit(greet, "ada", punctuation="?")
    print(future.result())
```

Expected output:

```text
hello ada?
```

### `executor.map(fn, *iterables, timeout=None)`

Calls `fn` with one item from each iterable, concurrently, and returns an iterator over the results **in the order of the inputs**. As in Python, every call is submitted at once (the iterables are read to the end first) and the shortest iterable ends the map.

**Parameters:**
- `fn` (callable): The function to call.
- `*iterables`: One or more iterables (lists, ranges, generators, ...).
- `timeout` (`float` or `None`): Seconds, counted from the `map()` call, for all results.

**Returns:** an iterator of results.

**Raises:** when the iterator reaches a call that raised, it raises that call's exception (the calls not yet started are cancelled); `TimeoutError` if a result is not ready in time.

```python
from concurrent.futures import ThreadPoolExecutor

with ThreadPoolExecutor(max_workers=3) as executor:
    print(list(executor.map(lambda x: x * 10, range(5))))
    print(list(executor.map(pow, [2, 3, 4], [5, 2])))
```

Expected output:

```text
[0, 10, 20, 30, 40]
[32, 9]
```

### `executor.shutdown(wait=True, cancel_futures=False)`

Stops the executor accepting work; later `submit()` calls raise `RuntimeError`. Calling it more than once is harmless.

**Parameters:**
- `wait` (`bool`): Block until every submitted call has finished. Default: `True`.
- `cancel_futures` (`bool`): Cancel the calls that have not started. Default: `False`.

```python
from concurrent.futures import ThreadPoolExecutor
import time

executor = ThreadPoolExecutor(max_workers=1)
running = executor.submit(time.sleep, 0.05)
queued = executor.submit(print, "never printed")
executor.shutdown(wait=True, cancel_futures=True)
print(running.done(), queued.cancelled())

try:
    executor.submit(print, "too late")
except RuntimeError as e:
    print("RuntimeError:", e)
```

Expected output:

```text
True True
RuntimeError: cannot schedule new futures after shutdown
```

### `as_completed(fs, timeout=None)`

Returns an iterator that yields each future in `fs` as it finishes (or is cancelled). Futures already done are yielded first; a future listed twice is yielded once.

**Parameters:**
- `fs` (iterable of `Future`): A list, set, or a dict keyed by futures.
- `timeout` (`float` or `None`): Seconds, counted from the `as_completed()` call, for every future to finish.

**Raises:** `TimeoutError`, from the iterator, when futures are still unfinished at the timeout.

```python
from concurrent.futures import ThreadPoolExecutor, as_completed
import time

def nap(seconds):
    time.sleep(seconds)
    return seconds

with ThreadPoolExecutor(max_workers=3) as executor:
    futures = [executor.submit(nap, s) for s in (0.06, 0.01, 0.03)]
    print([f.result() for f in as_completed(futures)])
```

Expected output:

```text
[0.01, 0.03, 0.06]
```

### `wait(fs, timeout=None, return_when=ALL_COMPLETED)`

Blocks until the condition in `return_when` is met or the timeout passes, then returns the named tuple `DoneAndNotDoneFutures(done, not_done)` of two sets. A timeout does not raise.

**Parameters:**
- `fs` (iterable of `Future`): Futures to wait for.
- `timeout` (`float` or `None`): Seconds to wait.
- `return_when`: `FIRST_COMPLETED` (any future finishes or is cancelled), `FIRST_EXCEPTION` (any future raises, else all complete) or `ALL_COMPLETED` (default).

**Returns:** `DoneAndNotDoneFutures(done: set, not_done: set)`.

**Raises:** `ValueError` for an unknown `return_when`.

```python
from concurrent.futures import ThreadPoolExecutor, wait, FIRST_COMPLETED
import time

with ThreadPoolExecutor(max_workers=2) as executor:
    fast = executor.submit(time.sleep, 0.01)
    slow = executor.submit(time.sleep, 0.2)
    done, not_done = wait([fast, slow], return_when=FIRST_COMPLETED)
    print(fast in done, slow in not_done)
    result = wait([fast, slow])
    print(len(result.done), len(result.not_done))
```

Expected output:

```text
True True
2 0
```

## Future

A `Future` is the pending result of one call.

| Method | Description |
|--------|-------------|
| `result(timeout=None)` | Wait for the call and return its value. If the call raised, the same exception is raised here, with its original type. Raises `TimeoutError` or `CancelledError`. |
| `exception(timeout=None)` | Wait for the call and return the exception it raised, or `None`. Raises `TimeoutError` or `CancelledError`. |
| `done()` | `True` once the call finished or the future was cancelled |
| `running()` | `True` while the call is executing |
| `cancelled()` | `True` if the future was cancelled |
| `cancel()` | Cancel a call that has not started (returns `True`); returns `False` if it is running or finished |
| `add_done_callback(fn)` | Call `fn(future)` when the future is done, or at once if it already is. An exception raised by `fn` is reported on stderr and ignored. |
| `set_result(value)`, `set_exception(exc)` | Complete a future you created with `Future()` (for tests and custom executors) |

Waiting with `result()`, `exception()`, `wait()`, `as_completed()`, `map()` and `shutdown(wait=True)` releases the interpreter lock, so the workers run meanwhile.

```python
from concurrent.futures import ThreadPoolExecutor, TimeoutError
import time

def parse(text):
    return int(text)

with ThreadPoolExecutor(max_workers=2) as executor:
    bad = executor.submit(parse, "x")
    try:
        bad.result()
    except ValueError as e:
        print("ValueError:", e)
    print(type(bad.exception()).__name__)

    slow = executor.submit(time.sleep, 0.1)
    try:
        slow.result(timeout=0.01)
    except TimeoutError:
        print("not ready yet")

    done = []
    good = executor.submit(parse, "42")
    good.add_done_callback(lambda f: done.append(f.result()))
print(done)
```

Expected output:

```text
ValueError: invalid literal for int() with base 10: 'x'
ValueError
not ready yet
[42]
```

## Security Considerations

This is an extension library: it is not built in and not part of the standard library, and a host must register it explicitly. In Go it lives in the `extlibs/runtime` package: call `runtime.RegisterFutures(p)` (the name is `runtime.FuturesLibraryName`, `"concurrent.futures"`). See [Runtime Libraries](https://scriptling.dev/okf/scriptling-docs/go-integration/library-registration.md#runtime-libraries). The CLI registers it with the runtime libraries; turn it off with `--disable-lib concurrent.futures`, or together with the whole runtime family with `--disable-lib scriptling.runtime`.

An executor cannot be used to escape the limits that apply to `runtime.background`:

- **Background task limit.** Every worker is a background task of the interpreter that submitted the work and counts against `--max-background-tasks` (`scriptling.WithMaxBackgroundTasks`) together with `runtime.background` tasks. A pool wider than the limit runs with as many workers as the limit allows; `submit()` raises `RuntimeError` only when no worker can run the call at all.
- **Memory limit.** Workers are charged to the interpreter's memory limit like background tasks, and the calls run under it.
- **Cancellation and timeouts.** Calls run under the host's context: when the host cancels the script or its timeout expires, waiting calls stop with the timeout error and queued calls never start.
- **No idle threads.** A worker ends as soon as no work is queued, releasing its task slot, so an executor that is never shut down does not hold limits or keep a script alive. Hosts that run scripts to completion (the CLI) wait for queued work at exit, as Python joins executor threads.
- **Interpreter lock.** Calls run script code under the interpreter's lock (GIL), the same machinery `runtime.background(shared=True)` uses, so shared state is never corrupted. Updates that span several statements still need coordination, as in Python.

## Python Compatibility

- `ProcessPoolExecutor` is not supported and raises `NotImplementedError`: a sandboxed script cannot start processes, and there is no process-level parallelism to offer. Use `ThreadPoolExecutor`.
- Script code does not run in parallel: as in CPython, the interpreter lock lets one call run script code at a time, and concurrency comes from calls that block.
- Worker threads are started on demand and end when the queue is empty, so an `initializer` can run more than `max_workers` times over an executor's life. `thread_name_prefix` is accepted and ignored.
- `map()` accepts `chunksize` (ignored) and does not support `buffersize`.
- `TimeoutError` is the built-in `TimeoutError`, as in Python 3.11+. `isinstance(e, OSError)` is `True` for it, as in Python.
- `Executor` (the abstract base class) is not provided.

## See Also

- [scriptling.runtime](https://scriptling.dev/okf/scriptling-libraries/runtime/runtime.md): `background()` tasks, the primitive the workers are built on
- [scriptling.runtime.sync](https://scriptling.dev/okf/scriptling-libraries/runtime/sync.md): named queues, atomics and wait groups shared across environments
- [Security Guide](https://scriptling.dev/okf/scriptling-docs/security.md): resource limits and background tasks
