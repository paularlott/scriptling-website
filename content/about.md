---
title: About Scriptling
linkTitle: About
description: Why Scriptling exists, who builds it and where it is used. Scriptling is a sandboxed, Python-like scripting language for Go, created by Paul Arlott.
schemaType: ProfilePage
---

Scriptling is a Python-like scripting language for Go. I built it because I wanted a sandbox where a script can do nothing at all until the program running it says otherwise. It is open source under the MIT licence and is developed on [GitHub](https://github.com/paularlott/scriptling).

## Who builds it

I'm Paul Arlott, and I created and maintain Scriptling. I started out as an apprentice at British Aerospace, building virtual prototypes of systems in C/C++ and OpenGL. I then ran my own web development and hosting business, where I wrote a PHP framework, a content management system (clearFusionCMS) and a CSS framework (fusionCSS) so that client projects could share well-tested code. These days I mostly write Go, including [Knot](https://getknot.dev/), a cloud development environment.

More about me: [GitHub](https://github.com/paularlott), [LinkedIn](https://www.linkedin.com/in/paularlott/), and my writing on [Substack](https://paularlott.substack.com/) and [Medium](https://medium.com/@paul.arlott).

## Why Scriptling exists

I needed a scripting language for Knot, my other projects and experimenting with AI, and the most important thing I needed from it was a sandbox: **no access to files, the network or other programs unless I explicitly enabled it.**

Embedding real Python would have meant finding and switching off every way it can reach files, the network and other programs. Miss just one, and scripts have access they shouldn't. Scriptling works the other way round. A script can only use the libraries the Go program registers, so the safe default is nothing, and every capability is something the host chose to allow. See [Security](/docs/security/) for how that works in practice.

I made it Python-like because Python is the language people, and large language models, already know. A model can read and write Scriptling without being taught a new syntax, and the [differences from Python](/reference/python-differences/) are documented.

## Where it is used

- **Knot.** [Knot](https://getknot.dev/) gives its AI assistant a `run_script` tool and the Scriptling documentation. The assistant writes scripts against libraries for spaces, pools and templates. Scripts that only read run straight away; scripts that make changes need the user's approval first.
- **A CRM vendor's AI tools.** A CRM vendor uses Scriptling to drive its MCP tools. When a question needs totals, comparisons or joins across data that no tool returns directly, the model writes a short read-only script and runs it in the sandbox, as the user and with their permissions. I wrote about this in [I Stopped Building Tools for My AI](https://paularlott.substack.com/p/i-stopped-building-tools-for-my-ai).
- **[FrankenScriptling](/docs/frankenscriptling/).** FrankenScriptling adds Scriptling to FrankenPHP so PHP code can run scripts, including ones a model wrote, in Scriptling's sandbox.
- **The [Scriptling CLI](/docs/cli/).** It runs scripts on their own and can serve them as an HTTP API or an [MCP server](/docs/cli/mcp-server/) for AI assistants.

## Project status

Scriptling is maintained by me, with contributions from others on GitHub. Releases are frequent and every change that affects users is listed in the [changelog](/docs/changelog/). It is not yet at version 1.0, so check the changelog before upgrading.

## Get in touch

Use the [contact form](https://docs.google.com/forms/d/e/1FAIpQLSeouRwxxIO7jlKgnD-S8jJ0k7lNGkPB6FhUGHSIEvqsuhD1gw/viewform?usp=dialog) for questions, or open an issue on [GitHub](https://github.com/paularlott/scriptling/issues) for bugs and feature requests.
