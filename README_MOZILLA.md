# AutoShortcutModels — Official Mozilla Firefox Translations (CoreML & ONNX)

Per-language offline neural translation packs converted **directly from Mozilla's official Firefox Translations training artifacts** (`https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data`), without any third-party checkpoints or forks.

## Model & License
- **Upstream Project:** Mozilla Firefox Translations / Bergamot Marian Student Models (`student-finetuned/final.model.npz.best-chrf.npz` + official `.spm` SentencePiece Unigram vocabularies)
- **License:** **MPL-2.0** (Mozilla Public License 2.0)
- **Apple Format:** Apple CoreML (`.mlpackage`, INT8 linear symmetric per-channel quantization) + Unigram Tokenizer JSON (`moz_<lang>_coreml.zip`)
- **Android Format:** ONNX Runtime (`.onnx`, per-row INT8 symmetric embeddings + per-channel QInt8 dynamic MatMul quantization) + Unigram Tokenizer JSON (`moz_<lang>_onnx.zip`)
- **Supported Per-Language Packs:** `vi`, `ja`, `ko`, `zh`, `fr`, `de`, `es`, `ru`, `th` (English `en` serves as the built-in pivot hub; each pack bundles both `en-<lang>` and `<lang>-en` student models).

## Distribution Endpoints (Release Tag: `mozilla-translations`)
- **Manifest Metadata (`Raw`):**
  `https://raw.githubusercontent.com/minhmm9x/AutoShortcutModels/main/manifest_mozilla.json`
- **Per-Language Release Assets:**
  - Apple CoreML: `https://github.com/minhmm9x/AutoShortcutModels/releases/download/mozilla-translations/moz_<lang>_coreml.zip`
  - Android ONNX: `https://github.com/minhmm9x/AutoShortcutModels/releases/download/mozilla-translations/moz_<lang>_onnx.zip`

> Note: Meta M2M-100 continues to use `/releases/latest/`, while Mozilla Firefox Translations uses the dedicated `mozilla-translations` release tag so both engines coexist independently.
