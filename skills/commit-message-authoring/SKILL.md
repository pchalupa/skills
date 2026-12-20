---
name: commit-message-authoring
description: >-
  Commit changes, or write and reword a commit message — one imperative line
  saying what changed and why, in the repository's own convention. Use when the
  user wants changes committed, wants a commit message written, amended, or
  reviewed, or invokes `/commit`. Covers `git commit` and `git commit --amend`.
---

# Commit Message Authoring

The reader is a **developer scanning `git log --oneline`** months from now, or a reviewer stepping through a PR commit by commit. Write **one line**: what the commit does and why, in the words they would search for. The diff carries the mechanics; the PR and the ticket carry the story.

## 1. Read the change and the convention

_Done when you hold the exact diff the commit will contain and the repository's message convention._

- Read what the commit will contain: `git diff --staged`. With nothing staged, stage the files the task touched, by name, and list them back to the user.
- **One commit holds one logical change.** When the diff mixes unrelated work (a fix plus a drive-by rename), propose splitting it and stage each part on its own.
- **Read the last 15 commits** — `git log --oneline -15` — and match their convention over anything here: a Conventional Commits prefix and scope (`fix(player):`), a ticket ID, lowercase subjects, emoji.
- Check for enforced rules: `commitlint.config.*`, `.commitlintrc*`, a `commit-msg` hook, `CONTRIBUTING.md`, `AGENTS.md`. An enforced rule wins over house style, and house style wins over this skill.

## 2. Draft

_Done when you hold one line that passes every step 3 check._

- **Imperative mood**, completing "If applied, this commit will …": `Fix`, `Add`, `Remove`, `Defer`, `Rename`.
- **Name the area and the behaviour that changed**, not the file you touched — `Fix routine audio cutting out after returning to foreground`, `Add Rive animation behind every screen`.
- **Add the why when it fits the line** and the what alone leaves the reader guessing — `Pin Hermes to 0.12 to unblock iOS release build`.
- Sentence case, no trailing period, everyday words, concrete nouns. Follow the house convention where it differs.
- **The subject is the whole message.** Add a body only when an enforced rule requires one, such as a `BREAKING CHANGE:` footer. Trailers the repository or session requires (`Co-authored-by:`, `Signed-off-by:`) go below a blank line and are not a body.

Good: `Fix player overlays hidden behind exercise video`, `Defer trends tab Filament scene until first visit`, `fix(auth): refresh token before it expires mid-request`

Bad: `ABC-911 fix`, `Update PlayerOverlay.tsx`, `Fixed some bugs and improved performance.`, `WIP`

## 3. Verify

_Done when every check passes._

- **One line, at most 72 characters**; aim for 50. Over that, cut to the area and the verb, and drop the why first.
- **It reads as a command** completing "If applied, this commit will …".
- **It matches the last commits' convention** — prefix, scope, ticket ID, casing — and passes any enforced rule.
- **Every word is true to the staged diff.** Work still to come belongs in a later commit.
- **A stranger knows what changed from this line alone**, without opening the diff.

## 4. Commit

_Done when the commit exists and you have reported its short hash and subject, or the user has the message they asked for._

- When the user asked only for a message, give the line and stop.
- Commit with `git commit -m "<subject>"`, adding `-m "<trailer>"` per required trailer.
- **Amend only when asked**, and only an unpushed commit; for a pushed one, confirm with the user first, since it rewrites shared history.
- When a hook fails, fix what it reports, re-stage, and create the commit again with the hooks running.
- Report the short hash and the subject. Pushing stays with the user unless they asked for it.
