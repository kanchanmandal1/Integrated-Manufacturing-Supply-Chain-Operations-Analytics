# End-to-End Automotive Manufacturing Analytics Project
## Mahindra & Mahindra – Integrated Manufacturing, Supply Chain & Operations Analytics

**Tools:** Python | SQL Server | Power BI | DAX | Excel  
**Industry:** Automotive Manufacturing  
**Selected Company:** Mahindra & Mahindra Limited  
**Reference Vehicle:** Mahindra Scorpio-N  
**Project Type:** End-to-End Business & Data Analytics  
**Data:** Synthetic / Simulated Data

---

## 1. Project Overview

This project focuses on developing an integrated manufacturing and supply chain analytics solution using Mahindra & Mahindra's automotive business as a reference.

The project simulates an automotive manufacturing environment inspired by the production and supply chain processes associated with the Mahindra Scorpio-N.

It covers the complete operational value chain, from procurement of raw materials and inventory management to production, quality inspection, machine maintenance, and finished-goods delivery.

Using Python, SQL Server, and Power BI, the project generates, stores, processes, analyzes, and visualizes synthetic operational data to evaluate business performance and identify opportunities for improvement.

The objective is to demonstrate how data analytics can support operational decision-making, improve manufacturing efficiency, optimize procurement and inventory, reduce production losses, and strengthen supply chain performance.

> **Data Disclaimer:** This is an independent academic and portfolio project. All datasets are synthetically generated and do not represent actual Mahindra & Mahindra operational records, supplier contracts, production figures, costs, or company performance.

---

## 2. Project Objectives

The primary objectives are:

1. Develop a simulated automotive manufacturing database representing interconnected business operations.
2. Generate synthetic datasets for procurement, inventory, production, quality, maintenance, and logistics.
3. Build a structured relational database using SQL Server.
4. Perform data cleaning, validation, transformation, and analysis using SQL.
5. Develop operational KPIs using Power BI and DAX.
6. Create interactive dashboards to monitor business performance.
7. Identify operational inefficiencies, performance gaps, and improvement opportunities.
8. Translate analytical findings into actionable business recommendations.

---

## 3. Project Scope: Six Major Analytics Areas

The project is divided into six interconnected analytics modules.

### 3.1 Procurement & Supplier Analytics

**Business Focus:** Evaluate supplier performance, purchasing efficiency, procurement costs, and delivery reliability.

**Key Business Questions:**

- Which suppliers receive the highest procurement value?
- Which suppliers offer the most competitive material rates?
- How frequently do suppliers deliver late?
- What percentage of ordered quantities are received?
- Which suppliers have high rejection rates?
- How dependent is procurement on a small group of suppliers?

**KPIs:**

| KPI | Purpose |
|---|---|
| Total Procurement Value | Measure total purchasing expenditure |
| Total Purchase Orders | Measure procurement activity |
| Average Purchase Order Value | Evaluate average order size |
| Average Ordered Rate | Evaluate average material purchase rate |
| Supplier-wise Procurement Value | Compare supplier contribution |
| Supplier On-Time Delivery Rate | Measure delivery reliability |
| Supplier Lead Time | Measure procurement delivery duration |
| Average Lead Time | Evaluate overall delivery speed |
| Order Fulfilment Rate | Measure quantity received against quantity ordered |
| Material Rejection Rate | Evaluate incoming material quality |
| Supplier Rejection Rate | Compare supplier quality performance |
| Purchase Price Variance | Compare actual purchase rates against standard rates |
| Supplier Dependency Ratio | Measure procurement concentration |
| Top Supplier Contribution | Identify major supplier spending concentration |

### 3.2 Inventory Analytics

**Business Focus:** Monitor inventory availability, stock movements, material utilization, and inventory costs.

**Key Business Questions:**

- How much inventory is available across factories?
- Which materials have excess inventory?
- Which materials are below safety stock?
- Which materials are at risk of stockout?
- How efficiently is inventory being utilized?
- How much capital is tied up in inventory?

**KPIs:**

