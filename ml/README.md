# ml/ — ONNX Runtime 추론 워커

## Purpose
JPEG 프레임을 디코드해서 얼굴 검출 → 랜드마크 → 시선 → 포즈 파이프라인 실행.
백엔드 프로세스 안에서 함수 호출로 통신 (별도 프로세스 X).

## Public surface
- `pipeline.py` — `infer(jpeg_bytes: bytes) -> dict` 단일 진입점
- `models/face_detector.py` — 얼굴 박스 검출 (TBD: SCRFD or YuNet)
- `models/landmark.py` — 눈/코/입 좌표 (TBD: PFLD or FaceMesh ONNX)
- `models/gaze.py` — 시선 벡터 추정
- `models/pose.py` — 17-keypoint pose + 관절 각도 도출
- `utils/frame_decode.py` — opencv jpeg → numpy ndarray
- `utils/joint_angles.py` — pose 키포인트에서 관절 각도 계산

## Gotchas
- ONNX 모델 파일은 `../models/` 아래 (gitignored) — 첫 실행 전 별도 다운로드 필요. 출처는 `models/README.md`에 명시.
- ORT execution provider: CPU만 가정 (GPU는 Sprint 4+). 모델 input shape는 로딩 시 캐시.
- 얼굴 미검출 프레임은 downstream 스킵 — `{ts, no_face: true}` 리턴, 클라이언트가 처리.
- 추론 budget: ~80ms/frame. 초과하면 fps 자동 낮춤 정책 필요 (Sprint 3+).
- 단일 face 가정. multi-face는 future ADR.
- ML 결과 schema는 `backend/models/result.py`와 강결합 — 변경 시 양쪽 동시 갱신.
