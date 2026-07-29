# AEDDA

Official repository for **Attention-Enhanced Dual-Direction Domain Adaptation for Emergency-Oriented Cross-Domain Multi-Hazard Disaster Classification**.

## Overview

AEDDA is a semi-supervised domain adaptation framework for multi-hazard remote-sensing classification when only a few labeled target-domain samples are available. It is designed for domain shifts caused by heterogeneous sensors, spatial resolutions, geographic backgrounds, and disaster events.

The framework contains three coordinated components:

1. **Attention-enhanced feature extraction** suppresses disaster-irrelevant background responses.
2. **Global Distribution Alignment (GDA)** uses CORAL-based covariance alignment between a joint labeled reference distribution and unlabeled target features.
3. **Class-adaptive Dual-reliability Weighted Prototype Alignment (CDA)** combines class-adaptive entropy screening, source-prototype consistency, dynamic memory banks, and reliability-weighted prototype updates.

The benchmark contains six scene-level classes: earthquake, wildfire, flood, hurricane, landslide, and no-disaster. Experiments use four domains derived from WorldView-3, GeoEye-1, Sentinel-2, and xBD imagery.

## Release status

This repository is being organized as a reproducible public release. The current public assets provide:

- an environment specification;
- dataset access and organization guidance;
- citation metadata; and
- repository safeguards that prevent accidental commits of imagery, checkpoints, and experiment outputs.

The cleaned training and evaluation implementation is **not yet included in this repository snapshot**. It will be released only after the final AEDDA implementation has been separated from historical experimental code and validated against the reported configuration.

## Data access

The current code-and-data package is available through Baidu Netdisk:

- Link: <https://pan.baidu.com/s/1RIPYUbYsHrtkUAZHj0-yWA?pwd=b36n>
- Access code: `b36n`

Please consult [docs/DATASET.md](docs/DATASET.md) before using the data. The repository does not redistribute raw satellite imagery through Git.

## Environment

The experiments were developed with Python 3.8 and PyTorch.

```bash
conda create -n aedda python=3.8
conda activate aedda
pip install -r requirements.txt
```

The dependency file records the legacy experimental environment. A modernized environment will be added together with the validated source release.

## Expected data layout

```text
data/
├── WorldView3/
├── GeoEye1/
├── Sentinel2/
└── xBD/
```

Each domain should contain class folders or split files that map image paths to integer labels. Keep all local paths relative to the repository root.

## Reproducibility checklist

The complete release is intended to provide:

- [ ] training and evaluation entry points;
- [ ] AEDDA model, GDA, and CDA implementations;
- [ ] class-balanced few-shot split generation;
- [ ] configuration files for the 12 transfer tasks;
- [ ] random-seed and repeated-run controls;
- [ ] computational profiling scripts; and
- [ ] optional pretrained checkpoints with checksums.

## Relationship to BSCA

AEDDA and BSCA share the high-level objective of cross-domain prototype alignment. AEDDA is formulated for emergency-oriented multi-hazard adaptation and introduces joint-reference covariance alignment, class-adaptive entropy-prototype reliability assessment, reliability-weighted target prototypes, and attention-guided feature refinement. The BSCA project is available at <https://github.com/hw2hwei/BSCA>.

## Citation

If you use this repository, please cite it using the metadata in [CITATION.cff](CITATION.cff). The final journal citation and DOI will be added after publication.

```bibtex
@misc{liu2026aedda,
  title  = {AEDDA: Attention-Enhanced Dual-Direction Domain Adaptation},
  author = {Liu, Xingrui and Gao, Zhi and Chen, Boan and Ao, Wei and Ye, Yu and Hu, Yixuan and Xu, Qile and Xiao, Rui},
  year   = {2026},
  url    = {https://github.com/luxury-ray/AEDDA}
}
```

## License

No open-source license has been granted yet. All rights are reserved until a `LICENSE` file is added by the copyright holders.
