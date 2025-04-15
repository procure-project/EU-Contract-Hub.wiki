# Interactive OpenSearch Dashboards Guide

## Overview
The interactive dashboards in the EU Contract Hub provide a powerful way to explore, analyze, and visualize procurement data. These dashboards allow you to interact directly with contract information through intuitive controls and dynamic visualizations.

Built on OpenSearch Dashboards technology, these interfaces combine advanced search capabilities with user-friendly design. You can filter data in real-time, drill down into specific details, and customize views to support your procurement analysis needs.

Each dashboard focuses on different aspects of procurement data, from high-level trends to detailed contract information, giving you comprehensive tools for evidence-based decision making.

## Dashboard Interactivity

### Visualization-Driven Filtering
One of the most powerful features of the EU Contract Hub is that visualizations themselves serve as interactive filtering tools:

* **Click-to-Filter**: Clicking any element in a visualization (bar, slice, dot) automatically adds a filter for that value
* **Global Application**: These filters apply instantly to all visualizations on the dashboard
* **Filter Bar Updates**: Selected filters appear at the top of the page for transparency and easy management
* **Cross-Visualization Harmony**: All visualizations stay in sync, showing data from the same filtered set
* **Cascading Interactions**: Filters can be built progressively through multiple visualization interactions.

> **Cascading Example**:  
> 1. Click "Healthcare" in the sector visualization (adds sector filter)  
> 2. Click "2023" in the timeline (adds year filter)  
> 3. Click "Open Procedure" in the procedure type chart (adds procedure filter)  
> 4. Result: All visualizations now show only healthcare contracts from 2023 using open procedures

## Interactive Elements

#### Filter Controls
Filter controls allow you to refine the procurement data displayed:

* **Quick Filters**: Predefined filters for common procurement criteria
* **Custom Filters**: User-defined filters for specific analysis needs
* **Time Filters**: Date range selectors for temporal analysis
* **Search Bar**: Full-text search across all procurement data

> **Filter Example**:  
> To focus on high-value medical contracts:  
> 1. Click "Add filter"  
> 2. Select "CPV" field and enter "33" (medical equipment code)  
> 3. Add another filter for "Value" greater than 1,000,000  
> 4. All visualizations automatically update to show only high-value medical contracts

#### Selection Tools
Selection tools enable direct interaction with visualization elements:

* **Click Selection**: Select specific data points for detailed information
* **Brush Selection**: Select multiple data points by dragging across visualizations
* **Drill Down**: Navigate from summary data to detailed contract information
* **Hover Information**: View details by hovering over visualization elements

> **Selection Example**:  
> When viewing a bar chart of contracts by country:  
> 1. Click on the "France" bar to filter all visualizations to show only French contracts  
> 2. Hover over chart elements to see exact values and additional details  
> 3. Use the brush tool to select multiple countries for comparison

#### Dynamic Updates
All dashboard elements update dynamically based on your interactions:

* **Real-time Filtering**: Visualizations refresh immediately when filters change
* **Cross-filtering**: Selecting data in one visualization filters all others
* **Automatic Recalculation**: Metrics and aggregations update based on filtered data
* **Responsive Layout**: Dashboard adapts to different screen sizes and window dimensions


> **Note on Custom Visualizations**:  
> While some custom VEGA visualizations may not automatically add filters when clicked, you can always manually add equivalent filters using the filter bar at the top of the dashboard.



For more detailed information on specific dashboard functions, refer to the [OpenSearch Query Syntax](opensearch-query-syntax) guide or the [Filter System Guide](opensearch-filters).
