# AutoShortcutModels — Official Meta M2M-100 (CoreML & ONNX)

Public distribution repository automatically synchronized from the private `minhmm9x/AutoShortcutProject` repository via GitHub Actions.

## Model & License
- **Upstream Model:** [`facebook/m2m100_418M`](https://huggingface.co/facebook/m2m100_418M) (Official Meta AI weights, converted directly without third-party weights)
- **License:** **MIT License** (Commercial use permitted)
- **Apple Format:** Apple CoreML (`.mlpackage`, INT8 linear symmetric weight quantization) + SentencePiece BPE tokenizer JSON
- **Android Format:** ONNX Runtime (`.onnx`, INT8 dynamic quantization) + SentencePiece BPE tokenizer JSON
- **Supported Languages:** 100 languages (direct multilingual translation without English pivoting)

## Direct Public Download URLs (No Token Required)

- **Apple CoreML Bundle (`.zip`, ~581 MB):**
  `https://github.com/minhmm9x/AutoShortcutModels/releases/latest/download/m2m100_418m_coreml.zip`
- **Android ONNX Bundle (`.zip`):**
  `https://github.com/minhmm9x/AutoShortcutModels/releases/latest/download/m2m100_418m_onnx.zip`
- **Manifest Metadata (`Raw`):**
  `https://raw.githubusercontent.com/minhmm9x/AutoShortcutModels/main/manifest.json`
- **CoreML SHA-256 Checksum (`Raw`):**
  `https://raw.githubusercontent.com/minhmm9x/AutoShortcutModels/main/m2m100_418m_coreml.zip.sha256`
- **ONNX SHA-256 Checksum (`Raw`):**
  `https://raw.githubusercontent.com/minhmm9x/AutoShortcutModels/main/m2m100_418m_onnx.zip.sha256`

> Note: GitHub restricts regular Git tree / `raw.githubusercontent.com` blobs to `< 100 MB`. Therefore, both archives are published as Public GitHub Release assets (`releases/latest/download/...`), which support unauthenticated direct HTTPS downloads up to 2 GB/file, while metadata (`manifest.json`, `model_config.json`, `.sha256`) is served via `raw.githubusercontent.com`.
