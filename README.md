# Jabbersnap models

The speech-recognition models the Jabbersnap app downloads after it is
installed. Each release holds one version of one model as a single
`.tar.gz`, with its licence, its notice, and a `SHA256SUMS` file. The app
pins each archive's size and SHA-256 and checks every file inside it after
unpacking, so a release asset is never replaced in place: a new version of a
model is a new release.

The archives hold the upstream files unmodified, at the top level of the
archive (no enclosing folder).

## Releases

### `sherpa-onnx-nemotron-speech-streaming-en-0.6b-1120ms-int8-2026-04-25`

NVIDIA Nemotron Speech Streaming EN 0.6B, int8, at the 1.12 s streaming
setting, as published for sherpa-onnx.

- Files: `tokens.txt`, `joiner.int8.onnx`, `decoder.int8.onnx`,
  `encoder.int8.onnx` (662 MB unpacked).
- Source: the sherpa-onnx release archive
  `sherpa-onnx-nemotron-speech-streaming-en-0.6b-1120ms-int8-2026-04-25`
  (https://github.com/k2-fsa/sherpa-onnx/releases), byte-identical to its
  maintainer's mirror
  https://huggingface.co/csukuangfj2/sherpa-onnx-nemotron-speech-streaming-en-0.6b-1120ms-int8-2026-04-25
  at commit `b0b6bae3da99ea3d81b315ba018e951501850c2c`.
- Upstream model: https://huggingface.co/nvidia/nemotron-speech-streaming-en-0.6b
- Licence: NVIDIA Open Model License (`LICENSE.txt`). Notice (`NOTICE.txt`):
  "Licensed by NVIDIA Corporation under the NVIDIA Open Model License".

### `parakeet-tdt-0.6b-v3-coreml-7dd20fe`

NVIDIA Parakeet TDT 0.6B v3 converted to Core ML by FluidInference, for
Apple-silicon Macs.

- Files: the 23 files FluidAudio's v3 loader reads (`Preprocessor`,
  `Encoder`, `Decoder` and `JointDecisionv3` `.mlmodelc` bundles,
  `config.json`, `parakeet_vocab.json`, `parakeet_v3_vocab.json`; 483 MB
  unpacked).
- Source: https://huggingface.co/FluidInference/parakeet-tdt-0.6b-v3-coreml
  at commit `7dd20fe6b1797d35f5e3307e8b1732d9a178edfe`.
- Upstream model: https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3
- Licence: CC BY 4.0 (`LICENSE.txt`); attribution in `NOTICE.txt`.

## Checking a download

```bash
shasum -a 256 -c SHA256SUMS
```
