# Statistics Dashboard

## Overview
The Statistics Dashboard combines procurement data with key demographic and economic indicators from authoritative sources (OECD and Eurostat) to provide comprehensive context for procurement analysis. This integration enables procurement professionals to:

- Analyze healthcare procurement trends in relation to population demographics
- Understand spending patterns in context of economic indicators
- Compare procurement strategies across different healthcare systems
- Identify potential procurement needs based on demographic shifts

## Visualization Components

### 1. Demographic Trends Line Plots
#### Description
Interactive line plots that visualize demographic changes across EU member states, helping procurement professionals understand population-driven demands.

#### Technical Specification
- **Visualization Type:** Multi-line plots with country comparison
- **Data Display:**
  - Time series on horizontal axis (2010-present)
  - Metric values on vertical axis
  - Color-coded lines for country identification
- **Update Frequency:** Quarterly data updates
- **Data Sources:** Eurostat demographic databases

#### Available Metrics
- Total population trends
- Percentage of population over 65 years
- Birth rates per country
- Population growth percentages
- Mortality rates (per 1,000 individuals)
- Infant mortality rates (per 1,000 live births)

#### Interactivity
- Country selection for focused analysis
- Time range adjustment for trend identification
- Metric comparison across countries
- Detailed tooltips with precise values

### 2. Health Metrics Dot Plots
#### Description
Gender-specific health indicators displayed through interactive dot plots, enabling analysis of healthcare service needs across populations.

#### Technical Specification
- **Visualization Type:** Interactive 2D dot plots
- **Data Display:**
  - Female metrics on horizontal axis
  - Male metrics on vertical axis
  - Country-specific color coding
  - Population-based dot sizing
- **Time Coverage:** 2010-present
- **Update Schedule:** Annual updates

#### Available Metrics
- Life expectancy comparison
- Healthy life years analysis
- Gender-specific health indicators

#### Interactivity
- Interactive timeline navigation
- Country-specific data selection
- Three-year historical tracking
- Comparative analysis tools

### 3. Healthcare Expenditure Analysis
#### Description
Comprehensive visualization of healthcare spending patterns through stacked area plots, essential for procurement planning and budget allocation.

#### Technical Specification
- **Visualization Type:** Faceted stacked area plots
- **Data Display:**
  - Time series on horizontal axis
  - Expenditure percentages on vertical axis
  - Category-based color coding
  - Country-specific facets
- **Time Coverage:** 2010-present
- **Update Schedule:** Annual updates

#### Expenditure Categories

##### Financing Schemes
- Compulsory Insurance
- Out-of-Pocket Payments
- Government Schemes
- Voluntary Schemes

##### Healthcare Functions
- Curative Care
- Medical Goods
- Ancillary Services
- Preventive Care
- Governance and Administration
- Rehabilitative Care
- Long-Term Care

##### Provider Types
- Retailers/Medical Goods Providers
- Hospitals
- Ambulatory Providers
- Ancillary Service Providers
- Administration Providers
- Preventive Care Providers
- Long-Term Care Facilities

## Economic Indicators
### GDP Analysis
Track economic context through:
- Per capita GDP trends
- Country-specific economic comparisons
- Growth pattern analysis
- Healthcare spending as percentage of GDP

### Healthcare Expenditure Metrics
Monitor healthcare spending through:
- Total expenditure tracking
- Per capita spending analysis
- Budget allocation patterns
- Financing scheme distributions

## Interactive Features
### Visualization Tools
The dashboard provides:
- Interactive line plot navigation
- Dot plot manipulation tools
- Timeline control sliders
- Country selection interfaces

### Data Exploration
Enable detailed analysis through:
- Historical data tracking
- Cross-country comparisons
- Custom filtering options
- Flexible view configurations

### Known Limitations
Current version considerations:
- Timeline slider responsiveness may vary
- Historical trail navigation has some limitations
- Performance may be affected by large data selections

For detailed guidance on using specific features, refer to our [OpenSearch guide](opensearch-interactive) and [Data Explorer](dashboards-explore) documentation. 