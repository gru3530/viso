# frontend/ — React 라이브뷰 클라이언트

## Purpose
USB 웹캠 라이브뷰 (0 지연), 녹화 (WebM), 사진 촬영 (PNG), ML 결과 오버레이.
카메라 소유권은 브라우저에 있음 — Python 백엔드는 프레임을 받기만 한다.

## Public surface
- `App.tsx` — 진입점, 컴포넌트 조합
- `components/LiveView.tsx` — `<video>` + `getUserMedia`
- `components/Recorder.tsx` — `MediaRecorder` → WebM 다운로드
- `components/SnapButton.tsx` — `<canvas>` → PNG 다운로드
- `components/MLOverlay.tsx` — WebSocket 클라이언트 + `<canvas>` overlay (Sprint 2)
- `components/DeviceSelector.tsx` — `enumerateDevices` 다중 웹캠 전환
- `lib/ws-client.ts` — WebSocket 추상화 (Sprint 2)

## Gotchas
- `<video>`와 `<canvas>` overlay는 z-index로 겹쳐야 함, video는 `transform: scaleX(-1)`로 mirror (사용자 직관)
- `MediaRecorder` codec은 브라우저 의존적 — Chrome은 `video/webm;codecs=vp9,opus` 권장
- `getUserMedia`는 https 또는 localhost에서만 — Vite dev server `localhost:5173` OK
- `requestAnimationFrame` 캡처 루프는 탭이 backgrounded되면 멈춤 → 의도된 동작
- 캡처 fps와 ML 응답 timestamp 어긋나면 overlay 떨림 → 클라이언트 측 EMA 스무싱 필요 (Sprint 2)
- `.gitignore`가 `*.png`/`*.jpg` 차단 — UI 자산은 `frontend/public/` 아래에만 두기 (carve-out)
