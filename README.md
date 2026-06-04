# Personal Information Steward

The **Personal Information Steward (PIS)** is a personal agent that acts as an
authoritative source of truth across a user's fragmented contact data. Most
tools assume a simple "Source A → sync → Source B" model, but real life is
messier: contacts live across Google, iCloud, and Samsung accounts, each
quietly accumulating duplicates, conflicts, and stale information. Naive two-way
sync only amplifies the mess. PIS takes a different approach — rather than
copying records around, it reasons about *which records describe the same real
person* and helps you reconcile them.

The core of the project is **entity resolution**: ingesting contacts from
multiple sources into a single canonical model, then scoring how likely any two
records are the same person using fuzzy name matching, email and phone
normalization, nickname expansion, and embeddings. Confident matches are merged
automatically; ambiguous cases are escalated to an LLM for adjudication and a
plain-language explanation. Every decision carries inspectable evidence, and you
stay in control — confirming, rejecting, or merging proposed duplicates before
exporting a clean contact set.

This is built **Apple/Mac-first**: contacts are ingested as vCard files exported
locally from macOS Contacts.app, which hosts iCloud and Google accounts side by
side. That keeps live-API authentication off the critical path while still
giving the cross-source overlap that deduplication depends on. The current scope
is a focused MVP — contact ingestion and deduplication — with calendar
consolidation, email commitment extraction, and relationship management captured
as a forward roadmap.

## Documentation

- **[Product specification](docs/spec.md)** — full product spec, scope, requirements, architecture, and roadmap.
- **[Workplan](docs/admin/plan.md)** — milestone plan and timeline.
- **[AI collaboration manual](docs/admin/ai-user-manual.md)** — how Claude Code artifacts are introduced on this project.

## Status

Early planning. MVP target delivery: **2026-07-03**. Stack: **Python**.
