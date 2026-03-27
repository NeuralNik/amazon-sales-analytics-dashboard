# 📊 Amazon Sales Analytics Dashboard

> A comprehensive, portfolio-level Exploratory Data Analysis (EDA) project on 50,000 Amazon sales records — featuring a 12-phase structured analysis pipeline with professional PDF report generation.

---

## 🎯 Project Overview

This project performs a deep-dive EDA on a cleaned Amazon Sales dataset covering **50,000 orders** across **14 columns**, spanning **January 2022 – December 2023**. The analysis covers data understanding, feature engineering, distribution analysis, correlation analysis, time-series trends, category/regional/payment insights, discount impact, product-level deep-dives, and delivers actionable business recommendations.

### Key Highlights

- **12-phase structured EDA** from data understanding to actionable recommendations
- **Automated PDF report generation** in Times New Roman with charts, tables, and business insights
- **9 high-quality visualizations** covering distributions, correlations, time-series, and categorical comparisons
- **Actionable business insights** derived from each analysis phase

---

## 📁 Project Structure

```
amazon-sales-analytics-dashboard/
│
├── data/
│   └── cleaned_dataset.csv          # Cleaned Amazon sales dataset (50K records)
│
├── notebooks/
│   ├── amazon_sales_eda.ipynb        # Main EDA notebook (12-phase analysis)
│   └── generate_report.ipynb         # PDF report generator notebook
│
├── outputs/
│   ├── Amazon_Sales_EDA_Report.pdf   # Final professional PDF report (15 pages)
│   ├── phase3_univariate_distributions.png
│   ├── phase4_bivariate_analysis.png
│   ├── phase5_correlation_heatmap.png
│   ├── phase6_time_series_trends.png
│   ├── phase7_category_analysis.png
│   ├── phase8_regional_analysis.png
│   ├── phase8_regional_pie.png
│   ├── phase9_payment_analysis.png
│   ├── phase10_discount_impact.png
│   └── phase11_product_analysis.png
│
├── .gitignore                        # Git ignore rules
├── requirements.txt                  # Python dependencies
└── README.md                         # This file
```

---

## 📋 Dataset Description

The dataset contains **50,000 Amazon sales records** with the following **14 columns**:

| Column             | Description                                                           |
|--------------------|-----------------------------------------------------------------------|
| `order_id`         | Unique order identifier                                               |
| `order_date`       | Date the order was placed                                             |
| `product_id`       | Unique product identifier                                            |
| `product_category` | Category (Books, Fashion, Sports, Electronics, Beauty, Home & Kitchen)|
| `price`            | Original listed price (₹)                                            |
| `discount_percent` | Discount percentage applied (0%, 5%, 10%, 15%, 20%, 30%)             |
| `quantity_sold`    | Number of units sold (1–5)                                            |
| `customer_region`  | Geographic region (North America, Asia, Europe, Middle East)          |
| `payment_method`   | Payment mode (UPI, Credit Card, Debit Card, Cash on Delivery, Wallet)|
| `rating`           | Customer rating (1.0–5.0)                                            |
| `review_count`     | Number of product reviews                                            |
| `discounted_price` | Price after applying discount                                        |
| `total_revenue`    | `discounted_price × quantity_sold`                                    |
| `profit`           | Profit earned on the order (~5% of revenue)                          |

---

## 🔬 Analysis Phases

The EDA follows a **12-phase structured approach**:

| Phase | Topic                        | Description                                                       |
|-------|------------------------------|-------------------------------------------------------------------|
| 1     | Data Understanding           | Load, inspect, summarize & validate data quality                 |
| 2     | Feature Enhancement          | Engineer temporal, margin & AOV features                         |
| 3     | Univariate Analysis          | Distribution analysis of price, quantity, rating & profit        |
| 4     | Bivariate Analysis           | Price-quantity, discount-sales & rating-reviews relationships    |
| 5     | Multivariate Analysis        | Correlation heatmap across all numerical variables               |
| 6     | Time Series Analysis         | Monthly revenue & profit trends (2022–2023)                      |
| 7     | Category-Level Insights      | Revenue, profit, and quantity by product category                |
| 8     | Regional Analysis            | Performance comparison across 4 geographic regions               |
| 9     | Payment Method Analysis      | Orders, revenue & AOV by payment mode                            |
| 10    | Discount Impact Analysis     | **Critical**: Do discounts drive volume or erode margins?        |
| 11    | Product-Level Insights       | Top/bottom performers by revenue & profit                        |
| 12    | Key Insights & Recommendations | Strategic business recommendations                              |

