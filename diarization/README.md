# 화자 분리 (Speaker Diarization) 브라우저 WASM 에셋

`index.html`의 **화자 분리** 토글을 켰을 때만 내려받는 에셋입니다. 최초 1회 내려받아 브라우저 IndexedDB(`tinyasr-live-cache`의 `diar:*` 키)에 따로 캐시합니다.

## 출처

- [k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) **v1.13.7** 공식 릴리스
  `sherpa-onnx-wasm-simd-v1.13.7-speaker-diarization.tar.bz2`
  (https://github.com/k2-fsa/sherpa-onnx/releases/download/v1.13.7/sherpa-onnx-wasm-simd-v1.13.7-speaker-diarization.tar.bz2)
- 아카이브 안의 파일을 수정하지 않고 그대로 올렸습니다.

| 파일 | 크기 | 설명 |
|---|---:|---|
| `sherpa-onnx-wasm-main-speaker-diarization.wasm` | 12,364,192 B | sherpa-onnx + onnxruntime WASM (SIMD, **단일 스레드** — SharedArrayBuffer/COOP/COEP 불필요) |
| `sherpa-onnx-wasm-main-speaker-diarization.data` | 45,587,685 B | Emscripten 파일 팩: `/embedding.onnx`(39,587,761 B) + `/segmentation.onnx`(5,992,913 B) |
| `sherpa-onnx-wasm-main-speaker-diarization.js` | 81,899 B | Emscripten 글루 (공식 빌드 그대로) |
| `sherpa-onnx-speaker-diarization.js` | 7,625 B | 공식 `createOfflineSpeakerDiarization` JS 래퍼 그대로 |

SHA-256:

```
d99e64e62f2d78652457bf45cb7608181fcd70efed47d3e9d23c862372305eb6  sherpa-onnx-wasm-main-speaker-diarization.wasm
59961f3445655861b8dbb9bcb5504bfb4ebd7ff08f734868d9642e302fee7088  sherpa-onnx-wasm-main-speaker-diarization.data
442e594c75c68b400419306ef0842b785d3edea32d12531ecb4b248134030c55  sherpa-onnx-wasm-main-speaker-diarization.js
7f1a37ea0c31e4352347f8e8945115a7ccffdf93b974c49c01878a8fa472e5bd  sherpa-onnx-speaker-diarization.js
```

## 팩 안의 모델

- `segmentation.onnx` — [pyannote/segmentation-3.0](https://huggingface.co/pyannote/segmentation-3.0) (MIT)
- `embedding.onnx` — `3dspeaker_speech_eres2net_base_sv_zh-cn_3dspeaker_16k.onnx` (3D-Speaker ERes2Net, Apache-2.0)

## 라이선스

- sherpa-onnx: Apache-2.0
- onnxruntime (WASM 안에 포함): MIT
- pyannote segmentation 3.0: MIT
- 3D-Speaker ERes2Net: Apache-2.0

## 동작 방식

1. `index.html`이 이 폴더의 4개 파일을 진행률과 함께 내려받아 IndexedDB(`diar:*`)에 저장합니다.
2. Web Worker에서 `Module.wasmBinary`·`Module.getPreloadedPackage`로 캐시 버퍼를 넘겨 WASM을 초기화하고, 16 kHz mono Float32 PCM을 `sd.process(samples)`로 한 번에 분석합니다.
3. 결과 구간(`{start, end, speaker}`)을 처음 말한 순서대로 `[화자 1]`, `[화자 2]`… 로 번호를 매기고, 기존 단어 타임스탬프와 **최대 겹침(overlap)** 으로 매칭해 문장 블록에 라벨을 붙입니다.
4. 화자 수는 `자동`(numClusters=-1, threshold 0.5) 또는 `2명/3명/4명`(numClusters=2/3/4) 중 선택합니다.

참고: 이 모델은 화자 구간을 찾은 뒤 클러스터링하므로, 강제 화자 수는 감지된 발화 구간 수보다 많을 수 없습니다. 처리 시간은 헤드리스 Chromium 기준 오디오 길이의 약 0.3~0.7배(38초 대화 → 26초)였고, 메모리를 많이 사용합니다.
