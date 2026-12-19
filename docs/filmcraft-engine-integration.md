# Connecting Cadence projects to FilmCraft’s editing and rendering code

**Design handoff for Fable** · Cadence `1b21acd` · [Proposed v1 scope](project-format-v1-scope.md) · [Roadmap](../ROADMAP.md#what-carries-over-from-filmcraft) · [Library boundaries](architecture-review.md#library-boundaries)

**Recommendation.** Start by making one picture-only trim work on real Cadence records. Separately, give FilmCraft’s renderer a temporary, read-only view of the selected cut. Prove that both paths agree about the source frame before expanding either. Keep Cadence as the only editable project and the only source of saved history.

This is a proposal based on source inspection. No connection, prototype, dependency change or test run is claimed. The [existing integration hold](project-format-remediation.md#why-the-editor-still-cant-safely-save) remains in effect. The steps below describe future work after maintainer approval. No repository split or change to the FX application is required.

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
| Sound and effects | Preserve the existing audio edit, mix and effects records unchanged. Use retained results when the fixture requires them. | Add routing, processors, graphics, colour management and FX capability progressively. An unfamiliar feature stays unavailable until its behaviour is verified. |
| Cadence-only capabilities | Let the Cadence host handle pinned history, record ownership, offline diagnostics and safe refusal. Keep unbuilt UI flows as clearly labelled prototypes. | Shared writing, approval services, browser editing, live Cadence Link and suite automation can advance independently. Never represent a simulated approval, lock or successful delivery as real. |

For any capability absent from FilmCraft, ask whether the current operation actually needs it. A missing decorative control can stay in the gallery. A missing evaluator may permit a labelled preview. Missing write validation blocks the affected save. Keep prototype state out of durable production records. When a feature first writes real data, apply the [v1 evidence requirements](project-format-v1-scope.md#what-to-deliver-and-when).

## Suggested location and removal plan

Keep FilmCraft-specific glue in a temporary editor-owned module. In the proposed split, use `suite-editor/ports/filmcraft/` if a directory is warranted, following the [FX port pattern](vfx-port.md#incremental-port). The current combined checkout can retain its layout. No scaffold, dependency or repository change is needed for this decision.

- **Editor host** owns Rune bindings, session state, temporary projection, ID mapping, diagnostics and provider selection. Keep the native adapter out of browser builds.
- **Shared core** owns project records, exact time, reusable editing rules and storage checks. Use the planned `crates/core/editing/` boundary when it earns a separate module or crate. Keep the core independent of FilmCraft, Rune and native decoders.
- **Shared media, rendering, audio and providers** take over one verified operation at a time. Keep `crates/interchange/filmcraft/` reserved for external file import. A render adapter is never a project importer.

Track which caller still needs each temporary conversion. Remove a conversion when its replacement passes the same positive and failure cases and the last caller has migrated. Retire the adapter when it has no users. Preserve the comparison fixtures and attribution for reused source.

## First integration exercise

These are proposed checks. The [roadmap milestone](../ROADMAP.md#first-trim-saved-from-rune) includes the renderer comparison. Separate the checks so a decoder or GPU issue can be diagnosed without obscuring a save failure.

| Check | Evidence to collect |
|---|---|
| 1. Read only | Open [Review A](twelve-frame-change.md#the-review-cut) in both storage modes without a media decoder. Resolve A at frame 84 to source 1084. Verify no read-only browsing claim or project change. |
| 2. Edit without a renderer | Preview and cancel once. Then shorten A by 12 frames, closing only the picture gap. A becomes [0, 84), B [84, 156), C [156, 228). Preserve all placement IDs and B and C source ranges. Create one local undo step. |
| 3. Save and independently reopen | Save picture 21. Keep audio edit 12, mix 7, grade 4, composite 3 and English captions 2. Review A still pins picture 20. Verify both modes with an independent reader. |
| 4. Check time and failure paths | At 24 fps and 48 kHz, 12 frames equal 24,000 samples. The slam remains at 240,000. Moving it to 216,000 requires later explicit reconform. Refuse a stale edit and a linked ripple missing one claim. Preserve unrelated work and exercise the uncertain-save path. |
| 5. Request the pixels | Send requests from Rune and a headless caller using the same view. In picture 21, frames 83 and 84 resolve to A source 1083 and B source 500. Verify the selected result separately. Return to Review A and reject a delayed frame from 21. |
| 6. Finish the rendering milestone | Compare expected source IDs and pre-display colour on CPU and GPU using independently specified reference frames and tolerances. Record missing paths as unverified. A synthetic-only or CPU-only pass does not complete this milestone. |

**Decision requested from Fable.** Confirm the smallest command and projection that can perform this exercise on the actual checkout. Identify any unavoidable dependency on FilmCraft’s full engine and the cheapest narrower alternative. Separate format blockers from editing, rendering, provider and future suite work. Report which steps could use a fixture, which need the real engine and which require explicit approval. Keep the next implementation request limited to one observable result.
