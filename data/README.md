# Test Data Directory

The Sentinel-1 test datasets (20 acquisitions over Enshi, Hubei, China, in GAMMA format) are hosted in [GitHub Releases (`V2.0`)](https://github.com/lsmijiang/DSIpro2.0/releases/tag/V2.0) to keep the Git repository lightweight:

- **`DSIpro2.0_data_ML.zip`** (~103 MB): 5-look (1×5) intensity and differential interferogram stacks (`1000 × 500 × 20`)
- **`DSIpro2.0_data_SL.zip`** (~491 MB): single-look intensity and differential interferogram stacks (`1000 × 2500 × 20`)

Download and extract the archive(s) directly into this `data/` folder so the resulting structure is:

```text
data/
├── ML/
│   ├── DIFF/
│   └── MLI/
└── SL/
    ├── DIFF/
    └── MLI/
```

Then run `example_A` or `example_B` from the [`../code/`](../code/) directory.