| KPI | Purpose |
|---|---|
| Total Inventory Quantity | Measure total stock available |
| Total Inventory Value | Measure financial value of inventory |
| Opening Stock | Measure starting inventory |
| Total Material Receipts | Measure accepted incoming materials |
| Total Material Issues | Measure materials issued to production |
| Inventory Adjustments | Monitor stock corrections |
| Closing Stock | Calculate remaining inventory |
| Available Inventory | Measure usable stock |
| Reserved Inventory | Measure stock committed to operations |
| Inventory Utilization Rate | Evaluate inventory usage |
| Inventory Turnover Ratio | Measure inventory movement relative to consumption |
| Days Inventory Outstanding | Estimate how long inventory remains in stock |
| Stockout Rate | Measure materials experiencing stockouts |
| Below Reorder Level Count | Identify materials requiring replenishment |
| Below Safety Stock Count | Identify materials at risk |
| Excess Inventory Value | Estimate value of inventory above defined limits |

### 3.3 Production Analytics

**Business Focus:** Evaluate manufacturing output, production efficiency, capacity utilization, and production planning.

**Key Business Questions:**

- How many vehicles are produced?
- How does actual production compare with planned production?
- Which factories achieve the highest production output?
- Which machines contribute most to production?
- Are production targets being achieved?
- How efficiently is available production capacity being utilized?

**KPIs:**

| KPI | Purpose |
|---|---|
| Planned Production | Measure scheduled production |
| Actual Production | Measure completed production |
| Production Achievement Rate | Compare actual and planned production |
| Total Production Output | Measure overall manufacturing output |
| Factory-wise Production | Compare factory performance |
| Monthly Production Trend | Monitor output over time |
| Production Growth Rate | Measure changes in production |
| Production Capacity Utilization | Evaluate capacity usage |
| Production Efficiency | Compare actual output with expected output |
| Average Daily Production | Measure average production volume |
| Product-wise Production | Compare output by vehicle variant |
| Production Variance | Identify differences between planned and actual output |

### 3.4 Quality Analytics

**Business Focus:** Monitor product quality, defect levels, inspection outcomes, and rejection performance.

**Key Business Questions:**

- What percentage of produced vehicles pass inspection?
- Which defect types occur most frequently?
- Which factories have higher defect rates?
- How much production requires rework?
- What are the major contributors to quality losses?

**KPIs:**

| KPI | Purpose |
|---|---|
| Total Units Inspected | Measure inspection volume |
| Total Units Passed | Measure accepted production |
| Total Units Rejected | Measure rejected production |
| First Pass Yield (FPY) | Measure units passing inspection without rework |
| Defect Rate | Measure defective units relative to inspected units |
| Rejection Rate | Measure rejected production |
| Rework Rate | Measure production requiring rework |
| Total Defects | Count identified defects |
| Defects per Unit | Measure average defects per inspected unit |
| Defect-wise Distribution | Identify frequent defect categories |
| Factory-wise Defect Rate | Compare factory quality performance |
| Quality Cost | Evaluate simulated quality-related costs, if cost data is available |

### 3.5 Maintenance Analytics

**Business Focus:** Evaluate machine reliability, downtime, maintenance activity, and maintenance costs.

**Key Business Questions:**

- Which machines experience the highest downtime?
- What are the major causes of machine breakdown?
- How much production time is lost?
- How frequently are machines maintained?
- Which machines require more maintenance expenditure?

**KPIs:**

| KPI | Purpose |
|---|---|
| Total Downtime Hours | Measure lost operating time |
| Total Breakdown Events | Count machine breakdowns |
| Planned Maintenance Hours | Measure scheduled maintenance time |
| Unplanned Downtime Hours | Measure unexpected stoppages |
| Mean Time Between Failures (MTBF) | Measure average operating time between failures |
| Mean Time To Repair (MTTR) | Measure average repair duration |
| Machine Availability | Evaluate machine operating availability |
| Machine Reliability | Evaluate failure-free operation |
| Maintenance Cost | Measure maintenance expenditure |
| Maintenance Cost per Machine | Compare machine maintenance expenses |
| Preventive Maintenance Compliance | Evaluate completion of scheduled maintenance |
| Machine-wise Downtime | Identify machines causing major production losses |

