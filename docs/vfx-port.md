# FX developer handoff · EffectCraft and the editor connector

**Start from your GPU-enhanced EffectCraft fork.** Choose the working revision you trust, including the matching FilmCraft connector, Craft Libs crates and the private improvements cleared for this project. Keep developing features in the working app. You own the compositing workflow and the FX side of the connection. Propose the shared GPU, cache and rendering interfaces with the editor and library maintainers.

**First deliverable.** Give the editor lead one reproducible shot and the smallest frame request that renders it. Include the matching source revisions, expected image and any missing dependencies. A short note with a diagram or trace is enough. Reuse existing evidence where available. A full inventory, Rune redesign and crate reorganization can wait.

## Reference and scope

**Decision · 18 December 2026.** The chosen fork becomes the independent FX codebase after authorized import. Keep its history, attribution, notices and a recoverable source revision. There is no ongoing upstream synchronization or compatibility target. Preserve the existing egui workflow, workspace, lockfile and project reader while they support active work. Use the suite’s role-based paths below regardless of display names.

**Reported by the FX lead.** The fork includes GPU rendering into FilmCraft, revised caching, EXR work, AEP import, plug-in handling and helper bridges. Confirm which paths work in the selected revision, on which machines, and which are still experiments. GPU residency, process boundaries, plug-in coverage and performance in the new editor remain unverified.

**Scope of this handoff.** Start with the existing work and the requested plan. Preserve local changes. For any import, confirm the approved destination, visibility and rights for the selected history, code, assets, SDKs and helpers first. Keep restricted material and private source details in the authorized workspace. Repository creation, migration and publication need separate authorization.

## Who owns what

| Destination | Bring across or coordinate |
| --- | --- |
| `suite-vfx` · FX lead | The working fork, authoring, scene writer, animation, mask tools, AEP importer, render queue and FX end of the connector. Retain the native plug-in host and external helpers here initially. |
| `suite-libs` · shared maintainers with FX lead | Seed with the connected Craft Libs crates required by the working configuration, including their transitive dependencies. Share link and frame contracts, GPU resources, cache, EXR handling and rendering operations as their behavior is verified. |
| `suite-editor` · editor lead | Bring over the receiving side of the FilmCraft connector. Map placement time to FX time, request and present frames in Rune, handle cancellation, replacement, undo and export. Keep the editor’s format independent of FilmCraft. |
| `suite-docs` · both leads | Record agreed interfaces, ownership, compatibility checks, supported paths and open questions. Put build instructions and the cleared test shot beside the code that runs them. |

Both apps pin reviewed `suite-libs` revisions independently. Neither app imports the other’s workspace. A native renderer can run behind the existing connector while shared pieces move. Keep the browser on portable records and mapped proxies. Leave native plug-ins, device handles and SDK dependencies out of its build.

### Where to put new work

Use these destinations in your plan. Start with modules where practical and create folders only as needed.

```text
suite-vfx/
  apps/desktop/              Existing egui host, later Rune
  crates/compositor/         Authoring and artist tools
  crates/link/               FX side of the connector
  crates/import/             AEP scene import
  crates/plugins/            Native plug-in host
  helpers/                   External renderer and plug-in processes
suite-libs/
  ports/craft-libs/          Optional home for crates that must move together
  crates/core/links/         Project, composition, output and revision resolution
  crates/media/frame/        Frame description and interpretation
  crates/media/cache/        Reusable cache logic
  crates/providers/exr/      EXR access once shared
  crates/gpu/                Device, surface lifetime, synchronization and transfers
  crates/rendering/          Graph, color, CPU and GPU execution
  crates/vfx/                Portable composition and evaluation
suite-editor/
  apps/desktop/              Native receiver for the connector
  crates/editor/src/         Timeline mapping, commands and Rune monitor
suite-docs/
  docs/                      Shared decisions and comparison cases
```

## First joint check

