# SemiSL_Seg3D_LaserMix (S validation failed - help wanted)

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.segmentation` |
| Learning paradigm (method) | semi_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **fail**, seed repeats 0/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

> **Status: S validation failed.** In our short first-pass check this model did not converge, or did not beat
> the trivial reference below. The code and the result are published so that the attempt is visible; this is
> not yet a working reference implementation.

## What failed

- Verdict: **fail** - not above the reference: 10 % supervised
- val point mIoU (4 classes): **0.4965** (reference: 0.5887)
- Training loss, first 10 % -> last 10 % of steps: 0.35138 -> 0.03407
- Our setup is a small, simplified benchmark with a fixed budget and no tuning (see the docstring of the
  script in `code/`), so the cause may be our simplification rather than the method.

## Help wanted: making it converge

Have you trained this model successfully, or can you see what our setup is missing? We would be glad to hear
from you. Please open an **issue** or a **pull request** with:

- the settings (learning rate, schedule, batch size, number of steps) or code changes that made it converge,
- the data you used and the result you obtained,
- any known pitfalls of the method.

Contributions that reach a pass will be credited in this README.

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI object LiDAR scans, 4 classes from the 3D boxes |
| Verdict | **fail** - not above the reference: 10 % supervised |
| Metric | val point mIoU (4 classes) = **0.4965** (reference: chance / trivial baseline = 0.5887) |
| Training loss, first 10 % → last 10 % | 0.35138 → 0.03407 |
| Compute | 0.9 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 0/4 pass |

![training loss](results/curve.png)

## Notes

LaserMix (Kong et al. 2023): labelled and unlabelled scans interlaced by laser inclination bands, EMA teacher pseudo labels (0.9), consistency of the mixed scans; 10 % of the scans labelled; class IoU [0.968, 0.634, 0.289, 0.094], reference [0.979, 0.629, 0.489, 0.258]; 8000 steps, batch 8; peak VRAM 9.3 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/scene4.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/scene4.py --model lasermix
python - <<'EOF'
import json; print(json.load(open("runs/scn4_lasermix/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
