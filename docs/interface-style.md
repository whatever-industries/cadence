# Interface style

Read this before drawing any part of Cadence's interface. It holds what the maintainer has chosen. Areas not listed are still open: show versions and let the maintainer pick.

Exact colors and sizes live in `crates/ui/design/`. The [Cadence Cut window](editor-window.md) shows them together, and the gallery shows single controls and dialogs.

## Everywhere

- The manner follows Premiere, with some details from Resolve. The layout follows FilmCraft.
- There is one size. No compact or comfortable setting.
- Draw our own icons. Don't copy artwork from other editors.

## Panels and windows

**Chosen by the maintainer**

- Panels fit together like puzzle pieces and fill the window, as in Premiere and Avid. Staying docked is the normal state.
- Any panel can be pulled out into a window of its own.
- The place to grab is the tab bar. Dragging anywhere else in a panel never moves it.
- A section can become a tab, and a tab can become a section of its own.
- The drop zone is outlined while a panel is over it, before it is dropped.
- The timeline and the audio meter are two sections by default.
- While a panel is dragged, a see-through ghost of all of it follows the pointer, not just its name.
- Tabs can run down the left side of a section instead of along the top, as in Avid. This is a setting and is off by default. The tabs keep Cadence's own look: plain names, and a thin line in the accent on the active one.
- The tools are a panel of their own, apart from the timeline.
- Bars are thin. Tabs down the side are as narrow as Avid's. Tabs along the top are nearly as low, with a little room above the names.

**Example.** Drag the audio meter by its tab bar to the timeline's tab bar. The tab bar is outlined. Drop it, and the audio meter becomes a tab beside the timeline. Drag that tab to the timeline's right edge, and it is its own section again.

**Proposed, not decided**

- Dragging a tab moves that panel. Dragging the empty part of a tab bar moves every panel in it.
- Dragging a tab sideways only reorders it. It takes a firm pull away from the bar to lift a panel out, so a careless drag changes nothing.
- A tab bar and the middle of a section both add the panel as a tab. An edge of a section makes a new section there. The outline shows the exact shape the panel will take.
- Let go over no drop zone and the panel becomes a window.
- Over a tab bar, a line shows where among the tabs it will go.
- A section with only one panel still shows its tab bar, so there is always a place to grab.
- The panels left behind grow to fill the gap. There are never holes or overlaps.
- Dragging a window's tab bar back over the main window docks it again. Closing the window also puts the panel back where it was.
- Escape during a drag cancels it.
- Every move also has a menu command, for people who don't drag.
- A browser can't open such windows, so there a pulled-out panel floats inside the page.

**As built**

First built 18 December 2026 as a trial, to judge the proposal by hand. The maintainer tried it the same day and said it feels good. The details in the list above haven't been decided one by one.

- Tabs, sections, outlines, edges and windows work as proposed. Tests cover each kind of move.
- Inside Cadence's windows the ghost is as large as the section was, with the tab still under the pointer. The outline shows through it. Dragging the empty part of a tab bar shows a ghost with every tab.
- Outside the main window, the panel's own window takes the ghost's place and follows the pointer until it is let go. Over a drop zone it hides, and the ghost and outline come back.
- Tabs on the side read from the bottom up, with the first one at the top. Their line is on the side of the panel. Names that don't fit are cut short. The setting is in Settings › Appearance and changes every section at once.
- Tab bars are 20 points tall along the top, 2 of them above the names, and 18 points wide down the side. Both were 24. Avid's side bars come to about 19 points, estimated from one picture of its window. Tabs this thin are under the usual smallest target of 24, so the Window menu and the command search also show every panel.
- The tools are a strip 26 points wide, starting at the left of the timeline. It stays that wide in any window. In place of a name it has a small grip at the end, which moves it and opens the same menu as a tab.
- The strip stands beside a panel and lies flat above or below one. It can also be a window or a tab. Nothing can be dropped on the strip itself, because it has no room.
- The tool icons are solid shapes that fill their 16-point square, so they are clear at real size: an arrow, an edge with an arrow on each side, a notched razor blade and a magnifier. They are Cadence's own drawings. The maintainer picked them over an outlined set and a mixed one on 18 December 2026.
- Picking a tool leaves the panel you were working in active.
- A click on a tool, a tab or a switch doesn't take the keyboard, so Space still plays. Tab still reaches them all.
- A layout saved before a panel existed puts the new one in its usual place.
- Pulled-out windows have the system's title bar, with the tab bar below it. The title bar moves the window. The tab bar docks it.
- A tab's menu can move it to its own window, put a window back, and reset the layout. Moving a panel to a chosen edge or tab bar by menu is still to come.
- A tab lifts as soon as it leaves its bar.
- The audio meter has a stand-in level and look. It hasn't been compared with other editors.
- The layout and the place of every window come back the next time Cadence opens, and so does a panel in its own window. In a browser, panels dock but can't be pulled out yet, and nothing is kept.
- On Linux under Wayland, a window can't follow the pointer. It is expected to open when the panel is let go. This hasn't been tried.

