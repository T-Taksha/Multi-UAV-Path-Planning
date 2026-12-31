# Multi-UAV route optimisation in Bengaluru

How much extra fleet distance is worth travelling to shorten the longest individual route? This single-cell Python notebook compares three ways to assign **7 UAVs to 5 launch sites** while covering **20 targets** in Bengaluru, India.

In Case 1, allowing up to 6% more total distance reduced the longest route from **58.20 km to 48.05 km**. The fleet used 5.14% more distance and the longest route fell by 17.44%.

[Download the complete project](Multi_UAV_Recon.zip?raw=true) · [Open the notebook](Bengaluru_UAV_Three_Phases.ipynb) · [Compare all cases](case_comparison.csv) · [View validation results](validation.csv)

![Comparison of fleet distance and longest route across the three launch configurations](case_comparison.png)

Browse the saved results for [Case 1](Case_1/), [Case 2](Case_2/) and [Case 3](Case_3/). The [complete archive](Multi_UAV_Recon.zip) also includes the original data source and an additional timestamped run.

## What the notebook solves

Every UAV leaves its assigned launch site, visits at least one target and returns to the same site. By default, the fleet must cover each target at least once. The cost of a route includes the return leg.

For a UAV with route distance $L_k$, the two objectives are $f_1 = \sum_k L_k$ and $f_2 = \max_k L_k$.

1. **Minimum total distance.** Find the smallest possible fleet distance $f_1^*$.
2. **Minimum longest route.** Find the smallest possible $f_2$. Several plans can share this value and have different totals.
3. **Compromise plan.** For each allowance $p$, choose the smallest $f_2$ satisfying $f_1 \leq (1+p/100)f_1^*$. Break ties using the smaller total distance.

The notebook tests allowances from 0% to 100% in 5-point steps, then repeats the search within 5 percentage points of the first selection in 1-point steps. It normalises both objectives over distinct, nondominated plans and chooses the point closest to the ideal minimum on both axes. When there are at least three such plans, it excludes the two endpoints.

Google OR-Tools CP-SAT solves the routing models. The default Miller–Tucker–Zemlin (MTZ) constraints prevent disconnected cycles. Single Commodity Flow (SCF) is available for comparison. Fast mode can enumerate candidate routes and use GLOP linear programming bounds to reduce the number of routes considered.

## Dataset and provenance

The dataset uses a 25-node subset of a cached 100-location **Open Source Routing Machine (OSRM)** response for Bengaluru. The five launch sites and twenty targets are experimental roles assigned to sample locations. All three cases use the same directed cost matrix, so the comparison changes only the UAV assignments.

| File | Role |
| --- | --- |
| [road_distance_km.csv](road_distance_km.csv) | Required 25 × 25 matrix. Rows are origins and columns are destinations. Opposite directions can have different costs. |
| [coordinates.csv](coordinates.csv) | Node ID, latitude and longitude for geographic plots. Required with the default settings. |
| [locations.csv](locations.csv) | Node roles, road names, coordinates, map links and original zero-based OSRM indices. |
| [travel_time_seconds.csv](travel_time_seconds.csv) | Travel durations supplied for reference. The solver uses distance only. |
| `source/0822eb8274d0ae39.json` in the ZIP | Original distance and duration arrays used to construct the CSV files. |

To reproduce a matrix entry, look up the two nodes in the `osrm_index_0based` column of `locations.csv`. Use those indices as the row and column of the JSON `distances` array and divide the value in metres by 1,000. The cached data lets the notebook run without a live routing service.

**Sources and attribution**

