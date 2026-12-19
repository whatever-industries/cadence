# Project model completeness review for Fable

**Assignment** — After the current remediation work, review what a production must be able to save before connecting the editor engine. Return a report for the maintainer. This is a design review. Leave the specification, implementation, dependencies and compatibility rules unchanged during the review.

**First recommendation** — Resolve the identity and timing of a source, what belongs to an editable item, how a rendered result depends on its inputs and who can change each decision. Full codecs, effects, graphics tools and importers can follow independently. Use FilmCraft to find production cases. Cadence owns the model.

## Evidence and scope

**Development checkout required.** The implementation references below refer to `docs/format-specification.md`, `docs/project-format-review.md`, `docs/project-format-remediation.md` and `crates/core/project/src/records/` in the combined development checkout. The planning branch contains the review assignment.

The comparison uses [FilmCraft’s project schema history](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/docs/project-files.md#schema-history) at `202fd7db` and Cadence’s [design goals](project-format.md), format specification and the typed records (`mod.rs`) at local revision `3ffd1da`. Recheck the current checkout before drawing conclusions. These are source observations and proposed tests. No cross-application import or round trip has been performed for this brief.

The earlier review covered correctness of the rules already written. This pass asks **what work would disappear or change meaning even if those rules were implemented perfectly?** Keep the outstanding decisions about structural edits, signed clip time and approval evidence separate. A completed review does not clear the remaining restrictions on saving.

Read the [production exercises](production-exercises.md), [twelve-frame change](twelve-frame-change.md), [interchange plan](architecture-review.md#shared-project-interchange) and [FX port](vfx-port.md). Inspect the current reader, writer, validation, storage and tests. For each capability distinguish a design goal, a defined record, a round-trippable field, an evaluated behavior and a tested workflow. An opaque field that survives serialization does not establish that an editor can safely change its dependencies.

## Review priorities

These are initial findings to challenge. **Foundational** means a decision affects identities, ownership, timing, dependencies or the meaning of a save. Recommend the minimum work needed before integration. **Later** means define a compatible path and add the feature when a consumer needs it. **Personal** means keep it outside shared editorial history. Mark already-covered items with evidence.

### 1. Sources, bins and media

FilmCraft distinguishes [project items, subclips and adjustment layers](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/project/src/item.rs#L283-L333) and saves [interpretation, channel setup, proxy origins and intentional offline state](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/project/src/item.rs#L14-L94). Cadence currently lists bin, asset and sequence members in `library.rs`. A placement source (`shared.rs`) points to a stream or sequence output. A composite link already provides another route to external work.

| ID | Initial finding | Decision or test to propose |
| --- | --- | --- |
| M01 | **Foundational.** Media, streams, takes, subclips and their uses need distinct identities. No explicit restricted subclip is defined. | Define a named subclip with a parent, exact source range and trim policy. Decide what happens to existing uses if its bounds change. Allow multiple subclips of one source without duplicating media. |
| M02 | **Foundational.** One logical source may span several files. Current representations identify streams and offsets. The rules for assembling complementary files and losing only one are incomplete. | Cover video, audio, stills, numbered image sequences, gaps, spanned recordings and separate picture and sound components. Compare grouping existing representations with an explicit component list. Use the Avid exercise below. |
| M03 | **Foundational.** Camera groups and nested outputs cover some synchronized sources. A merged clip may need additional source and sync provenance. | Compare a sequence-based solution with a separate item. Preserve source roll, timecode, channel choices, sync method, sample offsets, angle labels and deliberate audio-follow policy. A picture switch must preserve separately selected sound. |
| M04 | **Foundational.** The typed interpretation currently specifies rate. Observed metadata and overrides have different owners. | Define pixel aspect overrides, ignore/invert alpha, input space, field handling, source channel maps and RAW development. Preserve sidecar identity, settings and processor version when consequential. Explicitly taking a source offline must survive a rescan that finds the file. |
| M05 | **Foundational.** A proxy role and offset cannot by themselves establish that a proxy still represents the accepted original. | Pin original and development revisions, producing tool, output identity, stream mapping, coverage, channel order, rate conversion and baked transforms. Compare a moved file, changed bytes, stale proxy and intentional relink. Keep observations separate from selection. |
| M06 | **Foundational.** Generated sources and editable graphics have no dedicated source contract. | Compare ordinary assets with a versioned generator description against new record kinds. Cover black, transparency, color mattes, bars and tone, countdowns, still duration, graphics and external outputs. Define duration, size, rate, alpha, dependencies and fallback. Reuse existing Link records where sufficient. |

Avoid a new source variant for each file extension. Decide whether each case requires a new record, an existing record with additional semantics or a reference to a revision. Check bin membership, snapshot closure, recovery and backward behavior for any new kind.

### 2. Editorial state and metadata

Compare FilmCraft’s [track items](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/project/src/track.rs#L64-L129), [tracks](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/project/src/track.rs#L298-L325), [sequence marks](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/project/src/sequence.rs#L143-L187) and [project collections](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/project/src/lib.rs#L95-L137) with Cadence’s picture edit, the placement and track types (`edit.rs`) and marker lists.

| ID | Initial finding | Decision or test to propose |
| --- | --- | --- |
| E01 | **Foundational.** Link groups exist. Editorial grouping can have a different purpose from synchronized A/V movement. | Group unrelated shots without losing A/V links. Define membership, split, copy, unlink and coordinated move behavior. Keep an unrelated dialogue ride independently writable. |
| E02 | **Foundational.** Asset names alone cannot describe all editorial uses. | Define track names, per-placement names, labels and searchable metadata on assets, sequences, bins and uses. Include scene, shot, take, sound roll and log notes. Distinguish imported values, observations and operator corrections. Determine when metadata-only changes should trigger review. |
| E03 | **Decide ownership.** Source marks, split picture/sound marks, sequence marks and work areas can be personal or deliberately shared. | Test a prepared J-cut or L-cut passed to another editor. FilmCraft’s marked Out includes the last frame. Convert once to Cadence’s exclusive end. At 24 fps, marking frames 10 through 19 gives [10, 20), ten frames or 20,000 samples at 48 kHz. |
| E04 | **Foundational.** Speed maps pick source positions. Motion interpolation, frozen effect time and field processing can change the image at the same position. | Preserve frame sampling, blending or optical flow intent, the choice to freeze filters or keep animating them, field order and deinterlacing, fit versus fixed scale, transition alignment and reversal. Define when a derived value is sufficient and when the original instruction matters for a later trim. |
| E05 | **Later, with target rules now.** Asset and sequence markers exist. A note on one use must not appear on every use. | Check whether current anchors cover placement markers through moves, splits and repeated use. Preserve author, category, URL and custom colors when needed. Define shared project notes, named palettes and saved search bins. Save the query and scope. Rebuild results without acquiring ownership or duplicating bin membership. |

### 3. Picture, sound, graphics and FX

Compare FilmCraft’s [sequence color settings](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/project/src/sequence.rs#L10-L34), [effect instances](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/project/src/effect.rs#L158-L181), [animation values](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/project/src/keyframe.rs#L12-L27), [graphics](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/project/src/graphic.rs#L275-L331), [masks](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/project/src/mask.rs#L378-L398) and [mixer strips](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/project/src/mixer.rs#L146-L187) with the [Cadence render dependencies](project-format.md#effects-and-render-dependencies), picture order, mix and typed detail records (`detail.rs`).

| ID | Initial finding | Decision or test to propose |
| --- | --- | --- |
| P01 | **Foundational.** Grade and result color fields exist. Sequence compositing and output choices need a reproducible chain. | Place input transforms, working and blending spaces, tone mapping, alpha mode, output transform and baked looks in the appropriate revisions. Reopen a proxy with a baked look and verify the display transform is applied once. |
| P02 | **Foundational.** An adjustment layer consumes the composite beneath it. Treating it as an ordinary source or repeating the effect per clip can change the result. | Define stack scope, track order, timing, opacity, nested boundaries and invalidation when lower layers change. Exercise track mattes, multiple effect inputs and outputs, feedback cycles and explicit fallback. |
| P03 | **Foundational relationships, later tools.** Simple settings and curves do not define every editable graphics or FX dependency. | Agree with FX on shared vector, point, path and multi-component values, spatial and temporal interpolation, animated Bézier masks, matte and tracking revisions, stabilization results, expressions and dependencies. Separate accepted analysis from rebuildable cache data. Preserve unfamiliar expressions without executing them during import. |
| P04 | **Later, with source and dependency rules now.** Text, shapes, shared graphics and templates need stable editable sources. | Preserve layer identities, styled text, font references, substitution decisions, template version, instance overrides, roll/crawl and responsive timing. Compare a shared update with a local override. Retain a verified render for an unavailable font or provider. Keep the working FX importer intact during migration. |
| P05 | **Foundational.** Cadence models buses, routing, mute, sends and automation. The revised rules define the main routed output. Send evaluation and insert position remain distinct questions. | Specify pre/post-fader processing, send pan and mute, send automation targets, input maps, channel roles, master and submix order. Preserve clip gain independently of mix rides. Test a compressor on either side of a fader and a pre-fader send feeding a muted destination. Defer DSP implementation and wider layouts until required. |

### 4. Script, dialogue, captions and delivery

FilmCraft saves [timed transcript words and speakers](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/project/src/transcript.rs#L17-L86), [script lines, slates and takes](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/project/src/script.rs#L147-L217), [narration settings](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/project/src/narration.rs#L73-L86) and [caption output and interchange metadata](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/project/src/caption.rs#L122-L175). Cadence already plans [accepted analysis](project-format.md#preferences-jobs-and-derived-results) and defines caption records.

| ID | Initial finding | Decision or test to propose |
| --- | --- | --- |
| D01 | **Foundational relationships, later tools.** A word marker cannot carry an entire corrected transcript or script-to-take relationship. | Propose independent reusable records for scripts, scenes, lines, slates, takes, speakers, transcripts, word timing, dialogue alignment and translations. Preserve exact source stream, channel, samples, language, corrections, confidence and model provenance. Use Script It as a workflow reference. Reuse a transcript across cuts without copying it. |
| D02 | **Later.** Generated narration needs both editable intent and reproducible playback. | Link text, pronunciation or voice choices, language, pace, pitch and provider revision to the retained audio. Losing a model must leave accepted audio and corrected text usable. |
| D03 | **Foundational for delivery.** Cue timing and language exist. Multiple simultaneous tracks need explicit output selection. | Decide where track names, enabled state, display order, styles, caption format, speaker information and format-specific metadata live. Preserve WebVTT identifiers, settings and header blocks where supported. Distinguish what a reviewer displays from what a delivery burns in or exports. |
| D04 | **Foundational for handoff.** The project goals describe delivery and approval evidence beyond the initial typed records. | Reuse the decision on remediation finding 22. Pin render settings, output target, artifact and resource dependencies. Evaluate reusable delivery presets and embedded resources such as LUTs. Prove selected settings survive later preset edits and missing resources are reported. |

## FilmCraft import

Reserve `suite-libs/crates/interchange/filmcraft/` for future **one-way import of `.fcproj` only**. Exclude `.fcmod`, native FilmCraft saving, write-back and round-trip promises. Use [FilmCraft’s versioned document](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/docs/project-files.md#format) and [import behavior](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/docs/project-files.md#reuse-work-from-another-project) as references. The [interchange plan](architecture-review.md#interchange-sources-and-migration) owns portable translation. Keep application file access and user choices in the host.

1. Validate the source format, schema version and resource limits. Report the supported versions tested. Refuse unsupported versions safely. Leave the original and its media untouched.
2. Preview selected bins or sequences with their dependencies. Resolve relative paths against the source project. Remap source IDs once per imported object, preserve shared references and distinguish two different assets with the same filename. Keep the destination’s settings, open tabs and personal state intact.
3. Report what remains editable, approximated, rendered, omitted or blocked, including missing plug-ins and media. Apply only the accepted plan through normal project commands as one undoable operation. Do not restore a whole-project snapshot over another operator’s edits. Refuse unsafe structural writes under the current folder rules.
4. Test cancellation, interrupted save, retry, identity collisions and repeated import. Reopen a native result in both storage modes with the original project file unavailable. External media can still be required. Verify exact timing and report each fallback independently.

## Production checks

These are paper exercises. For each, identify the operator, changed records, required claims, surviving revisions, missing dependencies and what another operator can reconstruct. Compare single-file and modular behavior, desktop and browser inspection, accepted versus working versions, and unknown-data preservation.

- **One logical clip, several files.** Run the [Avid MediaFiles exercise](architecture-review.md#avid-mediafiles-and-multi-file-clips). Preserve a channel-3 edit when its MXF disappears. Distinguish verified relocation, ambiguous substitution and deliberate offline state. Also test a folder-only scan where no authoritative grouping information exists.
- **One source, several uses.** Use a restricted subclip twice. Rename one placement, attach a note, split it, extend the other and switch camera angle. Check which edits are refused, which notes survive and which sound remains selected.
- **One revised shot.** Repeat the twelve-frame change with a masked adjustment layer, linked composite and pinned older trailer. Change the grade and disconnect FX. Identify the exact approved result and any limitation on a fresh render.
- **Sound and text.** A mixer rides dialogue while an assistant corrects a transcript and a captioner translates the cue. Move linked picture and sound. Demonstrate one coordinated timing change, independent revisions for the other work and no duplicate shift.
- **Archive and restore.** Recover one bin while another editor advances an unrelated sequence. Rebuild the catalog and reopen with different fonts, no inference runtime and an unavailable RAW decoder. List what can be played, edited and regenerated separately.

## What should stay outside the native format

Keep FilmCraft containers, its whole-project undo mechanism, project-wide write ownership for ordinary modular edits, device handles, local scratch paths, caches, layouts, playback positions and private session state out of shared editorial records. Preserve resolved choices that affect the work. A machine preference must never silently change a saved image, sound or accepted review.

## Return to the maintainer

Produce a separate report in `docs/project-model-completeness-review.md`. Keep this brief as the baseline. Cover every ID and add any omissions you discover. Include a table with current evidence, a concrete failure case, proposed owner and dependencies, priority, alternatives, compatibility impact and a falsifiable acceptance check. State which existing representations already suffice. Separate findings requiring a maintainer decision from routine follow-up.

Finish with a short ordered list of the smallest changes required before connecting the engine, what can wait and what remains unverified. Carry forward unresolved remediation decisions without treating them as approved. Report findings before implementation.
