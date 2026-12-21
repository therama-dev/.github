# Vercel AI Code Review Org-Wide Action — Design

## Intent & Why
Extract the Vercel AI Gateway PR code review from `therama-dev/ott-ingest` into `therama-dev/.github` so any repository in the `therama-dev` organization can reuse it without duplicating the diff-fetching, prompt, retry, and PR-commenting logic, and without requiring a self-hosted runner.

## Goals, Non-Goals & Constraints
- **Goals:**
  - Composite action at `.github/actions/vercel-ai-review/action.yml` for step-level reuse.
  - Reusable workflow at `.github/workflows/reusable-vercel-ai-code-review.yml` (`workflow_call`) for one-line job-level reuse.
  - Preserve `ott-ingest` behavior: `model` (default `google/gemini-2.5-flash`), `reasoning_effort` (default `""`), `max_diff_chars` (default `60000`), diff truncation notice, 3x retry on HTTP 429/503, `@` mention escaping, `<!-- vercel-ai-review -->` marker, and `gh pr comment`.
- **Constraints:**
  - Use `runs-on: ubuntu-latest` (matching `ott-ingest` commit `9b89ea8`, no self-hosted runner).
  - Require `VERCEL_AI_GATEWAY_API_KEY` and `GITHUB_TOKEN` (via `github-token` input in the composite action, `secrets` / `github.token` in the reusable workflow).
- **Non-Goals:**
  - Modifying `therama-dev/ott-ingest`.
  - Wiring up caller workflows in other repos unless separately requested.

## Approaches Considered
1. **Composite action + reusable workflow in `therama-dev/.github` (Chosen):** Standard org-wide home, supports both `uses: therama-dev/.github/.github/actions/vercel-ai-review@main` (step) and `uses: therama-dev/.github/.github/workflows/reusable-vercel-ai-code-review.yml@main` (job).
2. **Hosting in `therama-dev/therama.dev`:** Works, but couples org-wide CI tooling to a personal site repository.

## Architecture / Files
- `.github/actions/vercel-ai-review/action.yml`: Composite action accepting `vercel-ai-gateway-api-key` (required), `github-token` (default `${{ github.token }}`), `model`, `reasoning-effort`, `max-diff-chars`, `pr-number` (default `${{ github.event.pull_request.number }}`), and `repository` (default `${{ github.repository }}`).
- `.github/workflows/reusable-vercel-ai-code-review.yml`: `workflow_call` workflow with `runs-on: ubuntu-latest`, `timeout-minutes: 5`, `continue-on-error: true`, `permissions` (`contents: read`, `pull-requests: write`), calling `./.github/actions/vercel-ai-review` (or `therama-dev/.github/.github/actions/vercel-ai-review@main`). Note: in a reusable workflow, `uses: ./.github/actions/...` requires `actions/checkout` of `therama-dev/.github` or referencing `therama-dev/.github/.github/actions/vercel-ai-review@main` directly without checkout. Referencing `therama-dev/.github/.github/actions/vercel-ai-review@main` avoids an extra checkout step.
