# EstiScore v1.1.4

Evaluate repeated predictions of a binary outcome that is constant within each participant.
Choose eligible visits, then compare specimen weighting (A), equal participant weights
across specimens (E) and personal means (C). The corresponding ensemble rules are B, E_B and D.
Paired comparisons use the same participant draws.

The [EstiScore repository](https://github.com/liang110/EstiScore) includes the evaluator
(`estiscore.py`), the cluster-weight generator (`generate_cluster_weights.py`), the JSON Schema,
a six-person worked example and 87 automated tests. The code is available under the [MIT licence](LICENSE).

## 1. Run the six-person example

Start in the software root with Python 3.10 or later in an active virtual environment.
The study extra includes the workbook reader. This example needs no workbook or archives.
The commands score all six rules, including A, E and C, and compare all visits with first specimens.
The rejection check succeeds only if Rule 3 rejects a probability of 1.5.

```sh
python -m pip install ".[study]"
generate-cluster-weights --predictions examples/predictions.csv --direction DemoSrc_to_DemoTarget --draws 200 --seed 20261212 --output results/weights.csv --manifest results/weights.json
python -c "import json; d=json.load(open('examples/declaration.json')); d.update(eligibility='earliest_retained',assessment_time='at_first_retained_collection'); json.dump(d,open('results/first.json','w'))"
estiscore --declaration examples/declaration.json --predictions examples/predictions.csv --order examples/order.csv --weights results/weights.csv --weights-manifest results/weights.json --baseline-declaration results/first.json --output results/scores.csv --contrasts-output results/contrasts.csv --ranking-output results/rankings.csv --window-contrasts-output results/windows.csv
python -c "from pathlib import Path; import subprocess as s; p=Path('results/bad.csv'); p.write_text(Path('examples/predictions.csv').read_text().replace('0.9375','1.5',1)); r=s.run('estiscore --declaration examples/declaration.json --predictions results/bad.csv --order examples/order.csv --weights results/weights.csv --validate-only'.split(),capture_output=True,text=True); print(r.stderr.splitlines()[-1]); raise SystemExit(0 if r.returncode and 'Rule 3' in r.stderr else 1)"
```

The synthetic example has six people, two models and two runs. Expect 72 score rows,
108 contrasts and 45 ranking rows. The example retains 200 draws after rejecting eight one-class candidates.

For S15a, add `brier_skill_score` to the six metrics and use the original participants
once each for the point estimates. Match model, object and metric, then compare
`float(point).hex()` in memory with `evaluator_hex` before writing CSV. Ranking uses the requested members of `roc_auc`,
`ap_std_05` and `brier`. If none is requested, ranking uses all requested metrics.

### Decompose follow-up by group (Figure 4e and Supplementary Protocol S1C)

```sh
python scripts/group_contrasts.py --demo --output results/groups.csv
python scripts/group_contrasts.py --declaration examples/declaration.json --predictions examples/predictions.csv --order examples/order.csv --weights results/weights.csv --weights-manifest results/weights.json --output results/own.csv
```

Each command writes 192 rows. The example CSVs contain at most two visits per control.
`--demo` adds a third visit to control u4 in memory. The table shows the difference in control-only AUROC changes (Model_1 minus Model_2, percentage points).

| Output | `input_mode` | Specimens | C `mean_total` | C `median_total` | D `mean_total` | D `median_total` |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| `groups.csv` | `demo` | 11 | +5.56 | −11.11 | +38.89 | 0.00 |
| `own.csv` | `files` | 10 | −13.89 | −13.89 | 0.00 | 0.00 |

Supply `retained_order` and declare both C and D, `roc_auc` and `percentile_95`.
For controls alone, keep first case scores. Add `window` to `mean_step` or
`median_step` to obtain `mean_total` or `median_total`. With first control scores,
`case_only` equals `case_window + case_averaging`. For personal means in both groups,
`joint = mean_total + case_only + interaction = joint_window + joint_averaging`.
For Model_2 in the demo on C, both single-group changes are zero. AUROC rises
from 0.6944 to 0.7500 with both means, giving a +5.56 pp interaction.

Read the case reference before comparing fields. In the demo and Table S12w, mean_total keeps first case scores and changes controls from first scores to means (A_FM − A_FF). This equals first_total in Table S12s. For Nielsen-full L2 minus MLP under C, the contrast is +12.41 pp. In Table S12s, mean_total holds case means fixed (A_MM − A_MF), giving +8.02 pp. In the demo, mean_minus_median equals control_mean − control_median, the opposite sign to the gain from switching to medians. `absolute_reduction`
compares their magnitudes. `C_minus_D` pairs the same draws across paths.
Use `input_mode` to distinguish the examples. Both have the same declaration
digest. Each output records eligibility, assessment time, calendar limit, counts
and runs. The examples have eight generation rejections, zero input rejections
and 200 valid draws. Without a manifest the generation count is blank.

### Input checks

- Use unique headers, finite decimal probabilities in [0, 1] and nonempty identifiers
  without surrounding whitespace. Include every model, run and specimen before visit filtering. Compare against an independent roster to detect specimens missing from all runs.
  Use `--validate-only` to check the inputs without writing scores.
- For restricted eligibility, supply `--order` with the declared key. Days must be
  nondecreasing by rank when both fields are present. Calendar limits are inclusive.
  In Python, use `json.loads(text, parse_float=Decimal)` and preserve decimal days.
- Supply a nonnegative integer count for each participant and draw, including zeros. Each draw must sum to U, the eligible roster size.
  Numeric draw IDs such as 0 and 00 refer to the same draw. A stratified draw must
  preserve both class sizes. The manifest checks the roster, labels, direction and
  multiplicities. The CLI also verifies the file digest.
- For paired windows, supply `--baseline-declaration` and `--order`. Match endpoints,
  positive class, eligible participants, ordered models and runs. Include a common
  metric and either C with E or D with E_B. Use distinct paths for each output.
  The optional `--window-contrasts-output` names the paired CSV.

## 2. Check the workbook without archives

Replace TABLES.xlsx with the path to `EstiScore_Supplementary_Tables_S1_S21.xlsx`.

With Supplementary Data alone, scripts/reproduce_figure4.py recomputes 69 paired estimates and 138 interval limits for Figures 4a,b,e and S7b from S10d and compares them with S10e, S12m, S12s and S12w. It checks paired day-14 and day-90 contrasts (S12k, S12n, S12aa, S12ab) and verifies point rankings for 45 pairs, top-five overlap and saved winner events in Figure S7g (S19f–j, S19l). It also checks internal consistency in S19k, S12p, S4/S6/S6a, S16a and S21c. This check does not reconstruct Figures 4c,d or S7c–f or derive within-draw winners from specimen predictions.

```sh
python scripts/reproduce_figure4.py TABLES.xlsx
```

- **Days 14 and 90.** S12ab covers the same 91 cases and 27 controls. Row 0 contains
  the observed AUROCs. Subtract the day-14 value from the day-90 value within
  each draw for C, E and C minus E. The checker takes the 2.5th and 97.5th
  percentiles and compares S12k with S12n across all 18 combinations.
  `window_row` is local to S12ab.
- **Selection.** S19g–j cover 45 within-source pairs. Signed and absolute reductions
  for Nielsen-full L2 minus MLP differ in 134 draws on C and 81 on D. The named-pair
  intervals omit selection. A shared digest binds S10d and S19j across paths.
  The checker verifies the recorded maxima, ties and overlap counts. Recomputing
  winners from specimen scores or regenerating stratified limits requires S10a inputs.
- Other checks cover the five feature fits in S6a, site omissions, repeat sampling
  and S21c skill counts.

## 3. Recompute from specimen predictions

The corresponding authors provide the specimen prediction registry, visit-order table, shared participant weights, HMP2 site mapping (hmp2_sites.csv), upstream training scripts and SIAMCAT export scripts upon reasonable request under the source studies’ access terms (Supplementary Protocol S1C). Specify the tables and intended use.

Put `master_prediction_registry.csv.gz`, `master_specimen_order.csv` and
`master_shared_weights_2000.csv.gz` in `inputs/`. Preserve the original bytes for
digest checks. Only the study archive reader restores omitted zero weights automatically.


```sh
python scripts/analysis.py --archive inputs --output results/analysis
python scripts/reproduce_figure4.py TABLES.xlsx --results results/analysis
python scripts/benchmarks.py --archive inputs --output results/checks --workbook TABLES.xlsx
```

With the first three Table S10a archives, scripts/analysis.py regenerates 21 core tables. Run scripts/reproduce_figure4.py with --results results/analysis to compare S10d, S12k, S12m–o, S12s–z, S12aa, S12ab, S19f–j and S19l against the workbook. Adding --sites inputs/hmp2_sites.csv to analysis.py extends the comparison to S19k and five single-site omissions in S12p. The automated CSV comparison excludes “Omit both MGH sites” because analysis.py outputs single-site omissions. Run scripts/benchmarks.py to recompute and check S12l and S15c.

For S12k the script restricts each 130-person draw to 118 early contributors and renormalizes weights by Equation (S5), equivalent to within-class normalization for AUROC. S12i resamples each eligible roster directly. The absolute tolerance is 1e-10. “Omit MGH” excludes the adult site only. The five fits in S6a require separate prediction files listed in S10a. Keep study inputs and results outside version control.

## Tests and study code

The dev extra includes pytest. Table S1 lists the study environment. The evaluator implements the mid-p rule in Supplementary Methods S3.
