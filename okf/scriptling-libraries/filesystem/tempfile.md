---
description: Temporary file and directory creation with security restrictions.
generated:
    by: scriptling-website/okf.py
resource: https://scriptling.dev/reference/libraries/filesystem/tempfile/
sources:
    - resource: https://scriptling.dev/reference/libraries/filesystem/tempfile/
status: stable
tags:
    - libraries
    - filesystem
title: tempfile
type: API Reference
---
# tempfile

The `tempfile` library creates temporary files and directories, similar to Python's `tempfile` module. All temporary paths are created with restrictive permissions (0600 for files, 0700 for directories) and are subject to the same `allowedPaths` restrictions as other filesystem libraries.

## Available Functions

| Function | Description |
|----------|-------------|
| `mkstemp(suffix="", prefix="tmp", dir=None)` | Create a temporary file and return its path. |
| `mkdtemp(suffix="", prefix="tmp", dir=None)` | Create a temporary directory and return its path. |
| `TemporaryDirectory(suffix="", prefix="tmp", dir=None, ignore_cleanup_errors=False, delete=True)` | Create a temporary directory that is removed when the `with` block ends. |
| `gettempdir()` | Return the default temporary directory. |
| `gettempprefix()` | Return the default prefix (`"tmp"`). |

## Functions

### `mkstemp(suffix="", prefix="tmp", dir=None)`

Creates a new temporary file and returns its path. The file is created with mode `0600` (owner read/write only) and immediately closed — unlike Python's `mkstemp`, which returns a file descriptor, this returns just the path.

**Parameters:**
- `suffix` (`str`, keyword-only): Suffix for the filename. Default: `""`.
- `prefix` (`str`, keyword-only): Prefix for the filename. Default: `"tmp"`.
- `dir` (`str` or `None`, keyword-only): Directory to create the file in. Default: the system temp directory.

**Returns:** `str`: the absolute path to the created file.

```python
import tempfile

# Simple temp file
path = tempfile.mkstemp()

# With a specific prefix and suffix
config = tempfile.mkstemp(prefix="app_", suffix=".toml")
# e.g. /tmp/app_4827361.toml
```

### `mkdtemp(suffix="", prefix="tmp", dir=None)`

Creates a new temporary directory and returns its path. The directory is created with mode `0700` (owner only).

**Parameters:** Same as `mkstemp`.

**Returns:** `str`: the absolute path to the created directory.

```python
import tempfile

scratch = tempfile.mkdtemp(prefix="build_")
# e.g. /tmp/build_9182736

# ... use scratch for intermediate files ...

import shutil
shutil.rmtree(scratch)  # clean up
```

### `TemporaryDirectory(suffix="", prefix="tmp", dir=None, ignore_cleanup_errors=False, delete=True)`

Creates a temporary directory, as `mkdtemp` does, and returns an object whose `name` attribute is its path. Used with `with`, the path is bound by `as`, and the directory and everything in it are removed when the block ends, even when the block raised.

**Parameters:**
- `suffix`, `prefix`, `dir`: as for `mkstemp`.
- `ignore_cleanup_errors` (`bool`, optional): Ignore errors while removing the directory. Default: `False`.
- `delete` (`bool`, optional): Remove the directory when the `with` block ends. Default: `True`.

**Returns:** a `TemporaryDirectory` object with a `name` attribute and a `cleanup()` method, which removes the directory. Calling `cleanup()` again does nothing.

**Raises:** `PermissionError`, which the script cannot catch, if `dir` is outside the allowed paths; `OSError` if the directory cannot be removed and `ignore_cleanup_errors` is `False`.

Removal never follows symbolic links: a link inside the directory is removed, never what it points to. Unlike Python, the directory is not removed when the object is garbage collected, so without `with`, call `cleanup()` yourself.

```python
import tempfile, os

with tempfile.TemporaryDirectory(prefix="build_") as tmp:
    os.write_file(os.path.join(tmp, "out.txt"), "hello")
    print(os.listdir(tmp))  # ["out.txt"]
# tmp and its contents are gone here

td = tempfile.TemporaryDirectory()
os.write_file(os.path.join(td.name, "data.txt"), "x")
td.cleanup()
```

### `gettempdir()`

Returns the system's default temporary directory. When `allowedPaths` restricts access and the system temp directory is outside the allowed set, the first allowed path is returned instead.

**Returns:** `str`: the temp directory path.

### `gettempprefix()`

Returns the default prefix used for temporary names.

**Returns:** `str`: `"tmp"`.

## Security Considerations

This is an extension library, requiring registration in Go, see [Library Registration](https://scriptling.dev/okf/scriptling-docs/go-integration/library-registration.md#extension-libraries).

Temporary files and directories are subject to the same `allowedPaths` restrictions as other filesystem libraries. When embedding in Go, access is restricted to the `allowedPaths` passed to `filesystem.RegisterTempfile(p, allowedPaths)`:

- If `dir` is specified and outside `allowedPaths`, the operation is denied.
- If `dir` is omitted and the system temp directory is outside `allowedPaths`, the library falls back to the first allowed path.
- The created path is verified against `allowedPaths` after creation; if it somehow resolves outside the allowed set, it is immediately removed and an error is raised.

See [Library Registration](https://scriptling.dev/okf/scriptling-docs/go-integration/library-registration.md#filesystem-libraries) and the [Security Guide](https://scriptling.dev/okf/scriptling-docs/security.md#file-system-security).

## See Also

- [shutil](https://scriptling.dev/okf/scriptling-libraries/filesystem/shutil.md): High-level file operations (including `rmtree` for cleanup)
- [os](https://scriptling.dev/okf/scriptling-libraries/filesystem/os.md): Operating system interfaces
- [pathlib](https://scriptling.dev/okf/scriptling-libraries/filesystem/pathlib.md): Object-oriented filesystem paths
