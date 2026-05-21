# Manuscript Figures — Prototypical Commercial Wall Assembly Analysis

**Authors:** Kale Dohrman, Martín Torres  
**Affiliation:** University of Colorado Boulder | Dr. Srubar's Living Materials Lab

---

## Paper

> *Assessing Multiple Performance Metrics of Prototypical Commercial Wall Assemblies in the United States*

This repository contains the data and notebook used to generate all figures in the manuscript. The analysis evaluates **five performance metrics** — embodied carbon (EC), embodied energy (EE), upfront cost, thermal resistance (RSI), and acoustic performance — across **572 prototypical wall assemblies** spanning eight climate zones, five structural systems, four insulation materials, and eight cladding materials.

---

## Repository Contents

| File | Description |
|------|-------------|
| `Manuscript_Figures.ipynb` | Notebook that generates all manuscript figures |
| `pLCA_quantities.xlsx` | Input data: deterministic performance outputs and quantity take-offs for each wall assembly |
| `requirements.txt` | Python package dependencies |

---

## Figures Produced

| Figure | Description |
|--------|-------------|
| Fig. 1 | Strip + Box Plots of performance metrics by design parameter |
| Fig. 2 | Spearman Rank Correlation Coefficient (SRCC) analysis |
| Fig. 3 | Wasserstein distance heatmaps |
| Fig. 4 | Parallel-axis plot (all assemblies) |
| Fig. 5 | Parallel-axis plot (Climate Zone 1 only) |

---

## Reproducing the Figures

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

### 2. Install dependencies

Python 3.10+ is recommended.

```bash
pip install -r requirements.txt
```

Or install individually:

```bash
pip install numpy pandas matplotlib seaborn scipy openpyxl
```

### 3. Create output directories

The notebook saves figures into subdirectories that must exist before running:

```bash
mkdir -p Figs/ComparedMetricsPlots Figs/ParallelAxisPlots Figs/Wasserstein figures
```

### 4. Run the notebook

```bash
jupyter notebook Manuscript_Figures.ipynb
```

Run all cells top-to-bottom (`Kernel → Restart & Run All`). Figures are saved to `Figs/` and `figures/`.

---

## Data

`pLCA_quantities.xlsx` is a multi-tab Excel workbook. The notebook reads the sheet **"Deterministic Vals One Click"**, where each column represents one wall assembly (named `CZ_Cladding_Structural_Insulation`) and rows 1–8 contain the performance metric values.

---

## License

MIT License. See `LICENSE` for details.
