# Super Store Sales & Profit Analysis | Tableau Worksheet Portfolio

## Problem Statement

Retail businesses need to understand how sales and profitability vary across geographical regions, customer segments, product categories, shipping modes and time periods.

This Tableau project analyzes Superstore order-line data through a collection of worksheets covering sales and profit comparisons, temporal trends, customer-level analysis, geographical maps, product rankings, conditional filters, sets and interactive parameters.

The project addresses the following business questions:

- Which regions, customer segments and product categories contribute most to sales and profit?
- How have sales and profit changed from 2009 to 2012?
- Which product sub-categories generate the highest and lowest sales?
- Which high-sales products nevertheless record losses?
- How do sales and profitability differ between shipping modes?
- Which states record the highest sales and profit?
- How can users dynamically explore Top-N and Bottom-N product sub-categories?

This project is a **25-worksheet Tableau visualization and interactivity portfolio**, rather than a single consolidated Tableau dashboard. No dashboard or story is saved in the submitted workbook.

## Tools & Technologies Used

- Tableau Desktop
- Microsoft Excel (legacy XLS source)
- Tableau Hyper extract
- Dimensions and measures
- Tableau aggregation and table calculations
- Dual-axis visualizations
- Geographical roles and generated coordinates
- General, conditional and Top-N filters
- Sets and parameters
- Selection-based highlighting

The project uses Tableau's own calculations and visual encodings rather than Power BI or DAX.

## Project Files

| File | Purpose |
|---|---|
| Super Store Analysis Worksheet.twbx | Tableau packaged worksheet portfolio with embedded Hyper extract |
| Sample+-+Superstore+Sales+(Excel) (1).xls | Original Superstore source workbook |

## Project Architecture

~~~text
Superstore Excel workbook
  ├── Orders (used by Tableau)
  ├── Returns (available in Excel, not joined in Tableau)
  └── Users (available in Excel, not joined in Tableau)
                |
                v
Tableau Orders data source
                |
                v
Embedded Hyper extract
                |
                v
25 analytical worksheets
   ├── Sales and profit comparisons
   ├── Trends and distribution charts
   ├── Geographic analysis
   └── Filters, sets and parameters
~~~

The Tableau data source references the Orders worksheet. The Returns and Users worksheets are present in the Excel file but are not included in the saved Tableau analytical model. The packaged workbook contains a Hyper extract, so it is designed to be portable without requiring the original Excel file for every initial view. Refreshing the extract may require reconnecting to the supplied Excel source.

## Dataset Overview

The supplied Excel file contains three worksheets.

| Worksheet | Data rows | Columns | Purpose |
|---|---:|---:|---|
| Orders | 8,399 | 23 | Order-line sales and profit data |
| Returns | 572 | 2 | Order ID and return status |
| Users | 8 | 2 | Region and manager reference |

All reported sales, profit, quantity and order metrics in this README are calculated from Orders only. Return rates and manager performance are not claimed because the corresponding reference sheets are not joined in Tableau.

### Key Dataset Characteristics

| Attribute | Value |
|---|---:|
| Order-line records | 8,399 |
| Unique Row ID values | 8,399 |
| Distinct Order ID values | 5,496 |
| Distinct Customer Name values | 795 |
| Customer segments | 4 |
| Regions | 4 |
| States | 48 |
| Product categories | 3 |
| Product sub-categories | 17 |
| Shipping modes | 3 |
| Earliest order date | 1 January 2009 |
| Latest order date | 30 December 2012 |

Each Orders row represents an order line, not necessarily a unique order or unique customer. Customer Name is not guaranteed to be a unique person identifier.

### Data Dictionary

| Field | Description / analytical role |
|---|---|
| Row ID | Unique order-line identifier |
| Order ID | Order identifier; can occur on multiple lines |
| Order Date | Date the order was placed |
| Order Priority | Recorded order priority |
| Order Quantity | Quantity ordered on the line |
| Sales | Recorded line sales amount |
| Discount | Recorded discount |
| Ship Mode | Delivery Truck, Express Air or Regular Air |
| Profit | Recorded line profit or loss |
| Unit Price | Recorded unit price |
| Shipping Cost | Recorded shipping cost |
| Customer Name | Customer name used as a scatter-plot detail field |
| City | Geographic city |
| Zip Code | Postal code |
| State | Geographic state |
| Region | Central, East, South or West |
| Customer Segment | Consumer, Corporate, Home Office or Small Business |
| Product Category | Furniture, Office Supplies or Technology |
| Product Sub-Category | Detailed product grouping |
| Product Name | Product name |
| Product Container | Product packaging/container category |
| Product Base Margin | Recorded base margin |
| Ship Date | Recorded shipment date |

Monetary figures are stated in the source dataset's units. A specific currency is not assumed.

## Steps Followed

### Step 1: Connect the Excel Dataset to Tableau

- Connect to the Excel workbook using the Microsoft Excel connector.
- Select the Orders worksheet as the analytical source.
- Review field types, dimensions and measures.
- Use the Orders data at order-line granularity.

