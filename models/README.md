# models/ — ONNX 모델 저장소 (gitignored)

## Purpose
ONNX Runtime이 로드하는 사전 훈련 모델 파일. 크기/라이선스 이유로 git 미포함.

## Required files (Sprint 2 시작 전 확정 + 다운로드)

| 모델 | 역할 | 후보 | 출처 | 크기 | 라이선스 |
|------|------|------|------|------|----------|
| `face_detector.onnx` | 얼굴 박스 | SCRFD-500m / YuNet | TBD | TBD | TBD |
| `landmark.onnx` | 눈·코·입 좌표 | PFLD / FaceMesh ONNX | TBD | TBD | TBD |
| `gaze.onnx` | 시선 벡터 | L2CS-Net / GazeML ONNX | TBD | TBD | TBD |
| `pose.onnx` | 17-keypoint pose | RTMPose-tiny / ViTPose-S | TBD | TBD | TBD |

## Gotchas
- `.gitignore`가 `models/*.onnx`, `models/*.pt`, `*.safetensors` 차단 — 절대 commit 금지 (large + 라이선스 + 가끔 proprietary)
- 모델 추가/교체 시 `ml/pipeline.py`의 input shape 가정도 함께 갱신
- 모델 라이선스가 redistribution 허용하면 별도 release/asset으로 배포 가능 (repo 외부)
- 모델 입력 전처리 (resize / normalize)는 `ml/models/<name>.py` 내부에 캡슐화 — `pipeline.py`는 raw frame만 넘김
