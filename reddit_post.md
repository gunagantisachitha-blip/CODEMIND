# Reddit Post Draft

**Suggested Subreddits:** `r/ExperiencedDevs`, `r/Python`, `r/LLMDevs`

**Title:** I built a replay harness to diff how persistent memory changes AI code reviews (FastAPI + Ruff/Bandit + Hindsight + PostgreSQL)

**Repository:** https://github.com/Rajeshwari1412/CODEMIND-AI  
**Full Write-up:** [INSERT_ARTICLE_URL]

---

When adding persistent memory to an LLM code reviewer, integrating the SDK is the easy part. The harder engineering problem is measuring—through an actual structural diff rather than guesswork—how workspace context changes a review, and isolating bugs that only appear when memory payloads hit real prompts.

While building **CodeMind AI** (FastAPI, React + TypeScript, PostgreSQL, Ruff, Bandit, Groq, and Hindsight persistent agent memory), I ran into that exact blind spot. A second review on a codebase would look sharper, yet I could not tell whether the change came from recalled team lessons, stored conventions, Ruff/Bandit evidence, or normal LLM sampling variance.

### Architecture & Code Review Workflow

To keep governance data, static evidence, and experiential memory separate, I split the backend into four layers:

1. **PostgreSQL Governance Store (`entities.py`, Alembic):** 21 tables holding Argon2id auth, 4-role RBAC (`admin`, `team_lead`, `developer`, `viewer`), repositories, reviews, findings, developer feedback, versioned `team_conventions`, `review_comparisons`, `audit_logs`, and `memory_events`.
2. **Non-Executing Static Analysis (`diff_parser.py`, `code_analyzer.py`):** Submissions (snippet, `.py` upload, or unified Git diff mapped via `target_line_map`) are written into a `TemporaryDirectory` and scanned with Ruff (`--select E,F,W,B,S,BLE`) and Bandit (`-f json -q`, `shell=False`) before any LLM call runs. Submitted code is never imported or executed.
3. **Workspace-Isolated Hindsight Memory (`hindsight_service.py`, `memory_policy.py`):** Each workspace gets its own bank (`codemind-ws-<workspace_id.hex[:16]>`) via `hindsight-client` (`acreate_bank`, `aretain`, `arecall`, `areflect`, `alist_memories`). Crucially, **generated AI findings are never retained automatically**: `aretain()` only runs on explicit human feedback (`accepted`, `corrected`, `rejected`), convention updates, or Team Lead/Admin entries—after `redact_secrets()` strips credentials—and `can_rejection_override_static_security()` prevents rejections from hiding `high`/`critical` static security findings.
4. **Structured LLM Synthesis (`llm_service.py`):** Calls Groq (`openai/gpt-oss-120b`, `temperature=0.1`, JSON schema validation), and `_ensure_static_coverage()` restores any Ruff or Bandit finding the model omits.

### The Memory Replay Lab (`review_orchestrator.py`)

To inspect memory effects directly, `POST /api/reviews/{review_id}/replay` holds the parsed submission, Ruff/Bandit report, model, and temperature (`0.1`) fixed, then runs two passes back-to-back:

- **Mode A (Stateless Baseline):** Passes empty `recalled_memories=[]` and `team_conventions=[]` (`use_memory=False`), stripping memory/convention citations.
- **Mode B (Memory-Enabled Workspace Context):** Loads active PostgreSQL `TeamConvention` records plus Hindsight `arecall()` items (`budget="mid"`, `max_tokens=1800`), then persists both payloads and a structural diff in `review_comparisons`.

*(Worth noting experimentally: because Mode A clears both conventions and recalled memories, this compares a stateless baseline against full workspace context rather than isolating vector recall alone, and `temperature=0.1` aids repeatability rather than guaranteeing strict LLM determinism.)*

On `sample_data/payments_missing_validation.py` (where Ruff and Bandit report `0` findings), Mode A flagged missing payload validation (`1` finding), whereas Mode B flagged payload validation *and* caught fee calculation logic embedded directly inside the FastAPI route handler, linking both to active conventions and recalled memory IDs.

### Bugs That Only Showed Up Under Real Replay Runs

1. **Prompt TPM Overflow (`HTTP 413`):** Once a workspace bank reached 26 recalled items, serializing raw Hindsight objects pushed Mode B to `9,092` tokens against an `8,000` TPM request cap on Groq for `openai/gpt-oss-120b`. Adding `_compact_memories_for_prompt()` in `review_prompt.py` (projecting to `{id, type, text}`, max 10 items, 320 chars each) fixed the `413` fallback.
2. **Exact-Title Diff Splitting:** `_compute_replay_diff()` keys findings on normalized exact titles. `"Missing input validation for request payload"` (Mode A) vs. `"Missing request payload validation"` (Mode B) got classified as `1` baseline-only + `2` added instead of `1` tailored finding. That limitation is still open; matching on `(file_name, line_number, category)` + similarity is next.
3. **LLM Provenance Self-Attribution:** Even with `is_static_verified: false` and zero Ruff/Bandit hits, the model occasionally labeled findings `source_type="static_analysis"` or `"hybrid"`. Cross-checking `source_type` against `is_static_verified` in `_normalize_finding()` is still needed.
4. **Windows Subprocess & Cache Locks:** Moving virtualenvs broke `bandit.exe` shebangs, and Bandit's `stevedore` loader stalled writing caches to `%LOCALAPPDATA%`. Invoking `[sys.executable, "-m", "bandit"]` with `LOCALAPPDATA` and `XDG_CACHE_HOME` pointed at each scan's temp directory resolved both.

Repo: https://github.com/Rajeshwari1412/CODEMIND-AI  
Full engineering breakdown & code walkthrough: [INSERT_ARTICLE_URL]

Curious how others evaluate memory-augmented developer tools without conflating retrieved context, static rules, and model variance.
