# Project 02: Data Visualization with Matplotlib & Seaborn

Exploratory Data Visualization on the Seaborn **Tips** dataset (`244 rows × 7 columns`, cleaned by removing 1 duplicate row) using Python, Pandas, NumPy, Matplotlib, and Seaborn to analyze restaurant bills, tipping behavior across days, and numerical variable correlations.

## Research Questions & Key Findings

1. **How are restaurant bills distributed?**
   - Visualized using a **Histogram**: the median total bill is **$17.81**.
2. **Do tips differ by day?**
   - Visualized using a **Box Plot**: **Sunday** shows the highest median tip in the dataset.
3. **Does a bigger bill mean a bigger tip?**
   - Visualized using a **Scatter Plot**: there is a positive relationship between `total_bill` and `tip` (correlation ≈ **0.67**).
4. **Which numerical variables are correlated?**
   - Visualized using a **Correlation Heatmap**: `tip` and party `size` have a positive correlation of approximately **0.49**, alongside the **0.67** correlation between `total_bill` and `tip`.

> **Note:** Correlation describes association, not causation. These are descriptive findings from the observed dataset.

## Dashboard Preview

![Tips Overview Dashboard](tips_overview.png)

## Tools & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Repository Contents

- `Project-2-Data-Visulisation.ipynb` — Main Jupyter Notebook covering dataset inspection, duplicate removal, four visualizations, statistical findings, and dashboard generation
- `tips_overview.png` — Exported 2 × 2 Matplotlib summary dashboard (150 DPI)
- `Project_02_Summary.pdf` — Concise project summary report

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/hariomgupta2596-source/Project_02_data_visulisation.git
   cd Project_02_data_visulisation
   ```
2. Install the required packages:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook Project-2-Data-Visulisation.ipynb
   ```
