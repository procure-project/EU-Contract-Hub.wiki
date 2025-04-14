# Statistics Dashboard

## Overview
- Integration with EU procurement data
- Purpose: Contextual analysis of procurement trends through demographic and economic indicators
- Data Sources: OECD and Eurostat integration

## Visualization Components

### 1. Demographic Trends Line Plots
#### Description
Series of interactive line plots showing demographic trends across EU countries, providing context for procurement analysis.

#### Technical Specification
- **Type:** Line plot
- **Encoding:**
  - X-axis: Year
  - Y-axis: Metric value (population, rates, etc.)
  - Lines: Country representation
- **Data Range:** Varies by metric
- **Update Frequency:** Quarterly

#### Interactivity
- Country selection
- Time range adjustment
- Metric comparison
- Tooltip information

#### Use Case
Analyzing how demographic changes in a country correlate with procurement patterns in healthcare services.

### 2. Health Metrics Dot Plots
#### Description
Two-dimensional dot plots visualizing gender-specific health metrics with historical trails.

#### Technical Specification
- **Type:** Interactive 2D dot plot
- **Encoding:**
  - X-axis: Female metric value
  - Y-axis: Male metric value
  - Color: Country
  - Size: Population
- **Data Range:** 2010-present
- **Update Frequency:** Annual

#### Interactivity
- Timeline slider
- Country selection
- Three-year historical trail
- Metric comparison

#### Use Case
Comparing gender-specific health indicators across countries to identify procurement needs in healthcare services.

### 3. Healthcare Expenditure Area Plots
#### Description
Stacked area plots showing healthcare expenditure breakdown by various categories.

#### Technical Specification
- **Type:** Faceted stacked area plots
- **Encoding:**
  - X-axis: Year
  - Y-axis: Percentage of expenditure
  - Color: Category (scheme/function/provider)
  - Facets: Country
- **Data Range:** 2010-present
- **Update Frequency:** Annual

#### Interactivity
- Category selection
- Country comparison
- Time range adjustment
- Tooltip with exact percentages

#### Use Case
Analyzing healthcare expenditure patterns to inform procurement strategies and budget allocation.

## Demographic Indicators
### Population Metrics
- Total population trends
- Age distribution analysis
- Population growth rates
- Birth and mortality rates

### Health Metrics
- Life expectancy analysis
- Healthy life years
- Infant mortality rates
- Gender-specific health indicators

## Economic Indicators
### GDP Analysis
- Per capita GDP trends
- Country-specific comparisons
- Economic growth patterns

### Healthcare Expenditure
- Total expenditure analysis
- Per capita expenditure
- Budget allocation patterns
- Financing scheme breakdown

### Healthcare Functions
- Curative care expenditure
- Preventive care analysis
- Medical goods distribution
- Administrative costs

### Provider Analysis
- Hospital expenditure
- Ambulatory services
- Long-term care facilities
- Retail and goods providers

## Interactive Features
### Visualization Tools
- Line plot capabilities
- Dot plot interactions
- Timeline controls
- Country selection options

### Data Exploration
- Historical data trails
- Comparative analysis tools
- Filtering options
- Custom view settings
### Known Issues
- Slider responsiveness
- Navigation trail limitations
- Performance considerations 