---
name: archform-diagrams
description: Draw, check and fix diagrams as code with the Archform MCP server. Use when the user asks for an architecture, C4, sequence, flow, ER, class, state, Gantt, dependency or BPMN diagram, or has Mermaid, PlantUML, Graphviz/DOT, D2, Structurizr or Excalidraw source that needs rendering or debugging.
license: MIT
---

# Archform diagrams

Archform renders and validates diagrams written as text. It has three tools: `list_formats`, `render_diagram` and `validate_diagram`.

## Setup

If those tools are not available, ask the user to add the server (Node.js 22 or later).

Claude Code:

```sh
claude mcp add archform -- npx -y @archform/mcp
```

Cursor and most other MCP clients:

```json
{ "mcpServers": { "archform": { "command": "npx", "args": ["-y", "@archform/mcp"] } } }
```

Other clients: https://github.com/himanshu-mamgain/archform/tree/main/packages/mcp#readme

## Before sending any source

Both `render_diagram` and `validate_diagram` send the diagram source to a Kroki server, by default the public https://kroki.io. The share link also contains the whole source, so anyone with the link can read it.

If the diagram would show private material (internal hostnames, customer data, unreleased designs, a private codebase) and you do not know that `KROKI_URL` points to a self-hosted Kroki, tell the user and get a yes before calling either tool. Never put secrets, tokens or credentials in a diagram.

## Pick a format

Use the format the user or the repository already uses. Otherwise:

| Need | `format` |
| --- | --- |
| Flowchart, sequence, ER, class, state, Gantt; anything going into Markdown | `mermaid` |
| C4 context, container or component | `c4plantuml` |
| C4 model with several views from one definition | `structurizr` |
| Detailed UML (component, deployment, activity) | `plantuml` |
| Large dependency graphs and networks | `graphviz` (or `dot`) |
| Presentable architecture diagram with automatic layout | `d2` |
| Business process in BPMN 2.0 | `bpmn` |
| Hand-drawn sketch from an Excalidraw scene | `excalidraw` |

## Workflow

1. When the diagram describes existing code or a schema, read those files first. Draw only what is there, and say what you assumed.
2. If you are unsure of a format's syntax, call `list_formats` for a minimal valid example and the docs link.
3. Write the source. Aim for one idea per diagram: past about 20 nodes, split it into an overview and details.
4. To show the diagram, call `render_diagram`. To hand over source only (a file or a Markdown block), call `validate_diagram`.
5. If the source is invalid, fix the reported line and retry. After three failed attempts, show the user the error instead of guessing further.
6. Reply with the share link and the source in a fenced code block, so the user can edit it. Do not assume the user can see the returned image.

## Output

- `output` defaults to `svg`. Ask for `png` only when the user needs a raster image.
- `d2`, `bpmn` and `excalidraw` support `svg` only.
- Source must be 100 KB or smaller.

## Errors that are not syntax errors

A timeout, an HTTP 5xx, "Could not reach Kroki" or "Rate limit reached" says nothing about the diagram. Do not rewrite the source. Wait as long as the message says, or retry once, then give the user the source and say it is unverified.

## Converting between formats

Archform has no conversion tool. To convert, rewrite the diagram in the target format yourself, run `validate_diagram` on the result, and name anything that did not carry over.
