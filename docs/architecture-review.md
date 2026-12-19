# What professional workflows challenge in Cadence

[Overview](../README.md) · [Roadmap](../ROADMAP.md) · [Format proposal](project-format.md) · [Production exercises](production-exercises.md)

**Research pass 1 · 17 December 2026** · Reviewed the initial `docs/project-format.md` at commit `e98bb9ea28628e3f0bd4f9adf9ba3b73138d26e0`.

**Research pass 2 · 18 December 2026** · [Shared libraries](#shared-libraries) · [Craft Libs candidates](#what-to-reuse-from-craft-libs) · [CPU/GPU rendering](#shared-cpugpu-media-and-rendering) · [FFmpeg](#ffmpeg-and-playback) · [Camera RAW](#camera-raw-support) · [Design system](#shared-design-system) · [Desktop interface](#desktop-interface) · [Browser](#cadence-in-the-browser)

**Recommendation.** Keep one project model and two storage options. Start with a single writer and prove a handoff between departments on paper. Allow a department to contribute a versioned result even if its preferred application keeps a separate working file. The first useful deliverable is a cut that another operator can understand, compare and recover.

This review draws on published workflows, format documentation and storage constraints. It makes no claims about undocumented file layouts or how vendors implement their locks. The Cadence cases are thought experiments. We have no interoperability measurements, implementation tests or practitioner sign-off.

## 1. What should an editor have to lock?

| Documented workflow | Pressure on the draft |
| --- | --- |
| [Avid Media Composer 2025.x Editing Guide, p. 300](https://resources.avid.com/SupportFiles/attach/Media_Composer/Media_Composer_v2025.x_Editing_Guide.pdf#page=300) describes one writer and multiple readers per shared bin on Avid shared storage. | A bin gives the team an understandable boundary. The storage environment is part of that promise. |
| Adobe separates [project-level writing](https://helpx.adobe.com/premiere/desktop/collaborate-with-others/collaborate-using-productions/about-productions.html) from [source references across projects](https://helpx.adobe.com/premiere/desktop/collaborate-with-others/collaborate-using-productions/how-clips-markers-and-labels-work-in-a-production.html) in Premiere Productions. | Using footage in a cut should require neither a duplicate source nor control over the source catalog. A standalone export must carry enough information to resolve those references. |
| [DaVinci Resolve collaboration](https://www.blackmagicdesign.com/products/davinciresolve/collaboration) describes bin and timeline locks, timeline comparison and operator acceptance of incoming changes. | A collaborator can publish work while another operator decides when to adopt it. Show who can write and what changed as separate questions. |

**Counterexample.** A bin contains the theatrical cut and a trailer. The trailer editor trims a shot while the feature editor adjusts a title. If each trim rewrites the bin’s list of current sequence versions, the bin remains a point of contention even when the two sequence files are separate.

**Revised proposal.** Let the bin own membership and order. Give the picture edit one writer while other departments work on [independent records within that sequence](project-format.md#five-departments-on-one-timeline). A timeline-wide lock would force a mixer to wait for an unrelated grade. Ordinary trims do not change membership. A bin checkpoint records the exact versions selected at capture. A move changes membership under one coordinated decision. Keep Save Bin as a user action that gathers the operator’s direct changes.

**Cost and fallback.** Separate revisions add more state to snapshot and restore. Compare this policy with a simpler bin lock using the [two-reel exercise](production-exercises.md#2-two-reels-and-a-trailer). Coarser ownership can be a limited fallback. It cannot satisfy the [five-person trial](../ROADMAP.md#five-person-trial). Test grade and composite ownership on the same shot before considering finer locks elsewhere.

## 2. What is a shot?

[Final Cut Pro’s snapshot workflow](https://support.apple.com/guide/final-cut-pro/duplicate-projects-and-clips-verfd45ffa45/12.4/mac/26.6) isolates referenced compound and multicam parents. Apple’s [multicam model](https://developer.apple.com/documentation/professional-video-applications/multicam-media) also allows different video and audio angles. [OpenTimelineIO’s time ranges](https://opentimelineio.readthedocs.io/en/v0.18.1/tutorials/time-ranges.html) distinguish available source material from the selected range. Its [visible range](https://opentimelineio.readthedocs.io/en/latest/api/python/opentimelineio.core.html) can extend into handles for transitions.

**Counterexample.** Two cuts use the same plate. One instance plays forward and one plays in reverse. A new dissolve on the first instance needs six extra frames. A single shot identifier cannot tell a compositor which appearance changed or whether the old render has enough frames.

**Proposed rule.** Distinguish the source, a production shot, each placement in a sequence and the exact version of a supplied result. Keep direction, timing, handles and dependencies with the relevant use. Pin nested selections recursively for review. An unavailable handle must be reported even if the nominal cut duration is unchanged.

## 3. Can sound follow an edit automatically?

The [Pro Tools 2020.12 reference guide, p. 1401](https://resources.avid.com/SupportFiles/PT/Pro_Tools_Reference_Guide_2020.12.pdf#page=1401) documents field recorder channel matching using timecode overlap and further criteria such as sound roll, scene and take. [EdiLoad](https://www.soundsinsync.com/ediload/) compares picture edit lists and identifies retained and moved sections. Apple’s [FCPXML timing model](https://developer.apple.com/documentation/professional-video-applications/timing-attributes) distinguishes local and parent time using rational seconds.

**Counterexample.** An editor repeats the same take in a flashback. Matching a dialogue edit by source time alone yields two valid destinations. A room tone bed spans the cut. A musical downbeat must stay fixed.

**Proposed rule.** Describe an event’s anchor and any subframe offset. A change list should distinguish moved, removed, repeated, split and ambiguous uses. Preserve an operator’s choice and the old mix. If tracking identity was lost in interchange, present candidate matches with reasons. See [the twelve-frame example](twelve-frame-change.md) and [the documentary](production-exercises.md#1-a-documentary-relink).

## 4. What does a department publish?

[Autodesk Flow Production Tracking](https://help.autodesk.com/cloudhelp/ENU/SG-Producer/files/pr-project-tracking/SG_Producer_pr_project_tracking_pr_entities_html.html) distinguishes a review Version from a Published File. [OpenUSD](https://openusd.org/release/intro.html) composes references and layered edits. [OpenAssetIO](https://docs.openassetio.org/OpenAssetIO/glossary.html) discusses stable resolution of references such as the latest version across a distributed job.

**Counterexample.** An artist saves version 18 during a render. Half the workers pick up 18 while the rest render 17. Later a supervisor approves the low-resolution review movie, but nobody can identify the full-resolution frames under review.

**Proposed rule.** Keep four events distinct.

| Event | Meaning |
| --- | --- |
| Save | The editor can recover a working revision. |
| Publish | A named result is available to others, with input versions, intended use, timing and artifact identities. |
| Accept | A particular cut or department chooses to use that result. |
| Approve | An authorized reviewer records a decision for specific evidence, scope and purpose. |

A review movie and full-resolution render can be related while carrying different approval scopes. Resolve every moving reference once for a job. Give every worker the same immutable input list. Pin the outputs that actually went to review.

**Limit the scope.** A compositor can supply an image sequence, coverage, color information and a reference to a native scene. Cadence can track those inputs without defining a second node graph, plug-in host or universal override language. If the native scene is absent, disclose that the render is available and source-level editing is unavailable.

## 5. Can an approved result be reconstructed?

The [ACES Metadata File specification](https://docs.acescentral.com/amf/specification/) describes the viewing pipeline, including ordered look transforms and whether an output transform has already been applied. [Netflix’s explanation of IMF](https://netflixtechblog.com/imf-a-prescription-for-versionitis-e0b4c1865c20) illustrates compositions that reuse track files across deliveries. [BagIt, RFC 8493](https://www.rfc-editor.org/rfc/rfc8493.html) distinguishes payload completeness from checksum verification.

**Counterexample.** A review proxy contains a baked display transform. A second machine reapplies it. All files have correct checksums, yet the image is wrong. A newly approved French dialogue mix also must not change an earlier English master.

**Proposed rule.** Pin the transform chain, applied state, viewing target and referenced resources alongside the delivered artifacts. Each delivery selects its picture, sound, text and version requirements. Reuse identical assets. Preserve the previous delivery record.

Ask three separate questions at restore time. Are the files intact? Can the edit be reconstructed? Can the approved result be reproduced? Preserve an approved reference render where exact playback matters. Flag missing plug-ins, transforms and rights-restricted materials individually.

## 6. What can interchange actually promise?

[Adobe’s AAF export instructions](https://helpx.adobe.com/premiere/desktop/render-and-export/export-files/export-aaf-files.html) document limitations on merged clips, options for rendering audio effects and retaining clean audio, and controls for handles. The [OpenTimelineIO 0.18 adapter matrix](https://opentimelineio.readthedocs.io/en/v0.18.0/tutorials/feature-matrix.html) shows that support varies by adapter and direction.

These are proposed checks for specific routes. They make no promise of a working round trip.

| Proposed route | What the recipient should verify | When to stop or offer a substitute |
| --- | --- | --- |
| Picture to sound via AAF and production audio | Source roll, channel assignment, handles, exact sample positions and clip gain | If a merged clip loses source lineage, offer an explicit breakout. Pair rendered effects with clean audio when available. |
| Editorial interchange via OTIO | Placements, gaps, nesting, transitions, source ranges and retimes in each direction | Report unsupported effects and retimes per use. Supply a reference movie for comparison. |
| Multicam handoff via FCPXML | Active angles, independent audio and video selections, parent offsets and time maps | Disclose any flattening or timing adjustment before export. |
| Finishing handoff via rendered frames and color metadata | Frame coverage, transforms already baked, image interpretation and viewing target | If a transform is unavailable, identify it and withhold a claim of matching appearance. |

Each eventual test needs a sender version, adapter version, receiver version, settings, input fixture and independent inspection at the destination. Report each feature as editable, approximated, rendered, omitted or blocked. Successful import alone proves little.

### Shared project interchange

**Target ownership.** The editor, FX, a headless tool and eventually the browser should be able to inspect the same source without launching a sibling app. Put portable readers, mappings and loss reports in [`suite-libs/crates/interchange/`](#repository-layout). Keep host file access, dialogs, user choices, command dispatch and native plug-in execution in the apps. Reading a project never runs its expressions, plug-ins or helper programs.

1. **Read the source.** The host supplies bytes or a bounded stream and permitted resource locations. Limit decompression, nesting and object counts. Identify the dialect and version. Preserve source object IDs, relationships and unsupported data where possible. A path is a hint for [media matching](project-format.md#media-and-time). Surface ambiguous matches.
2. **Translate in memory.** `core/` defines options, source provenance, identity mapping, diagnostics and a proposed set of changes. `editorial/` shares bins, sequences, tracks, links and exact timing between editorial adapters. Map supported layers, nodes, masks, curves, effect parameters and expression semantics into [`vfx/composition/`](#standalone-effects-application). Preserve graph structure that a timeline cannot express. Delegate evaluation to `vfx/evaluation/` and rendering to `rendering/`. Keep picture, audio edits, mix, color and captions independently addressable.
3. **Review and apply.** Show each affected item, source location, proposed destination and fidelity. Record substitutions, untranslatable expressions and missing resources. Let the operator select sequences or compositions, confirm relinks and accept a specific fallback. Cancel leaves the source and destination unchanged. Apply accepted changes through [normal project commands](project-format.md#saving-and-undo) with fresh destination identities, an old-to-new map and coordinated saves where required. Reimport offers a comparison. It cannot silently advance an accepted link or approval.

The intermediate representation is disposable. Native projects must reopen in either storage mode without the source application. Retain or inventory required external assets and verified renders. Test the portable reader separately on WASM. Browser file permissions, available providers and render support determine what can be applied or previewed there.

### Avid MediaFiles and multi-file clips

**Coverage today.** The [asset model](project-format.md#what-the-project-remembers) has streams, representations, offsets and observations. The catalog is planned. The open question is how an editor reopens **one logical clip** whose picture and mono sound tracks live in different files. One representation may need several components at once. A proxy is an alternative representation. Losing a channel must never substitute another channel or turn it into an alternative take.

**Source evidence.** SoundCraft [reads linked AAF edits](https://github.com/storytold/soundcraft/blob/f37a63b8ef82eabc03df8b35057818b3f47d83bb/crates/interchange/README.md#L17-L23) and [looks for mono OP-Atom MXF recordings](https://github.com/storytold/soundcraft/blob/f37a63b8ef82eabc03df8b35057818b3f47d83bb/crates/engine/src/aaf/linked.rs#L1-L42) in selected media folders. It retains offline edits. Its [catalog tests](https://github.com/storytold/soundcraft/blob/f37a63b8ef82eabc03df8b35057818b3f47d83bb/crates/engine/tests/it/media_catalog.rs#L74-L120) include moved and conflicting recordings. [Craft Libs’ catalog](https://github.com/storytold/craft-libs/blob/5229d7074a090aac5980eeae887acf87f9ce93b4/crates/media-catalog/README.md) also describes identification of single-track OP-Atom picture and Broadcast Wave audio. These are sources to evaluate. They do not demonstrate a complete picture-and-sound conform in Cadence.

**Proposed responsibilities**

| Owner | What it should do |
| --- | --- |
| `crates/interchange/avid-media-composer/` and `aaf/` | Read the available source relationships, file and material package identifiers, source slots and edit ranges. Report missing evidence. Support a separate media-folder workflow without a bin or AAF. |
| `crates/media/catalog/` | Scan operator-designated roots read-only, including Avid MediaFiles trees. Evaluate `craft-media-catalog` with its tests. Keep the local index rebuildable. Match by full file-package UMID, verify content, kind and track mapping, and surface conflicts. Keep an AAF source slot distinct from an MXF track ID. A similar filename or matching timecode alone cannot establish a group. |
| `crates/core/project/` | Specify the mapping from stable logical streams to physical components, including independent identities, channel roles, ranges, rates, offsets and verified references. Keep imported IDs as provenance. Preserve approved selections independently of machine paths and catalog observations. Compare an explicit component list with grouping existing stream representations before choosing a schema. |
| Media, playback and hosts | Report missing, conflicting, deliberately offline and unsupported components separately. Let a verified move restore availability. Require a deliberate relink for changed content. Play available tracks, flag affected ranges and block a complete delivery claim when required inputs are unavailable. The browser can inspect the same mapping using authorized proxies. |

**Paper exercise.** An assistant imports one picture MXF and four mono OP-Atom files as a clip. The editor uses channel 3 at a known sample offset. Move that file to another drive, put an unrelated file at the old path and rebuild the index with the new drive disconnected. The edit must retain channel 3, its timing and offline status. Reconnect and verify the intended recording. Then supply different bytes carrying the same identifier and require a conflict. Repeat with an identical copy, an intentionally offline component, a proxy and a pinned review in both storage modes.

Keep linking existing files separate from a possible future **managed media** workflow that copies, consolidates or transcodes into suite-owned storage. A managed copy would need verified publication, provenance, cancellation and recovery. Writing Avid indexes, generating Avid-compatible folders and modifying originals are outside this proposal.

### Interchange sources and migration

**Source review.** The following candidates use [Craft Libs `5229d707`](https://github.com/storytold/craft-libs/blob/5229d7074a090aac5980eeae887acf87f9ce93b4/Cargo.toml). This comparison is independent of the [FilmCraft baseline](#what-to-reuse-from-craft-libs) and the FX lead’s working pins. It establishes what to assess, without changing a dependency or claiming compatibility.

| Destination under `crates/interchange/` | What to cherry-pick or investigate | What still needs proving |
| --- | --- | --- |
| `premiere/` | [`craft-prproj`](https://github.com/storytold/craft-libs/blob/5229d7074a090aac5980eeae887acf87f9ce93b4/crates/prproj/README.md) reads plain or compressed project XML. Reuse the document reader, exact ticks, tests and editorial mapping where it fits. Compare [FilmCraft’s adapter](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/interchange/README.md). | Preserve nesting, links, captions, media alternatives and unsupported controls when translating to suite records. Keep the richer document available during translation. |
| `filmcraft/` | Plan a one-way [FilmCraft project import](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/docs/project-files.md#format) for `.fcproj` only. Inspect the format identifier and schema version before translating a copy. | Test supported versions against the [completeness brief](project-model-completeness.md#filmcraft-import). Preserve source-relative paths, report unsupported items and reject `.fcmod`. Native storage stays independent. |
| `after-effects/` | [`craft-aep`](https://github.com/storytold/craft-libs/blob/5229d7074a090aac5980eeae887acf87f9ce93b4/crates/aep/README.md) reads AEP and AEPX. [Public EffectCraft](https://github.com/storytold/effectcraft/blob/56000ebcb5f65f50213d9120d8b5554f0d43403c/crates/aep/README.md) already separates container access from effect and style mapping, import and export. Check the working fork for additional behavior. | Move reusable layer, keyframe, mask and effect mappings as the composition model can represent them. Binary container round-tripping alone says nothing about editable scene fidelity or AEPX writing. |
| `editorial/`, `final-cut-pro/`, `otio/`, `edl/` | Select the neutral model, builder, reports, timing conversions and relevant FCPXML, FCP7 XML, OTIO and CMX 3600 routines from [`craft-timeline`](https://github.com/storytold/craft-libs/blob/5229d7074a090aac5980eeae887acf87f9ce93b4/crates/timeline/README.md). Evaluate [`craft-xml`](https://github.com/storytold/craft-libs/blob/5229d7074a090aac5980eeae887acf87f9ce93b4/crates/xml/README.md) for bounded XML handling. | Keep XML dialects separate. Check each direction independently. Keep UI, playback and native storage out of the interchange dependency graph. |
| `avid-media-composer/` | Start with [`craft-avid-media-composer`](https://github.com/storytold/craft-libs/blob/5229d7074a090aac5980eeae887acf87f9ce93b4/crates/avid-media-composer/README.md) for read-only AVB bin indexing, master clips and subclips. | Document which bin objects survive. Full sequence import remains unproven. |
| `aaf/`, `omf/`, `captions/` | Use the shared composition model in [`craft-aaf`](https://github.com/storytold/craft-libs/blob/5229d7074a090aac5980eeae887acf87f9ce93b4/crates/aaf/README.md) behind both routes. Start OMF with sound only. Assess [`craft-captions`](https://github.com/storytold/craft-libs/blob/5229d7074a090aac5980eeae887acf87f9ce93b4/crates/captions/README.md) for cues, timing and format tests. | Verify original channels, sample offsets, gain, handles, embedded media, cue styles and losses. AAF and OMF do not establish native Pro Tools session support. |
| `resolve/`, `fusion/`, `avid-pro-tools/` | Research DRP projects, DRT timelines, Fusion compositions and PTX sessions independently. No dedicated reader for these routes was identified in the reviewed workspace. | Compare native import with supported exports or host-assisted extraction. Test versioned, cleared examples before promising coverage. Keep fallback routes explicitly labeled. |

**Migration order.** Preserve every working importer in place and capture its source revision, features, dependencies, notices and cleared examples. Compare the actual forks before taking any public revision. If a reader already belongs to the [connected Craft Libs set](#what-to-reuse-from-craft-libs), reuse that copy. Carry tests and attribution with any selected code. Introduce a thin adapter first, then move one mapping at a time into the shared library. Never make a shared crate depend on an application.

Compare old and new results against independently recorded expectations. Check object identities, exact rates, audio samples, editable properties, representative frames and every warning. After [each consumer updates its pin](#changes-across-repositories), verify save and reopen in both storage modes and keep a rollback revision. Retire that consumer’s duplicate path only after parity or an explicitly accepted difference. Import and export switch independently.

**Cross-application checks.** For a Premiere sequence referring to an AEP composition, resolve the specific composition and output. Where supported, offer an editable FX composition and a [pinned Cadence Link](project-format.md#cadence-link-references). Validate the target before attaching it. If the composition is missing, ambiguous or unsupported, retain the reference, report the limitation and offer a verified render where available. Confirm a second operator can reopen the cut with FX closed. For Resolve, assess the timeline, Fusion graph, grade and Fairlight work separately. A readable cut cannot establish that its node graph or mix survived.

## 7. Is the storage design safe enough to share?

[SQLite’s network guidance](https://www.sqlite.org/useovernet.html) describes file locking and synchronization risks. Its [write-ahead log](https://www.sqlite.org/wal.html) requires participating processes on one host. [Amazon S3 conditional writes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html) illustrate a different option, checking the expected version of one object before replacement. None of these sources establishes safe multi-record commits on arbitrary storage.

**Counterexample.** Two editors check their claims successfully. A network interruption occurs before the first write. A new editor takes over. The original editor reconnects and publishes based on a check that is now stale. Moving each bin to its own file does nothing to reject that late write.

**Proposed rule.** The authority that accepts a commit must enforce the current ownership generation and base revision together. Losing a claim invalidates older generations even when the record contents are unchanged. An ordinary check followed by a separate unconditional write fails this requirement.

| Candidate | What it buys | What it must still prove |
| --- | --- | --- |
| One writer, private drafts and explicit handoffs | A useful workflow before shared writing exists | Recovery, integrity and migration onto a new machine |
| Direct shared storage | No extra service to install | Safe exclusion across disconnects, durable publication, consistent reads and recovery on each supported backend |
| Small local coordinator with media on shared storage | One authority can order commits and reject stale writers without moving all media through it | Outage behavior, authority recovery, durable decisions and operational cost |

**Recommendation.** Keep local editing independent of any service. Make the first modular trial single-writer. Compare the two multi-writer candidates using identical [failure cases](production-exercises.md#3-a-save-that-might-have-succeeded). Defer the topology decision until the evidence exists. If safe coordination is unavailable, allow inspection and private drafts only on additional clients.

## Shared libraries

**Repository decision.** Start with four repositories. `suite-libs` provides reusable Rust libraries and tools. `suite-editor` and `suite-vfx` own separate applications and pin the libraries independently. `suite-docs` holds the shared design and roadmap. Each code repository has its own Cargo workspace and lockfile. The current combined checkout remains in place until the [migration steps](../ROADMAP.md#repository-transition) are approved.

This lets applications choose when to adopt a new library release. The cost is coordinating changes across repositories. Keep desktop and browser editing together so one change can update both hosts. Check shared dependencies for native and WebAssembly (WASM) support and isolate platform-specific operations behind cancellable interfaces.

### Repository layout

Use the [verified destination owner](github-setup.md) for all four GitHub repositories. Developers can clone them side by side. The parent folder has no workspace manifest. Start editor work with the [Rune subset](#first-rune-workspace) and FX work with the [existing egui interface](vfx-port.md#incremental-port). Unless qualified, shared crate, asset, fixture and tool paths below are relative to `suite-libs/`.

**suite-libs** owns the shared engine, Rune controls, standalone gallery and suite-wide automation. The gallery and MCP server are independent consumers of the libraries. Neither imports the editor shell.

```text
suite-libs/
├── Cargo.toml
├── Cargo.lock
├── README.md
├── AGENTS.md
├── apps/
│   ├── gallery/                  Standalone Rune component gallery
│   └── mcp/                      Suite-wide MCP server
├── crates/
│   ├── core/
│   │   ├── time/
│   │   ├── i18n/                 Interface messages and locale fallback
│   │   ├── proof/                Optional spelling and text suggestions
│   │   ├── keymap/               Shortcut profiles, scopes and conflicts
│   │   ├── project/
│   │   ├── links/                Cross-project references and revisions
│   │   ├── storage/
│   │   ├── editing/
│   │   ├── review/
│   │   ├── settings/             User preferences and defaults
│   │   ├── jobs/                 Background work and cancellation
│   │   ├── downloads/            Shared download manager
│   │   ├── components/           Cadence Component Manager
│   │   ├── plugins/              Optional extension discovery
│   │   └── collaboration/        Claims and synchronization rules
│   ├── media/
│   │   ├── core/
│   │   ├── frame/                Portable CPU and GPU frame descriptions
│   │   ├── playback/
│   │   ├── preview/              Interactive priorities and quality policy
│   │   ├── proxy/
│   │   ├── cache/                Shared suite-cache library
│   │   │   └── src/
│   │   │       ├── thumbnails/   Source previews and poster frames
│   │   │       ├── filmstrips/   Sampled frame references by range and zoom
│   │   │       ├── waveforms/    Peaks computed by media analysis
│   │   │       ├── frames/       Decoded playback frames
│   │   │       ├── renders/      Processed previews and render results
│   │   │       ├── storage/      Host storage adapters and entry index
│   │   │       └── eviction/     Budgets and cleanup
│   │   ├── catalog/              Media index and relink candidates
│   │   └── analysis/             Audio waveforms and scene detection
│   ├── gpu/                      Shared GPU infrastructure
│   │   ├── device/               Adapter identity and compatibility
│   │   ├── memory/               Reservations, budgets and pressure
│   │   ├── surfaces/             Image planes, import and export
│   │   ├── conversion/           Pixel packing and YUV/RGB kernels
│   │   ├── synchronization/      Completion signals and safe reuse
│   │   ├── diagnostics/          Transfers, waits and fallback reasons
│   │   └── ipc/                  Optional same-machine process sharing
│   ├── rendering/
│   │   ├── core/
│   │   ├── graph/                Ordered image operations and dependencies
│   │   ├── cpu/
│   │   ├── gpu/                  Execute the graph with GPU shaders
│   │   ├── color/
│   │   ├── effects/
│   │   ├── scopes/               Video signal measurements
│   │   └── tracking/             Shared motion tracks
│   ├── vfx/                      Portable composition support for links
│   │   ├── composition/          Editable scenes and shot commands
│   │   └── evaluation/           Translate supported scenes into render graphs
│   ├── audio/
│   │   ├── core/
│   │   ├── mixer/
│   │   └── dsp/
│   ├── ui/
│   │   ├── design/
│   │   ├── widgets/
│   │   ├── workspace/
│   │   ├── components/           Rune settings, downloads and prompts
│   │   ├── timeline/
│   │   └── viewer/
│   ├── interchange/              Portable import and export adapters
│   │   ├── core/                 Source IDs, import plans and loss reports
│   │   ├── editorial/            Shared timeline translation
│   │   ├── premiere/             PRPROJ
│   │   ├── filmcraft/            One-way .fcproj import only
│   │   ├── after-effects/        AEP and AEPX
│   │   ├── resolve/              DRP and DRT research
│   │   ├── fusion/               Composition and node mapping research
│   │   ├── avid-media-composer/  AVB bins
│   │   ├── avid-pro-tools/       PTX research
│   │   ├── final-cut-pro/        Separate FCPXML and FCP7 XML modules
│   │   ├── aaf/
│   │   ├── omf/
│   │   ├── otio/
│   │   ├── edl/
│   │   └── captions/
│   ├── ai/                       Optional suite-ai modules
│   │   └── src/
│   │       ├── models/           Model selection and runtime compatibility
│   │       ├── transcription/    Speech recognition
│   │       └── alignment/        Timing known text against sound
│   ├── automation/
│   │   ├── core/                 Command discovery and dispatch
│   │   ├── mcp/                  Protocol adapter
│   │   ├── recipes/              Workflow validation and execution
│   │   └── scripting/            Optional later integration
│   └── providers/
│       ├── hardware/             Native video codec adapters
│       ├── ffmpeg/
│       ├── webcodecs/
│       ├── raw/
│       ├── braw/
│       ├── red/
│       ├── arri/                 Optional ARRI integration
│       ├── sony/                 Optional Sony integration
│       └── exr/                  Shared EXR access when verified
├── ports/craft-libs/             Connected crates if isolation is useful
├── assets/
│   ├── icons/
│   ├── fonts/
│   ├── themes/
│   ├── shaders/
│   ├── manifests/                Component descriptions and trusted sources
│   ├── locales/                  Translator glossary and message catalogs
│   │   ├── glossary.md
│   │   └── <locale>/             common.ftl and review.ftl
│   └── language-data/
│       └── <locale>/             Optional dictionaries and their notices
├── recipes/                      Bundled workflow definitions
│   ├── editorial/
│   ├── media/
│   ├── audio/
│   ├── color/
│   ├── vfx/
│   ├── captions/
│   ├── review/
│   ├── delivery/
│   └── utilities/
├── fixtures/                     projects/, media/, interchange/, ui/, automation/, recipes/
├── tests/                        Cross-library scenarios
├── tools/                        Development utilities
│   ├── locales/                  Catalog checks and pseudo-locales
│   └── media-testkit/            Shared test inputs and expected results
├── third-party/                  Source revisions, licenses and notices
└── docs/                         Library APIs, integration and migration notes
```

**suite-editor** owns the editor’s product behaviour and releases. The desktop and browser share its shell. The CLI can use headless commands without starting Rune.

```text
suite-editor/
├── Cargo.toml                    Pinned suite-libs dependencies
├── Cargo.lock
├── README.md
├── AGENTS.md
├── apps/
│   ├── desktop/                  Native shell, OS integration and Link receiver
│   ├── web/                      Browser editing, review and approvals
│   └── cli/                      Editor inspection and rendering
├── crates/
│   ├── editor/                   Shell, layouts, focus and session state
│   ├── panels/                   Bins, monitors, timeline and inspector
│   ├── commands/                 Editor bindings and availability rules
│   └── workflows/                Import, edit, review and delivery sequences
├── assets/                       App icons and locales/<locale>/editor.ftl
├── fixtures/                     Fictional cuts and editor scenarios
├── packaging/                    Desktop distributions and web deployment
├── tests/                        Host integration and upgrade checks
├── tools/                        Editor trials and release utilities
└── docs/                         Building, running and releasing the editor
```

Start panels, commands and workflows as modules under `suite-editor/crates/editor/src/`. Extract the sibling packages shown above when that simplifies dependencies. A panel can decide when to offer a trim. The shared editing library validates it and the storage library enforces the commit. Other clients receive the same safeguards.

**suite-vfx** owns the standalone application and its migration. The tree shows destinations. Begin with modules and extract packages only when the dependency boundary warrants it. Neither application imports the other.

```text
suite-vfx/
├── Cargo.toml                    Independent suite-libs revision
├── Cargo.lock
├── README.md
├── AGENTS.md
├── apps/
│   ├── desktop/                  Working egui host, later Rune
│   ├── cli/                      Headless FX rendering
│   └── web/                      Deferred browser host
├── crates/
│   ├── compositor/               Shell, viewer interaction and tools
│   ├── panels/                   Bins, effects browser and render queue
│   ├── layers/                   Layer timeline and selection
│   ├── animation/                Graph editor and keyframe gestures
│   ├── expressions/              Expression authoring
│   ├── properties/               Inspector and parameter editing
│   ├── commands/                 UI bindings and command availability
│   ├── workflows/                Authoring, publishing and handoff
│   ├── link/                     FX endpoint for frame requests
│   ├── plugins/                  Native hosting and helper clients
│   ├── import/                   Initial AEP adapter, later host integration
│   └── effectcraft/              Optional adapter to coupled modules
├── ports/effectcraft/            Only if isolating coupled code helps
├── helpers/                      External plug-in or renderer processes
├── assets/                       App icons, presets and compositor.ftl
├── fixtures/                     Cleared plates and reference images
├── tests/                        Interaction and render comparisons
├── packaging/
├── third-party/                  Provenance, licenses and notices
└── docs/                         Port inventory and release notes
```

**suite-docs** owns decisions that span releases or applications. Keep the current relative document paths together when moving them. Code repositories link to the relevant design and keep their own setup and contribution instructions.

```text
suite-docs/
├── README.md
├── AGENTS.md
├── ROADMAP.md
├── HANDOFF.MD
└── docs/
    ├── architecture-review.md
    ├── project-format.md
    ├── component-review.md
    ├── interface-style.md
    ├── editor-window.md          cut-window.md retains the earlier link
    ├── github-setup.md
    ├── vfx-port.md
    ├── automation.md
    ├── mcp.md
    ├── recipes.md
    ├── production-exercises.md
    └── twelve-frame-change.md
```

### Changes across repositories

1. **Define the behaviour.** Record cross-app decisions and compatibility expectations in `suite-docs`. Keep executable tests and cleared fixtures with the code they exercise. A build must work without a docs checkout.
2. **Change the library first.** Add a compatible API and its contract tests in `suite-libs`. Shared crates never import an application. Keep Rune out of the headless engine and native SDKs out of browser dependencies.
3. **Adopt deliberately.** Pin related libraries to one reviewed Git commit per consuming application. Update its lockfile with the consumer change. For joint work a developer may use a local Cargo override pointing at a sibling checkout. Remove the override and verify a clean checkout against the pin before merging. Never require a developer’s directory layout.
4. **Release independently.** Record the library revision, supported project versions and host checks with each app release. For breaking changes, document the migration and keep the old interface available during adoption where practical. A second app can stay on its previous pin. Test older saved projects before rolling back a consumer that has written newer data.

**Paper check.** Use the [twelve-frame edit](twelve-frame-change.md#editorial-shortens-the-street-shot) as a shared test case. The written scenario lives in `suite-docs`. The library fixture checks that picture 21 maps frame 84 to B source frame 500. The editor test checks the same result through keyboard and pointer input. Supply shared fixtures through a versioned test dependency so neither host reads files from a sibling checkout.

**Later repositories.** Introduce `suite-services` for independently deployed collaboration, storage and render workers. Split component manifests, translations, recipes, plug-in tooling or large test assets only if they need independent publishing or maintenance. Keep a single owner for each resource during any move.

### Workspace naming

**Target convention.** Name paths by function. Use `suite-` for workspace packages and `suite_` for imports where a shared namespace helps. For example, `crates/ui/design/` would contain `suite-design`, imported as `suite_design`. Use subsystem qualifiers to distinguish device services such as `suite-gpu-device` from the rendering backend `suite-render-gpu`.

**GitHub and distribution.** Use relative links within each repository and role-based filenames, branch names and release paths, for example `docs/editor-window.md`, `codex/gpu-preview` and `editor/<version>/<platform>/`. Prefer neutral repository slugs for new projects. Link across repositories by release or commit when an exact revision matters. Resolve download locations from release metadata. Treat package publication names, application IDs, storage keys and file associations as durable identifiers. A display name change should only affect presentation and packaging labels.

**Migration.** The table shows planned names. Existing Rust packages still use `cadence-`. Change manifests, imports, executable references and tooling together in a separately approved step. Inventory installed settings, component stores and external identifiers first. Keep existing identifiers or supply a tested migration. A rebrand alone leaves the [project formats and folder suffixes](project-format.md#naming-and-opening-projects) readable.

The top-level `crates/core/` groups the project and editing libraries. Within media, rendering, audio, interchange and automation, `core/` holds the foundational package for that subsystem. The standalone MCP server and its reusable adapter have distinct package names.

| Directory | Planned Cargo package | Rust import |
| --- | --- | --- |
| `crates/core/time/` | `suite-time` | `suite_time` |
| `crates/core/i18n/` | `suite-i18n` | `suite_i18n` |
| `crates/core/downloads/` | `suite-downloads` | `suite_downloads` |
| `crates/core/components/` | `suite-components` | `suite_components` |
| `crates/ui/components/` | `suite-component-ui` | `suite_component_ui` |
| `crates/core/links/` | `suite-links` | `suite_links` |
| `crates/rendering/graph/` | `suite-graph` | `suite_graph` |
| `crates/vfx/evaluation/` | `suite-evaluation` | `suite_evaluation` |
| `suite-editor/crates/editor/` | `suite-editor` | `suite_editor` |
| `crates/media/core/` | `suite-media` | `suite_media` |
| `crates/media/playback/` | `suite-playback` | `suite_playback` |
| `crates/media/cache/` | `suite-cache` | `suite_cache` |
| `crates/media/frame/` | `suite-frame` | `suite_frame` |
| `crates/media/preview/` | `suite-preview` | `suite_preview` |
| `crates/gpu/device/` | `suite-gpu-device` | `suite_gpu_device` |
| `crates/providers/hardware/` | `suite-hardware` | `suite_hardware` |
| `crates/rendering/core/` | `suite-render` | `suite_render` |
| `crates/rendering/cpu/` | `suite-render-cpu` | `suite_render_cpu` |
| `crates/rendering/gpu/` | `suite-render-gpu` | `suite_render_gpu` |
| `crates/audio/core/` | `suite-audio` | `suite_audio` |
| `crates/interchange/core/` | `suite-interchange` | `suite_interchange` |
| `crates/interchange/after-effects/` | `suite-after-effects` | `suite_after_effects` |
| `crates/automation/core/` | `suite-automation` | `suite_automation` |
| `crates/automation/mcp/` | `suite-mcp` | `suite_mcp` |
| `crates/automation/recipes/` | `suite-recipes` | `suite_recipes` |
| `crates/automation/scripting/` | `suite-scripting` | `suite_scripting` |
| `suite-libs/apps/mcp/` | `suite-mcp-server` | Standalone executable |
| `suite-services/collaboration/` | `suite-collaboration-service` | Optional executable |
| `suite-services/storage/` | `suite-storage-service` | Optional executable |
| `suite-services/render/` | `suite-render-service` | Optional executable |

Inside a crate, use descriptive module, type and function names such as `panels`, `TransportBar` and `seek_to_frame`. Keep the suite prefix at package boundaries.

### Library boundaries

| Owner | Responsibility | Example client |
| --- | --- | --- |
| `crates/core/` | Time and project records underpin editing commands, undo rules and review decisions. Storage validates and commits changes against identified revisions in either storage mode. | An inspector opens a saved cut without a UI or media decoder. |
| `crates/media/` | Map sources and proxies, request frames and sample ranges, cache results and schedule playback against audio. | An ingest tool generates proxies without changing the cut. |
| `crates/gpu/` | Share [device resources and diagnostics](#gpu-infrastructure) across providers, rendering and presentation. | A decoder and a compositor can check whether they can share a surface before either reserves memory. |
| `crates/rendering/` | Describe the render once. CPU and GPU backends execute [shared effects, color transforms and compositing](#shared-gpu-effects-pipeline). | A render worker resolves a pinned snapshot and reports missing inputs. |
| `crates/vfx/` | Share portable scene records and evaluation. Keep [native authoring and plug-in hosting](#standalone-effects-application) in `suite-vfx`. | A VFX artist prepares a replacement while the editor plays the accepted render. |
| `crates/audio/` | Process samples, route buses and mix sound. The project retains separate audio-edit and mix revisions. | A mixer rides a fader without moving a clip. |
| `crates/interchange/` | [Read external formats, translate into shared models and report losses](#shared-project-interchange). | A sound editor checks channel mappings and sample positions during an AAF handoff. |
| `crates/providers/` | Implement media requests with FFmpeg, browser WebCodecs or optional camera providers. | The desktop opens an original and the browser seeks its indexed proxy. |
| `crates/ui/` | Apply the design system to Rune Kit and custom controls. Share views and interaction conventions between hosts. | A reviewer uses the editor’s comparison viewer with fewer actions enabled. |
| `crates/automation/` | Expose permitted queries and commands to tools and reusable workflows. | The CLI and an MCP client can inspect the same pinned review. |
| `suite-editor/apps/` | Select providers, supply input, windows, storage access and device output. Keep focus, layout, personal undo history and drafts local to the session. | A browser arranges panels within a page while a desktop user detaches a monitor. |

Keep dependencies one-way. The project libraries must work without a UI, FFmpeg or camera SDK. A client that understands only the mix must preserve other records and [refuse unsafe edits](project-format.md#dependencies-and-extensions). Browsing takes no ownership. A linked ripple requires one commit covering picture and audio edit, even if a different application initiated it.

**Shared playback.** Both hosts use `suite-playback` to schedule frames against the audio clock and discard late results after a seek. It uses `suite-media` to map a request to the original or a proxy and `suite-cache` to reuse frames for the selected revisions. The host connects a suitable decoder to the media interface and supplies device output. A Rune monitor can request the same frame on both hosts without pulling native SDKs into WASM.

Keep Rune dependencies within the UI crates and graphical hosts. A headless export can use the same source mapping and rendering libraries while requesting every frame independently of the playback clock.

### Shared media cache

**First candidate.** Test the FX fork’s cache before introducing another implementation. Trace the same EXR frame through FX preview, editor playback, a thumbnail and a filmstrip. Share source decoding where keys match. Distinguish processed results by revision, channels, transform, alpha, resolution and quality. Change a mask, cancel an earlier seek and evict the preview. Check which entries survive and that a retained publication stays readable.

**Proposed ownership.** Use one Rust library, `suite-cache`, for bins, timelines, monitors and render workers. The [folders under cache](#repository-layout) are modules within that library. `suite-media` maps requests to sources and proxies, media analysis computes waveform peaks and the render graph supplies processed images. Rune describes [what is visible](../HANDOFF.MD#thumbnails-and-filmstrips-in-rune) and displays results asynchronously.

| Tier | What to keep and release |
| --- | --- |
| GPU memory | Textures for visible tiles and active playback. Release only after the last consumer and GPU operation finish. |
| RAM | Recently decoded thumbnails, nearby filmstrip samples and waveform blocks. Reserve capacity for playback so a large bin cannot displace the working frames. |
| Local storage | Compressed previews, waveform peaks and selected render results. Share verified entries across authorized desktop projects and apps for the same user. Browser hosts use their own quota-limited storage and mapped proxies. |

**When a preview can be reused**

- **Source thumbnail.** Match verified media identity and revision, stream, representation and time map, exact source frame or timestamp, dimensions, orientation, RAW interpretation, baked color transforms and generator version. A rename can reuse the image. A filename alone cannot establish a match. Keep any chosen poster time separate from the disposable pixels.
- **Timeline filmstrip.** Map visible positions through trims, retimes and the selected angle. Assemble strips from individual samples so a zoom change can reuse matching frames and request only missing ones. A source strip can reuse bin thumbnails. For a rendered strip include the placement’s resolved effect, grade, composite and output dependencies. Recompute affected ranges including temporal neighbours. An effect change leaves source thumbnails usable.
- **Waveform.** Match the recording revision, channel, source sample range, peak resolution and analysis settings. A picture-only trim can reuse the same sound data.

**Scheduling.** Use the shared background job queue for poster frames on import when background generation is enabled. Protect playback deadlines, then prioritize visible bins, hover requests and timeline ranges over prefetching nearby frames and processing the remaining import queue. Combine identical requests. Drop obsolete work when no consumer needs it. A late result may populate its original entry but can update a view only if the item, revision and full preview request still match.

**Storage and recovery.** Bound each tier independently. Coordinate writers per entry, publish only complete results and discard corrupt or interrupted entries. Evict least recently used idle entries first. Keep a matching cached image when media goes offline while space permits. Label it offline and never use it as relink evidence or a delivery source. A missing cache drive or browser eviction should fall back to memory and regeneration where possible.

**Settings → Media Cache** controls location, usage by category, limits, quality, background generation and selective cleanup. Keep disposable data outside [both project modes](project-format.md#preferences-jobs-and-derived-results) and separate from [installed components](#cadence-component-manager). Cleanup must spare originals, managed proxies, accepted work and [retained review evidence](project-format.md#proxy-edits-and-review-evidence). Choose storage format, default budgets and prefetch distances after the [media cache trials](../ROADMAP.md#shared-media-cache).

### When to add shared libraries and services

These are proposed locations. Keep a feature with its first consumer until a second workflow needs it, a dependency needs isolating or a service must run independently. Use the [roadmap](../ROADMAP.md#when-to-expand-the-workspace) to decide when to test each boundary.

| Location | First use and reason to separate it |
| --- | --- |
| `crates/core/settings/` | Share user preferences and defaults when the gallery and editor need the same controls. Hosts store local choices. Resolve any setting that affects a saved result into an explicit project value. |
| `crates/core/keymap/` | Start with the editor’s shortcut bindings. Extract `suite-keymap` when a second surface needs the same profiles, scope rules and conflict checks. Keep Rune events, platform reservations and text input in the host. |
| `crates/core/proof/` | Evaluate `suite-proof` when caption or transcript editors need spelling suggestions. Use the [language of the text](#suite-wide-localization) and allow editing with no dictionary installed. |
| `crates/core/jobs/` | Share queueing, progress, cancellation and retry across transfers, indexing and proxy generation. Give each job an identity and pinned inputs. Playback keeps its own deadline-sensitive scheduler. |
| `crates/core/components/` and `crates/core/downloads/` | Introduce the [Cadence Component Manager](#cadence-component-manager) with the first optional speech model. Start with fictional states in the Rune gallery. |
| `crates/core/plugins/` | When a third-party effect needs discovery, describe its identity, version, capabilities and availability. Keep native loading and process isolation in the host. Test missing and incompatible versions before selecting a plug-in format. |
| `crates/core/collaboration/` | Share claim, ownership generation and reconnect rules across clients. Storage enforces these at commit. A presence indicator never grants permission to write. |
| `crates/media/catalog/` | Index source observations for search and relinking. Rebuilding an index must preserve bin membership, source identities and deliberate relinks. Evaluate the [Craft Libs catalog candidates](#what-to-reuse-from-craft-libs) with the [multi-file clip exercise](#avid-mediafiles-and-multi-file-clips). |
| `crates/media/analysis/` | Compute audio waveform peaks and candidate shot boundaries once for reuse across timeline, bins and background tools. Key results by source revision, range, channel and analysis settings. |
| `crates/rendering/scopes/` | Compute video waveform, histogram and vectorscope data at a declared point in the color pipeline. Pass measurements to Rune. Compare CPU and GPU results on known signals before sharing the implementation across monitors. |
| `crates/rendering/tracking/` | Share motion estimation and evaluation when color and VFX both use a track. Preserve source range, coordinate mapping and confidence where available. Each department owns its corrections and chosen revision. |
| `crates/interchange/final-cut-pro/` | Start with the [FCPXML multicam exercise](#6-what-can-interchange-actually-promise). Give each dialect and version its own mapping and loss report. Share parsing utilities only where the rules agree. |
| `crates/providers/arri/` and `crates/providers/sony/` | Follow the [camera trials](#camera-raw-support) independently. Keep command-line conversion, interactive SDK access and distribution rights separate. Retain the proxy path when a provider is missing. |
| `crates/ai/` | Start `suite-ai` with [optional transcription](#local-transcription-and-word-alignment). Media analysis supplies inputs, jobs track progress and the host supplies the runtime. Keep ordinary editing and deterministic recipes usable without a model. |
| `suite-services/` | Deploy collaboration, storage or render workers independently when a second machine needs them. Keep the local editor and CLI usable offline. |

**Service boundaries.** A collaboration service can coordinate shared sessions. A storage service can expose authorized snapshots and media ranges. For writes, designate one authority that checks ownership and base revisions as part of the commit. A render worker consumes pinned inputs and returns a verifiable artifact. It cannot change the selected cut or approve its own delivery. A disconnected client must [resolve an uncertain save](project-format.md#collaboration-and-interruption) before retrying.

**Open choices.** Which jobs can safely resume after restart? Which plug-ins require a separate process? Which models can run locally on each host? Decide on a remote inference option only after defining what media may leave the workstation and who can authorize it.

### Cadence Component Manager

**Proposed boundary.** A user installs a speech model once and can use it from any compatible desktop app in the suite. The Component Manager answers “What can I use here?” and manages installed versions. The download manager moves bytes. Each feature decides whether it can use the result. Start with [Whisper](#local-transcription-and-word-alignment), then exercise a spelling dictionary and [camera provider discovery](#optional-camera-components).

| Location | Responsibility |
| --- | --- |
| `assets/manifests/` | Describe each release by stable component ID, version, publisher, source, terms, platform, dependencies, sizes, verification data and installation route. Keep downloaded files and the user’s inventory outside the repository. |
| `crates/core/components/` | Resolve compatible releases, show requirements, record the user’s choice, coordinate installation and track active, retained and externally managed versions. Ask the relevant model, language, camera or plug-in adapter to check actual capabilities. |
| `crates/core/downloads/` | Use the shared job queue for transfer progress, pause, cancellation and retries. Limit concurrent requests and bandwidth. Resume only if the source still identifies the same file. Deliver staged files to the manager for verification. |
| `crates/ui/components/` | Present one [Rune view of the inventory and jobs](../HANDOFF.MD#component-manager-in-rune) in Settings and in prompts opened by individual features. |
| Hosts and `crates/core/settings/` | Store per-user preferences for download limits and the component location, including external drives. Hosts supply network, storage, permissions and coordination between processes. |

**Installation and recovery**

1. **Choose a route.** Explain what the action enables, its source, terms, dependencies and space required before downloading. Support verified offline import, locating an existing installation and a vendor handoff. For vendor-managed tools, report availability and direct maintenance to the vendor. Opening a project only checks availability. A project cannot supply trusted download locations or authorize installation.
2. **Coordinate desktop apps.** Share a per-user inventory. Lock each release and platform variant across processes, recheck the inventory under the lock and let a second requester observe the existing job. Cancelling one request leaves other consumers attached. Serialize inventory changes. Start without a daemon. If the owning app exits, let another host recover the staged job after acquiring ownership.
3. **Verify and activate.** Budget space for staging, unpacking and rollback. On a missing drive or insufficient space, pause and explain how to recover. Authenticate release metadata, verify file hashes and required signatures, then check compatibility before activation. Apply the same checks to local imports. Switch to a complete version in one step. After interruption, retain the last working version and recheck staged files before resuming.
4. **Update and remove.** Show affected apps, dependent components and reclaimable space. Defer removal while a version is in use. Support rollback to a verified compatible version where permitted. Cleanup distinguishes incomplete transfers from retained releases. Keep inventory and job state outside [project history](project-format.md#preferences-jobs-and-derived-results). If a pinned input disappears, report the missing version and retain usable transcripts, proxies and published renders. Never silently substitute a newer input for an approved snapshot.

**Host boundaries and open choices · 18 December 2026.** Share catalog interpretation, compatibility rules and job states in Rust. Evaluate [reqwest](https://docs.rs/reqwest/latest/reqwest/) and [Tokio](https://docs.rs/tokio/latest/tokio/) on desktop and [Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) with browser storage for web resources. The browser has its own inventory and quota. Offer only supported packs there, with proxy or desktop alternatives for native providers. Before remote catalog updates, evaluate [The Update Framework](https://theupdateframework.io/docs/overview/) for signed metadata and protection against stale releases. Decide how to recover abandoned jobs and keep older versions before enabling automatic cleanup.

**Paper check.** Two apps request the same dictionary. Close the app that started the transfer halfway through. The other should recover one job, verify one copy and report the same version when the first app reopens. Later, consider color configurations, LUTs, fonts, presets and templates using the same inventory. Plug-in discovery and execution still belong to the plug-in host.

### Suite-wide localization

**Proposed split.** Cut, FX and the browser share a Rust message lookup library, `suite-i18n`, and translation files called *message catalogs*. Keep each catalog with the controls that own its messages. Package the shared resources at the same revision as the library code. Keep the library usable without Rune, filesystem access or an open project. The host selects a locale and supplies the catalogs for the views it ships.

| Resource | Who uses it |
| --- | --- |
| `assets/locales/<locale>/common.ftl` | Shared controls, transport, file operations, errors and accessibility text. A correction to Play reaches every monitor. |
| Feature catalogs | Keep `review.ftl` in `suite-libs`, `editor.ftl` in `suite-editor` and `compositor.ftl` in `suite-vfx`, each under `assets/locales/<locale>/`. Both editor hosts consume the same messages. |
| `assets/locales/glossary.md` | Translator guidance on terms such as bin, trim and handle. Explain the distinction between Save, Publish, Accept and Approve with examples. |
| `assets/language-data/<locale>/` | Bundled spelling and hyphenation resources and notices where permitted. Use the [Component Manager](#cadence-component-manager) for optional dictionaries and translation packs. Personal additions stay in user settings. |

**Message identity.** Use stable, namespaced keys such as `transport-play` and `transport-stop`. Give different meanings of “Record” separate keys for the record monitor and the recording action. Translate whole messages with named values and plural rules. A shared key has one owner. Give deliberate wording differences their own keys so a Cut catalog cannot silently change an FX label.

**Selection and fallback.** Offer System and an explicit language choice in suite preferences. Desktop apps can share a local choice. A browser stores its own. In System mode use the host’s ordered language preferences. Match supported BCP 47 tags and fall back per message, for example `pt-BR` → `pt` → bundled English. Preserve an explicit script, so `zh-Hant-HK` can use `zh-Hant` before English. Offer a locale only after checking fonts, direction and layout in that host. A missing translation should leave the control usable offline.

**Keep language at the display boundary.** Services return stable result codes and typed values. Translate menu text, palette entries, recipe descriptions and errors where people read them. Keep command IDs, shortcut bindings, MCP fields, recipe arguments and [project content](project-format.md#preferences-jobs-and-derived-results) independent of that choice. Localize ordinary numbers and dates while preserving exact rates, sample positions and timecode notation. Isolate mixed-direction names and paths for display without changing their stored characters.

**Recommendation · 18 December 2026.** Prefer [Mozilla Fluent](https://projectfluent.org/fluent/guide/) and the Rust `fluent-bundle` crate behind `suite-i18n`. Stable message IDs survive English copy edits. Translators can group a control’s label and help text and choose grammatical variants within a message. Borrow [Craft’s catalog split and checks](#what-to-reuse-from-craft-libs). Craft also supports ID lookup and has [browser-specific handling](https://github.com/storytold/craft-libs/blob/a754ce614e68eaa6f767c8ede383085666f89264/crates/i18n/README.md) for locale detection and formatting data. Its ready-made formatting and fallback are the main reasons to reconsider it.

**Rust and WASM.** A [Fluent bundle](https://docs.rs/fluent-bundle/0.16.0/fluent_bundle/bundle/struct.FluentBundle.html#locale-fallback-chain) holds one locale’s messages. Have `suite-i18n` search successive bundles for missing messages. The browser host supplies language preferences, as illustrated by the [i18n-embed web requester](https://docs.rs/i18n-embed/latest/i18n_embed/). Keep English available offline and load only the selected locale and its fallbacks. Check the same transport, plural counts and mixed-script filenames on Rune desktop and WASM. Measure startup and compressed size and verify number and date formatting separately. Cadence has yet to run this comparison.

Keep checks in `tools/locales/` separate from runtime lookup. Report duplicate keys, missing English messages, mismatched arguments and incomplete locale coverage.

### Local transcription and word alignment

**Proposed desktop workflow.** Follow [FilmCraft’s download flow](https://github.com/storytold/filmcraft/blob/2b73242aa68e6e0dfee1e53066547fbc05d78a3a/docs/transcripts.md#models). Offer **Download and Transcribe** beside a missing recognizer and **Improve word timing** for a separate aligner. Show the publisher, version, languages, download size, disk requirement, source and terms for each selection. Explain that the download fetches weights and audio stays local. Opening a project never starts a download.

1. **Install once per user.** Ask the [Component Manager](#cadence-component-manager) for the selected release. The speech adapter checks the model against its runtime and reports supported languages. Keep the aligner independently installable.
2. **Recognize speech.** Start with Whisper, then compare Parakeet on supported languages. Pin the recording revision, stream, channel, source sample range and language choice when the operator starts the job. Retain the mapping through any resampling. Return editable draft words and initial timings.
3. **Align known text.** Offer Qwen3-ForcedAligner for supported speech, including corrected transcripts. Pin the text revision too. Split long recordings at suitable pauses and map each chunk back to the recording. Preserve the original wording. Keep prior timings where available and flag unmatched units for review. Compare [runtimes and timing accuracy](component-review.md#speech-models-and-timing) before enabling alignment by default.
4. **Review and accept.** Preserve [accepted words and source intervals](project-format.md#preferences-jobs-and-derived-results) independently of model installation. Recheck the source and transcript before attaching a result. An operator can compare a stale result against its original inputs. Caption creation and timeline edits require their own decisions. The browser initially reads, searches and corrects transcripts without loading inference engines or uploading audio for recognition.

### First Rune workspace

The [Rune handoff](../HANDOFF.MD#starter-workspace) maps the shared gallery and editor work. FX begins with its [egui baseline](vfx-port.md#incremental-port) and adopts shared controls as each workflow is ready. The format and rendering efforts can add their own crates in parallel. Begin with the gallery, then assemble the shell with in-memory examples before connecting storage or codecs.

| Location | First responsibility |
| --- | --- |
| `suite-libs/apps/gallery/` | Display the actual shared controls independently of the editor. Exercise focus, offline, read-only and error states using fictional examples from `fixtures/ui/`. |
| `suite-editor/apps/desktop/` and `suite-editor/apps/web/` | Host the same views with platform-specific input and presentation. Initially use the web host to check components under WASM. The full browser workflow comes [later](../ROADMAP.md#cadence-in-the-browser). |
| `crates/core/time/` | Supply exact rates, sample positions and timecode labels to the UI and other libraries without depending on Rune. |
| `crates/core/i18n/` | Resolve [shared messages](#suite-wide-localization) for the gallery and web host. Start with English and an artificially expanded test locale using the same widgets. |
| `crates/ui/design/` | Define type, color, spacing, theme and icon conventions using shared `assets/fonts/` and `assets/icons/`. |
| `crates/ui/widgets/` | Apply those conventions to reusable buttons, fields, menus, meters and custom interactions. |
| `crates/ui/workspace/` | Compose widgets into docking, tabs, split panes, focus navigation and a command palette. Accept panels supplied by the application. |
| `suite-editor/crates/editor/` | Assemble the Cadence shell, panels, menus and shortcuts. Translate gestures into shared editing commands and display their outcomes. |

Within `suite-editor/crates/editor/src/`, keep `lib.rs` and `shell.rs` alongside `commands/`, `shortcuts/`, `state/`, `layouts/`, `dialogs/` and `panels/`. Start the panels with `project/`, `source/`, `record/` and `timeline/`. Add `inspector/`, `effects/`, `mixer/`, `color/`, `captions/` and `export/` when their workflows arrive.

Introduce `suite-viewer` for reusable monitor presentation and `suite-timeline` for lanes, rulers and gestures as those views take shape. For example, the timeline view reports a proposed trim. The editor panel supplies the selected placement and revision, and `suite-editing` decides whether the change is valid. A future sound application can use the same view with its own commands. Shared controls never depend on `suite-editor`.

## Suite-wide automation

**Proposed direction.** Give every Cadence application access to the same [queries and commands](automation.md). The host selects the capabilities available for the current application, user and project. A future sound editor can expose mix operations while a browser reviewer can inspect a published snapshot. Audio automation curves remain part of the mix.

From the [first Rune panels](../HANDOFF.MD#commands-from-day-one), keep local interactions in the view. Route project actions from menus, shortcuts, the palette and gestures to the shared editing and review libraries. The CLI, [Model Context Protocol (MCP) server](mcp.md) and [recipe runner](recipes.md) reach those same operations through `suite-automation`. The domain libraries own validation, transactions and undo rules. They can operate without Rune, MCP or an AI model.

Keep the server and protocol dependencies out of the gallery, browser and project libraries. Begin with read-only inspection after the first offline edit, using the independent reader. The [roadmap](../ROADMAP.md#automation-and-recipes) stages writes, recipes and optional scripting separately.

## Choosing shared components

Start with [the Rust-first component comparison](component-review.md). Keep timeline decisions, version resolution and command validation in portable Rust. Evaluate existing libraries against the pinned FilmCraft behaviour on the same production examples. A native dependency needs a specific advantage, a narrow host boundary and a plan for clients that lack it. Treat GPLv3 as a research assumption pending the [distribution review](component-review.md#distribution-checks).

## What to reuse from Craft Libs

**Starting set for FX and Link.** Preserve the connected Craft Libs crates required by the FX lead’s working configuration, including transitive dependencies, features, tests and notices. Record the matching revisions of the fork, connector and libraries before changing versions. Import the cleared set into `suite-libs` with its layout intact where practical. Use `ports/craft-libs/` only if the source tree needs isolation. Keep original package names until a separate rename is useful. Exclude native-only dependencies from portable builds.

For overlap with existing suite code, compare one consumer and its tests before consolidating. Keep one owner for each public operation. For example, translate the inherited clock to exact suite time at the boundary before changing either implementation. Preserve a working revision for rollback. The table below guides additional reuse beyond the required set.

**Source review.** [FilmCraft 0.21.1’s manifest](https://github.com/storytold/filmcraft/blob/2b73242aa68e6e0dfee1e53066547fbc05d78a3a/Cargo.toml) already pins Craft Libs at `a754ce61`. The table uses that revision except for the separately pinned interchange review. Evaluate them independently of FilmCraft’s native project format.

| Candidate | Proposed use and limit | Potential Cadence consumers |
| --- | --- | --- |
| [`craft-time`](https://github.com/storytold/craft-libs/blob/a754ce614e68eaa6f767c8ede383085666f89264/crates/time/README.md) and [`craft-timeline`](https://github.com/storytold/craft-libs/blob/a754ce614e68eaa6f767c8ede383085666f89264/crates/timeline/README.md) | Evaluate timecode, rational rates, playback clock, frame cache and snapping. Verify that the [documentary’s five-frame move](production-exercises.md#1-a-documentary-relink) plus offset lands at sample 8,248. Keep the file format independent of the internal tick rate and UI widgets. | `suite-time`, `suite-editing`, `suite-playback` |
| [`craft-frame`](https://github.com/storytold/craft-libs/blob/a754ce614e68eaa6f767c8ede383085666f89264/crates/frame/Cargo.toml), [`craft-color`](https://github.com/storytold/craft-libs/blob/a754ce614e68eaa6f767c8ede383085666f89264/crates/color/Cargo.toml) and [`craft-color-transform`](https://github.com/storytold/craft-libs/blob/a754ce614e68eaa6f767c8ede383085666f89264/crates/color-transform/Cargo.toml) | Check pixel layouts, range, transfer functions, HDR metadata and LUT handling across decode, display and export. | `suite-frame`, `suite-color` |
| [Project and interchange libraries](#interchange-sources-and-migration) | Compare the separately pinned reader candidates with the working forks. Keep one shared implementation of each proven mapping. | `suite-interchange` and format adapters under `crates/interchange/` |
| [`craft-media-catalog`](https://github.com/storytold/craft-libs/blob/a754ce614e68eaa6f767c8ede383085666f89264/crates/media-catalog/README.md), [`craft-sniff`](https://github.com/storytold/craft-libs/blob/a754ce614e68eaa6f767c8ede383085666f89264/crates/sniff/Cargo.toml) and [`craft-raw`](https://github.com/storytold/craft-libs/blob/a754ce614e68eaa6f767c8ede383085666f89264/crates/raw/Cargo.toml) | Investigate Broadcast Wave and OP-Atom identification, file detection and DNG parsing. Present ambiguous matches to the operator. | `suite-catalog`, `suite-media`, `suite-raw` |
| [`craft-audio-dsp`](https://github.com/storytold/craft-libs/blob/a754ce614e68eaa6f767c8ede383085666f89264/crates/audio-dsp/README.md) and [`craft-asr`](https://github.com/storytold/craft-libs/blob/a754ce614e68eaa6f767c8ede383085666f89264/crates/asr/Cargo.toml) | Evaluate metering, pan and individual processors first. Keep routing, automation ownership and mix history in Cadence. Assess Whisper and consent-based downloads separately for [local transcription](#local-transcription-and-word-alignment). | `suite-dsp` for audio processing, `suite-ai` for transcription |
| [`craft-atomic`](https://github.com/storytold/craft-libs/blob/a754ce614e68eaa6f767c8ede383085666f89264/crates/atomic/Cargo.toml) | Assess local replacement and interruption handling. A single-file primitive cannot establish [safe multi-record commits](#7-is-the-storage-design-safe-enough-to-share). | `suite-storage` |
| [`craft-i18n`](https://github.com/storytold/craft-libs/blob/a754ce614e68eaa6f767c8ede383085666f89264/crates/i18n/README.md), [`craft-i18n-build`](https://github.com/storytold/craft-libs/blob/a754ce614e68eaa6f767c8ede383085666f89264/crates/i18n-build/README.md) and [Craft catalogs](https://github.com/benandez/craft-i18n/blob/f6bf38b4737a2ad98b571baa2f33fa7904981c2b/README.md) | Borrow the separation of lookup, packaging and shared versus app messages. Reuse cases for script fallback, plurals and bidirectional text. Craft’s TSV files often use English text for lookup and allow app overrides. Cadence needs stable keys and explicit ownership. | `suite-i18n` and `tools/locales/` |
| [`craft-proof`](https://github.com/storytold/craft-libs/blob/a754ce614e68eaa6f767c8ede383085666f89264/crates/proof/src/lib.rs) and [language data](https://github.com/benandez/craft-i18n/blob/f6bf38b4737a2ad98b571baa2f33fa7904981c2b/language-data/README.md) | Evaluate the Rust Hunspell reader separately from the word lists. Check coverage and redistribution terms for each language. If the text language is unknown, ask before applying language-specific advice. | Optional `suite-proof` |
| [`craft-keymap`](https://github.com/storytold/craft-libs/blob/a754ce614e68eaa6f767c8ede383085666f89264/crates/keymap/src/lib.rs) and its [dependencies](https://github.com/storytold/craft-libs/blob/a754ce614e68eaa6f767c8ede383085666f89264/crates/keymap/Cargo.toml) | Borrow scope, layout and conflict tests. The crate includes Craft host and UI dependencies even with egui disabled. Assess a small extraction before adopting it wholesale. | Editor shortcuts, later `suite-keymap` |
| [`craft-settings`](https://github.com/storytold/craft-libs/blob/a754ce614e68eaa6f767c8ede383085666f89264/crates/settings/README.md) | Borrow migration, backup and damage reporting cases. Separate suite preferences from application layouts so a Cut save cannot overwrite an FX window arrangement. | `suite-settings` and host storage |
| [`craft-media-testkit`](https://github.com/storytold/craft-libs/blob/a754ce614e68eaa6f767c8ede383085666f89264/crates/media-testkit/src/lib.rs) | Share fixture generation and report unavailable tools separately from passing checks. For Cadence’s FFmpeg path, use independently specified frame numbers, sample impulses and color patches as references. Comparing two FFmpeg outputs alone could hide the same error. | Development only in `tools/media-testkit/` |

**Additional candidates.** Prefer a pinned dependency for a self-contained library. Extract a small routine with its tests when the dependency would bring in an unwanted subsystem. Record the source revision, modifications, [notices](https://github.com/storytold/craft-libs/blob/a754ce614e68eaa6f767c8ede383085666f89264/NOTICE), asset terms, transitive dependencies and test coverage for each choice.

For example, [`craft-media-source`](https://github.com/storytold/craft-libs/blob/a754ce614e68eaa6f767c8ede383085666f89264/crates/media-source/Cargo.toml) pulls in its audio, video and container libraries. The AAF reader also depends on `craft-audio` and `craft-media`. Check whether these dependencies are justified for interchange while FFmpeg handles general codecs. Keep the Cadence project model, storage and collaboration rules independent of Craft’s interchange model and `.fcproj` migrations. Develop editor effects incrementally. Keep the [EffectCraft port](#standalone-effects-application) in a separate application.

## Shared CPU/GPU media and rendering

**First candidate.** Trace the [FX fork and connector](vfx-port.md#first-joint-check) before building a second GPU backend. The FX lead proposes reusable device, cache and rendering operations. The library and editor maintainers check the portable interfaces together. Measure compatibility with FFmpeg, optional camera RAW, CPU fallback and the Rune monitor independently.

**First implementation priority alongside Rune and the format.** Start with a short sequence, a CPU reference and one accelerated path. [FilmCraft compares its GPU compositor against a CPU reference](https://github.com/storytold/filmcraft/blob/2b73242aa68e6e0dfee1e53066547fbc05d78a3a/docs/architecture.md#L17-L18). Evaluate that approach before expanding the effects library. A GPU-rendered interface alone tells us little about decoding, compositing or encoding performance.

| Stage | What the shared libraries own |
| --- | --- |
| Resolve a request | Take a consistent selection of revisions, a sequence position or audio sample range, and an output target. Resolve source ranges, channel maps, development settings and transforms once for the job. |
| Decode | Request timestamped frames and audio from FFmpeg, a camera provider or a browser proxy decoder. Describe each picture’s dimensions, precision, color metadata and available planes or opaque frame handle. Keep sample positions exact across seeks. |
| Process | Start with scaling, color conversion and blending. Keep compatible frames on the same device where practical. Make uploads, downloads and GPU copies explicit when a stage needs a different representation. |
| Present or export | Feed Rune monitors, scopes and a headless encoder from the same resolved inputs. Apply each target’s output transform once. During playback follow the audio clock. During export produce every requested frame and sample or report failure. |

**Capabilities and fallback.** Check decode, processing, presentation and encode separately for the actual hardware, driver, codec profile and pixel format. A hardware decoder can feed a CPU compositor, and a software decoder can feed a GPU compositor. Compare total latency and transfer cost. If a device fails, discard incomplete work and retry from the same revisions on a compatible path. If the required precision or effect is unavailable, report it and stop the affected delivery. Never silently substitute a proxy or omit a transform.

**Frame lifetime.** Track which device owns a buffer, when writing finishes and when every consumer has released it. A decoder must wait for outstanding GPU reads before recycling that memory. Bound host and device caches separately. Key cached results by the relevant input revisions, time, processing choices and output description. Keep device handles and caches local. Retain render settings and processing dependencies with the [delivery](project-format.md#recovery-copies-and-conversion).

**First comparison.** Use the [picture-only trim](../ROADMAP.md#first-trim-saved-from-rune) to compare the same source frames before display transforms. Require exact source selection and sample positions. Set pixel tolerances by format and transform before comparing images. Record copies, wait times, memory use and missed presentation deadlines. Repeat after a seek and a device failure. Which operations can share a texture safely, and when is a copy cheaper than waiting?

### GPU infrastructure

**Proposed split.** A decoder, renderer and encoder may use different APIs on the same machine. Give each stage a choice of device and an explicit handoff. The [scaffold](#repository-layout) groups reusable device services under `crates/gpu/`. Start related services as modules together. Use the `suite-gpu-` prefix when a service needs its own package. Reserve `suite-render-gpu` for executing the render graph.

| Boundary | Decision and first check |
| --- | --- |
| Frame contract · `media/frame/` | Describe exact source time, dimensions, planes and strides, sample type, bit depth, range, chroma siting, primaries, transfer, matrix and alpha mode. Distinguish encoded NV12, P010 and 4:2:2 video from linear RGBA16F or RGBA32F working images. Identify host pixels or an opaque device resource with owner, generation and readiness. Provide a CPU recovery route by transfer or re-decoding the same input. |
| Codecs · `providers/` | Start with FFmpeg, camera adapters and browser WebCodecs. Use `hardware/` for direct codec access when measurements justify it. Compare VideoToolbox on macOS, Media Foundation on Windows and VA-API on Linux as candidates. Keep native handles and unsafe bindings in their adapters. Test hardware decode with software encode and the reverse. |
| Interoperability · `gpu/device/`, `surfaces/`, `synchronization/` | Check adapter identity, format support and import permissions at each boundary. Prefer a compatible shared surface, then a device copy, then an explicit CPU path. Require producer completion before reading and release by every consumer before reuse. Reject obsolete generations after a seek, reset or device loss. |
| Processing · `gpu/conversion/` and `rendering/gpu/` | The color library declares the transform. Conversion kernels unpack planes and implement the requested conversion. The renderer chooses compatible shaders for ordered effects and compositing. Share implementations where timing, color and alpha semantics agree. Each app owns authoring, specialized operations and workflow decisions. |

**One budget per adapter.** Track actual usage and pending reservations across decoder pools, preview textures, effect intermediates, caches and encoder inputs. Account for unified memory once. During editing, protect playback and trim speculative work first. During export, reserve output surfaces and release idle preview resources. The [media cache](#shared-media-cache) evicts its own idle entries within the remaining allowance. Never reclaim a live buffer. If a full-quality job cannot fit, retry an equivalent path or explain the limit.

### Preview scheduling and measurement

**Keep interaction responsive.** `media/playback/` owns the audio clock. `media/preview/` prioritizes visible frames, coalesces scrub requests and drops superseded work. Update the playhead and inspector without waiting for a render. Notify Rune when a matching frame is ready. Let the host request adaptive, responsiveness-first or accuracy-first scheduling. Only **Auto** resolution may lower preview resolution under load. Preserve manual settings, restore paused quality at rest and keep export independent of preview choices.

**Measure from the first frame.** Use `gpu/diagnostics/` to record the selected path and fallback reason per stage. Separate CPU upload and readback bytes, device copies, queue waits, GPU execution time and end-to-end latency. Distinguish unmeasured counters from measured zero. Compare the same frame range before and after a change. Record adapter, driver, build, source format, preview settings and competing workload.

**Proposed benchmark.** Start with 5–10 tracks or layers at 1080p in a release build. Report large timelines and demanding 4K scenes separately. Measure idle redraws, median and 95th-percentile input latency, preview delay, missed deadlines, audio drift, peak memory and export throughput. At 30 fps a frame lasts about 33.3 ms. A linked request can already be late when the reply arrives, even if the final GPU wait is short. Time both and measure presentation separately.

### Shared GPU effects pipeline

**Provider evidence · 18 December 2026.** FFmpeg documents [hardware frame mapping and transfers](https://ffmpeg.org/doxygen/trunk/hwcontext_8h.html) and [accelerated filters](https://ffmpeg.org/ffmpeg-filters.html#scale_005fcuda) such as `scale_cuda`. Its [CUDA overlay](https://ffmpeg.org/ffmpeg-filters.html#overlay_005fcuda) requires CUDA frames with matching underlying pixel formats. [Blackmagic documents GPU decoding](https://www.blackmagicdesign.com/products/blackmagicraw) in its RAW SDK. These capabilities give us operations to try. Direct sharing with the Cadence renderer and end-to-end speed on each device remain untested.

**Proposed frame path.** Keep frames on the GPU across consecutive compatible stages. One render plan serves playback, scopes and headless export. For a shot with a replacement composite and a finishing grade, use this order unless the saved operation order specifies otherwise.

1. **Decode or develop.** Ask the FFmpeg or camera RAW provider for a hardware surface compatible with downstream processing. Record which RAW adjustments and transforms the provider applied. Accept CPU pixels when necessary. A batch conversion produces a new representation with its own identity.
2. **Import and normalize.** Check device, surface type, planes, bit depth, range, color space and alpha convention. Prefer direct import when safe, then a device-side copy or conversion. If only CPU pixels are available, upload once for the GPU stages. Convert to the required working space, skipping transforms already baked into the input.
3. **Process.** Evaluate the ordered effects, composite and grade with reusable GPU buffers. Keep scene-linear blending and display-referred adjustments in their declared spaces. Retain the extra source frames that a temporal effect needs. Respect synchronization and memory limits when reusing buffers.
4. **Deliver.** Branch from the last common result. Tap scopes at the requested stage. Apply each monitor or delivery transform once, then pass a compatible surface to Rune or the hardware encoder. Download only where a consumer requires host pixels. A GPU copy still counts as a copy.

**Fallback and measurement.** Compare a continuous GPU path with an explicit CPU round trip. If an effect requires CPU processing, group adjacent CPU stages where the saved order allows. Count transfers and bytes in each direction, device copies, waits, peak memory and end-to-end frame time. For the first compatible decode-to-display path, aim for zero full-frame CPU readbacks after decode. Record any unavoidable boundary and its reason. Test loss of the device mid-frame and invalidate incomplete results before retrying.

**Replaceable providers.** Keep FFmpeg and camera SDK objects inside `crates/providers/`. Exchange frame descriptions and lifetime-managed handles through `crates/media/frame/`. Cadence owns operation meanings, order, color interpretation and output requirements. Use a provider filter only when its precision, sampling, alpha and color behaviour match the requested operation. A future native decoder, SDK or effect implementation can replace one stage independently. Compare the same sources, timing, color, resource use and full pipeline cost before adopting it. Preserve the [original processing dependencies](project-format.md#effects-and-render-dependencies) for older reviews.

### What color and VFX share

Share the image operations used to create a result. Each department publishes its own revisions. The operator using a grade or composite decides which version to accept for a given placement.

| Proposed owner | Shared work | Boundary |
| --- | --- | --- |
| `crates/rendering/core/` | Resolve an ordered render plan, frame dependencies, time and coordinate mappings, required handles and cache invalidation. | Each department supplies its own versioned inputs and operation order. The plan is derived for a job. |
| `crates/rendering/color/` | Interpret color spaces and ranges, evaluate transforms and LUTs, and describe the signal measured by scopes. | Color owns shot matching, looks, corrections and grade versions. VFX declares plate and composite input and output spaces. |
| `crates/rendering/effects/` | Start with resampling, transforms, masks, blur, alpha conversion and blending. Consider shared keying and keyframe interpolation as workflows expand. Consume versioned tracks from `crates/rendering/tracking/` when needed. | Color owns isolation and correction settings. VFX owns layer order, plate replacements, roto work and composite versions. Keep authoring panels and native scenes independent. |
| `crates/rendering/cpu/` and `crates/rendering/gpu/` | Execute the same operation definitions with declared precision and pixel tolerances. | Each backend chooses kernels within the host’s resource budget. Neither decides which department revision to use. |

**Paper exercise.** VFX tracks the doorway in shot B to remove a reflection. A colorist uses the published matte to darken the doorway. Both can reuse the track and mask evaluation. The colorist can feather a local copy without rewriting the VFX source. A revised track or a change in crop prompts comparison against the saved coordinates and frame range. Keep the existing grade on its selected matte until the colorist accepts a replacement. Recompute only dependent results. Check [the separate grade and composite revisions](project-format.md#effects-and-render-dependencies) before introducing a shared tracker or node editor.

### Standalone effects application

**Decision · 18 December 2026.** Start from the FX lead’s GPU-enhanced EffectCraft fork and matching FilmCraft connector. After authorized import, develop independently, preserving provenance, notices and recoverable source revisions. Ongoing upstream merges and compatibility are outside the plan. Continue development in egui with the working scene format. The [target layout](#repository-layout) describes destinations as the code evolves.

**Evidence and tradeoff.** The FX lead reports GPU-resident rendering into FilmCraft, revised caching, expanded EXR support, AEP import and native helper bridges. We have not inspected or benchmarked that revision. Starting there preserves existing work but also carries device and host dependencies. Compare each proposed extraction against [one cleared shot](vfx-port.md#first-joint-check).

| Proposed location | Responsibility during the port |
| --- | --- |
| `suite-vfx/apps/desktop/` · `suite-vfx` | Start with egui. Introduce shared services incrementally. Switch the default shell to Rune once essential workflows pass comparison. |
| `suite-vfx/crates/compositor/` · `suite-compositor` | Keep shot-specific tools here. Port interactions to Rune against the same commands, using shared design, workspace, widgets, viewer and timeline controls. |
| `suite-libs/crates/vfx/composition/` · `suite-composition` | Own portable composition records, editable scene state and shot commands. Keep Rune and the temporary EffectCraft adapter out of the readable model. Delegate translation into render operations to `suite-evaluation`. |
| `suite-vfx/crates/link/` and optional `crates/effectcraft/` | Serve requests from the working renderer. Adapt coupled modules as needed. Keep egui and native project types behind this boundary. |
| `suite-vfx/crates/import/`, `crates/plugins/` and `helpers/` | Keep the AEP importer here during the port. [Move portable parsing and translation](#interchange-sources-and-migration) to shared libraries in steps. Keep AE and OFX plug-in execution in the host. Preserve helper routes for external 3D and splat rendering. Check each provider, platform and distribution permission separately. |
| `suite-libs/crates/providers/exr/`, `media/cache/`, `gpu/` and `rendering/` | Evaluate the inherited reader, cache, device services and image operations. Check EXR parts, named channels, data windows, precision, alpha and color. Keep artistic layer choices in the consuming app. |
| `suite-editor/apps/desktop/` and `crates/editor/src/` | Adapt the FilmCraft receiver to the native host. Editor commands own placement mapping and acceptance. Rune presents results and status. |

**Migration sequence.** Follow the [incremental port](vfx-port.md#incremental-port). Preserve a working reference for each change. Keep one authoritative scene and undo history per active session. An egui panel can invoke a shared operation before its Rune replacement exists. A Rune panel can use a retained operation through the adapter. Neither toolkit owns the project model.

**External tools.** Keep helper execution and recovery in the native host. Record provider identity, version, settings and required inputs with the result. On timeout, crash or missing plug-in, preserve the scene, retire pending frames and identify the unsupported operation. Offer a matching retained render or block incomplete final output. Keep provider binaries and credentials out of projects.

**Adoption check.** Compare timing, edge pixels, alpha, color and resource use against the reference at each step. Before relying on live evaluation for delivery, test a seek, missing provider and fresh reopen with frozen inputs. Retire a path only when retained deliveries can still be identified and any loss of regeneration capability is visible.

### Cadence Link

**First integration.** Bring both ends of the connector into the plan from the start. Reproduce one FX-to-FilmCraft frame, then adapt the receiver to a native Rune preview. Use an in-memory placement while the editor’s project format is designed. Connect the editing engine to that model afterwards. Keep FilmCraft storage, UI and internal project types out of the shared contract.

**Open transport question.** Does the editor run the renderer in process or request frames from another process? Where are the device and queues created? Trace the actual calls and resources before choosing a transport. If the renderer still requires the original host, keep that pair for comparison and use a verified render in Cut until the adapter is ready.

**Frame exchange.** The [request and reply](vfx-port.md#what-crosses-the-connector) bind a resolved source and exact time to a request ID and session generation. Use `core/links/` for revision policy, `media/frame/` for image interpretation and `gpu/` for ownership, readiness and release. A stale reply must release resources without updating the monitor. A frame request never acquires write ownership, accepts a revision or approves it.

**Reference · 18 December 2026.** [Adobe Dynamic Link](https://helpx.adobe.com/premiere/desktop/use-premiere-with-other-apps/working-with-other-adobe-applications/replace-clips-with-a-dynamically-linked-after-effects-composition.html) supports importing a composition, replacing selected clips and seeing updates from After Effects. Cadence proposes a similar workflow with [explicit revision and playback choices](project-format.md#cadence-link-references).

**Send to Cadence FX** prepares a composition from selected placements, preserving original ranges, timing, handles, transforms and the choice of audio. Keep the original cut available. Replace the selection in one undoable Cut edit only after a valid target exists. **Import FX Composition** selects one or more named compositions from a document or project folder. **Edit in Cadence FX** opens the identified scene at the mapped time when authoring is available. Inspecting a link never opens another writer.

| Proposed Rust library | Responsibility and dependency direction |
| --- | --- |
| `crates/core/links/` | Resolve project, composition and output identities to an immutable dependency set. Check cycles, capability requirements and missing targets. An inspector must be able to do this without loading FX or a GPU. |
| `crates/vfx/evaluation/` | Read a selected `suite-composition` revision and translate supported operations into `suite-graph`. Report unsupported nodes or unavailable inputs. Keep legacy evaluation in FX or a worker. |
| `crates/rendering/graph/` | Describe operations, typed image inputs, time dependencies and outputs for Cut and FX. The render core schedules CPU or GPU execution. Keep graph definitions independent of either application and device API. |

Start these responsibilities as modules. Test [live preview and retained playback](../ROADMAP.md#cadence-link) independently. The editor needs only the link resolver and a media reader to play a published render. Rendering with FX closed requires a separate native evaluation check. Aim to reuse that evaluator in FX, Cut and headless exports. The browser consumes mapped proxies without native authoring or transport dependencies.

**Live session.** An explicitly connected FX session supplies preview frames or immutable inputs for local evaluation. Send revision or preview identifiers and affected ranges. A notification alone cannot supply an unsaved scene. Reject out-of-order results and request a fresh snapshot after a missed update. Tag previews by session and generation. On disconnect, label the preview stale and offer the last retained revision. Never use an uncommitted preview for delivery.

**Optional local GPU sharing.** If the existing connector shares surfaces across processes, evaluate that path immediately. Reserve `crates/gpu/ipc/` for reusable transport. Let each process keep its own device and queues. Negotiate the adapter, format and synchronization mechanism before exchanging a surface. Compare at the fork’s native precision and record conversions. Track ownership and completion in both directions by session and generation. On timeout or peer loss, retire outstanding handles and fall back to local evaluation or a verified render of the requested revision. Keep handles out of projects, remote workers and browser messages. Adopt this path only if it beats the simpler alternatives for the same output.

**Failure during Send.** Recheck the Cut placement and its base revision after FX creates the composition. If the placement has changed or the editor lost ownership, leave the edit untouched and show the new FX composition for later linking. Resolve an uncertain save by its operation identity before retrying. Reversing the replacement restores the original clips without deleting the artist’s scene.

**Cache and fallback.** Key frames by the resolved composition and upstream revisions, exact time, operation versions, color pipeline, quality and output format. Reuse unaffected work only when dependencies are proven unchanged. Expand invalidation for retimes, handles and temporal effects, including downstream grades. A render worker can return verified frames when local evaluation is unavailable. A browser can request mapped proxies. Share GPU surfaces across processes only if measured gains justify platform-specific synchronization and lifetime management. Never persist a device handle.

## FFmpeg and playback

**Proposal.** Adapt [FilmCraft’s media source interface](https://github.com/storytold/filmcraft/blob/2b73242aa68e6e0dfee1e53066547fbc05d78a3a/docs/architecture.md#L216-L219) so a monitor, thumbnail worker and exporter can request the same source frame or audio sample range. Select the provider by stream, requested operation and available capabilities. Preserve the original timestamps, channel identities, pixel format and color metadata alongside the decoded data.

Use [FFmpeg 9.1](https://ffmpeg.org/download.html) as the reference for the first evaluation. For interactive playback, keep [demuxing and seeking](https://ffmpeg.org/doxygen/trunk/group__lavf__decoding.html) in libavformat and [decode and encode](https://ffmpeg.org/doxygen/trunk/group__lavc__encdec.html) in libavcodec. Seek to a suitable earlier point and decode forward to the requested presentation time. Evaluate libavutil for hardware frames, libswresample for audio conversion and libswscale for scaling. Use ffprobe for diagnostics and the ffmpeg command line for batch proxies and transcodes.

Cadence schedules playback against the audio clock, selects frames, handles cache invalidation, mixes sound and applies the chosen color pipeline. Test variable frame rates, long groups of pictures, reverse scrubbing and channel mapping. Compare software and hardware results per operating system, build, codec profile and direction. A readable stream does not establish export support.

Compare a minimal build following [FFmpeg’s LGPL checklist](https://ffmpeg.org/legal.html) with a GPL-enabled build for named codec or filter needs. Record enabled encoders and follow the [distribution checks](component-review.md#distribution-checks) before selecting a build.

## Camera RAW support

**Proposed order.** Use SDKs for interactive frame requests where available. Use installed command-line tools for batch conversion, metadata extraction and proxies. A camera application that exports files can support a manual handoff even when it has no verified automation interface.

| Format | First route to assess | Evidence still needed |
| --- | --- | --- |
| CinemaDNG | Reuse [FilmCraft’s DNG reader](https://github.com/storytold/filmcraft/blob/2b73242aa68e6e0dfee1e53066547fbc05d78a3a/docs/architecture.md#L48) where suitable. | Supported compression, missing frames, sensor crop and color interpretation across sequences. |
| ProRes RAW | Evaluate [FFmpeg’s Bayer decoder](https://github.com/FFmpeg/FFmpeg/blob/n9.1/libavcodec/prores_raw.c). | Match demosaicing, metadata and exposure to reference images for each camera. |
| Blackmagic RAW | Evaluate the [Blackmagic RAW 6.1 SDK](https://www.blackmagicdesign.com/developer/products/braw/sdk-and-software) for interactive playback. | Compare CPU and GPU output, sidecar handling and permitted runtime packaging. |
| RED R3D | Start with [REDline](https://docs.red.com/955-0004/REDCINE-XProOperationGuide/Content/11_REDLINE/LaunchRedline.htm) for batch work, then assess the [R3D SDK](https://www.reddigitalcinema.com/download/r3d-sdk). | Check spanning, metadata and platform coverage. Review the [distribution and end-user terms](https://www.reddigitalcinema.com/legal/red-r3d-sdk-license-agreement) before offering a runtime. |
| ARRIRAW, HDE and ARRICORE | Assess [ARRI Reference Tool CMD 1.1.1](https://www.arri.com/en/software/postproduction-software/arri-reference-tool) for proxies, metadata and renders. Approach the [ARRI partner program](https://www.arri.com/en/company/the-arri-philosophy/arri-partner-program) for Image SDK access. | Compare look handling, LogC and linear outputs. Verify SDK access and supported variants. |
| Sony X-OCN | Use external conversions first. [Sony documents RAW Viewer and a licensed SDK](https://pro.sony/s3/2026/10/28072308/Sony_X-OCN_WhitePaper_v3.1.pdf#page=22). | Confirm licensing and camera coverage before planning direct playback. |
| Canon Cinema RAW Light | Assess exports from [Cinema RAW Development](https://asia.canon/en/support/0200767202). | A supported CLI and native SDK access remain unverified. |
| Nikon N-RAW | Investigate [intoPIX TicoRAW](https://www.intopix.com/tico-raw). | Confirm access, Nikon container parsing, metadata and development controls separately. |

**Component management.** Show installed versions and distinguish inspection, proxy generation, interactive decode and full-quality rendering. Offer bundled runtimes, optional downloads or discovery of vendor installations according to each agreement. Support offline installation and retained versions where permitted. A downloadable SDK alone establishes no redistribution rights. Assess persistent decoder processes against crash isolation, frame transfer costs and recovery after failure.

**Handoff check.** Repeat the [RAW proxy exercise](project-format.md#camera-raw-and-proxies) with a decoder missing, then with a different version installed. Verify the same cut and sync on both machines. Report missing render capabilities and compare reference frames before accepting a change.

### Optional camera components

**Proposed desktop flow.** Open the [Component Manager](#cadence-component-manager) from Settings or **Get RED support** beside an unavailable R3D source. Show which functions are missing, the publisher, supported platforms, version, download size when known and applicable terms. Opening a project only checks availability. The user initiates any download and handles any vendor acceptance. Offer **Locate installed provider** and **Continue with proxy** as alternatives.

1. **Choose the permitted route per release.** Prefer a vendor-hosted installer or component page. For RED, start with guidance to a supported vendor installation and discovery of an installed tool. A developer SDK download is not an end-user runtime. Offer direct retrieval of a drop-in component only for an explicitly permitted artifact and integration. Do not mirror the SDK or assume a separately downloaded binary resolves GPL compatibility. See [distribution checks](component-review.md#distribution-checks).
2. **Verify before activation.** Check trusted provenance, signature or authenticated digest, OS, architecture, version and interface compatibility. Stage separately and probe supported operations on cleared media. Keep the previous working version until verification succeeds where terms permit. Report failures and offer rollback. Never load an arbitrary library referenced by a project.
3. **Report actual capabilities.** Distinguish metadata, batch proxies, interactive decode and final output. Cut and FX can share discovery logic while respecting provider-specific installation locations. A browser uses proxies. An optional component cannot silently change the accepted RAW interpretation or upgrade a review. Recheck every render worker independently.

## Shared design system

**Branding.** Use Cadence, Cadence Cut and Cadence FX as current display labels. Allow each host to supply its own name and visual assets. Keep component IDs, storage locations, commands and project data independent of branding. Follow the [workspace naming plan](#workspace-naming) for paths and packages.

**Project picker.** Share the [naming and opening rules](project-format.md#naming-and-opening-projects) across both hosts. Cut supplies `.cadcut` and `_cadcut`, while FX supplies `.cadfx` and `_cadfx`. The settings preference controls whether to append the suffix when creating a folder. The storage reader validates the selected document or folder by its contents, so colleagues with different preferences can open the same project.

**Proposed layers.** Rune provides layout, input and rendering. [Rune Kit](https://github.com/anomalyco/rune/blob/7fca48d6336c57deee185f34d11bdedbe36d8d48/crates/rune-kit/README.md) supplies themeable controls. Start with its neutral theme and select the [studio features](https://github.com/anomalyco/rune/blob/7fca48d6336c57deee185f34d11bdedbe36d8d48/crates/rune-kit-core/Cargo.toml#L75-L91) each client needs. Use [`KitExt`](https://github.com/anomalyco/rune/blob/7fca48d6336c57deee185f34d11bdedbe36d8d48/crates/rune-kit/README.md#third-party-component-libraries) for shared editorial styles and `rune-headless` for reusable interaction behavior when a control needs custom drawing. Keep these dependencies in the UI library.

| Design choice | What to check in the desktop and browser galleries |
| --- | --- |
| Neutral panels, restrained accents and consistent icons | The active monitor, selected clip and keyboard focus remain distinguishable together. Show offline media, write ownership and conflicts with labels or icons as well as color. |
| One compact spacing, tabular numerals | Changing text size keeps timecode steady, track controls reachable and metadata legible. |
| Keyboard access and limited motion | Check focus order, accessible names, shortcuts, reduced motion and cancellation during a drag. Keep the playhead and meters responsive during playback. |

Use the same examples for both clients. Capture normal, focused, disabled, read-only and error states. Pair visual comparisons with scripted input and accessibility checks. A matching screenshot cannot establish that a trim changed the right samples.

## Translating FilmCraft from egui to Rune

**Source review · 18 December 2026.** [FilmCraft 0.21.1](https://github.com/storytold/filmcraft/blob/2b73242aa68e6e0dfee1e53066547fbc05d78a3a/docs/architecture.md#L171-L193) divides actions between the engine registry and UI commands. For each panel, trace every shortcut, menu item and gesture to its action, enabled conditions and visible result. Keep local actions such as panel focus in the host. Map project changes to shared commands. Rebuild the view in Rune and compare behavior against the original workflow.

The following reuse candidates come from Rune revision `7fca48d6`. Their suitability for production editing and WASM remains untested.

| FilmCraft area | Rune Kit components to try | Work specific to the editor |
| --- | --- | --- |
| Workspace and menus | [`Dock`](https://github.com/anomalyco/rune/blob/7fca48d6336c57deee185f34d11bdedbe36d8d48/crates/rune-kit-core/src/shell/dock.rs), `SplitPane`, `TabStrip`, `Toolbar`, `Menu` and `Dialog` | Restore layouts and keyboard focus. Let people [pull a panel out by its tab bar](interface-style.md#panels-and-windows) into its own window. Combine `Dock` and `TabStrip`, which Rune Kit keeps separate. Adapt desktop tear-out to browser panels. |
| Project panel | [`Tree`, `Table` and `Combobox`](https://github.com/anomalyco/rune/blob/7fca48d6336c57deee185f34d11bdedbe36d8d48/crates/rune-kit/README.md#components) | Preserve mixed bin contents, membership order, identity and selection across searches. Show ambiguous relinks. |
| Source, record and review monitors | [`MediaViewer`](https://github.com/anomalyco/rune/blob/7fca48d6336c57deee185f34d11bdedbe36d8d48/crates/rune-kit-core/src/media_viewer/mod.rs) for zoom, A/B wipes and normalized annotations. Use `IconButton` for transport. | Feed the selected frames from shared playback. Bind notes to the [reviewed version and range](project-format.md#proxy-edits-and-review-evidence). |
| Timeline | [`Timeline`](https://github.com/anomalyco/rune/blob/7fca48d6336c57deee185f34d11bdedbe36d8d48/crates/rune-kit-core/src/timeline/mod.rs) for the ruler, lanes, zoom, snapping and drag previews | Supply track headers, waveforms, filmstrips, linked selection, revision indicators and sample-level audio controls. |
| Inspector, mixer and captions | [`NumberField`](https://github.com/anomalyco/rune/blob/7fca48d6336c57deee185f34d11bdedbe36d8d48/crates/rune-kit-core/src/controls/number_field/mod.rs#L239-L245) for egui-style value scrubbing, plus `Slider`, `Select`, `TextInput` and `TextArea` | Validate units and ranges, group undo per gesture and keep automation separate from clip edits. |
| Color and effects | `ColorPicker` and parameter controls. Consider [`NodeGraph`](https://github.com/anomalyco/rune/blob/7fca48d6336c57deee185f34d11bdedbe36d8d48/crates/rune-kit-core/src/node_graph/mod.rs) only if a later workflow needs it. | Keep effect evaluation and color processing in the shared engine. |

**Timeline boundary.** Rune Kit uses whole frames and its [timecode formatter](https://github.com/anomalyco/rune/blob/7fca48d6336c57deee185f34d11bdedbe36d8d48/crates/rune-kit-core/src/timeline/types.rs#L704-L732) rounds the rate to an integer. Use the shared timing library for rational rates, drop-frame labels and sample offsets. Evaluate the [custom headers, timecode visibility and drag callbacks](https://github.com/anomalyco/rune/blob/7fca48d6336c57deee185f34d11bdedbe36d8d48/crates/rune-kit-core/src/timeline/view/builder.rs#L61-L106). If the widget rounds away a subframe edit, replace that interaction with a custom lane.

**Paper check.** A picture editor previews a linked ripple while another operator owns the audio edit. Treat the widget’s drag commit as a request. The shared engine must refuse both halves, restore the displayed cut and leave undo unchanged. A mixer can still save a level ride. Repeat by keyboard and pointer on both clients, then verify the permitted [picture-only trim](../ROADMAP.md#first-trim-saved-from-rune).

## Desktop interface

**Direction for the fork.** Translate FilmCraft’s editing workflows to Rune from the first desktop build. Develop the Cadence format and shared CPU/GPU pipeline alongside it. Exclude FilmCraft’s egui interface, project model and both native storage paths. Test each part independently so a presentation fault can be distinguished from an incorrect edit or render.

**Where they meet.** Rune renders a view of the current working revisions. The shared editing library accepts or rejects each proposed change against those revisions. Refresh the affected views from its result. Save remains a separate operation.

**Why Rune.** [Rune’s live values](https://github.com/anomalyco/rune/blob/7fca48d6336c57deee185f34d11bdedbe36d8d48/crates/rune/README.md#L96-L100) suit meters and timeline motion, and its [native surfaces](https://github.com/anomalyco/rune/blob/7fca48d6336c57deee185f34d11bdedbe36d8d48/crates/rune-media-surface/src/native_surface/mod.rs) accept GPU frames on macOS, Windows and Linux. [GPUI](https://gpui.rs/) remains an alternative if a specific platform requirement blocks Rune. Its [standard surface element](https://github.com/zed-industries/gpui/blob/2bca3d87a95689016ffff3e77dd4c6ca0ec4d1c5/crates/gpui/src/elements/surface.rs) exposes Apple CoreVideo buffers. A switch would require investigating Windows and Linux presentation.

**Integration risk.** [FilmCraft schedules frames inside its UI](https://github.com/storytold/filmcraft/blob/2b73242aa68e6e0dfee1e53066547fbc05d78a3a/docs/architecture.md#L386-L398) and its [Windows decoder reads textures back to the CPU](https://github.com/storytold/filmcraft/blob/2b73242aa68e6e0dfee1e53066547fbc05d78a3a/docs/architecture.md#L303-L312). [Rune on Windows](https://github.com/anomalyco/rune/blob/7fca48d6336c57deee185f34d11bdedbe36d8d48/crates/rune-media-surface/src/native_surface/windows.rs) copies shared frames on the GPU. [Linux import](https://github.com/anomalyco/rune/blob/7fca48d6336c57deee185f34d11bdedbe36d8d48/crates/rune-media-surface/src/native_surface/linux.rs) depends on the buffer format and driver. Measure the entire path from decode to display. A surface API alone cannot guarantee correct presentation timing or color.

**Playback checks.** Exercise Rune during dual 4K monitoring, rapid scrubbing, keyboard trims, meter updates and moving a monitor between displays. Record input latency, dropped and repeated frames, audio drift, GPU transfers and SDR/HDR reference differences. Check focus, shortcuts and accessibility. Use [Rune’s headless tools](https://github.com/anomalyco/rune/blob/7fca48d6336c57deee185f34d11bdedbe36d8d48/README.md) for repeatable interaction checks and physical displays for presentation tests.

## Cadence in the browser

**Proposed workflow.** Reuse the desktop editor’s Rune views and compile the portable Rust libraries to WASM. Give producers a review player with annotations and give editors a proxy timeline. Both use the same project revisions as the desktop. Prepare proxies and finish from originals on a workstation or facility server.

| Shared decision | Desktop host | Browser host |
| --- | --- | --- |
| Which revision to read or change | Local document or coordinated modular storage | Fetch a pinned snapshot or submit an authorized change to a modular project service |
| Which frames and samples to request | FFmpeg, installed camera providers and local caches | Indexed proxy ranges, a container reader and WebCodecs |
| What to present and when | Native graphics surfaces and audio device | Rune on WebGPU, optional WebGL2 fallback and Web Audio |

**Documented capabilities, 18 December 2026.** Rune’s [experimental web target](https://github.com/anomalyco/rune/blob/7fca48d6336c57deee185f34d11bdedbe36d8d48/WEB.md) shares Rust views. Its [browser surface implementation](https://github.com/anomalyco/rune/blob/7fca48d6336c57deee185f34d11bdedbe36d8d48/crates/rune-media-surface/src/native_surface/web.rs#L1-L12) accepts WebCodecs video frames without routing the pixels through WASM memory. WebGPU still copies to a texture and WebGL2 stages these frames through a canvas. Rune offers [browser playback](https://github.com/anomalyco/rune/blob/7fca48d6336c57deee185f34d11bdedbe36d8d48/WEB.md#media-playback) but lacks its native [low-level audio output](https://github.com/anomalyco/rune/blob/7fca48d6336c57deee185f34d11bdedbe36d8d48/WEB.md#scope-and-verification) on the web. These capabilities have not been tested with Cadence.

**Seeking and sound.** Start by testing an H.264 proxy in MP4 with frequent keyframes. [Check decoder support](https://developer.mozilla.org/en-US/docs/Web/API/VideoDecoder/isConfigSupported_static) for each profile. WebCodecs [requires separate container parsing](https://developer.mozilla.org/en-US/docs/Web/API/WebCodecs_API#muxing_and_demuxing). Index random access points, fetch the required ranges and decode forward to the requested presentation frame. Bound the queue, release unused frames and discard late results after a seek. Map browser timestamps back to exact project coordinates. Evaluate [AudioWorklet](https://developer.mozilla.org/en-US/docs/Web/API/AudioWorklet) for mixing and clocking playback. After buffering, resume picture against the audio position and check sync.

**Review service.** A facility can host reviews published from either storage mode. Check permissions separately for viewing, commenting, approving and editing. Record decisions against the [evidence actually viewed](project-format.md#proxy-edits-and-review-evidence). For a single document, retain review decisions with the published snapshot until its sole writer imports them. A reviewer never needs write ownership of the cut.

**Editing service.** For live modular editing, route desktop and browser writes through the same authority. It must validate permissions, base revisions, dependencies and ownership generations at commit. Restrict additional clients to review or private drafts wherever safe coordination remains unproven. Local desktop editing stays independent of the service.

**Disconnects.** Treat cached media as replaceable. [Browser storage can be evicted](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria). Show which edits are only local, offer a recoverable draft copy and acknowledge a save only after durable confirmation. On reconnect, look up the operation before retrying and never reuse a lapsed claim. Test the [lost confirmation](production-exercises.md#3-a-save-that-might-have-succeeded) with two tabs and a desktop operator.

**Open questions.** Which proxy profiles and browsers sustain accurate seeking and multitrack sync? How should a facility recover an offline draft if local storage fills? Which review purposes require a verified display or a desktop check?

## What would change these recommendations?

Ask an assistant editor and a sound editor to trace the same short production independently. Have them identify which versions they would send, which edits are safe to carry forward and what they would expect after a disconnect. Any disagreement that cannot be settled from the handoff itself is a reason to revise the model. Keep a record of rejected designs as well as accepted ones.
