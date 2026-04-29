# viso — Project Workflow

Always loaded for this project. Branch / commit / gate / privacy rules.

## Branch
- Default branch: `main`
- Feature branches: `feature/<short-name>` from `main`
- 1 feature = 1 branch = 1 PR. No direct commits to `main`.

## Commit / Language / PR
→ Inherit from global:
  - `~/.claude/rules/workflow/commit-style/index.md`
  - `~/.claude/rules/workflow/pr-review.md`
  - `~/.claude/rules/workflow/korean-triggers.md`

## Project-specific gates (pre-commit per module)
- frontend: `cd frontend && npm run lint && npm run typecheck`
- backend:  `cd backend && uv run ruff check . && uv run pyright`
- ml:       `cd ml && uv run ruff check . && uv run pytest -q`

All gates must pass before commit. CI mirrors these.

## Visibility — PUBLIC REPO PRECAUTIONS
- GitHub: `gru3530/viso` (public)
- **NEVER commit**: webcam captures, recordings, ML model weights, real face images.
- `.gitignore` enforces blanket bans on `models/*.onnx`, `*.webm`, `*.mp4`, `*.png`/`*.jpg` (with carve-outs for `frontend/public/` and `docs/` UI assets).
- Test fixtures with real face data live in `tests/fixtures/captures/` (gitignored) — share via separate channel, never via repo.
- If a real capture accidentally lands in a commit, history rewrite is **banned** (per global `commit-style/anti-patterns.md`). Mitigation = treat as leaked, not retrievable.

## Architectural invariants (enforced via review)
See `docs/ARCHITECTURE.md` § Invariants. Violations require explicit ADR.
1. Browser owns the camera (Python never opens USB webcam).
2. Recording is browser-only (WebM never transits server).
3. ML frame queue drops oldest (latency over completeness).
4. Overlay sync is best-effort (timestamp-based, no hard sync).
5. Model files outside git (`models/*.onnx` gitignored).

## Collaboration
- Solo dev (likay012@gmail.com)
- No human reviewer; PRs may auto-merge after CI green
- Gemini Code Assist auto-review if configured on the repo