The saved Tableau definition confirms a single Excel Orders relation and an enabled Hyper extract.

### Step 2: Review Data Quality

The supplied Excel Orders data was independently profiled:

- 8,399 order-line records and 8,399 unique Row ID values.
- No exact duplicate rows.
- 63 blank Product Base Margin values.
- No blank values in the other 22 Orders fields.
- Date coverage from January 2009 through December 2012.
- 4,264 rows have a negative Profit value.

Missing Product Base Margin values should not be silently replaced with zero. The existing visualizations do not depend on that field, so its missing values do not affect the SUM of Sales and SUM of Profit analyses. Negative profits are meaningful and are preserved.

These are verification results for the supplied Excel file; they do not imply that a particular prior cleaning step was performed.

### Step 3: Create the Tableau Extract

The packaged workbook includes a Tableau Hyper extract generated from the Orders data source. Extracts support portable analysis and can improve visualization performance.

The saved extract is included inside the TWBX file. Its rows were not queried directly during this documentation, because a compatible Hyper query engine was unavailable. Numerical insights in this README are independently calculated from the supplied Excel Orders sheet, rather than claimed as a direct read of the extract.

### Step 4: Configure Dimensions and Measures

The Tableau data source includes Sales and Profit as numerical measures. Region, Customer Segment, Product Category, Product Sub-Category, Ship Mode, State and Customer Name are used as dimensions.

Order Date is used with YEAR(Order Date) for annual comparisons. State is assigned the state geographic role, enabling generated Latitude, Longitude and polygon geometry in map worksheets.

### Step 5: Create Basic Comparative Visualizations

Develop individual horizontal and vertical bar charts for regional profit.

Extend these to stacked charts using customer segment or product category as the color dimension. This allows both total performance and the components contributing to each total to be examined.

### Step 6: Create Percentage-Based Visualizations

Apply Tableau's Percent of Total quick table calculation to SUM of Sales and SUM of Profit in the 100% stacked charts and selected label encodings.

The saved table calculations specify Rows or Columns, depending on the worksheet. The denominator depends on the view's addressing, partitioning and filters. Verify the intended percentage calculation in Tableau when opening or changing these charts.

### Step 7: Create Temporal and Customer-Level Views

Use YEAR(Order Date) for annual trends and segment-level breakdowns. Create a scatter plot with SUM of Sales and SUM of Profit, using Customer Name on Detail and Customer Segment on Color and Size.

### Step 8: Create Composition and Specialized Charts

Create pie, treemap, donut, horizontal and vertical lollipop, funnel-style and packed-bubble views.

The donut chart uses two constant-zero ad hoc calculations as separate axes. The lollipop charts use duplicate SUM of Sales axes.

### Step 9: Develop Geographical Maps

Create symbol and filled maps using generated coordinates and State.

The symbol map encodes Sales through symbol size. The filled map encodes Profit through state color and labels, despite its saved title referring to Sales.

### Step 10: Implement Filters, Sets and Parameters

Create general, wildcard-labeled, conditional and fixed Top-N product filters.

Define top/bottom sets and two range-based integer parameters to demonstrate dynamic ranking and set membership.

### Step 11: Add Highlighting

The Area Chart contains a generated selection-based highlight action using Customer Segment. The action targets that same worksheet and highlights matching segment marks, rather than filtering rows out of the dataset.

### Step 12: Validate and Document the Worksheets

All 25 worksheet definitions were inspected. The source Excel records were aggregated independently to verify expected full-dataset results, category totals and ranking membership.

## Tableau Calculations & Analytical Measures

The following section distinguishes actual Tableau aggregations and saved calculations from suggested additional calculated fields.

### [1] Total Sales — Existing Aggregation

~~~tableau
SUM([Sales])
~~~

**Expected full-source result: 14,915,600.82**

Used throughout sales comparison charts, product rankings, symbol maps, the treemap, donut chart and sales trends.

### [2] Total Profit — Existing Aggregation

~~~tableau
SUM([Profit])
~~~

**Expected full-source result: 1,521,767.96**

Includes positive and negative line-level Profit values. Used in regional profit charts, stacked comparisons, area charts, pie charts, the scatter plot, filled map and packed bubbles.

### [3] Order Year — Existing Date Level

~~~tableau
YEAR([Order Date])
~~~

Tableau uses the discrete Year date part in the Area Chart, Line Chart and Pie Chart. The years represented are 2009, 2010, 2011 and 2012.

### [4] Percent of Total Sales — Existing Quick Table Calculation

Conceptual Tableau expression:

~~~tableau
SUM([Sales]) / TOTAL(SUM([Sales]))
~~~

The saved workbook implements this through Tableau's Percent of Total table-calculation metadata. It is used in the 100% Stacked Column Chart and Donut Chart.

The exact denominator is controlled by Compute Using settings:

- 100% Stacked Column Chart stores Columns as its ordering type.
- Donut Chart stores Rows as its ordering type.

When computing product-category shares within a region, partition the calculation by Region and address Product Category. When computing customer-segment shares, address Customer Segment across the intended total.

The reference tables below report explicit within-group shares independently of Tableau's runtime partitioning.

