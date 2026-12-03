# COFFEESHOP
Coffee shop sales performance dashboard (Jan–Jun 2023) built in Power BI: revenue trends, peak hours, store and product-category analysis, with full project documentation.


# PROJECT TITLE

* COFFEE SHOP SALES PERFORMANCE DASHBOARD (JANUARY TO JUNE 2023)

# PROJECT OVERVIEW

This project analyses six months of sales transactions from a coffee shop business operating three store locations: Hell's Kitchen, Astoria and Lower Manhattan. The data was cleaned and modelled, and the results were presented in an interactive dashboard.
The dashboard has five headline cards (Revenue, Total Units Sold, Product Types, Product Categories and Locations) and six charts that show sales by month, store location, day of the week, hour of the day and product category.
At a glance, the business earned about 698K in revenue from about 214K units sold, across 3 locations, 9 product categories and 29 product types.

# BUSINESS PROBLEM

The owner and managers of the coffee shop have a large volume of transaction records but no clear view of how the business is performing. Without a summary, they cannot easily answer questions such as:
•	How much revenue is the business earning, and is it growing?
•	Which store locations perform best?
•	At what times of day and on which days are customers buying the most?
•	Which product categories and product types bring in the money?
Without these answers, decisions about staffing, stock levels and promotions rely on guesswork.


# PROJECT OBJECTIVE 
Main objective: to turn raw transaction data into a dashboard that shows how the coffee shop is performing and supports better business decisions.
Specific objectives:
•	Measure total revenue and total units sold for January to June 2023.
•	Track how monthly revenue changed over the period.
•	Compare revenue across the three store locations.
•	Identify peak trading hours and the busiest days of the week.
•	Identify the product categories and product types that contribute most revenue.
•	Recommend actions on staffing, stock and promotions.


# DATASET DESCRIPTION

