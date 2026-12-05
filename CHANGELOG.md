# Changelog

All notable changes to this project are documented here.

## Unreleased

### Evaluation tooling

- The local Mem0 comparator now sets a configurable per-question `SIGALRM` deadline, records timed
  out questions in its checkpoint, and restores the signal handler after each question. Paid Kimi
  runner resume safety is addressed separately. Its deadline escapes broad third-party
  `except Exception` handlers during ingestion.

### Fixed

- Restore recognizes literal filenames containing SQLite URI characters and validates the store
  manifest before publishing the verified copy.
- Vector and keyword recall apply eligibility before limiting candidates, so expired memories
  cannot crowd live matches out of the results.
- JSON export uses one read snapshot across records and provenance during concurrent writes.
- Store and artifact creation preserve existing directory permissions and create missing parent
  directories with owner-only access.

- Hard deletion now computes the lineage and descendant set, deletes it, and verifies absence under
  one SQLite write transaction. A concurrent derived memory cannot survive with its source link
  removed. CLI and MCP hard deletion require the preview digest or an explicit force-current choice;
  a changed preview aborts without deleting. The Python API accepts an optional expected digest.
- `find_by_metadata(..., limit=N)` now excludes expired rows in SQLite before applying `LIMIT`.
  Older expired matches no longer hide later live matches or make a nonempty result appear empty.
- JSON export and SQLite backup now publish with an atomic no-clobber link when overwrite is off.
  A destination created after the initial existence check is preserved instead of replaced.

- Operation-ID replays now validate the original memory scope, write type, role, and source
  provenance before returning a record. Correction replays must target the same lineage. A
  collision across scopes or write types raises `ValueError`, including after a concurrent insert.
- Corrections read the active lineage version under the write lock, so concurrent corrections
  advance versions in order instead of racing on the same version number.
- Paid Kimi baseline and paired runners now stop on an uncertain in-flight call instead of
  automatically reissuing a request that may already have been billed. The baseline persists a
  question marker before its first call and rejects incomplete legacy reports without one. It
  preflights the first call before marking the question and checkpoints cost and responses after
  each completed call for manual reconciliation if a later call fails.
- `status()` counts memories and vector integrity differences in SQLite instead of materializing
  every ID in Python. Synthetic 50,000-memory measurement reduced status time from about 0.56 s
  to 0.38 s and traced Python peak allocation from about 9 MiB to under 0.01 MiB, with identical
  integrity results.
- `sentence-transformers/all-MiniLM-L6-v2` is re-certified. Today's model download gives a
  different behaviour fingerprint from July's certified one, so new MiniLM stores silently ran
  without the certified relevance filter. Re-running the July certification gave identical
  rankings on all 110 retrieval_v1/v2 queries and identical metrics, under ONNX Runtime 1.27 and
  1.31.1. The new fingerprint is recorded as equivalent, so the filter applies again and July
  MiniLM stores open under the current runtime.

## 0.4.0 — 2026-10-27

### Security

- FastEmbed moves to 0.9.1 (`fastembed>=0.9.1,<1`) with a `pillow>=13` floor, fixing about 40
  Pillow advisories. `certifi` and `filelock` are also updated. pip-audit reports no known
  vulnerability in the locked runtime set.

### Changed

- Embedding compatibility and the certified relevance default are judged by behaviour fingerprint,
  including measured-equivalent fingerprints, not by exact runtime version strings (AD-055). The
  same model under ONNX Runtime 1.27 and 1.31.1 is measured equivalent (cosine 1.000000, identical
  retrieval metrics). Stores no longer refuse to open after a routine ONNX Runtime update, and the
  certified filter keeps applying.
  - Found: `all-MiniLM-L6-v2`'s July certification no longer matches today's model download; it
    needs re-certification.

### Added

