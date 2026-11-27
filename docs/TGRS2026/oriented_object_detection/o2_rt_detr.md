# Real-Time Oriented Object Detection Transformer in Remote Sensing Images

**English** | [简体中文](o2_rt_detr.zh-CN.md)

- Method abbreviation: **O2-RT-DETR**.
- Publication status: **IEEE Transactions on Geoscience and Remote Sensing (TGRS), 2026**; the arXiv journal information and the authors' repository provide the DOI.
- [Paper · arXiv](https://arxiv.org/abs/2603.15497) · [Code · Official repository](https://github.com/wokaikaixinxin/O2-RT-DETR) · [DOI · Journal version](https://doi.org/10.1109/TGRS.2026.3671683)
- Metadata verified: **2026-11-27**. Code is public. Note stage / reading status / reproduction status: **Abstract screening / To read / Unverified**.

## One-sentence summary

This work adds angle distribution refinement, geometric matching based on vertex sets, and rotated contrastive denoising to real-time DETR to improve orientation representation, matching, and training stability for oriented objects. [Source: paper abstract](https://arxiv.org/abs/2603.15497)

## Research question

How can a real-time detection Transformer explicitly handle angle uncertainty in oriented objects and the training problems arising from geometric matching and query assignment?

## Method overview

- **Angle distribution refinement**: represent angle predictions and their uncertainty through iterative refinement of a probability distribution.
- **Geometric matching**: incorporate a Chamfer distance based on box vertex sets into the bipartite matching cost.
- **Rotated contrastive denoising**: design denoising training for oriented detection and analyze noise patterns and query assignment instability across decoder layers.
- The authors report variants adapted to different real-time DETR base models; the [official repository](https://github.com/wokaikaixinxin/O2-RT-DETR) provides the implementation.

## Items to verify through a full review and experiments

- [ ] Check the angle distribution's range, periodic boundaries, iterative updates, and decoding details.
- [ ] Use the ablations to examine the individual contributions of angle refinement, Chamfer matching, and denoising, recording the specific base models and training settings.
- [ ] Review the definition of query assignment instability and clarify the evidence connecting it to detection performance.

## Deployment questions

- [ ] Confirm whether the matching cost and denoising modules are used only during training, and list the operations added to the actual inference graph.
- [ ] Can angle distribution updates and rotated box decoding be fully exported to the target backend?
- [ ] Check the hardware, precision, batch size, and inclusion of preprocessing and postprocessing in the paper's speed measurements before designing an end-to-end test plan.

These questions remain unverified. This note has not yet checked the paper's performance figures or carried out code reproduction or deployment tests.

[Back to the paper list](../../../README.md) · [Reading tracker](../../../TRACKING.md) · [Paper note template](../../../templates/paper-note.md)
