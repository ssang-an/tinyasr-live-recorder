# TinyASR 실시간 받아쓰기 (tinyasr-live-recorder)

브라우저 안에서만 동작하는 한국어 실시간 마이크 받아쓰기·회의록 도구입니다.
`index.html` 하나로 동작하며, 오디오는 기기 밖으로 나가지 않습니다.

## 사용

- GitHub Pages: https://ssang-an.github.io/tinyasr-live-recorder/
- https 주소라서 휴대폰·태블릿 브라우저에서도 마이크를 바로 쓸 수 있습니다.
- 최초 1회 TinyASR 엔진과 한국어 모델(약 40MB)을 내려받아 브라우저(IndexedDB)에 캐시합니다. 이후에는 오프라인에서도 열립니다.
- 회의록은 브라우저의 localStorage에만 저장됩니다.

## 기능

- **실시간 마이크 받아쓰기**: 시작·일시정지·종료, 문장 블록 타임스탬프.
- **오디오 파일 받아쓰기**: 파일 선택 또는 끌어다 놓기.
- **회의록 목록**: localStorage 저장, 검색, 제목 수정, 삭제, `.txt` / `.md` / 전체 복사.
- **🗣️ 화자 분리 (토글, 기본 OFF)**: 켰을 때만 아래 화자 분리 WASM·모델(약 55.4MB)을 최초 1회 내려받아 IndexedDB의 별도 캐시(`diar:*`)에 저장합니다.
  - 화자 수: `자동 / 2명(기본) / 3명 / 4명`.
  - 녹음 종료 직후 또는 오디오 파일 변환 완료 직후 16kHz PCM에 화자 분리를 실행하고, 기존 단어 타임스탬프와 최대 겹침(overlap)으로 매칭해 자막·복사·`.txt`/`.md` 내보내기에 `[화자 1]` / `[화자 2]` 라벨을 붙입니다.
  - 끄면 기존과 똑같이 동작하며 추가 모델을 내려받지 않습니다.
- **📚 용어 사전 · 사후 보정 (기본 ON, localStorage에 편집 저장)**:
  - 공개 표준 반도체 용어 76개, AX·AI·에이전트 용어 62개 프리셋(개별 토글)이 `참석자 · 키워드 힌트`와 함께 TinyASR 인식 힌트로 전달됩니다.
  - 사후 보정 치환 48쌍(예: `에이치비엠 → HBM`, `에이엑스 → AX`)이 받아쓴 글의 오인식 음차를 자동으로 바꿉니다. `원문 보기`로 보정 전 원문을 볼 수 있습니다.

## 로컬에서 열기

```bash
python3 -m http.server 8765
# 브라우저에서 http://localhost:8765/ 열기
```

## 엔진·모델

- [TinyASR (dkaraush/tinyasr)](https://github.com/dkaraush/tinyasr) — Apache-2.0
- 모델: TelegramMessenger/TinyASR (Hugging Face)
- 화자 분리: [k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) v1.13.7 공식 WASM 빌드 (`diarization/` 폴더, Apache-2.0) — pyannote segmentation 3.0 (MIT) + 3D-Speaker ERes2Net (Apache-2.0). 자세한 출처·체크섬은 `diarization/README.md`.
  - 단일 스레드 WASM이라 `SharedArrayBuffer`/COOP/COEP 없이 GitHub Pages에서 동작합니다.
  - 화자 분리는 메모리를 많이 쓰며, 헤드리스 Chromium 기준 처리 시간이 오디오 길이의 약 0.3~0.7배(38초 대화 → 26초)였습니다.