- Opt-in re-ranked recall: `recall(..., rerank=True)`, `llm-memory recall --rerank`, and MCP
  `rerank`. The first 20 vector candidates are re-scored with a local cross-encoder
  (`Xenova/ms-marco-MiniLM-L-6-v2`, on each memory's first 512 characters) and reordered. Tuned
  on the LongMemEval-S development 180 (complete evidence 121 → 138 of 174). Confirmed in one
  frozen look at the LoCoMo-10 held-out set (805 → 924 of 1,536), where every category improved,
  at about 140 ms more per recall.
  - New `FastEmbedReranker` and `DeterministicReranker`.
  - `MemoryStore(reranker=...)`.
  - `rerank_score` on results.
  - `evaluate-retrieval --rerank`.
- `scripts/check_rerank_equivalence.py` confirms the product path reproduces the frozen candidate
  exactly (180 of 180 identical top tens on the tuning pool).

### Fixed

- Hybrid recall computes reciprocal-rank-fusion scores exactly (`fractions.Fraction`). Rare
  exactly-equal scores now break ties by memory id instead of by float rounding. Found while
  proving fusion in Rocq.
- The held-out look ledger is locked across read, check and write, so concurrent looks cannot both
  pass the budget. Found while proving the ledger protocol.
- `occurred_at` near the edges of the representable date range is rejected with `ValueError`
  instead of an `OverflowError`.

### Added

- Machine-checked Rocq proofs (`proofs/`, checked by `scripts/check_proofs.sh`) of the keyword
  query's injection safety, fusion's scope isolation and ordering, the held-out ledger's budget,
  and `occurred_at` validation. Hypothesis property tests (`tests/test_formal_properties.py`) check
  the real code against the same properties.

## 0.3.0 — 2026-10-19

### Added

- Optional `occurred_at` on `remember`, `remember_turn`, `llm-memory remember[-turn]
  --occurred-at`, and the MCP remember tools: when a memory's source happened, for imported
  history. Recall recency uses it, and context headers show it when set. Corrections keep it,
  while expiry still counts from storage time. Memories without it behave exactly as before.

### Compatibility

- Opening a store writable adds a nullable `occurred_at` column once. `SCHEMA_VERSION` stays 1,
  read-only stores without it keep working, and 0.1/0.2 runtimes keep writing to upgraded stores,
  leaving the column empty (verified against both from PyPI). A correction made by a 0.1/0.2
  runtime does not carry `occurred_at` forward. JSON export gains an optional `occurred_at` field that pre-0.3
  importers ignore.

### Evaluation and evidence

- Completed the Supermemory Local comparison on all sixty stratified LongMemEval-S questions, with
  the second thirty on free Kaggle T4 GPUs under a frozen protocol extension. The store's top ten
  contained the gold answer text in 35 of 60, against 15 for Supermemory Local's top ten and 22 for
  its full default output. A number-checked rescoring (`scripts/check_numeric_answer_presence.py`)
  corrects an apparent Supermemory lead on temporal reasoning, which was a lexical-metric artifact:
  store 35, Supermemory full 17, temporal 2 vs 3
  (`docs/architecture/benchmarks/2026-10-18-supermemory-local-strat60.md`).

## 0.2.0 — 2026-10-17

### Changed

- `recall` scores candidates from one batched query and loads only the records it returns: about
  6 SQL statements per call instead of about 123 at limit 10 and 603 at limit 50, with median
  latency roughly halved at limit 10 and cut by about 65% at limit 50 on a 3,000-memory store.
  Results are identical, verified against the previous algorithm.

- `list_memories` and JSON export fetch records two queries per batch of up to 500 instead of two
  per record. Output is unchanged, record for record, and the query count no longer grows with the
  number of records.

### Added

- Opt-in hybrid recall: `recall(..., retrieval="hybrid")`, `llm-memory recall --retrieval hybrid`,
  and the MCP `retrieval` argument fuse vector ranking with an FTS5 BM25 keyword ranking by
  reciprocal rank fusion (k = 60). On held-out LongMemEval-S questions it raised the number with
  complete evidence in the top ten from 80 to 91 of 117. It lowers MRR on the paraphrase-heavy
  synthetic retrieval_v2 suite below its gate, so vector stays the default. Results gain a
  `fusion_score` in hybrid mode only; vector output is unchanged.

- A trigger-maintained FTS5 keyword index (`memory_keywords`) is created for new stores and built
  for existing stores the first time they are opened writable. It is additive, so
  `SCHEMA_VERSION` is unchanged. FTS5 secure-delete makes forgetting physically remove a memory's
  terms. The index needs SQLite 3.44 or newer; on older SQLite it is skipped and hybrid recall is
  unavailable. A runtime on older SQLite cannot write to a store already carrying the index.
  `status()` reports `keyword_index` as `ok`, `corrupt`, `absent`, or `unverified` (read-only).

- `evaluate-retrieval --retrieval {vector,hybrid}` runs the synthetic gates in either mode.

- `evaluation/retrieval_v3.json`: a third synthetic retrieval gate, written by two independent
  authors and cross-reviewed, half anchor-word and half no-shared-word questions, with question
  styles in `retrieval_v3_styles.json`. Vector recall passes it (MRR 0.867); opt-in hybrid recall
  does not (MRR 0.759), because keyword matching demotes answers to paraphrased questions.

- Experimental `llm_memory_store.temporal.resolve_event_dates(text, reference)` resolves relative
  English date expressions ("last Tuesday", "3 weeks ago", "on March 4th", "last month") to
  calendar dates or ranges deterministically, with fixed documented rules for ambiguous cases and
  no model. Not yet used by recall.

- `MemoryStore.find_by_metadata(scope, filters)` returns memories in one exact scope whose top-level
  metadata matches every filter, matched inside SQLite so only matching rows are loaded. Superseded
  and expired memories are excluded by default using the same expiry rule as `recall`. Keys must be
  plain identifiers; the JSON path is always a bound parameter.

### Security

- Raised the minimum `mcp` to 1.30 and locked `mcp` 1.30.0, `pyjwt` 2.15.1, `cryptography` 50.0.2,
  and `urllib3` 2.8.0, which fix advisories published since 0.1.0. Updated the demo dashboard's
  `next` (critical advisory), `wrangler`, and related dependencies; its production dependency audit
  is clean.

### Compatibility

- Opening a 0.1 store writable with 0.2 adds the keyword index (`memory_keywords` plus three
  triggers) and backfills it once; no data is rewritten and `SCHEMA_VERSION` stays 1. A 0.1 runtime
  can keep using the store if its SQLite is 3.44 or newer, because the triggers keep the index in
  sync. Default recall output is unchanged.

### Evaluation and evidence

- Recorded Supermemory Local 0.0.8 against the store under free local models on a balanced thirty
  LongMemEval-S questions: the store's top ten contained the gold answer text in 18 cases and
  Supermemory's in 8 (all ten discordant questions favoured the store, p = 0.002), with under half
  the context (`docs/architecture/benchmarks/2026-10-12-supermemory-local-strat30.md`).

- Recorded the hosted Mem0 comparison on 180 development questions: store 134, Mem0 Hobby tier 93
  (`docs/architecture/benchmarks/2026-09-30-mem0-hosted-dev180.md`).

- Recorded negative results kept out of the product: within-session expansion v1.1/v1.2,
  event-date annotation, and the gated-hybrid default candidate, each judged once under rules
  frozen in advance.

- Added a pinned MemoryBench provider/stdio bridge, LongMemEval-S dataset verifier, lifecycle and
  loopback-evaluator patches, and deterministic adapter tests.

- Recorded a six-category LongMemEval-S diagnostic smoke: all labeled support sets were retrieved
  in the top 10, while the local 8B evaluator failed all six answers, gating the full baseline until
  a trustworthy frozen evaluator pilot passes.

- Added a resumable, budget-bounded Claude CLI pilot runner and recorded exact `claude-opus-5`
  passing the six-category evaluator gate at 5/6 for $1.024665; the full 500-question run remains
  gated on a separate budget decision.

- Added a frozen 60-question LongMemEval-S manifest, sample-aware MemoryBench search orchestration,
  explicit FastEmbed cache handling, and deterministic answer-session retrieval analysis.

- Recorded the Opus 5 stratified diagnostic at 47/60 answers (78.3%) for $9.108015. Multi-session
  (3/10) and temporal (5/10) questions dominate the misses despite 95% labeled-session hit@10;
  the planned paid Opus complementary expansion was later superseded by the Kimi worker protocol.

- Added deterministic LongMemEval development, sealed-validation, reserve, qualification, and
  complementary manifests; started the API-free 440-question retrieval pass.

- Added secret-safe direct Kimi K3 probe and resumable evaluator runners with exact-model checks,
  strict structured judging, cost ceilings, repeated answers/votes, and empty-context controls.

- Recorded Kimi K3 automated qualification at 15/20 retrieved versus 1/20 empty-context, 96.7%
  judge unanimity and answer-repeat agreement, for $1.459725.

- Completed the pre-registered blind 30-item judge-concordance audit on Opus-generated answers:
  Kimi passed all five gates at 28/30 overall human agreement, 16/17 human-positive, 12/13
  human-negative, zero positive-count drift, and 28/30 unanimous, for $0.245987 additional spend.
  This qualifies Kimi judging only.

- Completed the separate human audit of 20 actual first-pass Kimi answers at 17/20 (85%), passing
  the frozen 14/20 answerer gate. Provenance validation matched every candidate exactly to raw
  `kimi-k3` output; this reused existing answers and added no API cost.

- Completed the local 500-question LongMemEval-S retrieval-only baseline at 97.0% Hit@10, 92.1%
  answer-session recall@10, and 0.910 MRR@10; multi-session and temporal coverage remain the
  dominant retrieval gaps.

- Isolated benchmark JSON-lines output from third-party stdout and ASCII-escaped protocol strings
  after a U+2028 source character exposed Node readline record splitting; added regression coverage
  and resumed the intact checkpoint without changing retrieval behavior.

- Added a default-off, provenance-based session-diverse context policy and resumable development
  replay. On the frozen 180-question development split it passed all pre-registered retrieval and
  operational gates: answer-session recall@10 improved from 92.80% to 95.74%, temporal recall from
  83.48% to 90.72%, and mean formatted context bytes fell 13.2%.

- Recorded the candidate's frozen matched 60-question exact-`kimi-k3` answer-quality failure:
  released baseline 45/60 versus session-diverse 40/60 for $4.147215. Added resumable paired-run,
  analysis, and blinded audit tooling. The completed 13-question audit plus 3 reliability
  duplicates passed human reliability gates and authoritatively rescored baseline 47/60 versus
  candidate 41/60. The candidate is rejected; sealed validation and reserve remain unopened.

- Added a reproducible discordance analyzer showing the hard session cap increased distinct sessions
  30→69 but reduced labeled answer-session messages 90→37 across the 11 disputed questions; seven
  of eight candidate losses pruned the direct answer-bearing message.

- Added a deterministic, fictional 60-case session-density corpus assembled from two isolated author
  halves, cross-reviewed after one label correction, balanced across six categories and two evidence
  strata, and verified to have zero normalized 12-token overlap with LongMemEval. The proposed
  score-gated two-swap contract remains draft/blocked pending v1 human adjudication and freeze review.

### Project

- Reframed the post-0.1 roadmap around matched standard-benchmark evidence and measurable local
  retrieval quality before new product tuning.

- Paused retention-tombstone work until benchmark-driven quality releases or concrete user
  retention evidence justify the schema and interchange cost.

## 0.1.0 - 2026-07-23

### Added

- Versioned synthetic retrieval-quality evaluation with Recall@K, MRR, distractor, random-control, and scope-isolation evidence.
- Explicit opt-in relative semantic-gap filtering through Python, CLI, MCP, and the evaluation command.
- On-demand physical expiry purge through Python, CLI, and MCP, with a stable cutoff, preview digest, blocked-dependency reporting, transactional receipts, and post-delete verification.
- Previewed Python/CLI embedding migration into a distinct, atomically published destination, with preserved logical identity, rebuilt vectors, synthetic source/target quality evidence, regression blocking, and rollback through the untouched source.
- JSON export format v2 with operation IDs, verified content hashes, and explicit external provenance references, plus validated v1/v2 Python/CLI import into a new atomically published store.
- Runnable real-application chat starter with interchangeable direct-Python/MCP memory, deterministic-offline/loopback-Ollama models, bounded untrusted context injection, lifecycle commands, exact handoff metrics, and live local-Llama evidence.
- Two-phase extraction and summarization proposals through Python/CLI, with deterministic content identity, owner-only tamper-evident artifacts, strict untrusted Ollama JSON validation, explicit selected acceptance, source revalidation, exact provenance, and idempotent replay.
- Independently authored retrieval-v2 corpus with 60 balanced synthetic queries and a paired BGE/MiniLM default-versus-filtered evidence matrix.
- Judge-free extraction-quality evaluation with strict dataset validation, 12-case deterministic and 50-case live tracks, exact kind/provenance scoring, summary fact units, forbidden/duplicate/invalid controls, Wilson intervals, and hard no-write/source-preservation checks.
- Conservative Ollama extraction-v2 prompt with explicit injection/retraction/uncertainty exclusions, bounded generation, and one structured-output retry; frozen local-Llama evidence remains failed and automatic acceptance remains prohibited.
- Independent two-author extraction-v2 corpus and paired local matrix rejecting a noisy Llama two-pass design plus Qwen 2.5/Qwen3 alternatives; failed candidates are documented and not exposed.
- Store-aware, read-only proposal review through Python/CLI with explicit source lifecycle states,
  valid/inactive replay detection, operation-collision blocking, exact-scope duplicate and kind
  indicators, content-hidden defaults, owner-only review reports, and a browser-only selection view.

### Changed

- **Breaking behavior:** relative semantic-gap `0.20` is now the default for the exact certified BGE-small-v1.5 and all-MiniLM-L6-v2 behavioral identities. Recall may return zero through K items instead of always filling K. Python callers pass `relevance_filter=None`, CLI callers pass `--no-relevance-filter`, and MCP callers pass `relevance_filter="off"` to restore legacy unfiltered behavior.
- Unknown, upgraded, or behaviorally changed embedding identities remain unfiltered until the same paired quality gate certifies them.
- Evaluation reports now include the full behavioral embedding identity and state whether the measured configuration is that identity's product default.
- Ollama generation requests disable thinking where supported and safely ignore the documented bounded `thinking` response field; reasoning traces never enter proposals or reports.
- `review-proposals` now requires an existing compatible store and omits proposal/source content by
  default; sensitive text requires separate explicit reveal flags.

### Compatibility

- Ranking remains 80% semantic / 20% recency, but certified identities apply the default relative-gap filter after ranking. Explicit unfiltered opt-out preserves the previous result set.
- Expiry remains lazily enforced during recall. Physical purge is explicit and never deletes an unexpired descendant; blocked expired sources remain stored until their dependencies are resolved.
- Embedding migration never mutates or overwrites the source. Quality-regression overrides require a written reason and remain visible in the report; MCP migration is not exposed.
- Export format v2 replaces v1 for new files. Import remains backward-compatible with v1, but correctly reports that v1 operation IDs cannot be recovered. Non-self-contained imports reject unless provenance loss is explicitly accepted.
- Extraction remains opt-in and never commits model output directly. MCP extraction/acceptance is not exposed; Python hosts own their consent UI, and CLI acceptance requires the reviewed digest, selected proposal IDs, and `--yes`.

### Packaging

- Python source distributions explicitly exclude generated dashboard dependencies and build outputs; local `node_modules` no longer inflate release archives.
- Selected Apache-2.0 with published contribution, security, support, threat-model, and dependency-license policies.
- Added PEP 639 license metadata and canonical Codeberg project URLs to Python package metadata.
- Reduced the source distribution to the Python package plus README, changelog, license, build metadata, and public policy files.
- Added a reproducible release-gate command and a token-minimizing PyPI publication runbook. Codeberg
  remains canonical; no long-lived PyPI credential is stored in Codeberg CI.
- Updated affected dashboard dependencies and transitive resolutions after npm reported seven
  high-severity advisories; the locked dashboard graph now passes `npm audit`.
