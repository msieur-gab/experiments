# Doc Scan: vendored files

Everything `doc-scan.html` needs, served from this folder. No CDN.

| Folder | What | Version | Licence |
|---|---|---|---|
| `scanic/` | page straightening, corner editor, ML runtime glue | scanic 1.7.1 | MIT |
| `scanic-ml/` | DocCornerNet corner detector + ONNX Runtime (WASM) | scanic-ml 0.2.0 | MIT |
| `tesseract/` | OCR library and worker | tesseract.js 7.0.0 | Apache-2.0 |
| `tesseract/core/` | OCR engine; the browser picks one of three builds | tesseract.js-core 7.0.0 | Apache-2.0 |
| `tesseract/lang/` | English, French, Spanish, German (`4.0.0_best_int`) | @tesseract.js-data | package MIT, data Apache-2.0 (tessdata) |

To update: copy the same files from the npm packages and change the versions here.
To add a language: put `xxx.traineddata.gz` in `tesseract/lang/` and an option in the language menu.
