# What professional workflows challenge in Cadence

[Overview](../README.md) · [Roadmap](../ROADMAP.md) · [Format proposal](project-format.md) · [Production exercises](production-exercises.md)

**Research pass 1 · 17 December 2026** · Reviewed the [initial design](https://github.com/whatever-industries/cadence/blob/e98bb9ea28628e3f0bd4f9adf9ba3b73138d26e0/docs/project-format.md).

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

## What would change these recommendations?

Ask an assistant editor and a sound editor to trace the same short production independently. Have them identify which versions they would send, which edits are safe to carry forward and what they would expect after a disconnect. Any disagreement that cannot be settled from the handoff itself is a reason to revise the model. Keep a record of rejected designs as well as accepted ones.
