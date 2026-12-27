# Tilawa v5 files

An unmodified copy of the files that [Tilawa](https://github.com/yazinsai/tilawa) (`@tilawa/core` 2.5.x)
downloads in the browser to follow Quran recitation, taken from https://tilawa.dev/v3/. It is served at
https://mohsingdp-ai.github.io/tilawa-v5-files/, to be passed to the library as `assetBase`.

- `models/`: the v3 full and lite trackers and the v5 word verifier
- `reference/`: the Quran reference
- `runtime/`: ONNX Runtime Web 1.30.0
- `manifest.json`: the path, size and sha256 of each file

**Files are immutable.** Apps cache them for good, so never change or remove one: a new version gets a new path.

## Licences

The models are MIT (`LICENSE`), and so is ONNX Runtime (`runtime/ort/1.30.0/LICENSE` and
`ThirdPartyNotices.txt`). The Quran text comes from the [Tanzil Project](https://tanzil.net) and keeps its own
terms. Credits and terms are in `NOTICE.md`.
