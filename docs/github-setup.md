# GitHub setup for the four suite repositories

**Audience** — the person setting up the destination GitHub account or organization. The [roadmap](../ROADMAP.md#repository-transition) and [repository layout](architecture-review.md#repository-layout) define the split. Read [AGENTS.md](../AGENTS.md) first. This document describes planned work. It grants no access or implementation approval.

## 1. Confirm the destination

Read this guide and its relative links at the same source commit. Record the source repository and full commit ID. The planning branch contains documentation. Request the separately reviewed Rune source revision before attempting any code migration. A documentation checkout alone cannot supply the editor.

Use the operator’s own sign-in. If using GitHub CLI, check the active account with [gh auth status](https://cli.github.com/manual/gh_auth_status) and avoid displaying tokens. Check the **Owner** field and creation permissions using [GitHub’s repository setup guide](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository). The signed-in user and destination owner can differ.

Confirm these choices together with the operator before making changes.

- The exact destination owner, which must differ from the account hosting these notes.
- Visibility for each repository and the people or teams who need access. Recommend private until the owner decides what to publish.
- Whether empty repository creation is authorized, which existing repositories to reuse and which history to preserve. Treat a name collision or inaccessible repository as unresolved.

## 2. Prepare the repository map

Replace `<owner>` with the confirmed personal account or organization. Return the four exact destinations, visibility, access and any conflicts for review. Never use the source remote as a default push destination.

| Target | First contents after separate migration approval |
| --- | --- |
| `<owner>/suite-docs` | Overview, roadmap, handoff, design decisions, project format, production exercises and these two onboarding guides. Preserve relative links. |
| `<owner>/suite-libs` | Shared Rust workspace including the required Craft Libs crates, frame and link interfaces, engine, project and composition records, Rune controls, gallery, common assets, fixtures and tooling. |
| `<owner>/suite-editor` | Editor desktop, browser and CLI hosts, native connector receiver, editor-specific panels, commands, tests and release packaging. |
| `<owner>/suite-vfx` | The FX lead’s approved enhanced fork, compositor, connector endpoint, importer and cleared native helpers. Follow the [FX developer handoff](vfx-port.md). |

## 3. Create only the approved destinations

After explicit authorization for repository creation, create only missing repositories under the confirmed owner. Leave new repositories empty for history import. Skip generated README, license and ignore files. For existing destinations, report the current branch and contents before proposing any integration. Leave the source repository, existing worktrees and remotes untouched.

Verify the owner, visibility and URL of each destination independently. Empty repositories can have no branch yet. Report the four verified URLs, unresolved access and which actions were actually taken. Invitations, visibility changes, history transfers, code publication and CI configuration each require authorization covering that action.

## 4. Plan the handoff

Once migration is approved, preserve a recoverable source revision and review the files and history selected for each destination. Exclude credentials, local settings, production footage, caches, build products and restricted assets. Retain applicable notices. Use separate checkouts, review the push destination before each write and preserve existing history without force-pushing. Confirm the FX, connector and Craft Libs revisions together. Check history for private material and restricted SDKs before transfer. Keep a record of permitted components in the authorized workspace.

Publish the documentation first and give the FX developer its new guide URL. Record the first reviewed `suite-libs` commit available to both apps. The FX team can preserve its working egui baseline while adopting each shared library. Each app pins its own library revision and lockfile. Follow the [upgrade checks](architecture-review.md#changes-across-repositories). Report the source-to-destination commit mapping and remaining gaps before considering retirement of the original checkout.
