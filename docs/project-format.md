# Project format architecture

[Overview](../README.md) · [Roadmap](../ROADMAP.md) · [Worked example](twelve-frame-change.md)

**Working draft · 17 December 2026.** This document proposes behavior that an editor and an independent tool should agree on. It leaves the byte layout, file extension, locking mechanism and implementation language open.

## The central promise

A project should tell you what was used, when it was used, which revision was approved and what would change if you accepted a newer version. Those answers should survive moving the project between computers, changing storage modes and opening it in another application.

Keep three concepts separate.

- **Identity** answers “which thing?” A sequence keeps its identity when renamed or moved.
- **Revision** answers “which saved version of that thing?” New revisions leave retained versions intact.
- **Snapshot** answers “which versions belong together?” It identifies a consistent project state across bins and departments, including the exact dependencies selected for a handoff.

A production can have many working revisions and several approved snapshots. “Latest” is useful when browsing. An approved delivery must resolve to exact versions.

## One model, two storage options

| Property | Single file | Modular project |
| --- | --- | --- |
| User-facing form | One portable document | A directory opened as one production |
| Writer policy | One active writer | Independent writers for different ownership units |
| Ordinary save | Publish a new document revision referring to changed and unchanged records | Publish new revisions for the affected units only |
| Coordinated save | One commit inside the container | One decision across the affected units |
| Recovery | Locate an earlier valid document revision and its records | Recover a bin independently or reopen a consistent production snapshot |
| Portability | Copy one closed document plus any external media | Export a verified snapshot or copy a quiescent, complete project |

Both modes should support incremental saves, independent bin histories, selective recovery and the same editing commands. The modular design adds separate write ownership, independent publication and selective transfer of records. A project directory alone provides no concurrency guarantees.

**Editor experience.** Show the same Project panel in both modes. Bins are familiar folders with mixed contents. Opening a tab, searching or previewing takes no write claim. Closing a tab neither saves nor discards edits. Show ownership, pending updates and offline status only where they affect a decision.

## What the project remembers

| Record | Responsibility |
| --- | --- |
| Project | Stable identity, project settings, root bin, capabilities and shared definitions |
| Bin | Name, parent, ordered membership, direct records and references to child bins |
| Media asset | Stable source identity, stream descriptions, observed fingerprints, source timecode and available representations |
| Sequence | Tracks, clips, source ranges, edits, transitions, effects, automation and dependencies |
| Department work | Mix, grade, composite or other contribution tied to a specific input revision and scope |
| Snapshot | Compatible revision references, exact dependency choices and the purpose of the capture |
| Delivery | Snapshot reference, render settings, external requirements and output evidence |
| Local session | Open tabs, playheads, caches, personal undo and private crash-recovery drafts |

Project objects receive persistent, globally unique identifiers. A path, display name, bin position or clip number is never the sole identifier. A shared source can appear in many sequences. Each editable record has one authoritative owner. A reference does not grant the right to edit its target.

### Media and time

Keep original media, proxies and generated previews distinct. Record the relationship to the original streams, including any offset or rate conversion. Media may live outside the project. Resolve locations through portable roots and local mappings. When candidates are ambiguous, ask the operator. Never silently bind a clip to the first matching basename.

A file inspection can report a new duration, size or fingerprint. Keep observations separate from editorial choices such as interpretation, sync offset or an intentional relink. Invalidate affected previews and surface changed sources. A file watcher must never redefine approved media or silently change a cut.

Use exact rates and time coordinates. Specify ranges with an inclusive start and exclusive end. Distinguish source time, sequence time and displayed timecode. Preserve audio sample positions between picture frames. A time map must describe speed changes, holds and reversals. The specification still needs a rounding rule for every conversion that cannot be represented exactly.

### Dependencies and extensions

A sequence instance identifies the object it uses and how to resolve its version. Working edits may follow an explicitly chosen update policy. A handoff freezes the dependency set, including nested timelines, shared graphics, LUTs and linked sound or VFX work. Reject cyclic dependencies where evaluation requires a finite timeline.

