# Cloud Agent Starter Skill (Minimal)

## Purpose
Give Cloud agents a fast, practical runbook to get this repo running and testable with minimal guessing.

## When to use
- A new Cloud agent starts work in this repo.
- You need to quickly discover how to run services and tests.
- You need a default workflow for login/auth, feature flags, and smoke testing.

---

## 1) First 5 minutes: environment bootstrap

Run these commands in order:

1. Confirm location and branch:
   - `pwd`
   - `git branch --show-current`
   - `git status -sb`
2. Discover runnable entry points:
   - `ls -la`
   - `rg -n "scripts|start|dev|test|build" package.json pyproject.toml Makefile docker-compose*.yml .env*`
   - `rg -n "PORT|DATABASE_URL|REDIS|API_KEY|FEATURE_|FLAG_" .env* README* docs/**`
3. Install dependencies by detected stack:
   - Node: `npm install` (or `pnpm install` / `yarn install`)
   - Python: `pip install -r requirements.txt` (or `pip install -e .`)
   - Containerized: `docker compose up -d` for required infra

If no app entry point is found, stop guessing and record that gap in this skill under "Known gaps".

---

## 2) Auth/login setup (agent-safe defaults)

Use this order of operations:

1. Check if auth can be bypassed in local/dev mode:
   - Search for env toggles: `AUTH_DISABLED`, `SKIP_LOGIN`, `MOCK_USER`, `DEV_LOGIN`
2. If bypass exists, set it in local env file (preferred for Cloud agents).
3. If bypass does not exist:
   - Use documented test credentials from `README`/`docs` only.
   - Never hardcode secrets in code.
   - If login requires external SSO unavailable in Cloud, document a blocked step and use API/unit tests for affected paths.

Definition of done for auth setup:
- Agent can open app (or call API) as an authenticated test user, or has a documented fallback path.

---

## 3) Feature flags and config toggles

### Standard workflow
1. Discover flags:
   - `rg -n "FEATURE_|FLAG_|isEnabled|getFeature|launchDarkly|unleash|flagr" src app server backend frontend`
2. Prefer env-based overrides in local/dev:
   - Example: `FEATURE_X=true`, `FLAG_NEW_CHECKOUT=1`
3. If remote flag service is required and unavailable:
   - Add local mock/stub config path (env or test fixture) and document it here.

### Required rule
- Every test workflow below must explicitly list which flags are ON/OFF.

---

## 4) Run and test workflows by codebase area

Use the area that matches changed files.

## Area A: Frontend/UI (`frontend/**`, `web/**`, `src/**/*.tsx|jsx`)

### Start
- Typical: `npm run dev` (or package-specific dev command)

### Smoke test
1. Load target page.
2. Verify auth state (logged in or bypass).
3. Verify key flag state.
4. Exercise changed UI path.
5. Capture evidence:
   - One short demo video for end-to-end path.
   - One screenshot of final expected UI state.

### Fast checks
- `npm run test -- <related test file>`
- `npm run lint` (scoped if possible)

---

## Area B: Backend/API (`backend/**`, `server/**`, `api/**`)

### Start
- Typical: `npm run dev:api` or `python -m <service>` or repo-specific command.

### Smoke test
1. Confirm service starts without crash.
2. Hit changed endpoint with `curl` or test client.
3. Validate auth behavior (required header/token or bypass path).
4. Validate flag-specific behavior (ON and OFF where relevant).

### Fast checks
- Run targeted unit/integration tests for touched module only.
- Example pattern:
  - JS: `npm test -- path/to/changed.spec.ts`
  - Python: `pytest path/to/test_file.py -q`

---

## Area C: Jobs/Workers/Cron (`worker/**`, `jobs/**`, `queue/**`)

### Start
- Launch worker with local queue/backend dependencies.

### Smoke test
1. Enqueue one known-safe test job.
2. Confirm job is consumed and finishes.
3. Validate side effects (DB row/status/log/event).
4. Re-run with relevant feature flag variant if applicable.

### Fast checks
- Run worker-specific test file(s) only.

---

## Area D: Shared libs/config (`shared/**`, `lib/**`, config files)

### Test workflow
1. Run the smallest affected test suite.
2. Run one downstream consumer test (frontend or backend) to catch integration breakage.
3. If config/env parsing changed, run startup smoke for at least one dependent service.

---

## 5) Minimal testing rubric before closing work

For non-trivial changes, include:
- At least one targeted automated test command that executed changed code path.
- At least one runtime smoke verification (UI flow or API call or job execution).
- Explicit note of auth mode used (real login vs bypass).
- Explicit note of feature flags used.

If any step is blocked by environment constraints, record:
- What was attempted.
- Exact blocking error.
- Best fallback validation done.

---

## 6) Known gaps (fill as you discover)

- No concrete app start command documented yet.
- No concrete test account/login method documented yet.
- No concrete feature flag source documented yet.

Replace these with real commands and examples once discovered.

---

## 7) How to update this skill (keep it short and current)

When you discover new runbook knowledge, update this file in the same PR if possible:

1. Add exact command(s), not vague advice.
2. Add location/context (which area, which service).
3. Add expected success signal (log line, HTTP status, UI element).
4. Remove or rewrite outdated steps.
5. Keep "Known gaps" honest; delete items only after adding verified replacements.

Update style rule:
- Prefer checklists and copy-paste commands over long prose.
