---
description: Find and call the tools a script defines with @mcp.tool, in an interpreter your host sets up.
generated:
    by: scriptling-website/okf.py
resource: https://scriptling.dev/docs/go-integration/decorated-tools/
sources:
    - resource: https://scriptling.dev/docs/go-integration/decorated-tools/
status: stable
tags:
    - go-integration
    - embedding
    - go
    - mcp
title: Decorated Tools in Your Own Host
type: Guide
---
# Decorated Tools in Your Own Host

A script can define tools with the [`@mcp.tool`](https://scriptling.dev/okf/scriptling-libraries/runtime/mcp.md) decorator. The `scriptling --mcp-tools` server builds a fresh interpreter for each tool call. A Go host that runs tools in its own interpreter, with its own libraries, limits and policies, uses the `extlibs/mcp/decorated` package instead: you evaluate the script, then read its tools and call them.

```go
import (
    "github.com/paularlott/mcp/toolmetadata"
    "github.com/paularlott/scriptling"
    scriptlingmcp "github.com/paularlott/scriptling/extlibs/mcp"
    "github.com/paularlott/scriptling/extlibs/mcp/decorated"
    "github.com/paularlott/scriptling/extlibs/runtime"
)

p := scriptling.New()
runtime.RegisterMCP(p)                // scriptling.runtime.mcp: the @mcp.tool decorator
scriptlingmcp.RegisterToolHelpers(p)  // scriptling.mcp.tool: return_string, return_error, ...
// ... register your own libraries and limits here ...

if _, err := p.EvalWithContext(ctx, src); err != nil {
    return err
}

tools, err := decorated.ToolsFromInterpreter(p)
if err != nil {
    return err
}
for _, t := range tools {
    builder, err := toolmetadata.BuildMCPTool(t.Name, t.Meta)
    if err != nil {
        return err
    }
    offer(builder.ToMCPTool()) // to a model or an MCP client
}

// Later, when a tool is called with its JSON arguments:
resp, err := decorated.CallTool(ctx, p, tools[0].FuncName, args, tools[0].Meta.Parameters)
```

Given this script:

```python
import scriptling.runtime.mcp as mcp

@mcp.tool("Add tags to a work request", params={
    "request": {"type": "int", "description": "Work request number"},
    "tags": {"type": "array:string", "description": "Tag names"},
})
def add_tags(request, tags):
    return {"request": request, "tags": tags}

def helper():
    """Not decorated, so not a tool."""
```

`ToolsFromInterpreter` returns one tool, `add_tags`, with two required parameters. Plain functions in the same script are helpers that the tools can call.

## Reading Tools

`ToolsFromInterpreter(p)` reads the tools registered by the source `p` has evaluated. Each `Tool` has its `Name`, the `FuncName` to call and its `Meta` (`toolmetadata.ToolMetadata`):

- Parameters come from the function's signature. A parameter is required when it has no default.
- The decorator's `params` gives descriptions and types. A literal default such as `10` or `False` sets the type when none is given. A `params` key that is not a parameter of the function is an error. A plain string value in `params` is the parameter's description; give a type as `{"type": "int", "description": "..."}`.
- `title` and the hints `read_only`, `destructive`, `idempotent` and `open_world` are set as given, or left unset.

Resources, prompts and skills registered in the same source are left out. A source with no decorators gives no tools and no error. `DecodeTool(entry, p)` decodes a single registry entry, for a host that walks `__mcp_registry` itself.

## Calling a Tool

`CallTool(ctx, p, funcName, args, declared)` calls the function with the tool call's JSON arguments as keyword arguments. Each argument is converted to its declared type: JSON numbers arrive as integers for `int` parameters, floats for `float` parameters, and whole numbers as integers elsewhere, as Python's `json` module gives them. `toolspec.TypedToolArgs` and `toolspec.ParamTypes` (package `extlibs/mcp/toolspec`) do this conversion on their own, and `toolspec.Decode` decodes a registry entry without an interpreter.

The response is what the function returns: a string, number or bool as text, a dict or list as JSON text, and `None` as empty text. The function can also answer with `tool.return_string`, `return_object`, `return_structured` or `return_error`. An exception raised by the function becomes an error response (`IsError`), not a Go error. The error return is only for a response that could not be built.

One interpreter can serve many calls. Each call starts with no response set by an earlier one, but the script's globals persist between calls, as they would for any function you call repeatedly.

## Agents Inside the Script

To hand the same tools to scriptling's own agent loop instead, the script calls [`ai.ToolRegistry().add_mcp_tools()`](https://scriptling.dev/okf/scriptling-libraries/ai/tools.md#registryadd_mcp_tools) and passes the registry to `Agent`. No Go code is needed.

## Limits and Policies

`CallTool` runs the function in your interpreter, so the libraries you registered, your [resource limits](https://scriptling.dev/okf/scriptling-docs/go-integration/basics.md) and your [network and filesystem policies](https://scriptling.dev/okf/scriptling-docs/go-integration/library-registration.md#network-policy) apply. Evaluating the source runs its top-level code too, so set them up before you call `EvalWithContext`.
