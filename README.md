# E-Commerce Data Analysis Project

A comprehensive data analysis project that explores e-commerce data using Python, SQL, and data visualization libraries. This project analyzes customer behavior, sales trends, and business metrics from an e-commerce database.

## Overview

This project performs in-depth analysis of e-commerce data including customer demographics, order patterns, product categories, and revenue metrics. The analysis uses SQL queries to extract data from a MySQL database and Python libraries for data manipulation and visualization.

## Technologies Used

- **Python 3.x**
- **Pandas** - Data manipulation and analysis
- **Matplotlib** - Data visualization
- **Seaborn** - Statistical data visualization
- **MySQL Connector** - Database connectivity
- **NumPy** - Numerical computing
- **Jupyter Notebook** - Interactive development environment

## Database Schema

The project works with the following database tables:
- `customers` - Customer information including location data
- `orders` - Order details and timestamps
- `products` - Product catalog with categories
- `order_items` - Individual items in each order
- `payments` - Payment information and transaction details

## Setup and Installation

### Prerequisites

1. Python 3.x installed
2. MySQL Server running locally
3. Jupyter Notebook/Any IDE

### Installation Steps

1. Clone this repository:
```bash
git clone <repository-url>
cd ecommerce-project
```

2. Install required Python packages:
```bash
pip install pandas matplotlib seaborn mysql-connector-python numpy jupyter
```

3. Set up MySQL database:
   - Ensure MySQL is running on localhost
   - Update the database credentials in the notebook connection function
   - Import the e-commerce database schema and data

4. Launch Jupyter Notebook:
```bash
jupyter notebook
```

## Configuration

Update the MySQL connection parameters in the notebook:

```python
connection = mysql.connector.connect(
    host="localhost",
    username="root",
    password="YOUR PASSWORD",  # Update with your MySQL password
    database="ecommerce"
)
```

## Analysis Performed

### 1. Customer Analysis
- List unique cities where customers are located
- Count customers by state with visualization
- Identify customer spending patterns

### 2. Order Analysis
- Count orders placed in 2017
- Calculate orders per month in 2018
- Analyze average products per order by customer city
- Calculate moving average of order values

### 3. Sales and Revenue Analysis
- Total sales per product category
- Revenue percentage by category
- Year-over-year growth rate calculation
- Cumulative sales per month for each year
- Top sellers ranked by revenue

### 4. Payment Analysis
- Percentage of orders paid in installments
- Payment value distributions

### 5. Product Analysis
- Correlation between product price and purchase frequency
- Average number of products per order by location

### 6. Customer Behavior
- Customer retention rate analysis
- Top 3 customers by spending per year

## Key Findings

- **99.99%** of orders were paid in installments
- Strong year-over-year growth in 2017 (**12,112%**) compared to 2016 baseline
- Moderate growth of **20%** from 2017 to 2018
- Top product categories by revenue: Bed Table Bath, Health Beauty, Computer Accessories
- Negative correlation (**-0.106**) between product price and purchase frequency

## Visualizations

The project includes multiple visualizations:
- Bar charts for state-wise customer distribution
- Monthly order trends
- Revenue comparison by seller
- Customer spending patterns by year

## Project Structure

```
ecommerce-project/
│
├── ecommerce.ipynb          # Main Jupyter notebook with analysis
├── README.md                # Project documentation
└── data/                    # (Database files)
```

## Usage

1. Open the Jupyter notebook:
```bash
jupyter notebook ecommerce.ipynb
```

2. Run cells sequentially to:
   - Establish database connection
   - Execute SQL queries
   - Generate visualizations
   - Analyze results

3. Modify queries as needed for custom analysis

## Future Enhancements

- Add predictive modeling for customer churn
- Implement time series forecasting for sales
- Create interactive dashboards using Plotly or Dash
- Add customer segmentation analysis
- Implement RFM (Recency, Frequency, Monetary) analysis

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is open source and available under the MIT License.

## Contact

For questions or feedback, please open an issue in the repository.

---

**Note**: Remember to update database credentials before running the analysis. Never commit sensitive credentials to version control.