### [5] Percent of Total Profit — Existing Quick Table Calculation

Conceptual Tableau expression:

~~~tableau
SUM([Profit]) / TOTAL(SUM([Profit]))
~~~

The 100% Stacked Bar Chart and Packed Bubbled chart contain this saved table calculation, with Rows ordering.

Set the denominator according to the analytical question. A segment's share of regional profit is different from a region's share of overall profit. If a group has zero or negative total profit, percent-of-total interpretations require additional care.

### [6] Donut Chart Axis Calculations — Original Saved Expressions

Two ad hoc integer calculations, both captioned 0, are stored in the Donut Chart worksheet.

~~~tableau
0
~~~

~~~tableau
0
~~~

Both are aggregated as SUM and used on the Rows shelf as separate measure axes. This technique positions two pie-mark layers at the same constant value.

- Outer pie: Sales controls angle, Customer Segment supplies color and labels.
- Inner pie layer: overlays the center of the donut.
- Sales amount and percent-of-total Sales are used in the labels.

The constant zero defines chart positioning, not the sales metric.

### [7] Lollipop Chart Dual Measures — Existing Aggregation

~~~tableau
SUM([Sales])
~~~

The same Sales aggregation is placed twice on the relevant shelf, enabling overlaid bar and automatic endpoint marks. For the horizontal variant the repeated measures are on Columns; for the vertical variant they are on Rows.

Synchronize the axes when reproducing the composite chart so both marks represent the same sales value.

### [8] Conditional Filter — Original Condition

~~~tableau
SUM([Sales]) <= 100000
~~~

Used in Conditioal filters.

The condition is applied to Product Sub-Category after aggregating Sales by sub-category. It is not a row-level filter on individual sale amounts.

Expected qualifying sub-categories from the supplied data:

| Sub-category | Total sales |
|---|---:|
| Rubber Bands | 15,006.63 |
| Labels | 38,981.55 |
| Scissors, Rulers and Trimmers | 80,996.31 |

### [9] Top N Parameter — Original Saved Parameter

| Property | Value |
|---|---|
| Name | Top N |
| Type | Integer |
| Minimum | 1 |
| Maximum | 10 |
| Current saved value | 10 |

Used in Parameters. Product Sub-Category is filtered to the Top N members ordered by SUM of Sales descending.

The parameter changes the number of included sub-categories. It does not change the Sales values.

### [10] Top N by Set and Parameter — Original Saved Parameter

| Property | Value |
|---|---|
| Name | Top N by Set and Parameter |
| Type | Integer |
| Minimum | 1 |
| Maximum | 10 |
| Current saved value | 4 |

Used within the dynamic Set and Parameter set.

The current parameter selects the four highest-sales product sub-categories as IN members. All sub-categories remain visible in the worksheet; color distinguishes set membership.

### [11] Sets — Original Saved Definitions

| Set | Rule |
|---|---|
| Bottom 5 Product Sub-Categories by Sales | Bottom five Product Sub-Category members by SUM of Sales |
| Top 5 Product Sub-Categories by Sales | Top five Product Sub-Category members by SUM of Sales |
| Set and Parameter | Top N Product Sub-Category members using Top N by Set and Parameter |

The Bottom 5 and dynamic set are used as color encodings in their respective worksheets. The fixed Top 5 set is defined in the data source; the Top Filter worksheet instead uses an independent Top 5 filter.

### Additional Calculated Fields (Suggested Extensions)

The following are useful portfolio extensions, not separately defined custom calculated fields in the submitted workbook.

#### A. Profit Margin

~~~tableau
IF SUM([Sales]) <> 0 THEN
    SUM([Profit]) / SUM([Sales])
END
~~~

Format as a percentage.

Expected overall result: **10.20%**

This calculates the aggregate margin, not an unweighted average of individual line margins.

#### B. Distinct Order Count

~~~tableau
COUNTD([Order ID])
~~~

Expected result: **5,496 orders**.

#### C. Order-Line Count

~~~tableau
COUNT([Row ID])
~~~

Expected result: **8,399 order lines**.

#### D. Total Order Quantity

~~~tableau
SUM([Order Quantity])
~~~

Expected result: **214,777 units**.

#### E. Loss-Making Order-Line Count

~~~tableau
COUNT(IF [Profit] < 0 THEN [Row ID] END)
~~~

Expected result: **4,264 order lines**.

This is not a count of distinct loss-making orders, which would require aggregating profit by Order ID first.

## Visualizations — All 25 Worksheets

Worksheet names below follow the saved workbook, including spelling variations. Numerical examples are derived from the supplied Orders sheet. Amounts rounded to whole units in some tables are for readability.

### 1. Column chart

**Title:** Total Profit by Region

- Columns: Region
- Rows: SUM(Profit)
- Marks: Automatic (vertical bars)
- Label: SUM(Profit)

**Purpose:** Compare total profit across regions.

**Insight:** Central records the highest total profit (481,891.24), followed by South (422,507.11). West records the lowest total profit (299,517.56).

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9340a199-3aa8-4456-9344-86ccd1c9e44d" />

