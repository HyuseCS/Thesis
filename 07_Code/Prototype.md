# Prototype: Chapter III pipeline and coaching tool

Pointer note for the prototype repo. The code is not copied here (see [[AGENTS]] §0 Repos).

- Repo: `seodowa/simracing-perf-optimization-extended-ml-ea`, cloned at `~/Desktop/4th Year/simracing-perf-optimization-extended-ml-ea`.
- This note follows `origin/main` at `284c39d` (2026-12-13). The committed results were last written in `444146c` (2026-12-13, brake-event cleaning). After `444146c`, only UI files changed, so the results come from the current pipeline code.
- The local clone is on branch `prototype-ui` (`f63d35e`), which is behind `main`. Read results with `git show origin/main:<path>`, or switch the clone to `main` first.
- The repo implements Chapter III of the paper (`thesis-paper@c8047dd:main.tex`). Its rule is "The pipeline MUST implement Chapter III ... as written" (`prototype@f63d35e:.stratum/constitution.md`, Principle I).
- Citation form: `prototype@<commit>:<path>`.

## 1. Pipeline map

Source: `prototype@284c39d:README.md`, file table and prototype section.

| File | Chapter III section | Role |
| :--- | :--- | :--- |
| `config.py` | all | Every setting, each with its source |
| `step1_preprocessing.py` | C.1 to C.5 | Load CSV, brake-event cleaning, order 19 microsectors, lap filter, 70/30 driver split, min-max gene scaling, CV table |
| `step2_stratification.py` | D | K-Means on lap time, k = 3, Fast reference from Fast-cluster training laps |
| `step3_feature_selection.py` | E | Pearson filter, screening XGBoost, TreeSHAP, top K = 10 |
| `step4_surrogate.py` | F | Surrogate (Eq. 3.3), grid search in driver-grouped 10-fold CV, test metrics, lap rollout and $\varepsilon$ (Eq. 3.4), optional external test |
| `step5_ga_fitness.py` | G | Hojaji et al. (2026) GA in DEAP, penalty P (Eq. 3.7), coupled (Eq. 3.5, 3.6) and independent (Eq. 3.8) fitness, support constraint (Eq. 3.9), lap closure (Eq. 3.10), Deb's feasibility rule |
| `step6_comparison.py` | H, G.7 | 30 paired seeds, common-judge re-scoring, Wilcoxon, Holm, uncertainty band (H.5), plausibility (H.6), scoring of recorded laps (H.7), coaching targets |
| `main.py` | all | Runs steps 1 to 6, writes `results/` and `prototype_bundle.pkl` |
| `coach.py`, `coaching_algorithm.py` | G.8 | Coaching report for one driver from their own laps |
| `app.py`, `home_page.py`, `coach_page.py`, `workspace.py`, `track_map.py`, `track_lines.py`, `track_charts.py`, `coach_runs.py` | none | Streamlit UI: Train model page, Coach page with a MoTeC-style workspace (track map with estimated car positions, brake zones and racing lines, synced traces, saved runs) |

The input is the raw `segment level data behaviour.csv` of Hojaji et al. (2024b). Step 1 applies the lap filter itself (`prototype@284c39d:README.md`, "How to run").

**Brake-event cleaning** (`444146c`, `prototype@284c39d:README.md`, "Brake-event cleaning"). Step 1 sets brake length, brake duration and trail-braking duration to 0 in every row where the brake pedal is never pressed. In microsector 19 (Str 0-1 (Start)), 312 of 826 rows had brake values with no pedal press. In 88 % of them, the values equal the same lap's microsector 1. These rows appeared on 88 % of the fastest-quartile laps against 21 % of the others, so the surrogate used them as a marker of a fast lap. 49 more rows in other microsectors were affected. `main.tex` describes the same rule in Chapter III, Sec. C.

The track outline and the theoretical race line in the UI come from the TUMFTM racetrack-database (LGPL-3.0). Positions inside a microsector are estimates, because the data hold one row per microsector (`prototype@284c39d:README.md`).

## 2. Results of the committed full run

Source for every number: `prototype@444146c:results/summary.json` unless stated. Not a `--quick` run (`quick_mode: false`). The run included the grid search (72 settings x 10 driver-grouped folds, `prototype@444146c:results/run_log.txt`, Step 4). The run date is not recorded in the log. The commit date is 2026-12-13. `runs/` is gitignored and holds `--quick` runs only, so no numbers come from it.

**Data and split**

| Item | Value |
| :--- | :--- |
| Laps, raw file | 826 laps, 166 drivers |
| Removed | 5 lap-time mismatches, 4 standing starts, then 4 laps with \|z\| > 3 |
| Valid laps | 813 laps, 164 drivers |
| Train / test | 115 drivers, 575 laps / 49 drivers, 238 laps |
| Clusters (k = 3) | Fast 392 laps (85.047 to 94.572 s, 271 train), Medium 273, Slow 148 |
| Pearson filter | 18 of 18 candidates pass (`prototype@444146c:results/run_log.txt`, Step 3) |
| Selected KPIs, rank order | throttle_mean, brake_mean, abs_steer_mean, brake_duration, abs_steer_max, throttle_duration, steering_reversal_rate, steer_peak_time, throttle_release, brake_length |

**Surrogate (relative time target)**

| Test set | Microsector time MAE, R² | Exit speed MAE, R² |
| :--- | :--- | :--- |
| All test laps | 0.153 s, 0.965 | 4.48 km/h, 0.939 |
| Fast-cluster test laps | 0.071 s, 0.997 | 2.81 km/h, 0.971 |

