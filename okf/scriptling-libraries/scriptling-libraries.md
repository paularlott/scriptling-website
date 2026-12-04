---
description: Available libraries and APIs in Scriptling.
generated:
    by: scriptling-website/okf.py
resource: https://scriptling.dev/reference/libraries/
sources:
    - resource: https://scriptling.dev/reference/libraries/
status: stable
tags:
    - libraries
title: Libraries
type: API Reference
---
# Libraries

Scriptling provides 90+ libraries organized by capability. Availability depends on the binary, execution mode, and host registration; it is not safe to assume every library is present.

Know the import name? Jump to the [A–Z list of every library](#all-libraries-az).

## Python-Style Libraries

Modules that mirror Python's standard library, grouped by subject:

- [Data Formats](https://scriptling.dev/okf/scriptling-libraries/data-formats.md): json, yaml, toml, msgpack, bytes and bytearray, struct, ast
- [Text Processing](https://scriptling.dev/okf/scriptling-libraries/text-processing.md): re, string, html, html.parser, difflib, shlex, textwrap, pprint, io
- [Math & Numbers](https://scriptling.dev/okf/scriptling-libraries/math-numbers.md): math, random, statistics, decimal, base64, hashlib, hmac, uuid, secrets
- [Collections & Iteration](https://scriptling.dev/okf/scriptling-libraries/collections-iteration.md): collections, itertools, functools, contextlib
- [Time & System](https://scriptling.dev/okf/scriptling-libraries/time-system.md): time, datetime, zoneinfo, platform, sys, logging, traceback
- [File System](https://scriptling.dev/okf/scriptling-libraries/filesystem.md): os, os.path, pathlib, glob, fs, shutil, tempfile, tarfile, zipfile
- [HTTP & Process](https://scriptling.dev/okf/scriptling-libraries/http-process.md): requests, scriptling.oauth, urllib.parse, subprocess

Libraries come in two tiers. The *standard* libraries (json, re, time, datetime, math, random, statistics, base64, hashlib, hmac, secrets, uuid, string, html, html.parser, shlex, textwrap, pprint, traceback, difflib, io, urllib and urllib.parse, collections, itertools, functools, contextlib, operator, bisect, heapq, abc, decimal, copy, enum, dataclasses, typing, msgpack, ast, struct, zoneinfo, xml.etree.ElementTree, and csv and xml, also importable as scriptling.csv and scriptling.xml) have no access to the host and are registered together by `stdlib.RegisterAll`. Everything else, `platform` included because it reveals the host name, is an *extension* library: each lives in its own Go package and is registered one by one, because it reaches the file system, network, processes or host, or is heavy enough (`yaml`, `toml`, templates) to be opt-in. See [Availability](#availability).

## Scriptling Libraries

The `scriptling.*` libraries provide functionality beyond Python's standard library:

- [AI](https://scriptling.dev/okf/scriptling-libraries/ai.md): LLM clients, agents, memory, tool schemas
- [Databases](https://scriptling.dev/okf/scriptling-libraries/databases.md): SQLite (also through Python's `sqlite3` API), SQL, Valkey, BadgerDB, and the ORM
- [MCP](https://scriptling.dev/okf/scriptling-libraries/mcp.md): MCP clients and tool authoring
- [Messaging](https://scriptling.dev/okf/scriptling-libraries/messaging.md): Telegram, Discord, Slack, console
- [Networking](https://scriptling.dev/okf/scriptling-libraries/networking.md): Gossip, multicast, unicast, DNS, WebSocket, Mercure
- [Packages](https://scriptling.dev/okf/scriptling-libraries/package.md): Read files and metadata from loaded app/plugin bundles
- [Plugins](https://scriptling.dev/okf/scriptling-libraries/plugin.md): Control library for executable plugins
- [Provisioning](https://scriptling.dev/okf/scriptling-libraries/provisioning.md): Files, downloads, commands and packages, as the user or as root
- [Runtime](https://scriptling.dev/okf/scriptling-libraries/runtime.md): Background tasks, `concurrent.futures`, HTTP, JSON-RPC, MCP, KV, sync, sandbox
- [Templates](https://scriptling.dev/okf/scriptling-libraries/template.md): Go-powered HTML and text templates
- [Utilities](https://scriptling.dev/okf/scriptling-libraries/utilities.md): Console, containers, Nomad, grep, find, CSV, XML, secrets, and more

## All Libraries A–Z {#all-libraries-az}

Every library by the name you import it as. Use the [cheat sheet](https://scriptling.dev/okf/scriptling-libraries/cheat-sheet.md) for quick examples of the common ones.



## Availability

A bare `scriptling.New()` environment has no libraries; embedders register every capability they intend to expose. The default CLI setup composes a broader set, subject to execution mode and disable flags.

| Library group | Default CLI and server setup | Bare embedding |
|---------------|------------------------------|----------------|
| Standard libraries | Registered together | `stdlib.RegisterAll(p)` |
| Extension libraries, including `scriptling.*` | Registered unless disabled; the exact set varies by mode | Register each required library explicitly |
| `scriptling.ai.tools` | The standalone namespace is not registered by normal setup; use `scriptling.ai.ToolRegistry` when `scriptling.ai` is present | Register the standalone tools library explicitly if needed |
| `scriptling.ai.agent.interact` | Added on the ordinary non-server CLI execution path; evaluator factories and server modes omit it | Register it explicitly together with its console dependency |
| Database libraries | Compiled into the default `scriptling` build, matching custom build tags, or discovered external database plugins | Register compiled plugins or load external plugins; see [Database availability](https://scriptling.dev/okf/scriptling-libraries/databases.md#availability) |
| `scriptling.package` | Present only when a non-nil app/plugin bundle loader is available, including ordinary CLI or server execution | Register it with a non-nil package loader |
| `scriptling.runtime` and its sub-libraries | Registered in ordinary CLI and server modes; each sub-library can be disabled on its own (`--disable-lib scriptling.runtime.kv`), and disabling `scriptling.runtime` removes all of them except `scriptling.runtime.plugin` | One call per library: `runtime.Register(p)`, `runtime.RegisterMCP(p)`, `kv.Register(p, allowedPaths)`, `http.Register(p, allowedPaths)` and so on |

There is no `RegisterAll` across the extension libraries, by design: each one is a capability, and an application links only the extension packages it imports. `stdlib.RegisterAll` covers only the standard libraries (`filesystem.RegisterAll` covers the filesystem family; the runtime libraries have no such call and are registered one at a time); CLI composition and plugin discovery are separate from the embedding API. See [Library Registration](https://scriptling.dev/okf/scriptling-docs/go-integration/library-registration.md) for individual calls.

## Security and Capability Boundaries

Registration grants scripts the host process's authority for that surface. In particular:

- filesystem, subprocess, environment, secret, and provisioning libraries can read, write, execute, or disclose host data according to their configured restrictions;
- the outbound libraries (`requests`, `scriptling.oauth`, `scriptling.mercure`, `wait_for`, WebSocket, unicast, multicast, gossip, Nomad, AI, MCP, `provision.fetch`, the Slack, Discord and Telegram libraries, and container endpoints a script supplies) obey an embedding `netsecurity.Config` or the CLI network-policy file when one is passed at registration, but HTTP clients the embedding application builds itself and plugin processes are separate surfaces and do not inherit it;
- container and Nomad libraries can control available local runtimes or remote cluster workloads;
- runtime HTTP/JSON-RPC/MCP/plugin servers and messaging handlers create remotely reachable entry points; authentication and authorization remain the application's responsibility;
- plugin loading and package bundles add host-selected code and content, while provisioning can change files or fetch remote content.

Register only what a script needs, apply each library's own controls, and use OS/container egress and process isolation where a library has no matching in-process policy. See the [Security Guide](https://scriptling.dev/okf/scriptling-docs/security.md) and each library's security section for details.

## Getting Help

Use the `help()` function within scripts:

```python
import json
help(json)
```
