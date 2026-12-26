<!--->
Copyright 2021-2026 Yucheng Liu. Under the AGPL 3.0 License.
AGPL 3.0 License: https://www.gnu.org/licenses/agpl-3.0.txt .
-->

# AIDesign-OpenToolChain

AIDesign open toolchain for image generation AI research.

# Logo

![README-Assets/Logo.png](README-Assets/OpenToolchain-Logo-Res-512.png)

The AIDesign-OpenToolChain logo in PNG format at 512 by 512 resolution.

Designed in honor of the [GNU project](https://www.gnu.org).

The lower-left to upper-right diagonal abstracts and approximates typical GAN model shapes.

# Application Collection Version

- Latest version: `3.0.1`

# Overview

- 🧭 **Toolchain design**: three re-organized tools cover the full image generation workflow.
- 🧪 **Pre-Modeling**: prepares enhanced, multi-scale, split, and augmented texture datasets.
- 🧠 **In-Modeling**: creates, trains, generates from, and exports GAN, DDPM, DiT, and FM models.
- 🧩 **Post-Modeling**: blends image fragments into final composite images.
- 🤝 **Shared goal**: help AI agents and human AI researchers train image generation models with less friction.
- 📚 **Documentation website**: [`docs/index.html`](docs/index.html) demonstrates the complete toolchain.
- 🖼️ **Website assets**: [`docs/docs-assets/`](docs/docs-assets/) holds the stylesheet, logo, and
  training result figures.

# Reorganized Toolchain

- 🧪 **[Pre-Modeling](https://github.com/liu-yucheng/AIDesign-Pre-Modeling)** · `aid-pre`
  - 🎯 **Role**: texture dataset preprocessing, feature engineering, and augmentation.
  - 🛠️ **Entry point**: `uv run aid-pre <command> ...`.
  - 📥 **Inputs**: large monolithic source images or folders.
  - ⚙️ **Workflow**: `uv run aid-pre texture-dataset` builds the dataset from one JSON configuration.
  - 🔍 **Features**:
    - Multi-scale integer area reduction and spread position sampling.
    - Contrast stretching, mean re-centering, and unsharp-mask enhancement.
    - Luminance, gradient, dark speck, and warmth quality filters.
    - Vein-rich stratified sampling and disjoint train, validation, and test blocks.
    - Dihedral augmentation with all eight symmetry variants for training fragments.
  - 📦 **Outputs**: ImageFolder split folders, preview sheets, `manifest.json`, and logs.
- 🧠 **[In-Modeling](https://github.com/liu-yucheng/AIDesign-In-Modeling)** · `aid-in`
  - 🎯 **Role**: model workspace creation, training, generation, and export.
  - 🛠️ **Entry point**: `uv run aid-in <gan|ddpm|dit|fm> <command> ...`.
  - 🏗️ **Model families**: GAN, DDPM, DiT, and FM with unified commands.
  - ♻️ **Pre-trained reuse**: copy shape-compatible weights from trained source models.
  - 🧮 **Memory planning**: estimate peak GPU, CPU, and SSD usage and plan offloading.
  - 📊 **Evaluation**: loss curves, comparison figures, metrics JSON, CSV, and histograms.
  - 🖼️ **Generation**: sample image grids with each model family sampler.
  - 📦 **Export**: TorchScript and ONNX models with previews and configuration copies.
- 🧩 **[Post-Modeling](https://github.com/liu-yucheng/AIDesign-Post-Modeling)** · `aid-post`
  - 🎯 **Role**: blend image fragments into final composite images.
  - 🛠️ **Entry point**: `uv run aid-post <command> ...`.
  - 🎛️ **Workflow**: `create`, `frags`, `project`, `start`, and `status`.
  - 🧱 **Features**:
    - Configurable fragment resolution, horizontal and vertical fragment counts.
    - Random fragment selection, duplicate avoidance, flipping, and rotation.
    - Linear or custom polynomial gradient blending.
    - Optional fragment grids and source-location records.
  - 📦 **Outputs**: blended JPEG images, optional grids and location files, and session logs.

# Workflow

- 🧪 **Stage 1 · Prepare**: build a split and augmented texture dataset with `aid-pre`.
- 🧠 **Stage 2 · Train**: create a model workspace, select dataset and model, configure pre-trained reuse, and run
  `aid-in <family> train`.
- 📈 **Stage 3 · Review**: inspect losses, evaluation images, metrics, and generated grids.
- 📦 **Stage 4 · Export or generate**: export TorchScript and ONNX models or generate new image grids.
- 🧩 **Stage 5 · Compose**: blend fragments into final images with `aid-post`.

# Audiences

- 🤖 **AI agents**
  - ⌨️ Use stable CLI entry points with explicit commands and status files.
  - 📄 Inspect JSON configurations, manifests, plans, logs, and metrics for verification.
  - ♻️ Reuse pre-trained weights to fit larger models into limited training time.
  - 🧾 Capture tool versions, seeds, outputs, and durations as run evidence.
- 🧑‍🔬 **Human AI researchers**
  - 🧭 Follow clear stage boundaries from dataset to trained model to blended output.
  - 🔬 Compare GAN, DDPM, DiT, and FM models through shared commands and metrics.
  - 🖼️ Review preview sheets, generated samples, and evaluation figures quickly.
  - 🔁 Repeat experiments with explicit configuration files and optional manual seeds.
  - 📤 Move exported models into other software products with ONNX and TorchScript.

# Documentation Website

- 🏠 **[Overview](docs/index.html)**: toolchain map, audiences, pipeline, and proof point.
- 🔄 **[Workflow](docs/workflow.html)**: stage inputs, outputs, handoff contracts, and command recipe.
- 🧪 **[Pre-Modeling](docs/pre-modeling.html)**: dataset capabilities, outputs, and agent benefits.
- 🧠 **[In-Modeling](docs/in-modeling.html)**: model families, pre-trained reuse, offloading, and evaluation.
- 🧩 **[Post-Modeling](docs/post-modeling.html)**: blending commands, configuration, and outputs.

# Recorded Proof Point

- 📌 **Date**: 2026-12-26.
- 🧠 **Models**: six res-64 models fine-tuned from res-32 pre-trained weights across two datasets.
- ♻️ **Reuse coverage**:
  - DDPM: 11,259,708 parameters and 397 of 397 tensors reused per model.
  - DiT and FM: 11,742,000 parameters and 170 of 171 tensors reused per model.
- ⏱️ **Budget**:
  - y005 batch: 5 epochs per model and 2h21m total training time against a 3h30m budget.
  - d188 batch: 6 epochs per model and 2h50m total training time against a 3h30m budget.
- 📉 **Outcome**: validation loss decreased for all six fine-tuned models.

# Quick Start

```text
cd Pre-Modeling
uv sync
uv run aid-pre help

cd ../In-Modeling
uv sync
uv run aid-in help

cd ../Post-Modeling
uv sync
uv run aid-post help
```

# Miscellaneous

## Versions

### Versioning

```text
The versioning of this application collection is based on Semantic Versioning.
You can see the complete Semantic Versioning specification from
  https://semver.org/.
Basically, the version name of this application collection is in the form of:
  x.y.z
  Where x, y, and z are integers that are greater than or equal to 0.
  Where x, y, and z are separated by dots.
  x stands for the major version and indicates non-compatible major changes to
    the application collection.
  y stands for the minor version and indicates forward compatible minor
    changes to the application collection.
  z stands for the patch version and indicates bug fixes and patches to the
    application collection.
```

### Version Tags

```text
The version tags of this repository has the form of a letter "v" followed by a
  semantic version.
Given a semantic version:
  $x.$y.$z
  Where $x, $y, and $z are the semantic major, minor, and patch versions.
The corresponding version tag would be:
  v$x.$y.$z
The version tags are on the main branch.
```

## Copyright

### Textual and Code Contents

```text
Copyright (C) 2021-2026 Yucheng Liu. Under the AGPL 3.0 License.
AGPL 3.0 License: https://www.gnu.org/licenses/agpl-3.0.txt .
```

- [The AGPL 3.0 License.](./LICENSE)

### Non-textual or Non-code Contents

```text
Copyright (C) 2021-2026 Yucheng Liu. Under the CC-BY-SA 4.0 License.
CC-BY-SA 4.0 License: https://creativecommons.org/licenses/by-sa/4.0/legalcode.txt .
```

- [The CC-BY-SA 4.0 License.](./license-2)
