# CodeMind AI — Technical Walkthrough Video Script

**Target Duration:** ~3.5–4 minutes (~535 spoken words at a conversational pace)  
**Pre-Recording Setup:** Start backend (`127.0.0.1:8000`) and frontend (`localhost:5173`). Sign in to a workspace with active conventions, stored Hindsight memories, and an existing `payments_missing_validation.py` review submission.

---

## 0:00 – 0:35 | The Problem
**Suggested Visual:** Start on **Dashboard** (`/dashboard`) showing workspace metrics, then briefly highlight a stateless code-review prompt vs. team convention gaps.

> "Static analyzers like Ruff and Bandit are dependable because they don't guess, and stateless LLMs can spot obvious bugs like missing validation. The problem is that a stateless AI reviewer resets to zero on every pull request. It has no idea that your team forbids raw dictionary payloads in FastAPI routes, or rejected a noisy style rule last week.
>
> And if you stuff chat logs straight into a prompt, you get the opposite failure: noisy advice and hallucinated rules. So in CodeMind AI, I wired deterministic static analysis, PostgreSQL governance, and Hindsight persistent agent memory together—and built a replay harness to measure what memory actually changes."

---

## 0:35 – 1:15 | System Architecture
**Suggested Visual:** Display `docs/assets/codemind-architecture.svg`, panning cleanly from React + FastAPI down to Ruff/Bandit, Groq, Hindsight, and PostgreSQL.

> "CodeMind AI separates responsibilities across four layers so governance state and agent memory never blur together.
>
> React and TypeScript sit behind role-based routes backed by FastAPI with four-role RBAC and Argon2id authentication. PostgreSQL stores structured governance data across 21 tables: users, reviews, findings, feedback, versioned team conventions, and replay diffs.
>
> Meanwhile, Hindsight runs per-workspace isolated memory banks (`codemind-ws-...`), so one team's lessons never leak into another workspace."

---

## 1:15 – 1:55 | Grounded Code Review Workflow
**Suggested Visual:** Open **Code Review** (`/review`), paste `invoice_routes.py` with SQL string concatenation (`SELECT * FROM invoices WHERE customer_id = '` + `customer_id`), run the review, and inspect **Review Results** (`/reviews/:reviewId`).

> "Before the LLM ever sees submitted code, `code_analyzer.py` writes it into an isolated non-executing temporary directory and runs Ruff and Bandit first.
>
> On this `invoice_routes.py` handler, Ruff and Bandit catch the SQL injection deterministically. Then Groq synthesizes structured JSON findings using `openai/gpt-oss-120b` at temperature `0.1`. Post-processing runs `_ensure_static_coverage()` so if the model ever drops a Ruff or Bandit alert, the deterministic finding is restored with its verified evidence."

---

## 1:55 – 2:45 | Hindsight Memory Lifecycle
**Suggested Visual:** Show the feedback buttons (`Accept` / `Correct` / `Reject`) on **Review Results**, switch to **Memory Explorer** (`/memory-explorer`), inspect stored units, run an `arecall` query, and point to the PostgreSQL `memory_events` log.

> "A key design rule in CodeMind AI is human-controlled retention. Generated AI findings are never pushed into Hindsight automatically.
>
> `aretain()` only fires when a developer accepts, corrects, or rejects a finding, or when a Team Lead updates conventions—and secrets are redacted before anything leaves FastAPI. A policy check also blocks developer rejections from overriding high or critical static security findings.
>
> In Memory Explorer, you can inspect the isolated workspace bank, test semantic `arecall` retrieval, run `areflect` to synthesize recurring patterns, and audit every bank call in PostgreSQL's `memory_events` table."

---

## 2:45 – 3:30 | Memory Replay Lab (Mode A vs. Mode B)
**Suggested Visual:** Open **Memory Replay Lab** (`/replay-lab`), select `payments_missing_validation.py`, trigger **Run Replay Comparison**, and scroll through the Mode A vs. Mode B cards and structural diff.

> "To see whether memory genuinely improves a review, Memory Replay Lab holds the parsed code, static findings, model, and temperature fixed, then runs two passes back-to-back.
>
> Mode A disables memory and conventions completely. Mode B loads active PostgreSQL conventions alongside recalled Hindsight memories. It's a comparison of a stateless baseline against full workspace context—controlling inputs for repeatability while acknowledging LLM sampling variance.
>
> On `payments_missing_validation.py`, Ruff and Bandit return zero findings. Mode A surfaces one validation warning. Mode B surfaces payload validation *and* flags transaction fee math embedded in the HTTP route handler, citing our team convention and recalled memory ID."

---

## 3:30 – 4:00 | Engineering Lessons Learned
**Suggested Visual:** Briefly show `review_prompt.py` (`_compact_memories_for_prompt`) and `_compute_replay_diff` in `review_orchestrator.py`, then end on the **Dashboard** (`/dashboard`) and GitHub repository URL.

> "Building the replay harness exposed real production traps. Dumping 26 raw Hindsight memories blew past an 8,000 tokens-per-minute request cap with an HTTP 413 error until I compacted recalled items to 10 entries of 320 characters. It also revealed that exact-title diff matching splits slightly rephrased findings, and that LLM `source_type` labels still need deterministic verification against `is_static_verified`.
>
> Check out the full article and source code in the links below—thanks for watching."
