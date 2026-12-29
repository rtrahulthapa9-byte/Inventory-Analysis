

# 📦 Inventory Analysis

# PROJECT OVERVIEW
This project analyzes inventory data in Microsoft Excel using one dataset with two sheets, Products and Stock Transactions, linked by Product_ID

![Image](https://github.com/rtrahulthapa9-byte/Inventory-Management-Analysis/blob/41bb7b5dc4602bad09607bd1abbd65752c3cd081/File/Image.jpg)

- [View Full Report](https://github.com/rtrahulthapa9-byte/Inventory-Management-Analysis/blob/175a3402ee943352ed8f505853933b79ee9f5448/File/View%20Full%20Report.pdf)



- [Download Dataset (Excel)](https://github.com/rtrahulthapa9-byte/Inventory-Management-Analysis/blob/1cf5dabd676be4299e68663c0ad2bd4ecaef9e42/File/Inventory_Data.xlsx)

# OBJECTIVE
1: Track the current stock position of each product.

2: Show the monthly sales trend.		

3: Measure supplier delivery performance.			

# ABOUT DATA

60 Unique products, 8 Category, 16 Supplier and 4335 transactions

**Products sheet** 	16 original columns + 4 custom Column

| Column | What it does |
|---|---|
| Net_Movement | Adds up all stock movement (in and out) for the product |
| Closing_Stock | Opening_Stock plus Net_Movement |
| Stock_Status | Labels the stock level by comparing Closing_Stoct with Safety_Stock and Reorder_Level |
| Reorder_Seq | Numbers the products that need reordering, so they can be listed in order |

**Stock Transactions sheet** 13 original columns + 4 custom Column

| Column | What it does |
|---|---|
| Supplier Name | Brings the supplier from Products using Product_ID |
| Planned Lead Time | Brings Lead_Time_Days from Products |
| Actual Lead day | Days between Order_Date and Transaction_Date (receipt date) |
| Delivery Status | Marks a delivery as on time or delayed by comparing actual with planned lead time |

# MIS REPORT

| Report | Purpose |
|---|---|
| Stock Position | Shows available stock and items needing reorder |
| Monthly Sales Trend | Compares sales month by month |
| Supplier Delivery Performance | Compares supplier timeliness |

**Excel Function used**: XLOOKUP,SUMIF,COUNTIFS & AVERAGEIF

# KEY INSIGHTS
**Stock Position**

1: 16 of 60 products (26.7%) are below their reorder level. The category with the most such products is Groceries & Staples (4 products). These should be reordered first, starting with products that have a long lead time.					

2: 9 of the 16 products are completely out of stock (closing stock 0), including Whole Wheat Atta, Sugar, Iodized Salt and Full Cream Milk. These are lost sales every day, so they come first.	

3: Household has the highest share of products at risk (37.5%, 3 of 8). Groceries & Staples and Dairy & Chilled follow at 33.3%.				

4: Long lead time items such as Mineral Water (12 days), Sugar, Iodized Salt and Namkeen Mix (11 days each) should be ordered first, because they take the long to arrive.			

**Monthly Sales Trend (FY 2025)**

1: November 2025 was the best month (INR 1,842,537) and February 2025 the worst (INR 1,134,901), so the best month sold 62% more than the worst.

2: Peak Season (Oct, Nov, Dec): these are the 3 strongest months, about INR 18.0 to 18.4 lakh each

3: Weakest Month (Feb): INR 11.3 lakh, the lowest of the year. Two reasons: Feb has only 28 days, and it also had the fewest orders (201 against about 264 on average).

4: Retail Store is the largest channel (40% of sales value), then Wholesale Distributor (35%) and Online (25%).


**Supplier Delivery Performance**

1: Out of 930 deliveries, 430 (46%) arrived later than promised. On average, goods took 6.3 days against 5.5 days promised. WARN first: OfficeMate Supplies (62.5% of its deliveries were late).

# Conclusion

This project shows how Excel can turn product and stock transaction data into clear MIS reports. The custom columns and functions make it easier to track stock position, review monthly sales trends and measure supplier delivery performance, supporting better inventory and purchasing decisions.







