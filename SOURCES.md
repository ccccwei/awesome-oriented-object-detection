# Sources and Format References

**English** | [简体中文](SOURCES.zh-CN.md)

Format references checked on: 2026-09-12. Latest literature search: 2026-11-27; see the [search evidence record](updates/2026-11-27.md).

## Primary Format Reference

This repository follows the organization of [whut09/Awesome-object-detection](https://github.com/whut09/Awesome-object-detection): **topic navigation → paper tables → individual Markdown notes**.

- The homepage uses four columns: `Year / Pub / Title / Links`. Links include `paper`, `code`, and `note` when a note exists.
- Individual notes live in `docs/<VenueYear>/oriented_object_detection/`.
- The note structure draws on its summary, problem, method, experiments, and limitations sections. Add conclusions only after completing the relevant close reading or reproduction; do not assign ratings during initial screening.
- Personal reading status and verification details live in [TRACKING.md](TRACKING.md) to keep the homepage easy to browse.

The content in this repository is independently compiled from original paper sources. It does not copy interpretations or ratings from the reference project.

## Other Structural References

| Project | Useful reference |
| --- | --- |
| [RUCAIBox/LLMSurvey](https://github.com/RUCAIBox/LLMSurvey) | Topic organization around research questions and navigation |
| [Event-AHU/Mamba_State_Space_Model_Paper_List](https://github.com/Event-AHU/Mamba_State_Space_Model_Paper_List) | Year-based archives and update records |
| [Vincentqyw/cv-arxiv-daily](https://github.com/Vincentqyw/cv-arxiv-daily) | Automatically generated daily feeds; a possible reference for future candidate-paper collection |
| [visionxiang/awesome-object-detection-in-aerial-images](https://github.com/visionxiang/awesome-object-detection-in-aerial-images) | Historical papers, methods, and dataset links for aerial image detection |

Recent commits or a recent date in a README header do not establish that a paper list covers publications through that date. Projects from other research areas mainly serve as format references.

## Paper Discovery and Verification

| Source | Purpose |
| --- | --- |
| [arXiv search](https://arxiv.org/search/?query=%22oriented+object+detection%22&searchtype=all&abstracts=show&order=-announced_date_first&size=50) | Discover new preprints and check revisions, publication comments, and code links for existing papers |
| [CVF Open Access](https://openaccess.thecvf.com/) | Verify officially published CVPR / ICCV / WACV papers |
| [ECVA](https://www.ecva.net/papers.php) | Verify officially published ECCV papers |
| [OpenReview](https://openreview.net/) | Check submissions, decisions, and final versions; a submission page alone does not establish acceptance |
| [PMLR](https://proceedings.mlr.press/) | Verify papers from ICML and other conferences |
| [NeurIPS Proceedings](https://proceedings.neurips.cc/) | Verify NeurIPS papers |
| Authors' project pages and code repositories | Check whether code is a placeholder, a partial implementation, or a full release; record changes |

Search terms include `oriented object detection`, `rotated object detection`, and `oriented bounding box`, optionally combined with `angle`, `Gaussian`, `DETR`, and `point-supervised`. Use search-result snippets to discover candidates, then open original sources before adding them.

## Current Publication and Code Qualifications (2026-11-27)

- The [RiO-DETR proceedings](https://link.springer.com/chapter/10.1007/978-3-032-37083-9_26) confirm ECCV 2026. The original code remains a base implementation; [RiO-DETRv2](https://arxiv.org/abs/2610.29159) is an independent preprint with its own released code.
- The [FGAA-FPN journal page](https://link.springer.com/article/10.1007/s00371-026-04668-8) confirms The Visual Computer 2026 and the revised formal title, superseding the earlier classification based only on the arXiv submission comment.
- The [LOGOS proceedings chapter](https://link.springer.com/chapter/10.1007/978-981-92-2584-2_6) confirms SOICT 2025. Conference year, online date, and publisher citation year differ; this list uses the conference year.
- [GradOrient](https://arxiv.org/abs/2611.04616) has author-reported WACV 2027 acceptance; [Oriented Semi-DETR](https://arxiv.org/abs/2611.21223) and [FSC](https://arxiv.org/abs/2604.20281) remain preprints.
- The [ReDiffDet](https://github.com/wokaikaixinxin/ReDiffDet) and [GSDet](https://github.com/wokaikaixinxin/GSDet) repositories explicitly offer baselines; complete paper implementations are unverified.
- [Point2RBox-v3](https://arxiv.org/abs/2509.26281) first appeared in 2025 and is indexed under ICLR 2026. Code availability never implies local reproduction in this collection.

[Back to the paper list](README.md)