An application should be able to inspect supported records while preserving unknown ones. If an edit would invalidate an extension it cannot interpret, refuse that edit or open read-only. Preserve the original and offer an explicit export with a loss report if appropriate. Never silently strip an unsupported effect to make a save succeed.

## Saving and undo

A bin is the default unit of editorial ownership. A department can own its own work without claiming the underlying picture edit. Project-wide settings have separate ownership. The precise granularity for shared media and large sequences remains open.

1. **Identify the edit.** Record the versions the editor started from and the records changed. Capture undo information at the edit boundary.
2. **Determine what must move together.** A trim can stay inside one bin. A move touches the old and new parents. A relink that changes source timing may require corresponding sequence changes.
3. **Validate the proposed result.** Combine the intended changes with the versions that would remain on disk. Check identities, references, ownership and timing. Pending edits outside this save cannot make a broken result valid.
4. **Publish only complete work.** Make referenced data durable before exposing the new revision. Check ownership and expected base revisions at publication. A coordinated change becomes visible as a whole or stays unpublished.
5. **Confirm the outcome.** Mark only the edits covered by that save as clean. Later edits remain dirty. If the outcome is uncertain, keep the local draft and verify the operation’s identity before retrying.

**Save** commits the editor’s pending work within its valid scope. **Save Bin** commits direct bin changes and leaves independent child and sibling edits pending. If the request crosses an ownership boundary, show which other records are needed. Offer a coordinated save only if the editor has access to all affected units.

Undo and redo belong to the editor’s working session. Undoing a published edit creates a new local change. It must never rewind another person’s published history. Reversing an edit back to the saved state should clear its dirty indicator without requiring a write.

## Physical storage candidates

**Single file.** Explore a versioned container with immutable record pages, a compact index and recoverable commit records. A trim should reuse unchanged pages. An interrupted update must leave a discoverable complete revision. Measure retained history, fragmentation and the cost of compaction. Compaction must preserve pinned versions and verify its replacement before retiring the original.

**Modular.** Explore immutable records grouped by owner, independent revision logs and a rebuildable index. Saving Reel 1 should require no global counter or unrelated Reel 2 write. A cross-bin move needs a durable, discoverable transaction decision. A reader missing that decision or a referenced record must wait, reopen a known complete state or report the problem. It must never invent a mixed state.

**Opening.** Read enough structure to browse the production and find dependencies. Load detailed timelines, waveforms and media as needed. Keep search and reference indexes rebuildable. Measure first usable view, first cut opened, peak memory and the work caused by a typical edit. Avoid making the editor manually close bins to control memory.

## Collaboration and interruption

- Each write request names its expected starting revision. A stale editor must refresh, reconcile explicitly or save a separate copy.
- A disconnected editor may keep a private draft. Reconnecting never implies that a previous write claim remains valid. A replacement owner must be protected from a late save by the previous owner.
- Give each publication a stable operation identity. A lost acknowledgement may mean the save succeeded. Resolve that ambiguity before publishing again.
- Keep live updates separate from accepted handoffs. Present the affected ranges and dependencies so an operator can decide when to adopt an update.
- Test the actual storage backend. If it cannot safely exclude stale writers or publish complete revisions, restrict shared writing. A dedicated coordination service remains an option to evaluate. No cloud account should be required for local editing.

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

## Open design decisions

1. Which records deserve their own write ownership when two departments share a source?
2. How should readers verify a consistent cross-bin snapshot during simultaneous saves?
3. What minimum filesystem guarantees are required for direct shared editing? When is a coordinator justified?
4. What needs embedding for a portable archive, and what must remain an identified external dependency?
5. How should schema versions, required capabilities and optional extensions be negotiated?
6. Which operations need new identities, and how can two writable copies avoid diverging under one identity?

Use the [worked handoff](twelve-frame-change.md) to challenge these rules before choosing an encoding or storage engine.