### 2. Bar chart

**Title:** Total Profit by Region

- Rows: Region
- Columns: SUM(Profit)
- Marks: Automatic (horizontal bars)
- Label: SUM(Profit)

**Purpose:** Provide an alternative horizontal comparison of regional profit.

**Insight:** The results match the Column chart; the difference is visual orientation, not analytical logic.

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/dbd2d74c-ed5a-43cf-a36d-507f693ac890" />

### 3. Stacked Column Chart

**Title:** Total Profit by Product Categories and Region

- Columns: Region
- Rows: SUM(Profit)
- Color: Product Category
- Label: SUM(Profit)

**Purpose:** Compare regional profit totals while showing the contribution from Furniture, Office Supplies and Technology.

| Region | Furniture | Office Supplies | Technology |
|---|---:|---:|---:|
| Central | 32,442 | 162,819 | 286,630 |
| East | -5,285 | 138,124 | 185,013 |
| South | 41,339 | 113,317 | 267,851 |
| West | 48,937 | 103,762 | 146,819 |

**Insight:** Technology contributes the largest profit in every region. East's Furniture category has a net loss of 5,285.31.

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/00ca6d68-b2de-4c66-a0be-8fb8418d0100" />

### 4. 100% Stacked Column Chart

**Title:** Total Sales by Product Categories and Region

- Columns: Region
- Rows: SUM(Sales), Percent of Total
- Color: Product Category
- Labels: Percentage and SUM(Sales)

**Purpose:** Compare the relative mix of product-category sales, rather than only absolute totals.

Reference within-region category shares:

| Region | Furniture | Office Supplies | Technology |
|---|---:|---:|---:|
| Central | 34.94% | 26.08% | 38.98% |
| East | 41.51% | 26.63% | 31.85% |
| South | 28.88% | 26.01% | 45.11% |
| West | 33.12% | 21.86% | 45.02% |

**Insight:** Technology accounts for the largest sales share in Central, South and West. Furniture leads in East. Confirm the saved table calculation's compute-using partition when comparing with these within-region percentages.

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/86776f2a-034d-4aba-b6e1-354b40860d71" />

### 5. Stacked Bar Chart

**Title:** Total Profit by Customer Segment and Region

- Rows: Region
- Columns: SUM(Profit)
- Color: Customer Segment
- Label: SUM(Profit)

**Purpose:** Identify how customer segments contribute to regional profit.

| Region | Consumer | Corporate | Home Office | Small Business |
|---|---:|---:|---:|---:|
| Central | 48,576 | 196,081 | 142,739 | 94,494 |
| East | 42,786 | 116,516 | 83,210 | 75,339 |
| South | 131,406 | 168,025 | 69,995 | 53,080 |
| West | 65,191 | 119,123 | 22,409 | 92,794 |

**Insight:** Corporate contributes the highest aggregate profit within each region.

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/dbb171ad-7fbb-4a9a-99cf-e19c0d69d76c" />

### 6. 100% Stacked Bar Chart

**Title:** Total Profit by Customer Segment and Region

- Rows: Region
- Columns: SUM(Profit), Percent of Total
- Color: Customer Segment
- Labels: Percentage and SUM(Profit)

**Purpose:** Compare the customer-segment composition of regional profit.

Reference within-region segment shares:

| Region | Consumer | Corporate | Home Office | Small Business |
|---|---:|---:|---:|---:|
| Central | 10.08% | 40.69% | 29.62% | 19.61% |
| East | 13.46% | 36.66% | 26.18% | 23.70% |
| South | 31.10% | 39.77% | 16.57% | 12.56% |
| West | 21.77% | 39.77% | 7.48% | 30.98% |

**Insight:** Corporate contributes approximately 37–41% of profit in each region. Home Office's share is much smaller in West than Central. The table uses explicit within-region denominators; verify Tableau's saved compute-using setting before comparing labels.

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/62e23670-d7ee-492f-b6de-6125e612606f" />

### 7. Area Chart

**Title:** Profit Trend Over Years and Customer Segment

- Columns: YEAR(Order Date)
- Rows: SUM(Profit)
- Mark: Area
- Color: Customer Segment
- Label: SUM(Profit)
- Highlight action: Customer Segment on selection

**Purpose:** Analyze the annual distribution of profit by customer segment.

| Year | Consumer | Corporate | Home Office | Small Business |
|---|---:|---:|---:|---:|
| 2009 | 107,205 | 148,976 | 82,303 | 96,054 |
| 2010 | 61,177 | 165,459 | 83,667 | 53,568 |
| 2011 | 69,897 | 131,450 | 81,475 | 98,634 |
| 2012 | 49,680 | 153,861 | 70,909 | 67,452 |

**Insight:** Corporate generates the largest profit of the four segments in every year. Overall profit peaks in 2009, while 2012 has the lowest overall profit in the observed period.

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ec4d3243-56a9-45db-8033-95516140ef88" />

### 8. Line Chart

**Title:** Total Sales and different Ship Modes Over Years

