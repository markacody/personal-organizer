# AI Collaboration Manual — Claude Code Artifacts

| | |
|---|---|
| **Purpose** | Guide for *which* Claude Code artifacts to introduce, *why*, and *when*, to economize tokens, control risk, and raise quality. |
| **Audience** | Project owner (Mark) working with Claude Code on this repo. |
| **Last updated** | 2026-06-04 |
| **Applies to** | `personal-organizer/` (Personal Information Steward) |

---

## 1. Why this document exists

Claude Code offers several mechanisms for shaping how the agent works on a
project: **project rules**, **permissions**, **skills**, **hooks**, and the
**`/init` command**. They are not all equally useful at the same time. Used at
the right moment each one economizes effort, controls risk, and increases
quality; used prematurely, some cost more than they save.

The governing principle:

> **Prescriptive artifacts** (rules you *write* to constrain behavior) pay off
> from the very first line of code.
> **Distilled artifacts** (procedures *captured* from work you've already done)
> pay off only once there's real, repeated work to distill. Introducing a
> distilled artifact speculatively tends to be wrong or over-fit.

---

## 2. The artifacts at a glance

| Artifact | Type | Purpose | Best time to introduce |
|---|---|---|---|
| Project rules (`CLAUDE.md`) | Prescriptive | Persistent instructions/conventions loaded into context each session | **Now** (hand-written), before code |
| Permissions (`settings.json`) | Prescriptive | Pre-approve safe, repetitive commands to cut approval friction | **Now / early**, expand as commands stabilize |
| `/init` | Generative | Analyzes existing code → produces/refreshes `CLAUDE.md` | **After M1** (once a skeleton exists), re-run as it grows |
| Skills | Distilled | Reusable, named procedures ("the way we do X here") | **M2–M3**, once a procedure has repeated and stabilized |
| Hooks | Distilled/automation | Automated before/after behaviors (format on save, etc.) | **Later**, once there's code to act on |

---

## 3. Project rules — `CLAUDE.md`

**What it is.** A markdown file loaded into the agent's context every session.
It states how you want the project built — conventions, constraints, and
guardrails.

**Purpose.** This is the primary "control risk + quality from the outset"
lever. Rules apply before the first line of code, so they shape *every*
subsequent decision rather than correcting after the fact.

**Hand-written vs. `/init`-generated — they are different things:**

- A **hand-written** `CLAUDE.md` is *prescriptive*: it tells the agent how you
  *want* things done. It works with zero code present.
- `/init` is *generative*: it analyzes existing code and *describes* what's
  there. With no code, it has nothing to analyze and would merely restate the
  spec.

The two compose: write the prescriptive file now; when you later run `/init`,
it extends/merges with what you wrote rather than replacing it.

**Good early rules for this project:**

- **Conventions:** Python with type hints + `pydantic` models; `ruff`
  lint/format; `pytest` for tests.
- **PII guardrail (NFR-1):** never log raw contact data; keep credentials and
  exported `.vcf` files out of version control. State this *before* code
  touches real contacts.
- **Scope freeze:** MVP is contacts + dedup only; calendar/email/relationship
  features are roadmap — do not build them. (Directly prevents scope-creep
  token waste.)
- **Cost rule (NFR-3):** invoke the LLM only for the uncertain band, never the
  full pairwise set.

**When:** now, before the weekend kickoff.

---

## 4. Permissions — `settings.json`

**What it is.** A configuration that pre-approves specific tool/command
patterns so the agent doesn't pause for approval on routine actions.

**Purpose.** Modest but real economy: pre-allowing safe, repetitive commands
you *know* you'll run removes approval friction once you're heads-down.

**Good early allowances:** `pytest`, `ruff`, `python -m ...`, and similar
read-only or clearly-safe commands.

**When:** now / early, then expand the allowlist as your real command set
settles. (The `update-config` skill manages this.)

---

## 5. `/init`

**What it is.** A command that analyzes the codebase and generates/refreshes a
`CLAUDE.md` documenting structure, build/test commands, conventions, and
architecture.

**Purpose.** Captures the *actual* shape of a project so future sessions get
correct commands and module layout.

**Why not now.** With only docs and no code, it would just summarize the spec —
no concrete material to document.

**When:** after **M1**, once there's a real skeleton (dependencies, package
layout, the `pis ingest` CLI, test setup). It's not one-shot — re-run it to
refresh as the project grows, and it will build on any hand-written rules
already present.

---

## 6. Skills

**What they are.** Reusable, named procedures — "the way we do X in this repo."

**Purpose.** Encode a repeatable workflow so it runs consistently and cheaply.

**Why defer.** Good skills are *distilled from a pattern you've already done a
few times*. Before code exists, you'd be guessing at the procedure, and a
speculative skill tends to be wrong or over-fit to an imagined workflow. The
economical move is to let repetition reveal the real procedure, then capture
it.

**Likely candidates for this project (capture once stable):**

- "Ingest a new vCard source" (export → parse → normalize → provenance).
- "Run the evaluation harness" (labeled sample → precision/recall report).

**When:** around **M2–M3**, once these procedures have actually repeated.

---

## 7. Hooks

**What they are.** Automated before/after behaviors the *harness* executes
(e.g. run the formatter on save, run tests after an edit).

**Purpose.** Enforce automation that shouldn't depend on the agent remembering
to do it.

**Why defer.** Same logic as skills — valuable once there's code to act on,
premature with an empty repo.

**When:** later, after the codebase has structure and you've identified a
repetitive action worth automating.

---

## 8. Summary recommendation for this project

1. **Now (pre-weekend):** hand-write `CLAUDE.md` (conventions + PII guardrail +
   scope freeze + cost rule); set a starter permission allowlist.
2. **End of M1:** run `/init` to capture the real skeleton; let it extend the
   hand-written rules.
3. **M2–M3:** distill the first skills from procedures that have repeated.
4. **Later:** add hooks for automation once a repetitive action is clearly
   worth it.

> **One-line takeaway:** write the rules that *constrain* up front; capture the
> procedures that *repeat* only after they've earned it.
