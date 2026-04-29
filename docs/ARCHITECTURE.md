# Architecture

## Why this exists
USB 웹캠 라이브뷰 + 녹화 + 사진 + 실시간 ML 분석을 한 데스크톱 툴에서. 핵심 설계 결정은 **카메라 소유권을 브라우저에 두는 것** — 이걸로 라이브뷰 지연을 0에 가깝게 만들고, ML은 별도 채널로 분리해 fps/지연을 따로 튜닝.

## High-level data flow

```
┌─────────────────────────────────────────────┐
│ Browser (React, frontend/)                  │
│                                             │
│  [USB Webcam] ─ getUserMedia ─→ <video>    │ ← 0지연 라이브뷰
│         │                                   │
│         ├─→ <canvas> 캡처 (5-10 fps)         │
│         │       │                           │
│         │       ▼ JPEG bytes                │
│         │   WebSocket client ───────────┐   │
│         │                                │   │
│         └─→ MediaRecorder → WebM 다운로드 │   │
│             (서버 경유 X, privacy)         │   │
└──────────────────────────────────────────┼───┘
                                           │
                                           ▼
┌─────────────────────────────────────────────┐
│ FastAPI WebSocket gateway (backend/)        │
│  - inbound: JPEG frames                     │
│  - frame queue (maxsize=1, drop oldest)     │
│  - dispatch to ML worker                    │
│  - outbound: JSON results                   │
└──────────────┬──────────────────────────────┘
               ▼
┌─────────────────────────────────────────────┐
│ ONNX Runtime worker (ml/)                   │
│  - JPEG decode (opencv)                     │
│  - 얼굴 검출 → 랜드마크 → 시선 → 포즈        │
│  - JSON 결과 (timestamp + 좌표/벡터/각도)    │
└─────────────────────────────────────────────┘
                                           │
                ┌──────────────────────────┘
                ▼ WebSocket result
┌─────────────────────────────────────────────┐
│ Browser overlay (frontend/MLOverlay.tsx)    │
│  - <canvas> 위에 박스/점/벡터 그림           │
│  - timestamp 기반 best-effort 동기화         │
└─────────────────────────────────────────────┘
```

## Modules

### `frontend/` — React (Vite + TypeScript)
- 라이브뷰: `<video>` 직출력, 추가 처리 없음 → 지연 0
- 캡처 루프: `requestAnimationFrame` → `<canvas>.drawImage(video)` → `canvas.toBlob('image/jpeg', 0.7)` → WebSocket
- 오버레이: 별도 `<canvas>` (z-index로 video 위), ML 결과 timestamp로 동기화
- 녹화: `MediaRecorder` API → Blob → 클라이언트 다운로드 (서버 X)
- 촬영: `<canvas>.toDataURL('image/png')` → 다운로드

### `backend/` — FastAPI WebSocket gateway
- `/ws` 엔드포인트: 양방향. binary inbound (JPEG), text outbound (JSON)
- 프레임 큐: `asyncio.Queue(maxsize=1)`. 새 프레임 도착 시 기존 drop.
- ML dispatcher: 큐에서 꺼내 `ml.pipeline.infer()` 호출, 결과를 ws로 push

### `ml/` — ONNX Runtime worker
- `pipeline.infer(jpeg_bytes) → dict`: 단일 진입점
- 모델 로딩: `models/*.onnx` (gitignored)
- 추론 체인: 얼굴 검출 → 랜드마크 → 시선 → 포즈 (직렬, 일부 병렬화 가능)
- 출력 schema: `{ts, face_box, landmarks, gaze, pose, joint_angles}`

### `models/` (gitignored)
- ONNX 모델 파일. `models/README.md`에 다운로드 출처 명시.

### `docs/`
- `ARCHITECTURE.md` (this file)
- `file-map.md` — file → 한 줄 purpose
- `HANDOFF.md` — 세션 핸드오프

## Invariants

1. **카메라 소유권 = 브라우저.** Python은 USB 웹캠에 직접 접근하지 않음. 라이브뷰 지연 0 보장.
2. **녹화는 브라우저-only.** WebM은 클라이언트 디스크에만, 서버 경유 X (privacy + bandwidth).
3. **ML 프레임 큐는 lossy (maxsize=1).** 최신 프레임 우선. 누적 큐 X — 시각적 lag 방지.
4. **ML 오버레이는 best-effort 동기화.** ~100-200ms 지연 발생 → timestamp로 표시, hard 동기 X.
5. **모델 파일은 git 외부.** `models/*.onnx` gitignored. 다운로드 절차는 `models/README.md`.

## Hard limits (current targets)

| 항목 | 목표 | 비고 |
|------|------|------|
| WebSocket frame rate | 10 fps | 30fps는 ML 큐 쌓임 위험 |
| Frame size | 640x480 JPEG q70 | ~50KB/frame, ~500KB/s |
| ML pipeline latency | <80 ms/frame | 얼굴+랜드마크+시선+포즈 합산 |
| 라이브뷰 지연 | 0 ms (브라우저 직출력) | 측정 불필요 |
| 오버레이 지연 | <250 ms | 캡처→ML→리턴 round-trip |

## Open questions / future ADRs
- WebRTC로 갈 때의 트리거 조건 (현재 WebSocket로 충분한가?)
- ONNX Runtime CPU vs GPU execution provider 전환 시점
- ML 결과 sidecar(JSON) 포맷 — 녹화 WebM과 timestamp 매칭하는 schema
- Multi-face 처리 (현재 single face 가정)
