# Personal Information Steward — Workplan

| | |
|---|---|
| **Spec** | [../spec.md](../spec.md) |
| **Start** | 2026-06-04 (Thu) |
| **Deadline** | 2026-07-03 (Fri) |
| **Scope** | MVP: contact ingestion + entity resolution + deduplication |
| **Stack** | Python |
| **Ingestion** | Apple/Mac-first: per-account vCard exported from macOS Contacts.app (iCloud + Google) + Samsung export |

---

## 1. Goal

Ship a working, demoable contact deduplication agent by **July 3rd**: ingest
contacts from macOS Contacts.app (iCloud + Google, exported per-account as
vCard) plus Samsung, resolve duplicates with confidence scores and
explanations, let the user confirm/reject/merge, and export a clean set —
plus an academic write-up.

> **Ingestion strategy (Apple/Mac-first):** macOS Contacts.app hosts iCloud and
> Google (via System Settings → Internet Accounts → Contacts/CardDAV) as
> separate accounts, each exportable to its own vCard file locally. This is the
> primary ingestion path — it keeps OAuth/live-API work **off the critical
> path** while still giving cross-source overlap for dedup. Live provider APIs
> are roadmap/bonus only.

---

## 2. Timeline at a glance

The ~4 weeks are split into four milestones, each ending on a Friday checkpoint.

| Week | Dates | Milestone | Exit criterion |
|---|---|---|---|
| **W1** | Jun 4 – Jun 12 | M1 — Foundation & Ingestion | Both sources import into the canonical model |
| **W2** | Jun 13 – Jun 19 | M2 — Entity Resolution Core | Candidate pairs scored + clustered with confidence |
| **W3** | Jun 20 – Jun 26 | M3 — LLM Adjudication, Conflicts & Review | Uncertain cases adjudicated; user can confirm/merge |
| **W4** | Jun 27 – Jul 3 | M4 — Export, Evaluation & Write-up | End-to-end demo + metrics + report |

> Buffer: W4 intentionally lighter on new build so slips from W2/W3 (the
> riskiest work) can absorb into it. If on track, W4 raises quality and polish.

---

## 3. Milestone detail

### M1 — Foundation & Ingestion · Jun 4 – Jun 12

**Goal:** project skeleton + both data sources flowing into the canonical model.

- [ ] Repo scaffold: `pyproject`/`requirements`, package layout, CLI entrypoint,
      `.gitignore` (exclude secrets & raw PII), README stub.
- [ ] Define canonical `Person` schema (see spec §11) as typed
      models (e.g. `pydantic`).
- [ ] **Export source data from macOS Contacts.app**: add Google account via
      System Settings → Internet Accounts → enable Contacts; export each account
      (iCloud, Google) to its own `.vcf`. Export Samsung to vCard/CSV.
- [ ] vCard importer: parse `.vcf` → canonical records (one file = one source
      account; tag provider from the filename/import arg).
- [ ] Samsung importer: parse exported **vCard/CSV** → canonical records.
- [ ] Normalization: phone → E.164 (`phonenumbers`), email lowercase/trim,
      name splitting, nickname field.
- [ ] Provenance: record `provider` + original `record_id` per source.
- [ ] Smoke test on a small real/sample dataset.
- [ ] *(Optional / bonus, only if time)* stub a live Google People API connector.

**Exit:** `pis ingest --source <provider> <file.vcf> ...` produces normalized
canonical records with provenance, across iCloud + Google + Samsung. ✅
checkpoint Jun 12.

---

### M2 — Entity Resolution Core · Jun 13 – Jun 19

**Goal:** the heart of the project — score and cluster duplicates.

- [ ] Blocking: candidate-pair generation by email / normalized phone / name
      tokens (avoid O(n²)).
- [ ] Pairwise scorers: exact email, phone match, fuzzy name
      (`rapidfuzz`), nickname expansion.
- [ ] Embedding similarity scorer for names/records.
- [ ] Score combiner → 0–100% confidence per pair.
- [ ] Clustering: group matched records into `same_as` clusters.
- [ ] Threshold bands config: auto-merge / uncertain / auto-reject.
- [ ] Persist evidence per decision.
- [ ] Unit tests for each scorer on crafted cases (John/Johnny/J. Smith).

**Exit:** resolution run outputs clusters + confidence + evidence on the full
dataset. ✅ checkpoint Jun 19.

> Highest-risk milestone. If slipping, ship deterministic rule-based scoring
> first; defer embeddings into W3/W4 buffer.

---

### M3 — LLM Adjudication, Conflicts & Review · Jun 20 – Jun 26

**Goal:** handle ambiguity, detect conflicts, and let the user decide.

- [ ] LLM adjudication for the uncertain band (FR-3.4); cache responses
      (NFR-3/4).
- [ ] LLM explanation generation for match decisions.
- [ ] Field-level conflict detection within clusters (phone/email/org).
- [ ] Canonical-value proposal per conflicting field.
- [ ] Review interface (MVP-minimal: CLI prompts or notebook): show cluster,
      confidence, evidence; accept confirm / reject / merge.
- [ ] Persist user decisions so re-runs are stable & incremental (FR-5.3).

**Exit:** uncertain pairs adjudicated with explanations; user can review and
record decisions. ✅ checkpoint Jun 26.

---

### M4 — Export, Evaluation & Write-up · Jun 27 – Jul 3

**Goal:** finish the loop, prove quality, and package for evaluation.

- [ ] Merge confirmed clusters into final canonical records.
- [ ] Export: vCard and/or CSV (FR-6.1).
- [ ] Summary report: totals, duplicates found, merged, conflicts resolved.
- [ ] Build labeled evaluation sample; measure precision/recall (M-2).
- [ ] End-to-end demo run on real combined dataset.
- [ ] Academic write-up: techniques (entity resolution, graph, LLM layer),
      architecture, results, limitations, roadmap.
- [ ] Polish, final README, demo script/screens.

**Exit:** working end-to-end demo + metrics + write-up. ✅ **Deliverable Jul 3.**

---

## 4. Dependencies & critical path

```text
M1 ingestion ──► M2 resolution ──► M3 adjudication/review ──► M4 export/eval
   (sources +       (scoring +        (LLM + conflicts +         (merge +
    canonical)       clustering)       decisions)                 metrics + report)
```

M2 is the critical, riskiest segment. Everything downstream depends on it, so
W1 must finish on time to protect it.

---

## 5. Candidate Python libraries

| Need | Library |
|---|---|
| Models / validation | `pydantic` |
| Phone normalization | `phonenumbers` |
| Fuzzy matching | `rapidfuzz` |
| vCard parsing | `vobject` |
| Embeddings | sentence-transformers (local) or hosted embedding API |
| LLM | Anthropic Claude (uncertain-band + explanations) |
| CLI | `typer` or `argparse` |
| Tests | `pytest` |

---

## 6. Open questions to resolve early (W1)

Carried from spec §14 — answer these before/within W1 to avoid mid-project churn:

1. ~~Google ingestion: live People API or exported vCard/CSV?~~ **Resolved:**
   per-account vCard exported from macOS Contacts.app (iCloud + Google); live
   API is roadmap/bonus.
2. Evaluation set: hand-label a sample vs synthetic fixture?
3. Review interface: CLI, notebook, or minimal web view?
4. LLM + embedding model choice (cost vs local-privacy).

---

## 7. Definition of done

- End-to-end: ingest → resolve → adjudicate → review → export runs on a real
  combined dataset.
- Every automated decision has an inspectable explanation (NFR-5 / M-3).
- Precision/recall measured on a labeled sample (M-2).
- Write-up + demo ready by **2026-07-03**.
