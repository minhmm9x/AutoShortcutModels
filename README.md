# AutoShortcutModels — Official Meta M2M-100 (CoreML)

Public distribution repository automatically synchronized from the private `minhmm9x/AutoShortcutProject` repository via GitHub Actions.

## Model & License
- **Upstream Model:** [`facebook/m2m100_418M`](https://huggingface.co/facebook/m2m100_418M) (Official Meta AI weights, converted directly without third-party weights)
- **License:** **MIT License** (Commercial use permitted)
- **Format:** Apple CoreML (`.mlpackage`, INT8 linear symmetric weight quantization) + SentencePiece BPE tokenizer JSON
- **Supported Languages:** 100 languages (direct multilingual translation without English pivoting)

## Direct Public Download URLs (No Token Required)

- **CoreML Bundle (`.zip`, ~581 MB):**
  `https://github.com/minhmm9x/AutoShortcutModels/releases/latest/download/m2m100_418m_coreml.zip`
- **Manifest Metadata (`Raw`):**
  `https://raw.githubusercontent.com/minhmm9x/AutoShortcutModels/main/manifest.json`
- **SHA-256 Checksum (`Raw`):**
  `https://raw.githubusercontent.com/minhmm9x/AutoShortcutModels/main/m2m100_418m_coreml.zip.sha256`

> Note: GitHub restricts regular Git tree / `raw.githubusercontent.com` blobs to `< 100 MB`. Therefore, the `~581 MB` CoreML `.zip` archive is published as a Public GitHub Release asset (`releases/latest/download/m2m100_418m_coreml.zip`), which supports unauthenticated direct HTTPS downloads up to 2 GB/file, while metadata (`manifest.json`, `model_config.json`, `.sha256`) is served via `raw.githubusercontent.com`.
