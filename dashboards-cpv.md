# CPV Dashboard

## Overview

The CPV Dashboard provides procurement professionals with insights into the distribution of European procurement contracts using the Common Procurement Vocabulary (CPV) classification system. This dashboard helps you understand procurement patterns across different product and service categories.

For detailed information about CPV codes and their structure, please refer to the [CPV Codes Guide](procurement-cpv-codes).

### Use Case: Analyzing Sustainability Trends Across Product Categories

> **Scenario**: As a procurement analyst, you want to identify which product and service categories most frequently include sustainability requirements in their contract descriptions, to understand market trends and green procurement patterns.
>
> **Step-by-step guide**:
> 
> 1. Explore the initial distribution
>    * View the Sun Chart's inner ring showing main CPV divisions
>    * Hover over segments to see division names and contract counts
>    * Notice how each outer ring shows more detailed subcategories
>    * Hover over a radial segment to focus on that division's details
>
> 2. Set up the sustainability search
>    * Click the search bar at the top of the dashboard
>    * Enter: `Description:"sustainability" OR "Description (Translation)":"sustainability"`
>    * Press Enter to apply the search
>    * Notice how the Sun Chart updates to show matching contracts
>
> 3. Analyze sustainability distribution
>    * Compare the new distribution with the initial view
>    * Identify which divisions show high sustainability focus
>    * Click on segments with high sustainability mentions
>    * Explore outer rings to see specific sustainable product categories
>
> 4. Switch to Bar Chart for details
>    * Scroll down to the horizontal bar chart
>    * Adjust the granularity slider to see different category levels
>    * Switch to value sum to identify top sustainable categories by euros.
>
> **Outcome**: You can identify which product and service categories most frequently incorporate sustainability requirements, helping to understand green procurement trends and opportunities across different sectors.

## Visualization Components

### Sun Chart

| Description | Encoding | Interactivity | Notes |
|-------------|----------|---------------|-------|
| <small>Hierarchical view of CPV code distribution showing relationships between categories and their procurement volumes</small> | <small>Rings: CPV hierarchy levels<br>Segments: Contract volume/value<br>Color: CPV category<br>Size: Metric value</small> | <small>Hover: Shows details<br>Click: Drills down<br>Toggle: Switch between volume/value</small> | <small>Limited to top 1,000 categories per subdivision</small> |

The Sun Chart provides an intuitive way to explore the hierarchy of procurement categories. Each ring represents a level in the CPV hierarchy, from divisions (innermost) to detailed categories (outer rings).

#### Key Features

* Toggle between contract volume and value views
* Interactive drilling through CPV hierarchy levels
* Hover tooltips showing detailed category information
* Color-coded segments for easy category identification

### Horizontal Bar Chart

| Description | Encoding | Interactivity | Notes |
|-------------|----------|---------------|-------|
| <small>Detailed comparison of CPV categories showing relative procurement volumes or values</small> | <small>Bars: CPV categories<br>Length: Volume/value<br>Color: CPV level<br>Position: Hierarchy</small> | <small>Scroll: Navigate categories<br>Click: Select category<br>Hover: Show details<br>Slider: Adjust granularity</small> | <small>Custom horizontal scrolling enabled for navigation</small> |

The Horizontal Bar Chart offers a detailed view of procurement distribution across CPV categories. It's particularly useful for comparing specific categories and their relative importance in procurement activities.

#### Key Features

* Adjustable granularity for different CPV hierarchy levels
* Interactive category selection
* Detailed tooltips on hover
* Custom horizontal scrolling for easy navigation

## Related Resources

* [CPV Codes Guide](procurement-cpv-codes)
* [Procurement Types](procurement-types)
* [OpenSearch Overview](opensearch-overview)
* [Data Fields Reference](technical-fields)
