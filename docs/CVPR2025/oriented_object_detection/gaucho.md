# GauCho: Gaussian Distributions with Cholesky Decomposition for Oriented Object Detection

**English** | [简体中文](gaucho.zh-CN.md)

- Publication status: **CVPR 2025**, verified against the official CVF paper page.
- [Paper · CVF](https://openaccess.thecvf.com/content/CVPR2025/html/Marques_GauCho_Gaussian_Distributions_with_Cholesky_Decomposition_for_Oriented_Object_Detection_CVPR_2025_paper.html) · [arXiv](https://arxiv.org/abs/2502.01565) · [Code · Official repository](https://github.com/jhlmarques/GauCho) · [DOI · arXiv version](https://doi.org/10.48550/arXiv.2502.01565)
- Metadata verified: **2026-09-12**. Code is public. Note stage / reading status / reproduction status: **Abstract screening / To read / Unverified**.

## One-sentence summary

GauCho directly predicts 2D Gaussian distributions using a detection head parameterized through Cholesky decomposition, aiming to alleviate angle boundary discontinuity in rotated boxes. [Source: paper abstract](https://arxiv.org/abs/2502.01565)

## Research question

Existing Gaussian regression losses typically still start from rotated box predictions, so angle parameter boundary issues may remain. Can the detection head output distribution parameters directly while working with existing Gaussian losses?

## Method overview

- Construct a Gaussian distribution regression head using Cholesky decomposition, replacing the usual rotated box parameter regression head.
- Connect this representation to Gaussian regression losses; the authors also discuss an oriented ellipse representation with a bijective relationship to it.
- The [official repository](https://github.com/jhlmarques/GauCho) provides an MMRotate-based implementation and training and testing instructions.

## Items to verify through a full review and experiments

- [ ] Clarify the parameterization, decoding, and training losses, and check the conditions used to derive boundary continuity.
- [ ] Distinguish representation ambiguity for circular, nearly square, and elongated objects, and clarify the orientation information preserved by ellipses and rotated boxes.
- [ ] Compare the two regression heads with the same detector, loss, and training settings, and check whether the ablations isolate the benefit of the representation itself.

## Deployment questions

- [ ] Does inference require matrix operations such as eigendecomposition, and does the target inference backend support exporting them?
- [ ] How do accuracy, numerical stability, and postprocessing cost change after conversion to rotated boxes?
- [ ] Is decoding stable in FP16 for nearly degenerate or nearly circular distributions?

These questions remain unverified. No full-review conclusions or local experimental results have been established.

[Back to the paper list](../../../README.md) · [Reading tracker](../../../TRACKING.md) · [Paper note template](../../../templates/paper-note.md)
