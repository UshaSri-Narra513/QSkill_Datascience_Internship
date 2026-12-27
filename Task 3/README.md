# Task 3: Customer Segmentation

## Objective
To segment customers into different groups based on their purchasing behavior using RFM Analysis and K-Means Clustering.

## Dataset
- **File:** OnlineRetail.csv
- **Rows:** 5,41,909
- **Columns:** 8
- **Columns:** InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, Country

## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Data Cleaning
- Checked null values: Description had 1,454 and CustomerID had 1,35,080 missing values
- Found 5,268 duplicate rows
- Removed missing CustomerID rows and duplicates
- Removed cancelled orders (InvoiceNo starting with 'C')
- Removed rows with Quantity <= 0 and UnitPrice <= 0
- Converted CustomerID to integer and InvoiceDate to datetime
- **Cleaned Dataset Shape:** (3,92,692, 8)

## Exploratory Data Analysis
- Calculated TotalAmount = Quantity x UnitPrice for each transaction
- **Total Sales:** 88,87,208 approx.
- **Total Customers:** 4,338
- **Total Orders:** 18,532
- Plotted Top 10 Countries by Sales using a Bar Plot
- Plotted Monthly Sales Trend using a Line Plot

## Key Insights
- United Kingdom contributes the highest sales by a huge margin, followed by Netherlands, EIRE, Germany, and France
- Monthly sales increased towards the end of 2011 and peaked in November 2011
- Sales dropped sharply in December 2011 as data is available only for a few days

## RFM Analysis
Calculated RFM values for each customer:
- **Recency:** Days since last purchase
- **Frequency:** Number of orders placed
- **Monetary:** Total amount spent

- Plotted Recency, Frequency, and Monetary distributions using Histograms
- Removed outliers using the 99th percentile of Frequency and Monetary
- Customers reduced from 4,338 to 4,274 after outlier removal
- Applied feature scaling using StandardScaler

## K-Means Clustering
- Used the Elbow Method to find the optimal number of clusters
- Selected **4 clusters** based on the Elbow Method
- Applied K-Means Clustering with random_state=42
- **Silhouette Score:** 0.50 approx.

| Cluster | Customers |
| --- | --- |
| 0 | 168 |
| 1 | 1,010 |
| 2 | 2,351 |
| 3 | 745 |

- Plotted Number of Customers in Each Cluster using a Count Plot
- Visualized Customer Segments using Frequency vs Monetary and Recency vs Monetary Scatter Plots

## Conclusion
Customers were successfully segmented into 4 groups based on Recency, Frequency, and Monetary values. A small group of high-value customers spends the most and purchases frequently, while the largest group consists of low-spending customers. These segments can help the business plan targeted marketing strategies.

## Output
- Final customer segments saved as `customer_segments.csv`

## Files
- `Customer_segmentation.ipynb` - Complete analysis and clustering notebook
- `OnlineRetail.csv` - Dataset
- `customer_segments.csv` - Final segmented customer data
