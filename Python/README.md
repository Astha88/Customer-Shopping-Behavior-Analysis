Python analysis notebook
# Customer Shopping Behavior Analysis – Python

## Overview

This folder contains the Python notebook used for data loading, data cleaning, preprocessing, feature engineering, and transferring the processed customer shopping data into a MySQL database.

The project uses Python and Pandas to prepare the raw customer shopping dataset for further analysis using SQL and Power BI.

## Project File

| File Name | Description |
|---|---|
| `Customer.ipynb` | Jupyter Notebook containing data inspection, cleaning, preprocessing, feature engineering, and MySQL data integration. |
| `README.md` | Documentation of the Python workflow and project steps. |

## Tools and Technologies

- **Python:** Programming language used for data processing.
- **Pandas:** Data manipulation and cleaning.
- **Jupyter Notebook:** Environment for executing and documenting Python code.
- **SQLAlchemy:** Database connection and data transfer.
- **PyMySQL:** MySQL database connectivity.
- **MySQL:** Database used to store the processed dataset.

## Dataset Overview

The notebook works with the Customer Shopping Behavior dataset, which initially contains:

- **Total Records:** 3,900
- **Total Columns:** 18
- **File Format:** CSV

The dataset includes customer demographics, purchased products, purchase amounts, product categories, customer ratings, payment methods, and purchase frequencies.

## Data Processing Workflow

### 1. Data Loading

- Imported the Pandas library.
- Loaded the raw CSV dataset into a Pandas DataFrame.
- Displayed the first 10 records using `df.head(10)`.

### 2. Initial Data Inspection

- Used `df.info()` to inspect the dataset structure and data types.
- Used `df.describe(include='all')` to generate statistical summaries.
- Checked missing values using `df.isnull().sum()`.

### 3. Handling Missing Values

- Identified 37 missing values in the `Review Rating` column.
- Filled missing ratings using the median rating of the corresponding product category.
- Verified the result by checking missing values again.

### 4. Column Name Standardization

- Converted column names to lowercase.
- Replaced spaces with underscores.
- Renamed `purchase_amount_(usd)` to `purchase_amount`.

This made column names more consistent and convenient for database operations.

### 5. Feature Engineering – Age Groups

Created a new column named `age_group` using `pd.qcut()`.

Customers were divided into four approximately equal-sized age groups:

- Young Adult
- Adult
- Middle-aged
- Senior

### 6. Feature Engineering – Purchase Frequency

Created a new column named `purchase_frequency_days` by mapping purchase frequency categories to numerical day values.

| Purchase Frequency | Days |
|---|---:|
| Weekly | 7 |
| Fortnightly | 14 |
| Bi-Weekly | 14 |
| Monthly | 30 |
| Quarterly | 90 |
| Every 3 Months | 90 |
| Annually | 365 |

This transformation makes purchase frequency easier to use in numerical analysis.

### 7. Removing Redundant Columns

- Compared the `discount_applied` and `promo_code_used` columns.
- Verified that their values were identical across the dataset.
- Removed `promo_code_used` to avoid redundant information.

### 8. MySQL Database Integration

Used SQLAlchemy and PyMySQL to establish a connection between Python and the local MySQL database.

The processed DataFrame was transferred into a MySQL table named:

`cleaned_data`

The `to_sql()` method was used with `if_exists='replace'` and `index=False`.

The notebook output confirms that 3,900 records were transferred.

## Final Dataset

After preprocessing and feature engineering:

| Attribute | Details |
|---|---|
| Original Records | 3,900 |
| Original Columns | 18 |
| Missing Values | Handled |
| Removed Column | `promo_code_used` |
| New Column | `age_group` |
| New Column | `purchase_frequency_days` |
| Final Records | 3,900 |
| Final Columns | 19 |
| MySQL Table | `cleaned_data` |

## Required Libraries

Install the required Python libraries using:

```bash
pip install pandas sqlalchemy pymysql
```

## How to Run the Notebook

1. Clone or download this GitHub repository.
2. Install the required Python libraries.
3. Make sure the raw CSV dataset is available.
4. Open `Customer.ipynb` using Jupyter Notebook or VS Code.
5. Update the CSV file path according to your system.
6. Configure your local MySQL database connection securely.
7. Execute the notebook cells in sequence.
8. Verify the processed data in the MySQL database.

## Security Note

Database credentials should never be hardcoded or committed to GitHub.

Use environment variables to manage MySQL credentials securely.

## Project Workflow

The processed data is used in the next stages of the project:

- **Python:** Data cleaning, preprocessing, and feature engineering.
- **SQL:** Customer shopping behavior analysis using SQL queries.
- **Power BI:** Interactive dashboard development and data visualization.

## Folder Structure

```text
Python/
│
├── Customer.ipynb
└── README.md
```

---

**Project:** Customer Shopping Behavior Analysis

**Module:** Python Data Cleaning and Preprocessing

**Status:** Data Processing and MySQL Integration Completed
