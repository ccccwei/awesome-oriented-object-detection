# 来源与格式参考

[English](SOURCES.md) | **简体中文**

本次核实日期：2026-09-12。

## 主要格式参考

采用 [whut09/Awesome-object-detection](https://github.com/whut09/Awesome-object-detection) 的组织方式：**主题目录 → 论文表格 → 单篇 Markdown 笔记**。

- 首页保留 `Year / Pub / Title / Links` 四列，链接包含 `paper`、`code` 和已建立的 `note`。
- 独立笔记放在 `docs/<VenueYear>/oriented_object_detection/`。
- 参考其笔记中的总结、问题、方法、实验和局限结构。只有完成精读或复现后才填写对应结论；初筛阶段不打分。
- 个人阅读状态和核实细节放入 [TRACKING.zh-CN.md](TRACKING.zh-CN.md)，让首页便于浏览。

本仓库的内容依据原始论文来源独立整理，不复制参考项目的解读或评分。

## 其他结构参考

| 项目 | 参考价值 |
| --- | --- |
| [RUCAIBox/LLMSurvey](https://github.com/RUCAIBox/LLMSurvey) | 用研究问题划分主题，提供导航 |
| [Event-AHU/Mamba_State_Space_Model_Paper_List](https://github.com/Event-AHU/Mamba_State_Space_Model_Paper_List) | 年份归档与更新记录 |
| [Vincentqyw/cv-arxiv-daily](https://github.com/Vincentqyw/cv-arxiv-daily) | 自动生成日期流；可作为以后候选论文收集方式的参考 |
| [visionxiang/awesome-object-detection-in-aerial-images](https://github.com/visionxiang/awesome-object-detection-in-aerial-images) | 航空影像检测的历史论文、方法与数据集入口 |

仓库有提交、README 页头显示近期日期，不代表论文清单已覆盖到该日期。跨方向项目主要用于格式参考。

## 论文发现与核实

| 来源 | 用途 |
| --- | --- |
| [arXiv 搜索](https://arxiv.org/search/?query=%22oriented+object+detection%22&searchtype=all&abstracts=show&order=-announced_date_first&size=50) | 搜索新预印本，并查看已有论文的修订、发表备注与代码链接 |
| [CVF Open Access](https://openaccess.thecvf.com/) | 核实 CVPR / ICCV / WACV 正式论文 |
| [ECVA](https://www.ecva.net/papers.php) | 核实 ECCV 正式论文 |
| [OpenReview](https://openreview.net/) | 检查投稿、决定与最终稿；投稿页面本身不代表录用 |
| [PMLR](https://proceedings.mlr.press/) | 核实 ICML 等会议论文 |
| [NeurIPS Proceedings](https://proceedings.neurips.cc/) | 核实 NeurIPS 论文 |
| 论文作者的项目主页与代码仓库 | 检查代码是占位、部分实现还是完整发布；记录变更 |

检索词包括 `oriented object detection`、`rotated object detection`、`oriented bounding box`，可结合 `angle`、`Gaussian`、`DETR` 和 `point-supervised`。检索结果摘要用来发现线索，收录前打开原始页面。

## 初始清单中的状态边界

- [RiO-DETR](https://arxiv.org/abs/2603.09411) 的最新 arXiv 备注声明 ECCV 2026 已录用；[代码仓库](https://github.com/RicePasteM/RiO-DETR) 仅公开基础框架和部分权重，论文特定技术改进未公开。
- [Point2RBox-v3](https://arxiv.org/abs/2509.26281) 的首发年份为 2025，按 ICLR 2026 归档。
- [LOGOS](https://arxiv.org/abs/2607.08004) 于 2026 年上传 arXiv，但作者声明 SOICT 2025 已录用；清单保留这一限定。
- [FGAA-FPN](https://arxiv.org/abs/2602.10710) 只有投稿备注，清单标记为预印本。

[返回论文清单](README.zh-CN.md)
