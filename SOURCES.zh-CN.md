# 来源与格式参考

[English](SOURCES.md) | **简体中文**

格式参考核实日期：2026-09-12。最近论文检索：2026-11-27，详见[本轮证据记录](updates/2026-11-27.zh-CN.md)。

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

## 当前发表与代码状态说明（2026-11-27）

- [RiO-DETR 正式论文集](https://link.springer.com/chapter/10.1007/978-3-032-37083-9_26)确认 ECCV 2026。原版仍只有基础实现；[RiO-DETRv2](https://arxiv.org/abs/2610.29159) 是独立预印本，拥有单独发布的代码。
- [FGAA-FPN 期刊页](https://link.springer.com/article/10.1007/s00371-026-04668-8)确认 The Visual Computer 2026，并采用更新后的正式标题。它取代了原先仅依据 arXiv 投稿备注的分类。
- [LOGOS 正式章节](https://link.springer.com/chapter/10.1007/978-981-92-2584-2_6)确认 SOICT 2025 归属；会议年、在线日期及出版社引用年不同，清单按会议年归档。
- [GradOrient](https://arxiv.org/abs/2611.04616) 的 WACV 2027 录用仍以作者声明为依据；[Oriented Semi-DETR](https://arxiv.org/abs/2611.21223) 与 [FSC](https://arxiv.org/abs/2604.20281) 保持预印本状态。
- [ReDiffDet](https://github.com/wokaikaixinxin/ReDiffDet) 和 [GSDet](https://github.com/wokaikaixinxin/GSDet) 的仓库明确提供基线入口，完整论文实现未核实。
- [Point2RBox-v3](https://arxiv.org/abs/2509.26281) 的首发年份为 2025，按 ICLR 2026 归档。所有条目的代码可用性都不代表本仓库已复现。

[返回论文清单](README.zh-CN.md)
