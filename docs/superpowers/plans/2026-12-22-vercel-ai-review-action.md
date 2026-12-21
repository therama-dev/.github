# Vercel AI Code Review Org-Wide Action Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create an org-wide composite action and reusable workflow in `therama-dev/.github` for Vercel AI Gateway PR code reviews on `ubuntu-latest`.

**Architecture:** Extract the `gh pr diff` → Vercel AI Gateway Python review → `gh pr comment` steps from `therama-dev/ott-ingest` into a composite action at `.github/actions/vercel-ai-review/action.yml`, and wrap it in a `workflow_call` reusable workflow at `.github/workflows/reusable-vercel-ai-code-review.yml` running on `ubuntu-latest`.

**Tech Stack:** GitHub Actions (composite action, `workflow_call`), GitHub CLI (`gh`), Python 3 standard library (`urllib`, `json`, `os`, `time`).

**Spec:** `docs/superpowers/specs/2026-12-22-vercel-ai-review-action-design.md`

## Global Constraints
- Target repository: `/Users/ramu/Documents/GitHub/.github` (`therama-dev/.github`).
- Runner for reusable workflow: `runs-on: ubuntu-latest` (no `self-hosted`).
- Preserve `ott-ingest` review behavior: default model `google/gemini-2.5-flash`, default `max_diff_chars` `60000`, optional `reasoning_effort`, 3x retry on HTTP 429/503, `@` zero-width-space escaping, `<!-- vercel-ai-review -->` HTML marker.
- Never hardcode secrets; require `vercel-ai-gateway-api-key` / `VERCEL_AI_GATEWAY_API_KEY`.

## Review Focus
- Empty `PR_NUMBER` (e.g. if someone calls the composite action outside a PR event without passing `pr-number`): fail clearly or require `pr-number` with default `${{ github.event.pull_request.number }}`.
- Empty diff (`diff.txt` has only whitespace): exit cleanly or fail loudly as in `ott-ingest` (`raise SystemExit("No changes to review")`).
- Unescaped `@` mentions in model output: verify `review.replace("@", "@\u200b")` is preserved.
- Diff truncation boundary: verify `diff.rfind("\n", 0, max_chars)` fallback when no newline exists before `max_chars`.
- Reusable workflow action reference: ensure `reusable-vercel-ai-code-review.yml` calls `therama-dev/.github/.github/actions/vercel-ai-review@main` so caller repos do not need an extra `actions/checkout`.

---

### Task 1: Create Composite Action `.github/actions/vercel-ai-review/action.yml`

**Files:**
- Create: `/Users/ramu/Documents/GitHub/.github/.github/actions/vercel-ai-review/action.yml`

**Interfaces:**
- Produces: Composite action with inputs:
  - `vercel-ai-gateway-api-key` (required: true)
  - `github-token` (required: false, default: `${{ github.token }}`)
  - `model` (required: false, default: `google/gemini-2.5-flash`)
  - `reasoning-effort` (required: false, default: `""`)
  - `max-diff-chars` (required: false, default: `"60000"`)
  - `pr-number` (required: false, default: `${{ github.event.pull_request.number }}`)
  - `repository` (required: false, default: `${{ github.repository }}`)

- [ ] **Step 1: Write `.github/actions/vercel-ai-review/action.yml`**
  - Define `name`, `description`, `inputs`, and `runs: using: "composite"` with three `shell: bash` steps:
    1. `Fetch pull request diff` (`gh pr diff "$PR_NUMBER" --repo "$REPO" > diff.txt`)
    2. `Review code using Vercel AI Gateway` (inline `python3` script matching `ott-ingest`'s `reusable-vercel-ai-code-review.yml` logic)
    3. `Publish review to pull request` (`gh pr comment "$PR_NUMBER" --repo "$REPO" --body-file review.md`)
  - Pass `GH_TOKEN`, `VERCEL_AI_GATEWAY_API_KEY`, `AI_MODEL`, `REASONING_EFFORT`, `MAX_DIFF_CHARS`, `PR_NUMBER`, `REPO` via `env:` on each step using `${{ inputs.* }}`.

- [ ] **Step 2: Validate YAML and embedded Python syntax**
  - Run: `python3 -c 'import yaml; d=yaml.safe_load(open("/Users/ramu/Documents/GitHub/.github/.github/actions/vercel-ai-review/action.yml")); assert d["runs"]["using"]=="composite"; print("YAML OK")'`
  - Expected: `YAML OK`

---

### Task 2: Create Reusable Workflow `.github/workflows/reusable-vercel-ai-code-review.yml`

**Files:**
- Create: `/Users/ramu/Documents/GitHub/.github/.github/workflows/reusable-vercel-ai-code-review.yml`

**Interfaces:**
- Consumes: `therama-dev/.github/.github/actions/vercel-ai-review@main`
- Produces: `workflow_call` workflow with inputs `model` (string, default `google/gemini-2.5-flash`), `reasoning_effort` (string, default `""`), `max_diff_chars` (number, default `60000`), and secret `VERCEL_AI_GATEWAY_API_KEY` (required: true).

- [ ] **Step 1: Write `.github/workflows/reusable-vercel-ai-code-review.yml`**
  - Set `on: workflow_call` inputs/secrets, `permissions: contents: read, pull-requests: write`.
  - Job `ai-review`: `runs-on: ubuntu-latest`, `timeout-minutes: 5`, `continue-on-error: true`.
  - Single step calling `uses: therama-dev/.github/.github/actions/vercel-ai-review@main` with `vercel-ai-gateway-api-key: ${{ secrets.VERCEL_AI_GATEWAY_API_KEY }}`, `github-token: ${{ github.token }}`, `model: ${{ inputs.model }}`, `reasoning-effort: ${{ inputs.reasoning_effort }}`, `max-diff-chars: ${{ inputs.max_diff_chars }}`.

- [ ] **Step 2: Validate YAML syntax**
  - Run: `python3 -c 'import yaml; d=yaml.safe_load(open("/Users/ramu/Documents/GitHub/.github/.github/workflows/reusable-vercel-ai-code-review.yml")); assert d["jobs"]["ai-review"]["runs-on"]=="ubuntu-latest"; print("YAML OK")'`
  - Expected: `YAML OK`

- [ ] **Step 3: Review git diff and commit in `therama-dev/.github`**
  - Run: `git -C /Users/ramu/Documents/GitHub/.github status`
  - Commit the new action, reusable workflow, spec, and plan (or leave uncommitted if user prefers—check before pushing).
