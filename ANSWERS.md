# Screening Exercise — Answers

Human note: these answers reflect my own thinking, edited by AI for clarity and grammatical coherence

## Part 1: Bug Fixes

---

### Problem A — Silent whitespace corruption during CSV upload

**Root cause:** In `main.py` (upload endpoint), `field_name` is stripped of whitespace but `field_value` is passed raw to the database insert. The sample CSV demonstrates this with intentionally padded quoted values: `" Engine 4 transmission rebuild "` and `" Quarterly fluid analysis program "` — both stored with their surrounding spaces intact.

**Why this is harmful:** Users never see an error. The rows are written and the row count looks correct. But the stored values are silently wrong. Any downstream logic doing exact matching, deduplication, or formatting will behave incorrectly. A user asking about "Engine 4" may get a garbled value displayed back to them without knowing the source data was dirty.

**Fix:** Add `.strip()` to `field_value` in the same place `field_name` already does it:

```python
field_value.strip() if field_value else field_value,
```

The conditional guard handles `None`/empty values without throwing, which matters for CSV columns that are intentionally blank (as seen in rows 7 and 14 of the sample data).

---

### Problem B — File input doesn't reset after upload

**Root cause:** In `page.tsx`, the `handleUpload` function never resets the file input's value after a successful upload. The `<input type="file">` element retains its current file selection in the DOM.

**The broken sequence:**
1. Upload `budget-items.csv` → success message appears, documents list updates
2. Try to upload `budget-items.csv` again
3. Nothing happens — no upload, no error, no feedback

The browser does not fire `onChange` when the user selects a file that is already the current value of the input. From the user's perspective the app is broken.

**Fix:** At the end of `handleUpload`, reset the input value:

```typescript
e.target.value = "";
```

This forces the input back to an empty state, so re-selecting the same file registers as a new change event.

---

### Problem C — Full table scan on every search query

**Root cause:** The search endpoint in `main.py` builds a query using `LIKE '%term%'` patterns with a leading wildcard:

```sql
WHERE LOWER(r.field_value) LIKE '%engine%' OR LOWER(r.field_value) LIKE '%4%'
```

A leading wildcard prevents PostgreSQL from using a B-tree index — the database must scan every row in the `records` table on every search. At 100 rows this is imperceptible. At 5,000+ rows (multiply fields per row by number of documents) it becomes a blocking operation. There is also no `LIMIT` clause, so every matching row is returned and transferred regardless of how many results the UI actually needs.

**Fix:** Replace the `LIKE` approach with PostgreSQL full-text search and a GIN index:

```sql
-- One-time schema change
ALTER TABLE records ADD COLUMN search_vector tsvector
    GENERATED ALWAYS AS (to_tsvector('english', coalesce(field_value, ''))) STORED;

CREATE INDEX records_search_idx ON records USING GIN (search_vector);
```

Then rewrite the query to use `@@` and `to_tsquery`. This turns a sequential scan into a fast index lookup and scales well into millions of rows. Adding a `LIMIT` (e.g., 200) further prevents runaway result sets.

---

## Part 2: Design Questions

---

### Question 1 — Retrieving a precise answer from 50 PDFs / 2,000 pages

The core tension here is that the right answer lives in exactly one place (page 47 of one document), but 12 other documents contain vaguely related content that could drown it out. A naive keyword or dense retrieval approach will pull in the noise alongside the signal. Here is how I would design this:

**Chunking:** Split each PDF into semantic chunks of roughly 400–600 tokens with a small overlap (e.g., 50 tokens). Splitting at paragraph or section boundaries is better than hard page breaks because policy content tends to be phrased as a coherent section. Each chunk stores its source document, page number, and section heading if one is detectable. Chunk granularity matters: too coarse and retrieval precision drops; too fine and you lose the surrounding context needed to answer correctly.

**Retrieval (two stages):** First, embed the user's question and run an approximate nearest-neighbor search over all chunk embeddings to get the top 20–30 candidates (using pgvector or a hosted vector store). This handles semantic variation — "overtime policy" and "additional hours compensation" live close together in embedding space even if the words differ. Second, re-rank those candidates with a cross-encoder model (or a lighter BM25 hybrid pass) to push the most precisely relevant chunk to the top. The re-ranker sees the question and each candidate together, so it can score "our overtime policy is defined as..." far above "employees are compensated fairly for their time."

**Synthesis:** Pass the top 4–6 re-ranked chunks to the LLM with a strict prompt: answer only from the provided context, do not use outside knowledge, and cite the source document and page for every factual claim. Return the answer with inline citations so the user can click through to the original page. If the retrieved chunks do not contain enough to answer confidently, the model should say so rather than guess.

**Tradeoffs I'm making:** Re-ranking adds latency (typically 200–500ms). The two-stage approach costs more compute than pure vector search, but it meaningfully improves precision when one correct chunk competes with a dozen plausible-but-wrong ones — which is exactly this scenario. I am also choosing to show citations rather than a single clean answer; this adds UI complexity but is essential for a non-technical user to trust the response. A clean answer with no sourcing trains users to stop verifying, which is dangerous when the stakes involve HR policy.

---

### Question 2 — Addressing 15% factual error rate in AI-generated answers

At 15% the error rate is high enough that users will eventually encounter a wrong answer. The worst outcome is not the error itself — it is users discovering the error after acting on it and losing trust entirely. The response has to work on two fronts: reduce errors at generation time, and catch the ones that still slip through.

**What I would build first:**

Source attribution in the UI. Before changing any model behavior, make every claim visibly linked to the chunk it came from. This is essentially free to implement given the retrieval pipeline already has source metadata. It shifts some verification burden to the user, which is appropriate for factual claims (especially numbers and policy details), and it immediately makes errors visible and reportable rather than invisible.

Strict grounding prompt. Audit the current prompt for language that invites the model to fill gaps with its own knowledge ("based on what you know", "in general", etc.) and replace it with hard constraints: answer only from the retrieved context, quote numbers exactly as they appear, and say "I don't have enough information" when the context is insufficient. In practice this alone tends to cut error rates noticeably because a large fraction of factual errors come from the model interpolating between retrieved content and its training data.

User feedback signal. Add a simple thumbs-down / "flag this answer" button to every response. This gives you a labelled dataset of confirmed errors almost immediately and tells you which question types and document types are most error-prone — so you can prioritize where to dig next.

**What I would build next:**

Automated claim verification. After generating an answer, extract the key factual claims (numbers, names, dates, policy statements) and run a second retrieval pass specifically looking for supporting evidence for each claim. If a claim cannot be grounded in the retrieved chunks, flag it before returning the response to the user. This adds latency but is worth it for high-stakes queries.

Consistency sampling. For queries above a confidence threshold, run retrieval and generation twice with different top-K chunk sets and compare the answers. Significant divergence between the two runs is a reliable signal that the model is uncertain or confabulating. Surface a "low confidence" warning to the user in those cases.

**What I would hold for later:**

Fine-tuning on verified QA pairs and building a dedicated answer-verification model. These have high value but require a labeled dataset of sufficient size, which takes weeks to months to accumulate through the feedback loop above. Skipping straight to fine-tuning before the feedback signal exists is building on sand.

The underlying principle is: reduce the model's opportunity to improvise (grounding), make errors visible when they occur (citations, feedback), and build automated detection incrementally as you learn where the errors actually cluster.