|ITEM | DETAILS|
------|-------|
|Subject | Coffee shop sales transactions|
|period | January to June 2023|
|Number of records | 149,117 rows and 11 columns with additional 6 columns|
|Store location | 3 ( Hell's Kitchen, Astoria, Lower Manhattan)|
|Product | 9|
|Product types | 29|
|Treading hours in the data | 6:00am to 8:59pm (hours 6 to 20)|

**Columns used in the Analysis**
| COLUMN | DESCRIPTION | TYPE
---------|-------------|------|
Transaction_id|Unique of each sales| Number|
Transaction_date|Date of the sales | Date|
Transaction_time|Time of the sale| Time|
Transaction_qty|Number of items sold in the line | Number|
Store_location| Store where the sale happened |Text|
Unit_price | price of item| Currency|
Product_category|Broad detailed product group (e.g. Coffee, Tea, Bakery)|Text|
Product_type|More detailed product group|Text|
Revenue (Calculated)|Transaction_qty*unit_price|Currency|
MonthName(Calculated)|Month taken from the date|Text|
DayName/Weekday(Calculated)|Day of the week from the date|Text|
Hour(Calculated)|Hour taken from the transaction time|Number|

# DATA CLEANING AND PREPARATION
1.	Imported the dataset and checked the column headers and data types.
2.	Confirmed the date and time columns were stored as proper date and time types.
3.	Checked for duplicate records, blank values and inconsistent spellings in text columns such as store location, product category and product type. 
4.	Created the Revenue column by multiplying quantity by unit price.
5.	Created time-based columns (MonthName, Day Name/Weekday and Hour) from the transaction date and time so sales could be grouped by period.
6.	Loaded the cleaned data into Power BI and built the measures: Revenue, Total Units Sold, and distinct counts of product type, product category and location.
7.	Cross-checked the totals on the cards against the totals in the charts to confirm the whole dataset was being read.

# TOOS AND TECHNOLOGY USED

|TOOL|PURPOSE|
-----|-------|
Microsoft Power BI|Data modelling, measures and dashboard design|
Microsoft Excel | Initial data inspection and preparation
DAX (Power BI formulas)|calculate columns and measures, such as Revenue

ANALYSIS METHODOLOGY
The analysis follows a descriptive approach, which describes what happened in the business:
1.	Define the questions the business needs answered (see Business Problem).
2.	Prepare the data so every sale has revenue, month, day and hour attached.
3.	Calculate headline KPIs to give the overall size of the business.
4.	Break the KPIs down by time (month, weekday, hour), place (store location) and product (category and type).
5.	Visualise each breakdown with the chart type that fits best (bar charts for comparisons, a line chart for the trend over time).
6.	Interpret the patterns and turn them into recommendations.


KPIs
|KPI|VALUES|DEFINITION|
-----|-----|------|
Total Revenue|698,812.33|Sum of quantity * unit price all sales|
Total units sold |214,470|sum of transaction quantity|
Count of product types|29|Distinct product types sold|
Count of product Category|9|Distinct product categories sold|
Count of location | 3|Distinct store locations|

# ANALYSIS AND FINDINGS

Monthly revenue grew strongly through the period. Revenue was lowest in February (roughly 75K) and highest in June (roughly 165K). Reading the months in calendar order, it is roughly: January 82K, February 76K, March 100K, April 118K, May 155K and June 165K. Revenue more than doubled between February and June.

The three stores perform almost equally. Hell's Kitchen, Astoria and Lower Manhattan each earned about 0.23M, so each contributes roughly one third of total revenue. Hell's Kitchen is marginally ahead.

The morning rush is the strongest daily pattern. Units sold peak at 10am (about 27K), followed by 9am (about 25K) and 8am (about 25K). Sales then fall sharply after 11am and keep declining through the afternoon, with a small rise around 7am. The three busiest hours (8am to 10am) account for roughly 36% of all units sold.

Weekday has very little effect on sales. Revenue by day of the week stays within a narrow band (roughly 97K to 102K per day). The chart makes the gap look large only because its axis starts at 96K rather than zero.
Two categories carry the business.

**Two categories carry the business**

|CATEGORY|REVENUE|SHARE OF REVENUE|
---------|-------|----------------|
Coffee|270k|39%|
Tea|196k|28%|
Bakery|82k|12%|
Drinking Chocolate|72k|10%|
Coffee beans|40k|6%|
Branded, Loose Tea, Flavours, Packeged chocolate |each below 14k| 2%|

Coffee and Tea together make up about two-thirds of revenue. Coffee also leads in units sold, with Tea second.

# INSIGHTS AND RECOMMENDATIONS

**INSIGHTS**
•	The business is growing fast. Revenue in June was about double that of January and February.
•	Sales are driven by time of day, not day of the week. Customers buy mostly in the morning, probably on the way to work.
•	Revenue is concentrated in Coffee and Tea, while four categories contribute very little.
•	No single store is carrying the business, so performance is consistent across locations.

**RECOMMENDATIONS**
1.	Staff and stock for the morning rush. Put the strongest team and the most stock in place from 7am to 10am, when most sales happen.
2.	Use the afternoon slump. Sales are much lower after 11am. Test afternoon offers, such as a coffee and bakery bundle, to lift this period.
3.	Protect the core and cross-sell. Keep Coffee and Tea well stocked and use Bakery and Drinking Chocolate as add-on items.
4.	Review the weakest lines. Branded, Flavours, Loose Tea and Packaged Chocolate contribute very little. Check whether they justify shelf space.
5.	Plan for growth. Find out what drove the rise from March to June (new customers, promotions, seasonal demand) so that the growth can be sustained and supplies planned ahead.
6.	Schedule by hour, not by weekday. The data shows no meaningful weekday difference.

# LIMITATIONS
•	The dataset covers only six months, so seasonal patterns across a full year cannot be confirmed. The rise from February to June could be seasonal rather than lasting growth.
•	Revenue is based on list price. Discounts, returns and costs are not included, so this is revenue, not profit.
•	Sales are almost perfectly even across weekdays and across stores, which is unusual for a real business. The data may be sample or synthetic, so these conclusions should be treated with caution.
•	The analysis describes what happened, not why it happened. Causes such as promotions, weather or competition are not in the data.
•	No customer information is available, so customer behaviour and repeat purchases cannot be analysed.

# CONCLUSIONS
The coffee shop earned about 698K in revenue from about 214K units sold between January and June 2023, and revenue grew strongly month by month, reaching its highest point in June. Sales are spread evenly across the three stores and across the days of the week, but they are heavily concentrated in the morning hours and in two categories, Coffee and Tea.
The main actions for the business are to strengthen morning operations, create offers for the slower afternoon period, grow add-on sales from Bakery and Drinking Chocolate, and review the lowest-performing product lines. A longer period of data, together with cost and discount information, would allow a more complete picture of profitability and seasonality.








