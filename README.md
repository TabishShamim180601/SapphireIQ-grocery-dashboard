Grocery sales dashboard
Student: Tabish Shamim | Tools used: Excel

1. Project overview
 - The dashboard is prepared from Supermarket sales data by Ram for the management team.

2. Dataset
 - The source file, Supermart Grocery Sales - Retail Analytics Dataset(1).csv, contains 9,994 data rows and 11 columns. Each row represents one order placed between 3 January 2015 and 30 December 2018. The GroceryOrders table on the Orders sheet contains 13 columns after the addition of Year and Month.

3. Data preparation
 - All 11 source columns were complete, and each of the 9,994 orders had a unique ID. There were no duplicate rows or missing values to address. After date conversion, every record matched the workbook.

 - Excel stored Order ID, Customer Name, Category, Sub Category, City, Region and State as text. Sales contained whole numbers, while Profit and Discount contained decimals. For example, a discount of 0.12 represented 12%.

 - The workbook read dates in month-day-year order, whether the separator was a slash or a hyphen. For example, Excel stored 11-08-2017 as 8 November 2017 in the Order Date column.

 - The Year and Month columns contained values derived from Order Date. The first row could be reproduced with ="FY "&YEAR(G6) and =MONTH(G6), respectively. The FY label referred to the calendar year.

4. KPI definitions
 - Row 8 of Dashboard contained the following formulas. The seven category rows used SUMIFS to calculate sales and profit for the selected year and region. The sales and profit cards summed the corresponding category totals. Each order carried equal weight in the average discount.

 - Sales=SUM(C22:C28)
 - Profit=SUM(D22:D28)
 - Profit margin"=IFERROR(C8/B8,""n.a."")"
 - Orders"=COUNTIFS(Orders!$M$6:$M$9999,IF(Dashboard!$C$5=""All"",""*"",Dashboard!$C$5),Orders!$H$6:$H$9999,IF(Dashboard!$E$5=""All"",""*"",Dashboard!$E$5))"
 - Average discount"=IFERROR(AVERAGEIFS(Orders!$J$6:$J$9999,Orders!$M$6:$M$9999,IF(Dashboard!$C$5=""All"",""*"",Dashboard!$C$5),Orders!$H$6:$H$9999,IF(Dashboard!$E$5=""All"",""*"",Dashboard!$E$5)),""n.a."")"
 - Sales per order	"=IFERROR(B8/E8,""n.a."")"
 - Profit per order	"=IFERROR(C8/E8,""n.a."")"
 - The wildcard * matched every text value when a dropdown was set to All. When a selection returned no orders, the dashboard displayed No orders and returned n.a. for undefined averages and ratios.

5. Dashboard preview
<img width="787" height="613" alt="dashboard" src="https://github.com/user-attachments/assets/f96bcf39-af37-4ca2-bf0b-4b899cf96472" />

6. Key findings
 - Sales grew every year. Sales rose from 2,975,599 in 2015 to 4,977,512 in 2018. The largest annual increase was 28.55% from 2017 to 2018.

 - West led sales. The region’s 3,203 orders generated 4,798,743, or 32.08% of total sales. East ranked second at 4,248,368.

 - Discount and profit per order had almost no linear relationship. Across all 9,994 orders, the Pearson correlation was approximately 0.00002.
7. Recommendations
 - The analysis recommended a replenishment review in West because the region accounted for nearly one-third of total sales. The proposed review involved selecting West in the Region dropdown, identifying the leading subcategories and checking stockouts and supplier lead times before adjusting reorder levels.

 - The analysis recommended testing discount changes before expanding promotions. The near-zero correlation provided little evidence that deeper discounts consistently improved profit per order. The proposed test compared two discount levels on similar products over the same period, with a control group as the baseline for order volume and total profit.

8. How to use the dashboard
 - The Dashboard sheet provided two single-select dropdowns and no slicers. Year (C5) offered FY 2015 through FY 2018, while Region (E5) offered West, East, Central, South and North. Selecting All in either dropdown included every value for that field. Selecting All in both dropdowns reset the dashboard.

 - Both filters updated the KPI cards, category totals, monthly sales, top five cities and subcategories, and discount bands. When Year was set to All, each monthly total combined sales for the same month across all four years. The Rankings sheet listed all cities and subcategories, while Trends compared performance over time and across discount bands.

 - The annual sales and growth view showed all four years for the selected region. The regional comparison showed all regions for the selected year. The correlation between discount and profit per order used the full dataset regardless of either selection.

9. Limitations
 - The dataset covered only Tamil Nadu. North recorded just one order, which limited regional comparisons. Some cities appeared in multiple regions, so the analysis treated Region as an order label rather than a unique geographic assignment.

 - Subcategory was the most detailed product classification available. The dataset lacked individual product IDs, quantities and inventory levels.

 - The historical data could not establish whether discounts caused changes in profit or reliably predict demand beyond the reporting period.

 - The KPI formulas referenced fixed ranges ending at row 9,999. Adding orders beyond that row required extending the formula ranges and filling in Year and Month. Adding a new year also required updating the year dropdown and trend ranges.
