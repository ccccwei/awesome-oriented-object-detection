# Awesome Oriented Object Detection

旋转目标检测论文与中文阅读笔记，覆盖检测框架、角度编码、高斯表示、旋转特征、实时 DETR、点监督和语言引导。

A curated collection of oriented object detection papers, code, and Chinese reading notes.

**最近核实：2026-09-12** · **15 篇论文** · **3 篇摘要初筛笔记**

[阅读记录](TRACKING.md) · [笔记模板](templates/paper-note.md) · [贡献指南](CONTRIBUTING.md) · [更新记录](CHANGELOG.md)

## Table of Contents

- [DETR 与实时检测](#real-time-detr)
- [高斯表示与回归损失](#representation-loss)
- [角度编码](#angle-coding)
- [旋转特征与多尺度表示](#rotated-features)
- [旋转检测框架](#detectors)
- [点监督与标注效率](#point-supervision)
- [语言引导](#language-guidance)
- [数据集与工具](#resources)
- [收录说明](#about)
- [参考与致谢](#references)

## Paper List

每个主题内按年份倒序排列，一篇论文保留一个主条目。`paper` 为原始来源，`code` 为作者实现入口，`note` 为本仓库中文笔记。笔记会注明初筛、精读或复现阶段；当前尚未完成精读或复现。

<a id="real-time-detr"></a>

### DETR 与实时检测

| Year | Pub | Title | Links |
| --- | --- | --- | --- |
| 2026 | ECCV 已录用¹ | RiO-DETR: DETR for Real-time Oriented Object Detection | [paper](https://arxiv.org/abs/2603.09411) · [code: partial](https://github.com/RicePasteM/RiO-DETR) |
| 2026 | IEEE TGRS | Real-Time Oriented Object Detection Transformer in Remote Sensing Images | [paper](https://arxiv.org/abs/2603.15497) · [doi](https://doi.org/10.1109/TGRS.2026.3671683) · [code](https://github.com/wokaikaixinxin/O2-RT-DETR) · [note](docs/TGRS2026/oriented_object_detection/o2_rt_detr.md) |

<a id="representation-loss"></a>

### 高斯表示与回归损失

| Year | Pub | Title | Links |
| --- | --- | --- | --- |
| 2025 | CVPR | GauCho: Gaussian Distributions with Cholesky Decomposition for Oriented Object Detection | [paper](https://openaccess.thecvf.com/content/CVPR2025/html/Marques_GauCho_Gaussian_Distributions_with_Cholesky_Decomposition_for_Oriented_Object_Detection_CVPR_2025_paper.html) · [code](https://github.com/jhlmarques/GauCho) · [note](docs/CVPR2025/oriented_object_detection/gaucho.md) |
| 2021 | NeurIPS | Learning High-Precision Bounding Box for Rotated Object Detection via Kullback-Leibler Divergence | [paper](https://proceedings.nips.cc/paper_files/paper/2021/hash/98f13708210194c475687be6106a3b84-Abstract.html) · [code](https://github.com/yangxue0827/RotationDetection) |
| 2021 | ICML | Rethinking Rotated Object Detection with Gaussian Wasserstein Distance Loss | [paper](https://proceedings.mlr.press/v139/yang21l.html) · [code](https://github.com/yangxue0827/RotationDetection) · [note](docs/ICML2021/oriented_object_detection/gwd.md) |

<a id="angle-coding"></a>

### 角度编码

| Year | Pub | Title | Links |
| --- | --- | --- | --- |
| 2023 | CVPR | Phase-Shifting Coder: Predicting Accurate Orientation in Oriented Object Detection | [paper](https://openaccess.thecvf.com/content/CVPR2023/papers/Yu_Phase-Shifting_Coder_Predicting_Accurate_Orientation_in_Oriented_Object_Detection_CVPR_2023_paper.pdf) · [code](https://github.com/open-mmlab/mmrotate) |
| 2020 | ECCV | Arbitrary-Oriented Object Detection with Circular Smooth Label | [paper](https://www.ecva.net/papers/eccv_2020/papers_ECCV/html/666_ECCV_2020_paper.php) · [code](https://github.com/Thinklab-SJTU/CSL_RetinaNet_Tensorflow) |

<a id="rotated-features"></a>

### 旋转特征与多尺度表示

| Year | Pub | Title | Links |
| --- | --- | --- | --- |
| 2026 | arXiv 预印本 | FGAA-FPN: Foreground-Guided Angle-Aware Feature Pyramid Network for Oriented Object Detection | [paper](https://arxiv.org/abs/2602.10710) · code: 未核实 |
| 2023 | ICCV | Adaptive Rotated Convolution for Rotated Object Detection | [paper](https://arxiv.org/abs/2303.07820) · [code](https://github.com/LeapLabTHU/ARC) |
| 2021 | CVPR | ReDet: A Rotation-Equivariant Detector for Aerial Object Detection | [paper](https://openaccess.thecvf.com/content/CVPR2021/papers/Han_ReDet_A_Rotation-Equivariant_Detector_for_Aerial_Object_Detection_CVPR_2021_paper.pdf) · [code](https://github.com/csuhan/ReDet) |

<a id="detectors"></a>

### 旋转检测框架

| Year | Pub | Title | Links |
| --- | --- | --- | --- |
| 2021 | ICCV | Oriented R-CNN for Object Detection | [paper](https://openaccess.thecvf.com/content/ICCV2021/html/Xie_Oriented_R-CNN_for_Object_Detection_ICCV_2021_paper.html) · [code](https://github.com/jbwang1997/OBBDetection) |
| 2019 | CVPR | Learning RoI Transformer for Oriented Object Detection in Aerial Images | [paper](https://openaccess.thecvf.com/content_CVPR_2019/html/Ding_Learning_RoI_Transformer_for_Oriented_Object_Detection_in_Aerial_Images_CVPR_2019_paper.html) · [code](https://github.com/dingjiansw101/RoITransformer_DOTA) |

<a id="point-supervision"></a>

### 点监督与标注效率

| Year | Pub | Title | Links |
| --- | --- | --- | --- |
| 2026 | ICLR | Point2RBox-v3: Self-Bootstrapping from Point Annotations via Integrated Pseudo-Label Refinement and Utilization | [paper](https://arxiv.org/abs/2509.26281) · [proceedings](https://openreview.net/pdf?id=9vlS8PSGG7) · [code](https://github.com/VisionXLab/Point2RBox-v3) |
| 2025 | CVPR | Point2RBox-v2: Rethinking Point-supervised Oriented Object Detection with Spatial Layout Among Instances | [paper](https://openaccess.thecvf.com/content/CVPR2025/html/Yu_Point2RBox-v2_Rethinking_Point-supervised_Oriented_Object_Detection_with_Spatial_Layout_Among_CVPR_2025_paper.html) · [code](https://github.com/VisionXLab/point2rbox-v2) |

<a id="language-guidance"></a>

### 语言引导

| Year | Pub | Title | Links |
| --- | --- | --- | --- |
| 2025 | SOICT 已录用² | LOGOS: Language-guided Oriented Object Detection in Aerial Scenes | [paper](https://arxiv.org/abs/2607.08004) · code: 未核实 |

¹ **RiO-DETR**：ECCV 2026 录用依据为作者 arXiv 备注。当前代码只包含基础 RT-DETR-OBB 框架与部分权重，不包含论文特定技术改进，完整研究代码尚未公开。[作者说明](https://github.com/RicePasteM/RiO-DETR)

² **LOGOS**：arXiv 首发为 2026-07-09，作者备注写明 SOICT 2025 已录用，此处按录用年份归档；尚未独立核对会议论文集。[原文元数据](https://arxiv.org/abs/2607.08004)

**Point2RBox-v3** 首发于 2025，按 ICLR 2026 归档；**FGAA-FPN** 的投稿备注不作为录用证据。其他代码链接表示作者提供的入口，不代表本仓库已经跑通。

<a id="resources"></a>

## 数据集与工具

| 资源 | 用途 |
| --- | --- |
| [DOTA](https://captain-whu.github.io/DOTA/dataset.html) | 公开数据集、OBB 标注说明与评测入口 |
| [MMRotate](https://github.com/open-mmlab/mmrotate) | 旋转检测工具箱、算法实现与实验配置 |
| [RotationDetection](https://github.com/yangxue0827/RotationDetection) | GWD、KLD 等方法的作者代码入口 |

<a id="about"></a>

## 收录说明

- 这是精选起步清单，采用 Markdown 手动维护。新论文与已有论文的录用、代码更新一起核实；尚未配置自动抓取。
- 发表信息优先来自会议官网、论文集、arXiv 与作者仓库。预印本和仅由作者声明的录用会明确标注。
- 阅读与复现状态见 [TRACKING.md](TRACKING.md)；实验记录包含数据划分、Backbone、切图、输入尺寸、硬件、精度模式和计时边界。
- 新增论文或笔记请参考 [CONTRIBUTING.md](CONTRIBUTING.md)。建议先读 Oriented R-CNN 建立框架概念，再读 GWD / KLD / CSL / PSC，最后对照 O2-RT-DETR 与 RiO-DETR。

<a id="references"></a>

## 参考与致谢

目录和笔记组织主要参考 [whut09/Awesome-object-detection](https://github.com/whut09/Awesome-object-detection) 的主题表格与独立 Markdown 笔记。中文初筛内容依据论文原始来源编写；更多发现入口与格式对比见 [SOURCES.md](SOURCES.md)。

## License

本仓库原创整理内容采用 [MIT License](LICENSE)。论文、外部代码、数据集等链接资源遵循各自的许可。
