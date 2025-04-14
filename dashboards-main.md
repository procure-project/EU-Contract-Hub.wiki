# EU Contract Hub Main Dashboard

## Introduction
The EU Contract Hub provides comprehensive access to European public procurement data, with a special focus on healthcare contracts from 2017 to present. This main dashboard serves as your central command center for exploring contract data through interactive visualizations and detailed analytics.

Key features include:
- Real-time access to over 1.6 million contracts
- Interactive visualizations of procurement patterns
- Comprehensive filtering and data exploration tools
- Integration with TED (Tenders Electronic Daily) data

## Navigation Structure
### Main Navigation Menu
The platform offers specialized dashboards for different aspects of procurement analysis:

- **Main Page**: Current dashboard showing overall metrics and trends
- [CPV Dashboard](dashboards-cpv): Analysis of Common Procurement Vocabulary codes and categories
- [Contract Dashboard](dashboards-contracts): Detailed contract analysis and procurement procedures
- [Statistics Dashboard](dashboards-statistics): Economic and healthcare procurement indicators
- [Lot Dashboard](dashboards-lots): Detailed analysis of contract lots and award criteria
- **Country Cards** (Work in Progress): Country-specific procurement profiles
- [Data Explorer](dashboards-explore): Advanced search and filtering interface

## Dashboard Components
### Key Metrics Panel
The dashboard header displays critical procurement indicators:

- **Total Contracts**: Currently tracking 1.696 million contracts
- **Total Monetary Value**: 10.411 trillion EUR in procurement value
- **Latest Contract Date**: Most recent contract publication date

### Interactive Map
The geographic visualization provides:

- Color-coded representation of contract volumes by country
- Interactive country selection for regional filtering
- Four data range categories from 1,105 to 254,670 contracts
- Click-through capability to filter all dashboard components by country

### Data Sources Visualization
Track procurement data sources through:

- Time-series area plot showing data volume trends
- Color-coded source types:
  - Legacy XML and CSV formats
  - EForms (new format since mid-2023)
  - Combined format periods
- Interactive timeline selection for temporal analysis

### Contract Value Analysis
#### Linear Distribution
Understand the monetary spread of contracts through:

- Histogram with logarithmic y-axis scaling
- Clear visualization of high-value contract clusters
- Distribution patterns across value ranges
- Identification of procurement value concentrations

#### Logarithmic Distribution
Analyze contract value patterns using:

- Logarithmic x-axis histogram for better value range visibility
- Distribution across contract values from 100 EUR to 100 billion EUR
- Filtered view excluding extreme outliers
- Clear visualization of typical contract value ranges

## Interactive Features
### Filtering System
Leverage powerful data filtering through:

- Direct interaction with visualizations
- Top-left filter management panel
- Combined filter applications across components
- Easy filter removal and modification

### Data Exploration
Maximize your analysis using:

- Interactive selection tools in all visualizations
- Integrated guide system for each component
- Dynamic filter updates across the dashboard
- Cross-component data synchronization

## Technical Specifications
### Data Sources
The dashboard integrates:

- TED (Tenders Electronic Daily) as primary data source
- Transition from Legacy XML to EForms format
- Regular updates following TED publication schedule

### Data Quality Notes
Important considerations include:

- Regional variations in data completeness
- Impact of national procurement regulations
- Data quality variations across member states
- Standardization efforts and format transitions

For detailed guidance on using specific dashboard features, please refer to our [OpenSearch guide](opensearch-interactive).