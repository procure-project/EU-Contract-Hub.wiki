# Lot Dashboard

## Overview
The Lot Dashboard provides comprehensive analysis of how contracts are divided into lots within EU public procurement. This dashboard helps procurement professionals:

- Understand contract lot distribution and award criteria
- Analyze opportunities for SME participation
- Evaluate geographic patterns in lot allocation
- Monitor award criteria preferences across regions

All data is sourced from TED (Tenders Electronic Daily) with daily updates.

## Understanding Lots
A lot is an independent segment of a contract that can be awarded separately. Breaking contracts into lots promotes:
- Competition among suppliers
- SME participation in larger contracts
- Specialized procurement solutions

**Example Contract Division:**
```
Contract: Office Supplies
Lot 1: Stationery (pens, pencils, notebooks)
Lot 2: Art materials (paints, brushes)
Lot 3: Furniture (desks, chairs)
```

## Key Metrics
- **Average Lots per Contract:** 3.82
- **Distribution Percentiles:**
  - 70.344% of contracts have 1 lot
  - 89.299% of contracts have ≤5 lots
  - 94.215% of contracts have ≤10 lots
  - 98.92% of contracts have ≤50 lots

## Visualization Components

### 1. Lot Distribution Charts
#### Description
Interactive horizontal bar charts showing how contracts are divided into lots, revealing patterns in contract structuring and SME accessibility.

#### Technical Specification
- **Visualization Type:** Horizontal bar charts
- **Data Display:**
  - Horizontal axis: Contract count or total value
  - Vertical axis: Number of lots per contract
  - Color coding: Value ranges
  - Size encoding: Contract metrics
- **Time Coverage:** 2017-present
- **Update Schedule:** Daily updates

#### Distribution Insights
- Highly skewed distribution pattern
- Most contracts contain few lots
- High-value contracts tend to have more lots
- Long tail of contracts with numerous lots

#### Interactivity
- Toggle between volume and value views
- Range selection for detailed analysis
- Detailed metrics on hover
- Cross-dashboard filter application

### 2. Award Criteria Analysis
#### Description
Visual analysis of criteria used in lot award decisions, helping understand procurement priorities and evaluation methods.

#### Technical Specification
- **Visualization Type:** Interactive bar chart
- **Data Display:**
  - Horizontal axis: Award criteria types
  - Vertical axis: Usage frequency
  - Color coding: Criteria categories
  - Size encoding: Impact metrics
- **Time Coverage:** 2017-present
- **Update Schedule:** Daily updates

#### Award Criteria Types
- **Price:** Pure financial evaluation
- **Cost:** Total ownership/lifecycle cost analysis
- **Quality:** Non-financial factors including:
  - Technical merit
  - Sustainability measures
  - Innovation potential

#### Interactivity
- Criteria type selection
- Comparative metric analysis
- Detailed information on hover
- Filter synchronization

### 3. Geographic Distribution
#### Description
Interactive choropleth map visualization showing the geographic distribution of lots and contracting authorities across EU regions.

#### Technical Specification
- **Visualization Type:** Interactive choropleth map
- **Data Display:**
  - Color intensity: Contract/lot volume
  - Region definition: NUTS classification
  - Geographic precision: Adjustable (NUTS 0-3)
  - Position mapping: EU regional coordinates
- **Time Coverage:** 2017-present
- **Update Schedule:** Daily updates

#### NUTS Level Details
- **Level 0:** Country overview
- **Level 1:** Major socio-economic regions
- **Level 2:** Basic regions for EU policy
- **Level 3:** Small administrative regions

#### Interactivity
- Zoom and pan navigation
- Region selection
- NUTS level adjustment
- Detailed regional metrics on hover

## Additional Features
### Analysis Tools
- Lot distribution statistics
- Award criteria comparisons
- Geographic pattern analysis
- Temporal trend tracking

### Data Export Options
- Lot distribution reports
- Award criteria summaries
- Geographic analysis exports
- Custom metric reports

## Additional Resources
- For regional policy details, visit the [EU Regional Policy website](https://ec.europa.eu/regional_policy/)
- For data field definitions, see our [Technical Fields](technical-fields) guide
- For advanced filtering, check the [Data Explorer](dashboards-explore)
- For visualization help, consult our [OpenSearch guide](opensearch-interactive)
