# 📊 Superstore Sales Dashboard – Power BI Project

## 📌 Project Overview
The **Superstore Sales Dashboard** is an interactive Power BI report built to analyze retail sales performance.
The dashboard provides insights into:
* Total Sales and Profit
* Regional performance
* Monthly trends
* Customer segments
* Shipping performance
* Product category analysis
This project demonstrates strong Power BI skills including data modeling, DAX calculations, and interactive visualization design.

## 🎯 Project Objectives
* Monitor overall business performance
* Compare sales and profit trends over time
* Identify top-performing regions and categories
* Analyze customer segments and payment modes
* Evaluate shipping efficiency

## 📊 Dashboard Components
### 🔹 KPI Cards
* Total Sales
* Total Profit
* Number of Regions
* Average Ship Days

### 🔹 Visualizations
* Sales by Payment Mode (Donut Chart)
* Sales by Segment (Donut Chart)
* Sales by Region (Donut Chart)
* Sales by Month & Year (Line Chart)
* Profit by Month & Year (Line Chart)
* Sales by Ship Mode (Bar Chart)
* Sales by Category (Bar Chart)
* Sales by Sub-Category (Bar Chart)
* Sales & Profit by State (Map)
* Region Slicer (Central, East, South, West)

## 🧮 DAX Measures Used

DAX
Total Sales = SUM(Sheet1[Sales])
Total Profit = SUM(Sheet1[Profit])
Region Count = DISTINCTCOUNT(Sheet1[Region])
Average Ship Days = 
AVERAGEX(
    Sheet1,
    DATEDIFF(Sheet1[Order Date], Sheet1[Ship Date], DAY)
)


### Year Comparison
Sales LY = 
CALCULATE(
    [Total Sales],
    SAMEPERIODLASTYEAR(Sheet1[Order Date])
)
Profit LY = 
CALCULATE(
    [Total Profit],
    SAMEPERIODLASTYEAR(Sheet1[Order Date])
)

## 🛠 Power BI Skills Demonstrated
* Data Import and Transformation (Power Query)
* Data Modeling
* Creating Relationships
* Writing DAX Measures
* Time Intelligence Functions
* Interactive Slicers
* KPI Cards
* Map Visuals
* Dashboard Design & Formatting


## 📈 Key Insights
* Consumer segment contributes the highest revenue.
* West region generates the highest sales.
* Office Supplies category leads in sales.
* Standard shipping mode is most frequently used.
* Sales show steady monthly growth trend.


## 🚀 How to Use
1. Open the `.pbix` file in Power BI Desktop.
2. Use the Region slicer to filter data.
3. Hover over visuals for detailed tooltips.
4. Analyze trends using monthly comparison charts.


## 👩‍💻 Author
**Sakshi Verma**
Power BI | DAX | Data Analytics

