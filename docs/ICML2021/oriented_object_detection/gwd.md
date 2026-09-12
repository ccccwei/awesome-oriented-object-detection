# GWD: Rethinking Rotated Object Detection with Gaussian Wasserstein Distance Loss

**English** | [简体中文](gwd.zh-CN.md)

> Stage: Abstract screening, based on the official abstract. Reading status: To read; reproduction status: Unverified. A full paper review has not yet been completed.

## Basic information

| Field | Details |
| --- | --- |
| Authors | Xue Yang, Junchi Yan, Qi Ming, Wentao Wang, Xiaopeng Zhang, Qi Tian |
| Publication | ICML 2021, PMLR 139 |
| Paper and publication evidence | [Official PMLR page](https://proceedings.mlr.press/v139/yang21l.html) |
| Preprint | [arXiv:2101.11952](https://arxiv.org/abs/2101.11952) |
| Official code | [RotationDetection](https://github.com/yangxue0827/RotationDetection), linked from the official paper page; not run for this note |
| Added / last verified | 2026-09-12 / 2026-09-12 |
| Topics | Regression losses, 2D Gaussian representations, angle boundaries |

## Abstract screening

The authors convert rotated boxes into 2D Gaussian distributions and construct a regression loss using Gaussian Wasserstein Distance to address angle boundary discontinuity, representation ambiguity in nearly square boxes, and learning signals for non-overlapping boxes. These are the design goals and results stated in the paper's abstract; they have not been independently verified in this repository. [Source: PMLR](https://proceedings.mlr.press/v139/yang21l.html)

## Questions to verify

- For elongated objects, how do small box angle errors affect IoU and missed detections? How does the gradient behavior of GWD differ from KLD?
- For nearly square objects, how does box representation ambiguity relate to the orientation information required by the application? Are additional semantic orientation labels needed?
- If only the training loss changes, can the existing inference graph and TensorRT decoding be reused? This requires checking the actual implementation.

These are starting points for reading, not conclusions that the method is suitable for a particular application.

## Next steps for a full review

- [ ] Read the 2D Gaussian mapping and distance formulas, and explain in my own words how angle periodicity is handled.
- [ ] Compare CSL's angle classification with KLD's distribution loss, recording the problems each addresses and their costs.
- [ ] Verify the key ablations, dataset settings, and failure cases, and record the corresponding sections or table numbers.
- [ ] Run a minimal experiment using public or synthetic examples before deciding whether to proceed to deployment evaluation.

Experimental data, runtime environment, reproduction commands, and full-review conclusions: Unverified. Add these later using the [full paper note template](../../../templates/paper-note.md).

[Back to the paper list](../../../README.md) · [Reading tracker](../../../TRACKING.md)
