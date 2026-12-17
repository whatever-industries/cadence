# Cadence roadmap

[Overview](README.md) · [Project format](docs/project-format.md) · [Worked example](docs/twelve-frame-change.md)

This is a sequence of questions to answer. Each stage should leave something useful if the project stops there. Later stages are possibilities, with no schedule or staffing assumptions.

**Current scope — design documents only.** The [first research pass](docs/architecture-review.md) identified decisions to test with operators. No implementation work is scheduled. A checkmark here records a written exercise or review only.

**Collaboration goal.** Editorial, sound, color, VFX and captions should all be able to change [one shared timeline](docs/project-format.md#five-departments-on-one-timeline) at once. Start with simple storage and two-person checks. The later five-person trial must demonstrate overlapping work on the same sequence, including independent mixing and picture editing.

## 1. Describe a production on paper

**Question — What must survive a handoff?**

- [x] Describe a solo editor’s single file and a team’s modular project using one [logical model](docs/project-format.md).
- [x] Trace [a picture change through five departments](docs/twelve-frame-change.md), including a picture-only trim, a blocked linked ripple and an uncertain save.
- [ ] Have a mixer and a dialogue editor classify a fader ride, clip fade, sync slip and linked ripple. Ask a captioner which edits can follow a sound automatically and which need review.
- [x] Draft [a documentary walkthrough](docs/production-exercises.md#1-a-documentary-relink) with dual-system sound, proxies, transcripts, multicam and a relink to camera originals.
- [x] Draft [a feature walkthrough](docs/production-exercises.md#2-two-reels-and-a-trailer) with several reels, shared shots, alternate cuts and simultaneous editorial teams.
- [x] Compare documented professional workflows and challenge the design with [failure cases](docs/production-exercises.md#3-a-save-that-might-have-succeeded).
- [ ] Have an assistant editor and sound editor independently trace the documentary case. Compare source, channel and sync decisions using the [review worksheet](docs/production-exercises.md#review-worksheet).
- [ ] Ask practitioners where each example breaks. Record the unresolved decisions and a reason for each proposed rule.

**Exit check.** For every handoff, two readers can independently identify the source media, exact cut, owners, pending changes and last recoverable version. A disagreement identifies a gap in the design.

**Useful stopping point.** A public design brief and a library of production scenarios.

## 2. Draft an application-independent specification

**Question — Could two independent tools agree on the same project?**

- [ ] Define the minimum records for source media, time, bins, sequences, tracks, clips, transitions and dependencies. Specify exact time and rounding at edit boundaries.
- [ ] Define the guarantees for a working revision, a published result, acceptance into a cut, a production snapshot and a scoped approval. Resolve how changed or missing dependencies affect each.
- [ ] Specify the records each [department can change](docs/project-format.md#who-can-change-what). Check simultaneous picture, mix, grade, composite and caption writes without a shared sequence-wide write claim.
- [ ] Define independent audio-edit and mix revisions. Specify which actions need both, how automation survives a clip split and how to coordinate a linked picture and audio move.
- [ ] Define language and accessibility tracks, cue anchors, caption overlap checks and review when a target is removed.
- [ ] Specify Save Bin during a concurrent move and prevent inconsistent snapshots and cyclic nesting. Compare coarse locking as a fallback for storage with limited coordination.
- [ ] Specify capabilities, version negotiation, opaque extensions, missing records and safe refusal to write.
- [ ] Document the two physical storage options, including conversion, backup, retention, integrity checks and recovery.
- [ ] Write small worked examples with expected outcomes. Include duplicate filenames, mixed rates, audio below frame boundaries and an unsupported effect.
- [ ] Expand the [interchange comparison](docs/architecture-review.md#6-what-can-interchange-actually-promise) into route-specific examples. Specify expected fidelity, substitutions and warnings. Leave actual round-trip claims for receiver tests.

**Exit check.** An independent reader can reconstruct the example timelines, identify unsupported edits and explain what each save may change without consulting Cadence internals.

**Useful stopping point.** A reviewable draft specification and acceptance examples. Choose licensing and a contribution policy before soliciting implementations.

## 3. Prove storage in isolation

**Future experiment.** If implementation begins, test the smallest useful reader and writer before building an editor.

- [ ] Exercise both formats with one writer first. Preserve external department handoffs without requiring a shared service.
- [ ] Test opening a small cut without loading unrelated timelines or decoding every media file.
- [ ] Save a trim to a single file and to a modular project. Inspect what was read, written and retained as history.
- [ ] Convert both ways into new destinations. Reopen independently and compare identities, edits, dependencies, revision coverage and media references.
- [ ] Interrupt each publication step, exhaust free space and damage an index. Recover the last complete state or explain exactly what is unavailable.
- [ ] Measure cold and warm opens, peak memory, ordinary edit latency, undo, recovery time and storage growth across long histories.

**Exit check.** Both representations produce the same editorial result. A failed save never reports success or silently loses an unrelated edit. Publish the fixtures, hardware, methodology and results before proposing performance guarantees.

## 4. Prove one editor’s workflow

**Future experiment.** Follow a short sequence from ingest to a verified export.

- [ ] Import picture and separate sound, sync, organize, cut, trim, undo, save, close and reopen.
- [ ] Switch between proxies and originals, move the project between systems and resolve missing media without relying on filenames alone.
- [ ] Restore a previous cut as a separate copy. Verify open timelines and unrelated work survive.
- [ ] On one workstation, mix a bus, then move an audio clip. Verify independent histories, undo and restoration in both storage modes.
- [ ] Test a handoff through another application, including explicit reporting of anything it cannot represent.

**Exit check.** The reopened sequence matches the intended source ranges and sync. An editor can recover an earlier version and still return to the current one.

## 5. Prove shared editorial

**Future experiment.** Start on two physical machines with one modular project. Expand to five concurrent operators once the safety checks pass.

### Two-person checks

- [ ] Compare direct shared storage and a local coordinator against [the same failure cases](docs/production-exercises.md#3-a-save-that-might-have-succeeded). Check stale ownership even when the base revision is unchanged.
- [ ] Save different bins simultaneously and compete for the same bin. Verify read-only browsing, ownership transfer and stale-writer refusal.
- [ ] Move an item between bins during a concurrent edit. Interrupt the connection during publication, reconnect and retry.
- [ ] Test sleep, network partitions, renamed paths, case differences and delayed directory listings across macOS, Windows and Linux.
- [ ] Record which storage environments meet the safety requirements. Offer a safe fallback when the guarantees are unavailable.
- [ ] Grade a shot while mixing dialogue on the same timeline. Repeat with color and VFX changing the same shot. Both saves must survive in either order.
- [ ] Run a fader pass while a sound editor trims dialogue. Preserve the active pass against its original inputs and flag displaced automation for review.
- [ ] Compete for the same grade or caption track. Verify a second writer cannot overwrite the first and another language track remains available.
- [ ] Request a linked ripple while the audio edit is held elsewhere. Confirm neither half commits, unrelated mixing continues and a later coordinated retry survives interruption.

### Five-person trial

- [ ] Open the same sequence in five sessions. Run [the overlapping changes](docs/twelve-frame-change.md#five-people-working-at-once) with editorial, sound, color, VFX and captions. Keep all five sessions open and vary the order of saves.
- [ ] Verify each operator can save independent changes without waiting for the others to close the timeline. Reload on a fresh client and account for all five revisions and their inputs.
- [ ] Disconnect one operator during a save. Let the others continue independent work. Reconnect, resolve the uncertain save and verify that a reassigned claim rejects the previous writer.

**Exit check.** All five departments can identify their saved work and pending updates on one timeline. A conflict blocks only the affected operation. No recovery depends on guessing which computer had the newer clock.

## 6. Prove the production handoff

**Future experiment.** Recreate [the twelve-frame change](docs/twelve-frame-change.md) with real tools and operators.

- [ ] Compare a revised cut with the versions used by sound, color, VFX and captions. Preserve approved versions while departments catch up.
- [ ] Reconstruct Review A and Review B from the [saved version table](docs/twelve-frame-change.md#assemble-the-next-review). Check audio edit and mix separately, plus handles, sync, shot versions, color transforms, caption timing and delivery settings.
- [ ] Archive the production, restore it on another machine and identify missing media, fonts, plug-ins or other external dependencies.

**Exit check.** A second operator can reconstruct an approved delivery, identify its exact inputs and explain any difference in the result. Distinguish a reproducible edit from a bit-identical render.

## Decisions worth deferring

The public name, filename extension, physical encoding, language, UI framework, rendering engine, interchange priorities and server model can wait. Record the production need and the alternatives considered before settling each one.
