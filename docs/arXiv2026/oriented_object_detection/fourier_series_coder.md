# Fourier Series Coder: A Novel Perspective on Angle Boundary Discontinuity Problem for Oriented Object Detection

**English** | [简体中文](fourier_series_coder.zh-CN.md)

- Publication status: **arXiv preprint, 2026**. The authors report an IEEE submission, not acceptance.
- [Paper](https://arxiv.org/abs/2604.20281) · [Official code](https://github.com/weiminghong/FSC)
- First posted: **2026-04-22**; latest arXiv revision: **2026-04-23, v2**.
- Verified: **2026-11-27**. Stage / reading / reproduction: **Abstract screening / To read / Unverified**.

## Summary

FSC encodes angles using a minimal orthogonal Fourier basis and a geometric manifold constraint, aiming to make decoding more robust to boundary discontinuity, cyclic ambiguity, and prediction noise. These are the authors' claims, not locally reproduced findings. [Source: abstract](https://arxiv.org/abs/2604.20281)

## Why Read It?

The authors argue that non-orthogonal decoding can amplify noise even when the encoding is continuous. The paper offers a useful comparison with existing angle coders, especially for nearly square objects and predictions near periodic boundaries.

## Code Availability

The [author repository](https://github.com/weiminghong/FSC) reports a 2026-06-25 release of the core MMRotate implementation and a DOTA training configuration. HRSC-2016 weights are linked; DOTA-v1.0 weights remain listed as forthcoming. Nothing has been run locally.

## Questions for Close Reading

- Which assumptions support reversibility, boundary continuity, and noise robustness?
- How does the manifold constraint affect nearly square objects and low-magnitude predictions?
- Do matched experiments isolate the coder's contribution from loss and training changes?
- Which decoding operations remain at inference, and are they stable in FP16 and exportable to the target backend?

Performance figures and deployment behavior have not been verified.

[Back to the paper list](../../../README.md) · [Reading tracker](../../../TRACKING.md) · [Note template](../../../templates/paper-note.md)
