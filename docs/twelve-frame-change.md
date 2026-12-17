# A twelve-frame change

[Overview](../README.md) · [Roadmap](../ROADMAP.md) · [Project format](project-format.md)

**A design exercise.** These are fictional records and expected outcomes. No software has been built or tested. The short labels stand in for stable identifiers.

## The review cut

A team delivers a review copy of Reel 03. Snapshot **Review A** pins picture revision 20, mix 7, grade 4 and composite 3. The mixer starts a dialogue pass against that picture. The colorist is working on the next shot. An assistant is organizing Reel 04 independently.

The sequence plays at exactly 24 frames per second. Sound runs at 48,000 samples per second. Frame and sample numbers start at zero. Every range includes its first position and excludes its end.

| Shot | Sequence frames in Review A | Source frames | Length |
| --- | --- | --- | ---: |
| A · Street | [0, 96) | [1000, 1096) | 96 frames |
| B · Doorway, composite 3 | [96, 168) | [500, 572) | 72 frames |
| C · Interior | [168, 240) | [800, 872) | 72 frames |

For this example, each shot plays at normal speed and maps directly to the source frames shown. A door slam in shot B is synced to source frame 524. It lands at sequence frame 120, or sound sample 240,000. A music cue starts at the beginning of the reel.

## Editorial shortens the street shot

The editor removes the last twelve frames of A and closes the gap. Picture revision 21 keeps the identities of all three shot instances. The selected source ranges for B and C stay unchanged. Saving 21 makes it recoverable. Publishing it for sound gives the mixer a specific change to inspect.

| Shot | Sequence frames in picture 21 | Source frames | Length |
| --- | --- | --- | ---: |
| A · Street | [0, 84) | [1000, 1084) | 84 frames |
| B · Doorway, composite 3 | [84, 156) | [500, 572) | 72 frames |
| C · Interior | [156, 228) | [800, 872) | 72 frames |

The cut is now 9.5 seconds long. The door slam belongs at frame 108, or sample 216,000. Its offset within B is still 24 frames. Moving every sound event back 24,000 samples would also move the music cue before the start of the reel.

## What each department sees

| Department | Expected behavior |
| --- | --- |
| Picture | The editor can publish picture 21. Review A remains pinned to picture 20. The assistant’s Reel 04 save proceeds independently. |
| Sound | The mixer can finish the current pass against picture 20. Comparing cuts proposes moving the shot-linked slam by half a second. The reel-anchored music stays put. A fade crossing the removed frames needs inspection. |
| Color | The grade for C follows its shot identity and unchanged source range. Flag any grade automation tied to absolute sequence time for review. |
| VFX | B still uses the same source frames and composite 3. Moving B earlier alone does not require a new render in this example. A composite that samples sequence time would need another check. |
| Delivery | An operator assembling a new review can see that mix 7 targets picture 20. Require an explicit compatibility decision before approving a new combination. |

The mixer accepts the change, adjusts the fade and publishes mix 8 against picture 21. After checking the unchanged grade and composite, the operator creates **Review B**. Its inputs are picture 21, mix 8, grade 4 and composite 3. Both reviews remain independently recoverable while their dependencies are retained.

The director approves Review B **for timing** after watching a specific review movie. That decision covers the timing in that movie. Final color and the theatrical mix still await their own decisions. If picture 22 appears tomorrow, Review B and its approval still refer to picture 21.

## Stress the same story

**The network drops after Save.** The editor reconnects without a confirmation. If the original operation committed picture 21, report that success once. If it never committed, retain the draft and verify the base and ownership before retrying. If the outcome cannot be established, show that uncertainty and keep the draft safe. [What if a second editor took over?](production-exercises.md#3-a-save-that-might-have-succeeded)

**A sequence moves between bins.** The assistant moves a sequence from Reel 04 to a selects bin. Interrupt the move between writes. A fresh reader should find one complete placement, either the old one or the new one. The reader must never silently display a missing or duplicate sequence.

**A producer asks for yesterday’s timing.** Restore picture 20 as a new alternate cut. The editor can compare it with picture 21 without undoing the mixer’s work. If the producer wants yesterday’s complete review, open Review A with its original mix, grade and composite.

**A laptop leaves the facility.** Export Review B to a single file with an explicit history and media inventory. Disconnect the share. If the originals stayed behind, the laptop should identify what is offline and which proxies are usable. Returning that copy must never overwrite newer work automatically.

## Acceptance questions

- Can a second operator reconstruct both reviews without consulting the first editor’s undo history?
- Does the slam remain in sync while the music stays at sample zero?
- Can each department distinguish an updated picture from an accepted handoff?
- Can the team recover a single cut, preserve a newer mix and account for every acknowledged save?
- Does a round trip through single-file storage preserve all promised records and report anything excluded?

If any answer depends on a filename, a workstation clock or an operator remembering which version was current, the design needs another pass.
