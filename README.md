# StreamHarbor

Scripts and GitHub Actions workflows for preparing optional media-processing components. This repository contains the build tools for these components. The Windows desktop application source and installer are separate.

- `separator-model/` exports the BandIt v2 sound separation model to ONNX.
- `vieneu-pack/` builds and smoke-tests a local Vietnamese text-to-speech package.
- `.github/workflows/` contains manually triggered builds for both packages and a Vulkan-enabled Windows build of whisper.cpp.

The components are distributed under their respective terms. See [VieNeu package notices](vieneu-pack/THIRD-PARTY.txt) and the attribution packaged by the sound separation workflow.
