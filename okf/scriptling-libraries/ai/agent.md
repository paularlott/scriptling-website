---
description: Agentic AI loop for building AI agents with automatic tool execution.
generated:
    by: scriptling-website/okf.py
resource: https://scriptling.dev/reference/libraries/ai/agent/
sources:
    - resource: https://scriptling.dev/reference/libraries/ai/agent/
status: stable
tags:
    - libraries
    - ai
    - agents
title: scriptling.ai.agent
type: API Reference
---
# scriptling.ai.agent

Agentic AI loop for building AI agents with automatic tool execution. The `Agent` class handles the complete agentic loop: calling the LLM, executing tool calls, feeding results back, and repeating until the model returns a final answer.

## Available Classes & Methods

| Class/Method | Description |
|--------------|-------------|
| `Agent(client, tools, system_prompt, model, memory, mcp_servers, max_tokens, compaction_threshold, request_timeout, extra_body)` | Create an AI agent |
| `agent.trigger(message, max_iterations)` | One-shot trigger with response |
| `agent.stop_reason` | Why the last `trigger()` stopped |
| `interact.Agent(...).interact(max_iterations)` | Start an interactive session (subclass provided by `scriptling.ai.agent.interact`) |
| `agent.get_messages()` | Get conversation history |
| `agent.set_messages(messages)` | Set conversation history |