### 3.6 Logistics & Delivery Analytics

**Business Focus:** Evaluate finished-goods movement, order fulfilment, delivery reliability, and transportation performance.

**Key Business Questions:**

- How many customer orders are fulfilled?
- What percentage of deliveries arrive on time?
- Which orders experience the longest delays?
- Which factories or delivery routes have higher delays?
- How efficiently are customer orders fulfilled?

**KPIs:**

| KPI | Purpose |
|---|---|
| Total Customer Orders | Measure incoming order volume |
| Total Units Ordered | Measure customer demand |
| Total Units Delivered | Measure completed deliveries |
| Order Fulfilment Rate | Compare delivered quantity with ordered quantity |
| On-Time Delivery Rate | Measure delivery reliability |
| Average Delivery Lead Time | Measure time required for delivery |
| Delivery Delay | Measure delay against promised delivery date |
| Delayed Order Count | Identify delayed orders |
| Pending Order Quantity | Measure outstanding customer demand |
| Delivery Completion Rate | Measure completed delivery orders |
| Factory-wise Delivery Performance | Compare delivery performance across factories |
| Customer-wise Order Fulfilment | Evaluate customer order servicing |

---

## 4. Dataset Development

Since actual company operational data is not publicly available for this project, synthetic data is generated using Python.

The generated data simulates realistic manufacturing and supply chain activities.

### Data Generation Approach

**Python Libraries:**

- Pandas
- NumPy
- Random
- Datetime

The datasets are generated using defined business rules, assumptions, and simulated relationships between operational activities.

**Examples:**

- Purchase orders are associated with suppliers and factories.
- Purchase order items are linked to raw materials.
- Accepted material receipts are calculated after accounting for rejected quantities.
- Inventory movements include opening balances, receipts, issues, and adjustments.
- Production records represent simulated manufacturing output.
- Quality inspections are associated with production activity.
- Downtime and maintenance records represent simulated machine operations.
- Customer orders are connected with finished-goods deliveries.

Where possible, data is derived from related operational records rather than generated independently. Some operational variables are independently simulated where detailed underlying relationships are not available.

### Database Tables

The project uses dimension and fact tables to organize the data.

**Dimension Tables**

| Table | Description |
|---|---|
| DimDate | Calendar and date information |
| DimFactory | Factory information |
| DimSupplier | Supplier information |
| DimMaterial | Raw material information |
| DimProduct | Finished vehicle information |
| DimMachine | Machine information |
| DimCustomer | Customer and dealer information |
| DimEmployee | Employee information |

**Fact and Operational Tables**

| Table | Description |
|---|---|
| FactBOM | Bill of Materials and material requirements |
| FactPurchaseOrder | Purchase order information |
| FactPurchaseOrderItem | Individual purchased materials and quantities |
| FactInventory | Inventory information and/or stock records |
| FactProduction | Production activity and output |
| FactDowntime | Machine downtime records |
| FactMaintenance | Maintenance activities and costs |
| FactQuality | Quality inspection records |
| FactDefects | Defect details and categories |
| FactSalesOrder | Customer and dealer orders |
| FactDelivery | Finished-goods delivery information |

The final database structure and table grain are documented according to the actual generated datasets.

---

## 7. Tools & Technologies

| Tool | Application |
|---|---|
| Python | Synthetic data generation and initial data preparation |
| Pandas | Data manipulation and transformation |
| NumPy | Numerical calculations and simulation |
| SQL Server | Relational database development and data storage |
| SQL | Data cleaning, validation, joins, aggregations, and analysis |
| Power Query | Data transformation and preparation in Power BI |
| Power BI | Interactive dashboards and business reporting |
| DAX | KPI calculations and analytical measures |
| Excel | Data inspection and basic validation |
| GitHub | Project documentation, version control, and portfolio presentation |

---

## 8. Project Execution: End-to-End Workflow

The project follows a structured analytical workflow.

### Stage 1 – Business Understanding

