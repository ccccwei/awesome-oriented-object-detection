# Sources and Format References

**English** | [简体中文](SOURCES.zh-CN.md)

Verified on: 2026-09-12.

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

## Status Qualifications in the Initial List

- The latest arXiv comments for [RiO-DETR](https://arxiv.org/abs/2603.09411) state that it has been accepted to ECCV 2026. Its [code repository](https://github.com/RicePasteM/RiO-DETR) provides only the base framework and some weights; the paper-specific technical improvements have not been released.
- [Point2RBox-v3](https://arxiv.org/abs/2509.26281) first appeared in 2025 and is filed under ICLR 2026.
- [LOGOS](https://arxiv.org/abs/2607.08004) was uploaded to arXiv in 2026, but the authors state that it was accepted to SOICT 2025. The list preserves this qualification.
- [FGAA-FPN](https://arxiv.org/abs/2602.10710) has only a submission comment and is listed as a preprint.

[Back to the paper list](README.md)
