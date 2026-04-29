# viso

USB 웹캠 기반 비전 캡처 + 분석 데스크톱 툴.

## What it does
- 라이브뷰 (브라우저 `getUserMedia`, 0지연)
- 동영상 녹화 (`MediaRecorder` → WebM, 클라이언트 저장)
- 사진 촬영 (`<canvas>` → PNG)
- 실시간 ONNX 추론: 얼굴 / 눈·코·입 랜드마크 / 시선 / 관절 각도

## Stack
- Frontend: React + Vite + TypeScript
- Backend: Python + FastAPI + WebSocket
- ML: ONNX Runtime (Python) — `models/*.onnx`
- 통신: WebSocket (JPEG bytes ↔ JSON results)

## Architecture
@docs/ARCHITECTURE.md
@docs/file-map.md

## Modules
- @frontend/README.md — React 라이브뷰 / 녹화 / 촬영
- @backend/README.md — FastAPI WebSocket 게이트웨이
- @ml/README.md — ONNX 추론 워커
- @models/README.md — 모델 파일 저장소 (gitignored)

## Quick commands
- Frontend dev: `cd frontend && npm run dev`
- Backend dev: `cd backend && uv run uvicorn main:app --reload`
- ML test: `cd ml && uv run pytest -q`
- Lint all: `cd frontend && npm run lint && cd .. && uv run ruff check backend ml`

## Rules
- `.claude/rules/project-workflow.md` — branch / commit / gates / privacy
- 글로벌 룰 자동 로드: `~/.claude/rules/`

## Handoff
세션 종료 시 `docs/HANDOFF.md` 갱신. 포맷: `~/.claude/rules/workflow/handoff-format.md`.

## Memory
프로젝트-로컬: `.claude/memory/MEMORY.md` (git-tracked, 크로스-PC).