## Timeline

Chosen 18 December 2026 from three versions, then approved as drawn.

**Chosen by the maintainer**

- Premiere's look.
- M and S are small rounded buttons, as in Resolve. M turns solid red when the track is muted.
- The eye is in the same kind of button.
- Track heads show the short name only, such as V1 or A1. No "Video 1" or "Audio 1".
- People set each track's height. Keyframe controls (previous, add and next) show only on a track tall enough for them.

**Came with the chosen version**

- Clips are deep colors with light names. Picture clips have a name strip with a picture at the head.
- Sound clips show a level line and a light waveform rising from the bottom. They have no name.
- The track an edit goes to has a solid blue block as tall as its head.
- The playhead is blue. A selected clip has a white outline.
- The empty timeline is the same gray as the panel. A thick bar separates picture from sound.
- Markers sit above the times, and the times above the ticks.
- The previous and next arrows dim when there is no keyframe that way. The diamond fills when the playhead is on a keyframe.

**Not chosen**

- A red playhead, pictures along the whole clip, and names on sound clips.

### Track height

Drag the line under a track head. Proposed, not decided: Shift changes every track of that kind, a double-click switches between thin and the usual height, and the arrow keys work too.

| Height | What shows |
|---|---|
| From 18 pt, the least | One row of controls, the clip's name, the waveform |
| From 27 pt | The level line on sound clips |
| From 38 pt | Keyframe controls, keyframes on clips, and a picture under the clip's name |

Thin tracks put the most in view, and the one being worked on can stay tall.

### Pointing, moving and trimming

Chosen 18 December 2026 from three versions each: C, both combined.

**Chosen by the maintainer**

- Pointing at a clip makes it lighter, with a white edge and a short bar at each end.
- A moving clip is solid, with a white outline. A faint copy with a dashed outline stays where it was. Orange stripes show what it covers. A label gives the distance, the new start and how many frames it covers.
- When something snaps, a line in the accent color runs through every track, with a diamond on the ruler.
- A trimmed edge has a bracket on the side that changes. Unused footage shows as a faint dashed area with the frames left. A thin line marks where the cut was. A label gives the change and the new length.
- The record monitor shows the frames on both sides of the cut, and marks the one that changes.

| Trim | Mark |
|---|---|
| One side | A white bracket |
| One side, and later clips follow | An orange bracket with an arrow |
| The cut between two clips | One white line on the cut, with arms into both clips |
| It can't go further | The same shape in red, with the reason in words |

**Proposed, not decided**

- The select tool trims one side. The ripple tool also closes the gap, and Command swaps the two. A press on the cut itself moves the cut.
- Closing the gap moves every later clip on all tracks. A trim stops where that would push one clip into another.
- Clips move along their own track only. Moving them to another track comes later.
- V, B, C and Z pick a tool. S turns snapping on and off. = and - zoom, and \\ shows the whole cut.
- Nothing in the timeline glides into place. Clips, times and track heads change together.

**Open questions**

