# Cadence roadmap

[Overview](README.md) · [Project format](docs/project-format.md) · [Worked example](docs/twelve-frame-change.md)

This is a sequence of questions to answer. Each stage should leave something useful if the project stops there. Later stages are possibilities, with no schedule or staffing assumptions.

**Current scope — design documents only.** The [first research pass](docs/architecture-review.md) identified decisions to test with operators. No implementation work is scheduled. A checkmark here records a written exercise or review only.

## 1. Describe a production on paper

**Question — What must survive a handoff?**

- [x] Describe a solo editor’s single file and a team’s modular project using one [logical model](docs/project-format.md).
- [x] Trace [a picture change through four departments](docs/twelve-frame-change.md), including a failed save and a recovery.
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
- [ ] Compare bin-wide ownership with separate sequence ownership. Specify Save Bin during a concurrent move and prevent inconsistent snapshots and cyclic nesting.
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
- [ ] Test a handoff through another application, including explicit reporting of anything it cannot represent.

**Exit check.** The reopened sequence matches the intended source ranges and sync. An editor can recover an earlier version and still return to the current one.

## 5. Prove shared editorial

**Future experiment.** Two people, two physical machines, one modular project.

- [ ] Compare direct shared storage and a local coordinator against [the same failure cases](docs/production-exercises.md#3-a-save-that-might-have-succeeded). Check stale ownership even when the base revision is unchanged.
- [ ] Save different bins simultaneously and compete for the same bin. Verify read-only browsing, ownership transfer and stale-writer refusal.
- [ ] Move an item between bins during a concurrent edit. Interrupt the connection during publication, reconnect and retry.
- [ ] Test sleep, network partitions, renamed paths, case differences and delayed directory listings across macOS, Windows and Linux.
- [ ] Record which storage environments meet the safety requirements. Offer a safe fallback when the guarantees are unavailable.

**Exit check.** Both editors can account for every accepted save. No recovery depends on guessing which computer had the newer clock.

## 6. Prove the production handoff

**Future experiment.** Recreate [the twelve-frame change](docs/twelve-frame-change.md) with real tools and operators.

- [ ] Compare a revised cut with the version used by sound, color and VFX. Preserve approved versions while departments catch up.
- [ ] Verify reconform decisions, handles, audio sync, shot versions, color transforms and delivery settings.
- [ ] Archive the production, restore it on another machine and identify missing media, fonts, plug-ins or other external dependencies.

**Exit check.** A second operator can reconstruct an approved delivery, identify its exact inputs and explain any difference in the result. Distinguish a reproducible edit from a bit-identical render.

## Decisions worth deferring

The public name, filename extension, physical encoding, language, UI framework, rendering engine, interchange priorities and server model can wait. Record the production need and the alternatives considered before settling each one.
