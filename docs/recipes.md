# Cadence recipes

[Shared commands](automation.md) · [MCP](mcp.md) · [Workspace](architecture-review.md#repository-layout)

**Design proposal.** A recipe describes a repeatable workflow. Keep bundled definitions in the repository’s `recipes/` directory, validation and execution in `crates/automation/recipes/`, and fictional test cases in `fixtures/recipes/`. Keep user-installed recipes in a separate user library. Opening a project must never install or run one.

## Two kinds of recipe

| Example folder | How it works |
| --- | --- |
| `recipes/media/find-offline-media/` | A deterministic workflow inspects a selected snapshot and lists unresolved sources and ambiguous matches. Run it from the command palette, CLI or MCP without an AI model. It makes no relinks. |
| `recipes/review/prepare-client-review/` | An AI-assisted workflow can offer an MCP prompt to summarize changes and propose review notes. The reviewer checks the exact snapshot and proposed notes. Publishing, sending and approving each require a separate decision. |

Give each recipe a stable identity, version, description, input types, required capabilities, intended outputs and declared side effects. Show missing capabilities before execution. Let the operator preview the resolved steps, especially the target revisions and destination of any exports. A recipe receives only the permissions granted to its caller.

## When a run stops

Record the recipe version, actor, resolved inputs, operation identities and outcome of each step. A deterministic recipe can run headlessly. An assisted run should retain the actual decisions and outputs so reconstruction does not depend on repeating a model response.

Keep a linked edit in one transaction. For a longer workflow, cancellation stops new steps and reports completed changes and files. If a save is uncertain, [resolve that operation](project-format.md#automated-changes) before retrying. Resuming a workflow must never silently repeat an export, publication or approval.

**Open questions.** Choose the definition format after exercising both examples on paper. Decide how to distribute trusted recipes, retain run history and handle incompatible command versions before allowing user-installed workflows.
