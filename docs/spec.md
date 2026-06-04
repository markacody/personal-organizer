# Personal Information Steward — Product Specification

| | |
|---|---|
| **Document** | Product Specification |
| **Version** | 1.0 |
| **Status** | Draft |
| **Last updated** | 2026-06-04 |
| **Target delivery** | 2026-07-03 |
| **Project type** | Course / academic project |

---

## 1. Overview

The **Personal Information Steward (PIS)** is a personal agent that acts as an
authoritative source of truth across a user's fragmented contact and calendar
data. Rather than blindly synchronizing records between providers, PIS performs
**identity resolution, conflict management, and intelligent recommendations**
over a unified knowledge graph.

This specification defines the product as a whole, then scopes a four-week MVP
(see [§6 Scope](#6-scope)) focused on **contact ingestion and deduplication**.
The remaining capabilities are documented as the post-MVP roadmap so the full
vision is preserved while the deliverable stays achievable by the July 3rd
deadline.

The MVP is built **Apple/Mac-first**: contacts are ingested as vCard files
exported locally from macOS Contacts.app. Because Contacts.app can host Google
(via Internet Accounts / CardDAV) and iCloud accounts side by side as distinct,
individually-exportable sources, this removes live API authentication from the
critical path while still delivering the cross-source overlap that
deduplication depends on. Live provider APIs become an optional bonus / roadmap
item rather than a blocker.

The project doubles as a demonstration vehicle for agentic-system techniques —
API integration, graph modeling, entity resolution, rule-based reasoning, and
LLM-assisted disambiguation — which distinguish it from a basic CRUD
application.

---

## 2. Problem statement

Most contact and calendar tools assume a simple model:

```text
Source A  → sync →  Source B
```

In reality, a typical user maintains several overlapping stores:

```text
Google Contacts      Work calendar
iCloud Contacts      Personal calendar
Samsung Contacts     Family / shared calendar
```

Each store independently accumulates **duplicates, conflicts, missing fields,
and stale data**. Naive two-way sync amplifies the mess: it propagates
duplicates and overwrites good data with bad.

The problem is acute during ecosystem migration. Moving from a Samsung + Google
setup toward an Apple-centric one leaves Google Contacts and iCloud Contacts
living side by side with no authoritative reconciliation. The user needs a
system that can decide *"these records describe the same person"* — with a
confidence level — rather than one that simply copies bytes around.

---

## 3. Goals and non-goals

### 3.1 Goals

1. Ingest contacts from multiple providers into a single canonical model.
2. Resolve which records refer to the same real-world person, with an explicit
   confidence score.
3. Surface duplicates and field-level conflicts for user review.
4. Let the user confirm, reject, or merge proposed matches.
5. Produce a clean, deduplicated, exportable contact set.
6. Demonstrate entity-resolution, graph-modeling, and LLM-assisted reasoning
   techniques suitable for academic evaluation.

### 3.2 Non-goals (for the MVP)

- **Two-way live sync** back into provider accounts. PIS reads and exports; it
  does not write changes back to Google/iCloud in the MVP.
- **Calendar consolidation, commitment extraction, travel coordination, and
  relationship management.** These are roadmap items (see [§9](#9-post-mvp-roadmap)).
- **Multi-user / shared accounts.** Single-user, single-operator only.
- **Real-time updates.** Processing is batch / on-demand.

---

## 4. Target users and personas

| Persona | Description | Primary need |
|---|---|---|
| **Migrating user** (primary) | Someone moving across ecosystems (e.g. Samsung + Google → Apple) with thousands of contacts spread across providers, consolidating onto a Mac. | Reconcile duplicates before committing to a new primary store. |
| **Multi-account professional** | Maintains separate work and personal accounts that have drifted apart. | One trustworthy, deduplicated view of who they know. |
| **Evaluator / instructor** | Assesses the project for technique and rigor. | Clear evidence of entity resolution, graph modeling, and agentic design. |

---

## 5. User stories

- As a migrating user, I can connect or import my Google and Samsung contacts so
  that all my records are in one place.
- As a user, I can see proposed duplicate groups with a confidence score and the
  evidence behind each match, so I can trust the system's reasoning.
- As a user, I can confirm or reject a proposed match, so the final set reflects
  my judgment.
- As a user, I can review field-level conflicts (e.g. two different phone
  numbers) and choose the canonical value.
- As a user, I can export a clean, merged contact set (e.g. vCard / CSV) so I can
  load it into my target system.
- As an evaluator, I can inspect the knowledge graph and the resolution
  explanations, so I can assess the techniques used.

---

## 6. Scope

### 6.1 MVP (delivered by 2026-07-03)

**Contact ingestion + entity resolution + deduplication.**

- Ingest contacts as **vCard files exported locally from macOS Contacts.app**,
  one file per source account (iCloud, Google-via-Internet-Accounts), plus
  **Samsung exports** (vCard/CSV).
- Normalize into a canonical `Person` model.
- Resolve duplicates using fuzzy name matching, email matching, phone
  normalization, a nickname dictionary, and embeddings, producing a confidence
  score per candidate pair.
- Use an LLM only for **ambiguous** cases and to generate human-readable
  explanations.
- Present duplicate groups and field-level conflicts for review.
- Accept user confirm/reject/merge decisions.
- Export a deduplicated contact set.

### 6.2 Explicitly deferred

Calendar consolidation, duplicate-event detection, scheduling-conflict
reasoning, email commitment extraction, relationship management, travel
coordination, and the full multi-agent assistant. See [§9](#9-post-mvp-roadmap).

---

## 7. Functional requirements

### FR-1 — Ingestion
- FR-1.1 Import contacts from **vCard files exported locally from macOS
  Contacts.app**, one file per source account. iCloud and Google contacts are
  both surfaced locally in Contacts.app (Google via System Settings → Internet
  Accounts → Contacts / CardDAV) and exported per-account, preserving provenance.
- FR-1.2 Import Samsung contacts from exported vCard/CSV.
- FR-1.3 Record the source provider and original record ID for every contact.
- FR-1.4 *(Roadmap / bonus)* Live ingestion via the Google People API and
  Apple CalDAV/CardDAV — not on the MVP critical path.

### FR-2 — Canonical model & normalization
- FR-2.1 Map every imported record into a canonical `Person` schema.
- FR-2.2 Normalize phone numbers to E.164.
- FR-2.3 Normalize and lowercase email addresses.
- FR-2.4 Split/standardize names (given, family, nicknames).

### FR-3 — Entity resolution
- FR-3.1 Generate candidate pairs using blocking keys (email, normalized phone,
  name tokens) to avoid full O(n²) comparison.
- FR-3.2 Score each candidate pair from multiple signals (fuzzy name, exact
  email, phone match, nickname expansion, embedding similarity).
- FR-3.3 Emit a confidence score (0–100%) per pair and cluster matched records.
- FR-3.4 Route pairs in a configurable "uncertain" band (e.g. 60–85%) to the LLM
  for adjudication.
- FR-3.5 Persist the evidence used for each match decision.

### FR-4 — Conflict detection
- FR-4.1 Within a matched cluster, detect field-level conflicts (differing
  phone, email, employer, etc.).
- FR-4.2 Propose a canonical value per field with rationale.

### FR-5 — Review & decisions
- FR-5.1 Present duplicate clusters with confidence and evidence.
- FR-5.2 Allow confirm / reject / manual-merge actions.
- FR-5.3 Persist user decisions so re-runs are stable and incremental.

### FR-6 — Export
- FR-6.1 Export the deduplicated, merged set to vCard and/or CSV.
- FR-6.2 Produce a summary report (counts: total, duplicates found, merged,
  conflicts resolved).

---

## 8. Non-functional requirements

- **NFR-1 Privacy:** Contact data is personal/PII. Process locally by default;
  never log raw PII; keep credentials out of source control.
- **NFR-2 Scale:** Handle on the order of 3,000–5,000 combined contacts within a
  few minutes on a laptop.
- **NFR-3 Cost control:** The LLM is invoked only for the uncertain band and for
  explanations, keeping token usage bounded.
- **NFR-4 Reproducibility:** Resolution runs are deterministic given the same
  inputs and thresholds (LLM calls cached).
- **NFR-5 Transparency:** Every automated decision carries an inspectable
  explanation — required for academic evaluation and user trust.
- **NFR-6 Portability:** Runs from a single `pip install` + CLI on macOS.

---

## 9. Post-MVP roadmap

The original concept's broader vision, preserved as the forward roadmap:

1. **Calendar consolidation** — unify Google/iCloud/Samsung events into one
   model; detect duplicate events (overlapping time + title/location similarity).
2. **Scheduling-conflict agent** — reason about overlaps (recurring vs one-time,
   historical attendance) and recommend resolutions.
3. **Commitment extraction** — scan email for implicit commitments
   ("Let's meet Thursday") and propose calendar entries with confidence.
4. **Relationship management** — track last interaction; surface neglected
   contacts and owed responses.
5. **Travel coordination** — assemble flights, hotels, and conferences into a
   single trip object.
6. **Migration assistant** — recommend a master-store strategy
   (e.g. keep Google as master, iCloud for Apple ecosystem, archive Samsung).
7. **Write-back / live sync** — push reconciled data back to providers.

---

## 10. System architecture

The MVP follows a staged agentic pipeline. The full design is multi-agent; the
MVP implements the ingestion and resolution stages plus a thin organizer/review
layer.

```text
   macOS Contacts.app
   ├─ iCloud account ──┐
   └─ Google account ──┤  export vCard   ┌─────────────┐
                       ├───────────────► │             │
   Samsung export ─────┘                 │  Ingestion  │ ──► Canonical records
   (vCard/CSV)                           │  (Agent 1)  │
                                         └─────────────┘
                        │
                        ▼
                 ┌─────────────┐
                 │ Resolution  │ ──► Candidate pairs, clusters,
                 │  (Agent 2)  │     confidence, conflicts
                 └─────────────┘
                        │  (uncertain band)
                        ▼
                 ┌─────────────┐
                 │  LLM layer  │ ──► Adjudication + explanations
                 └─────────────┘
                        │
                        ▼
                 ┌─────────────┐
                 │  Organizer  │ ──► Review queue, decisions,
                 │ /Review +   │     export
                 │   Export    │
                 └─────────────┘
```

### 10.1 Components

- **Ingestion (Agent 1):** vCard/CSV importers. Primary path is per-account
  vCard files exported from macOS Contacts.app (iCloud + Google) plus Samsung
  exports. Live provider connectors (Google People API, CalDAV/CardDAV) are a
  roadmap/bonus path.
- **Resolution (Agent 2):** Blocking, pairwise scoring, clustering. Produces
  canonical `Person` entities with provenance.
- **LLM layer:** Invoked only for uncertain pairs and explanation generation.
- **Organizer / Review:** Surfaces clusters and conflicts, records user
  decisions, and runs export.

### 10.2 Knowledge graph (MVP subset)

- **Nodes:** `Person`, `Email`, `Phone`, `Organization`, `SourceRecord`.
- **Edges:** `has_email`, `has_phone`, `works_at`, `sourced_from`,
  `same_as` (with confidence).

### 10.3 Techniques

- **Entity resolution:** blocking → multi-signal scoring → clustering.
- **Rule engine:** thresholds drive auto-merge / review / auto-reject bands, e.g.

  ```text
  IF   email exact match            THEN confidence += high
  IF   normalized phone match       THEN confidence += high
  IF   score in [60, 85)            THEN route to LLM adjudication
  IF   score ≥ auto_merge_threshold THEN cluster automatically
  ```

- **LLM layer:** ambiguity adjudication + natural-language explanations only.

---

## 11. Data model (canonical `Person`)

```json
{
  "id": "uuid",
  "names": {
    "display": "John A. Smith",
    "given": "John",
    "family": "Smith",
    "nicknames": ["Johnny"]
  },
  "emails": [
    { "value": "john@gmail.com", "normalized": "john@gmail.com" }
  ],
  "phones": [
    { "value": "(312) 555-1212", "e164": "+13125551212" }
  ],
  "organizations": ["Acme Corp"],
  "sources": [
    { "provider": "google",  "record_id": "..." },
    { "provider": "samsung", "record_id": "..." }
  ],
  "merge": {
    "cluster_id": "uuid",
    "confidence": 0.93,
    "evidence": ["email_exact", "name_fuzzy:0.91"],
    "user_decision": "confirmed"
  }
}
```

---

## 12. Success metrics

- **M-1 Functional:** End-to-end run on a real combined dataset (Google +
  Samsung) produces a deduplicated export.
- **M-2 Quality:** On a hand-labeled sample, precision/recall of duplicate
  detection ≥ an agreed target (e.g. ≥ 0.90 precision on auto-merge).
- **M-3 Transparency:** 100% of automated decisions carry an inspectable
  explanation.
- **M-4 Cost:** LLM invoked on only the uncertain band, not the full pairwise set.
- **M-5 Deliverable:** Working demo + write-up ready by 2026-07-03.

---

## 13. Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Google API auth/quota friction | Blocks ingestion | **Mitigated by design:** ingest via per-account vCard exported locally from macOS Contacts.app (iCloud + Google-over-CardDAV); live API is roadmap-only, off the critical path. |
| Entity resolution accuracy is hard | Core feature underperforms | Start with deterministic high-precision rules; add embeddings/LLM only for the uncertain band; evaluate on a labeled sample. |
| LLM cost/latency | Over budget, slow runs | Restrict LLM to uncertain pairs; cache results; cap batch size. |
| Scope creep into calendar/email | Misses deadline | Hard scope freeze at contacts-only MVP; everything else is roadmap. |
| PII handling | Privacy violation | Local processing, no raw-PII logging, secrets excluded from VCS. |
| 4-week timeline | Incomplete delivery | Front-load ingestion + canonical model; keep UI minimal (CLI/notebook). |

---

## 14. Open questions

- ~~Will Google ingestion use the live People API, or is exported vCard/CSV
  sufficient?~~ **Resolved:** MVP ingests per-account vCard exported from macOS
  Contacts.app (iCloud + Google); live People API is roadmap/bonus.
- What is the labeled evaluation set — hand-label a sample, or use a synthetic
  fixture?
- Review interface for the MVP: CLI prompts, a notebook, or a minimal web view?
- Which LLM/provider and embedding model, given cost and local-privacy
  constraints?