---

## 🔑 Key Findings

1. **Fixed 5% Profit Margin** — Growth must come from volume/revenue optimization, not margin expansion.
2. **⚠️ Discount Trap Identified** — Discounts do NOT increase quantity sold but significantly erode per-order profit. Zero-discount orders yield the highest revenue and profit.
3. **Price Independence** — Higher prices do not deter purchases — upselling opportunities exist.
4. **Balanced Regional Footprint** — Revenue is well-diversified across all 4 regions (~25% each).
5. **Pareto Principle Applies** — Top products drive disproportionate revenue; right-skewed distribution confirms focus on high-value customers is critical.
6. **No Payment Friction** — Even distribution across payment methods (UPI, Credit Card, Debit Card, COD, Wallet).

---

## 🚀 Getting Started

### Prerequisites

- **Python 3.10+** (tested with Python 3.10.5)
- **pip** (Python package manager)

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/NeuralNik/amazon-sales-analytics-dashboard.git
   cd amazon-sales-analytics-dashboard
   ```

2. **Create a virtual environment**

   ```bash
   python -m venv venv
   ```

3. **Activate the virtual environment**

   - **Windows (PowerShell):**
     ```powershell
     .\venv\Scripts\Activate.ps1
     ```
   - **Windows (CMD):**
     ```cmd
     venv\Scripts\activate.bat
     ```
   - **macOS / Linux:**
     ```bash
     source venv/bin/activate
     ```

4. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

### Running the Project

1. **Start Jupyter Notebook**

   ```bash
   jupyter notebook
   ```

2. **Run the main EDA notebook**

   Open `notebooks/amazon_sales_eda.ipynb` in Jupyter and run all cells sequentially. This notebook performs all 12 phases of the analysis with detailed markdown commentary and inline visualizations.

3. **Generate the PDF Report**

   Open `notebooks/generate_report.ipynb` and run all cells. This will:
   - Generate all 9 analysis charts and save them to `outputs/`
   - Build a professional **15-page PDF report** (Times New Roman formatting) at `outputs/Amazon_Sales_EDA_Report.pdf`

---

## 🛠 Tech Stack

| Tool          | Purpose                                  |
|---------------|------------------------------------------|
| **Python 3.10** | Core programming language              |
| **pandas 2.2** | Data manipulation and analysis          |
| **numpy 1.26** | Numerical computing                     |
| **matplotlib 3.8** | Static visualizations               |
| **seaborn 0.13** | Statistical data visualization        |
| **fpdf2 2.7**   | Automated PDF report generation       |
| **Jupyter Notebook 7.2** | Interactive analysis environment |

---

## 📄 Dependencies

All dependencies are listed in `requirements.txt`:

```
# Core data analysis
pandas==2.2.2
numpy==1.26.4

# Visualization
matplotlib==3.8.4
seaborn==0.13.2

# Jupyter support
notebook==7.2.0
ipykernel==6.29.4

# PDF / reporting
fpdf2==2.7.9

# Utilities
python-dateutil==2.9.0
```

---

## 📸 Sample Visualizations

The project generates the following charts (saved in `outputs/`):

- **Univariate Distributions** — Histograms with KDE overlays for price, rating, revenue, profit
- **Bivariate Analysis** — Box plots and scatter plots revealing variable relationships
- **Correlation Heatmap** — Lower-triangle heatmap with annotated correlation coefficients
- **Time Series Trends** — Area charts showing monthly revenue & profit (2022–2023)
- **Category Performance** — Horizontal bar charts comparing categories by revenue, profit & volume
- **Regional Analysis** — Revenue and profit by geographic region
- **Payment Analysis** — Order count, revenue, and AOV by payment method
- **Discount Impact** — Bar charts exposing the "discount trap"
- **Product Deep-Dive** — Top 10 products by revenue and profit

---

## 📝 License

This project is open-source and available for educational and portfolio purposes.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to open an issue or submit a pull request.

---

## 📧 Contact

For questions or feedback, please open an issue on this repository.
