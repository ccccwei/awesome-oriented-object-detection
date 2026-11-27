# Fourier Series Coder: A Novel Perspective on Angle Boundary Discontinuity Problem for Oriented Object Detection

[English](fourier_series_coder.md) | **简体中文**

- 发表状态：**2026 年 arXiv 预印本**。作者备注为向 IEEE 投稿，不代表已录用。
- [论文](https://arxiv.org/abs/2604.20281) · [官方代码](https://github.com/weiminghong/FSC)
- 首发日期：**2026-04-22**；最新 arXiv 修订：**2026-04-23，v2**。
- 核实日期：**2026-11-27**。阶段 / 阅读 / 复现：**摘要初筛 / 待读 / 未验证**。

## 摘要概括

FSC 使用最小正交傅里叶基与几何流形约束编码角度，旨在提高解码对边界不连续、周期歧义和预测噪声的鲁棒性。这些是作者的主张，尚未在本地复现。[来源：论文摘要](https://arxiv.org/abs/2604.20281)

## 为什么值得读

作者认为，即使编码连续，非正交解码仍会放大噪声。因此，该论文适合与现有角度编码方法对照，尤其关注近正方形目标与周期边界附近的预测。

## 代码公开情况

[作者仓库](https://github.com/weiminghong/FSC)记录于 2026-06-25 发布核心 MMRotate 实现和 DOTA 训练配置。仓库提供 HRSC-2016 权重链接，DOTA-v1.0 权重仍标为待发布。本次未运行代码。

## 精读问题

- 可逆性、边界连续性与噪声鲁棒性的结论分别依赖哪些假设？
- 流形约束对近正方形目标和低模值预测有什么影响？
- 相同设置下的实验能否区分编码器本身与损失、训练变化的贡献？
- 哪些解码运算保留在推理阶段？它们在 FP16 下是否稳定，能否导出到目标后端？

论文性能数字与部署行为尚未核实。

[返回论文清单](../../../README.zh-CN.md) · [阅读记录](../../../TRACKING.zh-CN.md) · [笔记模板](../../../templates/paper-note.zh-CN.md)
