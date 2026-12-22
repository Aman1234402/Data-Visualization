# Data Visualization

A collection of Jupyter notebooks for practicing data visualization with Python. The examples cover Matplotlib, Seaborn, Plotly, Cufflinks, categorical and distribution plots, matrix plots, and regression plots. It also includes an IPL 2022 capstone analysis using match-level CSV data.

## Contents

- `Matplotlib.ipynb` - Matplotlib basics, customization, subplots, and images.
- `Categoricalplots.ipynb` - Categorical plots such as box, violin, strip, swarm, bar, and count plots.
- `Distributionplot.ipynb` - Distribution and relationship plots.
- `Matrixplot.ipynb` - Matrix-style visualizations, including heatmaps.
- `regression.ipynb` - Seaborn regression plots.
- `plotlyandcufflinks.ipynb` - Interactive Plotly and Cufflinks examples.
- `IPL_Capstone_Project.ipynb` - IPL 2022 match analysis and visualizations.
- `IPL.csv` - Match-level IPL 2022 data used by the capstone project.
- `basicplot.png` and `images.jpeg` - Image assets used in the notebooks.

## Getting Started

Use Python 3 and Jupyter Notebook or JupyterLab.

```bash
python -m pip install jupyter numpy pandas matplotlib seaborn plotly cufflinks scipy
jupyter notebook
```

Open the notebooks from Jupyter, or open this folder in VS Code with the Jupyter extension installed.

## Running the IPL Capstone Project

Start Jupyter and open `IPL_Capstone_Project.ipynb`. Run the cells from the top; the notebook reads `IPL.csv` from the project folder. Keep the notebook and CSV in the same directory if you do not modify the input path.

## Notes

Some notebooks may require internet access or additional package setup for Plotly, Cufflinks, or notebook rendering. Outputs and package versions can vary between environments.
