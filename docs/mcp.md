# Model Context Protocol in Cadence

[Shared commands](automation.md) · [Recipes](recipes.md) · [Workspace](architecture-review.md#repository-layout)

**Protocol reference · 18 December 2026.** The [MCP server documentation](https://modelcontextprotocol.io/docs/learn/server-concepts) describes resources for reading context, tools for calling operations and prompts for user-selected guidance. The following Cadence mappings are proposals.

| MCP feature | First example | Later possibilities |
| --- | --- | --- |
| Resources | The selected project’s bin membership and a pinned timeline summary | Review evidence, available media and recipe descriptions |
| Tools | Inspect a named sequence at a particular revision | Preview a trim, request a proxy or submit a permitted recipe |
| Prompts | Guide an operator through a comparison of two cuts | Help a reviewer prepare notes against the exact movie viewed |

## Server boundary

Start with one local server in `apps/mcp/`. It connects a client to an explicitly selected Cadence session or saved snapshot. The `cadence-mcp` adapter translates protocol requests into `cadence-automation` calls and returns structured results. Keep editing decisions and storage access in the owning services. Add tools by domain as project, bin, media, timeline, playback, audio, color, captions, review and delivery operations become available.

Start read-only. Limit discovery and results to authorized projects and records. Check access again on invocation. Allow inspection without a write claim. Treat notes, filenames and recipe text as data. Their contents cannot grant permissions or authorize another tool call.

For later writes, show the target, changes and side effects before confirmation. Bind confirmation to those inputs. Require a fresh preview if they change. An export grant cannot publish a cut or approve a review. Follow the [same transaction rules](project-format.md#automated-changes) as the editor.

**Open questions.** How should clients select among multiple live sessions? Which local transport and identity mechanism suit that handoff? Evaluate remote access separately before exposing a network listener.
