# Mini-Project #1: From Data Generation to Scientific Analysis

This repository contains our solution for Mini-Project #1, divided into two main parts:
1. **Q1 (`Q1_neural_spikes.ipynb`):** Simulating, visualizing, validating, and analyzing three neural firing patterns (Regular, Irregular, and Bursting).
2. **Q2 (`Q2_laptop_analysis.ipynb`):** Auditing, cleaning, exploring, and interpreting a tabular dataset of 1,275 laptop configurations (`laptop_price_dataset.csv`).

---

## Repository Structure

```text
MiniProject_1/
├── README.md
├── requirements.txt
├── Q1_neural_spikes.ipynb
├── Q2_laptop_analysis.ipynb
├── AI_USAGE.md
├── laptop_price_dataset.csv
└── figures/
    ├── q1_raster_plot.png
    ├── q1_isi_histograms.png
    ├── q1_realizations_raster.png
    ├── q1_ram_vs_price.png
    ├── q2_storage_vs_price.png
    ├── q3_typename_ram_vs_price.png
    └── d_outliers_analysis.png
```

---

## Setup & How to Run

1. **Install the required packages:**
   ```bash
   pip install -r requirements.txt
   ```
2. **Launch Jupyter:**
   ```bash
   jupyter notebook
   ```
3. **Run the notebooks:** Open `Q1_neural_spikes.ipynb` or `Q2_laptop_analysis.ipynb` and select **Restart & Run All**. Both notebooks run from start to finish in a clean environment and save all figures to `figures/`.

---

## Summary of Key Findings

* **Part 1 – Neural Spike Patterns:** Mean firing rate alone (~9.4–12.0 Hz across models) cannot distinguish between Regular, Irregular, and Bursting neurons. Combining raster plots, ISI distributions, and variability metrics (CV = 0.000 for Regular, CV ≈ 1 for Irregular, CV > 1 for Bursting) reliably separates all three patterns across different realizations.
* **Part 2 – Laptop Market Analysis:** Laptop prices are strongly right-skewed (median €989.00, mean €1,134.97). Higher RAM ($r = 0.74$, $\rho = 0.76$), SSD-based storage, and specialized categories (Workstation, Gaming, Ultrabook) are strongly associated with higher prices. Excluding 28 upper-tail price outliers (2.2%) lowers the mean by €53.12 while leaving robust metrics like the median (€989 → €977) and Spearman correlation (0.764 → 0.753) largely unchanged.
