# vendor/

Third-party files too large to self-host in the onlinequicktool.com repo, pinned by version
and served through jsDelivr (`https://cdn.jsdelivr.net/gh/anandjoshi91/cdn-assets@main/vendor/...`).
Smaller libraries live in the site repo under `src/assets/vendor/`.

| Path | Source | Licence | Used by |
|------|--------|---------|---------|
| `mediapipe-tasks-vision@1.3.0/wasm/` | npm `@mediapipe/tasks-vision` 1.3.0 | Apache-2.0 (`LICENSE`) | /remove-background/, /passport-photo/ |
| `mediapipe-models/selfie_multiclass_256x256.tflite` | storage.googleapis.com/mediapipe-models | Apache-2.0 (MediaPipe model card) | /remove-background/, /passport-photo/ |
| `tfjs@4.22.0/tf.min.js` | npm `@tensorflow/tfjs` 4.22.0 | Apache-2.0 | /image-to-chessboard/ |
| `pdfjs-dist@3.11.174/pdf.worker.min.js` | npm `pdfjs-dist` 3.11.174 | Apache-2.0 | /pdf-organizer/, /pdf-to-jpg/ |
| `mermaid@11.4.1/mermaid.min.js` | npm `mermaid` 11.4.1 | MIT | /markdown-previewer/ |
| `sql.js@1.8.0/sql-wasm.wasm` | npm `sql.js` 1.8.0 | MIT | /english-to-katakana/ |
| `qpdf-wasm@0.3.1/qpdf.wasm` | npm `@neslinesli93/qpdf-wasm` 0.3.1 (QPDF compiled to WASM) | QPDF: Apache-2.0 (`LICENSE-qpdf`); wrapper: ISC | /unlock-pdf/ |

Never overwrite a file in place: a new version gets a new folder, because jsDelivr caches `@main`.