- Columns: YEAR(Order Date)
- Rows: SUM(Sales)
- Color: Ship Mode
- Label: SUM(Sales)

**Purpose:** Compare annual sales trends by shipping mode.

| Year | Delivery Truck | Express Air | Regular Air |
|---|---:|---:|---:|
| 2009 | 1,697,344 | 337,562 | 2,174,233 |
| 2010 | 1,502,365 | 313,255 | 1,734,060 |
| 2011 | 1,478,052 | 274,067 | 1,684,698 |
| 2012 | 1,547,117 | 259,534 | 1,913,312 |

**Insight:** Regular Air records the highest sales in each year. Express Air sales decline across the four observed years.

The visualization compares sales associated with shipping modes; it does not measure delivery speed or shipping cost efficiency directly.

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2e476664-5bca-4823-8faa-d530644ffe95" />

### 9. Scatter Plot

**Title:** Sales vs Profit

- Columns: SUM(Sales)
- Rows: SUM(Profit)
- Mark: Circle
- Color: Customer Segment
- Size: Customer Segment
- Detail: Customer Name

**Purpose:** Explore the relationship between aggregated customer-level sales and profitability, differentiating customer segments.

The grouping combinations of Customer Name and Customer Segment produce 989 distinct combinations in the source data, including 308 with negative aggregate profit.

**Insight:** A high-sales customer-segment combination need not have high profit. The plot supports identifying potential outliers and loss-making relationships for further investigation.

The marks represent grouped name/segment combinations, not guaranteed unique customer identities. No fitted regression or causal relationship is claimed.

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/74ff70b1-d0c8-4218-a7e0-c4bb650c4ffe" />

### 10. Pie Chart

**Title:** Total Sales and Profit by Customer Segment Over Years

- Columns: YEAR(Order Date)
- Mark: Pie
- Color: Customer Segment
- Angle: SUM(Profit)
- Labels: Segment, SUM(Sales), SUM(Profit)
- Tooltip: SUM(Sales)

**Purpose:** Compare the annual composition of customer-segment profitability.

**Insight:** Corporate contributes the largest profit wedge in every year. Although sales also appear in the labels and tooltip, the wedge angle is determined by Profit, not Sales.

Refer to the Area Chart table for year-by-segment profit values.

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7244e01a-9d73-4f09-9809-2db0c53814c8" />

### 11. Tree Map

**Title:** Total Sales by Customer Segment

- Mark: Automatic (treemap)
- Size: SUM(Sales)
- Color: SUM(Sales)
- Labels: Customer Segment and SUM(Sales)

**Purpose:** Compare customer segments by aggregate sales using rectangular areas and color intensity.

**Insight:** Corporate has the largest sales contribution, 5,498,904.88 (36.87%), while Small Business has the smallest, 2,788,320.99 (18.69%).

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e600cc0e-68f9-407c-844e-c91ca5771458" />

### 12. Donut Chart

**Title:** Total Sales by Customer Segment

- Rows: Two SUM(0) measure axes
- Mark: Pie layers
- Outer angle: SUM(Sales)
- Outer color: Customer Segment
- Labels: Segment, SUM(Sales), Percent of Total Sales

**Purpose:** Present the sales contribution of customer segments in a compact composition chart.

| Segment | Sales | Share of sales |
|---|---:|---:|
| Consumer | 3,063,611.08 | 20.54% |
| Corporate | 5,498,904.88 | 36.87% |
| Home Office | 3,564,763.87 | 23.90% |
| Small Business | 2,788,320.99 | 18.69% |

**Insight:** Corporate and Home Office together contribute approximately 60.77% of source sales.

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ebbac71f-8ea8-44a2-ad76-87a6dd6884aa" />

### 13. Lollipop Chart (X axis)

**Title:** Total Sales by Product Sub Category

- Rows: Product Sub-Category
- Columns: SUM(Sales) duplicated
- Marks: Bar and automatic endpoint layer
- Label: SUM(Sales)

**Purpose:** Compare absolute sales across 17 sub-categories using a thin horizontal bar and overlaid endpoint.

**Insight:** Office Machines has the highest sales; Rubber Bands has the lowest.

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4f8dda35-59c0-4901-a933-b645db9a40c2" />

### 14. Lollipop Chart (Y axis)

**Title:** Total Sales by Product Sub Category

- Columns: Product Sub-Category
- Rows: SUM(Sales) duplicated
- Marks: Bar and automatic endpoint layer
- Endpoint label: Product Sub-Category

**Purpose:** Present the same product-sub-category comparison vertically.

**Insight:** The sales rankings are identical to the X-axis lollipop chart. Orientation and label encoding differ.

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/6bc6e0a9-b6eb-4473-8ddf-43baacc743e8" />

### 15. General Filters

**Title:** Total Sales by Sub Category

- Rows: Product Sub-Category
- Columns: SUM(Sales)
- Label: SUM(Sales)
- Filter: Product Sub-Category, general member selection

**Purpose:** Demonstrate the ability to restrict a categorical view to chosen sub-categories.

