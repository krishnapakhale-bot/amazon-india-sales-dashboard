# Amazon India Sales Dashboard

**Student:** Krishna Pakhale  
**Tool used:** Microsoft Excel

## 1. Project overview

This project presents an Excel management dashboard for reviewing Amazon India order and sales performance. It is intended for a non-technical manager and brings together sales, profit, product, order-status, payment, fulfilment and geographic information in one workbook.

The workbook contains three worksheets: `Sales Data` (order-level records), `Summary Tables` (aggregated supporting figures) and `Dashboard` (management visuals and KPI cards).

## 2. Dataset

- **Records:** 10,000 orders
- **Fields:** 13 columns
- **Date range in the source data:** 1 January 2024 to 30 August 2026
- **Fields:** Order_ID, Order_Date, Category, Product, Quantity, Unit_Price_INR, Discount_Pct, Total_Sales_INR, Profit_INR, Payment_Method, Fulfillment, Order_Status and Ship_State.

The original uploaded workbook is preserved without editing in `data/Amazon_Sales_Data_India.xlsx`. The working Excel dashboard copy is stored in `dashboard/Amazon_India_Dashboard.xlsx`.

## 3. Data preparation

- **Missing-value check:** No blank values were found in the 13 source columns across the 10,000 records.
- **Duplicate check:** No duplicate `Order_ID` values were found.
- **Date check:** All 10,000 order dates were read successfully. The source-data date range is 1 January 2024 to 30 August 2026.
- **Derived/aggregated fields:** Monthly summaries and grouped summaries are provided in `Summary Tables` for category, product, order status, payment method, fulfilment method and state.
- **Cancelled and returned orders:** These records remain in the source data and are counted separately by status. The headline Total Sales calculation below sums `Total_Sales_INR` for all records, including returned and cancelled orders. Therefore it is a gross recorded order-value measure, not net realised revenue. Returned and cancelled rows have zero recorded profit in this dataset. The combined `Total_Sales_INR` associated with returned and cancelled records is ₹1,56,48,742.64; this should be interpreted as associated order value, not automatically as confirmed cash revenue lost.

## 4. KPI definitions

The following definitions are used to describe the figures shown in the workbook:

- **Total Sales:** Sum of `Total_Sales_INR` across all 10,000 order records.
- **Total Profit:** Sum of `Profit_INR` across all order records.
- **Total Orders:** Count of unique `Order_ID` values.
- **Units Sold:** Sum of `Quantity`.
- **Average Order Value (AOV):** Total Sales divided by Total Orders.
- **Profit Margin %:** Total Profit divided by Total Sales, multiplied by 100.
- **Return Rate %:** Number of records with `Order_Status = Returned` divided by Total Orders, multiplied by 100.
- **Cancellation Rate %:** Number of records with `Order_Status = Cancelled` divided by Total Orders, multiplied by 100.

The source-data calculations produce Total Sales of ₹15,57,89,893.89, Total Profit of ₹3,31,67,008.49, 10,000 orders, 24,926 units, an AOV of approximately ₹15,578.99, a profit margin of 21.29%, a return rate of 4.85% and a cancellation rate of 5.00%.

## 5. Dashboard preview

![Amazon India Dashboard](screenshots/dashboard.png)

## 6. Key findings

1. **Electronics & Mobiles is the largest category.** It generated ₹12,35,69,507.07, approximately 79.3% of recorded sales, and ₹2,63,10,257.24 in profit.
2. **UPI is the leading payment method.** It contributed ₹7,85,15,436.26, approximately 50.4% of recorded sales.
3. **Amazon (FBA) is the largest fulfilment channel.** It accounted for ₹10,75,28,288.07, approximately 69.0% of recorded sales. Merchant (FBM) had a 20.3% profit margin, compared with 21.3% for Amazon (FBA) and 21.8% for Seller Flex.
4. **Maharashtra is the largest state market in this dataset.** It generated ₹2,95,54,237.21 in recorded sales and 1,840 orders, followed by Karnataka with ₹2,44,15,704.16 and 1,515 orders.
5. **Returns and cancellations require monitoring.** There were 485 returned orders (4.85%) and 500 cancelled orders (5.00%), or 985 records combined. The recorded order value associated with these records was approximately ₹1.56 crore.

## 7. Recommendations

1. **Protect the Electronics & Mobiles business while monitoring concentration risk.** This category contributes about 79.3% of recorded sales, so stock availability, product-level profitability and pricing should be monitored closely.
2. **Investigate return and cancellation drivers by category and product.** Electronics & Mobiles has the highest return count in the summary, while Apparel & Fashion has the highest cancellation count. Reviewing product descriptions, quality issues, delivery experience and cancellation reasons can help identify causes before taking corrective action.
3. **Maintain the leading UPI and FBA channels, while reviewing fulfilment economics.** UPI contributes about half of recorded sales and FBA contributes about 69.0%. Compare service levels and operating costs across fulfilment channels before shifting volume, particularly because the current FBM margin is lower than the other two channels in this dataset.

## 8. How to use the dashboard

Open `dashboard/Amazon_India_Dashboard.xlsx` in Microsoft Excel:

- Use the `Dashboard` worksheet for the KPI cards and charts.
- Use `Summary Tables` to inspect the monthly, category, product, order-status, payment, fulfilment and state aggregations that support the visuals.
- Use `Sales Data` to inspect the underlying order-level records.

This version is a static management view. Interactive slicer behaviour has not been verified, and the KPI cards currently appear as fixed displayed values rather than formula-linked measures.

## 9. Limitations and items to improve

- The source data does not include customer demographics, return reasons, cancellation reasons, advertising spend or delivery-time details. The dashboard can show where performance differs, but not establish the cause.
- The dashboard subtitle currently states `Apr 2024 - Jun 2026`, while the source data runs from `Jan 2024 - Aug 2026`. The subtitle and the date coverage shown in the monthly trend should be reconciled before final submission.
- The dashboard should be improved to show Profit by Fulfilment explicitly. State-wise order counts are present in the supporting summary table, but should be made clearly visible in the dashboard view.
- KPI cards should be connected to formulas or pivot measures, and slicers should be added and tested so that the cards and visuals respond to filtering.
- The screenshot in this repository is a workbook-rendered preview. Before final LMS submission, replace it with a clean full-page screenshot from the finished Excel dashboard and include a PDF exported from Excel.
