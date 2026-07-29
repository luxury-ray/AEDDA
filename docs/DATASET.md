# Dataset preparation

## Scope

The AEDDA benchmark is organized for cross-domain scene-level classification with six classes:

1. earthquake;
2. wildfire;
3. flood;
4. hurricane;
5. landslide; and
6. no-disaster.

The four experimental domains are derived from WorldView-3, GeoEye-1, Sentinel-2, and xBD imagery. Users are responsible for complying with the terms of the original imagery providers.

## Current package

The current package is available through Baidu Netdisk:

- <https://pan.baidu.com/s/1RIPYUbYsHrtkUAZHj0-yWA?pwd=b36n>
- Access code: `b36n`

Large imagery archives, model checkpoints, and generated features must not be committed to this Git repository.

## Recommended directory structure

```text
data/
├── WorldView3/
│   ├── earthquake/
│   ├── wildfire/
│   ├── flood/
│   ├── hurricane/
│   ├── landslide/
│   └── no_disaster/
├── GeoEye1/
├── Sentinel2/
└── xBD/
```

Use relative image paths in all split files. Do not publish machine-specific absolute paths.

## Few-shot protocol

For each transfer task, the target-domain support set should be sampled independently from the target training pool and remain disjoint from the target test set. Class-balanced support sets should be generated for the 1-, 3-, 5-, and 10-shot settings. Record the random seed and support-set manifest for every repeated run.

The validated source release will add machine-readable manifests for the reported transfer tasks after the data licenses and file paths have been checked.
