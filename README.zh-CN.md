# Awesome Oriented Object Detection

[English](README.md) | **简体中文**

旋转目标检测论文与中英文阅读笔记，覆盖检测框架、角度编码、高斯表示、旋转特征、实时 DETR、弱监督、半监督和语言引导。

默认首页为英文；本页为简体中文版。

**最近检索：2026-11-27** · **25 篇论文** · **5 篇摘要初筛笔记**

[本次更新：新增 10 篇、修正 3 篇发表信息](updates/2026-11-27.zh-CN.md)

[阅读记录](TRACKING.zh-CN.md) · [笔记模板](templates/paper-note.zh-CN.md) · [贡献指南](CONTRIBUTING.zh-CN.md) · [更新记录](CHANGELOG.zh-CN.md)

## 目录

- [DETR 与实时检测](#real-time-detr)
- [高斯表示与回归损失](#representation-loss)
- [角度编码](#angle-coding)
- [旋转特征与多尺度表示](#rotated-features)
- [旋转检测框架](#detectors)
- [弱监督与半监督检测](#point-supervision)
- [语言引导](#language-guidance)
- [数据集与工具](#resources)
- [收录说明](#about)
- [参考与致谢](#references)

## 论文清单

每个主题内按年份倒序排列，一篇论文保留一个主条目。`paper` 为原始来源，`code` 为作者实现入口，`note` 为本仓库简体中文笔记。笔记会注明初筛、精读或复现阶段；当前尚未完成精读或复现。

<a id="real-time-detr"></a>

### DETR 与实时检测

| 年份 | 发表 | 论文 | 链接 |
| --- | --- | --- | --- |
| 2026 | ECCV¹ | RiO-DETR: DETR for Real-Time Oriented Object Detection | [paper](https://link.springer.com/chapter/10.1007/978-3-032-37083-9_26) · [arxiv](https://arxiv.org/abs/2603.09411) · [code: partial](https://github.com/RicePasteM/RiO-DETR) |
| 2026 | IEEE TGRS | Real-Time Oriented Object Detection Transformer in Remote Sensing Images | [paper](https://arxiv.org/abs/2603.15497) · [doi](https://doi.org/10.1109/TGRS.2026.3671683) · [code](https://github.com/wokaikaixinxin/O2-RT-DETR) · [note](docs/TGRS2026/oriented_object_detection/o2_rt_detr.zh-CN.md) |
| 2026 | arXiv 预印本 | RiO-DETRv2: Geometry-Aware Uncertainty Modeling Meets Real-Time Oriented Object Detection Transformer | [paper](https://arxiv.org/abs/2610.29159) · [code](https://github.com/RicePasteM/RiO-DETRv2) · [note](docs/arXiv2026/oriented_object_detection/rio_detr_v2.zh-CN.md) |

<a id="representation-loss"></a>

### 高斯表示与回归损失

| 年份 | 发表 | 论文 | 链接 |
| --- | --- | --- | --- |
| 2025 | CVPR | GauCho: Gaussian Distributions with Cholesky Decomposition for Oriented Object Detection | [paper](https://openaccess.thecvf.com/content/CVPR2025/html/Marques_GauCho_Gaussian_Distributions_with_Cholesky_Decomposition_for_Oriented_Object_Detection_CVPR_2025_paper.html) · [code](https://github.com/jhlmarques/GauCho) · [note](docs/CVPR2025/oriented_object_detection/gaucho.zh-CN.md) |
| 2025 | IJCAI | GSDet: Gaussian Splatting for Oriented Object Detection | [paper](https://ijcai.org/proceedings/2025/101) · [arxiv](https://arxiv.org/abs/2611.30602) · [code: baseline](https://github.com/wokaikaixinxin/GSDet) |
| 2024 | arXiv 预印本 | Structure Tensor Representation for Robust Oriented Object Detection | [paper](https://arxiv.org/abs/2411.10497) · [code](https://github.com/xavibou/str_tensor_obb) |
| 2021 | NeurIPS | Learning High-Precision Bounding Box for Rotated Object Detection via Kullback-Leibler Divergence | [paper](https://proceedings.nips.cc/paper_files/paper/2021/hash/98f13708210194c475687be6106a3b84-Abstract.html) · [code](https://github.com/yangxue0827/RotationDetection) |
| 2021 | ICML | Rethinking Rotated Object Detection with Gaussian Wasserstein Distance Loss | [paper](https://proceedings.mlr.press/v139/yang21l.html) · [code](https://github.com/yangxue0827/RotationDetection) · [note](docs/ICML2021/oriented_object_detection/gwd.zh-CN.md) |

<a id="angle-coding"></a>

### 角度编码

| 年份 | 发表 | 论文 | 链接 |
| --- | --- | --- | --- |
| 2026 | arXiv 预印本 | Fourier Series Coder: A Novel Perspective on Angle Boundary Discontinuity Problem for Oriented Object Detection | [paper](https://arxiv.org/abs/2604.20281) · [code](https://github.com/weiminghong/FSC) · [note](docs/arXiv2026/oriented_object_detection/fourier_series_coder.zh-CN.md) |
| 2024 | CVPR | Rethinking Boundary Discontinuity Problem for Oriented Object Detection | [paper](https://openaccess.thecvf.com/content/CVPR2024/html/Xu_Rethinking_Boundary_Discontinuity_Problem_for_Oriented_Object_Detection_CVPR_2024_paper.html) · [arxiv](https://arxiv.org/abs/2305.10061) · [code](https://github.com/Pandora-CV/cvpr24acm) |
| 2023 | CVPR | Phase-Shifting Coder: Predicting Accurate Orientation in Oriented Object Detection | [paper](https://openaccess.thecvf.com/content/CVPR2023/papers/Yu_Phase-Shifting_Coder_Predicting_Accurate_Orientation_in_Oriented_Object_Detection_CVPR_2023_paper.pdf) · [code](https://github.com/open-mmlab/mmrotate) |
| 2020 | ECCV | Arbitrary-Oriented Object Detection with Circular Smooth Label | [paper](https://www.ecva.net/papers/eccv_2020/papers_ECCV/html/666_ECCV_2020_paper.php) · [code](https://github.com/Thinklab-SJTU/CSL_RetinaNet_Tensorflow) |

<a id="rotated-features"></a>

### 旋转特征与多尺度表示

| 年份 | 发表 | 论文 | 链接 |
| --- | --- | --- | --- |
| 2026 | The Visual Computer | Foreground-guided angle-aware network for enhanced oriented object detection | [paper](https://link.springer.com/article/10.1007/s00371-026-04668-8) · [arxiv](https://arxiv.org/abs/2602.10710) · [code](https://github.com/sugmudy/FGAA-FPN) |
| 2026 | CVPR | Fourier Angle Alignment for Oriented Object Detection in Remote Sensing | [paper](https://openaccess.thecvf.com/content/CVPR2026/html/Gu_Fourier_Angle_Alignment_for_Oriented_Object_Detection_in_Remote_Sensing_CVPR_2026_paper.html) · [arxiv](https://arxiv.org/abs/2602.23790) · [code](https://github.com/gcy0423/Fourier-Angle-Alignment) |
| 2023 | ICCV | Adaptive Rotated Convolution for Rotated Object Detection | [paper](https://arxiv.org/abs/2303.07820) · [code](https://github.com/LeapLabTHU/ARC) |
| 2021 | CVPR | ReDet: A Rotation-Equivariant Detector for Aerial Object Detection | [paper](https://openaccess.thecvf.com/content/CVPR2021/papers/Han_ReDet_A_Rotation-Equivariant_Detector_for_Aerial_Object_Detection_CVPR_2021_paper.pdf) · [code](https://github.com/csuhan/ReDet) |

<a id="detectors"></a>

### 旋转检测框架

| 年份 | 发表 | 论文 | 链接 |
| --- | --- | --- | --- |
| 2026 | Symmetry | FSCR-Net: Fourier Series-Based Contour Refinement for Rotated Object Detection | [paper](https://www.mdpi.com/2073-8994/18/10/1582) · [doi](https://doi.org/10.3390/sym18101582) · code: 未核实 |
| 2025 | CVPR | ReDiffDet: Rotation-equivariant Diffusion Model for Oriented Object Detection | [paper](https://openaccess.thecvf.com/content/CVPR2025/html/Zhao_ReDiffDet_Rotation-equivariant_Diffusion_Model_for_Oriented_Object_Detection_CVPR_2025_paper.html) · [arxiv](https://arxiv.org/abs/2611.30531) · [code: baseline](https://github.com/wokaikaixinxin/ReDiffDet) |
| 2021 | ICCV | Oriented R-CNN for Object Detection | [paper](https://openaccess.thecvf.com/content/ICCV2021/html/Xie_Oriented_R-CNN_for_Object_Detection_ICCV_2021_paper.html) · [code](https://github.com/jbwang1997/OBBDetection) |
| 2019 | CVPR | Learning RoI Transformer for Oriented Object Detection in Aerial Images | [paper](https://openaccess.thecvf.com/content_CVPR_2019/html/Ding_Learning_RoI_Transformer_for_Oriented_Object_Detection_in_Aerial_Images_CVPR_2019_paper.html) · [code](https://github.com/dingjiansw101/RoITransformer_DOTA) |

<a id="point-supervision"></a>

### 弱监督与半监督检测

| 年份 | 发表 | 论文 | 链接 |
| --- | --- | --- | --- |
| 2027 | WACV 已录用³ | Gradient-Guided Orientation Learning for Weakly Supervised Oriented Object Detection | [paper](https://arxiv.org/abs/2611.04616) · [project](https://givingdragon.github.io/GradOrient/) · code: 未核实 |
| 2026 | ICLR | Point2RBox-v3: Self-Bootstrapping from Point Annotations via Integrated Pseudo-Label Refinement and Utilization | [paper](https://arxiv.org/abs/2509.26281) · [proceedings](https://openreview.net/pdf?id=9vlS8PSGG7) · [code](https://github.com/VisionXLab/Point2RBox-v3) |
| 2026 | arXiv 预印本 | Oriented Semi-DETR for Semi-Supervised Aerial Object Detection | [paper](https://arxiv.org/abs/2611.21223) · code: 未核实 |
| 2025 | CVPR | Point2RBox-v2: Rethinking Point-supervised Oriented Object Detection with Spatial Layout Among Instances | [paper](https://openaccess.thecvf.com/content/CVPR2025/html/Yu_Point2RBox-v2_Rethinking_Point-supervised_Oriented_Object_Detection_with_Spatial_Layout_Among_CVPR_2025_paper.html) · [code](https://github.com/VisionXLab/point2rbox-v2) |

<a id="language-guidance"></a>

### 语言引导

| 年份 | 发表 | 论文 | 链接 |
| --- | --- | --- | --- |
| 2025 | SOICT² | LOGOS: Language-Guided Oriented Object Detection in Aerial Scenes | [paper](https://link.springer.com/chapter/10.1007/978-981-92-2584-2_6) · [arxiv](https://arxiv.org/abs/2607.08004) · code: 未核实 |

¹ **RiO-DETR** 已由 ECCV 2026 正式论文集确认；原版仍只公开基础框架和部分权重，不包含论文特定改进。[作者说明](https://github.com/RicePasteM/RiO-DETR)。新加入的 **RiO-DETRv2** 是独立预印本及代码项目。

² **LOGOS** 按会议年 SOICT 2025 归档。出版社页面确认会议归属，章节在线日期为 2026-09-02，版权/标准引用年份显示 2027；arXiv 首发为 2026-07-09。[论文集](https://link.springer.com/chapter/10.1007/978-981-92-2584-2_6)

³ **GradOrient** 于 2026-11-03 公开，作者 arXiv 备注和项目页声明 WACV 2027 已录用；2027 是计划会议年份，目前不标为已出版的会议论文。[原文](https://arxiv.org/abs/2611.04616)

**FSC** 和 **Oriented Semi-DETR** 只有投稿备注，保持预印本状态。**FGAA-FPN** 已按正式期刊标题更新同一条目。**ReDiffDet / GSDet** 虽在 2026-11 上传 arXiv，仍按 2025 年会议论文补录；其代码链接仅明确提供基线，论文完整实现未核实。

逐篇核实日期见阅读记录；未重新检查的旧条目保留原日期。代码公开不等于已复现。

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
- 阅读与复现状态见 [TRACKING.md](TRACKING.zh-CN.md)；实验记录包含数据划分、Backbone、切图、输入尺寸、硬件、精度模式和计时边界。
- 新增论文或笔记请参考 [CONTRIBUTING.md](CONTRIBUTING.zh-CN.md)。建议先读 Oriented R-CNN 建立框架概念，再读 GWD / KLD / CSL / PSC / FSC，最后对照 O2-RT-DETR、RiO-DETR 与 RiO-DETRv2。

<a id="references"></a>

## 参考与致谢

目录和笔记组织主要参考 [whut09/Awesome-object-detection](https://github.com/whut09/Awesome-object-detection) 的主题表格与独立 Markdown 笔记。中英文初筛内容依据论文原始来源编写；更多发现入口与格式对比见 [SOURCES.md](SOURCES.zh-CN.md)。

## 许可

本仓库原创整理内容采用 [MIT License](LICENSE)。论文、外部代码、数据集等链接资源遵循各自的许可。