- Trims by keyboard: which keys, and how the trimmed edge shows without a pointer.
- What a trim should do when the sound belongs to another editor. The [first interaction to prove](../HANDOFF.MD#first-interaction-to-prove) has the rules. Cadence Cut doesn't draw that yet.

**Sources, read 18 December 2026.** Adobe describes a [red pointer for a regular trim and a yellow one for a ripple](https://helpx.adobe.com/premiere/desktop/edit-projects/trim-clips/edit-in-trim-mode.html). [Premiere 26 moves later clips during the drag](https://www.provideocoalition.com/tool-tip-tuesday-for-adobe-premiere-pro-new-ripple-trim-behavior-in-premiere-26/). A copy of the [Resolve 21 manual](https://www.imaster.org/docs/davinci-resolve-21-manual/part-6-edit/ch.-51-trimming) describes green edges, red where there is no footage left, and two frames in the viewer. Neither editor was watched during a drag.

## Monitor

Chosen 18 December 2026 from three versions.

**Chosen by the maintainer**

- Premiere's arrangement.

**Came with the chosen version**

- Everything sits under the picture, in this order: times, ruler, zoom bar, buttons.
- The position is blue on the left, with the zoom menu beside it. The length is gray on the right, with playback quality and settings beside it.
- The ruler has markers above its ticks. The marked range is a light band with an edge at each mark.
- The buttons are small, gray and centered together: marker, In, Out, go to In, step back, play, step forward, go to Out, loop, lift, extract, save frame.

**Source monitor**

Added 18 December 2026 at the maintainer's request.

- It has the record monitor's look. It shows one clip with the clip's own timecode, length and marks.
- Insert and overwrite take the place of lift and extract.
- Two small handles between the times drag the picture or the sound alone.
- It sits at the top left, with the record monitor beside it. The bins are at the bottom left, beside the timeline. This is FilmCraft's arrangement.
- Space and the marking keys go to the monitor used last. Using the timeline counts as using the record monitor. Starting one monitor stops the other.

**Not chosen**

- Times above the picture, a thin bar in place of the ruler, larger playback buttons, and settings beside the tab.

## Inspector

Chosen 18 December 2026 from three versions.

**Chosen by the maintainer**

- A blend of Premiere's blue numbers and Resolve's section switches, with fewer icons than either.

**Came with the chosen version**

- Names on the left, then changeable values in blue in one column. No boxes or sliders.
- Every section has a switch on the right that turns it off and keeps its values. A section that is off has a gray name.
- Reset shows only on a setting that has changed.
- A diamond marks every setting that can have keyframes. It is an outline until there are some, then blue with arrows to the previous and next.
- The clip's name is at the top, with the sequence it is in.

**Not chosen**

- A stopwatch on each row, reset on every row, boxed numbers with sliders, and buttons for the source clip and the one in the sequence.

## Bins

Chosen 18 December 2026 from three versions.

**Chosen by the maintainer**

- Two layouts, picked in settings. The first is the default, as in Premiere.
  - One list, where bins open in place.
  - A column of bins on the left, with the chosen bin's items beside it.
- Rows have one background color, with a divider line under each. See [Lists](#lists).

**Came with the chosen versions**

- Both layouts share the same rows, columns and tools. Only the column of bins differs.
- Each item starts with its label color, the same one its clips have in the timeline, then an icon for its kind.
- Rate drops out first in a narrow panel, then start. Name and length always stay.
- Tools are along the bottom: new bin, new item and delete on the left, then search, list view and picture view on the right.

**Not chosen**

- Gray icons without label colors, and tools along the top.

## Lists

This applies to every list made of rows, such as bins, markers and effects. Use `list_row` and `list_rest` so one setting changes them all.

**Chosen by the maintainer**

- The row style is a setting: one color with a divider line under each row, which is the default, or two alternating colors.
- The row under the pointer changes color very slightly. This is on by default.
- People can change the colors of rows.

Until later on 18 December 2026, a column of bins and alternating colors were the defaults.

**How it works**

- Alternating rows have a first and a second color. Divider lines have a row color and a line color. Each style remembers its own second color.
- Text turns black or white when a chosen color would make it hard to read. Icons do the same.
- The selected row is gray. If a chosen row color is too close to that gray, it turns blue, or white if blue is taken too.
- The row under the pointer is one small step lighter, or darker on a light row. It never looks selected, and the selected row doesn't change. A setting turns this off.
- One button puts the colors back.

## Menus and dialogs

Chosen 18 December 2026 from three versions.

**Chosen by the maintainer**

- Premiere's look.

**Came with the chosen version**

- Menus have round corners. The line under the pointer is solid in the accent. Check marks are on the left and keys on the right.
- A dialog has a lighter heading, which moves it. Its settings are in outlined groups, each with its name in the outline.
- Names are lined up on the right, beside what they set. Numbers you can change are in the accent with no box. Choices are in dark fields, and what can be on or off is a checkbox.
- Buttons have round ends and sit at the bottom right. The main one is last and solid in the accent. The others are outlined.
- The settings window has its pages on the left. OK keeps the changes and Cancel drops them.

**Not chosen**

- Resolve's square menus and boxed numbers, switches in place of checkboxes, heading bars over groups, main buttons that repeat the task, such as "Add 3 tracks", and settings that apply at once.

**Proposed, not decided**

- Escape cancels and Enter accepts. When another button has the keyboard, Enter presses that one, so Enter on "Don't save" never saves.
- A press outside a dialog does nothing, so what was typed isn't lost.
- Right-clicking a clip selects it first.
- On a Mac the menu bar at the top of the screen is the system's own, and keeps the system's look.

**For the code.** Use `DialogBox`, `group`, `setting`, `number`, `drop_down`, `push_button` and `main_button` from `cadence-widgets`. Build menus and drop-down lists with `theme.menu_kit`.

## Audio mixer

Chosen 18 December 2026 from three versions.

**Chosen by the maintainer**

- The blend: Resolve's labeled rows and list of effects, with Premiere's grays, changeable numbers and tall faders.
- The 5.1 control shows only when a sound goes to a 5.1 bus or mix. The rule is below.

**Came with the chosen version**

- Each track has a strip of color across its top that matches its clips in the timeline.
- The loudest recent level is written above each meter. It turns orange when it is close to too loud.
- A meter gives the louder levels more of its height.
- A thick bar separates the tracks from what they add up to.

**When the 5.1 control shows.** Chosen by the maintainer on 18 December 2026. The rule compares the channels of a sound with the channels of where it goes:

| The sound | Goes to | Pan shows |
|---|---|---|
| Mono or stereo | Stereo | A slider from left to right |
| Mono or stereo | 5.1 | A square for left, right, front and back, and a level for the low-frequency channel (LFE) |
| 5.1 | 5.1 or stereo | Nothing. Every channel already has its place |
| Any | Nowhere | Nothing |

- The next stop decides, not the final mix. A track that goes to a stereo bus keeps its slider even when that bus goes to a 5.1 mix. The bus gets the square.
- Both controls share left and right. Front, back and LFE are kept while a mix is in stereo, so going back to 5.1 loses nothing.
- The row is as tall as the square only when some strip needs it, so faders stay in line and stereo work doesn't lose height.
- Premiere follows nearly the same rule. Its [Audio Track Mixer help](https://helpx.adobe.com/premiere/desktop/add-audio-effects/apply-audio-effects/audio-panning-and-balancing-controls-in-audio-track-mixer.html), read on 18 December 2026, describes a knob on the way to stereo, a square on the way to 5.1 and no control when both ends are mono or both are 5.1.

**Not chosen**

- Premiere's round pan dials and its two detailed scales on every track. Resolve's small pictures of EQ and dynamics, and its names above short faders.

**Proposed, not decided**

- A drag moves a fader from where it is, so a press alone never changes a level. A double-click goes back to 0, and Escape undoes a drag.
- The mixer is a tab beside the source monitor at first, where Premiere has it.
- In a short panel, effects go first, then automation. The fader, M, S and R always stay.
- M and S look the same in the mixer and in the timeline, because they are the same switch.

**Open questions**

- Is a small square enough for mixing in 5.1, or should it also open a large one, with controls for the center speaker and for how wide a stereo sound is?
- Which order do 5.1 meters follow? They show left, right, center, LFE, left surround, right surround.
- 7.1 and Atmos need their own answer.

**For the code.** `Placing::between` in `cadence-widgets` decides which control shows. Use `fader`, `level_meter`, `side_slider`, `around_square`, `typed` and `letter_button` from there too.

## Colors people can change

**Chosen by the maintainer**

- People can change the accent and the colors of rows. One accent setting covers every highlight in the app, track names included.

**How it works**

- The accent colors changeable values, the playhead, the active tab, keyboard focus, what is on, the track that edits go to, the menu line under the pointer and a dialog's main button.
- The color is used as picked where it can be read. It gets lighter on dark surfaces and darker behind white text, but only as far as needed.
- Each group of colors has its own reset button.
- Both are in Settings. OK keeps the changes, and Cancel drops them.
- The choices belong to the person, not to a project, so opening someone else's project never changes how Cadence looks. This was a proposal, and is built that way.

**Proposed, not decided**

- Let people change label colors next.
- Keep the area around the picture a neutral gray. A tint there changes how a picture looks.
- Keep red and yellow for problems, and don't let people change them.

## Header, commands and search

Built 18 December 2026 and not yet judged by the maintainer, so all of it is proposed.

- The header is one thin strip that shares its line with the window's own buttons. It names the project in the middle, with the command search and Settings on the right.
- The search lists every command with its key. What can be used comes first. A command that can't be used is dimmed and says why.
- Pressing the key of such a command shows the reason in the header for a few seconds. Nothing opens or beeps.
- Right-click menus, the menu bar and the search use the same commands.

## Templates

**Chosen by the maintainer**

- This file describes Cadence's own look, the baseline. It comes first.
- Later, people will be able to pick a template that looks more like Resolve, Premiere, Avid, CapCut or Final Cut.

**What this asks of work before then**

- Controls take their colors, sizes and type from the theme they are given. They never hold a fixed value or ask for the baseline.
- Where versions differ in more than color, such as dividers or alternating rows, make the difference a named choice in the theme.
- Record what was not chosen. A version that lost here may be what a template needs.

**Open questions**

- What can a template change: colors only, or also control shapes, sizes, where buttons sit and which panels are open? A close likeness needs more than color.
- Can a template have its own row and control sizes? Today there is one size.
- Do a person's own colors stay when they switch templates, or does each template start with its own?
- Should a template also offer that editor's keyboard shortcuts, or is that a separate choice?
- What should templates be called? Other companies' product names need care. Templates use our own icons, as everywhere else.

## Still open

Every area has a chosen look. What is left is listed under each one as proposed or open.