For tool registry documentation, see [scriptling.ai](https://scriptling.dev/okf/scriptling-libraries/ai.md).

## Quick Start

```python
import scriptling.ai as ai
import scriptling.ai.agent as agent

# Create AI client
client = ai.Client("http://127.0.0.1:1234/v1")

# Create tool registry
tools = ai.ToolRegistry()
tools.add("calculate", "Calculate square root", {"number": "number"}, lambda args: str(args["number"] ** 0.5))

# Create agent
bot = agent.Agent(client, tools=tools, system_prompt="You are a helpful assistant", model="gpt-4")

# One-shot trigger
response = bot.trigger("What is the square root of 144?", max_iterations=10)
print(response.content)

```

For an interactive terminal session, create the agent from `scriptling.ai.agent.interact` instead (requires `scriptling.console`); see [scriptling.ai.agent.interact](https://scriptling.dev/okf/scriptling-libraries/ai/interact.md):

```python
import scriptling.ai.agent.interact as interact

bot = interact.Agent(client, tools=tools, system_prompt="You are a helpful assistant", model="gpt-4")
bot.interact()
```

## Functions

### `Agent(client, tools=None, system_prompt="", model="", memory=None, mcp_servers=None, max_tokens=32000, compaction_threshold=80, request_timeout=300, extra_body=None)`

Creates an AI agent with automatic tool execution.

**Parameters:**

- `client` (`AIClient`): AI client instance from `ai.Client()`.
- `tools` (`ToolRegistry`, optional): Tool registry with available tools. Default: `None`. Tools the script defines with `@mcp.tool` are added with [`add_mcp_tools()`](https://scriptling.dev/okf/scriptling-libraries/ai/tools.md#registryadd_mcp_tools).
- `system_prompt` (`str`, optional): System prompt for the agent. Default: `""`.
- `model` (`str`, optional): Model to use. Default: `""`.
- `memory` (memory object, optional): Memory store from `memory.new()`: see [Memory Integration](#memory-integration). Default: `None`.
- `mcp_servers` (`list`, optional): MCP clients from `mcp.Client()` whose tools and skills the agent can use: see [MCP Server Integration](#mcp-server-integration). Each must be created with a distinct namespace. Default: `None`.
- `max_tokens` (`int`, optional): Token budget for the conversation; set it to the model's context window. When estimated token usage reaches the compaction threshold, the older part of the conversation history is automatically compacted (summarized): see [Auto-Compaction](#auto-compaction). A single tool result is limited to a quarter of this budget. Default: `32000`.
- `compaction_threshold` (`int`, optional): Percentage of `max_tokens` at which auto-compaction triggers (`0`-`100`). For example, with `max_tokens=32000` and `compaction_threshold=80`, compaction triggers at ~25600 tokens. Default: `80`.
- `request_timeout` (`int` or `float`, optional): Timeout in seconds for each LLM completion request. LLM calls can be slow, especially with tool-calling loops or large contexts. Default: `300`.
- `extra_body` (`dict`, optional): Provider-specific fields to merge into every request body. Default: `None`.

**Returns:** `Agent`: an agent instance.

```python
import scriptling.ai as ai
import scriptling.ai.agent as agent

client = ai.Client("http://127.0.0.1:1234/v1")
tools = ai.ToolRegistry()
tools.add("reverse", "Reverse text", {"text": "string"}, lambda args: args["text"][::-1])

bot = agent.Agent(
    client,
    tools=tools,
    system_prompt="You are a coding assistant",
    model="gpt-4"
)

# With custom compaction settings (compact at 50% of 16k tokens)
bot = agent.Agent(
    client,
    tools=tools,
    max_tokens=16000,
    compaction_threshold=50
)

# With provider-specific request body fields
bot = agent.Agent(
    client,
    tools=tools,
    model="glm-4.7",
    extra_body={
        "thinking": {
            "type": "enabled",
            "clear_thinking": False
        }
    }
)
```

### `agent.trigger(message, max_iterations=25)`

Processes a message with the agent, executing tools as needed. Strips `<think>...</think>` blocks from responses, maintains conversation history, and stops once the model answers without calling a tool. Uses the agent's configured `request_timeout` for each LLM call.

If the model is still calling tools after `max_iterations` rounds, the agent makes one more request, without tools, asking it to answer from what it has found so far and to say what is unfinished. That request and its answer are added to the conversation history, and `agent.stop_reason` is `"max_iterations"`.

**Parameters:**

- `message` (`str` or `dict`): User message to process.
- `max_iterations` (`int`, optional): Maximum tool call rounds. Default: `25`.

**Returns:** `dict`: the agent's response message.

```python
response = bot.trigger("What is 2+2?")
print(response.content)

response = bot.trigger("Reverse the word 'hello'", max_iterations=10)
print(response.content)
```

### `agent.stop_reason`

Why the last `trigger()` stopped, as a `str`:

| Value | Meaning |
|-------|---------|
| `"done"` | The model answered without calling a tool. |
| `"max_iterations"` | The tool call limit was reached and the model was asked for a final answer. |
| `"no_response"` | The provider returned no choices. |

```python
response = bot.trigger("Audit every file in the project", max_iterations=10)
if bot.stop_reason == "max_iterations":
    print("Stopped early:", response.content)
```

### `agent.interact(max_iterations=25)`

Runs an interactive CLI session. This method exists only on the `Agent` subclass exported by `scriptling.ai.agent.interact` (`interact.Agent`); a plain `agent.Agent` has no `interact()`. See [scriptling.ai.agent.interact](https://scriptling.dev/okf/scriptling-libraries/ai/interact.md) for the full reference.

**Parameters:**

- `max_iterations` (`int`, optional): Maximum tool call rounds per message. Default: `25`.

**Returns:** `None`

```python
import scriptling.ai.agent.interact as interact

bot = interact.Agent(client, tools=tools, system_prompt="Coding assistant")
bot.interact()
```

### `agent.get_messages()`

Gets the current conversation history.

**Returns:** `list`: list of message dicts.

```python
messages = bot.get_messages()
```

### `agent.set_messages(messages)`

Replaces the conversation history.

**Parameters:**

- `messages` (`list`): List of message dicts with `role` and `content` keys.

**Returns:** `None`

```python
bot.set_messages([
    {"role": "system", "content": "You are helpful"},
    {"role": "user", "content": "Hello"},
])
```

## Memory Integration

Pass a memory store to `Agent` via the `memory=` kwarg. The agent automatically:

1. Registers `memory_remember`, `memory_recall`, and `memory_forget` as tools.
2. Appends memory usage instructions to the system prompt.
3. Pre-loads all stored `preference` memories into the system prompt so the LLM has immediate context on the first message without a tool call round-trip.

```python
import scriptling.ai as ai
import scriptling.ai.agent as agent
import scriptling.ai.agent.interact as interact
import scriptling.ai.memory as memory
import scriptling.runtime.kv as kv

client = ai.Client("http://127.0.0.1:1234/v1")
mem = memory.new(kv.open("./memory-db"))

bot = interact.Agent(
    client,
    model="gpt-4",
    system_prompt="You are a helpful assistant.",
    memory=mem
)

bot.interact()
```

You can combine `memory=` with your own tools: the memory tools are added to the existing registry:

```python
tools = ai.ToolRegistry()
tools.add("search", "Search the web", {"query": "string"}, search_handler)

bot = agent.Agent(client, tools=tools, memory=mem, model="gpt-4")
# bot.tool_schemas now contains: search, memory_remember, memory_recall, memory_forget
```

### Memory Tools

When `memory=` is provided, the following tools are registered automatically:

| Tool | Parameters | Description |
|------|-----------|--------------|
| `memory_remember` | `content`, `type?`, `importance?` | Store a fact, preference, event or note. |
| `memory_recall` | `query?`, `limit?`, `type?` | Search memories by keyword; omit query for recent context. |
| `memory_forget` | `id` | Remove a memory by ID. |

### System Prompt Augmentation

The agent appends a `## Memory` block to the system prompt explaining when and how to use the memory tools. It also injects a `## Remembered Preferences` block containing all stored `preference` memories, so the LLM has user preferences available immediately.

The original `system_prompt` you pass is always preserved: the memory content is appended after it.

See [scriptling.ai.memory](https://scriptling.dev/okf/scriptling-libraries/ai/memory.md) for full memory store documentation.

## MCP Server Integration

Pass one or more MCP clients to `Agent` via the `mcp_servers=` kwarg and the agent can use everything those servers expose: their tools directly, and their skills on demand. The agent automatically:

1. Registers every server tool under its namespaced name (a `search` tool on a client created with `namespace="shop"` becomes `shop__search`), keeping the server's own input schema verbatim.
2. Lists the servers' skills in the system prompt with namespace-qualified URIs, for example `- shop/product-copy: How to write product copy (skill://shop/product-copy/SKILL.md)`.
3. Adds a `get_skill` tool that fetches a skill's SKILL.md content on request: the model calls it with the URI from the listing, the agent routes it to the owning server by the URI's namespace. Supporting files of the same skill route the same way.

```python
import scriptling.ai as ai
import scriptling.ai.agent as agent
import scriptling.mcp as mcp

client = ai.Client("http://127.0.0.1:1234/v1")

# Every server needs its own namespace: it prefixes tool names and routes
# skill URIs back to the owning server.
shop = mcp.Client("https://shop.example.com/mcp", namespace="shop")
docs = mcp.Client("npx", args=["-y", "@example/docs-server"], namespace="docs")

tools = ai.ToolRegistry()
tools.add("lookup_order", "Look up one of our order IDs", {"order_id": "string"}, lookup)

bot = agent.Agent(
    client,
    tools=tools,
    mcp_servers=[shop, docs],
    system_prompt="You are a shop assistant.",
    model="gpt-4"
)

response = bot.trigger("Find a blue mug, then follow the shop's product-copy skill to describe it", max_iterations=10)
print(response.content)

# Close stdio clients yourself when done; the agent does not own them.
docs.close()
```

Local tools, remote tools and `get_skill` all live in the same registry, so `bot.tool_schemas` contains `lookup_order`, `shop__search`, `docs__fetch_page` and `get_skill` side by side.

**Rules and behaviour:**

- Every client in `mcp_servers` must be created with a distinct `namespace=`: `Agent()` raises a `ValueError` for a missing or duplicated namespace.
- A server without the Skills extension (or with none) simply contributes no skills; its tools still work and no skills section is added.
- If you registered your own `get_skill` tool, the agent keeps it and does not add its own.
- MCP Apps tools (tools linked to a `ui://` resource) come along as ordinary tools: an agent loop has no UI host, so their results are plain text.
- A remote tool that fails (an `isError` result, which `call_tool()` raises as `MCP tool error: …`) reaches the model as an `Error: …` tool result, like any raising handler; the loop continues and the model can retry or route around it.
- Creating the agent contacts every server once (`tools/list` plus `skills/list`); an unreachable server raises at `Agent()` construction rather than being silently skipped.
- The skills listing lives in the system message, so it survives auto-compaction.

A complete runnable example, including a scriptling MCP server with a tool and a skill, is in the scriptling repository at `examples/agent-mcp`.

## Auto-Compaction

The agent automatically compacts conversation history when it grows too large, preventing context window overflow and reducing API costs.

**How it works:**

1. Before each completion call, the agent estimates the token count of the current messages plus the tool schemas, which are sent with every request.
2. If the estimate reaches the compaction threshold (percentage of `max_tokens`), the conversation is compacted.
3. The most recent messages, up to half of the threshold, are kept exactly as they are: they are what the model is working from. A tool round is never split, so assistant tool calls stay paired with their tool results.
4. The AI is asked to summarize everything older: what was asked, what has been done, what was learned (with file paths, names and values) and what is left to do.
5. The history is rebuilt as: system prompt + summary + the kept recent messages. If the user's latest request was in the summarized part, it is repeated word for word after the summary.
6. The agent continues normally with the compacted history.

Set `max_tokens` to the context window of the model you are using. The default suits a 32k model; with a larger model a low value compacts sooner than needed and loses detail, and with a smaller one a high value lets the provider drop the start of the conversation.

**Parameters:**

- `max_tokens` (`int`): Token budget, normally the model's context window. Default: `32000`.
- `compaction_threshold` (`int`): Percentage of `max_tokens` at which compaction triggers. Default: `80`.

```python
import scriptling.ai as ai
import scriptling.ai.agent as agent

client = ai.Client("http://127.0.0.1:1234/v1")

# Default: compact at 80% of 32000 tokens (25600 tokens)
bot = agent.Agent(client, model="gpt-4")

# Custom: compact at 50% of 16000 tokens (8000 tokens)
bot = agent.Agent(client, model="gpt-4", max_tokens=16000, compaction_threshold=50)
```

Set `max_tokens=0` or `compaction_threshold=0` to disable auto-compaction entirely.

### With LLM-based Deduplication

Pass an AI client to `memory.new()` to enable intelligent deduplication. When similar memories are found during `remember()` or `compact()`, the LLM decides whether to merge them or keep them separate:

```python
client = ai.Client("http://127.0.0.1:1234/v1")
mem = memory.new(kv.open("./memory-db"), ai_client=client, model="qwen3-8b")

bot = agent.Agent(client, model="qwen3-8b", memory=mem)
```

Without an AI client, deduplication is rule-based only (MinHash similarity ≥ 85% auto-merges, otherwise keeps separate).

## Tool Handler Interface

Tool handlers receive a dict of arguments and can return any value: complex types are automatically JSON-encoded for the LLM.

The agent looks after the model's mistakes so handlers do not have to:

- **Missing parameters:** a call that leaves out a required parameter does not reach the handler. The model gets an `Error: …` result naming what is missing, any parameter names it sent that the tool does not have, and the parameters the tool accepts, so it can correct the call. Parameters are required unless marked optional with `?` (or left out of `required` in an `add_schema()` schema).
- **Failing handlers:** an exception raised by a handler, or a call to a tool that does not exist, also reaches the model as an `Error: …` result and the loop continues.
- **Oversized results:** a result longer than a quarter of `max_tokens` is shortened to its start and end, with a note saying how much was left out.
- **Repeated calls:** when the same call returns the same result three times in one request, a note is added to the result telling the model that repeating it will not help.

Models often send the conventional name for a parameter whatever the schema says (`command` for a shell tool, `path` for a file), so prefer those names.

```python
def get_time(args):
    import datetime
    return str(datetime.datetime.now())

def calculate_safe(args):
    try:
        import math
        return str(math.sqrt(args["number"]))
    except ValueError as e:
        return f"Error: {e}"
```

## Thinking Blocks

The agent automatically handles `<think>...</think>` blocks:

- In `trigger()`: strips thinking blocks from responses.
- In `interact()`: displays thinking in purple, then strips from final output.

```python
import scriptling.ai as ai

result = ai.extract_thinking(response_text)
thinking_blocks = result["thinking"]
clean_content = result["content"]
```

## Complete Example

```python
#!/usr/bin/env scriptling
import scriptling.ai as ai
import scriptling.ai.agent as agent
import scriptling.ai.agent.interact as interact
import scriptling.ai.memory as memory
import scriptling.runtime.kv as kv
import os

client = ai.Client("http://127.0.0.1:1234/v1", api_key=os.getenv("OPENAI_API_KEY", ""))

# Tools
tools = ai.ToolRegistry()
tools.add("sqrt", "Calculate square root", {"number": "number"}, lambda args: str(args["number"] ** 0.5))
tools.add("reverse", "Reverse a text string", {"text": "string"}, lambda args: args["text"][::-1])

# Memory
mem = memory.new(kv.open("./memory-db"))

# Agent with tools and memory
bot = interact.Agent(
    client,
    tools=tools,
    memory=mem,
    system_prompt="You are a helpful math and text assistant.",
    model="gpt-4"
)

bot.interact()
```

## Security Considerations

This is an extension library, requiring registration in Go, see [Library Registration](https://scriptling.dev/okf/scriptling-docs/go-integration/library-registration.md#extension-libraries).

`scriptling.ai.agent` makes outbound HTTP requests to the configured AI provider, and: when tools are registered: lets the model execute multi-step agentic loops by calling those tools automatically. Never register `scriptling.ai.agent` for untrusted code: a malicious script can supply a tool registry whose handlers do anything the host process allows. Passing `mcp_servers` extends that reach to the connected MCP servers: the model can call their tools and read their skills for the duration of the loop. For a full risk breakdown, see the [Security Guide](https://scriptling.dev/okf/scriptling-docs/security.md#library-security) and [Library Registration](https://scriptling.dev/okf/scriptling-docs/go-integration/library-registration.md#ai--agent).

## See Also

- [scriptling.ai](https://scriptling.dev/okf/scriptling-libraries/ai.md): AI client and completion functions
- [scriptling.ai.agent.interact](https://scriptling.dev/okf/scriptling-libraries/ai/interact.md): Interactive terminal session
- [scriptling.ai.memory](https://scriptling.dev/okf/scriptling-libraries/ai/memory.md): Long-term memory store
- [scriptling.mcp](https://scriptling.dev/okf/scriptling-libraries/mcp.md): MCP client library
