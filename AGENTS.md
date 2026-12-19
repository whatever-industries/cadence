# Working on Cadence

## Current scope

**Planning and implementation.** Within the assigned task, make routine decisions independently. For implementation work, proceed through code, prototypes, necessary dependencies, builds and tests without seeking approval for each step. Honor narrower requests for research, planning or review. A roadmap item alone does not start a new assignment.

**Ask before a significant architectural departure.** Examples include replacing Rune, changing project compatibility or write ownership, and moving responsibilities across suite repositories. Explain the production need, alternatives, tradeoffs and your recommendation. Continue independent work while the decision is open. Repository creation, migration and changes to remotes still require explicit authorization.

Work from the Cadence repository root. Verify the checkout, remote and working tree before making changes. Preserve ongoing Rune work, including untracked files. Build on the implementation present on disk and keep unrelated changes out of your commits. Cadence is independent of neighboring projects. Keep their review queues, scheduled tasks, contribution rules and private notes out of this repository.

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

Keep the roadmap current as implementation progresses. Update milestones, dependencies and acceptance criteria when evidence changes the plan. Record significant findings, accepted decisions, their rationale and open questions in the relevant design document. Distinguish proposals, paper exercises, implemented behavior and verified results. Leave technology choices open until a concrete need justifies a decision.

## Before handing off

- For implementation work, run the relevant builds and tests. Report what passed, what failed and what remains unverified.
- Check affected links, timing calculations, revision references and consistency across documents. Inspect the complete diff and run `git diff --check` on the changes.
- Use fictional or cleared examples. Keep private production material, credentials, local paths and machine-specific logs out of published documents.
- Keep project files and any future disposable outputs on the project volume. Check free space before large operations, during long runs and afterward. Remove only verified disposable outputs from your own work.
- Report what changed, what was verified and which questions remain open.
