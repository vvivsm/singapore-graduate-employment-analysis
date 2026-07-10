# Singapore Graduate Employment Analysis

An exploratory data analysis project on graduate employment outcomes and salary patterns in Singapore. The notebook compares graduate employment survey records across universities and degree disciplines, then relates those findings to national income distribution data by qualification level.

## Research Question

### How do employment outcomes and graduate salaries differ across universities and degree disciplines in Singapore?

## Project Overview

This project uses Python data analysis tools to:

- clean and prepare graduate employment survey datasets;
- create an `employment_outcome` category from overall employment rates;
- merge graduate employment datasets for combined analysis;
- clean MOM Table C16 income distribution data;
- visualise salary, employment rate, university, and qualification-level trends.

## Key Findings

- Overall employment rate and basic monthly mean salary do not show a strong linear relationship.
- Salary outcomes vary within each employment outcome category, showing that high employability does not always mean uniformly high pay.
- Degree holders are more concentrated in higher gross monthly income bands than diploma and professional qualification holders.
- Average graduate salary differs across universities, though these differences may also reflect degree mix, industry, and labour market demand.

## Repository Structure

```text
.
|-- singapore-graduate-employment-analysis.ipynb
|-- README.md
|-- requirements.txt
`-- .gitignore
```

## Data Sources

The notebook expects three CSV files:

- Graduate employment survey dataset 1
- Graduate employment survey dataset 2
- MOM Labour Force Report Table C16 income distribution dataset

The current notebook reads these files from Google Drive paths used in Google Colab. If running locally, update the `pd.read_csv(...)` paths in the notebook to point to your local copies of the CSV files.

## Environment

This project was developed as a Jupyter/Google Colab notebook using Python 3.

Core libraries:

- pandas
- numpy
- matplotlib
- seaborn

Install dependencies with:

```bash
pip install -r requirements.txt
```

## How To Run

1. Clone or download this repository.
2. Place the required CSV datasets in an accessible location.
3. Open `singapore-graduate-employment-analysis.ipynb` in Jupyter Notebook, JupyterLab, VS Code, or Google Colab.
4. Update the dataset paths if needed.
5. Run all cells from top to bottom.

## Methodology

1. Import required Python libraries.
2. Load graduate employment and MOM income distribution datasets.
3. Inspect dataset structure, missing values, and data types.
4. Remove empty or duplicated columns.
5. Convert relevant salary and employment columns to numeric values.
6. Create a categorical employment outcome variable:
   - `High`: overall employment rate of at least 90%
   - `Medium`: overall employment rate from 75% to below 90%
   - `Low`: overall employment rate below 75%
7. Merge graduate employment datasets using a shared key.
8. Clean MOM Table C16 so income bands and qualification columns are usable.
9. Produce visualisations to compare employment rates, salary outcomes, universities, and qualification-level income distribution.

## Limitations

- The analysis is exploratory and does not prove causation.
- University-level salary differences may be affected by degree discipline, industry placement, cohort size, and economic conditions.
- Missing values and dataset formatting issues may affect some results.
- The local repository does not include the raw CSV datasets.

## Future Improvements

- Add a dedicated `data/` directory with documented raw and processed data handling.
- Refactor repeated cleaning steps into reusable functions.
- Add summary tables for top degrees, salary percentiles, and employment outcome counts.
- Include statistical tests or regression models to quantify relationships between salary, university, degree, and employment rate.
- Export cleaned datasets or charts for reporting.
