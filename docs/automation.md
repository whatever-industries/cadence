# Suite-wide automation

[Architecture](architecture-review.md#suite-wide-automation) · [MCP](mcp.md) · [Recipes](recipes.md) · [Roadmap](../ROADMAP.md#automation-and-recipes)

**Design proposal.** A picture editor should be able to make the same trim by dragging a clip, invoking a shortcut or running a recipe. A second operator should be able to tell which placement moved, which revision it started from and which sound records stayed put.

## One operation across clients

| Step | Responsibility |
| --- | --- |
| Identify | The domain library defines a stable operation name, typed inputs, units and result. A gesture, translated menu label or button key can change independently. |
| Discover | The host advertises the operations available for this application, session and user. Give the same reason for a disabled command in Rune and an unavailable command in automation. |
| Target | The editor resolves its selection once. External callers supply explicit project, sequence, placement and revision identities. A later focus change cannot redirect the request. |
| Preview | Report affected records, ranges, permissions, conflicts and proposed outputs without taking ownership, changing undo history or producing files. |
| Execute | The owning service checks the caller, current inputs and any required write claims. A refused edit reports the reason and leaves the cut intact. |
| Report | Return the affected identities, pending changes and warnings. Distinguish a working edit from a confirmed save. Long jobs report progress, cancellation and any outputs already produced. |

The proposed `cadence-automation` library exposes these operations to the CLI, MCP and recipes. Keep command meanings in their owning libraries. A headless caller must never have to focus a Rune window. Allow a live editor session to receive a request through its existing writer, or inspect a pinned snapshot independently. Never open a second writer behind the editor.

## Paper comparison

Start each trial from [Review A](twelve-frame-change.md#the-review-cut). Compare a menu, shortcut, drag and headless request to shorten A by twelve frames in picture only and close the gap. Each should propose the same placement and new range [0, 84). After an explicit save, an independent reader should find picture 21, audio edit 12 and mix 7. Review A still resolves to picture 20.

Repeat as a linked ripple while another operator holds the audio edit. Refuse both halves, preserve undo history and allow an independent mix save. Repeat with a [lost save confirmation](production-exercises.md#3-a-save-that-might-have-succeeded) before enabling automated retries.
