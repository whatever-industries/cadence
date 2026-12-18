# Working on Cadence

## Current scope

**Design and documentation only.** Wait for explicit maintainer approval of a specific implementation step before writing code, creating prototypes or executable schemas, adding dependencies, configuring CI or running builds. A roadmap checkbox or research request grants no implementation authority.

Work from the Cadence repository root. Verify the checkout and remote before making changes. Cadence is independent of neighboring projects. Keep their review queues, scheduled tasks, contribution rules and private notes out of this repository.

Start with the [overview](README.md) and [roadmap](ROADMAP.md). Identify the question under discussion and the smallest useful result. Leave unrelated stages alone. Cadence is the suite name. Cadence Cut and Cadence FX are tentative application names. The roadmap carries no delivery dates.

## Evaluate design changes

Read the relevant section of the [project format](docs/project-format.md). Treat the following as working design goals. If a proposal challenges one, explain the production scenario, alternatives, tradeoffs and evidence for changing it.

- Keep one project model and folder-style bin experience across both storage modes. A single document has one active writer. A modular project allows independent writes only where safe coordination has been demonstrated. Browsing never acquires write ownership.
- Account for editorial, sound, color, VFX and captions working on the same timeline. Keep audio editing and mixing independently versioned. A dialogue level ride can proceed independently. Moving linked picture and sound requires one decision across all affected records.
- Preserve stable identities, exact timing and audio sample positions. Keep media observations separate from editorial choices. Make ambiguous relinks visible.
- Distinguish saving, publishing, accepting and approving. An approved snapshot must keep resolving to its exact inputs. Explain what happens after an interrupted save, a stale write or recovery of one bin while other work continues.

## Research and decisions

Use the [architecture review](docs/architecture-review.md) for comparisons. Prefer primary sources and link the relevant documentation. Record the product version or observation date where behavior can change. Distinguish documented behavior, hands-on observations, inference and Cadence proposals.

Challenge assumptions with the [production exercises](docs/production-exercises.md) and [twelve-frame example](docs/twelve-frame-change.md). State who changes what, which revisions survive and what a second operator can reconstruct. Label paper exercises clearly. Reserve claims of successful validation for observed results.

Record open questions and accepted decisions in the relevant design document. Update the roadmap when scope, dependencies or acceptance criteria change. Leave technology choices open until a concrete need justifies a decision.

## Before handing off

- Check affected links, timing calculations, revision references and consistency across documents. Inspect the complete diff and run `git diff --check` on the changes.
- Use fictional or cleared examples. Keep private production material, credentials, local paths and machine-specific logs out of published documents.
- Keep project files and any future disposable outputs on the project volume. Check free space before large operations, during long runs and afterward. Remove only verified disposable outputs from your own work.
- Report what changed, what was verified and which questions remain open.
