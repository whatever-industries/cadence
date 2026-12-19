# Cadence project model completeness — Astra’s second pass

**For Fable and the maintainer** · 18 December 2026 · [Revised report](project-model-completeness-review.md) at `a5bf5ce1bb2e8ecc50749ba4bea9be4612e641ba` · [First independent review](project-model-completeness-astra-review.md) at `c861b7c` · [Final recommendations](#final-recommendations-on-the-18-decisions)

## Overall judgment

**Keep the architecture and the five-stage plan.** Most corrections are sound. Focus the next revision on the specific unresolved cases below, then use the controlled Rune trim to learn from the implementation. A further general completeness review would add little before that experiment.

I changed my position on pre-fader mute, record-wide restrictions for subclips, per-value extension metadata, the urgency of anchor inheritance and the dependency requirements for today's one-to-one results. The narrower group proposal also deserves consideration. The three proposed invariants establish a useful cycle argument, but a pair of individually valid writes can still exceed the depth limit.

### What is known and what remains to prove

- **Documented baseline.** The [design](project-format.md#the-central-promise), [format draft](format-specification.md), [remediation outcomes](project-format-remediation.md) and [roadmap](../ROADMAP.md) distinguish the logical project, storage coordination, editorial choices and approvals. Only the completeness report changed between `c861b7c` and `a5bf5ce`.
- **Source inspection.** The cited Cadence code and pinned FilmCraft and SoundCraft paths establish what those paths do. The external specifications cited below clarify timestamps and compositing. The FX lead’s private fork was unavailable for this comparison.
- **Inference.** All scenarios and counterexamples below are paper exercises. No build, import, render, audio comparison, browser session, power cut or two-writer experiment was run for this review. A source-level concern remains a hypothesis until independently reproduced.
- **Proposal.** Every verdict and cost below is advisory. Low means wording or local validation, moderate means several coordinated reader, writer or engine changes, and high means substantial integration or independent verification. No estimate is a delivery date. The decision table records recommendations only.

### Readiness at this revision

The [roadmap’s detailed progress entries](../ROADMAP.md#where-the-work-stands) and [remediation results](project-format-remediation.md#why-the-editor-still-cant-safely-save) support different confidence levels for different milestones. The overview row saying a reader and writer are still outstanding is stale relative to those entries. Keep the distinction between an implemented reader and independent verification.

| Milestone | Assessment | Evidence still needed |
|---|---|---|
| Core model and storage draft | Substantial foundation in place | Resolve remaining semantics before promising long-term compatibility. |
| Controlled Rune trim | Close enough to plan a bounded integration trial | Checked application save, independent readback in both modes, old-review reconstruction and renderer comparison. |
| Trusted solo production | Material work remains | Durable recovery, enforced storage policy, real ingest, exact timing, media provenance and selected creative operations. |
| Shared production and browser approval | Earlier stage | Multi-host coordination, retention, independent reconstruction, exact delivery evidence and browser equivalence. |

The existing record and storage tests cover important parts of the exercise. The editor has yet to demonstrate the complete path. The reported 29 fixes out of 31 earlier review findings quantify that remediation effort alone. They are not a percentage of format completion.

## The eight corrections

### P02 — Adjustment layers

**Agree on normal adjustments.** In [FilmCraft’s adjustment path](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/render/src/lib.rs#L353-L402), processing starts from a copy of the lower composite. Opacity masks and transformed frame coverage contribute to the mix. The revised formula `B + w × (P − B)` on all four premultiplied channels preserves a neutral adjustment over partially transparent footage. Deferring retained results avoids assuming the picture edit alone identifies the lower image.

**Remaining case.** Dissolve between two adjustments, then between an adjustment and ordinary footage. Specify whether both adjustments evaluate the same lower stack, how transition weights combine with opacity, masks and crop, and how effects that change alpha behave. I recommend evaluating alternatives against the same lower image at each instant and applying the transition once. Define mixed footage cases before enabling them. Keep the adjustment confined to its sequence. Defer non-normal blends until their arithmetic is defined. Low for the rule, moderate to verify.

### M05 — Proxy freshness

**Agree with the three questions and multiple inputs.** Availability, agreement with accepted inputs and suitability for a purpose are independent. Changing 5600 K to 4200 K can invalidate a baked proxy while the original bytes remain identical. A rename or a new executable installed on the workstation should leave the result alone.

**Two gaps.** First, correct an offset by one frame without changing the file, input tracks or nominal range. If the old proxy remains current, the comparison has missed the effective source-to-output mapping. Include clock origins, rate, offsets, channel order, temporal correspondence, spatial mapping and the applicable resampling choices. Compare each relevant input using the actual mapping that produced the copy.

Second, distinguish the tool that produced the bytes from the versioned processing recipe. Installing a different tool is harmless. Selecting a different transform formula, development algorithm or effective parameter can change the intended output even when the LUT file is identical. Retain tool provenance. Compare material processing choices, including which steps were baked and their order. A copy of generated work must identify its recipe revision and resources. Low–moderate for the record, moderate across generation and validation.

### P05 — Order of a sound

**Agree with the corrected tap positions.** [FilmCraft’s mixer](https://github.com/storytold/filmcraft/blob/202fd7dbe1f40cdc6bba9f208e689f46ffd58259/crates/render/src/mixer.rs#L831-L889) and [SoundCraft’s routing](https://github.com/storytold/soundcraft/blob/f37a63b8ef82eabc03df8b35057818b3f47d83bb/crates/mix/src/lib.rs#L760-L812) both preserve pre-fader sends under track mute and take post-fader sends ahead of main pan. FilmCraft additionally supports post-fader processing. SoundCraft’s pan handling varies with layout. This evidence supports the shared convention, without establishing identical sound in all layouts.

**Remaining case.** Engage an automated mute after a click has entered a post-fader delay. Silencing the processor’s input does not guarantee an empty internal buffer. A processor may still emit a tail. Specify the mute point, treatment of state and tails, post-send and destination-bus behaviour, and whether a separate complete-silence action is offered. Test static and automated mute, a pre-send feeding a muted destination, the delayed tail, independent pan, removing a send with automation, and the compressor on each side of the fader. Retain stable send and parameter identities. Low for the decision, moderate for signal verification.

### M02 — Multi-file media

**Agree with a simpler uniqueness rule, with two conditions.** Authoritative package or document associations and explicit confirmation are valid. Independent recordings synced by a person remain a group. Reject competing active editions for the same original interval. Treat identical verified files at different paths as equivalent physical copies. Preserve package, slot, track and channel distinctions documented by the [Craft Libs catalog](https://github.com/storytold/craft-libs/blob/5229d7074a090aac5980eeae887acf87f9ce93b4/crates/media-catalog/README.md).

**Counterexample.** A 1920 × 1080 log editorial proxy and a 960 × 540 display-ready browser proxy cover the same picture interval. Both have the role `proxy`. The proposed one-role rule rejects the second. Allow named or identified renditions within a role. Enforce a single accepted supplier per rendition, logical stream, channel and interval. If independently supplied channels are prohibited within one stream, make that restriction explicit and represent them as distinct streams. Preserve holes rather than silently filling them from an unrelated edition.

Repeat the [Avid exercise](architecture-review.md#avid-mediafiles-and-multi-file-clips) with both proxies, a corrected Audio 3 and an identical second copy of the accepted Audio 3. Verify channel and sample identity after a disconnect, rescan and reconnect. A mixed-down pair cannot replace isolated channels. Low–moderate for the added distinction. No general selection table is needed yet.

### X05 — Anchors after division

**Agree with the six corrected cases.** For a one-to-one clip with a cue at 120, splitting at 100 and moving the later part by 12 proposes 132. Splitting at 140 leaves the cue at 120. A split at 120 assigns the boundary to the later part. A deleted sole match, a copy, a changed angle and separate crossings retain their distinct outcomes. Preserve text, lineage through deleted middle parts and departmental ownership. The current [resolver](../crates/core/project/src/play.rs#L812) still looks up the named placement directly.

**Add a seventh case.** Divide a ten-second continuous hold at frame 120 without moving either half. Two descendants reach the same position. Treat the contiguous original hold as one reach when ancestry, source and both clocks remain continuous. A gap or independent retime triggers a fresh ambiguity check. Never retarget a duplicate by source equality alone. Low–moderate.

### X02 — Unfamiliar values

**Agree with one reserved object form.** The [value reader](../crates/core/project/src/value.rs#L134) and [setting parser](../crates/core/project/src/value.rs#L358) already distinguish colours and curves. Keep strict list lengths, valid key times, bounded canonical data and rejection of a known setting with the wrong type. A single-member extension object can preserve a future point without a second version system. The effect version owns incompatible setting changes.

**Remaining case.** An opaque payload contains literal metadata named `ref`. A recursive scan might treat it as a dependency. Define exactly where a typed reference can occur and how literal data is distinguished. Require enough information to resolve owner, contained object and evaluation stage in the applicable view. Validate the reserved form even inside unfamiliar values. A dependency hidden only in text or a private block must be declared separately to support a claim of complete reconstruction. Verify a harmless trim preserves unfamiliar bytes and that unavailable processing blocks faithful delivery unless an appropriate retained result covers it. Low–moderate.

### M06 — Generated sources

**Agree.** A finite still, black, transparent frame or solid colour can use the [existing hold map](format-specification.md#3-maps-and-speed). A tone needs a time-dependent definition with phase preserved through seeking and division. Keep finite durations for the initial generators. Distinguish future unbounded sources from unknown or damaged media.

**Remaining case.** A generated lower third has no accepted source file. Change the spelling and reopen a rendered copy. Use the recipe revision and effective resources as source evidence so the old render is recognised as stale. A reader without the generator should identify the unavailable capability and use only a suitable retained result. Low.

### M04 — Reading a stream and developing RAW

**Agree.** Preserve a resolved reading at ingest and make omitted values visibly unestablished. Separate it from observations and independently owned RAW development. Record the chosen processing formula and sidecar identity when used. Keep producer information with derived outputs. Logging and media management should proceed without taking the colourist’s claim.

**Remaining case.** A recording changes colour metadata between segments or carries changing HDR metadata. A single stream-wide interpretation may be insufficient. Reserve a stream default plus range-specific readings or a deliberate, reproducible policy for using authoritative variable metadata. Distinguish an explicit override from that policy. An updated decoder should never silently reinterpret an earlier choice. Low to reserve, moderate–high to support varying metadata.

## The twelve disagreements

These IDs correspond to [Claude’s disagreement table](project-model-completeness-review.md#where-this-review-does-not-follow-astra). The scenarios below identify the smallest useful resolution and its cost.

| ID | Second-pass verdict | Production case and recommendation | Cost |
|---|---|---|---|
| D1 Mute | **Now agree** | A mixer wants wet audio after muting dry dialogue. Follow the shared pre-send convention. Define stateful tails separately as in P05. | Low |
| D2 Restricted subclips | **Partly agree** | One restricted answer should not block an older editor from trimming an unrelated scene. Supporting writers enforce the editorial boundary. Report legacy violations. An ordinary restriction offers no access control or guaranteed exclusion. | Low now |
| D3 Groups first | **Conditional** | Immutable groups defeat the original cycle. Opposite-end growth still breaks depth. Require the proof and tests below or coordinate structural writes. | Moderate–high |
| D4 Unassigned strip | **Agree for reviews** | Scratch narration should be audible in an editor’s review. Flag automatic main routing in final preflight and allow explicit acceptance where policy permits. Treat a missing mix or main bus separately. | Low–moderate |
| D5 Sampling | **Now agree for one-to-one results** | Reversing a source-indexed grade can reuse the same graded frames. Temporal noise reduction still needs input handles beyond output coverage. | Low now, moderate later |
| D6 Extension values | **Agree** | Keep an unknown point and reject broken opacity. Use the effect’s version and reserved object syntax. Define literal versus typed references. | Low–moderate |
| D7 Representation selection | **Agree conditionally** | Multiple editorial and review proxies can coexist within one role. Enforce uniqueness per rendition and applicable channel interval. | Low–moderate |
| D8 Copying unfamiliar data | **Agree with one guard** | Duplicating an identical range can duplicate an external tracking-session identity. Require a dependency on object identity, an explicit capability or a prohibition on unsafe copies. | Low–moderate |
| D9 Snapshot properties | **Agree** | A laptop and workstation have different resources for the same snapshot. Derive closure, completeness, playability and re-renderability. Read approval from immutable history. Keep the exact evidence. | Low for model, moderate for checks |
| D10 Division and anchors | **Agree** | The first trim removes A’s tail without division or a cue on the removed section. Require inheritance before the first general split in stage 2. | None for stage 1 |
| D11 Default sampling | **Agree on class 1** | The selection rule is deterministic. Qualify the general claim about reversing already sampled frames. | Low |
| D12 Adjustment source | **Agree** | A bin item can have two placements over different scenes. Evaluate each in context. The asset ID alone cannot identify a reusable output. | Low beyond P02 |

**D2 and D8 compatibility boundary.** The existing [unknown-block protections](format-specification.md#blocks-from-outside) offer a good basis. Carry plain members only when they are inherently safe to duplicate. A block following an unchanged range alone cannot protect a unique external identity. Definers must use a dependency or capability the writer can enforce. Where the durable object ID is a table key rather than a member a block can follow, use a capability requirement or a supported nonduplication rule. Never guess which opaque strings to rewrite. Preserve the distinction between widening tomorrow’s subclip definition and retroactively changing a past cut. Strong mandatory restrictions would need a separate future mechanism.

**D4 and D9 delivery boundary.** The [current route calculation](../crates/core/project/src/play.rs#L319) has a defined fallback for an unassigned track. A valid automatic route proves what will be heard. It cannot establish whether the producer intended scratch narration to appear on the master. Record selected revisions and output settings, expose exceptions and pin the exact movie reviewed. A closed snapshot may explicitly list missing inputs. A digest alone cannot restore lost evidence. Keep save, publication, acceptance and approval separate.

**D5 and D11 sampling boundary.** The [result contract](format-specification.md#grade-and-composite) stores a source-indexed result. A grade covering frames 100–199 survives a change of playback direction. A source-indexed temporal processor may still need frames 98–201 as inputs. Keep the result’s output coverage separate from the source material actually read. Add a method, version, map and boundary policy where the output depends on them, including future baked retiming.

The [default frame rule](format-specification.md#3-maps-and-speed) determines which side of a boundary is entered. Take six source frames and three output frames at double speed. The forward map starts at 0 and ends at 6. Reversing the continuous map starts at 6 and ends at 0.

| Direction | Source positions at output starts | Selected frames |
|---|---|---|
| Forward | 0, 2, 4 | 0, 2, 4 |
| Backward | 6, 4, 2 | 5, 3, 1 |

Both answers follow the rule. Exact reversal of the sampled forward list would be 4, 2, 0. Qualify the specification’s and report’s wording. Preserve the deterministic rule unless the product explicitly requires a different operation.

## D3 and Q1 — Two writers and the nesting limit

**Documented.** The [structural save check](../crates/core/storage/src/save.rs#L276) compares sets of sequence and snapshot relationships. [New and existing records](../crates/core/storage/src/save.rs#L374) receive different treatment. A new outer sequence can use an existing sequence under the stated constraints. The [reader](../crates/core/project/src/checks.rs#L388) detects both cycles and excessive depth under rule 14. The [depth limit is 64](../crates/core/project/src/play.rs#L17). The [checked save](../crates/core/storage/src/save.rs#L657) refuses newly found rule 14 violations.

**Where Claude is right.** Suppose G is an asset-only group forever. Adding A → G cannot close a sequence cycle through G if G can never add G → A, change classification, replace a constituent edit or acquire any other outgoing sequence dependency. The earlier counterexample relied on a mutable classification. The revised invariants exclude it.

**Where the proof stops.** Consider one valid chain of 63 sequences, all following the working view. G is an existing immutable leaf group. Writer A holds the deepest edit. Writer B creates a fresh outer sequence and its new edit, using a separate bin claim. Neither changes the other’s record. Start both checks from the same accepted state.

| View | Path | Sequence count | Rule 14 |
|---|---|---:|---|
| Starting state | S1 → … → S63 | 63 | Within limit |
| A adds the proposed group use | S1 → … → S63 → G | 64 | Within limit |
| B makes a new outer sequence | New → S1 → … → S63 | 64 | Within limit |
| Both changes visible | New → S1 → … → S63 → G | 65 | Exceeds limit |

There is no cycle. All three group invariants hold. Each individual check could accept its state. The combined state fails the depth rule. This challenges the proposed exception. The existing folder restriction currently prevents A’s new group edge. Do not report this as an observed race in the shipped code.

**Separate reader concern to investigate.** The traversal’s visited set is keyed by sequence and view. A subtree reached first by a short path may be skipped on a longer path. Use the same root with one short route to X and one route reaching X as the 64th sequence. Give X one more child. Check both traversal orders. A visit at shallow depth alone cannot certify the remaining depth on every path. Confirm against the actual implementation before filing a defect. Consider separate cycle detection and a longest-path or remaining-depth check for acyclic paths.

**Recommendation.** Keep existing restrictions through the solo stage. Consider groups first if immutable kind and constituent ownership, both edit records, maximum depth, future effect and link edges, unsupported older writers, import, restore and missing relationships are covered. One option is a consistently enforced reserved terminal level for groups. Evaluate the effect on existing valid projects and all readers before changing the limit. Another is commit-time coordination of affected structural dependencies. Prefer that or a general structural token if the narrow exception cannot be proved safe. Ordinary trims, rides, grades and captions should remain independently writable. Repeat the linked ripple and simultaneous mixer save from the [production exercises](production-exercises.md). Moderate for a proven exception, high for general coordination.

## The five new findings in the revised report

### N1 and X12 — Sound timecode

**Strongly agree on precision. Refine the clock model before first audio ingest.** The current [Timecode type](../crates/core/project/src/records/shared.rs#L492) stores a frame count and drop-frame flag. [EBU Tech 3285 v2, pp. 10–11](https://tech.ebu.ch/docs/tech/tech3285.pdf#page=11) defines the Broadcast Wave reference as the first sample’s count since midnight, interpreted using the format chunk’s sample frequency. The [iXML SPEED documentation](https://www.gallery.co.uk/ixml/object_Details.html) distinguishes timestamp, file and digitiser sample rates and optional timecode display metadata. A recorder cannot be assumed to supply every field. Preserve competing observations and explicitly resolve conflicting metadata according to the source format.

At 48,000 Hz and 24 fps, one frame is 2,000 samples. A recorder starting 1,307 samples after a frame boundary is 27.229 ms into that frame. Truncating to the containing frame loses those 1,307 samples. Rounding to the nearest frame would introduce a different error. Verify exact sync after disconnecting the recording.

| Preserve when available | Why |
|---|---|
| Original reference count and timestamp sample rate | Recover the exact instant before resampling or reinterpretation. |
| Native stream rate and accepted playback interpretation | Keep sample positions stable through a changed playback rate. |
| Rational timecode display rate and drop-frame mode | Recreate labels without guessing a missing rate. |
| Origin, source provenance, accepted override and date or rollover context | Resolve midnight crossings, contradictory metadata and future audits. |

Use an explicitly distinguishable audio timestamp or versioned representation. Do not silently repurpose the existing frame member. Include cases for missing labels, differing clocks, midnight rollover and conflicting file/iXML evidence. A sync result should preserve the chosen offset even if metadata is later corrected. Low–moderate.

### N2 — Pre-fader sends under mute

**Agree.** Both inspected implementations support the central finding. Test a pre-fader effects feed, the destination bus, a stateful post-insert and any more comprehensive silence operation separately. See P05 and D1. Low for the definition.

### N3 — Picture transparency

**Strongly agree.** The [normal blend text](format-specification.md#picture) leaves intrinsic pixel alpha underspecified. Use [W3C source-over](https://www.w3.org/TR/compositing-1/#simplealphacompositing) in the declared compositing space. Let Cs and Cb be premultiplied RGB, As and Ab their respective alpha values, and p the placement opacity including applicable coverage.

```text
Cout = p × Cs + Cb × (1 − p × As)
Aout = p × As + Ab × (1 − p × As)
```

| Source alpha | Background alpha | Placement opacity | Expected output alpha |
|---:|---:|---:|---:|
| 0 | 0.5 | 1 | 0.5 |
| 0.5 | 0 | 1 | 0.5 |
| 0.5 | 0.5 | 1 | 0.75 |
| 0.5 | 0.5 | 0.5 | 0.625 |
| 1 | 1 | 0.5 | 1 |

Verify RGB as well. For a half-alpha red source over a half-alpha blue background at half placement opacity, premultiplied output RGB should be (0.25, 0, 0.375) and alpha 0.625 in the chosen linear space. An identity adjustment over that same backdrop leaves the backdrop unchanged. Keep those two operations distinct.

Define absent alpha, straight-to-premultiplied conversion, zero-alpha RGB, filtering and resampling, colour transform conventions and numerical tolerances. Preserve legitimate HDR intermediate values. Check independent CPU, GPU and browser references. Low–moderate for the rule, high to verify.

### N4 — Prepared J-cuts

**Agree for streams with a defined common origin.** Use independent picture and sound ranges in one subclip to keep each prepared pair together. Define how their clocks align. Independently synced recordings require an explicit association such as a group. E03 still describes and tests two loose markers. Retain them for notes and replace the prepared-edit acceptance case with two different J-cuts on the same asset. Verify lead-in, trailing audio, mixed clocks and the group case. Low.

### N5 — Shared graphics

**Agree on the generated asset.** A snapshot protects the old spelling in an approved trailer. Open that trailer for an unrelated edit after ten other uses accept a correction. A latest-definition lookup could now change the trailer. Establish follow, pin, per-use override and make-independent behaviours. Initially a deliberate independent copy with origin information may meet the need. Keep simple titles as composites over transparent sources. Identify effective font resources by content where permitted, record substitutions and retain a playable result when editing resources are unavailable. Low to specify, moderate for linked editing.

## Additional findings for tracking

These are proposed local IDs for Fable to reconcile with the next revision. They extend the revised report’s N1–N5.

| ID | Issue | Priority | Cost |
|---|---|---|---|
| N6 | Concurrent growth at opposite ends of a sequence chain can exceed depth without a cycle. Investigate the related visited-set concern separately. | High | Moderate |
| N7 | A role alone cannot distinguish simultaneous legitimate proxy renditions. | High | Low–moderate |
| N8 | Freshness needs the effective mapping and processing definition. | High | Low–moderate |
| N9 | Rendered generated assets need recipe-based provenance. | Medium | Low |
| N10 | Automatic main routing cannot establish intended inclusion in a final delivery. | Medium | Low |
| N11 | A divided continuous hold can create false anchor ambiguity. | Medium | Low–moderate |
| N12 | Reversing a continuous map can select different frames from reversing the sampled list. | Medium | Low |
| N13 | An actively edited trailer needs a way to retain an earlier shared graphic. | Medium | Low–moderate |
| N14 | Timestamp and playback clocks can differ. Preserve the timestamp’s own basis. | High | Low–moderate |

## Evaluation of the five stages

### Stage 1 — Minimum controlled Rune trim

**Agree with the milestone, narrow its prerequisites.** The [first Rune trim](../ROADMAP.md#first-trim-saved-from-rune) shortens A’s tail. It never opens a head, divides a clip or writes a custom effect. Approve signed clip counts now and decide safe extension forms before distributing readers. Neither is technically necessary for this isolated fixture. Preserve the existing roadmap’s storage safeguards. A controlled trial requires separate authorisation.

1. Document fixture media paths or root mappings, exact clocks, colour assumptions, opaque SDR Rec. 709 picture, linear combining and expected revisions. Use demonstrated local storage.
2. Make the editor use the checked save path exclusively in both modes. Distinguish refusal, failure and uncertain outcome. Keep the edit in memory for this trial. Never report an unconfirmed save as successful.
3. Shorten A by twelve frames and close the picture gap. Independently reopen picture 21 with audio edit 12 and mix 7. Review A must still resolve to picture 20.
4. Compare CPU and GPU output before display transforms. Picture 21 shows A source 1083 at frame 83 and B source 500 at frame 84. Review A shows A source 1084 at frame 84. Switch back to catch a stale cache.
5. Preserve the slam at sample 240,000. The later reconform proposal is 216,000 because twelve frames at 24 fps equal 24,000 samples at 48 kHz. Do not save that proposal in the picture-only trial. Preserve unrelated revisions and demonstrate failed saves honestly.

This is a moderate integration milestone. Use the [twelve-frame example](twelve-frame-change.md) for subsequent multi-department checks. Do not imply the limited trial establishes production safety.

### Stage 2 — Before trusting real work

**Agree with amendments.** Move item 15 ahead of trusting irreplaceable production work to one file. Enforce the storage configuration, preserve durable drafts, reconcile uncertain saves and define explicit recovery of unreadable heads before relying on the writer. Restore linked members together, retain evidence of damage and preserve unrelated later work. Moderate–high.

| First durable operation | Evidence which may be lost if deferred |
|---|---|
| Ingest | Logical IDs, selected components, package and track provenance, acceptance strength, channels, coverage, exact clocks, spatial interpretation, held-offline choices, image-set inventory and gaps. Identify missing or conflicting values. |
| Audio ingest | Original timestamp, timestamp clock, playback clock, optional timecode rate and drop-frame mode, origin and known rollover context. |
| RAW use | Selected development, formula and sidecar identity. Advanced controls can arrive later. |
| First proxy or transcode | Rendition purpose and identity, all input slices, exact mapping, orientation and framing, timing and channel conversion, baked processing and resources, recipe revision for generators, output identity and producer provenance. |
| First saved creative work | Colour and alpha contract, stable versioned effect names, defined generator timing, contextual adjustments, mixer routing and automation targets as each feature arrives. |
| First general split, copy or dependent result | Ancestry, anchors, unknown-data rules and effective input scopes. Do not wait for the first caption if division is offered earlier. |

**Additional ingest issue — variable or discontinuous timing.** A phone recording with gaps or irregular presentation times is converted to a constant-rate proxy. A nominal rate pair cannot prove which source frame supplied each proxy frame. Preserve authoritative timing and a defined mapping, create a normalised representation with a traceable mapping, or explicitly require conversion before faithful editing. Include duplicate and dropped frames and an offline reconform test. Avoid imposing a large timestamp list on ordinary constant-rate media. Moderate for a policy and representation, high for general playback and conform.

### Stage 3 — Collaboration, review and browser use

**Agree with revisions.** Progress three workstreams independently where possible.

- **Shared storage.** Demonstrate writer exclusion, claim generations, stale-write rejection, atomic linked edits, structural safety, consistent snapshots and recovery across each supported platform and share. An interrupted retry must resolve exactly once. Protect approval evidence, active transfers and older linked results from cleanup. High.
- **Delivery and approval.** Pin actual selections, settings by value, output transforms, resources, caption burn-in or sidecar choices and retained evidence. Preserve reviewer, purpose, scope, time, withdrawal and supersession. Review and delivery work need not wait for general sequence nesting. Moderate.
- **Browser.** Verify exact frame, sample and channel equivalence, a baked look applied once, missing capabilities and safe checked commands. Reopen an approved movie after a new delivery. Keep unresolved states visible. High to verify.

Agree the [Cadence Link](architecture-review.md#cadence-link) identity and dependency contract with the FX lead earlier, while the two apps are defining project, composition, output, immutable revision and retained-result identities. Compare the private fork directly before claiming compatibility. Live rendering can remain later. Low–moderate to agree the contract, high for implementation.

### Stage 4 — Continuous architectural provisions

**Agree with the substance.** Treat this as a checklist throughout development. Preserve subclip membership, RAW ownership, reusable graphic definitions, shared effect references and analysis, external Script It and word identities, source-specific import receipts, managed-copy provenance, future sampling methods and linked sound outputs as relevant contracts are introduced. A matte needs the output stage it reads. An expression should be preserved without executing it on open. Low to reserve these boundaries. Avoid claiming a reserved name proves compatibility.

### Stage 5 — Safe deferrals

**Mostly agree.** Defer convenience groups, marker cosmetics, notes, palettes, searches, narration, templates, rolls, crawls, unbounded sources, advanced routing, wider layouts, caption display ordering, presets and individual importers. Imported send mute or follow-pan choices must be preserved, faithfully translated or explicitly reported even if authoring waits. Caption selection and compositing order become durable when a delivery depends on them. Preserve the one-way FilmCraft `.fcproj` scope and exclude `.fcmod`. Low for the policy.

## Recommended order of work

This is a dependency order, not an implementation authorisation. Protect the shared FX contract and other stage 4 provisions alongside the steps below.

| Order | Work | Needed by |
|---:|---|---|
| 1 | Controlled fixture, checked save, independent reconstruction and renderer comparison | First Rune experiment |
| 2 | Signed clip clocks, extension values and references | General editing and distributed readers |
| 3 | Durable drafts, uncertain-save reconciliation, explicit recovery and storage enforcement | Trusted solo writing |
| 4 | Accepted media, component associations, renditions and channel mappings | First ingest |
| 5 | Resolved interpretation, sample-accurate timestamps and irregular timing policy | First ingest |
| 6 | Derived-media mapping, effective development and processing provenance | First proxy |
| 7 | Colour, alpha and deterministic composition | First saved creative picture |
| 8 | Anchor inheritance, division and unfamiliar data handling | General editing operations |
| 9 | Generators, stable effect names and contextual adjustments | First use of each |
| 10 | Mixer routing, mute semantics and automation identities | First authored mix |
| 11 | Asset-only groups with a complete structural safety argument | Shared synced-media editing |
| 12 | Coordination, consistent snapshots, retention and demonstrated storage | General concurrent production |
| 13 | Delivery manifests, exact retained evidence and append-only approvals | Production review |
| 14 | Browser equivalence and verification of the approved artifact | Production browser workflows |

## Final recommendations on the 18 decisions

Use the numbering in the [revised decision list](project-model-completeness-review.md#decisions-for-the-maintainer). Q4 is recovery and Q5 is the nine proposals, the reverse of the fourth and fifth entries in the original remediation list. These are recommendations for the maintainer.

| ID | Verdict | Recommendation | Cost |
|---|---|---|---|
| C1 | Approve | Generated assets and finite streams. Hold one frame for stills. Defer genuinely unbounded sources. | Low |
| C2 | Approve revised form | A bin source with contextual evaluation, mixed once in premultiplied RGBA. No retained adjustment result initially. Define transitions before use. | Moderate |
| C3 | Amend | Accept authoritative file, document or operator associations. Enforce uniqueness within rendition and logical channel coverage. Keep deliberate sync separate. | Moderate |
| C4 | Approve | Keep scans local, persist deliberate evidence, require positive comparison and make ambiguities visible. | Low–moderate |
| C5 | Amend | Name and version FilmCraft’s default pipeline. Write effective settings for new work. Define RGB and alpha equations and numerical conventions. | Moderate |
| C6 | Adopt Claude’s mute position | Keep pre-fader sends alive. Define stateful tails, bus behaviour and any complete-silence action separately. | Moderate |
| C7 | Approve | Choose a controlled neutral namespace with permanent versioned effect IDs. | Low |
| C8 | Adopt Claude’s compatibility approach | Supporting writers enforce editorial bounds. Report legacy violations. Avoid locking an entire cut for an editing aid. | Low–moderate |
| C9 | Approve | Independent logging and RAW records. Prefer deliberate entries over imported and observed values, expose competing authored choices and capture effective development from first use. | Moderate |
| C10 | Amend | Simple titles as composites, shared graphics as generated assets. Provide a way to retain earlier definitions in active work and recover font-dependent results. | Moderate |
| C11 | Strongly approve with amendments | Preserve exact sample timestamp, its clock and origin, optional display rate, drop-frame mode and known rollover context. Use an explicit representation. | Low–moderate |
| Q1 | Conditional groups first | Prove depth and dependency safety in addition to acyclicity. Keep restrictions or coordinate structural changes if the proof fails. | Moderate–high |
| Q2 | Approve | Append-only approvals with exact retained evidence, reviewer, purpose, scope, withdrawal and supersession. | Moderate |
| Q3 | Approve now | Permit negative clip-clock positions. Keep sequence positions nonnegative. | Low |
| Q4 | Approve direction | Move recovery earlier. Record an explicit decision, restore linked members together, check current heads and preserve independent work. | Moderate–high |
| Q5 | Approve with qualifications | Keep the other provisional rules including tested limits. Scope asset inputs. Allow automatic main routing with a visible report and explicit preflight for authoritative outputs. | Moderate |
| Q6 | Adopt narrower scope | Keep source-indexed results for ordinary work. Capture actual input handles for temporal effects and method, version and map when output depends on them. | Low now, moderate later |
| Q7 | Approve | Enforce demonstrated storage configurations before trusted writing. Offer read-only access elsewhere until verified. | High validation cost |
