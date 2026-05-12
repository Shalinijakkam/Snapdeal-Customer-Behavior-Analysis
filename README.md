# Snapdeal Customer Behavior and Market Basket Analysis 🛒

## Project Overview
An end-to-end machine learning and data analysis project analyzing Snapdeal customer survey data to uncover shopping behavior patterns, demographic insights, and customer segments using K-Means clustering.

## Business Problem
E-commerce platforms need to understand their customers deeply — identifying who buys what, how often, and what drives satisfaction — so marketing and product teams can personalize campaigns and improve the shopping experience.

## Tools & Technologies
- **Python** — Pandas, NumPy, Matplotlib, Scikit-learn
- **Jupyter Notebook**
- **Dataset** — Snapdeal customer survey data (CSV)

## Project Workflow

### Task 1: Data Cleaning & Preparation
- Removed duplicate and inconsistent survey responses
- Filtered unrealistic age values (kept range 15 to 80)
- Validated rating columns (Customer Reviews Importance, Rating Accuracy, Shopping Satisfaction) to range 1 to 5
- Standardized categorical columns (gender, purchase frequency, browsing frequency, product search method)
- Handled missing values — filled numeric columns with median, categorical with "unknown"
- Removed duplicate columns and renamed misformatted headers

### Task 2: Descriptive Behavior Analysis
- Summarized customer demographics — age group distribution and gender breakdown
- Analyzed purchase frequency and browsing frequency patterns
- Identified most common product search methods used by customers
- Examined satisfaction scores across different customer segments

### Task 3: Customer Segmentation (K-Means Clustering)
- Applied StandardScaler to normalize numerical features
- Used K-Means clustering to group customers by shopping behavior and satisfaction
- Identified distinct customer segments with different purchase frequencies, satisfaction levels, and browsing habits

### Task 4: Insights & Recommendations
- Surfaced actionable findings on product search preferences and review importance
- Identified segments most likely to churn based on low satisfaction scores
- Provided marketing strategy recommendations per customer cluster

## Key Findings

| Finding | Detail |
|---------|--------|
| Top Age Group | Majority of customers fall in the 26–35 age bracket |
| Search Behavior | Most customers search by product name or category |
| Satisfaction Driver | Customer reviews are highly important to purchase decisions |
| Clusters | Distinct segments identified — high-frequency loyal buyers vs low-frequency casual shoppers |

## Visualizations
- Bar chart: Age group distribution
- Pie chart: Gender distribution
- Bar chart: Purchase and browsing frequency
- Bar chart: Product search method preferences
- Scatter plot: Customer clusters from K-Means

## Project Structure
Snapdeal-Customer-Behavior-Analysis/
│
├── snapdeal.ipynb       # Full analysis notebook
├── SnapDeal.csv         # Raw dataset
└── snapdeal.pdf         # Project report

## How to Run
1. Clone the repository
2. Open `snapdeal.ipynb` in Jupyter Notebook
3. Install required libraries: `pip install pandas numpy matplotlib scikit-learn`
4. Run all cells in order

## Author
**Shalini Jakkam**
- LinkedIn: https://www.linkedin.com/in/shalini-jakkam-815046308/
- GitHub: https://github.com/Shalinijakkam
