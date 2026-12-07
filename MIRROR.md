# Mirror of microsoft/onnxruntime-swift-package-manager (ONNX Runtime 1.20.0)

This repository is an owned mirror of [microsoft/onnxruntime-swift-package-manager](https://github.com/microsoft/onnxruntime-swift-package-manager), MIT licensed (see `LICENSE`, Copyright (c) Microsoft Corporation). It exists for the Warmr macOS app, which pins ONNX Runtime 1.20.0.

## Origin

- Source: `microsoft/onnxruntime-swift-package-manager`, tag `1.20.0`, commit `12ce7374c86944e1f68f3a866d10105d8357f074` ("Add release_instructions.md. (#26)", 2024-11-27). Tag `1.20.0` here is that same commit, with its full history.
- Release `1.20.1` is the same source plus one commit that changes only `Package.swift` (binaryTarget url/checksum) and adds this file.

## Why

- Microsoft made its ONNX Runtime GitHub repositories private around 2026-11-17/18, so `microsoft/onnxruntime-swift-package-manager` returns HTTP 404 and fresh SwiftPM resolves fail.
- `https://download.onnxruntime.ai` (where upstream `Package.swift` downloads the pod archives) also stopped serving a valid TLS certificate (it presents a `*.azureedge.net` certificate), so the upstream binaries cannot be downloaded either.

## Binaries

The release zips were rebuilt from a SwiftPM artifact cache of the official 1.20.0 archives (the Mac's pinned cache `warmr-ci-pinned`, populated 2026-11-20 per directory timestamps, and used for Warmr's 3.0.0 builds; the original download is assumed to have come from `download.onnxruntime.ai`). The zip files are NOT byte-identical to Microsoft's, because they were re-zipped. The framework contents were cross-checked per file against an independent copy (TinyTrashLabs mirror release `1.20.1`, 44 of 44 file hashes identical).

Layout matches the official pod archive: `LICENSE`, `Headers/`, and the `.xcframework` at the zip root.

| Asset | zip sha256 / `swift package compute-checksum` |
| --- | --- |
| `pod-archive-onnxruntime-c-1.20.0.zip` | `eda20cf29ffb432563900ae5c8798d32661107b7b1ce74b4badf2471b967ecd1` |
| `pod-archive-onnxruntime-extensions-c-0.13.0.zip` | `3cc13d466ca7b352fbe19ffb3120d2d609130c1d2f522bfcbdb421bdb7f47d39` |

Official (now unreachable) checksums for reference: `onnxruntime-c-1.20.0` `50891a8aadd17d4811acb05ed151ba6c394129bb3ab14e843b0fc83a48d450ff`, `onnxruntime-extensions-c-0.13.0` `346522d1171d4c99cb0908fa8e4e9330a4a6aad39cd83ce36eb654437b33e6b5`.

Inner binary sha256 (onnxruntime-c 1.20.0):

| Slice | sha256 |
| --- | --- |
| `macos-arm64_x86_64/onnxruntime.framework/Versions/A/onnxruntime` | `bd65d939ef23429a4085a52cd4b9c56a7581528ee45f2db69b95a85e655fe4fd` |
| `ios-arm64/onnxruntime.framework/onnxruntime` | `ef321de13c7dd0075d38b82fbafb9a1e001b81cd11e4fb18229dedf8d7c64231` |
| `ios-arm64_x86_64-simulator/onnxruntime.framework/onnxruntime` | `f80750352a1207f58f459f711996a79bb107b34c3fa39988b67dc9b7d56aa1cc` |

## Usage

```swift
.package(url: "https://github.com/dylanpakd-cyber/onnxruntime-swift-package-manager", exact: "1.20.1")
```
Product `onnxruntime` (module `OnnxRuntimeBindings`).
