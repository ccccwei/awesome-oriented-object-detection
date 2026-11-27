# Awesome Oriented Object Detection

**English** | [简体中文](README.zh-CN.md)

A curated collection of oriented object detection papers, code, and reading notes, covering detection frameworks, angle coding, Gaussian representations, rotation-aware features, real-time DETR, weak and semi-supervision, and language guidance.

English is the default language. A Simplified Chinese version is available above.

**Last search: 2026-11-27** · **25 papers** · **5 abstract screening notes**

[Latest update: 10 additions and 3 publication-status corrections](updates/2026-11-27.md)

[Reading tracker](TRACKING.md) · [Note template](templates/paper-note.md) · [Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md)

## Table of Contents

- [DETR and Real-Time Detection](#real-time-detr)
- [Gaussian Representations and Regression Losses](#representation-loss)
- [Angle Coding](#angle-coding)
- [Rotation-Aware Features and Multi-Scale Representations](#rotated-features)
- [Oriented Detection Frameworks](#detectors)
- [Weak and Semi-Supervised Detection](#point-supervision)
- [Language Guidance](#language-guidance)
- [Datasets and Tools](#resources)
- [About This Collection](#about)
- [References and Acknowledgments](#references)

## Paper List

Papers are sorted by year within each topic, newest first, with one primary entry per paper. `paper` links to the original source, `code` to the authors’ implementation, and `note` to our English reading note. Notes distinguish abstract screening, close reading, and reproduction; the current notes are at the abstract screening stage.

<a id="real-time-detr"></a>

### DETR and Real-Time Detection

| Year | Pub | Title | Links |
| --- | --- | --- | --- |
| 2026 | ECCV¹ | RiO-DETR: DETR for Real-Time Oriented Object Detection | [paper](https://link.springer.com/chapter/10.1007/978-3-032-37083-9_26) · [arxiv](https://arxiv.org/abs/2603.09411) · [code: partial](https://github.com/RicePasteM/RiO-DETR) |
| 2026 | IEEE TGRS | Real-Time Oriented Object Detection Transformer in Remote Sensing Images | [paper](https://arxiv.org/abs/2603.15497) · [doi](https://doi.org/10.1109/TGRS.2026.3671683) · [code](https://github.com/wokaikaixinxin/O2-RT-DETR) · [note](docs/TGRS2026/oriented_object_detection/o2_rt_detr.md) |
| 2026 | arXiv preprint | RiO-DETRv2: Geometry-Aware Uncertainty Modeling Meets Real-Time Oriented Object Detection Transformer | [paper](https://arxiv.org/abs/2610.29159) · [code](https://github.com/RicePasteM/RiO-DETRv2) · [note](docs/arXiv2026/oriented_object_detection/rio_detr_v2.md) |

<a id="representation-loss"></a>

### Gaussian Representations and Regression Losses

| Year | Pub | Title | Links |
| --- | --- | --- | --- |
| 2025 | CVPR | GauCho: Gaussian Distributions with Cholesky Decomposition for Oriented Object Detection | [paper](https://openaccess.thecvf.com/content/CVPR2025/html/Marques_GauCho_Gaussian_Distributions_with_Cholesky_Decomposition_for_Oriented_Object_Detection_CVPR_2025_paper.html) · [code](https://github.com/jhlmarques/GauCho) · [note](docs/CVPR2025/oriented_object_detection/gaucho.md) |
| 2025 | IJCAI | GSDet: Gaussian Splatting for Oriented Object Detection | [paper](https://ijcai.org/proceedings/2025/101) · [arxiv](https://arxiv.org/abs/2611.30602) · [code: baseline](https://github.com/wokaikaixinxin/GSDet) |
| 2024 | arXiv preprint | Structure Tensor Representation for Robust Oriented Object Detection | [paper](https://arxiv.org/abs/2411.10497) · [code](https://github.com/xavibou/str_tensor_obb) |
| 2021 | NeurIPS | Learning High-Precision Bounding Box for Rotated Object Detection via Kullback-Leibler Divergence | [paper](https://proceedings.nips.cc/paper_files/paper/2021/hash/98f13708210194c475687be6106a3b84-Abstract.html) · [code](https://github.com/yangxue0827/RotationDetection) |
| 2021 | ICML | Rethinking Rotated Object Detection with Gaussian Wasserstein Distance Loss | [paper](https://proceedings.mlr.press/v139/yang21l.html) · [code](https://github.com/yangxue0827/RotationDetection) · [note](docs/ICML2021/oriented_object_detection/gwd.md) |

<a id="angle-coding"></a>

### Angle Coding

| Year | Pub | Title | Links |
| --- | --- | --- | --- |
| 2026 | arXiv preprint | Fourier Series Coder: A Novel Perspective on Angle Boundary Discontinuity Problem for Oriented Object Detection | [paper](https://arxiv.org/abs/2604.20281) · [code](https://github.com/weiminghong/FSC) · [note](docs/arXiv2026/oriented_object_detection/fourier_series_coder.md) |
| 2024 | CVPR | Rethinking Boundary Discontinuity Problem for Oriented Object Detection | [paper](https://openaccess.thecvf.com/content/CVPR2024/html/Xu_Rethinking_Boundary_Discontinuity_Problem_for_Oriented_Object_Detection_CVPR_2024_paper.html) · [arxiv](https://arxiv.org/abs/2305.10061) · [code](https://github.com/Pandora-CV/cvpr24acm) |
| 2023 | CVPR | Phase-Shifting Coder: Predicting Accurate Orientation in Oriented Object Detection | [paper](https://openaccess.thecvf.com/content/CVPR2023/papers/Yu_Phase-Shifting_Coder_Predicting_Accurate_Orientation_in_Oriented_Object_Detection_CVPR_2023_paper.pdf) · [code](https://github.com/open-mmlab/mmrotate) |
| 2020 | ECCV | Arbitrary-Oriented Object Detection with Circular Smooth Label | [paper](https://www.ecva.net/papers/eccv_2020/papers_ECCV/html/666_ECCV_2020_paper.php) · [code](https://github.com/Thinklab-SJTU/CSL_RetinaNet_Tensorflow) |

<a id="rotated-features"></a>

### Rotation-Aware Features and Multi-Scale Representations

| Year | Pub | Title | Links |
| --- | --- | --- | --- |
| 2026 | The Visual Computer | Foreground-guided angle-aware network for enhanced oriented object detection | [paper](https://link.springer.com/article/10.1007/s00371-026-04668-8) · [arxiv](https://arxiv.org/abs/2602.10710) · [code](https://github.com/sugmudy/FGAA-FPN) |
| 2026 | CVPR | Fourier Angle Alignment for Oriented Object Detection in Remote Sensing | [paper](https://openaccess.thecvf.com/content/CVPR2026/html/Gu_Fourier_Angle_Alignment_for_Oriented_Object_Detection_in_Remote_Sensing_CVPR_2026_paper.html) · [arxiv](https://arxiv.org/abs/2602.23790) · [code](https://github.com/gcy0423/Fourier-Angle-Alignment) |
| 2023 | ICCV | Adaptive Rotated Convolution for Rotated Object Detection | [paper](https://arxiv.org/abs/2303.07820) · [code](https://github.com/LeapLabTHU/ARC) |
| 2021 | CVPR | ReDet: A Rotation-Equivariant Detector for Aerial Object Detection | [paper](https://openaccess.thecvf.com/content/CVPR2021/papers/Han_ReDet_A_Rotation-Equivariant_Detector_for_Aerial_Object_Detection_CVPR_2021_paper.pdf) · [code](https://github.com/csuhan/ReDet) |

<a id="detectors"></a>

### Oriented Detection Frameworks

| Year | Pub | Title | Links |
| --- | --- | --- | --- |
| 2026 | Symmetry | FSCR-Net: Fourier Series-Based Contour Refinement for Rotated Object Detection | [paper](https://www.mdpi.com/2073-8994/18/10/1582) · [doi](https://doi.org/10.3390/sym18101582) · code: unverified |
| 2025 | CVPR | ReDiffDet: Rotation-equivariant Diffusion Model for Oriented Object Detection | [paper](https://openaccess.thecvf.com/content/CVPR2025/html/Zhao_ReDiffDet_Rotation-equivariant_Diffusion_Model_for_Oriented_Object_Detection_CVPR_2025_paper.html) · [arxiv](https://arxiv.org/abs/2611.30531) · [code: baseline](https://github.com/wokaikaixinxin/ReDiffDet) |
| 2021 | ICCV | Oriented R-CNN for Object Detection | [paper](https://openaccess.thecvf.com/content/ICCV2021/html/Xie_Oriented_R-CNN_for_Object_Detection_ICCV_2021_paper.html) · [code](https://github.com/jbwang1997/OBBDetection) |
| 2019 | CVPR | Learning RoI Transformer for Oriented Object Detection in Aerial Images | [paper](https://openaccess.thecvf.com/content_CVPR_2019/html/Ding_Learning_RoI_Transformer_for_Oriented_Object_Detection_in_Aerial_Images_CVPR_2019_paper.html) · [code](https://github.com/dingjiansw101/RoITransformer_DOTA) |

<a id="point-supervision"></a>

### Weak and Semi-Supervised Detection

| Year | Pub | Title | Links |
| --- | --- | --- | --- |
| 2027 | WACV accepted³ | Gradient-Guided Orientation Learning for Weakly Supervised Oriented Object Detection | [paper](https://arxiv.org/abs/2611.04616) · [project](https://givingdragon.github.io/GradOrient/) · code: unverified |
| 2026 | ICLR | Point2RBox-v3: Self-Bootstrapping from Point Annotations via Integrated Pseudo-Label Refinement and Utilization | [paper](https://arxiv.org/abs/2509.26281) · [proceedings](https://openreview.net/pdf?id=9vlS8PSGG7) · [code](https://github.com/VisionXLab/Point2RBox-v3) |
| 2026 | arXiv preprint | Oriented Semi-DETR for Semi-Supervised Aerial Object Detection | [paper](https://arxiv.org/abs/2611.21223) · code: unverified |
| 2025 | CVPR | Point2RBox-v2: Rethinking Point-supervised Oriented Object Detection with Spatial Layout Among Instances | [paper](https://openaccess.thecvf.com/content/CVPR2025/html/Yu_Point2RBox-v2_Rethinking_Point-supervised_Oriented_Object_Detection_with_Spatial_Layout_Among_CVPR_2025_paper.html) · [code](https://github.com/VisionXLab/point2rbox-v2) |

<a id="language-guidance"></a>

### Language Guidance

| Year | Pub | Title | Links |
| --- | --- | --- | --- |
| 2025 | SOICT² | LOGOS: Language-Guided Oriented Object Detection in Aerial Scenes | [paper](https://link.springer.com/chapter/10.1007/978-981-92-2584-2_6) · [arxiv](https://arxiv.org/abs/2607.08004) · code: unverified |

¹ **RiO-DETR** is now confirmed in the ECCV 2026 proceedings. Its original repository still contains only the base framework and some weights, without the paper-specific improvements. [Authors’ notice](https://github.com/RicePasteM/RiO-DETR). **RiO-DETRv2** is a separate preprint and code project.

² **LOGOS** is indexed by its SOICT 2025 conference year. The publisher confirms the venue and gives an online date of 2026-09-02, while its copyright/citation year is 2027; arXiv was first posted on 2026-07-09. [Proceedings](https://link.springer.com/chapter/10.1007/978-981-92-2584-2_6)

³ **GradOrient** was posted on 2026-11-03. The authors’ arXiv comments and project page report WACV 2027 acceptance; 2027 is the planned conference year, not a claim that the proceedings are already published. [Source](https://arxiv.org/abs/2611.04616)

**FSC** and **Oriented Semi-DETR** remain preprints: their submission comments do not establish acceptance. **FGAA-FPN** has been updated in place under its formal journal title. **ReDiffDet / GSDet** were uploaded to arXiv in November 2026 but are backfilled as 2025 conference papers; their code links explicitly provide baselines, with full paper implementations unverified.

Individual verification dates are recorded in the tracker; older entries that were not rechecked retain their original dates. Public code does not imply local reproduction.

<a id="resources"></a>

## Datasets and Tools

| Resource | Purpose |
| --- | --- |
| [DOTA](https://captain-whu.github.io/DOTA/dataset.html) | Public datasets, OBB annotation documentation, and evaluation resources |
| [MMRotate](https://github.com/open-mmlab/mmrotate) | Oriented detection toolbox, implementations, and experiment configurations |
| [RotationDetection](https://github.com/yangxue0827/RotationDetection) | Author implementations of GWD, KLD, and related methods |

<a id="about"></a>

## About This Collection

- This is a curated starter collection maintained manually in Markdown. We check new papers alongside acceptance and code updates for existing entries. Automated collection is not configured.
- Publication metadata comes primarily from conference websites, proceedings, arXiv, and author repositories. Preprints and acceptance claims supported only by author statements are labeled explicitly.
- See [TRACKING.md](TRACKING.md) for reading and reproduction status. Experiment records include data splits, backbone, tiling, input size, hardware, precision, and timing boundaries.
- See [CONTRIBUTING.md](CONTRIBUTING.md) to add papers or notes. A suggested reading order is Oriented R-CNN for the framework, then GWD / KLD / CSL / PSC / FSC, followed by a comparison of O2-RT-DETR, RiO-DETR, and RiO-DETRv2.

<a id="references"></a>

## References and Acknowledgments

The topic tables and standalone Markdown notes are inspired by [whut09/Awesome-object-detection](https://github.com/whut09/Awesome-object-detection). Our screening notes are written from the original paper sources. See [SOURCES.md](SOURCES.md) for discovery resources and other layout references.

## License

Original content in this repository is available under the [MIT License](LICENSE). Linked papers, external code, and datasets retain their respective licenses.
