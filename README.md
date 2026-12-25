# CALIB_IMU_AllanVariance

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `state_spatial.state_estimation` |
| Learning paradigm (method) | non_learning |
| Role | non-learning baseline (counted apart from the models, decision 41) |
| weights_origin | not_applicable (non-learning) |
| evidence_level | not_applicable |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 5).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | non-learning algorithm |
| Data | simulated gyroscope recordings |
| Verdict | **pass** - below the plain standard deviation estimate |
| Metric | angle random walk relative error (lower is better) = **0.0107** (reference: chance / trivial baseline = 0.0267) |
| Compute | CPU, seed 777 |
| Seed repeats (778-781) | 4/4 pass |


## Notes

Overlapping Allan deviation (IEEE Std 952), own numpy implementation; angle random walk from the -1/2 slope, rate random walk from the +1/2 slope; simulated gyroscopes; 20 gyroscopes, rate random walk relative error 0.161, largest difference to allantools 1.6e-12; 2 s CPU; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/cb_calib.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/cb_calib.py --model allan
python - <<'EOF'
import json; print(json.load(open("runs/cbc_allan/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
