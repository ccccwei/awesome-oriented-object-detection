# GauCho: Gaussian Distributions with Cholesky Decomposition for Oriented Object Detection

[English](gaucho.md) | **简体中文**

- 发表状态：**CVPR 2025**，已由 CVF 正式论文页核实。
- [Paper · CVF](https://openaccess.thecvf.com/content/CVPR2025/html/Marques_GauCho_Gaussian_Distributions_with_Cholesky_Decomposition_for_Oriented_Object_Detection_CVPR_2025_paper.html) · [arXiv](https://arxiv.org/abs/2502.01565) · [Code · 官方仓库](https://github.com/jhlmarques/GauCho) · [DOI · arXiv 版本](https://doi.org/10.48550/arXiv.2502.01565)
- 元数据核实：**2026-11-27**。代码已公开；本笔记状态：**摘要初筛 / 待读 / 未验证**。

## 一句话总结

GauCho 用 Cholesky 分解参数化的检测头直接预测二维高斯分布，试图缓解旋转框角度的边界不连续问题。[依据：论文摘要](https://arxiv.org/abs/2502.01565)

## 研究问题

已有高斯回归损失通常仍从旋转框预测出发，角度参数的边界问题因而可能保留；能否让检测头直接输出分布参数，并与现有高斯损失配合？

## 方法概览

- 以 Cholesky 分解构造高斯分布回归头，替代通常的旋转框参数回归头。
- 将该表示接入高斯回归损失；作者还讨论与其存在双射关系的定向椭圆表示。
- [官方仓库](https://github.com/jhlmarques/GauCho)提供基于 MMRotate 的实现及训练、测试说明。

## 精读与实验待核实

- [ ] 理清参数化、解码和训练损失，核对边界连续性的推导条件。
- [ ] 区分圆形、近正方形和细长目标的表示歧义，明确椭圆与旋转框各自保留的方向信息。
- [ ] 在相同检测器、损失和训练设置下比较两种回归头，核对消融是否隔离了表示本身的收益。

## 部署阅读问题

- [ ] 推理是否需要特征分解等矩阵运算，目标推理后端是否支持其导出？
- [ ] 转成旋转框后的精度、数值稳定性和后处理开销如何变化？
- [ ] FP16 下，接近退化或近圆形分布的解码是否稳定？

以上为待验证问题，尚未形成精读结论或本地实验结果。

[返回论文列表](../../../README.zh-CN.md) · [阅读记录](../../../TRACKING.zh-CN.md) · [笔记模板](../../../templates/paper-note.zh-CN.md)
