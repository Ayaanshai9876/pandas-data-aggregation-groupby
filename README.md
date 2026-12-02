# 📊 Data Aggregation & GroupBy – Pandas

A collection of hands-on Python exercises exploring data aggregation and grouping techniques using Pandas. This notebook covers GroupBy operations, statistical calculations, aggregate functions, pivot tables, and crosstabs.

## 🛠️ Technologies Used

- **Python** – Programming language
- **Pandas** – Data manipulation and analysis
- **Jupyter Notebook** – Interactive coding environment

## 📚 Topics Covered

### 1. DataFrame Creation
- Creating DataFrames using dictionaries
- Working with temperature, wind speed, city, and event datasets
- Displaying and exploring datasets

### 2. GroupBy Operations
- Grouping data by City and Event
- Iterating through groups using loops
- Extracting specific groups using `get_group()`
- Finding maximum values using `max()`

### 3. Aggregation Functions
- Calculating mean using `mean()`
- Generating statistical summaries using `describe()`
- Counting records using `size()`
- Single and multiple column aggregation using `aggregate()`
- Applying multiple functions like mean, max, min

### 4. Row-wise & Column-wise Aggregation
- Row-wise calculations using `axis=1`
- Column-wise calculations using `axis=0`
- Summing temperature and wind speed values

### 5. Pivot Tables
- Creating pivot tables using `pivot_table()`
- City-wise average temperature
- City-wise average wind speed
- Multiple value aggregations
- Grouping by City and Event
- Applying min, max, and mean functions
- Adding margins and total summaries

### 6. Crosstabs
- Creating frequency tables using `pd.crosstab()`
- Analyzing relationships between City and Event

## 📁 Repository Structure

```text
pandas-data-aggregation-groupby/
│
├── Data_Aggregation_and_GroupBy.ipynb
└── README.md
```

## 🚀 Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/pandas-data-aggregation-groupby.git
   ```

2. Install the required libraries:

   ```bash
   pip install pandas jupyter
   ```

3. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Open `Data_Aggregation_and_GroupBy.ipynb` and run the cells.

## 🎯 Objective

To understand data grouping, aggregation, and summarization techniques using Pandas and learn how to extract meaningful insights from structured datasets.

---

⭐ If you find this repository useful, feel free to star it!
