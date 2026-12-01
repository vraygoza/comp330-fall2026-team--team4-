# Assignment 6 Security Verification Checklist

Repository: comp330-fall2026-team--team4-
Baseline Commit: 5314656 (main, 112 passing tests: 98 in tests/, 14 in spikes/inv-01-lookup-storage/)
Owner: Sohail Shaik (Quality & Review Lead)
Reviewer: Mazen Malas
Last Updated: 2026-11-30

---

## 1. Secrets & Credential Hygiene
- [x] No Hardcoded Secrets: Verified zero tokens or API keys in tracked files. .env.example uses placeholder values only (123456:REPLACE_ME).
- [x] CI Secret Scanning: Secret scanning and dependency checks run in .github/workflows/ci.yml on PRs and pushes to main.
- [x] Local Exclusion: Runtime SQLite files and .env files are excluded via .gitignore.

## 2. Input Validation & Data Isolation
- [x] Per-User SQLite Isolation: src/adapters/store.py scopes entries and totals by user_id (verified in tests/test_log_food.py and tests/test_store.py).
- [x] Parameterized SQL: src/adapters/store.py uses parameterized SQL bindings to prevent SQL injection.
- [x] Normalization & Safe Errors: src/core/food_lookup.py normalizes whitespace/case (tests/test_food_lookup.py, tests/test_parser.py); router.py, poll.py, and web.py return safe messages without logging PII (tests/test_router.py).
- [x] Duplicate Update Protection (T-30 / PR #104): Merged on main in PR #104 across src/adapters/store.py, src/bot/router.py, src/bot/web.py, src/core/ports.py, and src/core/use_cases.py. Repeated Telegram update_id deliveries are deduplicated and verified in tests/test_duplicate_updates.py and tests/test_log_food.py.

## 3. Dependency & Network Boundary
- [x] Bounded Offline Execution: Lookups use local src/core/sample_foods.json with zero external network calls.
- [x] External USDA FDC API Controls (Scoped Out): Live FDC API integration and outbound API key handling are excluded from this offline baseline release per ADR-0002; no external API keys are read or transmitted at runtime.
