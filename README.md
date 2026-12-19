# Cadence

**Cadence is a proposed post-production suite.** Its first application would be a nonlinear video editor for picture, sound, color, visual effects and captions. The working names are **Cadence Cut** for the editor and **Cadence FX** for the standalone effects application. The [FX developer handoff](docs/vfx-port.md) starts with the enhanced EffectCraft fork and its existing editor connector.

Imagine cutting a scene while the sound editor mixes yesterday’s version. You shorten a shot by twelve frames. The mixer can see what changed, audition the new timing and keep working against the old cut until the new mix is ready. Yesterday’s approval still points to exactly what went to review. If an input goes missing, the project tells you which one.

That’s the problem Cadence starts with. How do we let people work independently and still know exactly which pieces belong together?

> **Planning and early development.** The [roadmap](ROADMAP.md) evolves as we test proposals and build the editor. See [AGENTS.md](AGENTS.md) for how to contribute. The file format remains a draft and there is no release schedule.

## One production, two ways to store it

| | Single file | Modular project |
| --- | --- | --- |
| Best fit | One editor, a portable handoff, an archive | A team sharing work across departments |
| What you manage | One project document | A project directory with independently saved parts |
| [Cadence Cut](docs/project-format.md#naming-and-opening-projects) | `Reel 03.cadcut` | `Reel 03_cadcut/` by default, or `Reel 03/` |
| [Cadence FX](docs/project-format.md#naming-and-opening-projects) | `Shot 042.cadfx` | `Shot 042_cadfx/` by default, or `Shot 042/` |
| Save behavior | Commit changed records together inside the document | Save independent revisions, coordinating changes that cross boundaries |
| Collaboration goal | One writer at a time | Five departments working simultaneously on the same timeline |

Both modes should offer the same bins, sequences, stable identities and recovery tools. Opening a bin is a way to browse. It should never reserve the bin for editing. A project can reference external footage in either mode.

On shared storage with verified coordination, a picture editor could trim a shot while a mixer rides dialogue levels, a colorist grades, a VFX artist replaces a reflection and a captioner revises a cue. [Mixing and audio editing](docs/project-format.md#audio-mixing-and-audio-editing) have separate histories so a level adjustment can proceed even when moving a linked clip requires coordination.

## Read the design

- **[Architecture review](docs/architecture-review.md)** — lessons from professional workflows and the assumptions most likely to break.
- **[Production exercises](docs/production-exercises.md)** — a documentary relink, a feature and trailer, a lost save confirmation, concurrent changes and an incomplete archive.
- **[Roadmap](ROADMAP.md)** — the smallest useful stages, what each would prove and where work can pause.
- **[Project format architecture](docs/project-format.md)** — what gets saved, who owns it, and how both storage modes preserve the same editorial decisions.
- **[A twelve-frame change](docs/twelve-frame-change.md)** — five people working on one timeline, from a picture change to a new review copy.

The ambition is a whole post-production workflow, from ingest and logging through finishing and archive. The first design task is much smaller. Can two people reconstruct the same cut from the same saved revisions, even if the production has moved on?

## Feedback

Open a design issue in this repository with a real editorial or post-production scenario. Tell us what each person was working on, what changed and what must survive a save, handoff or recovery. Please use fictional examples or material you have permission to share.

Work can proceed in small, independent steps. An item on the roadmap carries no delivery commitment.
