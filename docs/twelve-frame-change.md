# A twelve-frame change

[Overview](../README.md) · [Roadmap](../ROADMAP.md) · [Project format](project-format.md)

**A design exercise.** These are fictional records and expected outcomes. No software has been built or tested. The short labels stand in for stable identifiers.

## The review cut

A team delivers a review copy of Reel 03. Snapshot **Review A** pins picture 20, audio edit 12, mix 7, grade 4, composite 3 and English accessibility captions 2. Five people keep working in the same modular timeline.

The sequence plays at exactly 24 frames per second. Sound runs at 48,000 samples per second. Frame and sample numbers start at zero. Every range includes its first position and excludes its end.

| Shot | Sequence frames in Review A | Source frames | Length |
| --- | --- | --- | ---: |
| A · Street | [0, 96) | [1000, 1096) | 96 frames |
| B · Doorway, composite 3 | [96, 168) | [500, 572) | 72 frames |
| C · Interior | [168, 240) | [800, 872) | 72 frames |

For this example, each shot plays at normal speed and maps directly to the source frames shown. A door slam in shot B is synced to source frame 524. It lands at sequence frame 120, or sound sample 240,000. Its caption spans [120, 144). A music cue starts at the beginning of the reel. Picture and sound use separate placements in this cut.

## Five people working at once

All five operators start from Review A. Each can save the work below while the others still have the timeline open.

| Operator | Change in progress | Record being written |
| --- | --- | --- |
| Picture editor | Shorten A in the picture cut, leaving the separately edited soundtrack for the sound team to reconform | Picture 21 |
| Mixer | Ride the dialogue bus and adjust EQ during playback | Mix 8, based on picture 20 and audio edit 12 |
| Colorist | Refine the shadows on B while viewing composite 3 | Grade 5 |
| VFX artist | Remove a reflection from the door in B, preserving its timing | Composite 4 |
| Captioner | Revise the cue to “Door slams shut” while retaining its sound-event anchor | English captions 3 |

The colorist and compositor are changing the same shot. The mixer and captioner are addressing the same moment. No pair is writing the same record. Saving in any order should preserve all five contributions. The newest five revisions do not yet constitute a finished review.

## Editorial shortens the street shot

The editor explicitly chooses a picture-only change, removes the last twelve frames of A and closes the picture gap. Picture revision 21 keeps the identities of all three shot instances. The selected source ranges for B and C stay unchanged. Saving 21 makes it recoverable. Publishing it lets the team compare cuts while finishing work on 20.

| Shot | Sequence frames in picture 21 | Source frames | Length |
| --- | --- | --- | ---: |
| A · Street | [0, 84) | [1000, 1084) | 84 frames |
| B · Doorway, before accepting composite 4 | [84, 156) | [500, 572) | 72 frames |
| C · Interior | [156, 228) | [800, 872) | 72 frames |

The cut is now 9.5 seconds long. The door slam belongs at frame 108, or sample 216,000. Its offset within B is still 24 frames. Moving every sound event back 24,000 samples would also move the music cue before the start of the reel.

## What each department sees

| Department | Expected behavior |
| --- | --- |
| Editorial | Picture 21 is available. Review A stays on 20. The editor can inspect the proposed sound and caption changes without owning either record. |
| Sound | Mix 8 finishes against the old cut. Moving the slam and repairing a clip crossfade require an audio edit. The reel-anchored music stays put. |
| Color | Grade 5 used composite 3. The colorist previews the replacement, checks the shadows around the removed reflection and publishes grade 6 against composite 4. |
| VFX | Composite 4 covers B’s unchanged source range. Moving B earlier needs no new render in this example. A composite using absolute sequence time would need another check. |
| Captions | Once the slam moves in audio edit 13, the captioner previews the revised cue at [108, 132), checks the adjacent cue and reading time, then accepts the change in captions 4. Its duration stays at 24 frames. |

### Two sound operations

The mixer finishes the fader ride without moving a single clip. Then the same operator takes the audio-edit claim, moves the slam to sample 216,000, repairs the crossfade and saves **audio edit 13**. A separate dialogue editor could have taken that claim while the mixer worked.

The mixer previews mix 8 against audio edit 13. The EQ remains useful. Automation tied to a line of dialogue needs retiming, while a reel-anchored music ride stays fixed. The mixer accepts those choices in **mix 9**. The original pass remains available.

### Assemble the next review

| Snapshot | Picture | Audio edit | Mix | Grade | Composite | English captions |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Review A | 20 | 12 | 7 | 4 | 3 | 2 |
| Review B | 21 | 13 | 9 | 6 | 4 | 4 |

The operator can assemble **Review B** once each contribution has been checked against its selected inputs. Both reviews remain independently recoverable while their dependencies are retained.

The director approves Review B **for timing** after watching a specific review movie. That decision covers the timing in that movie. Final color and the theatrical mix still await their own decisions. If picture 22 appears tomorrow, Review B and its approval still refer to picture 21.

## Stress the same story

**The editor requests a linked ripple instead.** Repeat from Review A while a sound editor holds the audio edit. The picture editor cannot commit half the linked move. They can request a handoff or leave the operation pending. The mixer can still save EQ changes. Once both required claims are available, retry against current revisions and commit picture and audio together. A fresh reader must never see only half that move.

**A cue loses its anchor.** Delete the slam while the captioner edits its text. Preserve the text and flag the missing target. Ask whether to remove or reattach the cue. Never move it to the next loud sound automatically.

**The network drops after Save.** The editor reconnects without a confirmation. If the original operation committed picture 21, report that success once. If it never committed, retain the draft and verify the base and ownership before retrying. If the outcome cannot be established, show that uncertainty and keep the draft safe. [What if a second editor took over?](production-exercises.md#3-a-save-that-might-have-succeeded)

**A sequence moves between bins.** The assistant moves a sequence from Reel 04 to a selects bin. Interrupt the move between writes. A fresh reader should find one complete placement, either the old one or the new one. The reader must never silently display a missing or duplicate sequence.

**A producer asks for yesterday’s timing.** Restore picture 20 as a new alternate cut. The editor can compare it with picture 21 without undoing the mixer’s work. If the producer wants yesterday’s complete review, open Review A with its original mix, grade and composite.

**A laptop leaves the facility.** Export Review B to a single file with an explicit history and media inventory. Disconnect the share. If the originals stayed behind, the laptop should identify what is offline and which proxies are usable. Returning that copy must never overwrite newer work automatically.

## Acceptance questions

- Can a second operator reconstruct both reviews without consulting the first editor’s undo history?
- Does the slam remain in sync while the music stays at sample zero?
- Does the sound-linked caption start at frame 108 even if the audio update and the picture update arrive in the opposite order? Frame 96 would mean the same shift was applied twice.
- Can the colorist and compositor save independent changes to B without replacing one another’s work?
- Can the mixer finish the pass against picture 20 while picture 21 becomes available?
- Can a second operator identify why mix 8, grade 5 and captions 3 still need review for the new combination?
- Can each department distinguish an updated picture from an accepted handoff?
- Can the team recover a single cut, preserve a newer mix and account for every acknowledged save?
- Does a round trip through single-file storage preserve all promised records and report anything excluded?

If any answer depends on a filename, a workstation clock or an operator remembering which version was current, the design needs another pass.
