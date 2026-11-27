# Reading and Verification Tracker

**English** | [简体中文](TRACKING.zh-CN.md)

Last updated: 2026-11-27. This tracker records reading progress and metadata checks. Abstract screening is not close reading, and a code release does not imply local reproduction.

| Paper | Reading focus | Reading | Reproduction | Code status | Verified on | Note |
| --- | --- | --- | --- | --- | --- | --- |
| GradOrient | Gradient-derived pseudo-angle supervision and an orientation-aware evaluation metric | To read | Unverified | Unverified | 2026-11-27 | Not created |
| FAA | Frequency-domain orientation alignment for feature fusion and RoI classification and regression | To read | Unverified | Code/configs and some checkpoints released; not run | 2026-11-27 | Not created |
| FSC | Orthogonal Fourier angle coding with manifold constraints for boundary continuity and noise robustness | To read | Unverified | Core code/configs released; DOTA weights pending | 2026-11-27 | [Abstract screening](docs/arXiv2026/oriented_object_detection/fourier_series_coder.md) |
| FSCR-Net | Frequency-aware feature fusion and Fourier contour regression with cyclic matching | To read | Unverified | Unverified | 2026-11-27 | Not created |
| Oriented Semi-DETR | Swap-aware targets, reliability costs, and pseudo-label denoising for equivalent rotated-box encodings | To read | Unverified | Unverified | 2026-11-27 | Not created |
| RiO-DETRv2 | Object-aligned boundary distributions and circular-to-local angle refinement for geometry-aware uncertainty modeling | To read | Unverified | Released; not run locally | 2026-11-27 | [Abstract screening](docs/arXiv2026/oriented_object_detection/rio_detr_v2.md) |
| GSDet | 3D Gaussians in feature space projected into oriented boxes, with adaptive Gaussian counts | To read | Unverified | Baseline available; full paper implementation unverified | 2026-11-27 | Not created |
| ReDiffDet | Rotation-equivariant Gaussian box diffusion with conditional encoding and aligned decoding | To read | Unverified | Baseline available; full paper implementation unverified | 2026-11-27 | Not created |
| ACM / Boundary Discontinuity | Dual optimization separates reversible angle encoding from joint box optimization | To read | Unverified | Implementation and training scripts released; not run | 2026-11-27 | Not created |
| Structure Tensor | Structure-tensor orientation encoding connects Gaussian representations with angle coders | To read | Unverified | Implementation/configs and model links released; not run | 2026-11-27 | Not created |
| RiO-DETR | Real-time DETR; content-driven angle estimation, periodic refinement, and dense supervision | To read | Unverified | Partial release: base implementation only | 2026-11-27 | Not created |
| O2-RT-DETR | Real-time DETR; angle distribution refinement, geometric matching, and rotated denoising | To read | Unverified | Released; not run locally | 2026-11-27 | [Abstract screening](docs/TGRS2026/oriented_object_detection/o2_rt_detr.md) |
| Point2RBox-v3 | Point supervision; progressive assignment and dynamic mask loss for pseudo-label refinement | To read | Unverified | Released; not run locally | 2026-11-27 | Not created |
| FGAA-FPN | Feature pyramids; foreground guidance and angle-aware feature fusion | To read | Unverified | Modules/configs released; not run locally | 2026-11-27 | Not created |
| GauCho | Gaussian representations; direct distribution regression through Cholesky decomposition | To read | Unverified | Released; not run locally | 2026-11-27 | [Abstract screening](docs/CVPR2025/oriented_object_detection/gaucho.md) |
| Point2RBox-v2 | Point supervision; instance spatial layout and consistency constraints | To read | Unverified | Released; not run locally | 2026-11-27 | Not created |
| LOGOS | Language guidance; text prompts modulate content queries | To read | Unverified | Unverified | 2026-11-27 | Not created |
| ARC | Rotation-aware features; adaptive rotated convolution kernels | To read | Unverified | Author link; completeness not audited | 2026-09-12 | Not created |
| PSC | Angle coding; phase-based representations of periodicity and rotational symmetry | To read | Unverified | Author link; completeness not audited | 2026-09-12 | Not created |
| KLD | Regression loss; KL divergence between Gaussian representations of rotated boxes | To read | Unverified | Author link; completeness not audited | 2026-09-12 | Not created |
| Oriented R-CNN | Two-stage detection; direct oriented proposals, alignment, and refinement | To read | Unverified | Author link; completeness not audited | 2026-09-12 | Not created |
| GWD | Regression loss; Gaussian distance for angle boundaries and box ambiguities | To read | Unverified | Author link; completeness not audited | 2026-09-12 | [Abstract screening](docs/ICML2021/oriented_object_detection/gwd.md) |
| ReDet | Rotation-aware features; equivariant backbone and rotation-invariant RoI alignment | To read | Unverified | Author link; completeness not audited | 2026-09-12 | Not created |
| CSL | Angle coding; classification with circular smooth labels | To read | Unverified | Author link; completeness not audited | 2026-09-12 | Not created |
| RoI Transformer | Two-stage detection; transforming horizontal RoIs into aligned oriented RoIs | To read | Unverified | Author link; completeness not audited | 2026-09-12 | Not created |

Reading status: `To read → Reading → Read`, or `Deferred`. Mark a paper as read only after close reading and a written note.

Reproduction status: `Unverified → In progress → Reproduced`, or `Deferred`. A reproduced result must include the environment, code version, configuration, commands, and result evidence.

[Back to the paper list](README.md)

This pass checked 7 existing recent entries and 10 additions; verification dates for the other 8 papers are unchanged. See the [search record](updates/2026-11-27.md).
