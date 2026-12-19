# Suite handoff — repository setup, editor and VFX

| Assignment | Start here | First deliverable |
| --- | --- | --- |
| GitHub setup | [Repository setup lead](#repository-setup-lead) | Verified destination owner, four proposed URLs, visibility and access plan |
| Standalone FX | [VFX developer](#vfx-developer) | Working fork and connector revisions, one reference shot and a frame request for the editor |
| Editor | [Editor developer](#editor-developer) | Current Rune progress, next scoped change and verification results for implementation work |
| Shared interchange | [Importer migration](#importer-migration) | Source revisions, one cleared fixture, expected results and the first portable mapping to extract |

## Repository setup lead

Follow the [GitHub setup guide](docs/github-setup.md). Use the planning checkout as a read-only source. Confirm the separate destination owner, visibility and permissions with the operator before making changes. Hand off the verified repository map, source revisions and outstanding access needs. Preserve the existing checkout and its uncommitted work.

## VFX developer

Start with the [FX developer handoff](docs/vfx-port.md). Use your GPU-enhanced EffectCraft fork and matching FilmCraft connector. Keep the egui authoring workflow and existing scene format usable. Choose the migration order within the [shared ownership boundaries](docs/architecture-review.md#standalone-effects-application). After authorized import the fork evolves independently. No upstream sync or initial Rune rewrite is planned.

Give the editor lead [one reproducible frame](docs/vfx-port.md#first-joint-check) from a masked EXR shot. Identify the matching Craft Libs crates, renderer and connector revisions. Explain the actual device, process, copies and release rules. Record verified results and unknowns separately. Propose which GPU, cache, EXR and rendering operations move into `suite-libs` first. Keep authoring and native helpers in FX. Leave AEP import operational during the port and follow the [importer migration](#importer-migration) as the shared composition model matures.

## Editor developer

**Goal.** Rebuild FilmCraft’s editing workflows in Rust with [Anomaly’s Rune and Rune Kit](docs/architecture-review.md#translating-filmcraft-from-egui-to-rune) for **Cadence**. Preserve the shortcuts, gestures and feedback editors rely on. Design a compact desktop workspace whose views can also run in the browser. Leave FilmCraft’s egui shell, widgets and project storage behind.

**Product naming.** Cadence, Cut and FX are display labels supplied by the host. Try a different suite and app name in the same gallery layout. Confirm that commands, settings, component IDs and saved layouts keep working. Keep names out of new GitHub paths and storage keys.

## Start here

Read [AGENTS.md](AGENTS.md), the [overview](README.md) and the [roadmap](ROADMAP.md#shared-rune-views-and-desktop-controls). Verify the current checkout, remote and working tree before applying the [repository map](#starter-workspace). Read the files on disk because the design may include uncommitted changes. Keep FilmCraft read-only as a reference.

**Planning and implementation.** Follow [AGENTS.md](AGENTS.md). Preserve ongoing Rune work, including untracked files. For planning tasks, update the relevant decisions and roadmap. For implementation tasks, make routine choices independently, build on the current code and verify the result. Seek maintainer approval before significant architectural departures.

### First pass for Claude

1. Compare the current Rune gallery, editor, tests and planning notes with the assigned milestone. Reuse existing work and identify the next gap. For the first trim, trace keyboard and pointer input from FilmCraft’s timeline through the command handler to the record monitor. Identify assumptions about egui state, whole-project snapshots and UI-scheduled playback.
2. For each mapped interaction, record the source file and symbol, trigger, focus and enablement rules, visible feedback, state owner, Rune candidate and any missing behavior. Mark unverified paths explicitly. Use the table below as a starting point.
3. Sketch the proposed workspace in Markdown. Show the project panel, source and record monitors, transport and timeline at normal and narrow widths. Explain which pane keeps focus after a menu closes, a drag is cancelled or a panel moves.
4. Identify which repository and crate own the affected view, which command it sends and what the host supplies. For a planning assignment, document the next step and its acceptance checks. For an implementation assignment, complete the scoped change and run those checks. Update the roadmap and design notes where findings change the plan. Report unresolved questions and distinguish observed results from proposals.

### Source references

Use the revisions from the [18 December 2026 architecture review](docs/architecture-review.md#desktop-interface). If you inspect a different revision, record it and flag any differences that affect the translation.

- **FilmCraft 0.21.1** — [engine actions and UI commands](https://github.com/storytold/filmcraft/blob/2b73242aa68e6e0dfee1e53066547fbc05d78a3a/docs/architecture.md#L171-L193), [frame scheduling](https://github.com/storytold/filmcraft/blob/2b73242aa68e6e0dfee1e53066547fbc05d78a3a/docs/architecture.md#L386-L398) and [whole-project undo](https://github.com/storytold/filmcraft/blob/2b73242aa68e6e0dfee1e53066547fbc05d78a3a/crates/engine/src/lib.rs#L1597-L1610).
- **Rune revision `7fca48d6`** — [Rune Kit controls](https://github.com/anomalyco/rune/blob/7fca48d6336c57deee185f34d11bdedbe36d8d48/crates/rune-kit/README.md#components), [timeline customization](https://github.com/anomalyco/rune/blob/7fca48d6336c57deee185f34d11bdedbe36d8d48/crates/rune-kit-core/src/timeline/view/builder.rs#L61-L106) and [experimental web target](https://github.com/anomalyco/rune/blob/7fca48d6336c57deee185f34d11bdedbe36d8d48/WEB.md). These are candidates to evaluate. Cadence has yet to demonstrate native or web parity.

## Starter workspace

Plan for [four separate Git repositories](docs/architecture-review.md#repository-layout). Each of the three code repositories has its own Cargo workspace. This tree maps the first Rune work to its intended owners. It does not assume the repositories already exist.

```text
suite-docs/
├── ROADMAP.md
├── HANDOFF.MD
└── docs/                         Architecture, format and UI decisions

suite-libs/
├── Cargo.toml
├── Cargo.lock
├── apps/gallery/                 Standalone shared controls
├── crates/
│   ├── core/                     time/, settings/, i18n/ and links/
│   ├── media/                    Frame descriptions and shared cache
│   ├── gpu/                      Device, surfaces and synchronization
│   ├── rendering/                Shared graph and image operations
│   ├── vfx/                      Portable composition and evaluation
│   ├── interchange/              Planned shared readers and mappings
│   │   ├── core/                 Source identities, plans and diagnostics
│   │   ├── editorial/            Sequences and exact timing
│   │   ├── premiere/
│   │   ├── filmcraft/            One-way .fcproj import only
│   │   ├── after-effects/
│   │   ├── resolve/              DRP and DRT research
│   │   ├── fusion/               Composition research
│   │   ├── avid-media-composer/  AVB bins
│   │   ├── avid-pro-tools/       PTX research
│   │   ├── final-cut-pro/        FCPXML and FCP7 XML
│   │   ├── aaf/
│   │   ├── omf/
│   │   ├── otio/
│   │   ├── edl/
│   │   └── captions/
│   ├── providers/exr/            Once reader behavior is verified
│   └── ui/
│       ├── design/               Theme, typography, spacing and icons
│       ├── widgets/              Shared Rune Kit and custom controls
│       ├── workspace/            Docking, tabs, focus and layouts
│       └── components/           Component Manager views when needed
├── ports/craft-libs/             If connected crates need isolation
├── assets/                       fonts/, icons/ and locales/en/common.ftl
├── fixtures/ui/                  Fictional control states
├── fixtures/interchange/         Cleared sources and expected results
└── tests/                        Shared contracts and examples

suite-editor/
├── Cargo.toml                    Pins one suite-libs revision
├── Cargo.lock
├── apps/
│   ├── desktop/                  Native editor and Link receiver
│   ├── web/                      Browser editor and review
│   └── cli/                      Later headless editor operations
├── crates/editor/src/            Shell, panels, bindings and workflows
├── assets/                       Product assets and locales/en/editor.ftl
├── fixtures/                     Editor scenarios
├── packaging/
└── tests/                        Editor interaction and host checks

suite-vfx/
├── Cargo.toml                    Independent suite-libs pin
├── Cargo.lock
├── apps/desktop/                 Existing egui workflow, later Rune
├── crates/compositor/src/        Layer timeline, graph and properties
├── crates/link/                  FX connector endpoint
├── crates/import/                Initial AEP adapter, later host integration
├── crates/plugins/               Native host and helper clients
├── helpers/                      Optional native processes
├── crates/effectcraft/           Optional isolated port adapter
├── ports/effectcraft/            Optional isolation for coupled modules
├── assets/                       Product assets and compositor messages
├── fixtures/                     Cleared plates and expected frames
├── packaging/
└── tests/                        Composition, render and link checks
```

**Before the split.** Work against the paths that exist. The current `crates/ui/editor/` maps to `suite-editor/crates/editor/`. Keep shared controls independent of those panels. Move any editor-specific examples out of the gallery when extracting it. Record the target repository and path for each proposed change. Creating repositories, migrating work between them or changing remotes requires explicit authorization.

**[Naming convention](docs/architecture-review.md#workspace-naming).** Use short role-based folders, `suite-` packages and `suite_` imports. Until a coordinated rename, follow the current manifests, including `cadence-widgets`. Below, unqualified shared paths belong to `suite-libs/`. Paths in the current implementation are identified explicitly.

**Across repositories.** After the split, verify each checkout’s remote, branch, working tree and instructions. For a new shared control, propose the API, gallery example and tests in `suite-libs` first. Then update the editor’s pin and lockfile together. A local override may help during joint work. Verify the [committed dependency](docs/architecture-review.md#changes-across-repositories) without that override before release. Keep the decision and handoff in `suite-docs`.

**First milestone to propose.** Show a transport toolbar, timecode display and editable field in `suite-libs/apps/gallery/` using `suite-design`, `suite-widgets` and `suite-time`. Check the same controls in `suite-editor/apps/web/` using the pinned library version. Check focus order, keyboard activation, cancellation, disabled and read-only states. The gallery should work without the editor, project storage or a decoder.

**Next, assemble the shell.** Keep `suite-workspace` independent of the editor. In `suite-editor/crates/editor/src/`, put shell composition in `shell.rs`, bindings in `commands/` and `shortcuts/`, local state in `state/`, and application layouts and dialogs in `layouts/` and `dialogs/`. Start `panels/` with `project/`, `source/`, `record/` and `timeline/`. Use in-memory examples to exercise the layout and interactions.

**As the monitors and timeline arrive**, add `suite-viewer` in `crates/ui/viewer/` and `suite-timeline` in `crates/ui/timeline/`. Keep reusable drawing and gestures there. The editor panels supply session context and bind gestures to shared commands. Follow the [library boundaries](docs/architecture-review.md#library-boundaries) when replacing sample data with real services.

## Project model completeness review

After remediation, follow the [Fable review brief](docs/project-model-completeness.md). Compare the current specification, Rust types and working examples. Record recommendations separately before changing the model or connecting the engine. Include the [Avid MediaFiles exercise](docs/architecture-review.md#avid-mediafiles-and-multi-file-clips). Check the difference between several files that form one clip and several representations of that clip.

## Importer migration

Follow the [roadmap sequence](ROADMAP.md#shared-project-interchange) and [pinned source comparison](docs/architecture-review.md#interchange-sources-and-migration). The tree shows destinations. Leave working importers in place during initial development. Avoid empty crates, duplicate readers and a forced move during the first FX port or Rune milestone.

1. **Record the baseline.** Identify the actual app and Craft Libs revisions, enabled features, local improvements, tests, license notices and dependencies. Choose a cleared source file. Write down what should be editable, the expected frames and samples, and known losses. Keep the source unchanged.
2. **Extract one route.** Start with the existing reader behind a small adapter. Move portable parsing, source identity mapping, timing, reusable effect and parameter translation, and diagnostics into `suite-libs`. Keep filesystem access, Rune or egui dialogs, import choices, command dispatch and plug-in execution in the hosts. A headless caller must be able to inspect the proposed import without writing a project.
3. **Compare and switch.** Run the old and shared paths on the same fixture. Check both against the expected results. Include a missing source, unsupported effect, cancellation and reopen in both storage modes. Record which parts work on desktop and WASM. Switch one consumer at a time with a tested dependency pin and rollback revision. Retire its duplicate path after matching behavior or documenting an accepted difference.

**Editor lead.** Start with FilmCraft’s Premiere mapping and `craft-prproj`. Keep source details that the shared editorial model cannot express. Evaluate the interchange parts of `craft-timeline` and `craft-xml` separately. Later candidates are `craft-aaf` for AAF and OMF, `craft-captions` and `craft-avid-media-composer` for AVB bins. Keep native project storage independent of every external format.

**FilmCraft import.** Reserve `crates/interchange/filmcraft/` for [one-way `.fcproj` import](docs/project-model-completeness.md#filmcraft-import). Use Import Project, leave the source intact and keep `.fcmod` out of scope. Test relinks relative to the source project, identity collisions, omissions and cancellation.

**FX lead.** Check whether the working fork uses `craft-aep`, record its revision if present and preserve any changes to the reader and mappings. Use `crates/interchange/after-effects/` to map supported layers, masks, animation and effects into `crates/vfx/composition/`. Keep a temporary bridge for EffectCraft-only types. Test export separately. Native AE and OFX plug-in hosting stays in FX.

**Joint example.** Import a Premiere sequence with a linked AEP composition. Show the selected composition, mapped range, unsupported properties and any retained render. Offer a [pinned link](#cadence-link-in-rune) only after validating the target. Reopen with FX offline. For future Resolve trials, evaluate editorial, Fusion, color and Fairlight results independently. Record native DRP, DRT, Fusion and Pro Tools PTX feasibility separately from XML, AAF or OMF exchange.

## Language in the gallery

Include [localization](docs/architecture-review.md#suite-wide-localization) in the interaction map for each control. Record the message key, context, any values it inserts, accessible name and shortcut separately from the action ID. Keep catalog loading and the language preference in the host. Pass the selected messages to the shared views.

**First example.** In `crates/ui/widgets/src/transport_bar.rs`, `TransportAction::PlayStop` already has the key `play-stop`. Its English label also supplies the help text. Sketch how `suite-i18n` would select `transport-play` or `transport-stop` from the shared catalog as playback changes. Keep the key and callback fixed. Use a separate message if help needs more detail.

- Show System and a language override. Compare English with an artificially lengthened translation at narrow width. Remove one translated message to exercise English fallback. Include a clip count at zero, one and two.
- Try a right-to-left label beside a Latin filename and timecode. Check glyph coverage, reading order, focus and keyboard activation in both hosts. Preserve timeline direction and the meaning of frame step controls.
- Keep keyboard layout independent of interface language. While typing or composing text, a shortcut must respect field focus. Keep application bindings in `suite-editor/crates/editor/src/shortcuts/` until [shared shortcut profiles](docs/architecture-review.md#when-to-add-shared-libraries-and-services) are needed.

## Planning for optional features

Keep the initial gallery and editor work small. Use the [full scaffold](docs/architecture-review.md#repository-layout) and [library responsibilities](docs/architecture-review.md#when-to-add-shared-libraries-and-services) to map future integrations. For the first Rune pass, describe the following states with fictional inputs. Avoid introducing empty crates, SDK dependencies or service connections for these examples.

| Rune surface | What the interaction map should show |
| --- | --- |
| Preferences and workspace | Separate personal settings from project values. Changing a shortcut or layout leaves the cut clean. |
| Settings → Components | Map the [shared inventory and download queue](#component-manager-in-rune). Show how a contextual prompt opens the same component and returns to the original panel. |
| New and Open Project | Preview `Reel 03.cadcut` or `Reel 03_cadcut/` in Cut and `Shot 042.cadfx` or `Shot 042_cadfx/` in FX. Enable the [folder suffix setting](docs/project-format.md#naming-and-opening-projects) by default. Open Project must accept valid folders with or without the suffix under either setting. |
| Background jobs | Show progress, cancel, failure, retry and completed output. Bind updates to the job and original target so switching panels or projects cannot redirect a result. |
| Project panel and timeline | Show catalog indexing, ambiguous relinks, pending audio waveforms and suggested scene boundaries. Keep selection stable as results arrive. Let operators inspect and accept analysis separately. |
| Monitors and inspectors | Label the measured stage for video scopes. Show which revision of a tracked mask is in use and preview a replacement. Shared rendering libraries compute the measurements and motion data. |
| Import Project | Preview bins, sequences, compositions, relink candidates and per-item losses. Show editable, approximated, rendered, omitted and blocked items. Let the operator inspect a fallback or cancel before applying changes. Keep native Open Project separate. |
| Import, effects and transcription | Describe unavailable ARRI or Sony providers, XML conversion losses, missing plug-ins and absent AI models. Distinguish playable retained outputs from operations that need an installed component. |
| Collaboration and delivery | Distinguish browsing, write ownership, a disconnected draft and an uncertain save. Show which revision a remote render used. Keep local editing usable when optional services are offline. |

**Background job example.** Start a waveform job, switch clips and cancel the original job. Sketch what happens if its result arrives late. The newly selected clip should show its own waveform state and the cut should remain unchanged. Use this case to check [what the project retains](docs/project-format.md#preferences-jobs-and-derived-results).

## Thumbnails and filmstrips in Rune

**Day one.** Use fictional samples from `fixtures/ui/` in the gallery and web host. In the current combined checkout, start from the bin and timeline views in `crates/ui/editor/src/panels/bins.rs` and `timeline.rs`. Sketch both bin layouts and the same timeline at two zoom levels. Simulate delayed, missing and out-of-order responses without opening media or creating a cache.

| Surface | Interaction to map |
| --- | --- |
| Bins | Virtualize rows and tiles. Request the visible range plus a small margin. Reserve image space so a delayed poster never shifts selection or keyboard focus. Show loading, ready, offline with a cached image, missing and retry states. |
| Hover scrub | Request the frame under the pointer. Return to the poster on exit and ignore late hover results. Keep the playhead, saved poster and undo history unchanged. |
| Timeline | Request samples for the visible range, zoom and track height. Keep matching samples while gaps fill. Distinguish source and rendered previews. Preserve trim handles, labels and waveform alignment during scrolling and resizing. |
| Settings → Media Cache | Sketch usage, location, GPU and RAM budgets, disk limit, thumbnail quality, background generation and cleanup by category. Show unavailable storage and browser quota limits. Preview what cleanup would remove. Keep installed components separate. |

**Paper check for frame 84.** Request sequence frame 84 in [Review A](docs/twelve-frame-change.md#editorial-shortens-the-street-shot), switch to picture 21 and deliver the older response last. The current strip must keep B source frame 500. Returning to Review A should show A source frame 1084. Repeat with a recycled bin row to catch an image appearing on the wrong clip.

**Later integration.** Connect to [`suite-cache`](docs/architecture-review.md#shared-media-cache) in `crates/media/cache/`. Its `src/` modules are `thumbnails/`, `filmstrips/`, `waveforms/`, `frames/`, `renders/`, `storage/` and `eviction/`. Views identify the item, revision, requested time and size. Release superseded requests and repaint only matching visible items. Keep decoding, file access and eviction out of the Rune drawing path.

## Responsive preview in Rune

**Day one.** Simulate a slow renderer in the gallery without requiring a GPU. Move the playhead, drag a trim, adjust the inspector and stop while a previous frame is pending. Keep controls responsive and label the displayed frame if it lags the requested position. Wake the monitor on completion, ignore obsolete replies and avoid redrawing idle panels.

- **Quality.** Show requested and actual resolution. Only Auto can lower resolution under load. Keep manual playback and paused choices separate. Restore paused quality on stop. Keep these choices independent of Link playback mode and export settings.
- **Diagnostics.** Sketch an optional readout for decode, effects, display and encode. Show device, active path, memory pressure, transfer counts, dropped frames and a readable fallback reason. Distinguish unavailable measurements from zero. Simulate device loss and show when delivery cannot safely continue.
- **Ownership.** [Preview scheduling](docs/architecture-review.md#preview-scheduling-and-measurement) belongs in `crates/media/preview/`. Playback owns the clock. [GPU infrastructure](docs/architecture-review.md#gpu-infrastructure) owns resource budgets, readiness and diagnostics. Keep waits, device selection and codec setup out of the UI thread. On the web show only browser capabilities.

## Cadence Link in Rune

Prefer portable Rust for link resolution, timing and shared command logic. Keep SDKs and native library bindings in host adapters. The [component comparison](docs/component-review.md) lists research candidates. It does not select dependencies for the Rune workspace.

Agree on the [first frame request](docs/vfx-port.md#what-crosses-the-connector) with the FX lead while designing the [Cut and FX workflow](docs/architecture-review.md#cadence-link). Use a fictional placement in memory. Test the native receiver against the same reference frame as FilmCraft when ready. Keep the editing engine separate until the editor’s project format is designed. Reuse the project picker for `.cadfx` documents and valid FX folders with or without `_cadfx`. Let the operator choose a composition and output. Include **Import FX Composition**, **Send to Cadence FX**, **Edit in Cadence FX** and **Restore Original Clips** in the interaction map.

- In the bin, timeline and inspector, show the linked composition, selected revision, available update and missing dependencies. Offer compare, accept for this placement, relink and reveal source. A cancelled send leaves the original edit intact.
- Keep **Update policy** (Pinned, Latest published, Latest saved, Live) separate from **Playback mode** (Auto, Live evaluation, Cached, Rendered). Show the actual representation, quality and connection state. Explain when FX is needed to edit a scene but a retained render can still play.
- Treat local GPU sharing as an optional transport. Simulate a disconnected effects process and a delayed frame from the previous session. Keep the selected revision fixed, mark stale previews and offer a matching retained render where available.
- Sketch [shot B in two cuts](docs/project-format.md#cadence-link-references), a stale preview after disconnect, an unsupported operation and a circular reference. Ensure a keyboard user can inspect both versions and accept one without changing the other cut.
- The planned `crates/core/links/` resolves identity and revisions. `crates/vfx/evaluation/` supplies operations to `crates/rendering/graph/`. Keep the Rune panel independent of these implementations and the EffectCraft port. Check the [six Link capabilities](ROADMAP.md#cadence-link) independently.

## Component Manager in Rune

**Day one.** Include the [Cadence Component Manager](docs/architecture-review.md#cadence-component-manager) in the interaction map. Sketch one compact list, a details view and a background progress indicator using fictional examples from `fixtures/ui/`. Keep the first transport milestone independent of installation, network access and model loading.

| Settings → Components | What the user can see and do |
| --- | --- |
| Installed | Check version, supported operations and which apps use it. Locate a missing provider, inspect dependencies or request removal. Explain why an in-use version must stay. |
| Available | Filter by kind and compatibility. Show publisher, source, terms, download and installed sizes, dependencies and destination. Offer the permitted action, including offline import or a vendor page. |
| Updates | Compare installed and proposed versions. Show a failed update with the current version still active and rollback where supported. |
| Downloads | Show queued, transferring, paused, verifying, installing, ready and failed states. Include unknown size, retry and cancellation. Explain when another app still needs the transfer. |
| Storage | Show free space, retained versions, incomplete files and cleanup impact. Map location changes, disconnected drives, bandwidth limits and browser quota limits. |

**Interaction to trace.** Start **Download and Transcribe** for roll 17, channel 3. Close the prompt, change selection, then reopen the job from the progress indicator. Settings and the Transcript panel must show the same job ID and original target. Closing the prompt leaves the job running. Cancelling this request prevents its transcription. Restore focus to the invoking control when available. Show errors and progress in accessible, localized text, including when the total size is unknown.

**Boundaries.** Use `crates/ui/components/` (`suite-component-ui`) for shared Rune views. Later, `crates/core/components/` supplies inventory and permitted actions from `assets/manifests/` and host discovery. `crates/core/downloads/` handles transfers through `crates/core/jobs/`. The UI sends intent by stable ID. It never chooses a binary to load or marks a transfer usable before verification and capability checks. Show browser-supported packs and proxy alternatives in the web host. Leave native installation controls out of the browser.

## Optional speech models

Sketch the [model picker](docs/architecture-review.md#local-transcription-and-word-alignment) in Settings and the Transcript panel. Show Whisper and Parakeet as recognizer choices and Qwen alignment as an optional second step. Keep spoken language independent of interface language. Show the selected recording, channel, range, model size, source and terms before **Download and Transcribe**. Include progress, cancel, retry, removal and a state where the language lacks alignment support. A saved transcript remains readable and searchable without any model. Use fictional states in the gallery.

## Optional camera support

Sketch **Get RED support**, **Locate installed provider** and **Continue with proxy** when a source needs an absent decoder. Show the publisher, version, source, permission or license step and supported operations. Distinguish vendor handoff from a permitted direct installation. Show verification, failure, retry and rollback states. Opening a project must never initiate a download. Use [provider capability reports](docs/architecture-review.md#optional-camera-components) in the mockup. Leave downloads, license acceptance and native loading outside the gallery.

## Commands from day one

Plan for [suite-wide automation](docs/architecture-review.md#suite-wide-automation) while translating each panel. Include these distinctions in the interaction map. The first Rune work needs no MCP dependency, running server or recipe parser.

1. **Keep view actions local.** Docking, focus, hover and drag previews belong to the session. Let widgets report intent to their host. For example, the gallery’s `TransportBar` passes a `TransportAction` to its callback. Its button key identifies a control. A future automation caller should request a specific playback state instead of replaying a Play/Stop toggle.
2. **Bind operations once.** In `suite-editor/crates/editor/src/commands/`, map the menu, palette, keyboard and pointer to one domain command. For each binding, describe its stable name, typed arguments, exact time units, target identities, base revisions and permission scope. Keep labels, keys, coordinates and Rune objects out of that contract.
3. **Show the outcome.** Use the same availability checks across controls and explain disabled actions. Preview affected records. Show progress, cancellation, stale inputs, refusal and uncertain save outcomes. The shared service rechecks permissions and decides whether to apply a change. One accepted trim creates one undo step. Cancelling its preview leaves the cut unchanged.
4. **Exercise without a server.** Compare a headless in-memory request with the [picture-only trim and refused linked ripple](#first-interaction-to-prove). Change focus between preview and confirmation. Verify the target stays fixed and a stale target requires a new preview. Record expected and observed behaviour separately.

**Later integration.** The [full tree](docs/architecture-review.md#repository-layout) reserves `crates/automation/core/` for dispatch, `mcp/` for the protocol adapter, `recipes/` for execution and `scripting/` for possible later work. The standalone [MCP server](docs/mcp.md) belongs in `suite-libs/apps/mcp/`. `suite-libs/recipes/` holds [bundled workflows](docs/recipes.md). Leave room in the command palette for permitted recipes with previews. Keep the browser host free of native server dependencies.

## Translation order

| Order | Rune candidates | Cadence behavior to preserve or design |
| --- | --- | --- |
| 1. Design system and gallery | Neutral Rune Kit theme, `KitExt`, `rune-headless` for custom interactions | Use restrained accents, tabular timecode and consistent icons. Use one compact spacing. Distinguish focus, selection and the active monitor. Label disabled, read-only, offline and conflict states. |
| 2. Workspace | `Dock`, `SplitPane`, `TabStrip`, `Toolbar`, `Menu`, `Dialog` | Restore layout and keyboard focus after resizing or moving panels. Keep platform shortcuts, native windows and file pickers in the host. |
| 3. Project panel | `Tree`, `Table`, `Combobox` | Browse folder-style bins without claiming write access. Preserve selection by identity through filtering and renames. Show ambiguous relinks. |
| 4. Monitors and transport | `MediaViewer`, `IconButton` | Show the requested revision and frame. Discard superseded seeks. Keep zoom and comparison controls local. Pin annotations to the reviewed version and range. |
| 5. Timeline | `Timeline` for lanes, ruler, zoom, snapping and drag previews | Provide track headers, waveforms, filmstrips, linked selection and revision feedback. Use the same command for a keyboard trim and a completed drag. |
| 6. Later specialist panels | `NumberField`, `Slider`, `Select`, `TextInput`, `TextArea`, `ColorPicker` | Extend the inspector, mixer, captions, color and effects incrementally. Group one gesture into one undo step. Keep mix automation independent of audio edits. |

Check each shared control on native and WASM targets as it is introduced. Include keyboard navigation, accessible names, focus order, reduced motion and cancellation. See the [shared design system](docs/architecture-review.md#shared-design-system) for gallery criteria.

## Where the UI stops

- **Local session.** Keep selection, playhead, focus, open tabs, layout, zoom and drag previews local. A preview can be cancelled without changing the cut. A completed gesture proposes a change against stable placement IDs and the revisions the editor saw. Refresh from the editing library’s response. Explain refusals and preserve undo history.
- **Shared project and editing libraries.** Keep Rune out of these libraries. Use the [Cadence model](docs/project-format.md#one-model-two-storage-options) for both the single document and modular directory. Keep `.fcproj` import in interchange. Exclude `.fcmod` and whole-project undo. Keep [Save, Publish, Accept and Approve](docs/project-format.md#four-different-decisions) separate. On an uncertain save, retain the draft and verify the outcome before retrying.
- **Timing.** Use shared exact time for rational frame rates, drop-frame labels and audio samples. Rune Kit’s reviewed timeline uses whole frames. Replace its formatter or use a custom lane wherever the widget would round away an edit. Check a subframe offset and drop-frame boundary separately from the 24 fps example below.
- **Media and rendering.** Both hosts use `suite-media` and `suite-playback` in `crates/media/` for source mapping, frame requests, scheduling and caching. Let the monitor present a compatible GPU surface without requiring a CPU pixel copy. Keep the [effects pipeline](docs/architecture-review.md#shared-gpu-effects-pipeline) in `crates/rendering/` and decoder adapters in `crates/providers/`. Build editor effects and audio gradually.
- **Parallel VFX work.** Keep Rune controls, viewer and workspace reusable by the [standalone FX app](docs/architecture-review.md#standalone-effects-application). FX owns the producer, the editor owns the native receiver and the shared libraries own their common interfaces. Verify playback from a retained render with FX closed.
- **Browser.** Share Rune views and portable Rust logic compiled to WASM. Isolate browser input, storage, WebCodecs proxies and audio output. Prove the desktop edit first. The [browser milestones](ROADMAP.md#cadence-in-the-browser) progress from playback through review and approvals to proxy editing. Preserve original source coordinates across representations.

## First interaction to prove

**Paper exercise with expected results.** Use the [three-shot cut](docs/twelve-frame-change.md#the-review-cut) at 24 fps and 48 kHz. Begin each case from Review A, which pins picture 20, audio edit 12 and mix 7. Frame numbers start at zero and ranges exclude their end.

| Action | Expected result |
| --- | --- |
| Preview shortening A by 12 frames, then cancel | A still occupies [0, 96). The record monitor returns to the original cut. No edit or undo entry remains. |
| Request a linked ripple while another editor owns the audio edit | Explain the blocked audio move. Neither picture nor sound changes. The mixer can still save a level ride. |
| Explicitly trim picture only and close the gap | A ends at 84. B starts at 84 and C at 156. Frame 83 shows A source 1083 and frame 84 shows B source 500. The slam stays at sample 240,000 in audio edit 12. One undo restores the picture without rewinding another operator’s mix. |
| Later, save the permitted trim and reopen in both storage modes | An independent reader finds picture 21, audio edit 12 and mix 7. Switching back to Review A shows A source 1084 at frame 84. |

Compare keyboard and pointer results by placement ID, range, monitor frame and undo history. A screenshot alone cannot establish that the edit is correct. Keep the [saved trim check](ROADMAP.md#first-trim-saved-from-rune) separate from the first in-memory interaction.
