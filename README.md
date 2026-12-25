# PLAN_Classic_DStarLite

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `planning.path_motion_planning` |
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
| Data | random grid maps generated in the code |
| Verdict | **pass** - fewer expansions than A* from scratch at equal path cost |
| Metric | expansions / A* from scratch (lower is better) = **0.5411** (reference: chance / trivial baseline = 1.0) |
| Compute | CPU, seed 777 |
| Seed repeats (778-781) | 4/4 pass |


## Notes

D* Lite (Koenig & Likhachev 2002), optimised version with key modifier, own Python implementation; 100 maps, 2069 replans, goal reached 100/100, 0 cost mismatches, 40454 vs 74760 expansions; 2 s CPU; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/nb_plan.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/nb_plan.py --model dstar_lite
python - <<'EOF'
import json; print(json.load(open("runs/nbp_dstar_lite/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
