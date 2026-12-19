# Cadence roadmap

[Overview](README.md) · [Project format](docs/project-format.md) · [Worked example](docs/twelve-frame-change.md)

**Cadence is the suite name.** **Cadence Cut** and **Cadence FX** are working labels for the video editor and standalone effects application. Each app may have its own name later. The editor remains the proposed first release. The [FX developer](docs/vfx-port.md) starts from the GPU-enhanced EffectCraft fork and brings its FilmCraft connector into the first integration work.

**Proposed direction.** Start the FilmCraft fork with three parallel efforts. Translate the interface to Rune using Rune Kit and a [shared design system](docs/architecture-review.md#shared-design-system), develop the project format and build shared CPU/GPU media and rendering libraries. Design all three for desktop and browser use from the start. Prove the desktop edit first, then introduce [Cadence in the browser](#cadence-in-the-browser) for review, approvals and proxy editing.

**Planning and implementation.** Follow [AGENTS.md](AGENTS.md) for routine decisions and architectural approvals. Update this roadmap as work progresses and record the evidence behind changes in the [architecture review](docs/architecture-review.md) or the relevant design document. A checkmark covers only the stated task. Label paper exercises separately from implementation and test results. There are no delivery dates or staffing assumptions.

## What carries over from FilmCraft

FilmCraft 0.21.1 separates [editing, rendering and the desktop interface](https://github.com/storytold/filmcraft/blob/2b73242aa68e6e0dfee1e53066547fbc05d78a3a/docs/architecture.md#1-layers). Its [experimental folder mode](https://github.com/storytold/filmcraft/blob/2b73242aa68e6e0dfee1e53066547fbc05d78a3a/docs/project-files.md#developer-project-folder-converter) stores each sequence as one item and checks a project-wide revision on save. The [sequence](https://github.com/storytold/filmcraft/blob/2b73242aa68e6e0dfee1e53066547fbc05d78a3a/crates/project/src/sequence.rs#L143-L169) holds picture, sound, mixing and captions together. [Undo](https://github.com/storytold/filmcraft/blob/2b73242aa68e6e0dfee1e53066547fbc05d78a3a/crates/engine/src/lib.rs#L1597-L1610) restores a whole project snapshot. These are findings from documentation and source review. The proposed reuse still needs testing.

| Approach | Scope in the fork |
| --- | --- |
| Translate to Rune | Use FilmCraft’s workflows and commands as the reference. Rebuild the panels with [selected Rune Kit components](docs/architecture-review.md#translating-filmcraft-from-egui-to-rune). Leave the egui shell and widgets behind. |
| Keep where practical | Reuse editing algorithms, rendering and export logic that can operate independently of FilmCraft’s interface and project model. |
| Adapt | Route editing tools, commands and automation through shared Cadence transactions. Give playback and export a consistent view of the selected revisions. Keep the same folder-style bin experience in both storage modes. |
| Change the media engine | Use FFmpeg and optional camera RAW decoders on desktop. Use WebCodecs for browser proxies. Both answer the same frame and audio requests. |
| Replace | Use one Cadence model for the single document and modular directory. Offer [one-way FilmCraft import](#shared-project-interchange) later for `.fcproj` only. Exclude `.fcmod` and keep both FilmCraft formats outside native saving. |
| Redesign | Replace the project and bin data model, save tracking, whole-project undo and redo, autosave and recovery. An editor undoing a trim must preserve another operator’s mix. |
| Build gradually | Develop editor effects and audio in stages. Adapt the receiving side of the [FX connector](#cadence-link) alongside the editor. Keep FX authoring separate and support retained renders when live evaluation is unavailable. |

**Connector scope.** Trace one frame through the working fork and FilmCraft immediately. Agree on a preview request using fictional inputs while the editor’s project format is designed. Test the native Rune monitor with that request when ready. Connecting FilmCraft’s editing engine follows the format design. The connector cannot dictate the editor’s project records or require its old UI.

## Shared libraries and editor choices

Start with [four repositories](docs/architecture-review.md#repository-layout). The existing checkout remains combined until the [repository transition](#repository-transition).

| Repository | What lives there |
| --- | --- |
| `suite-libs` | Shared Rust workspace including required Craft Libs crates, shared interchange, frame and link interfaces, GPU, rendering, cache, providers, Rune controls, gallery, MCP server, assets, fixtures and tests |
| `suite-editor` | Desktop, web and CLI hosts, editor panels, commands, workflows, connector consumer, integration tests, packaging and releases |
| `suite-vfx` | Independent enhanced fork, compositor, layer and animation tools, FX connector, initial AEP adapter, native plug-in host, helpers and packaging |
| `suite-docs` | This roadmap, the architecture and project format, design decisions, handoff, production exercises and component research |

Shared paths below are relative to `suite-libs/`. Each application consumes the libraries at a reviewed Git revision and can ship independently.

Follow the [workspace naming convention](docs/architecture-review.md#workspace-naming). Use stable roles in GitHub paths, branches and internal identifiers. For example, keep `suite-editor/apps/desktop/`, `suite-vfx/apps/desktop/` and `suite-libs/crates/ui/widgets/` through a rebrand. Package names below use the proposed `suite-` namespace. Plan any migration of existing packages separately.

- **Project and editing.** Put time, project records, storage, editing and review in `crates/core/`. A headless tool should be able to inspect either storage mode.
- **Media, playback and rendering.** Share source mapping in `crates/media/core/`, playback scheduling in `crates/media/playback/` and the [media cache](docs/architecture-review.md#shared-media-cache) in `crates/media/cache/`. Put the render backends in `crates/rendering/cpu/` and `crates/rendering/gpu/`, and platform decoders in `crates/providers/`. A future audio editor or render worker can use these libraries without starting the desktop editor.
- **GPU infrastructure.** Put [device services](docs/architecture-review.md#gpu-infrastructure) in `crates/gpu/`, hardware codec adapters in `crates/providers/hardware/` and preview scheduling in `crates/media/preview/`. Share common shaders and image operations across applications while each host controls its own editing and delivery decisions.
- **Effects, color and VFX.** Keep compatible frames GPU-resident through the [shared effects pipeline](docs/architecture-review.md#shared-gpu-effects-pipeline). Reuse color transforms and image operations across the suite. Keep grades, composites and their acceptance decisions independently versioned.
- **Cadence Link.** Test the existing connector early alongside [cross-project references](docs/project-format.md#cadence-link-references). Keep [resolution, evaluation and rendering](docs/architecture-review.md#cadence-link) separate. Retain a verified output for offline use even when live preview works.
- **Interface.** Share the design system, controls, workspace, viewer and timeline in `crates/ui/`. Compose editor views in `suite-editor/crates/editor/`. Start with the [Rune gallery and shell](#shared-rune-views-and-desktop-controls).
- **Language.** Start [suite-wide localization](docs/architecture-review.md#suite-wide-localization) with the Rune gallery. Share `crates/core/i18n/` and common catalogs across hosts. Keep editor messages in `suite-editor/assets/locales/`. Add optional spelling dictionaries when caption or transcript editing needs them.
- **Cadence Component Manager.** Share [installation and inventory](docs/architecture-review.md#cadence-component-manager) in `crates/core/components/`, transfers in `crates/core/downloads/` and Rune views in `crates/ui/components/`. Use `assets/manifests/` for release descriptions. Introduce real downloads with [optional transcription](#optional-transcription).
- **Audio.** Add shared audio processing in `crates/audio/` as those workflows arrive.
- **Project interchange.** Share readers, translation to suite models and loss reports in [`crates/interchange/`](docs/architecture-review.md#shared-project-interchange). Keep working FilmCraft and EffectCraft routes usable during the [staged migration](#shared-project-interchange).
- **Suite-wide automation.** Plan for [shared commands](docs/automation.md) from the first Rune panels. Put reusable adapters and workflow execution in `crates/automation/`, the Model Context Protocol (MCP) server in `suite-libs/apps/mcp/` and bundled definitions in `recipes/`. Each application exposes only the operations it can perform for that user.

Target native Rust and WebAssembly (WASM) from the first shared library review. Check [Craft Libs candidates](docs/architecture-review.md#what-to-reuse-from-craft-libs) for desktop-only dependencies. Share Rune views across clients while keeping Rune out of the project and editing libraries. The [browser architecture](docs/architecture-review.md#cadence-in-the-browser) separates portable decisions from local files, network access, codecs and device output.

### Repository transition

Two people can start independently. The setup lead follows the [GitHub setup guide](docs/github-setup.md) to verify the new destination owner and prepare the repository map. The FX developer identifies the working revisions and prepares [one connector example](docs/vfx-port.md#first-joint-check). Repository creation and migration require separate authorization. Preserve the current history and uncommitted Rune work.

1. **Establish the documentation home.** Move the design set together into `suite-docs`. Check relative links and point all three code repositories to the same roadmap and format. Keep build and release instructions beside the code.
2. **Extract the shared workspace.** Move reusable time, settings, design, widgets, workspace controls, common assets and the standalone gallery to `suite-libs`. Check that the gallery and headless libraries work without the editor checkout. Record a known working commit.
3. **Move the editor.** Put the shell and desktop and browser hosts in `suite-editor`. Pin the shared packages to that commit and record the lockfile. Verify a clean checkout without sibling paths. Compare transport, docking, shortcuts and the [picture-only trim](#first-trim-saved-from-rune) as each becomes available. Keep package renaming separate so migration faults are traceable.
4. **Bring FX across in parallel with steps 2 and 3.** Preserve the enhanced fork, egui workflow and matching dependencies. Seed `suite-libs` with the required Craft Libs crates and record the first compatible pins for both sides of the connector. Keep FX independent of the editor checkout.
5. **Prove an independent upgrade.** Follow the [cross-repository workflow](docs/architecture-review.md#changes-across-repositories) for one shared control change. Upgrade one application while the other stays pinned. Check both, including the web editor, and record compatibility and rollback before retiring the old layout.

Defer service and resource repositories until they have independent deployment or publishing needs.

### When to expand the workspace

The [proposed folders](docs/architecture-review.md#repository-layout) reserve places for future work. Use these checks to decide when to introduce [shared libraries and services](docs/architecture-review.md#when-to-add-shared-libraries-and-services). Keep optional features independent of the first offline edit.

| Stage | Work to plan | First check |
| --- | --- | --- |
| 2–3 · Rune and project design | Define settings, background jobs and capability reporting through [in-memory UI examples](HANDOFF.MD#planning-for-optional-features). | Change a personal preference without dirtying the cut. Cancel a job, switch projects and reject a late result. |
| 4 · Ingest and playback | Add media catalog and analysis support alongside proxy jobs. | Rebuild the catalog in the [documentary relink](docs/production-exercises.md#1-a-documentary-relink). Preserve the selected camera, audio channel and sample positions. Recompute only stale waveforms. |
| 4 · Color and VFX | Compare video scopes before and after an output transform. Share tracking when both departments need a motion track. | Compare measurements with a CPU reference. Revise the track and confirm the prior grade and composite still use their selected versions. |
| 4 · Camera and interchange | Assess ARRI and Sony providers independently. Test [shared project import](#shared-project-interchange) and one FCPXML multicam route. | Verify a proxy-only reopen with each provider absent. Inspect the chosen angle, separate sound and time map in a named receiving application. Report losses. |
| 4 · Optional extensions | Trial plug-in discovery with one effect. Assess shared AI inference when transcription or another feature needs a model. | Remove the plug-in or model. Reopen the cut, preserve accepted outputs and identify exactly what cannot be regenerated. |
| 5 · Shared editorial | Compare direct storage with optional collaboration and storage services using the same ownership and recovery rules. | Drop a save reply, transfer ownership and reconnect. Resolve the original operation once and reject stale writes. |
| 6 · Delivery | Assess a separate render service when a second machine needs to process a pinned job. | Interrupt a render, then retry after the cut advances. Verify the worker used the original snapshot and only complete outputs are eligible for publication. |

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

- [ ] After the current remediation work, run the [project model completeness review](docs/project-model-completeness.md) before engine integration. Identify what must survive the first edit, what can be added compatibly later and what belongs to a session. Keep outstanding storage and approval decisions visible.
- [ ] Trace a trim, a fader ride and a linked ripple through FilmCraft on paper. Identify which commands, views and background jobs assume a whole project. Record what can be reused, what needs adapting and which features can wait.
- [ ] For each egui panel, map menus, shortcuts, gestures, focus and disabled states to shared commands or local view actions. Identify the Rune Kit controls to reuse, adapt or replace.
- [ ] Trace the [same trim](docs/automation.md#paper-comparison) through Rune and a headless request on paper. Specify stable command names, typed inputs, permission scopes, preview results, cancellation and [interrupted saves](docs/project-format.md#automated-changes).
- [ ] Describe what the Rune timeline displays, which command a trim sends and how the project reports changed revisions or a refused edit. Keep selection, focus and playhead position local.
- [ ] Trace one frame from a saved revision through decode, compositing, display and export. Identify which timing and color decisions must survive a handoff and which device choices are local.
- [ ] Map [shared color and VFX operations](docs/architecture-review.md#what-color-and-vfx-share) using shot B. Trace a published matte into a grade and a composite. Identify who can change it, which results need recalculating and what remains playable with the VFX application absent.
- [ ] Trace the same trim on a web proxy and its camera original. Specify the source mapping, what a reviewer can see and which [review evidence](docs/project-format.md#proxy-edits-and-review-evidence) survives a newer cut.
- [ ] Review each proposed Craft Libs dependency or extraction for required features, transitive dependencies, tests, licensing and maintenance. Check exact time against the [documentary exercise](docs/production-exercises.md#1-a-documentary-relink).
- [ ] Compare [Rust-first component candidates](docs/component-review.md) with the FilmCraft baseline. Start with mixer timing, resampling, loudness and EXR interchange. Decide the GPL version and distribution model before selecting copyleft dependencies or proprietary runtimes.
- [ ] Trace the [Cadence Link paper check](docs/project-format.md#cadence-link-references) through both storage modes. Include missing inputs, a circular link and two uses of the same composition.
- [ ] Specify how a [RAW development choice](docs/project-format.md#camera-raw-and-proxies) survives proxy editing, a changed sidecar, an unavailable decoder and restoration on another workstation.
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
- [ ] Inventory the editor and FX forks’ importer revisions, dependencies, tests and notices against the [Craft Libs selection](docs/architecture-review.md#interchange-sources-and-migration). Capture one cleared Premiere sequence and one After Effects composition, with expected timing, editable properties and known omissions. This can run alongside the first FX connector trial.

**Exit check.** An independent reader can reconstruct the example timelines, identify unsupported edits and explain what each save may change without consulting Cadence internals.

**Useful stopping point.** A reviewable draft specification and acceptance examples. Choose licensing and a contribution policy before soliciting implementations.

## 3. Develop Rune, the project format and CPU/GPU rendering in parallel

**First implementation work.** Use the same [three-shot cut](docs/twelve-frame-change.md#the-review-cut) for all three efforts. Check the interface in memory, the format with an independent reader and the renderer with known frames and audio samples.

### Shared Rune views and desktop controls

Use the [starter workspace](docs/architecture-review.md#first-rune-workspace) and [Claude handoff](HANDOFF.MD#starter-workspace) for the [egui to Rune translation](docs/architecture-review.md#translating-filmcraft-from-egui-to-rune). Check each shared component on native and WASM targets as it is introduced.

- [ ] **Design system and gallery.** Start with `suite-libs/apps/gallery/`, `suite-design` and `suite-widgets`. Use shared fonts and icons, fictional examples from `fixtures/ui/` and exact timecode from `suite-time`. Check keyboard focus, disabled, offline and read-only states without opening a project or loading a decoder. Exercise the same controls in `suite-editor/apps/web/` under WASM.
- [ ] **Branding check.** Change the suite and application display names in a gallery example. Confirm that paths, commands, saved layouts, component lookups and project associations remain valid.
- [ ] **Interface language.** Trial [Fluent catalogs with Craft’s shared layout](docs/architecture-review.md#suite-wide-localization) in the [transport example](HANDOFF.MD#language-in-the-gallery) on desktop and WASM. Check expanded labels, plurals, right-to-left text, accessible names and a missing translation. Verify the same action, focus and timecode survive a language change.
- [ ] **Preferences and shortcuts.** Test conflicting bindings in a text field and timeline. Recover a damaged preference file without losing unrelated profiles or changing the project. Reuse the [Craft Libs test cases](docs/architecture-review.md#what-to-reuse-from-craft-libs) where practical.
- [ ] **Component Manager.** Map [Settings and contextual prompts](HANDOFF.MD#component-manager-in-rune) with fictional data. Show a speech model, a dictionary and a vendor-managed decoder. Follow a queued transfer from its prompt to Settings and back without losing focus or creating a second job. Check the browser’s restricted actions without network access.
- [ ] **Command bindings.** Follow the [Rune handoff](HANDOFF.MD#commands-from-day-one). Give a menu, shortcut, palette entry and gesture the same action and availability rules. Use in-memory responses to show a preview, rejection and cancellation. Keep the gallery and web checks independent of an MCP server.
- [ ] **Workspace.** Build reusable Rune Kit docking, tabs, menus and split panes in `suite-workspace`. Compose them in `suite-editor` and host the shell in `suite-editor/apps/desktop/`. Let people [pull a panel out by its tab bar](docs/interface-style.md#panels-and-windows) and dock it again. Check resizing, focus and layout restoration. The [first Cadence Cut window](docs/editor-window.md) does this on macOS with a sample cut. Keep native windows, file dialogs and platform shortcuts in the host.
- [ ] **Project panel.** Use trees and tables in `suite-editor` to browse, search and rename in-memory items by identity. Verify browsing never claims a bin.
- [ ] **Thumbnails and filmstrips.** Exercise [virtualized bins, hover scrubbing and timeline zoom](HANDOFF.MD#thumbnails-and-filmstrips-in-rune) with fictional previews on native and WASM. Deliver images out of order while scrolling and changing revisions. Check stable selection, focus and layout. Sketch **Settings → Media Cache** without requiring a decoder or disk cache.
- [ ] **Monitors and transport.** Introduce `suite-viewer` for source, record and comparison views. Start with sample frames. Connect the monitors to shared `suite-playback` for scheduling and cached frames when the media path is ready.
- [ ] **Timeline.** Introduce `suite-timeline` for reusable Rune Kit interactions. Bind keyboard and pointer trims to the same command in the editor panel. Check preview, cancellation and rejection on the in-memory cut before [saving the first trim](#first-trim-saved-from-rune).
- [ ] **Templates.** Settle Cadence’s [own look](docs/interface-style.md) first. Then let people pick a template that looks more like Resolve, Premiere, Avid, CapCut or Final Cut. Answer the [open questions](docs/interface-style.md#templates) before building one.

**Interface check.** On desktop and in the browser, the same action must select the same placement and range. A rejected edit must leave the cut and undo history unchanged. Verify accurate drop-frame display and subframe audio placement independently of the widget’s frame grid.

### Cadence project format

- [ ] Exercise both storage modes with one writer first. Keep the single document limited to one active writer. Preserve external department handoffs without requiring a shared service.
- [ ] Use the shared project libraries to inspect a snapshot without the editor, FFmpeg or camera SDKs. Compare its records, missing dependencies and timing with the specification examples.
- [ ] Run the same snapshot, trim, undo and stale-write examples in native Rust and WASM. Compare source identities, exact ranges, sample offsets and proposed changes. Keep filesystem locks and durable commits in the storage host.
- [ ] Test opening a small cut without loading unrelated timelines or decoding every media file.
- [ ] Save a trim to a single file and to a modular project. Inspect what was read, written and retained as history.
- [ ] Convert both ways into new destinations. Reopen independently and compare identities, edits, dependencies, revision coverage and media references.
- [ ] Interrupt each publication step, exhaust free space and damage an index. Recover the last complete state or explain exactly what is unavailable.
- [ ] Measure cold and warm opens, peak memory, ordinary edit latency, undo, recovery time and storage growth across long histories.

### Shared CPU/GPU media and rendering

Start with the portable frame contract and measurements. Prove one accelerated path before splitting out more backends.

- [ ] Trace the fork’s [existing connector](docs/vfx-port.md#first-joint-check) before choosing a new GPU transport. Record devices, process boundaries, copies, synchronization and fallback. Test the existing cache and EXR reader against one shared shot before commissioning replacements.

- [ ] Implement the [shared frame and audio requests](docs/architecture-review.md#shared-cpugpu-media-and-rendering) independently of Rune and project storage. Use a small FFmpeg source and a CPU reference render to check frame selection, audio timing and color.
- [ ] Share numbered frames, known color patches and sample impulses between decoder and renderer checks. Move repeated fixture preparation to `tools/media-testkit/`. Record unavailable providers as untested.
- [ ] Exercise the [frame contract](docs/architecture-review.md#gpu-infrastructure) on Apple silicon, Windows and Linux as hardware becomes available. Check integrated and discrete adapters, mismatched devices, alpha, range and HDR precision. Require safe reuse after the last reader releases a surface.
- [ ] Request the same cut boundary through a WebCodecs proxy and the desktop decoder. Check the selected frames and sample map, including a seek that supersedes an earlier request.
- [ ] Exercise one [GPU effects path](docs/architecture-review.md#shared-gpu-effects-pipeline) from FFmpeg hardware decode through color conversion, scaling and a masked blend to the Rune monitor and a hardware encoder where available. Report decode, processing, display and encode capabilities separately.
- [ ] Aim for zero full-frame CPU readbacks on the compatible display path. Compare direct surface import, a GPU copy and a forced CPU round trip. Record bytes transferred, waits, peak CPU and GPU memory, frame time and missed deadlines. Explain any required transfers.
- [ ] Compare a supported FFmpeg GPU filter with the Cadence operation using the same decoded inputs. Check edge pixels, alpha and color before and after the output transform. Keep playback and headless export on the same operation order.
- [ ] Compare accelerated output with the CPU reference using stated tolerances. Disable acceleration and interrupt a GPU job. Verify safe recovery from the same inputs or an explicit failure when no equivalent path exists.
- [ ] Stress the shared memory budget with decode, thumbnails, effects and export active. Check reservation failures, safe eviction and recovery of interactive playback after export. Verify exact frame order and full output quality.
- [ ] Run the [1080p interaction benchmark](docs/architecture-review.md#preview-scheduling-and-measurement) with 5–10 tracks or layers. Exercise [late frames in Rune](HANDOFF.MD#responsive-preview-in-rune), manual and Auto resolution, paused quality and repeated seeks. Report heavy 4K work separately. Enable an accelerated route by default only after repeatable correctness, stability and performance checks.

### First trim saved from Rune

- [ ] Starting from Review A, shorten shot A by twelve frames in picture only and close the picture gap. Save and reopen the cut in each storage mode. Use an independent reader to verify picture 21, audio edit 12 and mix 7. Review A must still resolve to picture 20.
- [ ] Request frames 83 and 84 from the Rune monitor and a headless renderer on picture 21. Compare source identities and color before display transforms on the CPU and GPU paths. Switch back to Review A to check for stale cached frames.

**Exit check.** In picture 21, frames 83 and 84 show A source frame 1083 and B source frame 500. In Review A, frame 84 still shows A source frame 1084. Both storage modes agree. The slam stays at sample 240,000 in audio edit 12. A failed save never reports success or silently loses an unrelated edit. Publish the fixtures, hardware, methodology and results before proposing performance guarantees.

## 4. Prove one editor’s workflow

**Future experiment.** Extend the first Rune edit into an offline workflow with real media in both storage modes.

### Media and playback

- [ ] Extend the [FFmpeg trials](docs/architecture-review.md#ffmpeg-and-playback) to representative editorial media. Check probing, seeking, audio channel order, sample accuracy and export. Compare software and hardware paths where available.
- [ ] Exercise playback, scopes and export together under memory pressure. Check frame pacing and audio sync, and account for transfers between devices.
- [ ] Check [Rune playback and interaction](docs/architecture-review.md#desktop-interface) under sustained load on each target desktop platform.
- [ ] Generate proxies in the background. Verify their source identities, frame maps and baked transforms before making them available to the editor.
- [ ] Test [Avid MediaFiles and multi-file clips](docs/architecture-review.md#avid-mediafiles-and-multi-file-clips) through the shared media catalog. Keep one picture and separate mono sound components aligned through a partial disconnect, a move, conflicting identifiers and an index rebuild. Check channel 3 at the original sample offset.

### Shared media cache

1. **Source thumbnails first.** Connect `suite-cache` to the first decoded frames. Generate posters in the background during import. Prioritize visible items and combine identical requests. Reopen the same source in a second project and check reuse. In the [documentary relink](docs/production-exercises.md#1-a-documentary-relink), keep the two files named C0001 distinct.
2. **Filmstrips and waveforms.** Zoom, trim and switch angles during playback. Fetch only missing samples. Change a grade and check that only dependent rendered previews change. Change RAW interpretation and check affected source previews too. Verify that switching picture angles reuses peaks from the unchanged microphone channel. Repeat the [frame 84 check](HANDOFF.MD#thumbnails-and-filmstrips-in-rune) with a warm cache.
3. **Limits and recovery.** Compare cold and warm time to first visible image, cache hit rate, peak GPU memory, RAM, disk use and missed playback deadlines. Interrupt a write, disconnect media, remove the cache drive and clear one category. Reopen the cut and verify retained proxies, accepted transcripts, both reviews and installed components survive cleanup.

### Cadence Component Manager

Start with a single optional Whisper release. The first offline edit must remain possible without downloading anything.

1. **Install and reuse.** Connect the [shared download manager](docs/architecture-review.md#cadence-component-manager) to background jobs. Show source, terms, size, storage and compatibility. Verify a download and an offline import. Open an existing installation from a second host without transferring it again.
2. **Interrupt and recover.** Exercise pause, retry, bandwidth limits, insufficient space, external drive removal and a failed integrity check. Request the same dictionary from two hosts, close the owner and recover one verified installation. Test a failed update, rollback and removal while a release is in use.
3. **Expand by capability.** Reuse the inventory for optional language packs and [camera providers](#camera-support). Check the vendor handoff separately from a direct install. Reopen a pinned review with a dependency missing and confirm the operator sees the exact version needed and available fallback.

### Optional transcription

- [ ] Start [local Whisper transcription](docs/architecture-review.md#local-transcription-and-word-alignment) on roll 17, channel 3 through **Download and Transcribe**. Change the selection during transfer and verify the original target stays fixed. Cancel a second request and confirm it launches no transcription.
- [ ] [Compare Parakeet and optional Qwen alignment](docs/component-review.md#speech-models-and-timing). Correct a word during alignment and ensure the late result cannot replace it. Check unsupported languages and a clip longer than five minutes.
- [ ] Remove the models. Reopen the accepted transcript on another workstation and later in the browser. Confirm the same word still locates the same source samples after a camera switch.

### First offline edit

- [ ] Extend the Rune project controls to cover New, Open, Save, Save Bin and recovery. Browse bins without claiming them for writing. Keep open tabs, playheads and private crash drafts local.
- [ ] Check [Cadence Cut project naming](docs/project-format.md#naming-and-opening-projects). Create `Reel 03.cadcut` and a default `Reel 03_cadcut/` folder. Disable the suffix for new folders and reopen the existing folder. Rename it to `Reel 03/` while closed, enable the preference again and verify that selecting the folder opens the same project. Reject an ordinary folder bearing only the suffix.
- [ ] Import picture and separate sound, organize multiple sequences in bins and cut with the source and record monitors. Trim, undo, redo, save, close and reopen.
- [ ] Sync sound with sample-accurate placement, edit a clip fade and play back the cut. Save gain and pan separately from the audio edit.
- [ ] Play and export the same selected revisions. Verify source ranges, frame timing, audio sample positions and sync after reopening.
- [ ] Switch between proxies and originals, move the project between systems and resolve missing media without relying on filenames alone.
- [ ] Restore a bin and an earlier cut as separate copies. Interrupt an autosave and recover the private draft. Verify open timelines and unrelated work survive.

**Useful stopping point.** One editor can cut, recover and export a sequence in either storage mode.

### Shared project interchange

**Planned destinations.** Under `suite-libs/crates/interchange/`, start with `core/` for source identities, proposed changes and diagnostics. Add `editorial/` for shared sequence mapping. Keep composition translation independent of the timeline using `crates/vfx/composition/`. The [folder map](docs/architecture-review.md#repository-layout) names future modules. Add each with a real consumer and fixtures.

- [ ] **Establish a baseline.** Keep the working FX importer in the fork. Use FilmCraft’s importer as a reference for the editor. Capture results before moving code. Agree on an item-by-item report for editable, approximated, rendered, omitted and blocked material. Preview must leave the project untouched.
- [ ] **Prove two independent imports.** Adapt `craft-prproj` in `premiere/` and `craft-aep` in `after-effects/`. Reuse the existing reader if already present. Move supported sequences and layer mappings into shared libraries as each target model becomes available. Compare with the baseline before switching each host.
- [ ] **Connect the two.** Once [Cadence Link](#cadence-link) can pin a composition, test a Premiere sequence referencing an AEP shot. Confirm the chosen output, frame mapping, handles, independent sound and retained render. Repeat with FX closed and with a missing or ambiguous composition.
- [ ] **Import FilmCraft projects.** Add `filmcraft/` when the target records are ready. Read supported `.fcproj` versions into a preview, report omissions, remap identities and apply accepted items as one undoable import. Reopen the native result independently. Exclude `.fcmod` and FilmCraft export.
- [ ] **Expand by workflow.** Select `craft-timeline` and `craft-xml` routines for a `final-cut-pro/` FCPXML multicam trial, keeping FCP7 XML separate. Follow with `otio/` and `edl/`. Evaluate `craft-aaf` for `aaf/` and `omf/`, `craft-captions` for `captions/` and `craft-avid-media-composer` for read-only AVB bins in `avid-media-composer/`.
- [ ] **Assess native formats independently.** Investigate `resolve/` for DRP and DRT, `fusion/` for compositions and `avid-pro-tools/` for PTX. Compare native access with exported interchange files. Report Resolve editing, Fusion, color and Fairlight fidelity separately. These feasibility studies can proceed in parallel.

**Exit check per route.** A second operator can see the proposed changes and losses, cancel safely, then import and reopen the result in both storage modes. Compare exact frames, sound samples, source identities, editable properties and missing inputs against the fixture. Verify the old route remains recoverable before retiring duplicate logic. Test export separately in a named receiver before claiming a round trip.

### Automation and recipes

After the first offline edit, introduce [suite-wide automation](docs/architecture-review.md#suite-wide-automation) in steps. Desktop editing remains usable without a server.

1. **Inspect.** Use the independent reader and `suite-automation` to expose a pinned snapshot through the CLI and a local, read-only [MCP server](docs/mcp.md). Compare bin membership and exact source ranges with the editor. Verify no write claim and no access outside the authorized project.
2. **Preview and edit.** Once transactions and undo work, compare a headless picture-only trim with Rune. Check a stale preview, an unauthorized edit, a blocked linked ripple and a lost save reply. Verify one accepted edit, one undo step and at most one committed revision for the same save request.
3. **Run recipes.** Start with [offline media inspection](docs/recipes.md#two-kinds-of-recipe) from the palette, CLI and MCP. Compare results without an AI model. Then try assisted review preparation. Check version tracking, cancellation, partial results and separate publication and approval decisions.
4. **Expand when needed.** Consider batch workers, scripting and remote access after the local cases pass. Resolve authentication, session selection and recovery before opening remote writes.

### Camera support

Expand camera support after the first offline edit. Shared editorial can proceed independently.

- [ ] Exercise the [Component Manager’s camera workflow](docs/architecture-review.md#optional-camera-components) with RED as the first case. Test vendor handoff, an authorized direct download where available, offline discovery, failed verification, rollback and proxy-only editing. Confirm redistribution and integration rights before shipping any runtime.

- [ ] Start with CinemaDNG, ProRes RAW and Blackmagic RAW. Compare frames, metadata and color against reference outputs. Test editing with only proxies and restoring the originals on another machine.
- [ ] Repeat the effects trial with an accelerated camera RAW SDK, starting with Blackmagic RAW. Check which development steps are baked in and whether the renderer can import its output directly. Measure any required transfer. Repeat with the SDK unavailable and with a different provider version.
- [ ] Evaluate REDline and ARRI Reference Tool CMD for batch work before native RED and ARRI playback. Investigate Sony, Canon and Nikon separately. Record [capabilities and distribution terms](docs/architecture-review.md#camera-raw-support) per component and platform.

### Independent department work on one workstation

- [ ] **Specialist panels.** Extend the shared controls to the inspector, mixer, effects, color and caption panels. Check that scrubbing a value and typing it yield the same edit, and that one completed drag creates one undo step.
- [ ] Add bus routing, EQ and fader automation. Ride the dialogue bus, then move a clip. Verify independent audio-edit and mix histories, undo and restoration in both modes.
- [ ] Test a picture-only trim and a linked ripple. Interrupt the linked save and verify that picture and audio move together or both stay put.
- [ ] Start with a basic color adjustment and an external composite. Save each independently. Accept a replacement render for one use of a shot and reopen the earlier review with its original inputs.
- [ ] Apply the same versioned mask to a correction and a composite. Change the grade alone, then publish a new mask. Verify that only dependent results change after acceptance and [both reviews remain reconstructible](docs/project-format.md#effects-and-render-dependencies).
- [ ] Open a cut with an unsupported effect. Preserve it through an unrelated trim and refuse edits that would invalidate it.
- [ ] Add a timed caption track. Follow the door slam in the [twelve-frame exercise](docs/twelve-frame-change.md#what-each-department-sees) and check that accepting the picture and sound changes shifts the cue only once.
- [ ] Open the same review in two interface languages. Check [caption language and revision](docs/project-format.md#preferences-jobs-and-derived-results) with and without the matching dictionary. Accepting a spelling correction should advance only the edited track.
- [ ] Test a handoff through another application, including explicit reporting of anything it cannot represent.

**Exit check.** A second operator can reopen the saved revisions and reconstruct [Review A and Review B](docs/twelve-frame-change.md#assemble-the-next-review) without the first editor’s undo history. A full effects library, native compositor and advanced audio processing can grow independently of the collaboration trials.

### Standalone effects application

**Starts alongside editor planning.** The [FX lead](HANDOFF.MD#vfx-developer) chooses the working revision of the GPU-enhanced EffectCraft fork. After authorized import, maintain it independently. Preserve history and notices. There is no ongoing upstream synchronization or compatibility requirement. The following are planned checks. The fork’s capabilities are developer-reported.

1. **Preserve the working app.** Record the [matching revisions](docs/vfx-port.md#reference-and-scope), build features and permitted components. Keep egui, the scene reader, cache, EXR support, AEP import, plug-in handling and helper bridges available as development continues.
2. **Trace one shared shot.** Compare a masked EXR composite in FX and FilmCraft. Give the editor lead the frame request, expected result and an explanation of how the GPU resource reaches the consumer. Test the Rune route separately.
3. **Share proven operations.** Follow the [incremental port](docs/vfx-port.md#incremental-port). Move GPU, cache, EXR and rendering work to shared owners where practical. Integrate FFmpeg and optional camera RAW providers incrementally. Test a failed helper, unavailable effect and missing provider. Migrate [AEP translation](#shared-project-interchange) independently of the UI and renderer.
4. **Evolve authoring and storage independently.** Trial Rune panels against the same commands. Test scene conversion on copies. Compare authoring, timing, save, reopen and publication before switching each default.

**Project naming check.** Repeat the [Cut naming checks](docs/project-format.md#naming-and-opening-projects) in Cadence FX with `Shot 042.cadfx`, the default folder `Shot 042_cadfx/` and the unsuffixed folder `Shot 042/`. Verify that both folder names open under either preference and that an ordinary folder ending in `_cadfx` is rejected.

**Exit check.** A second operator can reopen the cut without the VFX app, inspect the accepted composite and play it from retained media. An interrupted replacement leaves the accepted version usable. Report missing source-level editing or regeneration separately.

### Cadence Link

**First integration.** Start the [connector comparison](docs/vfx-port.md#first-joint-check) during format design and exercise the [Rune interaction](HANDOFF.MD#cadence-link-in-rune) with a known frame. Seek, supersede a request and disconnect mid-frame. Record which paths actually work. The first Cut release must still open and play retained results without FX.

**Production checks.** These six capabilities can progress in parallel. Early live preview does not establish native evaluation with FX closed or authorize replacing a published result.

1. **References.** Resolve a composition by identity across renames and both storage modes. Reject a cycle before changing the timeline.
2. **Rendered links.** Import a published output, send selected clips to FX and reopen the source composition. Test reversible replacement, a missing FX installation and acceptance for one placement.
3. **Cached links.** Generate frames in the background. Cancel a seek and invalidate changed ranges, including temporal neighbours. Verify no stale frames reach the monitor.
4. **Native evaluation.** With FX closed, evaluate a supported composition in Cut and a headless export. Compare both with the FX reference for timing, color and alpha. Exercise an unsupported effect and a missing provider.
5. **Live updates.** Connect an FX session. Test live, saved, published and pinned policies independently of playback mode. Drop the session mid-edit, reconnect and reject late frames. Preserve the accepted cut and earlier reviews.
6. **Distributed rendering.** Give a worker frozen inputs and a browser a mapped proxy. Reopen after another FX save and verify the worker, browser and desktop still identify the requested revision.

**Transport choice.** If the connector already uses [same-machine GPU sharing](docs/architecture-review.md#cadence-link), measure it from the first comparison. Introduce a new transport only for a demonstrated need. Compare with local evaluation and a retained render as they become available. Seek repeatedly, export twice and return to the paused frame. Measure reply delay, synchronization, copies and presentation separately.

### Cadence in the browser

**Future browser milestones.** Start after the first desktop offline edit. Use the shared Rune views and Rust libraries compiled to WASM. Keep camera-original finishing on desktop.

Check the [Component Manager](#cadence-component-manager) with one browser-compatible language pack. Report quota limits and recovery after browser storage is cleared. Keep English available offline and offer proxies for native camera providers.

Repeat the [media cache trials](#shared-media-cache) with mapped proxy frames. Evict browser previews while offline, show unavailable samples and rebuild on reconnect without changing edits or review anchors.

1. **Inspect and play.** Open a published snapshot, browse bins without a write claim and seek through indexed proxies with WebCodecs. Report unsupported media and offer a compatible review movie when available.
2. **Review and approve.** Attach comments and annotations to exact frames. Let an authorized reviewer approve Review B for timing. Publish picture 22 and confirm the approval still names picture 21 and the movie reviewed.
3. **Log and caption.** Save metadata and timed text within the operator’s permitted scope. Check that revising a caption preserves the sound anchor and unrelated revisions.
4. **Edit proxies.** Start with one writer on a modular project. Cut, trim, undo, save and reopen against originals on desktop. Test linked sound and multitrack playback under network stalls before expanding concurrent editing.

**Exit check.** A desktop operator can reconstruct the browser cut from the same saved revisions without an interchange export. Switching representations preserves the selected source channels, samples and frame ranges. A missing original blocks an original-quality delivery while the approved review stays playable.

## 5. Prove shared editorial

**Future experiment.** Test shared writes on two physical machines with one modular project. Enable independent writes only on storage where coordination has been demonstrated. Expand to five concurrent operators once the safety checks pass.

### Two-person checks

- [ ] Pair a browser picture editor with a desktop mixer under one commit authority. Drop the browser connection after Save, transfer ownership and reconnect. Resolve the first save exactly once, reject stale writes and preserve the mix and any unsent draft.
- [ ] Compare direct shared storage and a local coordinator against [the same failure cases](docs/production-exercises.md#3-a-save-that-might-have-succeeded). Check stale ownership even when the base revision is unchanged.
- [ ] Save different bins simultaneously and compete for the same bin. Verify read-only browsing, ownership transfer and stale-writer refusal.
- [ ] Move an item between bins during a concurrent edit. Interrupt the connection during publication, reconnect and retry.
- [ ] Test sleep, network partitions, renamed paths, case differences and delayed directory listings across macOS, Windows and Linux.
- [ ] Record which storage environments meet the safety requirements. Offer a safe fallback when the guarantees are unavailable.
- [ ] Trim picture while a mixer rides dialogue on the same sequence. Save in either order, then undo the trim and save again. Reopen independently and verify that the mixer’s pass and its original inputs survive.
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
- [ ] Archive the production and restore it on another machine. Identify missing media, fonts, plug-ins, decoder versions and RAW settings. Report whether the approved reference plays and whether the original render can be regenerated.
- [ ] For a [supported interchange route](#shared-project-interchange), record sender, adapter and receiver versions and settings. Have the recipient compare the delivered material with the reference and loss report, including any flattened effects or changes to timing.

**Exit check.** A second operator can reconstruct an approved delivery, identify its exact inputs and explain any difference in the result. Distinguish a reproducible edit from a bit-identical render.

## Decisions worth deferring

Keep FFmpeg and camera SDKs replaceable behind provider interfaces. Consider replacing an individual stage only when measured performance, fidelity, platform coverage or maintenance justifies it. Require reference comparisons and a plan for reopening older projects before switching defaults.

Keep the format independent of the editor, implementation language and media libraries. The physical encoding, interchange priorities and need for a coordinator remain open. Decide whether to introduce a package registry after testing pinned Git revisions across applications.
