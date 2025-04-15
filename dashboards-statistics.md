# Statistics Dashboard

## Overview

The Statistics Dashboard complements EU procurement data by integrating key demographic, healthcare, and economic indicators from trusted sources like OECD and Eurostat. This allows procurement professionals to analyze contract trends within a broader socio-economic context.

Understanding these statistics can help explain variations in procurement needs and spending patterns across different EU member states and regions.

### Use Case: Comparing Healthcare Spending Priorities in Relation to Economic Capacity

> **Scenario**: As a procurement analyst preparing a cross-country benchmark report, you want to understand how healthcare spending priorities (by function and financing scheme) relate to national economic capacity (GDP per capita) and how these factors have evolved over the last decade for a group of comparable countries.
>
> **Step-by-step guide**:
>
> 1.  **Analyze Economic Capacity vs. Health Spending**
>     *   In the 'Economic Indicators' section, locate the dot plot comparing GDP per Capita against Health Expenditure (as % of Government Budget or Per Capita).
>     *   Use the timeline slider below the plot to animate the view year by year. Observe how the dots (representing countries) move across the plot over the last 10 years.
>     *   The faint lines trailing each dot show its path over the preceding years (typically 3 or 10 years, depending on the plot), illustrating the country's trajectory.
>     *   You can also directly interact with any country's dot by clicking and dragging it along its timeline trail - this allows for manual exploration of that country's evolution. Note that for countries with abrupt changes in values between years, the dragging might feel less smooth at those points.
>     *   Identify countries with similar trajectories or current positions by observing their movement and end-points.
> 2.  **Explore Spending by Financing Scheme**
>     *   In the 'Healthcare Expenditure Breakdowns' section, examine the faceted stacked area plots for 'Government Health Expenditure by Financing Scheme'.
>     *   Observe the overall trends across countries – for instance, the balance between government schemes, compulsory insurance, and out-of-pocket payments.
>     *   Note how the mix of financing has changed over time for different countries by looking at the color proportions within each country's facet.
> 3.  **Explore Spending by Healthcare Function**
>     *   Still in the 'Healthcare Expenditure Breakdowns' section, switch to the faceted stacked area plots for 'Government Health Expenditure by Healthcare Function'.
>     *   Compare how countries allocate spending across functions like Curative Care, Medical Goods, and Preventive Care.
>     *   Identify countries with significantly different spending profiles or trends.
> 4.  **Filter for Focused Comparison**
>     *   Based on your observations (e.g., similar GDP/spending trajectories or interesting spending profiles), select 4-5 countries for a clearer comparison.
>     *   Use the filter panel (usually top-left): Add a filter, select the 'Country' field, choose an operator like 'is one of' or 'in list', and then select the specific countries you want to focus on.
>     *   Apply the filter.
>     *   Re-examine the plots from steps 1-3 with only the selected countries visible for easier side-by-side analysis.
>
> **Outcome**: You can better understand the socio-economic context influencing healthcare procurement across different countries, identifying how economic capacity relates to spending priorities and how these patterns have evolved, providing valuable background for interpreting procurement data.

## Visualization Components

This dashboard features several types of visualizations to explore statistical trends:

### 1. Demographic & Economic Trend Lines

| Description | Encoding | Interactivity | Notes |
|-------------|----------|----------------|-------|
| <small>Line plots showing trends over time for various demographic or economic indicators</small> | <small>`X`: Year<br>`Y`: Indicator value (e.g., population, GDP/capita, rates)<br>`Lines`: Country</small> | <small>`Hover`: Shows details for specific year/country<br>`Click`: Select/deselect countries<br>`Brush`: Select time range</small> | <small>Used for Population, Ageing, Birth/Mortality Rates, GDP per Capita, etc.</small> |

These plots allow you to track changes in key indicators like population size, age structure, birth/mortality rates, and GDP per capita over time for selected countries.

### 2. Health Indicator Comparison Plots

| Description | Encoding | Interactivity | Notes |
|-------------|----------|----------------|-------|
| <small>Dot plots comparing two related health indicators, often gender-specific, with historical trails</small> | <small>`X`: Indicator 1 value (e.g., Female Life Expectancy, Health Expenditure/Capita)<br>`Y`: Indicator 2 value (e.g., Male Life Expectancy, Health Expenditure % Budget)<br>`Dots`: Country<br>`Trail`: Shows previous years (e.g., 3 or 10 years)</small> | <small>`Hover`: Shows country details<br>`Click`: Select/deselect countries<br>`Timeline Slider`: Animates changes over time</small> | <small>Used for Life Expectancy, Healthy Life Years, Health Expenditure comparisons.</small> |

These plots help compare countries based on two metrics simultaneously and visualize their progress over time using historical trails.

### 3. Healthcare Expenditure Breakdowns

| Description | Encoding | Interactivity | Notes |
|-------------|----------|----------------|-------|
| <small>Stacked area plots showing the proportional breakdown of healthcare expenditure by category over time</small> | <small>`X`: Year<br>`Y`: Percentage of total expenditure<br>`Color`: Category (Financing Scheme, Function, or Provider)<br>`Facets`: Country (displays multiple countries side-by-side)</small> | <small>`Hover`: Shows exact percentage for category/year<br>`Click`: Select/deselect categories in legend</small> | <small>Used for analyzing spending by Scheme, Function, and Provider.</small> |

These charts show how healthcare spending is allocated across different categories (like funding sources, types of care, or service providers) and how these allocations change over time for various countries.

## Demographic Indicators Explored

This dashboard visualizes several key demographic trends:
*   **Population Metrics**: Total population, percentage of population over 65, population growth rate.
*   **Health Metrics**: Birth rate, overall mortality rate, infant mortality rate, life expectancy (male/female), healthy life years (male/female).

Analyzing these trends can provide context for procurement in areas like healthcare, social services, and infrastructure.

## Economic Indicators Explored

Key economic indicators provide context for national spending and procurement capacity:
*   **GDP Analysis**: GDP per capita trends over time.
*   **Healthcare Expenditure**: Comparisons of total vs. per capita spending, and expenditure as a share of the government budget.
*   **Spending Breakdowns**: Detailed views of healthcare expenditure by:
    *   **Financing Scheme**: (e.g., Compulsory Insurance, Government Schemes, Out-of-Pocket Payments)
    *   **Healthcare Function**: (e.g., Curative Care, Medical Goods, Preventive Care, Administration)
    *   **Provider Type**: (e.g., Hospitals, Ambulatory Providers, Retailers, Long-Term Care Facilities)

Understanding these economic factors helps interpret procurement volumes and values.

## Interactive Features

Most visualizations on this dashboard support interaction:
*   **Country Selection**: Click on country names or map elements to filter the view.
*   **Time Selection**: Use sliders or drag on charts to focus on specific time periods.
*   **Tooltips**: Hover over data points or chart segments for detailed information.
*   **Historical Trails**: Dot plots often show trails representing data from previous years.
*   **Category Filtering**: Click items in legends (e.g., on area charts) to show/hide categories.

### Known Issues
*   Some interactive elements, like sliders and historical trails, may have responsiveness limitations in the current dashboard version.

## Related Resources

*   [Data Fields Reference](technical-fields) 