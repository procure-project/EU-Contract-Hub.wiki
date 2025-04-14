# OpenSearch Visualizations Guide

## Overview
OpenSearch Dashboards provides a rich set of visualization tools for analyzing procurement data. While visualizations cannot be permanently saved, they can be shared via URLs and recreated easily using this guide.

## Visualization Types

### 1. Area Charts
Perfect for showing trends over time with the ability to stack multiple series.

**Use Cases:**
- Contract value distribution over time
- Cumulative procurement spending
- Comparative analysis of procurement types

**Quick Setup:**
1. Select 'Area' visualization
2. X-axis: Date field (e.g., "Dispatch Date")
3. Y-axis: Numeric field (e.g., "Value")
4. Optional: Split series by "Contract Nature"

### 2. Bar Charts
Ideal for comparing categories and showing distributions.

**Use Cases:**
- CPV code distribution
- Contract values by country
- Procurement procedures comparison

**Quick Setup:**
1. Select 'Vertical/Horizontal Bar' visualization
2. X-axis: Category field (e.g., "Country")
3. Y-axis: Count or sum of "Value"
4. Optional: Stack by "Contract Nature"

### 3. Pie/Donut Charts
Best for showing proportions and percentages.

**Use Cases:**
- Contract nature distribution
- Procurement route breakdown
- Value range categories

**Quick Setup:**
1. Select 'Pie' visualization
2. Slice size: Count or sum of "Value"
3. Split slices: Category field (e.g., "Contract Nature")

### 4. Data Table
Detailed view of procurement data with sorting and filtering.

**Use Cases:**
- Contract details listing
- Lot analysis
- Bidder comparison

**Quick Setup:**
1. Select 'Data Table' visualization
2. Add columns: Select relevant fields
3. Enable sorting and pagination
4. Add sum/average for numeric columns

### 5. Metric
Single-number displays for key performance indicators.

**Use Cases:**
- Total contract count
- Total value sum
- Average contract value

**Quick Setup:**
1. Select 'Metric' visualization
2. Choose aggregation (count, sum, average)
3. Optional: Add trend arrow
4. Configure thresholds if needed

### 6. Heat Maps
Visualize data density and patterns.

**Use Cases:**
- Geographic distribution of contracts
- Value concentration by region
- Temporal patterns in procurement

**Quick Setup:**
1. Select 'Heat Map' visualization
2. Y-axis: Category (e.g., "Country")
3. X-axis: Date intervals
4. Color intensity: Count or sum of "Value"

### 7. Tag Cloud
Visualize frequency of terms.

**Use Cases:**
- Common CPV codes
- Active contracting authorities
- Frequent procurement types

**Quick Setup:**
1. Select 'Tag Cloud' visualization
2. Size: Count of occurrences
3. Tags: Category field (e.g., "CPV Description")

## Creating Custom Visualizations

### Basic Steps
1. Click "Visualize" in the left menu
2. Choose "Create visualization"
3. Select visualization type
4. Configure data source
5. Set up visualization parameters

### Data Selection
1. Choose index pattern
2. Select time range if applicable
3. Apply filters as needed
4. Configure metrics and buckets

### Metrics Configuration
- Count of records
- Sum of values
- Average calculations
- Custom formulas
- Percentiles

### Bucket Configuration
- Date histograms
- Range intervals
- Terms aggregations
- Filters
- Custom labels

## Sharing and URL Parameters

### Sharing Options
1. Generate share URL
2. Copy shortened URL
3. Embed in iframes
4. Export as PNG

### URL Parameters
- Time range selection
- Filter states
- Visual settings
- Index pattern
- Query parameters

## Best Practices

### Data Presentation
1. Choose appropriate visualization type
2. Use clear labels and titles
3. Apply consistent color schemes
4. Include relevant context
5. Consider data volume

### Performance Tips
1. Limit bucket size
2. Use appropriate time intervals
3. Apply necessary filters
4. Optimize aggregations
5. Consider browser limitations

### Common Patterns
1. Overview + Detail
2. Comparative Analysis
3. Trend Analysis
4. Geographic Distribution
5. Temporal Patterns

## Troubleshooting

### Common Issues
- No results showing
- Performance problems
- Incorrect aggregations
- Display glitches
- Browser compatibility

### Solutions
1. Verify data availability
2. Check bucket settings
3. Validate metric calculations
4. Clear browser cache
5. Update browser

## Integration with Dashboards

### Panel Settings
- Size and position
- Title and description
- Background colors
- Border settings
- Refresh intervals

### Interactions
- Click-through actions
- Drill-down capabilities
- Filter propagation
- Time range sync
- Cross-filtering 