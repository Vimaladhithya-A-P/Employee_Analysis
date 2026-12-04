# Employee Data Analysis – Task 4

## Project Description

This project focuses on analysing employee data using Python, Pandas, Matplotlib and Seaborn. It explores workforce distribution, salary patterns, employee experience, attrition and relationships between numerical variables through exploratory data analysis (EDA) and visualisations.

## Dataset Description

- **Dataset:** `employees.csv`
- **Total Rows:** 1,470
- **Total Columns:** 35
- **Data Type:** Employee HR dataset

The dataset contains information such as age, gender, department, monthly income, total working years, years at company and attrition.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

```text
Employee_Analysis/
│
├── data/
│   ├── employees.csv
│   └── cleaned.csv
│
├── notebooks/
│   └── Task_4.ipynb
│
├── reports/
│   ├── summary_report.json
│   ├── Task_4.html       
│
├── requirements.txt
└── README.md
```

## Analysis Performed

1. Explored the dataset structure, columns and data types.
2. Calculated summary statistics for numerical columns.
3. Analysed employee distribution across departments and other categories.
4. Examined salary distribution and potential outliers.
5. Compared employee experience with monthly income.
6. Analysed employee attrition across different groups.
7. Identified correlations between numerical variables.
8. Created visualisations to understand employee data.

## Visualisations

The project includes:

- Department-wise employee distribution.
- Salary distribution.
- Employee experience analysis.
- Box plots for numerical columns.
- Correlation heatmap.

The generated charts are saved in the `reports/figures/` folder.

## Installation Steps

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Folder

```bash
cd Employee_Analysis
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate the Environment (Windows)

```bash
.venv\Scripts\activate
```

### 5. Install Required Libraries

```bash
pip install -r requirements.txt
```

## Run the Project

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open `notebooks/Task_4.ipynb` and run the cells to execute the analysis.

## View the HTML Report

The notebook is exported as an HTML report.

To generate the HTML report:

```bash
jupyter nbconvert --to html Task_4.ipynb --output Task