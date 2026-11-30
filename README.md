# Comparative Study of Hard and Soft Constraint PINNs for Mechanical Vibration Modelling

Gilroy Eldwen Yo, Laurentius Andre Cornelis Rudolf Huizen, and Pranowo  
Faculty of Industrial Technology, Universitas Atma Jaya Yogyakarta

This repository contains the notebooks used to compare two ways of enforcing initial conditions in physics-informed neural networks (PINNs). The soft formulation adds initial-condition penalties to the training loss. The hard formulation embeds the initial conditions in the network output. Each benchmark uses the same ten seeds for both formulations, giving 60 runs across three benchmarks.

## Notebooks

| Notebook | Contents |
| --- | --- |
| [cannon_recoil.ipynb](./cannon_recoil.ipynb) | Critically damped, single-degree-of-freedom benchmark. |
| [forced_3dof.ipynb](./forced_3dof.ipynb) | Harmonically forced three-degree-of-freedom system in steady state. Reports displacement and velocity errors across all three physical coordinates. |
| [forging_hammer.ipynb](./forging_hammer.ipynb) | Underdamped, single-degree-of-freedom impact benchmark. |
| [GENERATE_ALL_10SEED_PLOTS.ipynb](./GENERATE_ALL_10SEED_PLOTS.ipynb) | Reads saved predictions and training histories to produce the displacement, velocity, and loss plots for Figures 3 and 4. |

## Inspect the reported results

Open the three benchmark notebooks to inspect their saved outputs. The first two code cells contain the soft and hard runs, respectively. Each records prediction errors and training time for seeds `11, 22, 33, 44, 55, 66, 77, 88, 99, 111`. The third cell summarizes the paired runs. The fourth cell explores an additional variant, `HARD_STRONG_IC_T2`, outside the soft–hard comparison in Table 4.

| Paper result | How to interpret the notebook output |
| --- | --- |
| Table 3. RK4 time-step refinement | The benchmark notebooks include RK4 reference calculations. The four notebooks do not contain the complete refinement table at all published step sizes. |
| Table 4. Prediction errors and training times | The records for the 60 primary runs reproduce the reported means and sample standard deviations. The summary cells print raw paired Wilcoxon p-values. The paper applies Holm correction across displacement error, velocity error, and training time within each benchmark, and reports rank-biserial effects using soft minus hard. |
| Figure 3. Displacement and velocity | Curves show the mean across ten seeds with bands of ±1 sample standard deviation. The plotting notebook includes all three physical coordinates for the forced system. |
| Figure 4. Training loss | Curves show the geometric mean of the weighted equation-residual loss over normalized recorded progress. For all 60 runs, the plotting notebook reports that no distinct L-BFGS history entries remained after checking for duplicate records. The displayed curves therefore end at the last recorded Adam point, even though training also used L-BFGS. |

## Regenerate the figures from saved data

The notebooks retain their displayed outputs. To regenerate the plots, obtain the original per-seed prediction arrays and loss histories. These files are stored separately from the notebooks and are available from the corresponding author, Gilroy Eldwen Yo, upon reasonable request.

1. Place the four notebooks in the same directory as `artifacts_cannon_recoil/`, `artifacts_forced_3dof_steady_state/`, and `artifacts_forging_hammer/`. Each case directory should contain `soft/` and `hard/`, each with ten prediction files in `predictions_npz/` and ten loss-history files in `histories_json/`.
2. From that directory, open [GENERATE_ALL_10SEED_PLOTS.ipynb](./GENERATE_ALL_10SEED_PLOTS.ipynb) in Jupyter and run its code cell. Plotting requires NumPy and Matplotlib. Install Times New Roman locally to match the figure typography.
3. Open `paper_figures_450dpi/` for the 450 dpi PNGs and PDFs. The notebook writes a prediction figure and a loss figure for each case, plus one combined loss figure.

## Training environment

The training notebooks use DeepXDE with the PyTorch backend, followed by analysis with NumPy, pandas, SciPy, and Matplotlib. Their saved kernel metadata records Python 3.12.6. The two single-degree-of-freedom experiments used CUDA and float32. The forced three-degree-of-freedom experiment used CPU and float64. Training times in Table 4 refer to those archived runs.

For a fresh training run, use a separate working directory. The two primary training cells default to `FORCE_RETRAIN = True` and can overwrite saved results. The forging-hammer and forced three-degree-of-freedom summary cells also use identical CSV filenames in `paper_figures/`; keep their exported summaries in separate directories.
