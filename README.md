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

##   10 Exploratory Data Analysis (EDA)
- Numerical columns analysis.
- Categorical columns analysis.
- Sales analysis.
- Profit analysis.
- Category-wise analysis.
- Product-wise analysis.
- Monthly sales analysis.
- Payment method analysis.
- Shipping mode analysis.
- Correlation analysis.

##   Data Visualization

The following visualizations are used to understand business performance and trends:

📈 Monthly Sales Trend – Line Chart

![Sales Analysis Chart](images/Code_Generated_Image%20(8).png)

📊 Category-wise Sales Analysis – Bar Chart

🏆 Top 10 Products by Profit – Bar Chart

![Sales Analysis Chart](images/Code_Generated_Image%20(6).png)
🥧 Payment Method Distribution – Pie Chart

🚚 Shipping Mode Distribution – Bar Chart

![Sales Analysis Chart](images/Code_Generated_Image%20(4).png)
🔥 Correlation Heatmap – Heatmap

##   📊 6. Key Findings and EDA Insights

The EDA process helps identify important patterns and trends in the dataset.

Overall sales and profit performance.

Highest and lowest performing product categories.

Top-performing products based on sales and profit.

Monthly sales trends and variations.

Customer payment method preferences.

Shipping mode distribution.

Relationships between numerical variables.

Unusual values and outliers in the dataset.
