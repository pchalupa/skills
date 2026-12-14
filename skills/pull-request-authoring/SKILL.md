---
name: pull-request-authoring
description: >-
  Create a pull request, or write and update its description — one sentence on
  what changed and why, plus ticket and design links, in the shape of the
  repository's own template. Use when the user wants a PR or MR created,
  opened, raised, or submitted, wants a PR description or title written,
  refreshed, or reviewed, or invokes `/pr`. Covers `gh pr create` and
  `gh pr edit`.
---

# Pull Request Authoring

The reader is a **busy developer** who wants context in seconds, then opens the files. Write the **minimum**: one sentence saying what the change does and why, plus links. The diff, the ticket, and the commits carry the rest: the cause, the mechanics, the walkthrough.

The repository's own template is the shape of the output. Read [`references/pr-template.md`](references/pr-template.md) only when the repo has none.

## 1. Find the template and read the change

_Done when you hold the template that applies, every link the description will carry, and one sentence saying what the change does and why._

- Look for a template: `.github/pull_request_template.md`, `.github/PULL_REQUEST_TEMPLATE/`, `.gitlab/merge_request_templates/`, `docs/`, or the repo root. Its sections, comments, checkboxes, and order all stay as they are — you fill them in, nothing else.
- Read the change: `git diff <base>...HEAD`, the commit messages, the branch name. The branch name and commits usually carry the ticket ID.
- **Read the last few merged PRs** — `gh pr list --state merged --author @me --limit 5` then `gh pr view <n>` — and match their house style over anything here.
- Collect what the diff cannot give you: the ticket, the design, the PR that introduced a regression. Ask the user for whatever is missing, each with your best guess so they correct rather than compose.
- **Ask for a screenshot when the change is visible**, or a recording for a flow. The user attaches these; you cannot.

## 2. Draft

_Done when every template section is filled or left with its own comment, and no scaffolding of yours survives._

- **One sentence: what this does and why**, in third person — "Fixes the routine audio cutting out when the app returns to the foreground", "Adds a Rive animation rendered behind every screen". Name the user-visible symptom and the condition that triggers it, not the file you touched. For most PRs this sentence and the links are the whole description.
- **Add a short bullet only for what would surprise the reviewer or block their checkout**, at most three:
  - What the reviewer's checkout needs: a native rebuild, a migration, a new env var.
  - A deliberate non-change a reviewer would otherwise flag, with its reason in one clause.
  - A partial fix: what stays open and where it is tracked.
- The cause, the mechanics, and a walkthrough of the change live in the diff and the ticket. Leave them there.
- Links go where the template puts them — a bare ticket URL per line, plus ` — <what it is>` when the ID alone is opaque. With no template, they lead the body.
- **Fill the checkboxes honestly.** Check only what you actually ran, and when a section cannot apply, leave it unchecked with a one-line HTML comment saying why.
- **A section with nothing to say keeps the template's own comment**, untouched. Deleting the section hides that it was considered.
- Keep every claim true to the diff. Work still to come goes in as a follow-up note.
- **Apply the Voice section below.**

## 3. Verify

_Done when every check passes._

- **The first sentence stands alone.** A reviewer who reads nothing else knows what they are looking at.
- **Body under 60 words**, excluding links, checkboxes, and attachments. Over that, cut back to the first sentence and re-add only what passes step 2's bullet test.
- **Every section of the template is present**, in its order, either filled or holding its original comment.
- **Every link resolves** and is labelled with what it shows.
- **Screenshots or recordings are attached** for a visible change, or the user knows they still owe them.
- **Every bullet changes what the reviewer does**: rebuild, migrate, skip a false alarm, know what's still open. Any other bullet comes out.
- **Every line is live**: no `<placeholder>`, no scaffolding you wrote, no empty headings.

## 4. Ship it

_Done when the user has the draft, or the PR carries it and you have given the URL._

- Show the user the draft first. A PR description is outward-facing.
- Apply it with `gh pr create --body-file` or `gh pr edit --body-file` — write the body to a file, since a heredoc mangles Markdown — or whatever the session offers for the host.
- Report the PR URL. Reviewers, labels, and milestone stay with the user unless they named them.

## Voice

Every word is authored on the user's behalf, so it reads as theirs.

| Attribute     | Value                                                 |
| ------------- | ----------------------------------------------------- |
| Tone          | Friendly, confident, medium energy, informal          |
| Pacing        | Short-to-medium sentences, 2-4 sentence paragraphs    |
| Point of view | First person, contractions ("I've", "we'll", "it's")  |
| Jargon        | Low; use technical terms only when they add precision |
| Emoji         | Very sparing, only when it genuinely adds clarity     |

**Title**: imperative, sentence case, under 70 characters, area plus what changed, no ticket ID.

- Good: `Fix player overlays hidden behind exercise video`, `Defer trends tab Filament scene with lazy mount`
- Bad: `ABC-911 fix`, `Amazing new feature: Revolutionary overlay handling system`

**Prose**:

- Active voice, plain English a non-native speaker follows on the first read.
- Everyday words: "use" over "utilize", "help" over "facilitate", "start" over "commence".
- Direct description over idiom, metaphor, and unusual compounds: "important" over "load-bearing", "split into levels" over "tiered". Reach for a rarer word only when it is a technical term or genuinely more precise, and explain it on first use.
- Concrete: the symbol that changed, the value that is now different, the reason behind it.
- Open on the point, state it once, and stop. Claims stay proportionate to the change: a bug fix is a bug fix.
- Separate clauses with commas or full stops.

A sentence that wouldn't change how someone reviews comes out.
