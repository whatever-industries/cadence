# EffectCraft port plan

**First assignment for the VFX developer** — keep EffectCraft working so feature development can continue immediately. A working checkout may need **zero code changes**. Read [AGENTS.md](../AGENTS.md) and the [VFX handoff](../HANDOFF.MD#vfx-developer) at this revision.

## Minimal initial migration

1. **Check what already works.** Start read-only. Identify the active FX checkout, revision, local changes, existing run instructions and any immediate access, license or build blockers. Preserve ongoing work. If approval is missing, request only the specific setup or smoke check needed next. [GitHub setup](github-setup.md) can proceed separately.
2. **Reuse the working tree.** With maintainer approval, use the existing local FX checkout or bring the agreed revision into the authorized `suite-vfx` repository as-is. Keep its Cargo workspace, crate names, paths, lockfile, dependencies including Craft Libs, build scripts, licenses and notices. Preserve egui, media, rendering, GPU paths, effects, animation, expressions, undo and native `.ecproj` saves. Make only approved, reversible fixes to actual blockers.
3. **Run one smoke check after approval.** On one development machine, launch the existing app, open or create a small cleared composition, edit a keyframe, undo and redo, preview, save a copy as `.ecproj` and reopen it. Confirm the edit survived. Reuse a recent verified result for the same working state. Try a short render if convenient.

**Stop migrating here.** Report the revision, run command, observed results, changes and any inherited or untested issues. Once the edit and reopen check passes, continue authorized fixes and features in the existing modules. A developer already working there can carry on while repository access is arranged. If a check fails, isolate the smallest blocker and keep unrelated work moving.

The [target layout](architecture-review.md#repository-layout) can wait. Skip crate moves, adapter scaffolding, a `suite-libs` dependency, Rune translation, codec replacement, `.cadfx` conversion and live links during setup. No full inventory, masked-shot study or UI sketch is required to resume development.

## Reference and scope

**Source review · 18 December 2026.** Use [EffectCraft 0.26.0](https://github.com/storytold/effectcraft/tree/56000ebcb5f65f50213d9120d8b5554f0d43403c) at `56000ebcb5f65f50213d9120d8b5554f0d43403c` for comparison. Never reset active development to match this reference. See the [workspace manifest](https://github.com/storytold/effectcraft/blob/56000ebcb5f65f50213d9120d8b5554f0d43403c/Cargo.toml), [layer map](https://github.com/storytold/effectcraft/blob/56000ebcb5f65f50213d9120d8b5554f0d43403c/docs/architecture.md) and [NOTICE](https://github.com/storytold/effectcraft/blob/56000ebcb5f65f50213d9120d8b5554f0d43403c/NOTICE). The following are candidate boundaries for later moves. No port or performance result is claimed.

| Upstream area | What to trace | Proposed destination |
| --- | --- | --- |
| `ui-egui`, `engine` | Selection, mask handles, keyframe edits, undo, invalidation and viewer refresh | Keep egui working first. Move authoring commands to the FX workspace and replace controls gradually using Rune. Keep window and selection state local. |
| `project`, `keyframe`, `path`, `expr` | Layer order, interpolation, mask coordinates and expression inputs | Evaluate portable operations for `suite-libs/crates/vfx/`. Keep the graph editor and expression authoring in FX. Map scenes to the suite format. |
| `render`, `effects`, `gpu`, `color` | Effect order, matte edges, alpha, color transforms and CPU fallback | Share proven operations through `suite-libs/crates/rendering/` and `crates/gpu/`. Isolate temporary upstream processing in `suite-vfx/crates/effectcraft/`. |
| `media`, `export` | Source time, plate decoding, output coverage and missing dependencies | Use shared playback, cache, FFmpeg and optional RAW providers. FX owns render queue controls and publishing choices. |

## Incremental port

**After development resumes**, consider a move when feature work touches an area and its destination is ready. Capture the behaviour of the working revision before each approved move. Keep egui runnable throughout.

| Decision for each area | Placement |
| --- | --- |
| A self-contained operation is also needed by the editor or headless renderer | Port it directly to the appropriate `suite-libs` module with tests. Examples include interpolation, mask evaluation and portable composition records. |
| A feature controls how an artist works | Put it in `suite-vfx`. Examples include layer selection, graph editing, inspector controls and render queue workflows. Keep toolkit-specific drawing separate from commands. |
| Moving one piece would break a working dependency chain | Preserve that group under `suite-vfx/ports/effectcraft/` with its source layout where useful. Expose a narrow interface through `crates/effectcraft/`. Record the dependency that blocks moving it and the test that will release it. |
| No current workflow needs the feature | Record it as deferred. Preserve information needed to reopen affected shots and warn when evaluation is unavailable. |

**Rules for ongoing work**

1. Build the inventory in `suite-vfx/docs/` one area at a time as moves are proposed. Record upstream path and revision, current owner, intended destination, dependencies, local changes, comparison case and retirement condition. Choose one authoritative implementation per operation.
2. Put new work in its intended home whenever practical. A blocking bug can be fixed in retained code with a regression case. Record that patch so it travels with the eventual move. Avoid a second copy of a shared engine or a permanent stream of features inside the adapter.
3. Change one boundary at a time. For example, keep the existing graph editor while moving interpolation into a shared library. Compare held, eased and subframe values. Only then replace the graph controls. If results differ, retain the working implementation and record which case failed.
4. Keep a single scene writer and undo history. Continue editing and saving `.ecproj` while the original document model owns a shot. Use a separate copy for migration trials. Write `.cadfx` only through the suite format after conversion checks. Preserve originals, report unsupported features and refuse a lossy overwrite.
5. Trial Rune panels independently using recorded inputs or a separate read-only comparison session. Keep egui as the usable default until Rune covers the agreed workflows. Check loading, playback, mask editing, trimming layers, keyframes, shortcuts, undo, reopen and publishing. Avoid requiring both toolkits to draw inside a single window.
6. Switch a workflow only when timing, alpha, color, interaction and recovery checks pass. Keep a reversible route to the last good version for compatible documents. Remove a retained module after its consumers have moved and its behaviour is covered. Track any older shots that still require the earlier runtime.

## Later design work for the first shared workflow

1. **Inventory the affected areas.** For each relevant area record the pinned source path and symbol, dependencies, proposed owner, reuse or rewrite recommendation, evidence and unknowns. Inspect notices for code, assets, fonts, third-party dependencies and branding separately. Keep upstream branding out of the proposed UI.
2. **Trace one interaction.** Sketch a fictional plate, replacement layer and animated feathered mask. Move one mask point at a keyframe. Follow pointer and keyboard input through the edit, undo, invalidation, CPU rendering, GPU processing where supported and export. Call out any step that source inspection cannot establish.
3. **Map the current interface.** Show the project bin, composition viewer, layer timeline, graph editor, properties, effects browser and render queue. Mark which panels stay in egui initially. Sketch one future Rune panel, including focus, cancellation and delayed-preview states. Identify shared controls and any FX-specific gaps.
4. **Deliver a dependency list.** Identify the smallest shared frame, composition, timing and UI interfaces needed for the shot. Give each one an owner and a test case. Report gaps to the shared-library maintainer. Avoid duplicating the editor’s engine or requiring its source checkout.

Return the assessment, sketch, open questions and one proposed implementation step with acceptance checks. Keep observed upstream behaviour separate from proposed Cadence behaviour. No fork, upstream comments, code, build, dependency changes or real media are needed for this pass.

## Comparison shot for later approved moves

Follow the [FX ownership map](architecture-review.md#standalone-effects-application) and [roadmap](../ROADMAP.md#standalone-effects-application). First reproduce the masked shot in the existing egui interface and capture reference frames, settings and dependencies. Repeat after each move. Once suite storage is ready, test `Shot 042.cadfx` and the equivalent `Shot 042_cadfx/` folder, including reopening an unsuffixed valid folder. Verify that project, composition and output identities survive a move.

**Paper exercise.** In the [twelve-frame change](twelve-frame-change.md#editorial-shortens-the-street-shot), picture 21 maps sequence frame 84 to B source frame 500. Publish composite 4 for that shot while Review A keeps composite 3. Record input revisions, range, handles, time mapping, alpha, working color space and render identity. Interrupt publication once. The editor must keep its previous selection until it accepts a complete replacement for that placement. A second operator must be able to play the retained result with FX closed.

Compare mask edges, frame order, color and alpha against the reference before migrating each operation. Report CPU transfers, device copies and unsupported effects. Advance through [rendered, cached, native and live links](../ROADMAP.md#cadence-link) as each path proves correct. Cross-process GPU sharing is optional.
