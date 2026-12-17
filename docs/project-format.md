# Project format architecture

[Overview](../README.md) · [Roadmap](../ROADMAP.md) · [Worked example](twelve-frame-change.md)

**Working draft · 17 December 2026.** This document proposes behavior that an editor and an independent tool should agree on. It leaves the byte layout, file extension, locking mechanism and implementation language open.

The [architecture review](architecture-review.md) explains the professional workflows behind these proposals. The [production exercises](production-exercises.md) describe ways to disprove them. [Five departments working on one timeline](#five-departments-on-one-timeline) is a design goal. The precise write boundaries and choice of storage authority still need validation.

## The central promise

A project should tell you what was used, when it was used, which revision was approved and what would change if you accepted a newer version. Those answers should survive moving the project between computers, changing storage modes and opening it in another application.

Keep three concepts separate.

- **Identity** answers “which thing?” A sequence keeps its identity when renamed or moved.
- **Revision** answers “which saved version of that thing?” New revisions leave retained versions intact.
- **Snapshot** answers “which versions belong together?” It identifies a consistent project state across bins and departments, including the exact dependencies selected for a handoff.

A production can have many working revisions and several approved snapshots. “Latest” is useful when browsing. An approved delivery must resolve to exact versions.

### Four different decisions

**Save** records a working revision. **Publish** makes a particular result available for a stated purpose. **Accept** selects a result for a particular use. **Approve** records who reviewed what evidence, for which version, target and purpose. A producer can approve the timing of a review movie without approving its color for theatrical release.

Keep decisions traceable if an approval is withdrawn or replaced. A new render, a new cut and a new language version each need an explicit check of which prior decisions still apply. Preserve the evidence for earlier decisions.

## One model, two storage options

| Property | Single file | Modular project |
| --- | --- | --- |
| User-facing form | One portable document | A directory opened as one production |
| Writer policy | One active writer | Concurrent departmental writes on one timeline once safe coordination is verified |
| Ordinary save | Commit a new document revision referring to changed and unchanged records | Commit new revisions for the affected units only |
| Coordinated save | One commit inside the container | One decision across the affected units |
| Recovery | Locate an earlier valid document revision and its records | Recover a bin independently or reopen a consistent production snapshot |
| Portability | Copy one cleanly closed document plus any external media | Export a verified snapshot or copy a quiescent, complete project |

Both modes should support incremental saves, independent bin histories, selective recovery and the same editing commands. The modular design adds separate write ownership, independent publication and selective transfer of records. A project directory alone provides no concurrency guarantees.

**Editor experience.** Show the same Project panel in both modes. Bins are familiar folders with mixed contents. Opening a tab, searching or previewing takes no write claim. Closing a tab neither saves nor discards edits. Show ownership, pending updates and offline status only where they affect a decision.

## What the project remembers

| Record | Responsibility |
| --- | --- |
| Project | Stable identity, project settings, root bin, capabilities and shared definitions |
| Bin | Name, parent, ordered membership and stable references to direct items and child bins |
| Media asset | Stable source identity, stream descriptions, observed fingerprints, source timecode and available representations |
| Sequence | Stable timeline identity, timebase and links to independently versioned editorial, sound, color, VFX and caption records |
| Picture edit | Picture tracks, placements, source ranges, transitions, retimes and stable links to associated audio placements |
| Audio edit | Audio tracks and clip placements, source channels, sample ranges, sync offsets, fades and crossfades |
| Mix | Processing, buses, routing, gain, pan, sends and automation targeting stable track, bus or placement identities |
| Grade and composite | Separate records for color and VFX, each tied to a placement or an explicitly shared source and its inputs |
| Caption track | Language, purpose, stable cue identities, text, accessibility information, styles, anchors and timing |
| Department result | Exact input versions, timing, scope, artifact identities, frame or sample coverage, interpretation and optional native working file |
| Review decision | Reviewer, evidence, target, purpose, decision and any superseded decision |
| Snapshot | Compatible revision references, exact dependency choices and the purpose of the capture |
| Delivery | Snapshot reference, render settings, external requirements and output evidence |
| Local session | Open tabs, playheads, caches, personal undo and private crash-recovery drafts |

Project objects receive persistent, globally unique identifiers. A path, display name, bin position or clip number is never the sole identifier. A shared source can appear in many sequences. Each editable record has one authoritative owner. A reference does not grant the right to edit its target.

Distinguish a source asset, a production shot, a placement of that shot in a sequence and a particular render. Reusing a shot creates a new placement. Moving an existing placement preserves its identity. A split needs an explicit relationship between the original placement and its descendants. A second cut can select a different render of the same shot.

Department tools can keep their own working documents. Cadence should be able to reference a rendered result and describe its inputs without understanding every operation in the originating application. Identify separately what can be played, edited and regenerated.

### Media and time

Keep original media, proxies and generated previews distinct. Record the relationship to the original streams, including any offset or rate conversion. Media may live outside the project. Resolve locations through portable roots and local mappings. When candidates are ambiguous, ask the operator. Never silently bind a clip to the first matching basename.

A file inspection can report a new duration, size or fingerprint. Keep observations separate from editorial choices such as interpretation, sync offset or an intentional relink. Invalidate affected previews and surface changed sources. A file watcher must never redefine approved media or silently change a cut.

Use exact rates and time coordinates. Specify ranges with an inclusive start and exclusive end. Distinguish source time, sequence time and displayed timecode. Preserve audio sample positions between picture frames. A time map must describe speed changes, holds and reversals. The specification still needs a rounding rule for every conversion that cannot be represented exactly.

Record whether an event follows the source, a particular placement or the sequence clock. Retain sound roll, channel identity, sync relationships and sample offsets separately from picture angle selection. A change list must flag an ambiguous match when a source is repeated, split or removed. Preserve the original mix until the operator accepts the proposed changes.

Track selected ranges, available media and extra coverage needed for transitions or temporal effects. Validate coverage after retiming. Allow an incomplete draft with a visible warning. Block a complete delivery claim when required frames or samples are unavailable.

### Dependencies and extensions

A sequence instance identifies the object it uses and how to resolve its version. Working edits may follow an explicitly chosen update policy. A handoff freezes the dependency set, including nested timelines, shared graphics, LUTs and linked sound or VFX work. Reject cyclic dependencies where evaluation requires a finite timeline.

An application should be able to inspect supported records while preserving unknown ones. If an edit would invalidate an extension it cannot interpret, refuse that edit or open read-only. Preserve the original and offer an explicit export with a loss report if appropriate. Never silently strip an unsupported effect to make a save succeed.

## Five departments on one timeline

In a shared modular project, five people should be able to open Reel 03, work at the same time and save without waiting for someone to close the timeline. They share a sequence identity. Each person can see the exact picture revision they are using and preview newer work before adopting it. The single-file document preserves the same records and history with one active writer.

### Who can change what?

The proposed rule is one writer per affected record. A write claim gives exclusive permission to change that record for a particular ownership generation. Viewing, playing or referencing it takes no claim. The operation determines the records required, even when one person works across several departments.

| Department | Proposed write boundary | Work that can proceed alongside it |
| --- | --- | --- |
| Editorial | Picture structure for this sequence, including cuts, placement, order and speed | A mixer rides dialogue levels while the editor shortens a shot. |
| Sound | Separate claims for the mix and the audio edit, initially one of each per sequence | A sound editor trims a breath while a mixer adjusts a bus against the existing audio edit. |
| Color | Grade for a placement, or an explicitly shared grade when editing several uses together | A compositor works on the same shot. A second colorist can grade a different placement. |
| VFX | Composite for a placement or an explicitly shared shot version | The colorist grades the currently accepted render while its replacement is in progress. |
| Captions | Each caption track has its own claim, identified by track ID and described by language and purpose | Translators can work on separate tracks while the other departments edit. |

Independent saves advance only the affected histories. Requiring every save to rewrite a common sequence record would recreate a timeline-wide lock. Collect the exact versions when capturing a checkpoint or making a handoff. Keep project-wide settings, shared source definitions and bin membership separately controlled.

Some decisions affect everyone. A sequence timebase change alters the meaning of time coordinates across departments. Propose it as a separate migration with a preview of affected work. Keep the existing timebase active until all required changes can be committed together. Opening a timeline or making a routine trim never starts that migration.

### Audio mixing and audio editing

**Mixing** changes how existing audio sounds. A fader ride, EQ adjustment, plug-in change or bus assignment belongs to the mix. **Audio editing** changes which samples play or where they play. Moving a clip, choosing a different take, slipping sync, cutting dialogue and changing a clip crossfade belong to the audio edit. A fade drawn as track volume automation belongs to the mix. The distinction follows the data changed, even if the result sounds identical.

| Operation | Decision |
| --- | --- |
| Adjust a dialogue bus while another editor trims picture | Save the mix against its recorded inputs. A newer picture can be reviewed separately. |
| Slip a microphone by 240 samples without moving picture | Claim the audio edit. Flag dependent sync, cue and automation references for review. |
| Ripple picture and its linked audio together | Require both picture and audio-edit claims and commit both changes together. If either is unavailable, leave the linked edit pending. Never silently perform a picture-only ripple. |
| Remove an audio track and its mixer routing | Coordinate the audio edit and mix. Show affected automation and sends before removal. Preserve both if either change fails. |
| Split a clip under an active automation pass | Keep the pass tied to its original placement and timing. Identify the resulting placements and ask how to distribute any ambiguous points before adopting the split. |

### When another department changes an input

An independent save can finish against a retained input revision. It cannot silently claim compatibility with a newer one. A change that requires the current state of another record must revalidate that state at commit.

1. **Show the difference.** Identify the changed version, affected placements and ranges. A grade may need checking after a composite replacement even when timing is identical.
2. **Preserve the current pass.** Leave active recording, automation, subtitles and renders on their chosen inputs. Present updates without interrupting playback.
3. **Preview the adjustment.** Follow declared anchors. A shot-linked cue can move with the shot. A cue tied to the reel clock stays fixed. If a caption follows a sound that moved with picture, derive its new time from that sound once. Applying both offsets would shift the cue twice. Flag removed, split or repeated targets, missing handles, caption overlaps and ambiguous mappings.
4. **Accept explicitly.** The affected owner can adopt, adjust or defer the proposal. Keep the previous version recoverable. A delivery that needs an unresolved combination cannot be marked complete.

If two people target the same record, show its owner and allow inspection, a private draft or a handoff. A failed claim or stale save should block only the conflicting operation. An operator’s undo must never roll back another department’s work.

See [the five-way edit](twelve-frame-change.md#five-people-working-at-once) for one timeline with overlapping changes.

## Saving and undo

A bin owns membership and ordering. A picture trim advances the picture revision without rewriting bin membership, audio, grades, composites or captions. A coordinated edit that changes more than one record must cover every affected owner.

A bin’s history should still answer “what was in here?” A checkpoint captures a membership revision and the exact direct item revisions in a consistent view. Later edits can advance an item independently. Decide how automatic checkpoints are retained before promising a history depth.

1. **Identify the edit.** Record the versions the editor started from and the records changed. Capture undo information at the edit boundary.
2. **Determine what must move together.** A trim can stay inside one bin. A move touches the old and new parents. A relink that changes source timing may require corresponding sequence changes.
3. **Validate the proposed result.** Combine the intended changes with the versions that would remain on disk. Check identities, references, ownership and timing. Track the versions read to establish those invariants. Pending edits outside this save cannot make a broken result valid.
4. **Commit atomically.** Make referenced data durable before exposing the new revision. Enforce current write ownership, base revisions and relevant dependency checks at commit. A coordinated change becomes visible as a whole or stays uncommitted.
5. **Confirm the outcome.** Mark only the edits covered by that save as clean. Later edits remain dirty. If the outcome is uncertain, keep the local draft and verify the operation’s identity before retrying.

**Save** commits the editor’s pending work within its valid scope. **Save Bin** gathers this operator’s direct edits against a specific membership revision. It leaves independent child and sibling changes pending. If an item moved since selection, show the changed scope before proceeding. If another unit must change, explain why and offer a coordinated save only when the editor has access to all affected units.

Undo and redo belong to the editor’s working session. Undoing a published edit creates a new local change. It must never rewind another person’s published history. Reversing an edit back to the saved state should clear its dirty indicator without requiring a write.

## Physical storage candidates

**Single file.** Explore a versioned container with immutable record pages, a compact index and recoverable commit records. A trim should reuse unchanged pages. An interrupted update must leave a discoverable complete revision. Measure retained history, fragmentation and the cost of compaction. Compaction must preserve pinned versions and verify its replacement before retiring the original. After clean close, reopening the committed project must require no temporary companion files. Offer a consistent export for copying during active edits.

**Modular.** Explore immutable records grouped by owner, independent revision logs and a rebuildable index. Saving Reel 1 should require no unrelated Reel 2 write. A cross-bin move needs a durable, discoverable transaction decision. A reader missing that decision or a referenced record must wait, reopen a known complete state or report the problem. It must never invent a mixed state.

**Snapshot capture.** A collection of individually valid revisions can still show a sequence twice or omit it. A captured state must include every affected side of a coordinated decision or none of them. Resolve moving references once for the job, validate the resulting dependency graph and retain those versions for all readers. A local coordinator and direct shared storage must meet the same [consistency checks](production-exercises.md#4-when-every-individual-write-looks-valid).

Distinguish a checkpoint of the production as it stood from a deliberately assembled version for review. A producer can combine an older feature cut with a newer trailer. That selection has its own identity, purpose and dependency checks. It must never be presented as a historical state that actually existed.

**Opening.** Read enough structure to browse the production and find dependencies. Load detailed timelines, waveforms and media as needed. Keep search and reference indexes rebuildable. Measure first usable view, first cut opened, peak memory and the work caused by a typical edit. Avoid making the editor manually close bins to control memory.

## Collaboration and interruption

- Each write request names its expected starting revision and ownership generation. An ownership transfer invalidates the previous generation even if no edits occurred. Enforce both conditions at the point that accepts the write.
- A disconnected editor may keep a private draft. Reconnecting never implies that a previous write claim remains valid. A replacement owner must be protected from a late save by the previous owner.
- Give each commit a stable operation identity bound to the submitted content. A lost acknowledgement may mean the save succeeded. A retry must find the original outcome even if a newer revision exists, or leave the outcome explicitly uncertain. Reject reuse of the identity for different content.
- Keep live updates separate from accepted handoffs. Present the affected ranges and dependencies so an operator can decide when to adopt an update.
- Test the actual storage backend. If it cannot safely exclude stale writers or commit complete revisions, restrict shared writing. A dedicated coordination service remains an option to evaluate. No cloud account should be required for local editing.

## Recovery, copies and conversion

| Operation | Expected result |
| --- | --- |
| Restore a bin as a copy | A new editable bin with remapped internal identities, provenance and explicit references to any shared originals. Existing cuts keep pointing to their current versions. |
| Open a historical snapshot | A consistent read-only view of the selected revisions, with missing inputs identified. |
| Recover private edits | A separate working copy based on known revisions. No automatic publication over another editor’s work. |
| Copy to another production | Map dependencies, allocate fresh identities for copied objects and preserve timing. Report unresolved media or extensions. Closing the source project must leave the copy usable. |
| Convert storage mode | Capture a consistent snapshot, write a new destination, reopen independently and compare the agreed content and history. Preserve the source. |

Conversion must distinguish migrating a production from exporting a snapshot. A migration should preserve the project lineage and retained history under an explicit cutover. A standalone copy needs a distinct writable identity. A snapshot export can carry less history only with a clear scope and explicit consent. Never move active claims, caches or private drafts into another editor’s session.

Treat retained revisions, approved snapshots and active readers as reasons to keep referenced records. A cleanup interrupted at any point must leave all protected versions readable. History on the same device cannot protect against loss of that device. An archive needs a separately verified copy and an inventory of external dependencies.

For each delivery, record the selected picture, sound, text, target, color pipeline and applied transforms. Retain exact resources or verified references, including any reference render used for approval. Report file integrity, editorial reconstruction, reference playback and fresh render capability separately. A restored project can pass one check and fail another.

## Open design decisions

1. Which records deserve their own write ownership when two departments share a source?
2. How should readers verify a consistent cross-bin snapshot during simultaneous saves?
3. What minimum filesystem guarantees are required for direct shared editing? When is a coordinator justified?
4. What needs embedding for a portable archive, and what must remain an identified external dependency?
5. How should schema versions, required capabilities and optional extensions be negotiated?
6. Which operations need new identities, and how can two writable copies avoid diverging under one identity?
7. When would sound teams need smaller write boundaries than one mix and one audio edit per sequence? Test shared buses, stems and multiple dialogue editors before adding finer locks.

Use the [worked handoff](twelve-frame-change.md) to challenge these rules before choosing an encoding or storage engine.