The saved general filter includes all category members. Changing selections in Tableau can restrict the chart without modifying the source records.

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/8b0889b1-0e09-4281-a15f-6d7b6e3b108b" />

### 16. Wildcard filters

**Title:** Total Sales by Sub Category

- Rows: Product Sub-Category
- Columns: SUM(Sales)
- Label: SUM(Sales)
- Filter: Product Sub-Category

**Purpose:** Demonstrate sub-category filtering.

The saved filter stores an explicit inclusion list of all 17 sub-categories. The worksheet is named Wildcard filters, but no persisted wildcard string was identified in its filter definition. A contains, starts-with or ends-with wildcard can be configured in Tableau to reproduce a wildcard-specific exercise.

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e275bf63-631c-4c48-bdcb-3303600ac2e4" />

### 17. Conditioal filters

**Title:** Total Sales by Sub Category

- Rows: Product Sub-Category
- Columns: SUM(Sales)
- Label: SUM(Sales)
- Condition: SUM(Sales) <= 100000

**Purpose:** Show only sub-categories whose aggregated sales do not exceed the threshold.

**Insight:** Rubber Bands, Labels and Scissors, Rulers and Trimmers meet the condition in the supplied source data.

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/bed46749-6e6a-42ff-ad72-bf51141aa359" />

### 18. Top Filter

**Title:** Total Sales by Sub Category

- Rows: Product Sub-Category
- Columns: SUM(Sales)
- Label: SUM(Sales)
- Filter: Top 5 product sub-categories by SUM(Sales), descending

**Purpose:** Focus on the five highest-sales sub-categories.

| Rank | Product sub-category | Sales |
|---:|---|---:|
| 1 | Office Machines | 2,168,697.14 |
| 2 | Tables | 1,896,008.14 |
| 3 | Telephones and Communication | 1,889,313.80 |
| 4 | Chairs & Chairmats | 1,761,836.55 |
| 5 | Copiers and Fax | 1,130,361.30 |

**Insight:** Tables is second in sales, but has negative aggregate profit. Revenue rankings should be interpreted alongside profitability.

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9fe14c16-d39c-4079-8d77-4f6f5520fbee" />

### 19. Symbol map

**Title:** Total Sales by States

- Columns: Longitude (generated)
- Rows: Latitude (generated)
- Detail: State
- Size: SUM(Sales)
- Labels: State and SUM(Sales)

**Purpose:** Compare the geographic distribution of sales across states.

**Insight:** California has the highest aggregate sales (1,372,210.21), followed by Illinois (959,327.29) and Texas (863,891.03).

The dataset contains 48 state categories. Geography is based on Tableau's generated coordinates.

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/eade4c19-090e-40c6-a91c-241a5df716c7" />

### 20. Filled Map

**Saved title:** Total Sales by States

**Actual encoded metric:** Total Profit by State

- Columns: Longitude (generated)
- Rows: Latitude (generated)
- Mark: Multipolygon
- Geometry: Tableau-generated state geometry
- Color: SUM(Profit)
- Labels: State and SUM(Profit)
- Detail: State

**Purpose:** Compare profitability by state using filled geographic areas.

**Insight:** Illinois records the highest state-level profit (108,532.02), followed by Texas (93,571.53) and Ohio (88,615.47). Montana records a net loss of 9,127.20.

The saved title references Sales, but the color and label encodings are Profit. Renaming this worksheet's title to Total Profit by State would improve accuracy.

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/706c6f47-f6fc-4c05-bb76-261c4a2c4025" />

### 21. Funnel Chart

**Title:** Total Sales by Region

- Rows: SUM(Sales)
- Color: Region
- Size: SUM(Sales)
- Labels: Region and SUM(Sales)

**Purpose:** Present and compare regional sales through a funnel-style view sized by aggregate Sales.

**Insight:** Central leads regional sales, followed by West, East and South.

The regions are parallel categories, not successive sales-pipeline stages. Therefore the view does not measure funnel conversion or drop-off.

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/5608b5eb-5215-4dff-90ac-db726d0bb301" />

### 22. Packed Bubbled chart

**Saved title:** Total Sales by Region

- Mark: Circle
- Size: SUM(Profit)
- Color: Region
- Labels: Region, Percent of Total Profit and SUM(Sales)

**Purpose:** Explore the regional mix of profit and sales.

**Insight:** Central has the highest aggregate profit and therefore the largest expected profit-sized bubble. South is second in profit, although it has the lowest sales.

The bubble size represents Profit, not Sales. The displayed sales labels and percentage-of-profit calculation are distinct encodings.

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/602af063-e3eb-40c9-b867-21db67550255" />

### 23. Sets

**Title:** Total Sales by Sub Category

- Rows: Product Sub-Category
- Columns: SUM(Sales)
- Color: IN/OUT of Bottom 5 Product Sub-Categories by Sales
- Label: SUM(Sales)

**Purpose:** Highlight the five lowest-sales sub-categories without removing the other sub-categories from the view.

| Bottom-five member | Sales |
|---|---:|
| Rubber Bands | 15,006.63 |
| Labels | 38,981.55 |
| Scissors, Rulers and Trimmers | 80,996.31 |
| Pens & Art Supplies | 167,107.22 |
| Envelopes | 174,085.80 |

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4b88a3d9-042b-470a-8300-b36f9b2fffb5" />