| Lap rollout | Lap-time MAE | R² |
| :--- | :--- | :--- |
| All 238 test laps ($\varepsilon$) | 2.013 s | 0.828 |
| 121 Fast-cluster test laps | 0.874 s | 0.721 |

Hyperparameters chosen by the grid search: max_depth 7, learning_rate 0.03, n_estimators 1000, subsample 0.8, min_child_weight 1.

**GA ablation, 30 paired seeds, 200 generations, 190 genes**

| Item | Value |
| :--- | :--- |
| Median re-scored lap time, coupled / independent | 85.991 s / 86.753 s |
| Median paired difference (independent minus coupled) | 0.666 s (IQR 0.735 s) |
| Wilcoxon p; rank-biserial | 6.5e-6; 0.959 |
| Median difference > $\varepsilon$ (2.013 s) | no |
| Meaningful (H.3 rule) / robust in all 10 fold models | no / no (0 of 10 fold models meaningful) |
| Seeds where coupled is faster in all 10 fold models | 17 of 30 |
| Median overstatement gap, coupled | 0.967 s |
| Targets changed after Holm (of 190) | 23 |
| Lap closure within tolerance (5.59 km/h) | 30 of 30 runs, both variants |
| Median fitness gain over generation 0, coupled / independent | 0.124 s / 0.104 s |
| Coupled best laps below the fastest recorded microsector times | median 1 microsector, 0.010 s |

**Scoring of recorded test laps (H.7), Fast cluster, 121 laps**

| Fitness function | Lap-time MAE | Spearman with recorded |
| :--- | :--- | :--- |
| Coupled | 0.888 s | 0.853 |
| Independent | 1.335 s | 0.694 |

The coupled function is closer on 79 of 121 laps (Wilcoxon p = 2.7e-7). On all 238 test laps the MAE is 2.069 s for coupled and 4.394 s for independent.

**Reading.** With the feasibility constraints on, the coupled variant is faster in the paired test, but the median difference (0.666 s) is smaller than $\varepsilon$ (2.013 s) and smaller than the Fast-cluster rollout error (0.874 s). By the H.3 rule the ablation difference is not meaningful. The coupled fitness is more accurate at scoring recorded laps. Filed as [prototype issue #5](https://github.com/seodowa/simracing-perf-optimization-extended-ml-ea/issues/5).

## 3. Coaching prototype (G.8)

Source: `prototype@6160eab:coach_report/coach_summary.json` and `coach_report.txt`. This example report was made on 2026-12-03, before the brake-event cleaning, and was not re-run on `main`. Its numbers come from the older model.

- Example driver: held-out test driver D_071, 8 of 8 laps used, out-of-range share 0.0.
- Reference lap D_071 Lap 2: recorded 96.094 s, chained 96.846 s.
- Optimized lap (seed 24): chained 85.907 s. Predicted gain 10.940 s, larger than $\varepsilon$.
- Largest predicted gains: microsector 14 Turn 7 (+1.194 s), 15 Str 7-8 (+1.117 s), 16 Turn 8 (+1.046 s).
- The optimized lap does not depend on the driver. Only the reference lap does. A start from the driver's own laps was tested and dropped: on D_071, 0 of 30 runs met the constraints in 200 generations, because only 2 of 238 test laps satisfy S + C = 0 (`prototype@284c39d:README.md`, coach section).
- The advice is judged by the surrogate only and has not been driven in ACC (`prototype@284c39d:README.md`).

## 4. Where AGENTS.md §0 disagreed with main.tex and the prototype

The table shows the 2026-10-24 state of §0. On 2026-12-15 §0 was synced with `main.tex` for the first five rows. The input-file row is still open.

| Item | AGENTS.md §0 | `thesis-paper@c8047dd:main.tex` | Prototype |
| :--- | :--- | :--- | :--- |
| k for K-Means | Elbow and Silhouette | Fixed k = 3 after Hojaji et al. (2026) (Sec. D, line 420) | k = 3 (`config.py`, README choice 1) |
| GA initial population | Random within training KPI ranges | 120 laps drawn from the training laps (Sec. G.2, line 520) | `GA_INITIALIZATION = "recorded_laps"` |
| Feasibility | Gene clipping and penalty P only | Support constraint, lap closure, Deb's rule (Sec. G.6, lines 556 to 572) | `SUPPORT_GUARD`, `LAP_CLOSURE_CONSTRAINT` on |
| Time target | Microsector time | Time relative to the microsector median (Sec. F, line 462) | `SURROGATE_TIME_TARGET = "relative"` |
| Uncertainty band | Not mentioned | 10 fold models as judges (Sec. H.5) | `FOLD_UNCERTAINTY` on |
| Input file | `segment_level_cleaned.csv` | not checked | Raw `segment level data behaviour.csv`, filtered in step 1 |

The lap counts do not disagree. 826 raw minus 9 removals gives the 817 in §0 (pre-\|z\|). The \|z\| filter then gives 813.

`main.tex` line 161 says the stratification "follows that procedure" (Elbow and Silhouette of Hojaji et al. 2024), but line 420 fixes k = 3. This is inside the paper repo. Filed as [thesis-paper issue #1](https://github.com/seodowa/thesis-paper/issues/1).

## 5. Limits stated by the repo

Source: `prototype@284c39d:README.md`.

- No external test set has been run yet (`--external` not given, F.5 skipped; `prototype@444146c:results/run_log.txt`).
- Brake length, throttle duration, time to peak steering and throttle release have no documented unit.
- The README results tables are from older runs and keep their own numbers. Use `results/summary.json`, not those tables.
