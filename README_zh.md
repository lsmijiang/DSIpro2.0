# DSIpro 2.0

[English](README.md) | **简体中文**

一款面向**分布式散射体干涉测量（DS-InSAR）**时序分析的 MATLAB 工具箱，涵盖统计同质像元（SHP）选取、自适应多视、无偏相干估计、去斑、相位优化（Phase Linking）和空间网络优化。

> 📖 **用户手册**：[英文用户手册](DSIpro_English_Manual.md) · [中文说明书 (PDF)](DSIpro说明书中文版.pdf)

---

## 核心功能

- **快速同质点选取（`SHP_SelPoint`、`SHP_SelPoint_v2`）**：同时支持 **FaSHPS**（基于解析拒绝域，比常规 KS/AD 检验快约 200 倍，适用于单视数据）和 **BWS**（适用于单视和多视数据）。
- **自适应多视与无偏相干估计（`AdpCohEst`、`BoxCohEst`）**：有效降低相干估计的偏差与方差，同时保持点目标的空间分辨率。
- **SAR 强度去斑（`DeSpeckling`）**：基于统计同质样本平均实现强度图去斑。
- **时序相位优化（`PhaseLinking`）**：在低相干区域（如植被覆盖区）重建一致的干涉相位，并支持针对大规模 Sentinel-1 数据集的分块处理。
- **DS 候选点选取与空间网络优化（`DsC2Spat`）**：结合同质点数量和后验相干性筛选 DS 候选点，并通过最短路径策略优化空间构网。

---

## 处理流程与示例结果

<p align="center">
  <img src="DSIpro_English_assets/image1.png" alt="DSIpro 处理流程图" width="760">
</p>
<p align="center"><em>DSIpro 2.0 处理流程、核心模块与用户命令示意图。</em></p>

<p align="center">
  <img src="DSIpro_English_assets/figure6.png" alt="Phase Linking 效果对比" width="680">
</p>
<p align="center"><em>单视差分干涉图对比（中国恩施）：(a) 原始相位，(b) 固定窗口多视，(c) 自适应多视，(d) 相位优化（Phase Linking）。</em></p>

---

## 运行环境

- **操作系统**：Linux 或 Windows
- **MATLAB**：已在 R2016a、R2018b、R2020b 和 R2021a 测试通过
- **所需工具箱**：
  - Image Processing Toolbox（调用了 `padarray`、`fspecial`、`bwlabel`）
  - Statistics and Machine Learning Toolbox（调用了 `gaminv`）

---

## 仓库结构