### 24. Parameters

**Title:** Total Sales by Sub Category

- Rows: Product Sub-Category
- Columns: SUM(Sales)
- Label: SUM(Sales)
- Filter: Top N by SUM(Sales)
- Parameter: Top N, integer range 1–10, saved value 10

**Purpose:** Allow dynamic control of how many highest-sales sub-categories are included in the view.

At the saved value of 10, the filter includes Office Machines, Tables, Telephones and Communication, Chairs & Chairmats, Copiers and Fax, Storage & Organization, Binders and Binder Accessories, Bookcases, Computer Peripherals and Appliances.

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/35b5637c-82e9-4503-95f7-1b45593e9946" />

### 25. Sets & Parmeters

**Title:** Total Sales by Sub Category

- Rows: Product Sub-Category
- Columns: SUM(Sales)
- Label: SUM(Sales)
- Color: IN/OUT of Set and Parameter
- Parameter: Top N by Set and Parameter, integer range 1–10, saved value 4

**Purpose:** Dynamically highlight the selected number of highest-sales sub-categories while retaining the full 17-category comparison.

At the saved value of 4, the expected IN members are Office Machines, Tables, Telephones and Communication, and Chairs & Chairmats. The remaining categories are OUT members.

This differs from the Parameters worksheet: a filter restricts the marks included, whereas set membership on Color highlights selected categories without excluding the others.

## Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3fe37a35-b44d-4d94-9ce4-938d36fb634b" />

## Insights

### [1] Overall Sales and Profitability

| Metric | Expected source result |
|---|---:|
| Total sales | 14,915,600.82 |
| Total profit | 1,521,767.96 |
| Aggregate profit margin | 10.20% |
| Order lines | 8,399 |
| Distinct orders | 5,496 |
| Order quantity | 214,777 |
| Negative-profit order lines | 4,264 |

Aggregate profit is positive even though many individual order lines record a loss. A line count alone does not establish how many distinct orders are unprofitable.

### [2] Regional Performance

| Region | Sales | Profit | Profit margin |
|---|---:|---:|---:|
| Central | 4,699,167.25 | 481,891.24 | 10.25% |
| East | 3,416,466.47 | 317,852.04 | 9.30% |
| South | 3,150,219.36 | 422,507.11 | 13.41% |
| West | 3,649,747.75 | 299,517.56 | 8.21% |

Central leads total sales and profit, whereas South has the strongest aggregate profit margin. West is second in sales but has the lowest profit and margin.

### [3] Product Category Performance

| Category | Sales | Profit | Profit margin |
|---|---:|---:|---:|
| Furniture | 5,178,590.54 | 117,432.99 | 2.27% |
| Office Supplies | 3,752,762.10 | 518,021.46 | 13.80% |
| Technology | 5,984,248.18 | 886,313.52 | 14.81% |

Technology accounts for approximately 40.12% of total sales and 58.24% of total profit. Furniture records substantial sales but a comparatively low profit margin.

### [4] Product Sub-Category Sales and Profit

| Sub-category (descending sales) | Sales | Profit |
|---|---:|---:|
| Office Machines | 2,168,697.14 | 307,712.93 |
| Tables | 1,896,008.14 | -99,062.53 |
| Telephones and Communication | 1,889,313.80 | 316,951.64 |
| Chairs & Chairmats | 1,761,836.55 | 149,649.73 |
| Copiers and Fax | 1,130,361.30 | 167,361.46 |
| Storage & Organization | 1,070,182.60 | 6,664.15 |
| Binders and Binder Accessories | 1,022,957.59 | 307,413.42 |
| Bookcases | 822,652.04 | -33,582.13 |
| Computer Peripherals | 795,875.94 | 94,287.48 |
| Appliances | 736,991.54 | 97,158.06 |
| Office Furnishings | 698,093.81 | 100,427.92 |
| Paper | 446,452.86 | 45,263.20 |
| Envelopes | 174,085.80 | 48,182.60 |
| Pens & Art Supplies | 167,107.22 | 7,564.78 |
| Scissors, Rulers and Trimmers | 80,996.31 | -7,799.25 |
| Labels | 38,981.55 | 13,677.17 |
| Rubber Bands | 15,006.63 | -102.67 |

Tables, Bookcases, Scissors, Rulers and Trimmers, and Rubber Bands record negative aggregate profits. Tables presents the clearest high-sales/negative-profit example.

### [5] Customer Segment Performance

| Segment | Sales | Profit | Profit margin |
|---|---:|---:|---:|
| Consumer | 3,063,611.08 | 287,959.98 | 9.40% |
| Corporate | 5,498,904.88 | 599,745.92 | 10.91% |
| Home Office | 3,564,763.87 | 318,354.10 | 8.93% |
| Small Business | 2,788,320.99 | 315,707.96 | 11.32% |

Corporate leads both sales and profit. Small Business has the highest aggregate margin among the four segments.

