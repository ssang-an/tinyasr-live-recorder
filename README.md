# TinyASR 실시간 받아쓰기 (tinyasr-live-recorder)

브라우저 안에서만 동작하는 한국어 실시간 마이크 받아쓰기·회의록 도구입니다.
HTML 파일 하나(`index.html`)로 동작하며, 오디오는 기기 밖으로 나가지 않습니다.

## 사용

- GitHub Pages: https://ssang-an.github.io/tinyasr-live-recorder/
- https 주소라서 휴대폰·태블릿 브라우저에서도 마이크를 바로 쓸 수 있습니다.
- 최초 1회 TinyASR 엔진과 한국어 모델(약 40MB)을 내려받아 브라우저(IndexedDB)에 캐시합니다. 이후에는 오프라인에서도 열립니다.
- 회의록은 브라우저의 localStorage에만 저장됩니다.

## 로컬에서 열기

```bash
python3 -m http.server 8765
# 브라우저에서 http://localhost:8765/ 열기
```

## 엔진·모델

- [TinyASR (dkaraush/tinyasr)](https://github.com/dkaraush/tinyasr) — Apache-2.0
- 모델: TelegramMessenger/TinyASR (Hugging Face)
