# Lot Dashboard

## Overview

The Lot Dashboard provides detailed insights into how contracts are divided into smaller parts, known as lots, within EU public procurement. Analyzing lots helps understand contract structure, competition levels, and opportunities for Small and Medium-sized Enterprises (SMEs).

A **lot** is an independent segment of a larger contract that can be bid on and awarded separately. This practice allows specialized companies to bid on parts of a large project and can increase participation.

### Use Case: Investigating Award Criteria for Multi-Lot Contracts

> **Scenario**: As a procurement analyst, you want to understand if contracts divided into many lots (potentially favouring SME participation) tend to use different award criteria compared to single-lot contracts, using this dashboard to explore award patterns.
>
> **Step-by-step guide**:
>
> 1.  **Filter for Multi-Lot Contracts**
>     *   In the 'Lot Distribution Insights' section, view the top bar chart (contract volume by number of lots).
>     *   Click and drag (brush) across the bars representing contracts with a higher number of lots (e.g., 10 lots or more) to apply a filter.
> 2.  **Analyze Award Criteria**
>     *   Scroll down to the 'Award Criteria Analysis' bar chart.
>     *   Observe the distribution of criteria (Price, Cost, Quality) specifically for the filtered multi-lot contracts.
>     *   Note the relative frequency of each criterion type.
> 3.  **Compare with Overall Trends (Optional)**
>     *   Clear the filter applied in Step 1 (usually via the filter panel or an 'x' icon on the filter itself).
>     *   Observe the overall distribution of award criteria again.
>     *   *Tip*: Compare the filtered view (Step 2) with the overall view to see if multi-lot contracts emphasize criteria like 'Quality' more or less than average.
>
> **Outcome**: You can identify whether contracts with a higher number of lots tend to prioritize different award criteria (e.g., moving beyond just price), which can inform strategies for bidding or policy adjustments related to SME access.

## Visualization Components

### 1. Lot Distribution Insights

This section shows how contracts are typically divided into lots.

**Key Metrics:**
*   **Average Lots per Contract**: Currently **3.82**. Note that this average is heavily influenced by a small number of contracts with very many lots.
*   **Percentile Ranks**: Show the percentage of contracts with a certain number of lots or fewer:
    *   Up to 1 Lot: 70.3%
    *   Up to 5 Lots: 89.3%
    *   Up to 10 Lots: 94.2%
    *   Up to 50 Lots: 98.9%
    *   *Insight*: The vast majority of contracts have 10 lots or fewer.

| Description | Encoding | Interactivity | Notes |
|-------------|----------|----------------|-------|
| <small>Bar charts showing contract distribution by number of lots (volume and value)</small> | <small>`Y`: Number of lots per contract<br>`X`: Contract count (top) / Contract value (bottom)<br>`Color`: Value range (optional)</small> | <small>`Hover`: Shows details<br>`Click/Brush`: Filters dashboard by lot count range</small> | <small>Separate plots show volume vs. value. Distribution is highly skewed.</small> |

### 2. Award Criteria Analysis

This chart shows the frequency of different criteria used to award contract lots.

**Main Criteria Types:**
*   **Price**: Based solely on the lowest financial offer.
*   **Cost**: Considers broader costs, like lifecycle or total ownership cost.
*   **Quality**: Includes non-financial factors like technical merit, environmental standards, or social aspects.

| Description | Encoding | Interactivity | Notes |
|-------------|----------|----------------|-------|
| <small>Bar chart showing the frequency of different award criteria used per lot</small> | <small>`X`: Award criteria type<br>`Y`: Frequency of use<br>`Color`: Criteria category</small> | <small>`Hover`: Shows details<br>`Click`: Filters dashboard by criteria type</small> | <small>Price is the most common criterion. Data completeness varies.</small> |

### 3. Geographic Distribution Map

This map visualizes where contracting authorities are located across the EU, based on NUTS regions.

| Description | Encoding | Interactivity | Notes |
|-------------|----------|----------------|-------|
| <small>Interactive map showing contract origin density by NUTS region</small> | <small>`Color Intensity`: Contract volume per region<br>`Region`: NUTS levels (0-3)</small> | <small>`Hover`: Shows region name & count<br>`Click`: Filters dashboard by region<br>`Zoom/Pan`: Map navigation<br>`Slider`: Adjust NUTS level (0-3)</small> | <small>Helps identify geographic procurement patterns. See [NUTS Codes Guide](procurement-nuts-codes).</small> |

## Related Resources


*   Explore regional policy on the [EU Regional Policy website](https://ec.europa.eu/regional_policy/)
*   [Data Fields Reference](technical-fields)
