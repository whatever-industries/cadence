# Production exercises

[Architecture review](architecture-review.md) · [Format proposal](project-format.md) · [Roadmap](../ROADMAP.md)

These fictional cases challenge the first draft. Read each setup before looking at the expected result. A disagreement between operators is useful evidence. No case has been run in an application. The [architecture review](architecture-review.md) links the professional workflows that informed these examples.

## 1. A documentary relink

**Setup.** At ingest, cards A and B each contain a file named C0001 with overlapping timecode. Sound rolls 17 and 18 both contain scene 6, take 2. The selected interview uses camera A, then B, while the sound stays on roll 17, channel 3. A transcript marks a word beginning 240 samples after the sync point. The editor uses proxies on a laptop. A finishing system mounts camera originals under different paths.

**Challenge.** Switch picture angle, replace one proxy with its original, then hand off to a sound editor who needs access to the separate microphone channels.

| Step | Required evidence | Unsafe shortcut |
| --- | --- | --- |
| Choose the original | Card identity, verified asset version, stream and documented proxy-to-source time map | Pick the first C0001 with matching timecode |
| Switch angle | The selected picture angle changes. Sound stays on roll 17, channel 3 with its own sync map | Make the audio follow the camera automatically |
| Locate the word | Transcript version, recording, channel and original sample interval survive both changes | Store only a sequence frame number |
| Expand the mix | Supply a mapping back to the matching source channels and available handles | Treat the stereo guide as the only surviving source |

If the roll identification is missing and both candidates still match, leave the ambiguity visible. Let the operator audition and confirm. Record that choice with its evidence. Rebuilding the search index must preserve it.

**Timing check.** At 30,000/1,001 frames per second and 48,000 samples per second, one picture frame spans 1,601.6 samples. Five frames span exactly 8,008 samples. Rounding five separate durations to 1,602 yields 8,010. For an event anchored 240 samples beyond a sync point that moves forward by five frames from zero, the new position is sample **8,248**. Preserve the exact map and round only at the destination boundary. The tie rule for non-integral endpoints remains open.

**What would falsify the design?** If the camera switch changes the microphone, the word drifts, or the conform depends on the order the drives were scanned, stable object IDs alone have failed.

**Operator question.** The sound editor corrects the sync offset after a transcript was approved. Which words should move in the cut? The proposed answer keeps the words tied to the recording, derives their new sequence positions and flags any placement-specific notes for review. The previously approved cut retains its old sync map.

## 2. Two reels and a trailer

**Setup.** A feature and trailer cut share a bin. The assistant also organizes Reel 04. The same VFX shot appears in the feature and the trailer under two different placement IDs. The feature plays the source forward. The trailer plays it in reverse. Both currently select render 3.

1. The feature editor adds a dissolve requiring six incoming frames before the selected range [500, 572). Render 3 only covers [500, 572). It lacks [494, 500).
2. The trailer editor trims the reverse shot within its available range. The assistant moves a different sequence from Reel 04 to Selects.
3. VFX supplies render 4 covering [494, 572). The feature editor accepts it for the dissolve. The trailer editor keeps render 3.
4. The producer requests the previous feature cut and the current trailer together.

**Expected result.** The feature editor can save an unfinished edit with a clearly identified coverage warning. A final delivery requiring the missing frames cannot be approved as complete. Both cuts can advance independently if separate sequence ownership is supported. Moving a sequence must leave its identity and references intact. Render 4 becoming available changes neither cut until accepted. The producer gets a new named selection of exact revisions, with the older render retained for any use that still needs it.

**Challenge to the ownership proposal.** Have the assistant move the *same* sequence while an editor invokes Save Bin on its former parent. The request must identify which membership revision determined the selection. If that revision has changed, report the move and ask the editor to confirm the new scope. A pending trim must neither disappear nor silently travel with the move.

**Challenge to copying.** Restore the earlier feature as an alternate and change a nested title. The original approval must still resolve to its old title. Identify which nested elements are independently editable copies and which remain pinned references. An unavailable title generator may permit viewing a supplied render while blocking a title edit.

## 3. A save that might have succeeded

**Setup.** Picture is at revision 20. Editor A has ownership generation 7. A submits one save with a unique operation identity. The connection drops before a reply. Editor B later receives generation 8. The cases below start independently.

| What actually happened | Expected behavior after reconnect |
| --- | --- |
| A’s save committed as 21. B subsequently committed 22. | The authority can confirm A’s original 21 even though 22 is current. Retrying the same request cannot create a new revision or reset the head. |
| A’s save never committed. B acquired generation 8 without editing. | Revision 20 still matches. Reject generation 7 anyway. Preserve A’s local draft and offer a new claim or an alternate. |
| Some data was staged but there is no durable decision. | Keep the last complete state visible. Resolve the outstanding operation before allowing a conflicting retry. |
| The operation history is unreachable or no longer conclusive. | Show an uncertain outcome. Preserve the draft and require reconciliation. Do not claim either success or failure. |
| The same operation ID arrives with different content. | Reject the mismatch. Never treat a different request as a successful retry. |

**Evidence needed later.** Capture the operation identity, content identity, starting revisions, ownership generation, publication decision, resulting revisions and what each fresh reader sees. Repeat with a process crash, sleep, a physical network disconnect, a full disk and a coordinator restart where applicable. A simulated disconnect cannot establish behavior of a real share.

## 4. When every individual write looks valid

**A torn snapshot.** Sequence X moves from Reel 03 to Reel 04 in one valid transaction. A snapshot reader sees Reel 03 before the move and Reel 04 afterward. Both revisions are valid, yet X appears twice. Reading in the opposite order can omit X altogether.

**Expected result.** A snapshot must be explainable by one consistent set of decisions. Include both sides of the move or neither. If that cannot be established, retry or report that capture is unavailable. A timestamp and a list of the newest files do not establish consistency.

**A circular nest.** Sequences A and B start independent. One editor nests B in A while another nests A in B. Each proposal looks safe against its starting state. The danger arises if both references automatically follow current revisions.

**Expected result.** Validate the dependencies used to decide that a change was safe, even when those dependencies were only read. Reject or rebase a conflicting proposal, or pin acyclic earlier revisions explicitly. A reference to an older revision is safe only if the actual resolved graph terminates. No reader should recurse indefinitely.

**A cleanup race.** A reviewer opens the old snapshot just as a cleanup starts. The newest cut no longer refers to render 3. The trailer and an archive in progress still need it. Cleanup must respect retained snapshots, active reads and pending transfers. If liveness cannot be established, defer deletion.

## 5. An archive that passes every checksum

**Setup.** A review proxy already contains the display transform. The facility’s master is scene-referred. A laptop has the review proxy and a different LUT with the same filename. A French delivery replaces the English dialogue while reusing picture.

**Expected result.** Identify which transformations were baked, verify referenced transform content and select the correct viewing target. The laptop can show the review proxy without applying the display transform twice. It cannot claim to recreate the master. A missing LUT is reported even when another file shares its name. The language change produces a distinct delivery record. The English master stays recoverable.

**Restore report.** List the exact snapshot, requested delivery, available and missing artifacts, integrity of supplied files, unavailable editing capabilities, and whether reference playback, editable restoration and a fresh render are each possible. A checksum can verify supplied files while the inventory itself omits a necessary input.

## Review worksheet

For each case, have two operators independently record the version they would open, the objects they can change, the dependency they would pin, what should block delivery and what must remain recoverable. Collect disagreements before revealing the proposed resolution. Record whether each result came from reading, a paper walkthrough, a simulated failure or a real production test.
