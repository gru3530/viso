---
session: 2026-04-30
status: handed-off
context_usage_pct_approx: 45
open_prs: []
next_sprint: frontend MVP — 라이브뷰 + 녹화 + 사진 촬영 (ML 통합 전)
related_features:
  - frontend
  - scaffold
---

# HANDOFF — viso initial scaffold

## Just completed
- Project name decided: **viso** (Italian for "face") — chose over `vidi` after Gemini consult highlighted vidi's search/collision risk
- Project scaffolded at `D:\Claude\viso/` with 5-artifact navigation (CLAUDE.md, ARCHITECTURE.md, file-map.md, HANDOFF.md, per-module READMEs)
- `git init` (main branch), no commits yet
- `.claude/` via `/new-project` skill, then customized:
  - `.claude/rules/project-workflow.md` — viso-specific gates + public-repo privacy rules
  - `.claude/settings.json` — default (no project-specific hooks yet)
- `.gitignore` strengthened for webcam/ML privacy:
  - Blanket bans: `models/*.onnx`, `*.webm`, `*.mp4`, `*.png`/`*.jpg`
  - Carve-outs: `frontend/public/`, `docs/` (legitimate UI/doc assets allowed)
- 5 architectural invariants documented in `docs/ARCHITECTURE.md`:
  1. Browser owns camera (Python never opens USB webcam)
  2. Recording is browser-only (WebM never transits server)
  3. ML frame queue drops oldest (latency > completeness)
  4. Overlay sync is best-effort (timestamp-based)
  5. Model files outside git
- Per-module READMEs (`frontend/`, `backend/`, `ml/`, `models/`) — uniform Purpose / Public surface / Gotchas structure per `harness/architecture-map.md`

### Side work (dotfiles, same session)
- `~/.claude/skills/gemini/bin/gemini-call.sh` rewritten: per-project keys → shared 4-slot pool (`GEMINI_API_KEY_FALLBACK[1-4]`) with per-slot mutex + 24h quota cooldown
- `~/.claude/rules/harness/gemini-mutex.md` updated for pool model
- `~/.claude/docs/gemini-mutex.md` updated with reference impl + migration notes
- `~/.claude/skills/gemini/SKILL.md` updated for pool-based output envelope (`SLOT=N` line added)
- `~/.claude/skills/council/SKILL.md` updated to v1.2.0:
  - Step 2.A simplified (no per-project key isolation needed with pool)
  - Step 3.5 added: **Red-Gate** Pre-mortem adversarial check (Gemini-suggested design, JSON-gated, single-shot, no entropy ping-pong)
  - Caps + Anti-patterns updated for Red-Gate

## Next-session plan (sprint contract)

### Goal
Frontend MVP — 웹캠 라이브뷰 + WebM 녹화 + PNG 사진 촬영. ML 통합은 Sprint 2.

### Deliverables
- `frontend/package.json` — Vite + React + TypeScript 셋업
- `frontend/src/components/LiveView.tsx` — `<video>` + getUserMedia
- `frontend/src/components/Recorder.tsx` — MediaRecorder → WebM 다운로드
- `frontend/src/components/SnapButton.tsx` — `<canvas>` → PNG 다운로드
- `frontend/src/App.tsx` — 위 3개 컴포넌트 조합
- 디바이스 선택 UI (다중 웹캠 지원, `enumerateDevices`)
- 로컬 `npm run dev`에서 위 모든 기능 사용자 dogfooding 통과

### Done when
- `cd frontend && npm run lint` 통과 (ESLint + TS)
- `cd frontend && npm run typecheck` 통과
- 사용자가 라이브뷰 + 녹화 + 촬영 + 디바이스 전환 모두 수동 확인
- HANDOFF 갱신 + 첫 commit

### Verification
- deterministic: `cd frontend && npm run lint && npm run typecheck && npm run build`
- visual: gstack browse `http://localhost:5173`, 라이브뷰 영역 + 버튼 3개 + 디바이스 selector 스크린샷
- judgment: 사용자 dogfooding (실제 웹캠으로 라이브뷰/녹화/촬영 확인)

## Open PRs
(없음 — repo 아직 push 전)

## Constraints for next session
- **GitHub repo는 아직 생성 전.** 다음 세션 시작 시 사용자 승인 받고 `gh repo create gru3530/viso --public --source=. --push` 실행 예정.
- `.gitignore`는 public repo 가정으로 강화됨 — 모든 이미지·영상 blanket ignore. UI 자산은 `frontend/public/` 또는 `docs/` 아래에 두면 자동 carve-out.
- ML 통합은 Sprint 2 — 이번 Sprint는 frontend-only.
- ONNX 모델은 Sprint 2 시작 시 `models/README.md`에 다운로드 출처 결정 필요 (face_detector / landmark / gaze / pose 각 1개씩).

## Key reference files (next session 진입 시 우선 읽기)
- `D:\Claude\viso\CLAUDE.md` — entry, navigation
- `D:\Claude\viso\docs\ARCHITECTURE.md` — codemap + 5 invariants (위반 금지)
- `D:\Claude\viso\.claude\rules\project-workflow.md` — gates + privacy
- `D:\Claude\viso\.gitignore` — 절대 commit 금지 패턴
- `D:\Claude\viso\frontend\README.md` — Sprint 1 module 가이드
