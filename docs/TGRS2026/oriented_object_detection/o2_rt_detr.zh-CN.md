# Real-Time Oriented Object Detection Transformer in Remote Sensing Images

[English](o2_rt_detr.md) | **简体中文**

- 方法简称：**O2-RT-DETR**。
- 发表状态：**IEEE Transactions on Geoscience and Remote Sensing（TGRS），2026**；arXiv 刊物信息与作者仓库提供 DOI。
- [Paper · arXiv](https://arxiv.org/abs/2603.15497) · [Code · 官方仓库](https://github.com/wokaikaixinxin/O2-RT-DETR) · [DOI · 期刊版本](https://doi.org/10.1109/TGRS.2026.3671683)
- 元数据核实：**2026-09-12**。代码已公开；本笔记状态：**摘要初筛 / 待读 / 未验证**。

## 一句话总结

该工作将角度分布细化、顶点集合的几何匹配和旋转对比去噪加入实时 DETR，以改进旋转目标的方向表达、匹配及训练稳定性。[依据：论文摘要](https://arxiv.org/abs/2603.15497)

## 研究问题

实时检测 Transformer 如何显式处理旋转目标的角度不确定性，以及由几何匹配和查询分配带来的训练问题？

## 方法概览

- **角度分布细化**：以概率分布的迭代细化表达角度预测及其不确定性。
- **几何匹配**：将基于框顶点集合的 Chamfer 距离纳入二分图匹配代价。
- **旋转对比去噪**：设计面向旋转检测的去噪训练，并分析噪声模式及不同解码层之间的查询分配不稳定性。
- 作者报告了适配不同实时 DETR 基础模型的变体；[官方仓库](https://github.com/wokaikaixinxin/O2-RT-DETR)提供实现入口。

## 精读与实验待核实

- [ ] 核对角度分布的取值范围、周期边界、迭代更新与解码细节。
- [ ] 对照消融分析角度细化、Chamfer 匹配与去噪各自的贡献，记录具体基础模型与训练设置。
- [ ] 复核查询分配不稳定性的定义，明确它与检测性能之间的证据关系。

## 部署阅读问题

- [ ] 确认匹配代价和去噪模块是否只在训练阶段使用，列出实际推理图中的新增运算。
- [ ] 角度分布更新和旋转框解码能否完整导出到目标后端？
- [ ] 核对论文速度测量的硬件、精度、批量及前后处理边界，再制定端到端测试方案。

以上为待验证问题；本笔记尚未复核论文性能数字，也未进行代码复现或部署测试。

[返回论文列表](../../../README.zh-CN.md) · [阅读记录](../../../TRACKING.zh-CN.md) · [笔记模板](../../../templates/paper-note.zh-CN.md)
