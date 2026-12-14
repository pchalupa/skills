---
name: readme-authoring
description: >-
  Author or update a repository README — what the project is, how to run it,
  which scripts exist, how it is tested, and how it ships. Use when the user
  wants to write or refresh a README, document how to run a project, or invokes
  a `/readme` command. Also use when a change makes the README wrong: a new or
  renamed script, a new prerequisite, a changed release or deployment step.
---

# README Authoring

A README is the front door: the one document a new contributor reads before touching anything. It answers what the project is, how to get it running, and how to ship a change — in that order. It is not a manual. Anything a reader consults while working (architecture, conventions, decision records) lives in its own document and gets a link, not a section.

The README is **runnable**: every command in it can be copy-pasted into a fresh checkout and work. A command that no longer exists is worse than no command at all, because it teaches readers to distrust the whole file. So the README is written from the repo, not from memory — read the scripts, workflows, and test directories first, and cache only what the reader cannot find by looking.

There are two templates, split by who reads the file. Pick one before drafting — the sections in it are the full menu, not a checklist: a project earns a section by having something true to put in it.

- [`references/app-readme.md`](references/app-readme.md) — for something the reader **clones and runs**: an application, a service, a CLI. Every section is written for a contributor working in the repo.
- [`references/library-readme.md`](references/library-readme.md) — for something the reader **installs and calls**: a library, an SDK, a shared package. The reader never clones it, so installation, a working usage example, and the API come first, and the contributor material moves into `CONTRIBUTING.md`.

Choose from the manifest, not the framework: a package with `exports`/`main` and no start script is a library; one with a start script and a lockfile committed is an application. A monorepo gets one README per package, each routed on its own.

## 1. Orient

_Done when you can name every script a contributor runs, every target the project runs on, and how a release reaches an environment — each one read from a file, not assumed._

- Pick the template (see above) and read it — that is the exact shape of the output. When the manifest is ambiguous, ask the user who the README is for rather than guessing.
- Read the existing `README.md` if there is one. You are editing it, not replacing it: its structure, tone, and section order are the project's convention, and the reason a section exists is often invisible from the code.
- **Read the environment as the source of truth.** The manifest's scripts (`package.json`, `Makefile`, `pyproject.toml`, `Cargo.toml`), the CI workflows in `.github/workflows/`, the test directories, the lockfile that names the package manager, and any `CONTRIBUTING.md`, `.env.example`, or tooling config. Every command you write comes from one of these.
- **Note what the environment does not confess.** A tool that must be installed before the install command, a credentials file, a required simulator, a step that only works on `main`. These are the lines the README exists for — ask the user about anything the files hint at but do not state.
- Ask the user for links the repo cannot give you: sibling repositories, dashboards, design files, environments.

## 2. Draft

_Done when every section carries content read from the repo and the file carries no scaffolding._

- Write `README.md` in the repo root, using the template's sections in order. **Drop any section the project has not earned** — a single-platform project has no platform sub-blocks, a project with no release process has no Release Process section. An empty heading is a promise the file breaks.
- **Lead with one or two sentences on what the project is.** Not the problem it solves, not the roadmap — what it is, and what it is built with.
- **Lead with what the reader came for.** In an application README that is the scripts; in a library README it is a working usage example, before any section they could look up instead.
- **Scripts are the heart of an application README.** Group them by purpose and write one line each: the command, then what it does in a single sentence, naming the tool behind it — a reader who sees Prettier or Knip named knows what to search when it fails. Cover the scripts a contributor runs; leave out the ones only CI calls.
- **Link inline, so a reader can follow every claim.** Every technology, product, and standard gets a link to its own documentation on first mention. So does every dashboard, workflow, and sibling repository you name. Resolve every relative path you write — a link into a file that does not exist is worse than plain text — and where you have no URL, name the thing and leave it unlinked rather than guessing at one.
- **Put a prerequisite where it bites.** A tool that must be installed before the install command is a blockquote callout directly above that command, naming the command it gates — not a bullet the reader meets after the step it was meant to save.
- **Keep the prose out of the code blocks.** A block holds commands, fenced as `bash`; the sentence before it says what running them does. Related commands share one block.
- **Apply the Voice section below** — this is prose authored on the user's behalf, and it must read as theirs.
- This is a delivered document: resolve or drop every `<placeholder>` and `>` prompt from the template.
- Show the user the draft for review. Leave committing to them.

## 3. Verify

_Done when every check below passes._

- **Every prerequisite sits above the command it gates**, and every setup step a test suite needs appears before the command that assumes it.
- **Every command exists.** Cross-check each one against the manifest's scripts or the tool that provides it. A script you cannot find in a file does not go in the README.
- **A reader can follow it top to bottom** with no step to infer: a fresh checkout through install, start, run, and test for an application; install through a running example for a library.
- **Every link resolves**: relative paths point at files that exist, external links point at real documentation, and nothing is invented.
- **No section is empty** and no section duplicates a document that already exists elsewhere in the repo.
- **No red flags**: no stale script names, no commands for a package manager the lockfile contradicts, no leftover scaffolding, no roadmap or changelog smuggled in.

## Voice

Every sentence you write here is authored on the user's behalf, so it reads as theirs:

- Active voice, first person plural, contractions. Short-to-medium sentences, 2-4 sentence paragraphs.
- Plain English a non-native speaker follows on the first read. Everyday words: "use" over "utilize", "start" over "commence". Direct description over idiom and metaphor. Reach for a rarer word when it's a technical term or genuinely more precise, and define it on first use.
- Cover the why and the how, not only the what. A prerequisite says what breaks without it; a release step says what it gates.
- Lead with the point. Concrete commands and examples over abstract description.
- Keep it plain: no hype or superlatives, no filler openers, no stacked hedges, no clauses chained with dashes, no stacked emoji.
- Write for the contributor who has to run this today. A sentence that wouldn't change what they type comes out.
