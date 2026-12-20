# DSIpro 2.0

**English** | [简体中文](README_zh.md)

A MATLAB toolbox for **Distributed Scatterer Interferometry (DS-InSAR)** time-series analysis — covering statistically homogeneous pixel (SHP) selection, adaptive multilooking, unbiased coherence estimation, speckle reduction, phase linking, and spatial network optimization.

> 📖 **Documentation**: [English User Manual](DSIpro_English_Manual.md) · [中文说明书 (PDF)](DSIpro说明书中文版.pdf)

---

## Key Features

- **Fast SHP selection (`SHP_SelPoint`, `SHP_SelPoint_v2`)**: Supports both **FaSHPS** (analytical rejection region, ~200× faster than KS/AD tests, for single-look data) and **BWS** (for single-look and multilook data).
- **Adaptive multilooking & unbiased coherence estimation (`AdpCohEst`, `BoxCohEst`)**: Reduces coherence bias and variance while preserving spatial resolution of point scatterers.
- **SAR speckle reduction (`DeSpeckling`)**: Intensity despeckling via homogeneous sample averaging.
- **Time-series phase optimization (`PhaseLinking`)**: Reconstructs consistent interferometric phases in low-coherence areas (e.g., vegetated terrain), with block-wise processing for large Sentinel-1 stacks.
- **DS selection & spatial network optimization (`DsC2Spat`)**: Selects DS candidates by SHP count and a posteriori coherence, and optimizes spatial arcs via a shortest-path strategy.

---

## Workflow & Example Results

<p align="center">
  <img src="DSIpro_English_assets/image1.png" alt="DSIpro processing workflow" width="760">
</p>
<p align="center"><em>Processing workflow, core modules, and user commands in DSIpro 2.0.</em></p>

<p align="center">
  <img src="DSIpro_English_assets/figure6.png" alt="Phase linking comparison" width="680">
</p>
<p align="center"><em>Single-look differential interferogram comparison (Enshi, China): (a) original phase, (b) boxcar multilooking, (c) adaptive multilooking, and (d) phase linking.</em></p>

---

## Requirements

- **OS**: Linux or Windows
- **MATLAB**: Tested on R2016a, R2018b, R2020b, and R2021a
- **Required Toolboxes**:
  - Image Processing Toolbox (`padarray`, `fspecial`, `bwlabel`)
  - Statistics and Machine Learning Toolbox (`gaminv`)

---

## Repository Structure

- [`code/`](code/) — MATLAB source code, including demonstration scripts `example_A.m` and `example_B.m`.
- [`data/`](data/) — Directory for placing the downloaded test datasets (see [Test Data](#test-data)).
- [`DSIpro_English_Manual.md`](DSIpro_English_Manual.md) — Detailed English user manual with parameter tables and worked examples.
- [`DSIpro说明书中文版.pdf`](DSIpro说明书中文版.pdf) — Chinese user manual (PDF).

---

## Test Data

To keep `git clone` fast and lightweight, the test datasets are hosted as assets in [GitHub Releases (`V2.0`)](https://github.com/lsmijiang/DSIpro2.0/releases/tag/V2.0).

The datasets consist of **20 Sentinel-1 TOPS acquisitions** (September 2019 – May 2020) over Enshi City, Hubei Province, China, preprocessed in **GAMMA big-endian binary format** (`.rmli`, `.rmli.par`, `.diff`):

| Archive | Description | Image Size | Zip Size | Uncompressed |
| --- | --- | --- | --- | --- |
| [`DSIpro2.0_data_ML.zip`](https://github.com/lsmijiang/DSIpro2.0/releases/download/V2.0/DSIpro2.0_data_ML.zip) | 5-look (1×5) intensity & differential interferogram stack | 1000 × 500 × 20 | ~103 MB | ~115 MB |
| [`DSIpro2.0_data_SL.zip`](https://github.com/lsmijiang/DSIpro2.0/releases/download/V2.0/DSIpro2.0_data_SL.zip) | Single-look intensity & differential interferogram stack | 1000 × 2500 × 20 | ~491 MB | ~575 MB |

Download one or both archives and extract them into `data/` so that the directory layout looks like:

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

Users preprocessing data with SNAP, ISCE, or other InSAR software can prepare intensity and differential interferogram stacks following Table 1 in the [English User Manual](DSIpro_English_Manual.md#1-input-and-output).

---

## Quick Start

1. Clone the repository and download the test data into `data/` as shown above.
2. Open MATLAB in the repository root and switch to `code/`:

```matlab
cd code
```

3. Run the demonstration scripts:
   - **`example_A`**: SHP selection, boxcar vs. adaptive unbiased coherence estimation, adaptive phase processing, and despeckling (runs on both `ML` and `SL` data).
   - **`example_B`**: Single-look phase linking, DS candidate selection, and spatial network optimization (`data_list` and `param_list` are generated automatically if absent).

> **Memory note**: Running the full single-look workflow requires ~1.9 GB of MATLAB workspace memory. Adjust `pl_blksize` in `param_list` to process larger datasets in blocks (see the manual for details).

---

## Relationship to DSIpro 1.0

`DSIpro2.0` is the successor to [`DSIpro1.0`](https://github.com/lsmijiang/DSIpro1.0) (formerly SHPS-InSAR). Compared with v1.0, v2.0 adds multilook dataset support, time-series phase linking (`PhaseLinking`), spatial network optimization (`DsC2Spat`), and block-wise parameter-driven I/O (`parmslist_generator`). New users should start with `DSIpro2.0`.

---

## Citation

You can use GitHub's **Cite this repository** button (powered by [`CITATION.cff`](CITATION.cff)) or cite the relevant papers below:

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

## Contact

- **Author**: Mi Jiang, Central South University
- **Email**: [jiangmi@csu.edu.cn](mailto:jiangmi@csu.edu.cn)
- **Bug reports & questions**: Please open a [GitHub Issue](https://github.com/lsmijiang/DSIpro2.0/issues).

---

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE).
