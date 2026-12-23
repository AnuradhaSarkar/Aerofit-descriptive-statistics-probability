# Aerofit: Descriptive Statistics and Probability

## Business problem
Identify customer characteristics associated with AeroFit's three treadmill products (KP281, KP481, and KP781) to support customer profiling and product recommendations.

## Tools and concepts
Python, Pandas, NumPy, Matplotlib, Seaborn, Descriptive Statistics, Probability

## Key findings
- KP281 accounts for the largest purchase share (44.44%), followed by KP481 (33.33%) and KP781 (22.22%).
- KP781 customers generally show higher income, usage, fitness ratings, and expected weekly miles.
- Usage and Miles have the strongest reported positive correlation (0.76).
- The notebook profiles customer segments using product, gender, marital status, age, income, usage, fitness, and miles.

## Notebook
Open [`analysis.ipynb`](analysis.ipynb) to review the complete analysis, code, visualisations, and conclusions.

## How to run
1. Open `analysis.ipynb` in [Google Colab](https://colab.research.google.com/) or Jupyter Notebook.
2. Install the required Python libraries if they are not already available: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, and `statsmodels` (as needed by the notebook).
3. Make the dataset available at the path used in the notebook, or update the data-loading cell.
4. Run the notebook from top to bottom.

## Dataset notes
The notebook downloads `aerofit_treadmill.csv` using `gdown`. Run in Google Colab or update the download and file path cells for your environment.

## Scope
This repository contains an educational case-study analysis. Findings describe the supplied dataset and should not be interpreted as causal conclusions.
