# Employee Data Analysis

## Project Description
This project analyses employee data using Python, Pandas, Matplotlib and Seaborn. It explores employee distribution, salary patterns, experience and other workforce characteristics through data analysis and visualisations.

## Dataset
- Dataset: employees.csv
- Total Rows: 1470
- Total Columns: 35

## Technologies Used
- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

```text
Employee_Analysis/
├── employees.csv
├── requirements.txt
├── README.md
├── notebooks/
│   └── employee_visualisation.ipynb
├── reports/
│   ├── summary.md
│   ├── employee_visualisation.html
│   └── figures/
└── presentation/
    └── employee_analysis.pptx
```

## Installation Steps

1. Clone the repository.

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Navigate to the project folder.

```bash
cd Employee_Analysis
```

3. Create a virtual environment.

```bash
python -m venv .venv
```

4. Activate the environment (Windows).

```bash
.venv\Scripts\activate
```

5. Install the required libraries.

```bash
pip install -r requirements.txt
```

## Run the Project

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open `notebooks/employee_visualisation.ipynb` and run the cells.

## Output
The project generates five visualisations and a correlation heatmap. All figures are saved in `reports/figures/`.

The notebook is also exported as an HTML report in the reports folder.