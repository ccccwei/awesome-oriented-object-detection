# GWD：Rethinking Rotated Object Detection with Gaussian Wasserstein Distance Loss

[English](gwd.md) | **简体中文**

> 初筛笔记，依据官方摘要整理。阅读状态：待读；复现状态：未验证。尚未完成全文精读。

## 基本信息

| 字段 | 内容 |
| --- | --- |
| 作者 | Xue Yang, Junchi Yan, Qi Ming, Wentao Wang, Xiaopeng Zhang, Qi Tian |
| 发表 | ICML 2021，PMLR 139 |
| 论文与发表证据 | [PMLR 官方页面](https://proceedings.mlr.press/v139/yang21l.html) |
| 预印本 | [arXiv:2101.11952](https://arxiv.org/abs/2101.11952) |
| 官方代码入口 | [RotationDetection](https://github.com/yangxue0827/RotationDetection)，官方论文页面给出；本次未运行 |
| 收录 / 最近核实 | 2026-09-12 / 2026-09-12 |
| 主题 | 回归损失、二维高斯表示、角度边界 |

## 摘要初筛

作者将旋转框转换为二维高斯分布，通过 Gaussian Wasserstein Distance 构造回归损失，处理角度边界不连续、近正方形框的表示歧义，以及框没有重叠时的学习信号问题。这些是论文摘要陈述的设计目标与结果，本目录尚未复验。[来源：PMLR](https://proceedings.mlr.press/v139/yang21l.html)

## 待验证的问题

- 对细长目标，框的微小角度偏差会怎样影响 IoU 和漏检？GWD 与 KLD 的梯度行为有何区别？
- 对近正方形目标，框表示歧义与业务真正需要的方向信息是否一致？是否需要额外的方向语义标签？
- 如果只修改训练损失，推理图和 TensorRT 解码能否沿用现有实现？需要查看实际代码后确认。

以上是阅读切入点，不是该方法已适用于特定应用的结论。

## 下一步精读

- [ ] 读二维高斯映射与距离公式，用自己的话说明角度周期如何被处理。
- [ ] 对照 CSL 的角度分类与 KLD 的分布损失，记录它们解决的问题和代价。
- [ ] 核实核心消融、数据设置和失败案例，记录对应章节或表号。
- [ ] 选择公开或合成样例做最小实验，再决定是否进入部署评测。

实验数据、运行环境、复现命令和精读结论：未验证，后续按[完整笔记模板](../../../templates/paper-note.zh-CN.md)补充。

[返回论文清单](../../../README.zh-CN.md) · [阅读记录](../../../TRACKING.zh-CN.md)
