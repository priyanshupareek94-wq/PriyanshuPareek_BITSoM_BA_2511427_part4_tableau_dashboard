---

 Task 1: Data Connection & Structural Inspection Audit

The retail dataset `dashboard_sales_data.xlsx` was successfully ingested into the Tableau workspace. A comprehensive metadata audit was performed to classify and verify field schemas, logical roles, and aggregation hierarchies before visual rendering.

 1. Date Fields (Temporal Dimensions)
*   **Order Date:** [DataType: Date] — The transactional timestamp marking when the sale was finalized. Used as the primary temporal anchor for the continuous time-series trend line.
*   **Ship Date:** [DataType: Date] — The fulfillment timestamp marking when product shipment left the warehouse log. Used jointly with `Order Date` to compute the calculated tracking measure `Delivery Days`.

 2. Geographic Fields (Spatial Dimensions)
*   **Region:** [DataType: String | Geographic Role: Region] — High-level corporate market segmentation (e.g., East, West, Central, South).
*   **State / Province:** [DataType: String | Geographic Role: State/Province] — Granular geographical nodes used to map local store footprints and isolate regional profit leakages on the Filled Map.

3. Categorical Fields (Structural Dimensions)
*   **Category:** [DataType: String] — Macro product classification tier (e.g., Technology, Furniture, Office Supplies).
*   **Sub-Category:** [DataType: String] — Micro product line identifier (e.g., Tables, Phones, Fasteners, Accessories) used to construct the margin drill-down hierarchy.
*   **Customer Segment:** [DataType: String] — The classification behavior group profile of the buyer account (e.g., Consumer, Corporate, Home Office).
*   **Ship Mode:** [DataType: String] — The logistics distribution tier selected for dispatch (e.g., First Class, Second Class, Standard Class, Same Day).

 4. Numerical Measures (Continuous Vectors)
*   **Sales:** [DataType: Decimal | Default Aggregation: SUM] — Gross revenue generated per transactional row node before markdown extractions.
*   **Profit:** [DataType: Decimal | Default Aggregation: SUM] — Net income yield per transaction. Can take negative values representing operating cash drains.
*   **Quantity:** [DataType: Integer | Default Aggregation: SUM] — The precise item count fulfilled per individual stock-keeping unit (SKU) order.
*   **Discount:** [DataType: Decimal | Default Aggregation: AVG] — The promotional price slash ratio applied to the catalog price matrix (ranging from 0.0 to 1.0).

 5. Binary & Flag Fields (Logical Dimensions)
*   **Returned:** [DataType: String / Boolean Flag] — Ingested as a binary indicator (`Yes` / `No` or `1` / `0`) tracking post-purchase product rejections. Formed the foundational logical baseline vector for building the computed `Return Rate` field.

---

 Core Metadata Assumptions Documented for Leadership

1.  **Data Integrity Constant:** Every record in the spreadsheet represents a single, unique item layer within an order node. Aggregations using `COUNTD([Order ID])` are safely assumed to represent individual distinct transactional events.
2.  **Discount Linear Scaling:** The `Discount` field is treated as an operational policy vector. For scatter correlation plots, it is left unaggregated at the transactional grain to identify exact pricing inflection boundaries where profitability drops off.
3.  **Null-Value Handling:** Any blank entries inside the binary `Returned` flag column are logically evaluated as `No` (0), meaning the transaction remained final without warehouse rejection logs.

---

 Task 2: Core Tableau Calculated Fields & Logic Formulation

To unlock deep executive visibility across our operations, 5 robust logical calculated fields were developed within the Tableau metadata architecture. The technical formulas and business applications are structured below:

