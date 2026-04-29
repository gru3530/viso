# backend/ — FastAPI WebSocket 게이트웨이

## Purpose
브라우저에서 보낸 JPEG 프레임을 받아 ML 워커로 dispatch, 결과를 다시 클라이언트로 push.
프레임 큐는 최신만 보존 (latency-focused).

## Public surface
- `main.py` — FastAPI 앱 + 미들웨어 + 라우트 등록
- `routes/ws.py` — `/ws` 엔드포인트 (binary inbound + text outbound 양방향)
- `services/ml_dispatcher.py` — `asyncio.Queue(maxsize=1)` 큐 + ML 워커 호출
- `models/frame.py` — Pydantic schema (timestamp + JPEG payload metadata)
- `models/result.py` — Pydantic schema (ML 결과 응답)

## Gotchas
- WebSocket binary frame은 1MB 제한 (FastAPI default) — JPEG q70 압축 후 전송, 640x480 기준 ~50KB라 여유
- 큐 정책: `asyncio.Queue(maxsize=1)` + 새 프레임 들어오면 `get_nowait` + `put_nowait`로 대체. 누적 X.
- ML 워커 실패 시 ws 채널 유지하고 에러 JSON push (재연결 책임 = 클라이언트)
- CORS: dev에서는 `http://localhost:5173` 허용 (Vite default)
- 프로덕션 가정 없음 — 단일 프로세스 + 단일 클라이언트 가정 (multi-tenant 아님)
- ONNX 추론은 same-process (별도 프로세스 X) — Python GIL은 ORT internal threading으로 우회