1. **FX lead** — choose a small cleared shot with a feathered, animated mask over an EXR plate. Record how to open and render it, the dependency revisions and features, and any required providers. Compare the same frame in standalone FX and the existing FilmCraft connection. Record the expected channels, alpha, working color space and output transform. If a path cannot run, say which step is missing.
2. **FX and library leads** — trace the actual route from composition to displayed image. Identify the process, device and owner at each step. Show how the consumer waits for readiness, releases the frame and cancels stale work. Separate CPU uploads and readbacks from GPU copies. Mark unmeasured transfers unknown. Keep the existing transport where it works.
3. **Editor lead** — agree on the request and reply below. Use the same shot and reference image to exercise an in-memory preview in the native Rune monitor when ready. The editor can design its own project records in parallel. Connecting FilmCraft’s editing engine follows that design. A successful FilmCraft demonstration alone does not establish Rune integration.
4. **Together** — compare the same source frame at matched quality and transform. Check the mask edge, alpha, color, frame order and a backwards seek. Record tolerances and mismatches. Drop the session with a frame in flight. A late result must never replace a newer frame. Offer a retained render matching the accepted revision if available, otherwise report exactly what is missing.

### What crosses the connector

| Exchange | Minimum information to agree on |
| --- | --- |
| Request | Project, composition and output IDs, resolved revision or explicitly temporary preview, exact time and rate, dimensions, channels, color, alpha and quality. Include a request ID and session generation. |
| Reply | Echo the request identity and generation, identify the result actually rendered, and describe the pixels. Supply a compatible surface with readiness and release rules, CPU pixels or an explicit reason the request cannot be served. |
| Change or disconnect | Identify affected ranges, supersede old requests and release their resources safely. Invalidate dependent cached frames. Keep preview changes separate from acceptance and export. |

**Paper example.** In picture 21, sequence frame 84 maps to shot B source frame 500. The feature and trailer both use composite 3. Preview composite 4 in the feature, interrupt the connection, then reconnect. The editor may accept a complete 4 for the feature alone. The trailer stays on 3. Undo restores the feature’s earlier choice without undoing the artist’s work. A second operator can reopen Review A on 3 and Review B on 4 with FX closed using retained outputs. A cache entry alone is insufficient.

## Incremental port

- **Preserve the baseline.** Retain coupled modules together until a move is useful. Keep existing crate names and paths where practical. Preserve one writer and undo history for each scene. Keep ordinary development moving while the four repositories are prepared.
- **Share one operation at a time.** Start with the existing frame path. Compare the fork’s cache against the needs of playback, previews, thumbnails and filmstrips before building a second cache. Identify what the EXR reader preserves or drops. Compare output before and after each move and keep a rollback revision.
- **Keep extensions optional.** For AE and OFX plug-ins and external 3D or splat renderers, distinguish working routes from planned ones. Record provider identity, version, parameters and missing-provider behavior. Test a failed helper. Keep the source intact and block an incomplete final render. AEP project import is a separate capability.
- **Migrate UI and storage separately.** Keep egui usable while replacing individual panels with Rune. Test conversion on copies of working scenes. Check timing, layers, expressions, effects, undo and reopen using both a single document and a folder project. The current examples are `Shot 042.cadfx` and `Shot 042_cadfx/`. Preserve original scenes and flag unsupported content.

## What to send back

- Which revisions belong together, which features work today and which pieces need separate access?
- How does one frame reach FilmCraft today, and which call should the Rune editor implement first?
- Which connected crates must move together, which can become shared immediately, and what should remain in FX?
- What did the shot comparison show, what remains untested, and what one decision or change do you need from the editor team?

See the [ownership map](architecture-review.md#standalone-effects-application), [Link architecture](architecture-review.md#cadence-link), [project rules](project-format.md#cadence-link-references), [roadmap](../ROADMAP.md#cadence-link) and [repository setup guide](github-setup.md). The proposed folders describe destinations. The FX lead chooses the least disruptive migration sequence within these boundaries.
