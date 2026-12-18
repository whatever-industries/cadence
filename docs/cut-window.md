# The Cadence Cut window

The first real app window. The maintainer approved building it on 18 December 2026, with the details left to the work. How it looks is in [Interface style](interface-style.md).

## What the first version is

The panels from the earlier trial, in an app of their own: both monitors, the tools, the timeline, the bins, the inspector, the mixer and the meter. It opens a made-up sample cut called Harbor and says so, because nothing can read or save a project yet.

- **One command list.** The menu bar, the keys and the command search run the same commands, and all follow the same rule for when a command can be used. A command that can't be used says why.
- **Settings.** Cadence › Settings has the accent color, where panels have their tabs and the look of lists. It only offers what works.
- **It remembers.** Settings, the panel layout and the place of each window come back the next time.

## What it leaves out

| Left out | What has to come first |
| --- | --- |
| New, open and save | The [project format](../ROADMAP.md#cadence-project-format) work, which tries the single file and the project folder together |
| Importing media and real playback | The media work in the [roadmap](../ROADMAP.md#media-and-playback) |
| Changing the keys | A settings page for them, with a check for conflicts |
| Adding tracks, copying, deleting and renaming clips | The editing commands behind them |
| Moving a panel to a chosen edge by menu | A way to name the edges |
| A menu bar inside the window, for Linux and browsers | Nothing. The command search covers it for now. |
| Other languages | The [language trial](architecture-review.md#suite-wide-localization) |

## Where the code goes

| Place | What it does |
| --- | --- |
| `apps/desktop/` | Starts the app and says where settings are kept. The program is `cadence-cut`. |
| `apps/web/` | Shows the same editor in a browser. It keeps nothing between visits. |
| `apps/gallery/` | Keeps the separate controls and dialogs. It works without the editor. |
| `crates/ui/editor/` | The window, its panels, commands and settings. |
| `crates/ui/workspace/` | Where panels are, and now how to save and restore that. |
| `crates/core/settings/` | Reads and writes a person's settings files safely. |

## How settings are kept

- They belong to the person, not to a project, so changing them never touches a cut.
- The suite's look is in one file and Cadence Cut's window layout in another. Cadence FX can share the first and have its own second one.
- A file that can't be read is set aside under another name, never deleted. Cadence starts with its usual settings and says what happened. The other file isn't affected.
- A new file is written beside the old one and then takes its place, so a crash can't leave half a file.

## What was checked

On 18 December 2026, on one Mac. Tests that need no screen cover each of these:

1. The menu, the keys and the search share one list of commands. A command that can't be used says why and changes nothing.
2. Typing in a field never runs a command.
3. Settings, the layout and a panel in its own window come back after closing.
4. A damaged file is set aside and the other one still loads.
5. The panels, the settings and the search pass the accessibility check, also at the smallest window size and in another accent.
6. The gallery works without the editor.

In a real window, the menu bar showed the right items, with the unavailable ones dimmed. Quitting and closing with the red button both kept the layout, and every window came back in the same place. This turned up one fault, now fixed: a panel's own window moved up by the height of its title bar each time.

**Not checked.** Windows and Linux, a display that was unplugged since the last time, and VoiceOver by ear. The browser build compiles, but nobody has opened it since the editor replaced the gallery there.

## Still open

- Whether a layout can be named and kept, as editors call workspaces.