- [`code/`](code/) — MATLAB 源代码，包含示例脚本 `example_A.m` 和 `example_B.m`。
- [`data/`](data/) — 存放下载后的测试数据（见下文[测试数据](#测试数据)）。
- [`DSIpro_English_Manual.md`](DSIpro_English_Manual.md) — 英文用户手册（含详细参数表与算例说明）。
- [`DSIpro说明书中文版.pdf`](DSIpro说明书中文版.pdf) — 中文用户手册（PDF）。

---

## 测试数据

为保持 `git clone` 轻快，测试数据托管在 [GitHub Releases（`V2.0`）](https://github.com/lsmijiang/DSIpro2.0/releases/tag/V2.0) 附件中。

测试数据为中国湖北恩施地区 **20 期 Sentinel-1 TOPS 影像**（2019 年 9 月 – 2020 年 5 月），采用 **GAMMA 大端序二进制格式**（`.rmli`、`.rmli.par`、`.diff`）预处理：

| 压缩包 | 说明 | 影像尺寸 | 压缩包大小 | 解压后大小 |
| --- | --- | --- | --- | --- |
| [`DSIpro2.0_data_ML.zip`](https://github.com/lsmijiang/DSIpro2.0/releases/download/V2.0/DSIpro2.0_data_ML.zip) | 5 视（1×5）强度与差分干涉图堆栈 | 1000 × 500 × 20 | ~103 MB | ~115 MB |
| [`DSIpro2.0_data_SL.zip`](https://github.com/lsmijiang/DSIpro2.0/releases/download/V2.0/DSIpro2.0_data_SL.zip) | 单视强度与差分干涉图堆栈 | 1000 × 2500 × 20 | ~491 MB | ~575 MB |

下载其中一个或两个压缩包并解压到 `data/` 目录下，目录结构应为：

```text
DSIpro2.0/
├── code/
└── data/
    ├── ML/
    │   ├── DIFF/
    │   └── MLI/
    └── SL/
        ├── DIFF/
        └── MLI/
```

使用 SNAP、ISCE 等其他 InSAR 软件预处理数据的用户，可参考[英文用户手册表 1](DSIpro_English_Manual.md#1-input-and-output)准备强度和差分干涉堆栈。

---

## 快速开始

1. 克隆仓库并按上述说明下载解压测试数据到 `data/`。
2. 在仓库根目录打开 MATLAB 并切换到 `code/` 目录：

```matlab
cd code
```

3. 运行示例脚本：
   - **`example_A`**：同质点选取、固定窗口 vs 自适应无偏相干估计、自适应相位处理与去斑（同时演示 `ML` 和 `SL` 数据）。
   - **`example_B`**：单视相位优化、DS 候选点选取与空间网络优化（若当前目录缺少 `data_list` 和 `param_list` 会自动生成）。

> **内存提示**：完整运行单视流程约需 1.9 GB MATLAB 工作区内存；处理更大影像时可在 `param_list` 中调整 `pl_blksize` 分块处理（详见手册）。

---

## 与 DSIpro 1.0 的关系

`DSIpro2.0` 是 [`DSIpro1.0`](https://github.com/lsmijiang/DSIpro1.0)（原 SHPS-InSAR）的升级版本。相比 v1.0，v2.0 新增了多视数据支持、时序相位优化（`PhaseLinking`）、空间网络优化（`DsC2Spat`）以及基于参数文件的分块 I/O（`parmslist_generator`）。建议新用户直接使用 `DSIpro2.0`。

---

## 引用方式

可直接点击 GitHub 右侧的 **Cite this repository** 按钮（由 [`CITATION.cff`](CITATION.cff) 提供支持），或引用以下相关论文：

```bibtex
@article{jiang2020distributed,
  title   = {Distributed Scatterer Interferometry With the Refinement of Spatiotemporal Coherence},
  author  = {Jiang, Mi and Monti-Guarnieri, Andrea},
  journal = {IEEE Transactions on Geoscience and Remote Sensing},
  volume  = {58},
  number  = {6},
  pages   = {3977--3987},
  year    = {2020},
  doi     = {10.1109/TGRS.2019.2960007}
}

@article{jiang2015fast,
  title   = {Fast Statistically Homogeneous Pixel Selection for Covariance Matrix Estimation for Multitemporal {InSAR}},
  author  = {Jiang, Mi and Ding, Xiaoli and Hanssen, Ramon and Malhotra, Rakesh and Chang, Ling},
  journal = {IEEE Transactions on Geoscience and Remote Sensing},
  volume  = {53},
  number  = {3},
  pages   = {1213--1224},
  year    = {2015},
  doi     = {10.1109/TGRS.2014.2336237}
}

@article{jiang2014hybrid,
  title   = {Hybrid Approach for Unbiased Coherence Estimation for Multi-Temporal {InSAR}},
  author  = {Jiang, Mi and Ding, Xiaoli and Li, Zhiwei},
  journal = {IEEE Transactions on Geoscience and Remote Sensing},
  volume  = {52},
  number  = {5},
  pages   = {2459--2473},
  year    = {2014},
  doi     = {10.1109/TGRS.2013.2261996}
}
```

---

## 联系方式

- **作者**：蒋弥（Mi Jiang），中南大学（Central South University）
- **邮箱**：[jiangmi@csu.edu.cn](mailto:jiangmi@csu.edu.cn)
- **问题与建议**：欢迎在 [GitHub Issues](https://github.com/lsmijiang/DSIpro2.0/issues) 反馈。

---

## 许可证

本项目采用 [GNU General Public License v3.0](LICENSE) 协议开源。
