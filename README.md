# 🛒 E-Commerce Sales Data Analysis Using Python

## 📌 1. Project Introduction

This project focuses on analyzing an E-Commerce Sales Dataset using Python. The dataset contains information about customers, orders, products, order items, payments, shipping, and returns.

The main purpose of this project is to explore the dataset, understand sales performance, identify trends and patterns, and generate meaningful business insights through data analysis.

## 🎯 2. Project Objectives

- Understand the E-Commerce dataset and its structure.
- Load and explore multiple CSV files.
- Identify numerical and categorical columns.
- Understand relationships between different tables.
- Merge tables using Primary Keys and Foreign Keys.
- Clean and prepare the dataset.
- Perform Exploratory Data Analysis (EDA).
- Analyze sales and customer behaviour.

## 📂 3. Dataset Information

The dataset used in this project is a Synthetic E-Commerce Database.

It contains seven CSV files:

| No. | Dataset File | Description |
|---|---|---|
| 1 | `customers.csv` | Customer information |
| 2 | `orders.csv` | Order details |
| 3 | `products.csv` | Product information |
| 4 | `order_items.csv` | Products included in each order |
| 5 | `payments.csv` | Payment information |
| 6 | `shipping.csv` | Shipping and delivery details |
| 7 | `returns.csv` | Product return information |

**File Format:** CSV

**Dataset Type:** Synthetic E-Commerce Database

**Data Source:** Kaggle

## ✨ 4. Data Features

- Customer details and customer IDs.
- Order information and order IDs.
- Product details and product IDs.
- Order item information.
- Payment details.
- Shipping and delivery information.
- Product return information.
- Relationships between tables using Primary Keys and Foreign Keys.

## 🛠️ 5. Tools and Technologies

- **Python** – Programming language.
- **Pandas** – Data manipulation and analysis.
- **NumPy** – Numerical operations.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical data visualization.
- **Jupyter Notebook** – Development environment.

## ⚙️ 6. Installation

Install the required Python libraries using the following commands:

```bash
pip install pandas
pip install numpy
pip install matplotlib
pip install seaborn
pip install jupyter
```

Or install all libraries together:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

## 📁 7. Project Structure

```text
E-Commerce-Sales-Data-Analysis/
│
├── dataset/
│   ├── customers.csv
│   ├── orders.csv
│   ├── products.csv
│   ├── order_items.csv
│   ├── payments.csv
│   ├── shipping.csv
│   └── returns.csv
│
├── notebooks/
│   └── E-Commerce_Analysis.ipynb
│
├── README.md
└── requirements.txt
```

## 🔄 8. Project Workflow

1. Import the required Python libraries.
2. Load all CSV files into Pandas DataFrames.
3. Explore each dataset.
4. Understand the table relationships.
5. Identify Primary Keys and Foreign Keys.
6. Merge the related tables.
7. Perform data cleaning.
8. Prepare the final dataset for analysis.
9. Exploratory Data Analysis (EDA)&
    Data Visualization

## 🧹 9. Data Cleaning

Data cleaning is an important step before performing data analysis.

The following operations are considered:

- Check for missing values.
- Identify and remove duplicate records where appropriate.
- Check and correct data types.
- Handle missing values appropriately.
- Identify inconsistent values.
- Check date and numerical columns.
- Validate relationships between tables.
- Prepare the cleaned dataset for further analysis.

## 📈 10. Exploratory Data Analysis (EDA)

EDA was performed to understand patterns, trends, and relationships in the E-Commerce database.

 ## Basic Information Check

Analyzed dataset structure, dimensions, column names, data types, missing values, and duplicate order IDs.

## Numerical Data Distribution – Histogram

Used histograms to understand the distribution of numerical variables, including subtotal, discount amount, shipping fee, tax amount, and total amount.

## Outlier Analysis – Box Plot

Used box plots to examine the spread of numerical variables, identify potential outliers, and understand the distribution of transaction values.

##  Categorical Frequency Distribution

Analyzed the frequency distribution of:

Order Status

Sales Channel



##  Bivariate Analysis

Examined the relationship between subtotal and total amount using a scatter plot.

## Correlation Analysis

Used a correlation heatmap to understand the strength and direction of relationships between numerical variables.

##  Data Visualization

### 1. Monthly Sales Trend Analysis

Analyzed monthly order counts to understand changes in sales activity over time.

### 2. Monthly Revenue Analysis

Compared monthly revenue to understand revenue performance and fluctuations.

### 3. Product Category Analysis

Compared sales revenue across different product categories to identify high-performing categories.

### 4. Top 10 Products Analysis

Identified and compared the top 10 products based on sales revenue.

### 5. Customer Analysis

Analyzed the top 10 customers based on their sales contribution.

### 6. Order Status Analysis

Used a pie chart to visualize the percentage distribution of different order statuses.

## 11. Key EDA Findings

The dataset contains 90,000 order records with 11 columns.

No missing values or duplicate order IDs were identified in the order-level dataset.

Numerical variables were examined to understand their distributions.

Box plots were used to identify potential outliers.

Delivered orders represent the most frequent order status in the merged dataset.

Web is the most frequently used sales channel in the merged dataset.

Bivariate analysis examined the relationship between subtotal and total amount.

Correlation analysis helped identify relationships between financial variables.

Monthly sales and revenue analysis provided an overview of business performance over time.

Product and customer analysis helped evaluate sales contributions.

## 12. Overall EDA Insights

The exploratory data analysis provided an understanding of sales performance, customer behaviour, product contributions, and order distribution.

Monthly sales and revenue analysis helped examine business performance over time. Product category and top product analysis helped understand product-level revenue contributions. Customer analysis highlighted customer purchasing contributions, while order status analysis provided an overview of order fulfilment patterns.


👨‍💻 Author

Sreerag PS

Data Analytics Project
