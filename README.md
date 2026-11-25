# Wonder ID

Free passport, visa and form photo maker by [wondermayank](https://wondermayank.in).
Live at https://passport.wondermayank.in

Everything runs in the browser. Photos are never uploaded anywhere.

## Deploy

1. Upload **everything in this folder** and keep the folder structure (`index.html`, `favicon.svg`, `lib/`, `models/`).
2. Serve it over http(s). Opening `index.html` by double-click will not work, because browsers block the AI models on `file://`.
   To test locally run `python3 -m http.server` in this folder and open http://localhost:8000.

## Files

| File | What it does |
| --- | --- |
| `index.html` | The whole app in one file: page, all CSS (clay design system, page styles, tour theme) and all JavaScript (app, tour, navigation) |
| `favicon.svg` | Logo |
| `lib/mediapipe/`, `lib/ort/`, `models/` | AI runtime and models (large files, kept separate) |

## Third-party software

| Component | Licence |
| --- | --- |
| Google MediaPipe Tasks Vision 0.10.21 (`lib/mediapipe/`, `models/face_landmarker.task`) | Apache-2.0 |
| ONNX Runtime Web (`lib/ort/`) | MIT |
| MODNet portrait matting, quantized ONNX (`models/modnet.onnx`) | Apache-2.0 |
| Inter font (Google Fonts) | SIL OFL |
