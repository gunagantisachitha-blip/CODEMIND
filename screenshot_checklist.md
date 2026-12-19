# Screenshot & Asset Capture Checklist

Capture genuine screenshots from your running local application (`http://localhost:5173`) and save them under `screenshots/` at the repository root so every Markdown image path in `article.md` resolves cleanly.

> **Privacy Reminder:** Before saving screenshots, ensure no API keys, `.env` values, passwords, or private email addresses you do not wish to publish are visible on screen.

---

## 1. Existing Architecture Diagram (Already Generated From Source)
* **File Path:** `docs/assets/codemind-architecture.svg` (also documented in `docs/architecture.md`)
* **Status:** Already created and referenced in `article.md`. Verify visually by opening it in VS Code or a browser.

---

## 2. Five Genuine Screenshots You Need to Capture

### Screenshot 1 — CodeMind AI Dashboard
* **Filename:** `screenshots/codemind-dashboard.png`
* **Where to Capture:** `http://localhost:5173/dashboard` (Desktop ~1440×900)
* **What to Show:** KPI cards (Total Reviews, Team Conventions, Accepted Feedback, Total Findings), Findings by Severity chart, Recurring Issue Categories, and Recent Reviews list.

### Screenshot 2 — Code Review SQL Injection Finding
* **Filename:** `screenshots/code-review-sql-injection.png`
* **Where to Capture:**
  1. Go to `http://localhost:5173/review`, paste a Python SQL string-concatenation snippet (such as the default `invoice_routes.py` sample), and click submit.
  2. Capture the resulting `/reviews/:reviewId` page.
* **What to Show:** Severity badge, `Static Analysis Verified` source badge, Ruff/Bandit static-analysis evidence (`S608` / `B608`), and the Suggested Fix code block.

### Screenshot 3 — Memory Replay Lab (Mode A vs Mode B Comparison)
* **Filename:** `screenshots/memory-replay-lab-comparison.png`
* **Where to Capture:** `http://localhost:5173/replay-lab` after running **Run Replay Comparison** on `payments_missing_validation.py` (within a workspace that has active conventions / recalled memories).
* **What to Show:** Diff summary KPIs (`Mode A Findings`, `Mode B Findings`, `Added by Memory`, `Memories Recalled`) plus the side-by-side Mode A vs Mode B cards showing the recalled convention/memory reference in Mode B.

### Screenshot 4 — Memory Explorer (Stored Memories + RETAIN / RECALL)
* **Filename:** `screenshots/memory-explorer-retain-recall.png`
* **Where to Capture:** `http://localhost:5173/memory-explorer` after running a **Recall** query (and optional **Retain** as Admin/Team Lead).
* **What to Show:** Recall results, **Stored Hindsight Memory Units**, and **PostgreSQL Memory Operation Log** showing `retain` / `recall` entries with `status: success`.

### Screenshot 5 — Hindsight RETAIN / RECALL Code & Execution Log
* **Filename:** `screenshots/hindsight-retain-recall-code.png`
* **Where to Capture:** Either:
  * An editor split showing `backend/app/services/hindsight_service.py` (`retain_experience` / `recall_memories`) alongside a terminal/log snippet of successful `POST /api/memory/recall` or `memory_events` DB rows (with zero API keys or secrets visible).
* **What to Show:** Authentic `aretain` / `arecall` SDK calls and logged Hindsight operation references (`memory_events`).

---

## Pre-Publish Verification Steps After Capturing
1. Confirm all 5 PNG files exist at `screenshots/*.png`.
2. Preview `article.md` in VS Code Markdown Preview (`Ctrl+Shift+V`) to confirm every image and link renders without broken paths.
3. Replace `[INSERT_ARTICLE_URL]` in `reddit_post.md` and `linkedin_post.md` with your live blog URL before posting.
