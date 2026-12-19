# Cadence project format v1 — proposed scope and simplifications

**Decision brief for Fable and the maintainer** · Based on Cadence `a5bf5ce`, 18 December 2026, and [Astra’s second pass](project-model-completeness-astra-second-pass.md).

**Recommendation.** Define v1 around a cut that one editor can save, reopen, recover and move between both storage modes without losing editorial meaning. Preserve the boundaries that let several departments work independently later. Require separate evidence before enabling concurrent writes, live links or production approvals.

This is a proposed scope for the first stable writing contract. It leaves the [specification](format-specification.md), [roadmap](../ROADMAP.md) and outstanding maintainer decisions unchanged. It assigns no new on-disk version number and authorises no implementation. The [existing hold on engine integration](project-format-remediation.md#why-the-editor-still-cant-safely-save) remains in effect.

## When to stop expanding v1

For every proposed addition, ask three questions.

1. Would leaving it out destroy information we could never reliably recover?
2. Would adding it later require converting existing projects or changing what a saved decision means?
3. Does a workflow we intend to support in v1 actually require it?

If all three answers are **no**, defer it. Otherwise identify the smallest rule, evidence or capability needed. A genuine risk may justify delaying the feature that creates the risk. It rarely justifies building its entire subsystem early.

For example, an audio timestamp rounded to a picture frame loses information at ingest. Keep its sample count and clock immediately. A future transcription engine can operate on that recording later. There is no reason to implement transcription to settle the timestamp rule.

Stop broad model reviews once each proposed v1 operation has a defined meaning, a safe failure path and a concrete acceptance case. Reopen a decision for a demonstrated failure, a specific contradiction or a newly supported workflow. Log speculative cases against their future feature.

## What v1 must protect

| Commitment | Minimum durable behaviour |
|---|---|
| One project model | Keep the same bins, identities, records, references and timing in a single document and a project folder. Preserve [existing naming and opening conventions](project-format.md#naming-and-opening-projects). Converting storage mode creates a verified destination without changing the source. |
| Stable history | Preserve canonical records, revision ancestry, stable object IDs and pinned snapshots. A renamed bin or moved file cannot silently change an older cut. Distinguish saved, published, accepted and approved work. |
| Departmental ownership | Keep picture editing, audio editing, mixing, grades, composites and captions independently versioned. Browsing takes no write claim. A linked picture and sound operation commits every affected change together or leaves all unchanged. |
| Exact time | Preserve rational rates and maps, half-open ranges, signed clip coordinates where supported, exact audio sample positions and the source clock behind a timestamp. Keep timecode display separate from editorial position. |
| Media authority | Preserve the accepted source and effective interpretation. Scans and path matches can propose changes. Ambiguity, intentional offline status and missing coverage remain visible. |
| Recovery | Route production writes through checked saves. Preserve rejected and uncertain work. Reconcile a retry by operation identity. Recover an earlier state explicitly without rewinding unrelated work. |
| Safe evolution | Use the [existing version and capability rules](format-specification.md#9-versions-and-unknown-data). Preserve unfamiliar data during safe edits. Refuse affected operations that cannot preserve meaning. Report unavailable work. |
| Suite portability | Keep the model usable by desktop, browser and independent readers. Keep file locks, decoder handles, GPU resources, caches, machine paths and personal UI state outside editorial identity. |

Retain the draft’s existing record kinds and working storage code. Limiting what the first editor can author is cheaper and safer than deleting useful records or designing a second temporary format.

## Nine simplifications

| Area | Start with | Retain this safeguard | Add complexity when |
|---|---|---|---|
| Revision history | Session undo and redo, durable private crash drafts, committed revisions at explicit saves or defined checkpoints. | Saving advances only changed records. Undo of published work creates a new local edit. Never prune pinned inputs or approved evidence. | Measured history growth or a real recovery workflow justifies compaction or more checkpoint controls. |
| Dependencies | Compare exact input revisions unless an established scope can safely ignore unrelated changes. Reuse placement scopes and the proposed effective stream comparison. | A rename or unrelated proxy attachment should leave an original-based grade current. A changed take, channel mapping or baked development must be visible. When uncertain, request review. | Repeated false alarms justify finer scopes, or an operation reads additional inputs. |
| Collaboration | One active writer per single file. Start folder trials with one writer. Use exclusive record claims and linked decisions where concurrent writes are demonstrated safe. | Keep unsafe structural edits disabled. A stale claim fails even if the revision is unchanged. Never let a mixer’s independent ride become part of an editorial undo. | Real multi-user workflows and verified storage require wider structural operations. |
| Approvals | Retain immutable snapshots. At the first approval, add a minimal append-only decision and retain the exact evidence. | Identify reviewer, time, purpose, scope, target and any withdrawal or supersession. An approved timing proxy cannot confer final colour or sound approval. | A production requires chains of reviewers, escalation or policy automation. |
| Media verification | Use quick fingerprints and identifiers for discovery and clearly labelled provisional matches. Verify full content when exact identity matters. | Never label a probable match verified. Preserve expected strong evidence. A conflict needs a decision. If exact original reconstruction is promised, capture strong evidence while the original is available. | A conform, archive, ambiguity or assurance requirement demands a stronger check. |
| Effects and extensions | Use versioned effect kinds, one reserved object form for future values and a discoverable reference form. | Validate known types and key times strictly. Define safe division and copying. An unavailable effect cannot silently disappear from delivery. | An actual effect needs a new value form, graph operation or cross-app contract. |
| Generated media | Use finite generated asset recipes. Hold one frame for stills, black and solid colours. | Preserve time-dependent generator behaviour such as tone phase. A rendered copy identifies the recipe and resources. An adjustment evaluates the lower image at its placement and mixes once. | A real source needs unbounded duration or a reusable graphic needs per-use version controls. |
| Interchange | Implement one importer at a time from its richest available source document. Capture provenance and an import receipt when the first importer writes. | Preserve exact mappings and report approximations, omissions and substitutions. FilmCraft import remains one-way, `.fcproj` only. Exclude `.fcmod`. | Representative Premiere, Avid, After Effects, Resolve or Fusion projects expose a concrete missing capability. |
| Shared libraries | Keep clear module boundaries inside existing project, time and storage libraries. Reuse the same semantics in Cut, FX and browser hosts. | Preserve portable interfaces and the planned suite ownership boundaries. Avoid separate formats for each app, importer or storage host. | A second consumer, platform dependency, independent test boundary or measured build problem justifies another crate. |

## What to deliver and when

### A. First controlled Rune trim

Use the [three-shot example](twelve-frame-change.md) and the [roadmap exit check](../ROADMAP.md#first-trim-saved-from-rune). This is a bounded integration experiment on disposable fixtures after authorisation. Passing it would establish one working path. Production safety requires the additional evidence in B.

- Document exact media, source clocks, opaque SDR colour assumptions and expected revisions. Use a demonstrated local storage configuration.
- Shorten A by twelve frames in picture only. Save through the checked path and reopen in both modes. An independent reader must find picture 21, audio edit 12 and mix 7. Review A still resolves to picture 20.
- Compare Rune and headless output before display transforms on CPU and GPU. Frames 83 and 84 must show A source 1083 and B source 500. Review A still shows A source 1084 at frame 84.
- The slam remains at sample 240,000. Twelve frames at 24 fps equal 24,000 samples at 48 kHz. Sample 216,000 is a later reconform proposal, never an automatic result of the trim.
- Distinguish refused, failed and uncertain saves. Preserve the pending edit and never report unconfirmed success.

The fixture needs no general importer, new generator, authored mixer path, division, approval service or shared-storage coordinator. Signed clip clocks and extension forms can be settled in parallel. Neither appears in this tail trim.

### B. First stable v1 writer for solo work

**Proposed supported workflow.** Create and open a project, organise bins, ingest supported media, assemble and trim picture and sound, move linked material, save, reopen, inspect prior versions, recover and convert between storage modes on demonstrated local storage. Support a deliberately documented subset of media and operations. A disabled operation must fail visibly before it can write a misleading result.

**Before entrusting real work to the writer**, enforce supported storage, checked saves, durable drafts, reconciliation of uncertain outcomes and explicit recovery of unreadable heads. Demonstrate that recovery preserves linked membership and independent later revisions. Require independent readback and cross-mode equivalence for supported work.

**Capture evidence at the first operation that needs it.** These requirements govern when a feature may write. They do not require shipping every feature in v1.

| First use | Evidence or behaviour that cannot wait |
|---|---|
| Real ingest | Accepted component identities, evidence strength, channel and track mappings, coverage, exact sample timestamps and clocks, resolved interpretation and unresolved fields. Preserve irregular timing, normalise with a traceable map or refuse unsupported recordings. |
| Proxy, transcode or RAW processing | Identify rendition, source slices, exact spatial and temporal mapping, effective development, baked transforms and output evidence. Distinguish availability, freshness and suitability. Editorial and browser proxies may coexist. |
| Split, copy or anchored edit | Preserve ancestry and continuous holds. Keep copied uses distinct. Recheck ambiguous or missing anchors. Carry safe unknown members and protect dependent blocks. |
| Rendered picture or effect | Specify colour, alpha and compositing semantics before saving a choice that depends on them. Keep stable names and effective defaults. Distinguish source coverage from additional temporal inputs. |
| Authored mix | Define pre/post-fader order, mute behaviour, send and automation IDs, and default routing. Flag unassigned tracks at final preflight. Keep clip gain and mix changes independently owned. |
| Published or approved result | Pin the chosen contributions, settings, input identities, resources and exact output. Retain evidence outside disposable caches. Keep playback, re-rendering and approval status distinct. |

### C. Enable only with separate production evidence

- **Shared folder writing.** Verify claim takeovers, rejection of stale saves, atomic linked edits, consistent snapshot capture and recovery across the supported hosts. For groups, test both cycles and simultaneous growth at opposite ends of a 63-sequence chain. Individually valid 64-deep paths can combine into a 65-deep path. Keep restrictions until safety is demonstrated.
- **Browser editing and approvals.** Verify proxy correspondence, channel identity, colour applied once, capability reporting, authoritative saves and reopening the exact evidence after newer work exists. Preserve the portable format from day one.
- **Cadence Link and wider suite work.** Agree project, composition, output, revision and dependency identities with the FX lead early. Prove live rendering independently. Defer advanced graphics, scripting, transcription, large-scale interchange and general structural coordination until their workflows demand them.

## How to close the scope decision

Fable should reconcile the [five stages](project-model-completeness-review.md#the-plan) with this proposal and the [18 pending decisions](project-model-completeness-astra-second-pass.md#final-recommendations-on-the-18-decisions). Keep stage 4 as ongoing design guidance. Preserve stage 5 as deferred work. Record which questions block A, which block B, and which can wait for a particular capability in C. Identify any conflict with an already accepted rule before proposing a change.

A scope decision is ready when the maintainer can see the supported operations, their failure behaviour, what evidence must survive and the remaining decisions that affect compatibility or ownership. A stable release additionally needs measured, independently reproducible results for the supported workflows. Treat the [production exercises](production-exercises.md) as proposed checks until they have been run.
