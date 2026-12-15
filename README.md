# kk-asr-model

Kazakh speech recognition model for on-device use with [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx).

- Source: [akuzdeuov/whisper-base.kk](https://huggingface.co/akuzdeuov/whisper-base.kk)
  (revision `2f0727ca8a577b1a0d463114511ff6602fb703b6`), Whisper-base fine-tuned on ISSAI KSC2. Apache-2.0.
- Base model: OpenAI Whisper, MIT (see `LICENSE-whisper-MIT`).
- Changes: exported to ONNX, int8-quantized; the decoder graph adds a penalty for EOT and space at
  `offset == 0` so greedy decoding does not return empty text.
- `silero_vad.onnx` — Silero VAD v4 from the sherpa-onnx releases (MIT).

Files are in the releases; SHA-256 sums are in `manifest.json`.