| Calculated Field | Technical Tableau Syntax / Formula | Analytical Purpose & Executive Value |
| :--- | :--- | :--- |
| **Profit Margin** | `SUM([Profit]) / SUM([Sales])` | Measures the true bottom-line pricing efficiency per dollar generated. Formatted as a Percentage to isolate baseline financial leaks instantly. |
| **Cost** | `[Sales] - [Profit]` | Isolates total cost of goods sold (COGS) alongside freight/logistics charges, enabling a clean evaluation of layout overheads. |
| **Average Order Value** | `SUM([Sales]) / COUNTD([Order ID])` | Tracks the average transaction ticket size. Critical for evaluating customer shopping capacity and designing cross-selling strategies. |
| **Return Rate** | `COUNTD(IF [Returned] = "Yes" THEN [Order ID] END) / COUNTD([Order ID])` | Monitors operational leakage and risk. Quantifies post-purchase customer rejection layers across regions and categories. |
| **Shipping Delay Bucket** | `IF [Delivery Days] <= 2 THEN "0-2 Days (Fast)" ELSEIF [Delivery Days] <= 5 THEN "3-5 Days (Standard)" ELSE "6+ Days (Delayed)" END` | Categorizes historical shipping strings into distinct categorical logistics buckets to benchmark carrier fulfillment speeds. |

---

 Technical Implementation Notes for Tableau Verification

1. **Aggregation Integrity (`Profit Margin` & `AOV`):** Formulas leverage `SUM` and `COUNTD` explicitly instead of row-level math. This guarantees that when filters are tweaked or data is aggregated at macro levels, metrics re-calculate with flawless precision.
2. **Distinct Counting Vector (`COUNTD`):** Using `COUNTD([Order ID])` instead of a regular row count prevents duplicate SKU rows within a single basket from artificially deflating our actual ticket metrics or return trends.

---

 Task 3: Comprehensive Tableau Sheets Configuration Blueprint

The Tableau packaged workbook `tableau/executive_dashboard.twbx` implements 7 foundational data views configured to map continuous retail dynamics. The analytical configuration matrices are structured below:

 1. Sales Trend View (Time-Series Axis)
*   **Required Purpose:** Illustrate multi-year gross sales velocity and isolate cyclical demand patterns.
*   **Tableau Configuration:** 
    *   **Columns (X-Axis):** `Order Date` (Continuous Month/Quarter Hierarchy)
    *   **Rows (Y-Axis):** `SUM(Sales)`
    *   **Marks Card / Color:** `YEAR(Order Date)` applied as a discrete color dimension to draw Year-over-Year (YoY) variance lines.

 2. Regional Performance View (Geographic Spatial Grid)
*   **Required Purpose:** Display geographical sales density and locate pockets of absolute profit concentration or leakage.
*   **Tableau Configuration:** 
    *   **Detail Layer:** `State / Province` mapped to geographic polygon boundaries.
    *   **Color Encoder:** `SUM(Profit)` mapped to a high-contrast Diverging Red-to-Green color palette.
    *   **Tooltip Triggers:** Integrated `SUM(Sales)` and calculated `Profit Margin` to display deep metrics on hover.

 3. Category Profitability View (Multi-Tier Hierarchy)
*   **Required Purpose:** Evaluate cross-category margins to isolate high-performing inventory from underperforming lines.
*   **Tableau Configuration:** 
    *   **Rows (Y-Axis):** `Category` nested sequentially into `Sub-Category`.
    *   **Columns (X-Axis):** `SUM(Sales)` mapped to bar lengths.
    *   **Color Scale:** Calculated field `Profit Margin` applied as a saturation gradient to flag toxic product lines immediately.

 4. Customer Segment View (Comparative Matrix)
*   **Required Purpose:** Benchmark shopping volumes and basket value attributes across core buyer profiles.
*   **Tableau Configuration:** 
    *   **Rows (Y-Axis):** `Customer Segment` (Consumer, Corporate, Home Office).
    *   **Columns (X-Axis):** Dual-Axis matrix showing `SUM(Sales)` alongside the computed field `Average Order Value (AOV)`.
    *   **Labels:** Active metrics displayed at the end of each bar node.

 5. Shipping Performance View (Logistics Efficiency Lineup)
*   **Required Purpose:** Assess the operational impact of delivery speeds across selected transit tiers.
*   **Tableau Configuration:** 
    *   **Rows (Y-Axis):** `Ship Mode`.
    *   **Columns (X-Axis):** Percentage distribution stacked bars tracking the logical field `Shipping Delay Bucket`.
    *   **Color Coding:** Green for *Fast*, Amber for *Standard*, and Deep Red for *6+ Days Delayed*.

 6. Discount vs. Profit View (Correlation Regression Plane)
