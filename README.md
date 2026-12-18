<!---
Copyright 2021-2026 Yucheng Liu. Under the AGPL 3.0 License.
AGPL 3.0 License: https://www.gnu.org/licenses/agpl-3.0.txt .
-->

# AIDesign-OpenToolChain

AIDesign open toolchain AI research application collection.

# Logo

![README-Assets/Logo.png](README-Assets/OpenToolchain-Logo-Res-512.png)

The AIDesign-OpenToolChain logo.

PNG format.
Resolution 512 by 512.

Designed in honor of the [GNU project](https://www.gnu.org).

The lower-left to upper-right diagonal is an abstraction and approximation of the typical GAN model shapes.

# Application Collection Version

- Latest version: `2.0.0`

# Introduction

## Languages

English: [English](#aidesign-opentoolchain-introduction)

Simplified Chinese: [简体中文](#aidesign开放工具链简介)

## AIDesign-OpenToolChain Introduction

AIDesign-OpenToolChain is a collection of [free software](https://www.gnu.org/philosophy/free-sw.html) AI research
applications.

Each application uses `uv` with Python 3.12 and has its own repository.

The primary functions of the collection are:

1. Preprocessing AI training datasets.
2. Creating, training, and tuning AI models.
3. Postprocessing AI training results.

The collection contains the following applications:

1. [AIDesign-Widgets](https://github.com/liu-yucheng/AIDesign-Widgets).
   This application preprocesses AI training datasets.
2. [AIDesign-GAN](https://github.com/liu-yucheng/AIDesign-GAN).
   This application creates, trains, and exports GAN models with a ResNet resize-convolution design and the Fair
   Predictive Alternating SGD training algorithm.
3. [AIDesign-Blend](https://github.com/liu-yucheng/AIDesign-Blend).
   This application postprocesses AI training results.

## AIDesign开放工具链简介

AIDesign开放工具链是一个用于AI研究的[自由软件](https://www.gnu.org/philosophy/free-sw.zh-cn.html)应用合集。

每个应用都使用 `uv` 和 Python 3.12，并且各自位于独立的仓库中。

这些应用有以下主要功能：

1. 预处理人工智能模型的训练集。
2. 创建、训练和调试人工智能模型。
3. 对人工智能训练结果进行后期处理。

目前，此工具链包含以下应用：

1. [AIDesign-Widgets](https://github.com/liu-yucheng/AIDesign-Widgets)。
   此应用可用于预处理人工智能模型的训练集。
2. [AIDesign-GAN](https://github.com/liu-yucheng/AIDesign-GAN)。
   此应用可用于创建、训练和导出人工智能模型。
   它使用 ResNet 调整尺寸卷积设计和公平预测型交替梯度下降训练算法。
3. [AIDesign-Blend](https://github.com/liu-yucheng/AIDesign-Blend)。
   此应用可用于对人工智能训练结果进行后期处理。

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
