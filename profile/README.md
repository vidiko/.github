<!-- markdownlint-disable MD013 MD033 MD041 -->
<div align="center">

<picture>
  <source media="(max-width: 540px)" srcset="vidiko-phone.png">
  <img src="vidiko-wide.png" alt="Vidiko: video quality and processing" width="100%">
</picture>

Vidiko builds tools to measure video quality and improve encodes, for people who tune encoders or run video pipelines.

[![VMAFx release](https://img.shields.io/github/v/release/vidiko/vmafx?include_prereleases&style=for-the-badge&labelColor=111a35&label=VMAFx)](https://github.com/vidiko/vmafx/releases)
[![VMAFx checks](https://github.com/vidiko/vmafx/actions/workflows/tests-and-quality-gates.yml/badge.svg)](https://github.com/vidiko/vmafx/actions/workflows/tests-and-quality-gates.yml)
[![Profile licence](https://img.shields.io/badge/profile-EUPL--1.2-3b82f6)](https://github.com/vidiko/.github/blob/main/LICENSE)

[VMAFx docs](https://vmafx.dev/) ·
[Releases](https://github.com/vidiko/vmafx/releases) ·
[VMAFx source](https://github.com/vidiko/vmafx) ·
[Discord](https://discord.gg/xrNmh56vb7)

</div>

**Status:** VMAFx, Pelorus and ffmpeg-patches have releases you can use today.
The Homebrew tap also provides VMAFx for macOS and Linux.

## Start here

- Measure perceptual video quality on CPU or GPU:
  [VMAFx documentation](https://vmafx.dev/)
- Prepare frames with Vulkan filters before a hardware encoder:
  [Pelorus](https://github.com/vidiko/pelorus)
- Download a release to compare an encode with its source:
  [VMAFx releases](https://github.com/vidiko/vmafx/releases)

## Projects

- [**VMAFx**](https://github.com/vidiko/vmafx) ([docs](https://vmafx.dev/)) · *released*<br>
  Perceptual video quality scores on CPU and GPU (CUDA, SYCL, HIP, Metal), with GPU results checked against the CPU scores; fork of [Netflix/vmaf](https://github.com/Netflix/vmaf).

- [**Pelorus**](https://github.com/vidiko/pelorus) ([docs](https://vidiko.github.io/pelorus/)) · *released*<br>
  Vulkan compute filters that prepare frames on the GPU before a hardware encoder.

- [**ffmpeg-patches**](https://github.com/vidiko/ffmpeg-patches) ([docs](https://vidiko.github.io/ffmpeg-patches/)) · *released*<br>
  FFmpeg fixes shared by VMAFx and Pelorus; each patch records whether it was sent upstream.

- [**homebrew-tap**](https://github.com/vidiko/homebrew-tap) ([docs](https://vidiko.github.io/homebrew-tap/)) · *formula available*<br>
  Install VMAFx with `brew install vidiko/tap/vmafx`.

- [**torcul**](https://vidiko.github.io/torcul/) · *in development*<br>
  Video encode service, planned to choose settings by VMAFx score; today a command-line tool that selects tracks and remuxes.

- [**alveus**](https://vidiko.github.io/alveus/) · *design stage*<br>
  Media framework in Rust.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'ui-sans-serif, Segoe UI, Helvetica, Arial, sans-serif', 'fontSize': '15px', 'primaryColor': '#111a35', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#3b82f6', 'lineColor': '#3b82f6', 'edgeLabelBackground': '#111a35', 'tertiaryColor': '#0b1020'}}}%%
flowchart LR
  classDef input fill:#0b1020,stroke:#06b6d4,stroke-width:2px,color:#e2e8f0
  classDef step fill:#111a35,stroke:#3b82f6,stroke-width:2px,color:#e2e8f0
  classDef decide fill:#111a35,stroke:#8b5cf6,stroke-width:2px,color:#e2e8f0

  source["Source"]:::input
  encode["Encode"]:::input
  vmafx["VMAFx<br/>CPU and GPU quality"]:::decide
  scores["Scores"]:::input
  torcul["torcul<br/>encode service"]:::step
  pelorus["Pelorus<br/>Vulkan GPU filters"]:::step
  encoder["Encoder"]:::input
  patches["ffmpeg-patches"]:::step
  ffmpeg["FFmpeg"]:::input

  source --> vmafx
  encode --> vmafx
  vmafx --> scores
  torcul -.->|"planned to use"| vmafx
  pelorus -->|"filters frames before"| encoder
  patches -->|"fixes for"| ffmpeg
```

## Names

- **Vidiko** (*vih-DEE-koh*, /vɪˈdiː.koʊ/): from Latin *videre*, to see, with
  the ending *-iko* for a craft: the craft of seeing. The organisation is the
  successor of VMAFx.
- **Pelorus** (*pih-LOR-us*, /pɪˈlɔːrəs/): the word for a ship's instrument that
  takes bearings on distant objects, reportedly after the name of Hannibal's
  pilot.
- **torcul** (*TOR-kul*): from Latin *torcular*, a wine or oil press.
- **alveus** (*AL-vee-us*): from Latin *alveus*, a hollow or trough.

## Contribute

To report a difference in [VMAFx](https://github.com/vidiko/vmafx/issues),
give the version, command, CPU or GPU backend, and expected and observed
scores. Add a short redistributable sample so others can reproduce it.

## Support and licence

Ask questions on [Discord](https://discord.gg/xrNmh56vb7). Each project
documents its own licence and upstream credits.

[![Standards: HISS adopted](https://img.shields.io/badge/standards-HISS_adopted-06b6d4?style=for-the-badge&labelColor=111a35)](https://github.com/vidiko/.github/blob/main/AGENTS.md)