- YogeshKisslay, [Constraint-Solver_VRP dataset code](https://github.com/YogeshKisslay/Constraint-Solver_VRP/blob/2dcffd6c9d085dfc952243ecf70b9693c39035c4/dataa.py) and [original cached OSRM response](https://github.com/YogeshKisslay/Constraint-Solver_VRP/blob/2dcffd6c9d085dfc952243ecf70b9693c39035c4/cache/osrm/0822eb8274d0ae39.json).
- [OSRM Table service documentation](https://project-osrm.org/docs/v26.4.0/http/#table-service).
- Road data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the Open Database License (ODbL).

**Interpretation.** Road-network distance is a proxy for travel cost. Map arrows show visit order. The model does not estimate flight paths, threat exposure, energy consumption, wind, terrain clearance or airspace constraints. The results are intended for computational comparison.

## System and software

### Development laptop

| Component | Configuration |
| --- | --- |
| Model | MSI Creator M14 A13VE |
| Operating system | Ubuntu 22.04.5 LTS, 64-bit |
| Processor | 13th Gen Intel Core i7-13620H, 16 logical processors |
| RAM | 16.0 GiB |
| Storage capacity | 1.0 TB |
| Graphics reported by Ubuntu | NV197 / Mesa Intel Graphics (RPL-P) |
| Desktop | GNOME 42.9 on Wayland |

### VS Code notebook environment

The development laptop runs the notebook with Ubuntu’s system Python at `/usr/bin/python3` (prefix `/usr`). No environment activation is needed for this interpreter. The Linux kernel is `6.8.0-163-generic` on x86-64 with glibc 2.35.

| Component | Local version | Role |
| --- | --- | --- |
| Visual Studio Code | 1.151.1 (x64) | Notebook editor |
| Python | 3.10.12 | Notebook interpreter, built with GCC 11.4.0 |
| Google OR-Tools | 9.15.6755 | CP-SAT and GLOP |
| NumPy | 2.2.6 | Cost matrix and coordinates |
| Matplotlib | 3.10.9 | Route maps and trade-off plots |
| IPython | 8.39.0 | Display functions |
| ipykernel | 7.3.0 | Python kernel for VS Code |
| jupyter_core | 5.9.1 | Jupyter infrastructure |
| jupyter_client | 8.10.0 | Kernel communication |
| pandas | 2.3.3 | OR-Tools dependency |
| protobuf | 6.33.6 | OR-Tools dependency |
| pip | 26.1.1 | Package installer |

The notebook runs in VS Code using the Python kernel listed above. Neither the `jupyter` metapackage nor the standalone `notebook` application is installed in this kernel.

The local VS Code installation also includes four optional Jupyter add-ons. Their versions are independent of the main Microsoft Jupyter extension.

| Add-on | Version |
| --- | --- |
| Jupyter Keymap | 1.1.2 |
| Jupyter Notebook Renderers | 1.3.0 |
| Jupyter Cell Tags | 0.1.9 |
| Jupyter Slide Show | 0.1.6 |

**Archived results.** The saved Case 1 output records Python 3.12.16 and OR-Tools 9.15.6755. The archived figures record Matplotlib 3.10.8. The versions above describe the current laptop kernel.

To check the editor and extension versions, run these commands in the VS Code terminal.

```bash
code --version
code --list-extensions --show-versions | grep -Ei 'python|jupyter'
```

To inspect the existing laptop environment from the terminal, run `/usr/bin/python3 -m pip show ortools numpy matplotlib ipython ipykernel`.

### Laptop requirements

The solver runs on the CPU. A dedicated GPU, CUDA and a commercial solver licence are unnecessary. The archived configuration uses **16 search workers**. This is a solver setting, not a minimum CPU specification. Start with 4 workers on a smaller laptop and adjust after checking `nproc` and available memory with `free -h`. The project has no measured minimum RAM or disk requirement. Route enumeration can consume more memory as the target count grows.

## Installation on Ubuntu 22.04

Download and extract [Multi_UAV_Recon.zip](Multi_UAV_Recon.zip?raw=true). Open a terminal in the directory containing the notebook and CSV files. Keep the case folders in place to view the saved results.

### 1. Create an isolated environment for a fresh installation

Skip installation if the existing notebook kernel already runs the project. For a new Ubuntu 22.04 setup, use a virtual environment to keep project packages separate from Ubuntu’s system packages.

```bash
sudo apt update
sudo apt install -y python3.10 python3.10-venv
python3.10 -m venv .venv
source .venv/bin/activate
python --version
```

### 2. Install dependencies and register the kernel

Run these commands inside the activated environment. They pin the solver and numerical libraries to the laptop versions and let pip resolve compatible notebook dependencies.

```bash
python -m pip install --upgrade pip
python -m pip install "ortools==9.15.6755" "matplotlib==3.10.9" "numpy==2.2.6" ipython ipykernel
python -m pip check
python -m ipykernel install --user --name uav-routing --display-name "Python (UAV Project)"
```

The notebook's automatic installer checks only for missing OR-Tools and Matplotlib packages. Its fallback ranges are `ortools>=9.10,<10` and `matplotlib>=3.7`. Installing the dependencies first ensures the selected kernel has all required imports.

The Python standard library supplies `csv`, `dataclasses`, `fractions`, `heapq`, `importlib.util`, `math`, `pathlib`, `re`, `subprocess`, `sys`, `time` and `types`. No separate installation is needed for these modules.

### 3. Choose a notebook interface

**VS Code**

1. Install [Visual Studio Code for Linux](https://code.visualstudio.com/docs/setup/linux), the [Python extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python) and the [Jupyter extension](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter).
2. Choose **File → Open Folder** and open the extracted `Bengaluru_UAV_Case_Results` folder.
3. Open `Bengaluru_UAV_Three_Phases.ipynb`. Choose **Select Kernel → Python (UAV Project)**. If needed, browse the available Python environments or Jupyter kernels.

**Jupyter Notebook in a browser**

```bash
python -m pip install notebook
jupyter notebook
```

Open the same notebook and select **Python (UAV Project)**. Only one interface is needed.

## Run the three cases

Each entry in `HOME_SITES` gives the one-based home site number for one UAV. Set the list near the top of the single cell, then press **Shift+Enter**. Repeat once for each case. The notebook runs one case per execution.

| Case | Configuration | Deployment |
| --- | --- | --- |
| 1 | `HOME_SITES = [1, 2, 3, 4, 5, 2, 1]` | All five sites |
| 2 | `HOME_SITES = [1, 1, 1, 1, 1, 1, 1]` | Site 1 only |
| 3 | `HOME_SITES = [1, 1, 1, 3, 3, 5, 5]` | Sites 1, 3 and 5 |

| Setting | Default | Effect |
| --- | --- | --- |
| `METHOD` | `"MTZ"` | Change to `"SCF"` to use flow-based subtour elimination. |
| `FAST` | `True` | Allows candidate route selection during Phase 3. Set to `False` for direct formulation comparisons. |
| `WORKERS` | `16` | Number of CP-SAT search workers. |
| `TIME_LIMIT` | `0` | No explicit time limit per solve. A positive limit can stop the workflow before optimality is proved. |
| `EXACTLY_ONCE` | `False` | Every target must be visited at least once. Set to `True` for exactly one visit. |
| `SITE_COUNT` | `None` | Detect sites from node labels. For unlabelled matrices, put sites first and specify their count. |

## Reference results

Distances are in kilometres. The allowance is the maximum permitted percentage increase over the minimum fleet distance. The selected plan can use less than the allowance.

| Case | Minimum fleet distance | Longest route at minimum fleet distance | Minimum possible longest route | Selected allowance | Selected fleet distance | Selected longest route |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 131.5005 | 58.1973 | 41.6215 | 6% | 138.2657 | 48.0505 |
| 2 | 188.5146 | 95.4492 | 50.9904 | 3% | 192.9996 | 64.9492 |
| 3 | 145.7144 | 57.9437 | 36.6033 | 1% | 146.0326 | 48.0505 |

Case 1 had the lowest fleet distance. Case 3 achieved the shortest individual maximum when optimising that objective alone. Both selected plans reached the same longest route of 48.0505 km, with Case 1 travelling 7.7669 km less in total.

| Case | Selected route map | Refined trade-off | Per-UAV routes | Run log |
| --- | --- | --- | --- | --- |
| [Case 1](Case_1/) | [Map](Case_1/final_selection.png) | [Pareto plot](Case_1/pareto_1pct.png) | [CSV](Case_1/final_selection_routes.csv) | [Report](Case_1/report.txt) |
| [Case 2](Case_2/) | [Map](Case_2/final_selection.png) | [Pareto plot](Case_2/pareto_1pct.png) | [CSV](Case_2/final_selection_routes.csv) | [Report](Case_2/report.txt) |
| [Case 3](Case_3/) | [Map](Case_3/final_selection.png) | [Pareto plot](Case_3/pareto_1pct.png) | [CSV](Case_3/final_selection_routes.csv) | [Report](Case_3/report.txt) |

## Outputs and reproducibility

The repository and ZIP both contain archived results in `Case_1`, `Case_2` and `Case_3`. New runs write to `results_uav/<case>/<method>/<Fast-or-Pure>/run_<timestamp>/` and leave those folders unchanged.

| Output | Contents |
| --- | --- |
| `report.txt` and `nodes.csv` | Configuration, solver log and node labels |
| `phase1_f1`, `phase2_f2`, `final_selection` | Each prefix has a PNG map and a corresponding `_routes.csv` file |
| `objective_comparison.csv` | Objective values for the three plans |
| `sweep_*pct.csv`, `epsilon_*pct.png`, `pareto_*pct.png` | Budget tables and plots for the coarse and refined searches |

The final checks verify route feasibility, recomputed distances, optimality status and both sweep tables. Each archived case passed checks covering 625 matrix entries, 21 routes across three plans and 32 sweep rows. The [baseline trials](baseline_trials.csv) are separate Phase 1 timing experiments with a 60-second limit per solve.

Runtime and tied routes may vary. In Phase 2, compare the longest route first. The solver can find equally optimal plans with different fleet totals. To record exact package versions for a new run, use `python -m pip freeze > environment.txt` in the active environment.

## Troubleshooting

- **CSV file missing** — Open the extracted project folder and check `CSV_PATH` and `COORD_CSV`. Set `COORD_CSV = None` to use a schematic plot without coordinates.
- **Module not found** — Select the registered kernel, restart it and rerun the cell. Check the active environment with `python -m pip show ortools numpy matplotlib ipython ipykernel`.
- **Optimisation stops before verification** — Restore `TIME_LIMIT = 0` to allow the solver to prove optimality. A feasible plan alone cannot certify an optimum.

## Author and acknowledgements

[Taksha Tangudu](https://github.com/T-Taksha) · Robotics and Artificial Intelligence, Bangalore Institute of Technology

Built with [Google OR-Tools](https://developers.google.com/optimization), [NumPy](https://numpy.org/), [Matplotlib](https://matplotlib.org/) and [Jupyter](https://jupyter.org/). Dataset sources and attribution are listed above.
