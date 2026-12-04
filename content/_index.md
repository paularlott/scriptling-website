---
title: Scriptling
layout: index
description: Python-like embedded scripting for Go and AI agents, with host-controlled capabilities for filesystem, network, processes, libraries, and application APIs.
tags: [home]
# Rendered by the faq shortcode and published as FAQPage structured data (layouts/partials/seo.html).
faq:
  - q: What is Scriptling?
    a: >-
      Scriptling is a sandboxed, Python-like scripting language written in Go. You can embed its
      interpreter in a Go application, run scripts with the `scriptling` command-line tool, or serve
      scripts to AI assistants as an MCP server. It is open source under the MIT License and free to use.
  - q: Is Scriptling the same as Python?
    a: >-
      No. Scriptling uses Python 3 syntax and many of Python's built-ins and standard library modules,
      but it is its own interpreter, not CPython. It has no `eval()`, `exec()` or `open()`, no
      `async`/`await`, no multiple inheritance or metaclasses, and it can't load C extensions or `pip`
      packages. See [Differences from Python](/reference/python-differences/) for the full list and the
      alternatives.
  - q: How is Scriptling sandboxed?
    a: >-
      When you embed Scriptling, a new interpreter starts with no libraries at all: your Go code
      registers only the ones its scripts may use, so a script can't reach files, the network or other
      programs unless you allow it. The `scriptling` command-line tool is more permissive by default and
      includes file, network and subprocess access; restrict it with `--allowed-paths`,
      `--network-policy` and `--no-subprocess`. See the [Security Guide](/docs/security/).
  - q: How do I embed Scriptling in a Go application?
    a: >-
      Add it with `go get github.com/paularlott/scriptling`, create an interpreter with
      `scriptling.New()`, register the libraries you want (for example `stdlib.RegisterAll(p)`) and run
      code with `p.Eval(...)`. You can also expose your own Go functions and libraries to scripts. See
      [Getting started with embedding](/docs/quick-start/embedding/).
  - q: Can AI assistants run Scriptling code?
    a: >-
      Yes. In [MCP server mode](/docs/cli/mcp-server/) the `scriptling` command exposes your scripts as
      tools with `--mcp-tools`, and `--mcp-exec-script` lets an assistant run Scriptling code directly.
      Scripts can also call OpenAI-compatible models and other MCP servers through the `scriptling.ai`
      and `scriptling.mcp` libraries.
  - q: How do I install Scriptling?
    a: >-
      On macOS or Linux, run `brew install paularlott/tap/scriptling`. Binaries for Linux, macOS and
      Windows are on [GitHub Releases](https://github.com/paularlott/scriptling/releases). See
      [Getting started with the CLI](/docs/quick-start/cli/).
---

{{< big-title
  title="Python-Inspired Scripting for Go"
>}}

{{< hero
  title="Sandboxed. Embeddable. Powerful."
  subtitle="Scriptling is a secure scripting language designed for embedding in Go applications. From automation and developer tooling to AI-powered workflows and MCP integration, it provides a flexible way to extend applications while keeping the host environment firmly under your control."
  btn1="Get Started with CLI"
  btn1Link="docs/quick-start/cli/"
  btn2="Get Started with Embedding"
  btn2Link="docs/quick-start/embedding/"
  img="/images/mascot.png"
  alt="Scriptling Mascot"
>}}

{{< feature-grid >}}

  {{< feature-row
    reverse=true
    img="/images/icon-code.svg"
    alt="Python-like Syntax"
    is4=true
  >}}
  ## Python-Inspired Syntax
  Write code that feels familiar with indentation-based blocks, classes with single inheritance, functions, lambda, list comprehensions, and comprehensive error handling.
  {{< /feature-row >}}

  {{< feature-row
    reverse=true
    img="/images/icon-shield.svg"
    alt="Sandboxed Execution"
    is4=true
  >}}
  ## Secure & Sandboxed
  When embedded, scripts can use only the libraries your Go code registers, so they can't reach files, the network or other programs unless you allow it, and you set their time limits. The CLI turns file, network and subprocess access on by default; restrict it with allowed paths, a network policy and `--no-subprocess`.
  {{< /feature-row >}}
{{< /feature-grid >}}

{{< feature-grid >}}
  {{< feature-row
    reverse=false
    img="/images/icon-go.svg"
    alt="Go Integration"
    is4=true
  >}}
  ## Seamless Go Integration
  Register Go functions, exchange variables, and create custom libraries. Direct type mapping between Go and Scriptling makes embedding effortless.
  {{< /feature-row >}}

  {{< feature-row
    reverse=false
    img="/images/icon-ai.svg"
    alt="AI & LLM Ready"
    is4=true
  >}}
  ## Built for AI & LLMs
  Native OpenAI-compatible API support, MCP (Model Context Protocol) server and client, and automatic tool execution for agentic workflows.
  {{< /feature-row >}}
{{< /feature-grid >}}

{{< feature-grid >}}
  {{< feature-row
    reverse=true
    img="/images/icon-database.svg"
    alt="Database Support"
    is4=true
  >}}
  ## Built-in Database Support
  SQLite, MySQL/MariaDB, PostgreSQL, Valkey/Redis and BadgerDB plugins with a shared API and a script-side ORM: query builders, criteria and model gateways that run unchanged on every backend.
  {{< /feature-row >}}

  {{< feature-row
    reverse=true
    img="/images/icon-plugin.svg"
    alt="Plugin System"
    is4=true
  >}}
  ## Plugin Extensibility
  Extend with Go, C, PHP or any language speaking JSON-RPC: libraries, remote objects and whole file sources (knot:// style) served from disk or http(s), with the host security policy delivered to every plugin.
  {{< /feature-row >}}
{{< /feature-grid >}}

{{< feature-grid >}}
  {{< feature-row
    reverse=true
    img="/images/icon-library.svg"
    alt="Rich Library Ecosystem"
    is4=true
  >}}
  ## Rich Library Ecosystem
  70+ built-in libraries including JSON, regex, math, HTTP requests, subprocess, YAML, and specialized libraries for AI, MCP, and concurrent execution.
  {{< /feature-row >}}

  {{< feature-row
    reverse=true
    img="/images/icon-server.svg"
    alt="MCP & HTTP Server"
    is4=true
  >}}
  ## MCP & HTTP Server
  Run scripts directly, use interactive mode, or start an HTTP server with MCP support. Cross-platform binaries for Linux, macOS, and Windows.
  {{< /feature-row >}}
{{< /feature-grid >}}

---

## Why Choose Scriptling?

Scriptling is an open-source (MIT License) scripting language that bridges the gap between Go applications and Python-like scripting. Whether you're building AI agents, automation tools, or need embedded scripting in your Go application, Scriptling provides a secure, fast, and familiar solution.

**Key Use Cases:**
- **AI & LLM Integration** - Let AI agents execute code safely with built-in guardrails
- **Go Embedding** - Add scripting capabilities to your Go applications
- **REST API Automation** - Built-in HTTP client with JSON handling
- **Database Access** - SQL, NoSQL and embedded stores through one plugin API with an ORM
- **Sandboxed Execution** - Run untrusted code with configurable security
- **MCP Servers** - Build Model Context Protocol servers for LLM tools
- **Developer Tooling** - [VSCode extension](https://marketplace.visualstudio.com/items?itemName=PaulArlott.scriptling) with syntax highlighting and language support

---

## Frequently Asked Questions

{{< faq >}}
