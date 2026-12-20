---
name: setup-matt-pocock-skills
description: "Configure this repo for the engineering skills: set up its issue tracker, triage label vocabulary, and domain doc layout. Run once before first use of the other engineering skills."
disable-model-invocation: true
---

# Setup Matt Pocock's Skills

Scaffold the per-repo configuration that the engineering skills assume:

- **Issue tracker**: where issues live (GitHub by default; an Atlas vault is also supported out of the box)
- **Triage labels**: the strings used for the five canonical triage roles
- **Domain docs**: where `GLOSSARY.md` and ADRs live, and the consumer rules for reading them

This is a prompt-driven skill, not a deterministic script. Explore, present what you found, confirm with the user, then write.

## Process

### 1. Explore

Look at the current repo to understand its starting state. Read whatever exists; don't assume:

- `git remote -v` and `.git/config`: is this a GitHub repo? Which one?
- `AGENTS.md` and `CLAUDE.md` at the repo root: does either exist? Is there already an `## Agent skills` section in either?
- `GLOSSARY.md` and `GLOSSARY-MAP.md` at the repo root, and the legacy `CONTEXT.md` / `CONTEXT-MAP.md`. If a legacy file exists and is a glossary of domain terms (not, say, the agent context file `CLAUDE.md` links to), offer to `git mv` it to its `GLOSSARY` name and rewrite those names in `docs/agents/domain.md`.
- `docs/adr/` and any `src/*/docs/adr/` directories
- `docs/agents/`: does this skill's prior output already exist?
- An Atlas vault: a folder in the project root that holds `.atlas/` and appears in the Atlas MCP `list_workspaces`. Check that its `Templates/` folder has the `DevTask` and `Note` templates. A vault is a sign that the Atlas issue tracker is already in use; with it, look for `GLOSSARY`, `docs/adr` and `docs/agents` inside the vault instead of the repo root
- Is the `triage` skill installed? (a `triage` skill folder alongside this one, or `triage` in your available skills.) This decides whether Section B runs at all.
- [Bounded contexts](https://martinfowler.com/bliki/BoundedContext.html), in the DDD sense. Almost every repo has just one.

### 2. Present findings and ask

Summarise what's present and what's missing. Then take the sections in order. One section, one answer, then the next.

Lead each section with the recommended answer so the user can accept it in a word. Give a one-line explainer only when the choice genuinely branches; skip the section entirely when exploration already settled it (Section B when `triage` isn't installed, Section C when there's only one bounded context).

**Section A: Issue tracker.**

> Explainer: The "issue tracker" is where issues live for this repo. Skills like `to-tickets`, `triage`, and `to-spec` read from and write to it. They need to know whether to call `gh issue create`, create a note in the project's Atlas vault, or follow some other workflow you describe. Pick the place you actually track work for this repo.

Default posture: these skills were designed for GitHub. If exploration found an Atlas vault with the `DevTask` and `Note` templates, propose Atlas. Otherwise, if a `git remote` points at GitHub, propose that. If a `git remote` points at GitLab (`gitlab.com` or a self-hosted host), propose GitLab. Otherwise (or if the user prefers), offer:

- **GitHub**: issues live in the repo's GitHub Issues (uses the `gh` CLI)
- **GitLab**: issues live in the repo's GitLab Issues (uses the [`glab`](https://gitlab.com/gitlab-org/cli) CLI)
- **Atlas**: issues live as notes under `scratch/` in the project's Atlas vault, and every other project document lives in the vault too (good for solo projects or projects whose documents are kept in Atlas)
- **Other** (Jira, Linear, etc.): ask the user to describe the workflow in one paragraph; the skill will record it as freeform prose

Atlas needs a vault in the project root with the `DevTask` and `Note` templates in its `Templates/` folder. If the user chooses Atlas and exploration found no such vault, stop and ask the user to create the vault in the Atlas app in the project root, with the `DevTask` and `Note` templates in its `Templates/` folder; continue only once they exist. With Atlas, also ask for the key prefix used for tasks without a number of their own (Latin capital letters A–Z only, e.g. `ATL`).

Record the choice in `docs/agents/issue-tracker.md` (with Atlas: the note `issue-tracker` in the vault's `docs/agents` folder). The GitHub and GitLab templates carry a "PRs as a request surface" flag, defaulted **off**. Leave it off: a user who wants external PRs in the triage queue can flip the flag in the file later.

A GitHub or GitLab tracker needs a reachable repo. When the user picks one and no `git remote` points at that host, get the repo URL from them and wire it up (`git init` if needed, `git remote add origin <url>`) before going further. Done when `gh repo view` / `glab repo view` prints the project from inside this directory; if it can't, stop and tell the user what's missing.

**Section B: Triage label vocabulary.** Skip this section entirely if the `triage` skill isn't installed (exploration told you), since an uninstalled skill needs no labels.

If it is installed, ask exactly one question:

> Do you want to keep the default triage labels? (recommended: **yes**)

The defaults are the five canonical roles, each label string equal to its name: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. On **yes**, write them as-is. Only if the user says no, usually because their tracker already uses other names (e.g. `bug:triage` for `needs-triage`), collect the overrides so `triage` applies existing labels instead of creating duplicates.

**Section C: Domain docs.** Default to **single-context** (one `GLOSSARY.md` + `docs/adr/` at the repo root). This fits almost every repo; write it without asking.

Offer **multi-context** (a root `GLOSSARY-MAP.md` pointing to per-context `GLOSSARY.md` files) only when exploration found several bounded contexts. Then confirm which layout they want.

With Atlas, skip this section: one vault is one project with one `GLOSSARY` note.

### 3. Confirm and edit

Show the user a draft of:

- The `## Agent skills` block to add to whichever of `CLAUDE.md` / `AGENTS.md` is being edited (see step 4 for selection rules)
- The contents of `docs/agents/issue-tracker.md`, `docs/agents/domain.md`, and `docs/agents/triage-labels.md` (the last only when `triage` is installed). With Atlas these are the notes `issue-tracker`, `domain` and `triage-labels` in the vault's `docs/agents` folder.

Let them edit before writing.

### 4. Write

**Pick the file to edit:**

- If `CLAUDE.md` exists, edit it.
- Else if `AGENTS.md` exists, edit it.
- If neither exists, ask the user which one to create; don't pick for them.

Never create `AGENTS.md` when `CLAUDE.md` already exists (or vice versa); always edit the one that's already there.

If an `## Agent skills` block already exists in the chosen file, update its contents in-place rather than appending a duplicate. Don't overwrite user edits to the surrounding sections.

The block:

```markdown
## Agent skills

### Issue tracker

[one-line summary of where issues are tracked]. See `docs/agents/issue-tracker.md`.

### Triage labels

[one-line summary of the label vocabulary]. See `docs/agents/triage-labels.md`.

### Domain docs

[one-line summary of layout: "single-context" or "multi-context"]. See `docs/agents/domain.md`.

### Discovery & Ticket Lifecycle Sync (Pocock + Osmani)

- **Discovery handoff:** When `/grill-me` or `/grill-with-docs` finishes resolving all decision branches, ask whether to proceed with `/to-spec` (Pocock) or `/spec` (Osmani).
- **Source of truth:** Read the current project's tracker configuration (`docs/agents/issue-tracker.md`) and label vocabulary (`docs/agents/triage-labels.md`) if present. Do not invent or hardcode label names.
- **On starting work on a ticket:**
  1. Read the ticket body, Acceptance Criteria, Invariants, and linked ADRs as primary context.
  2. Check blocking links / `Blocked by` dependencies and warn if any blocker is still open.
  3. Update the ticket state according to the project's tracker conventions (e.g., assign/mark as active in the tracker and remove the project's "ready for agent" label from `triage-labels.md` if present, so other agents don't pick it up).
- **On completing work on a ticket:**
  1. Close the ticket in the configured tracker (never close the parent spec issue).
  2. Check dependent tickets blocked by this one; if all their blockers are now closed, transition them to the project's "ready for agent" label (per `triage-labels.md`) and report the next unblocked ticket.
```

On GitLab, end the `### Issue tracker` summary with: "Write merge request (MR) descriptions with the `pr` skill."

With Atlas the block names the tracker and the vault, and points at the vault notes:

```markdown
## Agent skills

### Issue tracker

Atlas, vault `<vault>`. See the note `issue-tracker` in `<vault>/docs/agents`.

### Triage labels

`step` is the stage of a task note; triage roles are its `state_role` values. See the note `triage-labels` in `<vault>/docs/agents`.

### Domain docs

All project documents live in the vault `<vault>`. See the note `domain` in `<vault>/docs/agents`.

### Discovery & Ticket Lifecycle Sync (Pocock + Osmani)

- **Discovery handoff:** When `/grill-me` or `/grill-with-docs` finishes resolving all decision branches, ask whether to proceed with `/to-spec` (Pocock) or `/spec` (Osmani).
- **Source of truth:** Read the current project's tracker configuration (the note `issue-tracker` in `<vault>/docs/agents`) and label vocabulary (the note `triage-labels` in `<vault>/docs/agents`) if present. Do not invent or hardcode label names.
- **On starting work on a ticket:**
  1. Read the ticket body, Acceptance Criteria, Invariants, and linked ADRs as primary context.
  2. Check blocking links / `Blocked by` dependencies and warn if any blocker is still open.
  3. Update the ticket state according to the project's tracker conventions (e.g., assign/mark as active in the tracker and remove the project's "ready for agent" label from the `triage-labels` note if present, so other agents don't pick it up).
- **On completing work on a ticket:**
  1. Close the ticket in the configured tracker (never close the parent spec issue).
  2. Check dependent tickets blocked by this one; if all their blockers are now closed, transition them to the project's "ready for agent" label (per the `triage-labels` note) and report the next unblocked ticket.
```

When the Atlas LikeC4 skills are installed (`service-diagram` and `architecture-plan` among your skills), ask for the diagrams folder in the vault (recommended: `docs/architecture/diagrams`) and add this sub-block after `### Domain docs`, with any tracker:

```markdown
### Architecture diagrams

LikeC4 in the Atlas vault `<vault>`, folder `<diagrams folder>`: `fact/` is drawn from the code, `plan/` is the target state. Skills: `service-diagram`, `service-diagram-update`, `service-diagram-check`, `architecture-plan`.
```

In a project that already has code and no diagrams, offer to draw them with `service-diagram`; it draws the fact and creates the plan as its copy.

Include the `### Triage labels` sub-block, and write `docs/agents/triage-labels.md`, only when `triage` is installed and Section B ran. When it isn't, both are omitted. Always include the `### Discovery & Ticket Lifecycle Sync (Pocock + Osmani)` sub-block, word for word as shown.

When Section B ran on GitHub or GitLab, create each configured label the tracker lacks (`gh label create` / `glab label create`).

Then write the docs files using the seed templates in this skill folder as a starting point:

- [issue-tracker-github.md](./issue-tracker-github.md): GitHub issue tracker
- [issue-tracker-gitlab.md](./issue-tracker-gitlab.md): GitLab issue tracker
- [issue-tracker-atlas.md](./issue-tracker-atlas.md): Atlas issue tracker
- [triage-labels.md](./triage-labels.md): label mapping (only if `triage` is installed)
- [triage-labels-atlas.md](./triage-labels-atlas.md): label mapping for Atlas (only if `triage` is installed)
- [domain.md](./domain.md): domain doc consumer rules + layout
- [domain-atlas.md](./domain-atlas.md): domain doc consumer rules + layout for Atlas

For "other" issue trackers, write `docs/agents/issue-tracker.md` from scratch using the user's description.

With Atlas, use the `-atlas` seeds (`triage-labels-atlas.md` only when `triage` is installed), fill in `<vault>` (the vault name) and `<prefix>` (the key prefix), leaving the other `<…>` tokens as they are, and write each one as a note in the vault's `docs/agents` folder, created from the `Note` template through the Atlas MCP `create_note` (an existing note is updated in place). Create the `GLOSSARY` note in the vault root from the `Note` template if it does not exist. Write nothing to the project's `docs/` folder.

### 5. Done

Tell the user the setup is complete. Mention they can edit `docs/agents/*.md` (with Atlas: the notes in the vault's `docs/agents`) directly later; re-running this skill is only necessary if they want to switch issue trackers or restart from scratch.