### [6] Annual Performance

| Year | Order lines | Sales | Profit |
|---|---:|---:|---:|
| 2009 | 2,153 | 4,209,139.46 | 434,538.79 |
| 2010 | 2,142 | 3,549,680.80 | 363,871.38 |
| 2011 | 2,002 | 3,436,816.70 | 381,455.99 |
| 2012 | 2,102 | 3,719,963.86 | 341,901.81 |

Sales peak in 2009, decline through 2011, and recover in 2012. Profit is highest in 2009 and lowest in 2012, despite 2012's sales recovery.

### [7] Shipping Mode Performance

| Ship Mode | Sales | Share of Sales | Profit Margin |
|---|---:|---:|---:|
| Delivery Truck | 6,224,878.72 | 41.73% | 4.33% |
| Express Air | 1,184,418.90 | 7.94% | 12.45% |
| Regular Air | 7,506,303.21 | 50.33% | 14.72% |

Regular Air has the largest aggregate sales and highest aggregate margin. These descriptive comparisons do not control for product mix, discounts or other differences.

Amounts and percentages are independently rounded; displayed components may differ from grand totals by small rounding amounts.

## Interactivity and Technical Concepts

| Feature | Where implemented | Function |
|---|---|---|
| Dimension filter | General Filters | Choose category members |
| Explicit member inclusion | Wildcard filters | Saved list of all sub-categories |
| Conditional filter | Conditioal filters | Include groups with Sales <= 100,000 |
| Top-N filter | Top Filter | Restrict view to fixed Top 5 |
| Integer parameter | Parameters | Dynamically restrict view to Top 1–10 |
| Bottom set | Sets | Highlight bottom-five membership |
| Dynamic Top-N set | Sets & Parmeters | Highlight Top-N membership while retaining other marks |
| Highlight action | Area Chart | Highlight selected Customer Segment |
| Quick table calculation | Four worksheets | Calculate percent of total based on view partition |
| Geographic role | Symbol map, Filled Map | Generate state location and geometry |

The workbook contains one generated highlight action, not a consolidated dashboard with synchronized filters.

## How to Open and Reproduce

1. Open the TWBX file in Tableau Desktop or a compatible Tableau application.
2. Navigate through the 25 worksheet tabs.
3. Inspect the Orders data source and extract connection.
4. If refreshing from the original source, update the Excel connection to the provided XLS file and select Orders.
5. Use the Parameters worksheet to adjust the Top N value between 1 and 10.
6. Use Sets & Parmeters to adjust the dynamic set membership.
7. Explore the General Filters, Top Filter and Conditioal filters worksheets to understand the different filtering techniques.
8. Use the Area Chart's selection-based Customer Segment highlight action.
9. Verify the extract against the source file before relying on current totals.
10. Optionally assemble selected worksheets into a dashboard as a separate future enhancement.

## Skills Demonstrated

- Excel source connection and Tableau extract creation
- Data-quality profiling and reconciliation
- Dimensions, measures and level of detail
- SUM aggregations and date hierarchy
- Percent-of-total table calculations
- Bar, column, stacked and 100% stacked charts
- Area and multi-series line charts
- Scatter plots and customer-level detail
- Pie, treemap, donut and lollipop charts
- Geographic symbol and filled maps
- Funnel-style and packed-bubble visualizations
- General, conditional and Top-N filters
- Static and dynamic set membership
- Integer parameter controls
- Selection-based highlight actions
- Business sales and profitability analysis

## Future Enhancements

- Assemble an interactive executive dashboard using the most relevant worksheets.
- Add sales, profit, margin and distinct-order KPI cards.
- Add dashboard-wide filters for Region, Customer Segment and Order Date.
- Define a clean wildcard filter example with a saved match pattern.
- Verify and explicitly set percent-of-total addressing for within-region comparisons.
- Correct titles where Sales and Profit encodings differ.
- Add product-level profitability and discount analysis.
- Investigate order returns only after joining or relating Returns at a suitable order-level grain.
- Review Customer Name and other potentially identifying data before publishing extracts or screenshots.
- Consider using bars rather than packed bubbles and funnel-style shapes for more precise regional comparisons.

These are proposed improvements, not features claimed to exist in the current workbook.

## Repository Structure

~~~text
Superstore-Tableau-Worksheet-Portfolio/
├── README.md
├── Super Store Analysis Worksheet.twbx
├── Sample+-+Superstore+Sales+(Excel).xls
└── Screenshots
~~~

## Conclusion

This project demonstrates the development of a broad Tableau visualization portfolio using the Superstore Orders dataset.

The workbook combines a packaged Hyper extract with 25 analytical worksheets and a variety of visual encodings, table calculations, filters, sets and parameters. It illustrates how retail sales and profit data can be analyzed from several dimensions and how user-controlled rankings and visual comparisons can support deeper exploration.

The supplied workbook is documented without claiming a dashboard that was not created or reporting unverified live extract results.

---

**Author:** Preetham Chinthakindi

**Tools:** Tableau | Microsoft Excel | Hyper Extract | Data Visualization | Sales Analytics
