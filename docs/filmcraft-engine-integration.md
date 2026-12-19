# Connecting Cadence projects to FilmCraft’s editing and rendering code

**Design handoff for Fable** · Development baseline `b380ad3` · [Proposed v1 scope](project-format-v1-scope.md) · [Roadmap](../ROADMAP.md#what-carries-over-from-filmcraft) · [Library boundaries](architecture-review.md#library-boundaries)

**Recommendation.** Get one edit through Cadence’s checked save path, then build a usable CPU-based editor around the working parts of FilmCraft. Keep Cadence as the only editable project and source of saved history. **Defer GPU video rendering, a new shared audio engine and the FFmpeg migration to phase 2.** None is required for the first saved Rune trim or the initial port.

This is a proposal based on source inspection. No connection, prototype, dependency change or test run is claimed. The existing integration hold remains in effect pending maintainer approval. See `docs/project-format-remediation.md` in the development checkout. Cadence source paths in this document refer to that checkout. The GitHub planning branch contains only the planning material. No repository split or change to the FX application is required.

## Three phases

These phases describe the editor port. The project-format stages describe when individual operations can safely write durable work. A prototype can demonstrate a workflow while a feature remains disabled for production projects.

### Phase 1 — Get the editor working

1. **Save one picture-only trim.** Use the [controlled exercise below](#first-integration-exercise). Let Rune send a command against Cadence records. Save and independently reopen both storage modes. Verify source frames and audio sample positions without requiring a decoder, mixer or renderer.
2. **Show the same cut on CPU.** Give FilmCraft’s renderer a temporary read-only view of the selected revisions. Start with numbered fixture frames, then a short, cleared real-media sequence. Compare the Rune monitor and headless output against independently specified CPU references. Reopen the old review and check for stale frames.
3. **Prove a small solo workflow.** Reuse verified FilmCraft decoding, playback, mixer, effects, thumbnails and export where practical. Demonstrate opening supported media, scrubbing, hearing synchronised sound, editing, undo, saving, reopening and producing a short reference export. Declare the supported subset and surface unavailable operations. Resolve storage and recovery requirements before trusting production work to the editor.

The first saved trim, CPU preview and usable editor are separate results. Saving can pass before playback works. A synthetic preview alone cannot establish real-media support. A silent preview cannot establish a usable sound workflow.

**Milestone change for Fable.** The [roadmap’s first trim](../ROADMAP.md#first-trim-saved-from-rune) and [v1 scope](project-format-v1-scope.md#what-to-deliver-and-when) currently include CPU/GPU comparison. This plan moves that comparison to phase 2. Keep frames 83 and 84, independent readback and Review A reconstruction in phase 1. Update corresponding references in the development plan when reconciling documents. Keep GPU checks outstanding until measured.

### Phase 2 — Replace engines one capability at a time

Use the working phase 1 cut, CPU frames and audio samples as regression fixtures. Each replacement should have a known fallback for supported operations. An unavailable or inequivalent path must be reported. Switching providers must leave the project and its creative choices intact.

| Workstream | Keep in phase 1 | Evidence before adopting the replacement |
|---|---|---|
| GPU video rendering | CPU evaluation, defined colour and alpha, a portable frame interface | Compare pre-display CPU/GPU colour and source identities at the same frames with stated tolerances. Exercise fallback, interrupted jobs, stale results, device lifetime and transfers. Measure frame pacing and memory on target hardware. |
| Shared audio engine | Existing mixer and output where verified, exact sample addressing and independent audio-edit and mix revisions | Compare sample position, channel mapping, clip gain, fades, automation, send taps, pan, mute and processor tails. Test seek, latency, sync and export against expected impulses and known mixes. |
| FFmpeg and camera providers | Existing working sources for the supported subset | Verify exact seeking, timing, channel order, interpretation, RAW development and proxy mapping. Evaluate hardware decoding and encoding independently of compositing. |
| Playback, cache and export | Current scheduling, thumbnail and export paths where usable | Compare dropped frames, invalidation after edits, cache pressure, export duration and picture/sound agreement. Retain a reference path until the replacement passes. |

GPU video processing is separate from how Rune draws its interface. Preserve the option to use GPU surfaces without requiring them for the first port. Vangel’s FX and GPU work can proceed independently. Compare it before commissioning a second backend. This plan defers acceleration until after initial integration. Whether it is required before a public release depends on measured playback and export performance.

### Phase 3 — Expand the suite

Introduce live Cadence Link, advanced effects and colour, production collaboration, browser proxy editing and approvals, transcription and Script It, interchange, MCP recipes and component downloads as independently verified capabilities. Agree shared identities, time and frame requests with FX early. Start with retained results or a labelled prototype where live evaluation is unavailable. Keep working features in service while an alternative is developed. Any workstream can advance in parallel without becoming a prerequisite for an unrelated edit.

## What must survive the audio engine change

Cadence owns sample-accurate placements, stream and channel choices, clip gain and fades, sync relationships and independent mix revisions. When the editor allows a mixer control to be saved, the record must identify its effective routing, automation target and processing order. Preserve the original mix through a picture-only edit. Opening or saving that edit must work without an audio device.

For initial playback, translate only supported settings into the existing [FilmCraft mixer](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/render/src/mixer.rs#L831-L889). Compare a pre-fader send under mute and a centred post-fader send with hard-left main pan. Verify the selected channels and the location of the slam after a seek. If a setting cannot be represented, preserve it and report the preview limitation. Never flatten a mix into the audio edit, silently bypass missing processing on a final export or write mixer defaults back over Cadence records.

The eventual audio engine owns real-time processing, device output, buffering and latency compensation. A device change must leave saved sample positions untouched. Postpone building the replacement while retaining enough information to reproduce every supported mix decision.

## Why FFmpeg is separate

A cut should still open, show its bins, explain a frame choice and save safe metadata changes on a machine without a decoder. The [media and time rules](project-format.md#media-and-time) say which material the editor selected. The [playback and provider plan](architecture-review.md#ffmpeg-and-playback) describes how to obtain pixels and samples.

| Question | Owner | Example |
|---|---|---|
| What did the editor choose? | Cadence project | Placement B, source stream and exact map, selected revisions and any accepted result. |
| What does the cut require now? | Cadence evaluation | Picture 21 at timeline frame 84 resolves to B source frame 500. An accepted composite may supply the displayed picture. |
| Which copy can serve this request? | Media resolution and playback | Find the accepted original or a suitable mapped proxy. Report conflicts, missing coverage or stale processing. |
| How do we read it? | Media provider | A fixture, an existing FilmCraft source, FFmpeg, a camera RAW adapter or WebCodecs supplies the requested frame or sample range. |
| How do we display it? | Rendering and viewer | Apply the selected creative operations and display transform. The host owns device resources and presentation. |
| What must survive reopening? | Checked Cadence storage | The editorial choices, their inputs and the revisions changed by the user. |

**Replacing FilmCraft’s decoders with FFmpeg is a separate media-engine project.** It is unnecessary for the first record edit or the first synthetic frame. The desktop FFmpeg direction remains intact. Opening a project need not trigger a download, initialise a camera SDK or load an editor window.

The boundary matters when the provider changes the content. Preserve accepted source identity, track/channel selection, sample clock, timing and spatial mapping, interpretation and effective RAW development. When producing a proxy or retained result, record the mapping, processing, resources and producer needed to explain it. A change of decoder with equivalent output needs no project rewrite. If a replacement cannot reproduce the selected reading, report the difference or use an appropriate retained result. Keep decoder contexts, handles, cache entries, queues, hardware selection and local paths outside editorial identity.

## What the code already offers

The roadmap cites FilmCraft `2b73242a`. This inspection uses the later completeness-review reference `202fd7dbe1f40cdc6bba9f208e689f46ffd58259`. Recheck the actual fork and chosen revision before adopting anything. These observations concern the cited paths and do not establish complete feature parity or the contents of the FX lead’s fork.

| Evidence | Consequence for the connection |
|---|---|
| Cadence’s [project reader](../crates/core/project/src/lib.rs#L1-L17) describes records and evaluation. The [source queries](../crates/core/project/src/play.rs#L543-L567) and [picture query](../crates/core/project/src/play.rs#L994) distinguish source identity from finished work. | Reuse these answers as the reference. They identify what should play. Pixel generation and general edit commands remain separate work. |
| The [Rune example trim](../crates/ui/editor/src/state/cut.rs#L268-L299) shifts later pieces across tracks when closing a gap. FilmCraft’s [trim implementation](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/edit/src/lib.rs#L902-L952) can shift sync-locked tracks and handle captions and transitions. | Neither default automatically satisfies the first Cadence picture-only edit. Port useful limits and tests. Make the requested edit scope explicit. |
| FilmCraft’s [edit routines](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/edit/src/lib.rs#L1-L16) operate on its sequence type. Its [undo path](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/engine/src/lib.rs#L1579-L1606) restores a project snapshot. | Adapt editing rules to Cadence records. Keep session undo and changes scoped to the operator’s work. Do not import whole-project undo, publication, autosave or recovery. |
| FilmCraft’s [renderer](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/render/src/lib.rs#L98-L139) accepts its own project, sequence ID, tick time, options and a [SourceProvider](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/render/src/lib.rs#L43-L66). [MediaSource](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/media/src/lib.rs#L266-L299) exposes video and audio requests. | A small read-only projection and a deterministic media source are plausible. The provider resolves a FilmCraft item ID. The adapter must supply the correct Cadence stream and rendition behind it. |
| The [render manifest](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/render/Cargo.toml#L12-L25) depends on FilmCraft project, media, audio and other crates. The [media manifest](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/media/Cargo.toml#L12-L43) pulls in several codec libraries. | A synthetic source may avoid decoding a file while the build still pulls in media dependencies. Check the dependency cost before linking. Keep it isolated from shared project libraries and browser targets. |

## Two paths with one authority

```text
Rune gesture / keyboard / menu / headless command
                  ↓
       Cadence editing rules
           preview → confirm one undoable change
                  ↓
       Cadence working revisions ── explicit save ──→ checked storage
                  │                                      │
                  └──── select working or pinned view ←──┘
                                   ↓
                     read-only FilmCraft adapter
                                   ↓
                     renderer ↔ media source provider
                                   ↓
                         frame or samples
```

### 1. Editing and saving

1. Bind pointer, keyboard, menu and eventual automation to one [domain command](../HANDOFF.MD#commands-from-day-one). Include sequence and placement IDs, edge, signed delta in the correct clock, picture-only or linked scope, gap policy and starting revisions. UI focus must never retarget a pending command.
2. Preview against the selected Cadence view. Return an exact proposed change, its affected records, any limits and a reason for refusal. Keep cancellations and drag previews out of history.
3. On acceptance, verify the base and permissions again. Apply one local undoable change. Keep stable placement IDs and unrelated data, including unfamiliar extensions. An edit that cannot preserve a dependency must be refused or handled under the explicit discard rules.
4. On Save, use the [checked single-file or folder entry points](../crates/core/storage/src/save.rs#L700-L743). Validate relevant revisions, active ownership and linked membership. A stale or refused save leaves work pending. For an uncertain outcome retain the draft and reconcile the original operation before retrying. Mark only confirmed changes clean.
5. A later linked ripple must commit picture and audio edit revisions together. A folder needs both claims. A single file needs its active writer and one coordinated commit. If either change is refused, write neither. A mixer’s independent revision must survive the edit and its undo.

Prefer a direct Cadence operation for each supported command. Compare the current Rune rules with FilmCraft’s algorithms and tests. Keep one production implementation per operation. A temporary FilmCraft edit on a disposable copy may serve as a comparison when the intended semantics match. Never infer a Cadence save by serialising or diffing a whole FilmCraft project.

### 2. Preview and rendering

- Resolve a consistent Cadence view once per request or playback generation. Include unsaved working changes for preview and exact pinned revisions for a historical review. Never substitute the latest contributions for pinned work.
- Begin with the three-shot fixture. Construct only the sequence, settings, tracks, placements and source entries the selected render requires. Keep the mapping between stable Cadence identities and temporary FilmCraft IDs local to this view. Distinguish multiple streams or renditions of the same asset. Rebuild the small projection as needed before attempting incremental updates.
- Preserve exact frame and sample coordinates. Convert to FilmCraft ticks at the boundary. Check representability, range endpoints, direction and overflow. For the first trial accept only the documented constant-rate fixture. Report unsupported timing instead of silently rounding a saved edit.
- Resolve the original source and the displayed result separately. A retained composite may replace B’s pixels while B source 500 remains the editorial answer. Apply colour transforms and effects exactly once. A synthetic frame proves request routing only. It cannot establish decoder, effect or colour fidelity.
- Reject late results after switching views, seeking or accepting another edit. Key reuse on effective selected inputs, time, processing and output requirements. A frame from picture 21 at position 84 must never appear when Review A requests position 84.
- Treat gaps, missing media, unsupported operations and unavailable results as distinct outcomes. A visible diagnostic or labelled fallback is appropriate for an incomplete preview. Never silently export missing work or save fallback content over a source selection.

One concrete mismatch to check later is nesting. [FilmCraft’s render guard](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/render/src/lib.rs#L244-L257) uses a maximum depth constant of 8. [Cadence’s reader](../crates/core/project/src/play.rs#L17) uses a limit of 64. Verify how each counts levels. Detect unsupported depth before rendering or use a suitable retained result. Do not reduce the native format’s nesting limit to fit a temporary renderer.

## What to reuse, prototype or defer

| Area | First useful step | Later or deliberately excluded |
|---|---|---|
| Project and storage | Keep Cadence records and checked saves authoritative. Open, inspect and save supported edits even without a decoder. | No FilmCraft format in native saves. A future one-way `.fcproj` importer remains separate. Exclude `.fcmod`. |
| Editing | Port the picture-only tail trim and reuse applicable limit tests. Compare behaviour with both existing implementations. | Add rolling, splitting, linked ripple, copy, delete, tracks, transitions and retiming one operation at a time. Verify departmental scope at each step. |
| Renderer | Try a pinned, isolated FilmCraft CPU path against deterministic numbered frames. If linking the renderer is too costly, compare a small extracted operation with the pinned source and keep the limitation visible. | Reuse proven operations in shared rendering libraries incrementally. Validate GPU equivalence and resource handling as separate rendering tasks. |
| Media and playback | Supply synthetic frames and an optional sample impulse. For a later real-media trial, use a working FilmCraft source if it meets the mapping and accuracy requirements. | Evaluate FFmpeg, camera RAW SDKs, WebCodecs, hardware decode and GPU-resident exchange independently. No codec migration prerequisite for checked saves. |
| Sound and effects | Preserve the audio edit, mix and effects records during the picture trim. Adapt verified mixer and effect paths for the solo workflow. Use retained results where appropriate. | Replace the audio engine in phase 2. Add advanced routing, processors, graphics, colour management and FX progressively. An unfamiliar feature stays unavailable until its behaviour is verified. |
| Cadence-only capabilities | Let the Cadence host handle pinned history, record ownership, offline diagnostics and safe refusal. Keep unbuilt UI flows as clearly labelled prototypes. | Shared writing, approval services, browser editing, live Cadence Link and suite automation can advance independently. Never represent a simulated approval, lock or successful delivery as real. |

For any capability absent from FilmCraft, ask whether the current operation actually needs it. A missing decorative control can stay in the gallery. A missing evaluator may permit a labelled preview. Missing write validation blocks the affected save. Keep prototype state out of durable production records. When a feature first writes real data, apply the [v1 evidence requirements](project-format-v1-scope.md#what-to-deliver-and-when).

## Suggested location and removal plan

Keep FilmCraft-specific glue in a temporary editor-owned module. In the proposed split, use `suite-editor/ports/filmcraft/` if a directory is warranted, following the [FX port pattern](vfx-port.md#incremental-port). The current combined checkout can retain its layout. No scaffold, dependency or repository change is needed for this decision.

- **Editor host** owns Rune bindings, session state, temporary projection, ID mapping, diagnostics and provider selection. Keep the native adapter out of browser builds.
- **Shared core** owns project records, exact time, reusable editing rules and storage checks. Use the planned `crates/core/editing/` boundary when it earns a separate module or crate. Keep the core independent of FilmCraft, Rune and native decoders.
- **Shared media, rendering, audio and providers** take over one verified operation at a time. Keep `crates/interchange/filmcraft/` reserved for external file import. A render adapter is never a project importer.

Track which caller still needs each temporary conversion. Remove a conversion when its replacement passes the same positive and failure cases and the last caller has migrated. Retire the adapter when it has no users. Preserve the comparison fixtures and attribution for reused source.

## First integration exercise

Checks 1–4 cover the first controlled save. Checks 5–6 cover the following CPU preview in phase 1. Phase 2 reuses the same fixture for GPU comparison and audio engine verification. These are proposed checks.

| Check | Evidence to collect |
|---|---|
| 1. Read only | Open [Review A](twelve-frame-change.md#the-review-cut) in both storage modes without a media decoder. Resolve A at frame 84 to source 1084. Verify no read-only browsing claim or project change. |
| 2. Edit without a renderer | Preview and cancel once. Then shorten A by 12 frames, closing only the picture gap. A becomes [0, 84), B [84, 156), C [156, 228). Preserve all placement IDs and B and C source ranges. Create one local undo step. |
| 3. Save and independently reopen | Save picture 21. Keep audio edit 12, mix 7, grade 4, composite 3 and English captions 2. Review A still pins picture 20. Verify both modes with an independent reader. |
| 4. Check source positions and failure paths | In reopened picture 21, frames 83 and 84 resolve to A source 1083 and B source 500. Review A frame 84 still resolves to A source 1084. At 24 fps and 48 kHz, 12 frames equal 24,000 samples. The slam stays at 240,000. Moving it to 216,000 requires explicit reconform. Refuse stale writes, distinguish failed and uncertain saves and preserve unrelated revisions. |
| 5. Request CPU pixels | Send requests from Rune and a headless caller using the same view. Verify the displayed result separately from the underlying source identity. Return to Review A and reject a delayed frame from 21. |
| 6. Verify CPU preview | Compare the two CPU outputs against independently specified numbered frames and pre-display colour patches with stated tolerances. Record the limits of synthetic sources. GPU availability has no bearing on this result. |

Before enabling linked edits in the solo workflow, exercise refusal of a folder ripple missing one required claim. Confirm the same logical operation commits atomically under the single-file writer. Keep this test separate from the picture-only trim.

**Decision requested from Fable.** Identify the smallest command for checks 1–4 and the smallest read-only renderer adapter for checks 5–6. Explain any unavoidable dependency on FilmCraft’s full engine and the cheapest narrower alternative. List what can be reused, prototyped or deferred. Keep the next implementation request limited to one observable result.
