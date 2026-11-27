# RiO-DETRv2: Geometry-Aware Uncertainty Modeling Meets Real-Time Oriented Object Detection Transformer

**English** | [简体中文](rio_detr_v2.zh-CN.md)

- Publication status: **arXiv preprint, 2026**; no acceptance claim was found on the abstract page.
- [Paper](https://arxiv.org/abs/2610.29159) · [Official code](https://github.com/RicePasteM/RiO-DETRv2)
- First posted: **2026-10-21**, v1. Metadata checked: **2026-11-27**.
- Stage / reading / reproduction: **Abstract screening / To read / Unverified**.

## Summary

The authors combine object-aligned boundary distributions, circular-to-local angular refinement, and quality-aligned learning to model geometric uncertainty in real-time oriented detection. [Source: abstract](https://arxiv.org/abs/2610.29159)

## Method overview

- Predict boundary distributions in an object-aligned coordinate system and refine them across decoder layers.
- Move from a global periodic orientation search to local angular residual estimation.
- Align classification and geometric refinement with the quality of the complete oriented box.

These are author-reported designs, not independently verified results.

## Release and paper identity

This is a separate paper, **arXiv:2610.29159**, rather than an arXiv revision of [RiO-DETR, arXiv:2603.09411](https://arxiv.org/abs/2603.09411).

The author repository provides implementation and configuration files, checkpoint and training-log links, and ONNX/TensorRT deployment utilities. Their presence was checked; training, export, and inference have not been run locally.

## Questions for close reading and reproduction

- [ ] How does each component handle periodic angles, near-square objects, and elongated boxes?
- [ ] Do controlled ablations separate representation gains from backbone and teacher choices?
- [ ] Which operations remain in the inference graph, and how stable is FP16 decoding?
- [ ] Do latency measurements include preprocessing, tiling, merging, and postprocessing?

[Back to the paper list](../../../README.md) · [Reading tracker](../../../TRACKING.md) · [Note template](../../../templates/paper-note.md)
