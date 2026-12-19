# I Built a Hindsight Replay Harness to Diff Code Reviews

When you wire persistent memory into an LLM code reviewer, the hardest engineering problem is not calling the memory API. It is measuring—through side-by-side diffs instead of gut feel—how team context actually changed a review.

While building **CodeMind AI**, a Python code-review service using FastAPI, PostgreSQL, Ruff, Bandit, Groq, and [Hindsight persistent agent memory](https://github.com/vectorize-io/hindsight), I ran into an evaluation blind spot. I could submit a FastAPI diff, pull team conventions from a workspace bank, and get solid feedback.

Yet whenever a second pass looked sharper, I could not separate signal from noise. Did the improvement come from Hindsight recall, active team conventions, Ruff or Bandit findings, or LLM sampling variance?

To inspect that directly, I added a replay harness in `backend/app/services/review_orchestrator.py` and a comparison view (`MemoryReplayLabPage.tsx`). Given a snippet, `.py` upload, or unified Git diff, it holds the code, static evidence, model, and temperature fixed, runs a **memory-disabled baseline (Mode A)** alongside a **memory-enabled workspace pass (Mode B)**, and stores a structural diff.

Building that harness—and hardening the multi-user platform—uncovered bugs in token budgeting, provenance attribution, diff matching, and Windows subprocess execution that unit tests never exposed.

## The Problem With Stateless AI Code Reviews

Deterministic analyzers like Ruff and Bandit remain the foundation of automated review because they do not guess. In `backend/app/services/code_analyzer.py`, `run_static_analysis()` writes incoming Python code into a `tempfile.TemporaryDirectory` and invokes Ruff (`--select E,F,W,B,S,BLE`) and Bandit (`-f json -q`) with `shell=False`. Submitted source code is never imported or executed, catching SQL string concatenation (`S608` / `B608`), hardcoded secrets (`S105` / `B105`), and unguarded URL calls (`S310`).

![Code Review SQL injection finding with Ruff and Bandit evidence](screenshots/code-review-sql-injection.png)
*Caption: Code Review workflow handling an unparameterized SQL query snippet (`invoice_routes.py`) prior to generating findings.*

Stateless LLM passes catch missing validation or misplaced logic, yet reset to zero on every request. They do not know that your team forbids raw `dict` payloads in FastAPI routes, bans fee math in HTTP handlers, or rejected a noisy style rule last month.

Meanwhile, stuffing raw chat logs into prompts creates the opposite failure: the model invents conventions, repeats rejected advice, or lets preferences hide security issues. As Vectorize outlines in [what agent memory is](https://vectorize.io/what-is-agent-memory), agent memory requires structured extraction, temporal context, and isolation rather than raw prompt dumps.

## System Architecture: Separating Relational Truth From Agent Memory

CodeMind AI splits responsibilities across four layers so governance state, static evidence, and experiential memory never blur together:

1. **PostgreSQL Governance Store (`entities.py`, Alembic)**: Twenty-one tables persist `Argon2id` users, SHA-256 invitations and tokens, `UserSession` records, four-role RBAC (`admin`, `team_lead`, `developer`, `viewer`) across 14 permissions, repositories, reviews, findings, feedback, versioned `team_conventions`, `review_comparisons`, `audit_logs`, and `memory_events`.
2. **Intake and Static Analysis (`diff_parser.py`, `code_analyzer.py`)**: Validates input, maps unified diff hunks (`@@ -old,count +new,count @@`) onto post-patch line numbers via `target_line_map`, and runs Ruff and Bandit first.
3. **Isolated Hindsight Memory (`hindsight_service.py`, `memory_policy.py`)**: Uses `hindsight-client` to create one bank per workspace (`codemind-ws-<workspace_id.hex[:16]>`) and run `acreate_bank`, `aretain`, `arecall`, `areflect`, and `alist_memories`.
4. **Structured LLM Synthesis (`llm_service.py`, `review_prompt.py`)**: Calls Groq (`openai/gpt-oss-120b`, `temperature=0.1`, `response_format={"type": "json_object"}`) and validates output with `LLMReviewPayload`.

![CodeMind AI system architecture diagram](docs/assets/codemind-architecture.svg)
*Caption: Verified CodeMind AI architecture linking React, FastAPI RBAC, orchestration, Ruff/Bandit, Groq, Hindsight, and PostgreSQL.*

Static evidence, recalled memories, and LLM reasoning stay tagged separately via `source_type` (`static_analysis`, `team_memory`, `hybrid`, `general_ai`), `is_static_verified`, `evidence`, `memory_reference`, and a `confidence_note` stating confidence is an estimated score. Whenever the LLM omits a Ruff or Bandit alert, `_ensure_static_coverage()` restores it.

![CodeMind AI dashboard](screenshots/codemind-dashboard.png)
*Caption: Workspace Dashboard displaying PostgreSQL review counts, severity distribution, recurring categories, and Hindsight memory activity.*

## Inside the Replay Comparison Harness

The replay harness lives in `run_memory_replay_comparison()` behind `POST /api/reviews/{review_id}/replay` (gated by the `replay:run` permission). Rather than comparing two separate commits days apart, it runs Mode A and Mode B back-to-back over identical parsed source code and static findings:

```python
# backend/app/services/review_orchestrator.py (excerpt)
parsed = parse_code_submission(code, file_name, review.submission_type)
static_report = run_static_analysis(parsed.analyzable_code, parsed.file_name)
static_dicts = _static_findings_to_dicts(static_report)

# MODE A: WITHOUT MEMORY
llm_a = await llm_service.generate_review(
    file_name=parsed.file_name,
    repository_name=repository.name,
    code=parsed.analyzable_code,
    static_findings=static_dicts,
    recalled_memories=[],
    team_conventions=[],
    use_memory=False,
)

# MODE B: WITH HINDSIGHT MEMORY
conventions = await _load_active_conventions(db, workspace.id, repository.id)
recall_res = await hindsight_service.recall_memories(
    bank_id=workspace.hindsight_bank_id,
    workspace_id=workspace.id,
    query=recall_query,
    review_id=review.id,
    db=db,
)
recalled_items = recall_res.items if recall_res.success else []

llm_b = await llm_service.generate_review(
    file_name=parsed.file_name,
    repository_name=repository.name,
    code=parsed.analyzable_code,
    static_findings=static_dicts,
    recalled_memories=recalled_items,
    team_conventions=conventions,
    use_memory=True,
)
```

Two experimental details matter here. First, Mode A sets `recalled_memories=[]` and `team_conventions=[]` (`use_memory=False`, injecting `<MEMORY_MODE>DISABLED...</MEMORY_MODE>` and stripping citations in `_normalize_finding()`), while Mode B passes **both** Hindsight `arecall` items (`<HINDSIGHT_RECALLED_MEMORIES>`) and active `TeamConvention` records (`<WORKSPACE_ACTIVE_CONVENTIONS>`). The comparison therefore measures a stateless baseline against full memory-enabled workspace context rather than isolating vector recall alone from PostgreSQL conventions.

Second, holding inputs, model (`openai/gpt-oss-120b`), and `temperature=0.1` fixed controls the setup for repeatability, not strict LLM determinism. Sampling variance still affects phrasing across runs, so CodeMind AI stores both JSON payloads in `ReviewComparison`.

## Concrete Behavior and Diff-Matching Limitations

One test fixture in `sample_data/payments_missing_validation.py` shows how Mode A and Mode B behave when static tools stay silent:

```python
from fastapi import APIRouter

router = APIRouter()


@router.post("/transfers")
def create_transfer(payload: dict):
    amount = payload["amount"]
    currency = payload.get("currency", "USD")
    recipient = payload["recipient_account"]
    fee = amount * 0.015
    return {
        "status": "queued",
        "recipient": recipient,
        "currency": currency,
        "net_amount": amount - fee,
    }
```

Ruff and Bandit report **zero** findings here (`ruff_raw_count: 0`, `bandit_raw_count: 0`), because raw `dict` parameters and inline multiplication trigger no static security rule.

In a workspace containing active conventions (`"Validate API inputs"` and `"Keep business logic separate from API routes"`) alongside prior Hindsight lessons, `run_memory_replay_comparison()` diverged cleanly:

- **Mode A (Stateless Baseline)** produced **1** finding: `"Missing input validation for request payload"` (`severity: "high"`, `is_static_verified: false`, no convention or memory citation).
- **Mode B (Memory-Enabled Workspace Context)** produced **2** findings:
  - `"Missing request payload validation"` (`severity: "high"`, linked to `"Validate API inputs"` and a recalled Hindsight memory ID).
  - `"Business logic embedded in API route"` (`severity: "medium"`, linked to `"Keep business logic separate from API routes"` and a recalled Hindsight memory ID).

Mode A missed the architectural boundary around keeping fee logic out of HTTP handlers; Mode B surfaced it and linked the rule to recalled memory.

![Memory Replay Lab Mode A vs Mode B comparison](screenshots/memory-replay-lab-comparison.png)
*Caption: Memory Replay Lab view configured to run Mode A (stateless) against Mode B (Hindsight memory-aware) over a review submission.*

At the same time, `_compute_replay_diff()` exposed a clear matching limitation inside those results (`review_orchestrator.py`):

```python
# backend/app/services/review_orchestrator.py (excerpt)
baseline_titles = {f["title"].strip().lower(): f for f in baseline_findings}
memory_titles = {f["title"].strip().lower(): f for f in memory_findings}
```

Because `_compute_replay_diff()` keys on exact normalized titles, `"Missing input validation for request payload"` (Mode A) and `"Missing request payload validation"` (Mode B) did not match. The diff classified them separately—one in `baseline_only`, two in `recommendations_added`, `recommendations_changed_count: 0`. This limitation still exists; matching on `(file_name, line_number, category)` plus token similarity would classify rephrased findings accurately as tailored.

## Four Engineering Bugs Found Under Real Load

Inspecting persisted `ReviewComparison` payloads and running live reviews uncovered four concrete implementation issues:

### 1. Recalled Memories Hitting Groq's Per-Request Token Limit (`HTTP 413`)

When a workspace bank grew to 26 recalled memories, Mode B initially serialized entire raw memory dictionaries—timestamps, full metadata maps, and long context strings—into the prompt. On Groq's on-demand tier for `openai/gpt-oss-120b`, Mode A succeeded while Mode B failed with an `HTTP 413` error (`Requested 9092 > Limit 8000`) because the single request's prompt payload exceeded that tier's `8,000` tokens-per-minute (TPM) request budget—even though the model's underlying context window is larger—causing `llm_service` to trigger `_match_conventions_to_static` fallback.

I resolved this in `backend/app/prompts/review_prompt.py` by projecting recalled items before serialization:

```python
# backend/app/prompts/review_prompt.py (excerpt)
MAX_PROMPT_MEMORIES = 10
MAX_MEMORY_TEXT_CHARS = 320


def _compact_memories_for_prompt(recalled_memories: List[Dict[str, Any]]) -> List[Dict[str, Any]]:
    """Project recalled Hindsight items to compact fields so prompts stay within provider TPM budgets."""
    compact: List[Dict[str, Any]] = []
    for mem in recalled_memories[:MAX_PROMPT_MEMORIES]:
        text = str(mem.get("text") or "").strip()
        if len(text) > MAX_MEMORY_TEXT_CHARS:
            text = text[: MAX_MEMORY_TEXT_CHARS - 3].rstrip() + "..."
        compact.append(
            {
                "id": mem.get("id"),
                "type": mem.get("type") or "experience",
                "text": text,
            }
        )
    return compact
```

Keeping only `id`, `type`, and a 320-character `text` excerpt across at most 10 memories preserved review quality while keeping Mode B well below the `HTTP 413` threshold.

### 2. Unchecked LLM Provenance Labels

In `payments_missing_validation.py`, even with zero Ruff/Bandit findings (`is_static_verified: false`), the LLM tagged Mode A's validation finding as `source_type: "static_analysis"` and Mode B's findings as `"hybrid"`. `_normalize_finding()` strips `"team_memory"` when `use_memory=False`, but still does not cross-check `"static_analysis"` against `is_static_verified`. Enforcing that check remains open.

### 3. Virtualenv Shebangs and Windows Bandit Cache Locks

In `code_analyzer.py`, invoking `bandit.exe` broke whenever a virtualenv moved directories because pip wrappers embed absolute paths. Switching to `[sys.executable, "-m", "bandit"]` exposed a second Windows issue: Bandit's `stevedore` loader stalled writing entry-point caches under `%LOCALAPPDATA%`. Resolving tools via `importlib.util.find_spec()` and pointing `LOCALAPPDATA` and `XDG_CACHE_HOME` at each scan's `tmp_dir` fixed both.

### 4. Over-Broad Conflict Detection

In `convention_service.py`, `_detect_rule_contradiction()` compares active rules using opposing directives (`OPPOSING_PAIRS`). Early versions flagged unrelated rules sharing one common word like `"api"`. Filtering `STOP_DIRECTIVE_WORDS` and requiring at least two domain tokens (`len(overlap) < 2`) cut false positives while keeping human confirmation mandatory before superseding rules.

## How Hindsight Powers Workspace Memory

Guided by the [Hindsight documentation](https://hindsight.vectorize.io/), `HindsightService` wires four core SDK operations to strict PostgreSQL boundaries:

- **Workspace Bank Isolation (`acreate_bank`)**: Every workspace provisions `codemind-ws-<workspace_id.hex[:16]>` with `enable_observations=True`, skepticism/literalism tuned (`4`/`4`), and custom `retain_mission` and `reflect_mission` prompts.
- **Human-Controlled Retention (`aretain`)**: Generated AI findings are never retained automatically. `aretain()` runs only when an engineer submits explicit feedback (`accepted`, `corrected`, or `rejected` with reason), when a convention is created/updated, or when a `Team Lead`/`Admin` records a manual entry (`POST /api/memory/retain`).
- **Context Retrieval (`arecall`)**: Queries run with `budget="mid"` and `max_tokens=1800` during memory-enabled reviews, Mode B replays, and Memory Explorer lookups.
- **Pattern Synthesis (`areflect`) and Browsing (`alist_memories`)**: Power `/api/memory/reflect`, `/api/memory/insights`, and `/api/memory/list` for `Team Lead` and `Admin` synthesis of recurring engineering patterns, explicitly separated from factual PostgreSQL audit logs.

A policy check in `backend/app/services/memory_policy.py` prevents developer feedback from weakening security checks:

```python
# backend/app/services/memory_policy.py (excerpt)
def can_rejection_override_static_security(
    is_static_verified: bool,
    category: str,
    severity: str,
) -> bool:
    """
    A developer rejection preserves the reason, but must not automatically invalidate
    an objectively confirmed static-analysis security vulnerability (high/critical).
    """
    if is_static_verified and category == "security" and severity in ("critical", "high"):
        return False
    return True
```

Before calling `aretain()`, `build_retain_payload()` runs `redact_secrets()` to strip keys and credentials, while `HindsightService` logs every bank creation, retain, recall, and reflect call in `memory_events`. When Hindsight is unavailable, the pipeline falls back cleanly to Ruff and Bandit without inventing memory hits. Four-role RBAC across FastAPI and React lets `Developer` accounts run reviews, trigger replays, and submit feedback while restricting convention governance, manual retention/reflection, and user management to `Team Lead` and `Admin` roles.

![Hindsight RETAIN and RECALL implementation in code and logs](screenshots/hindsight-retain-recall-code.png)
*Caption: Review submission context wired into the Hindsight recall and retain pipeline.*

![Memory Explorer stored memories and retain/recall status](screenshots/memory-explorer-retain-recall.png)
*Caption: Hindsight Memory Explorer displaying stored workspace memory units alongside logged RECALL, RETAIN, and BANK_CREATE events.*

## Lessons Learned

1. **Be explicit about what the baseline isolates.** Fixed inputs do not eliminate LLM sampling variance, and disabling both conventions and recalled memories tests a stateless baseline against full workspace context rather than recall alone.
2. **Match diff findings beyond exact titles.** Keying `_compute_replay_diff()` on titles splits reworded findings across `baseline_only` and `recommendations_added`; matching on `(file_name, line_number, category)` and similarity is the natural next step.
3. **Budget recalled memory below provider TPM caps.** Projecting Hindsight items down to `{id, type, text}` avoided `HTTP 413` quota failures on Groq without losing architectural signal.
4. **Enforce provenance and security boundaries in code.** Verify `is_static_verified` on `source_type` tags and block rejections from hiding `high` or `critical` static security findings.
5. **Gate retention behind human feedback and RBAC.** Separating generation from `aretain()`, redacting secrets, and logging calls in `memory_events` keeps workspace memory auditable and resilient.
