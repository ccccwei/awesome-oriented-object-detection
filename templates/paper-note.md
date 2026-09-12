# Short Name: Full Paper Title

**English** | [简体中文](paper-note.zh-CN.md)

> Copy this template to `docs/<VenueYear>/oriented_object_detection/<short-name>.md` and fill it in. Leave experiments that have not been run as “Unverified.” Create the corresponding Chinese version and update the language-switch link above to its actual filename.

## Basic Information

| Field | Details |
| --- | --- |
| Full title / Authors | To fill in |
| Formal publication / Preprint | Conference or journal and year; explicitly label a paper as a preprint if only arXiv is available |
| Paper / Publication evidence | Original paper link; acceptance evidence if it differs from the paper link |
| Official code / Code status | Link; released / placeholder only / unverified; record the commit used for reproduction |
| First release / Version read | arXiv v1 date, version read, and its date; use N/A if there is no arXiv version |
| Date added / Last verified | YYYY-MM-DD / YYYY-MM-DD |
| Reading status | To read / Reading / Read / Deferred |
| Reproduction status | Unverified / In progress / Reproduced / Deferred |
| Topic tags | Detection frameworks / Angle encoding / Regression losses / Rotation-aware features / DETR / Weak supervision |

## Initial Screening: Why Read This Paper?

- Problem the paper aims to solve:
- Core approach from the authors' abstract (identify it as the authors' claim):
- Differences from existing methods:
- Potential applications (our hypotheses to validate):

## Close Reading Notes

- Box representation, angle range, periodicity, and coordinate conventions:
- Key equations / figures / sections and our explanation:
- What is added during training and what remains at inference:
- Whether ablations support the authors' explanation:
- Boundary conditions, failure cases, and unresolved questions:

## Experiments and Deployment Checks

Keep paper-reported values separate from our measurements. Do not fill in expected performance before testing.

| Item | Paper settings / Reported values | Our settings / Measured values |
| --- | --- | --- |
| Dataset version, split, task | To verify | Unverified |
| Backbone, pretraining, input size, tiling, and overlap | To verify | Unverified |
| Single-scale / Multi-scale, TTA, training budget | To verify | Unverified |
| AP definition, IoU thresholds, and evaluation tool version | To verify | Unverified |
| GPU, software versions, batch size, precision | To verify | Unverified |
| Warm-up, sample count, timing boundaries, synchronization | To verify | Unverified |
| Detection quality, end-to-end P50 / P95 latency, GPU memory | To verify | Unverified |
| ONNX / TensorRT, custom operators / Plugins | To verify | Unverified |
| Rotated NMS, decoding, and coordinate restoration | To verify | Unverified |

- Reproduction commands, configuration, code commit, and raw log paths:
- Application validation: break down results by object size, aspect ratio, angle, and density; record missed detections, false positives, and per-image end-to-end latency.
- Whether the geometric box orientation meets application needs, or whether semantic direction such as front versus back must also be distinguished:

## Conclusions and Next Steps

- Verified conclusions and supporting evidence:
- Judgments that remain hypotheses:
- Whether to continue reading / reproduction, and why:
- Next actionable step:
- Explanation outline:

After reading, update the reading and reproduction status in `TRACKING.md` and the note link in the README. Mark a paper as “Reproduced” only when runnable commands, the environment, dataset and evaluation details, and result evidence are all available.