- Select Mahindra & Mahindra as the reference company.
- Select Scorpio-N as the reference vehicle.
- Understand automotive manufacturing processes.
- Define business problems and analytical objectives.
- Identify six major analytics areas and their KPIs.

### Stage 2 – Data Generation Using Python

- Generate synthetic dimension tables.
- Generate procurement and supplier data.
- Generate inventory data.
- Generate production data.
- Generate quality data.
- Generate maintenance data.
- Generate logistics and delivery data.
- Establish relationships between datasets where appropriate.

### Stage 3 – Database Development Using SQL Server

- Create the manufacturing analytics database.
- Create dimension and fact tables.
- Define primary and foreign keys where appropriate.
- Import generated CSV files.
- Establish relational connections.
- Validate data consistency and integrity.

### Stage 4 – SQL Data Preparation and Analysis

- Inspect table structures.
- Identify missing and duplicate records.
- Validate business rules.
- Perform joins and aggregations.
- Create analytical views.
- Calculate and validate selected operational KPIs.

### Stage 5 – Power BI Data Modeling

- Connect Power BI to SQL Server.
- Import required tables and views.
- Configure relationships.
- Organize the data model.
- Perform additional transformations using Power Query.

### Stage 6 – KPI Development Using DAX

- Create measures for operational KPIs.
- Calculate procurement and supplier performance.
- Calculate inventory performance.
- Calculate production efficiency.
- Calculate quality performance.
- Calculate maintenance performance.
- Calculate logistics performance.

### Stage 7 – Dashboard Development

- Develop separate dashboards for the six analytics areas.
- Create KPI cards, charts, tables, and trend analyses.
- Add slicers for factory, supplier, material, product, and date.
- Enable interactive filtering and drill-down analysis.

### Stage 8 – Business Insights and Recommendations

- Identify operational bottlenecks.
- Compare factory and supplier performance.
- Identify material shortages and excess inventory.
- Evaluate production and machine efficiency.
- Identify quality and delivery issues.
- Develop data-driven recommendations.

---

## 9. Expected Business Outcomes

The project aims to demonstrate how integrated analytics can support the following business decisions:

| Business Area | Potential Improvement Opportunity |
|---|---|
| Procurement | Better supplier selection and purchasing decisions |
| Supplier Management | Improved delivery reliability and quality monitoring |
| Inventory | Reduced excess stock and material shortages |
| Production | Improved production planning and capacity utilization |
| Quality | Reduced defects, rejection, and rework |
| Maintenance | Reduced unplanned downtime and maintenance costs |
| Logistics | Improved delivery reliability and order fulfilment |

These are potential improvement opportunities to be evaluated through the simulated analysis, not verified improvements achieved by Mahindra & Mahindra.

---

## 10. Project Limitations

- All operational datasets are synthetically generated.
- The project does not use confidential or internal Mahindra & Mahindra data.
- Simulated supplier names, rates, costs, production volumes, and operational KPIs are illustrative.
- The results cannot be interpreted as actual company performance.
- Some relationships are simplified to make the simulation manageable and suitable for analytics learning.
- Business recommendations are based on the assumptions and patterns present in the synthetic datasets.

---

## 11. Final Deliverables

The planned project deliverables include:

1. Python notebooks for synthetic data generation.
2. CSV datasets for all business functions.
3. SQL Server database containing dimension and fact tables.
4. SQL scripts for data preparation, validation, and analysis.
5. Power BI data model.
6. DAX measures for operational KPIs.
7. Six interactive Power BI dashboards.
8. Business insights and recommendations.
9. Project documentation and GitHub repository.

---

## 12. Key Learning Outcomes

Through this project, I aim to demonstrate practical knowledge of:

- Business problem identification and KPI development.
- Synthetic data generation and data preparation using Python.
- Relational database design and SQL querying.
- Data cleaning, validation, and transformation.
- Data modeling and DAX calculations.
- Interactive dashboard development using Power BI.
- Manufacturing, procurement, inventory, and supply chain analytics.
- Converting operational data into meaningful business insights.

---