*   **Required Purpose:** Graph the mathematical erosion of net earnings against promotional price markdown ratios.
*   **Tableau Configuration:** 
    *   **Columns (X-Axis):** `Discount` (unaggregated transactional vector).
    *   **Rows (Y-Axis):** `Profit`.
    *   **Detail Layer:** Row ID / Customer Segment.
    *   **Reference Indicators:** A hard static constant baseline drawn at $Y = 0$ to separate the loss domain from profitable transactions.

 7. Return Analysis View (Reverse Logistics Map)
*   **Required Purpose:** Identify which categories or regional territories present the highest product rejection risk.
*   **Tableau Configuration:** 
    *   **Columns (X-Axis):** `Category`.
    *   **Rows (Y-Axis):** Calculated field `Return Rate` displayed as a precision bar metric.
    *   **Sorting Hierarchy:** Ranked in descending order to surface high-risk operational leakages instantly.

---

 Task 5: Executive Dashboard Architecture & Interactivity Blueprint

The master dashboard assembled in `tableau/executive_dashboard.twbx` follows a strict corporate grid layout engineered to optimize executive cognitive processing. Below is the technical wireframe, KPI formulation matrix, and interactive filtering framework implemented:

 1. Core Visual Layout Grid (5 Charts Integrated)
The dashboard layout is designed hierarchically from top-left (macro context) to bottom-right (granular actions):
1.  **Sales Trend View (Top Panel - Left):** Displays continuous monthly sales velocity and Year-over-Year (YoY) trajectories.
2.  **Regional Performance View (Top Panel - Right):** A Filled Choropleth Map providing an immediate geographic diagnostic of revenue density.
3.  **Category Profitability View (Middle Panel - Left):** A nested horizontal bar matrix highlighting structural product line profit leaks.
4.  **Customer Segment View (Middle Panel - Right):** A comparative Dual-Axis bar chart breaking down shopping ticket capacity (AOV).
5.  **Shipping Performance View (Bottom Panel):** A 100% stacked horizontal logistics bar chart mapping operational delivery delays.

 2. Summary Metric Grid (3 Core KPI Cards)
Positioned horizontally directly beneath the main dashboard header to anchor immediate executive visibility:
*   **KPI Card 1: Gross Sales Velocity**
    *   *Technical Definition:* `SUM([Sales])`
    *   *Visual Formatting:* Rendered in high-visibility bold typography, formatted to corporate currency thresholds (e.g., `$1.24M`).
*   **KPI Card 2: Net Operational Profit**
    *   *Technical Definition:* `SUM([Profit])`
    *   *Visual Formatting:* Dynamically color-coded to shift to intense Red if trailing values cross into negative loss bounds.
*   **KPI Card 3: Dynamic Profit Margin**
    *   *Technical Definition:* Calculated Field `SUM([Profit]) / SUM([Sales])`
    *   *Visual Formatting:* Locked to a clean precision Percentage layout layout (e.g., `14.2%`).
 3. Interactive Filtering Engine (3 Corporate Filters)
Placed in a dedicated vertical control panel on the right-hand margin, configured as global parameters affecting all views simultaneously:
1.  **Region Filter:** Global Single-Value Dropdown selection allowing executives to drill down into localized market nodes (East, West, Central, South).
2.  **Category Filter:** Multi-Select Checkbox filter enabling comparative isolation of specific inventory types (Technology, Furniture, Office Supplies).
3.  **Order Date Filter:** A continuous slider array setting precise timeline boundaries to evaluate specific fiscal quarters or campaign intervals.

 4. Advanced Dashboard Actions & Cross-Filtering Interaction
*   **Action Configuration:** A dynamic **"Select-to-Filter"** worksheet action is mapped directly onto the **Regional Performance Map**.
*   **Fulfillment Interaction Logic:** When an executive clicks on any specific State node (e.g., *California*) on the map, the entire dashboard instantly updates. The *Sales Trend View* isolates the temporal trajectory of that state, the *Category Bar Chart* re-ranks local stock performance, and the *Shipping Stacked Bars* update to show local fulfillment delay buckets for that territory alone. Clicking a blank area restores global aggregates instantly.