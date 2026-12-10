# Student Performance Factors EDA

An exploratory data analysis (EDA) project examining student and study-related factors associated with exam scores. The project includes a 28-question Jupyter notebook, the original and cleaned datasets, Sweetviz HTML reports, and a PDF project document.

## Project contents

```text
SPF_Project/
├── Data/
│   ├── StudentPerformanceFactors.csv
│   └── StudentPerformanceFactors_cleaned.csv
├── Sweetviz/
│   ├── cleaned_dataset_eda.html
│   └── exam_score_target_eda.html
├── SPF_Project.ipynb
├── 04_Student_Performance_Factors_EDA_Project.pdf
└── README.md
```

- `Data/StudentPerformanceFactors.csv` is the source data.
- `Data/StudentPerformanceFactors_cleaned.csv` is the cleaned dataset included with the project.
- `SPF_Project.ipynb` contains the complete analysis tasks and code.
- `Sweetviz/` contains general and `Exam_Score`-targeted HTML reports.
- The PDF is the project document/export.

## Tools and dependencies

The notebook is written in Python and uses pandas, NumPy, Matplotlib, Seaborn, and Sweetviz. Run it with Jupyter Notebook/JupyterLab or Google Colab.

Install the packages locally with:

```bash
pip install pandas numpy matplotlib seaborn sweetviz jupyter
```

## Running the notebook

The notebook currently reads and writes files using Google Colab paths such as `/content/StudentPerformanceFactors.csv`. To run locally from the repository root, change the input path to:

```python
from pathlib import Path

DATA_DIR = Path("Data")
df = pd.read_csv(DATA_DIR / "StudentPerformanceFactors.csv")
```

Change the cleaned CSV and Sweetviz report output paths to the project folders as well. For example:

```python
df.to_csv(DATA_DIR / "StudentPerformanceFactors_cleaned.csv", index=False)
```

Then run notebook cells from top to bottom. In Colab, upload or mount the dataset at the path used by the notebook.

## Analysis included

The notebook addresses 28 tasks, including:

- Dataset shape, columns, data types, categories, and value consistency
- Filtering, grouping, and descriptive statistics
- Missing-value review and imputation comparisons
- Duplicate detection and removal; cleaned CSV export
- IQR outlier identification and capping comparisons
- Histograms, scatter plots, box plots, bar charts, and a numerical correlation heatmap
- Sweetviz overview and target analysis using `Exam_Score`
- Written observations comparing report findings with visualizations

## Key observations documented in the notebook

- Attendance has the strongest positive correlation with exam score among the numerical fields (about 0.58); study hours are also positively correlated (about 0.45).
- Average scores rise across the parental-involvement groups: approximately 66.36 (Low), 67.10 (Medium), and 68.09 (High).
- Students with internet access average about 67.29, compared with 66.54 for students without access.

These are descriptive associations and do not demonstrate cause and effect. Review the notebook’s cleaning and imputation choices before reusing the included cleaned dataset for another analysis.

## Data sharing

Before publishing the repository, confirm that you have permission to redistribute the student dataset and that its source license and privacy terms allow public sharing. If redistribution is not permitted, exclude the CSV files and document where users can obtain the data.
