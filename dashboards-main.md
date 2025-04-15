# EU Contract Hub Main Dashboard

## Introduction
Welcome to the EU Contract Hub Main Dashboard, your comprehensive gateway to European public procurement data from 2017 to present. This dashboard provides real-time insights into EU public contracts, with a special focus on healthcare procurement.

The Main Dashboard serves as your central command center, presenting key metrics, geographical distributions, and temporal trends of contract data. Through interactive visualizations powered by OpenSearch, you can explore contract volumes, values, and data sources across the European Union.

For detailed guidance on specific features, visit our [Statistics Dashboard](dashboards-statistics) or [Contract Dashboard](dashboards-contracts) pages.

## Navigation Structure
### Main Navigation Menu
The EU Contract Hub offers several specialized dashboards, each focusing on different aspects of procurement data:

- 🏠 **Main Page**: Current dashboard showing overall contract metrics and distributions
- 📊 [CPV Dashboard](dashboards-cpv): Analysis of products and services through CPV code hierarchies
- 📑 [Contract Dashboard](dashboards-contracts): Procurement regulations and techniques
- 📈 [Statistics Dashboard](dashboards-statistics): Socioeconomic and healthcare indicators
- 📦 [Lot Dashboard](dashboards-lots): Detailed lot analysis and award criteria
- 🌍 **Country Cards** (Work in Progress): Country-specific procurement profiles
- 🔎 [Data Explorer](dashboards-explore): Detailed contract search and analysis tool

## Dashboard Components
### Key Metrics Panel
The dashboard header presents three essential metrics:

- **Total Contracts**: Currently tracking 1.696 million contracts across the EU
- **Total Monetary Value**: Aggregated value of 10.411 trillion EUR
- **Latest Contract**: Most recent contract date (updated daily)

### Interactive Map

| Description | Encoding (X / Y / Color / Size / Shape) | Interactivity | Notes |
|-------------|------------------------------------------|----------------|-------|
| <small>Choropleth map showing contract distribution across EU member states</small> | <small>`Color`: Contract volume per country<br>`Shape`: Country boundaries</small> | <small>`Hover`: Shows country name and exact contract count<br>`Click`: Filters all dashboard components to selected country<br>`Double-click`: Resets filter</small> | <small>Data ranges:<br>1,105 - 64,496<br>64,496 - 127,887<br>127,887 - 191,279<br>191,279 - 254,670</small> |

### Data Sources Visualization

| Description | Encoding (X / Y / Color / Size / Shape) | Interactivity | Notes |
|-------------|------------------------------------------|----------------|-------|
| <small>Stacked area chart showing evolution of data sources over time</small> | <small>`X`: Timeline (2017-present)<br>`Y`: Contract volume<br>`Color`: Data format type</small> | <small>`Hover`: Shows date and volume by format<br>`Click`: Filters by format type<br>`Drag`: Select time range<br>`Legend`: Toggle visibility</small> | <small>Format types:<br>- Legacy XML + CSV<br>- Legacy XML only<br>- EForms + CSV<br>- EForms only</small> |

### Contract Value Analysis
#### Linear Distribution

| Description | Encoding (X / Y / Color / Size / Shape) | Interactivity | Notes |
|-------------|------------------------------------------|----------------|-------|
| <small>Histogram showing distribution of contract values</small> | <small>`X`: Contract value ranges (EUR)<br>`Y`: Contract count (log scale)</small> | <small>`Hover`: Shows range and count<br>`Click`: Filters to value range<br>`Brush`: Select multiple ranges</small> | <small>Emphasizes high-value contracts<br>Y-axis uses log scale for better visibility</small> |

#### Logarithmic Distribution

| Description | Encoding (X / Y / Color / Size / Shape) | Interactivity | Notes |
|-------------|------------------------------------------|----------------|-------|
| <small>Histogram showing contract value distribution with logarithmic scale</small> | <small>`X`: Log₁₀(contract value)<br>`Y`: Contract count</small> | <small>`Hover`: Shows value range and count<br>`Click`: Filters to value range<br>`Brush`: Select multiple ranges</small> | <small>Value range: 100 EUR to 10¹¹ EUR<br>Excludes outliers below 100 EUR</small> |

## Interactive Features
### Filtering System
All visualizations support cross-filtering through the following mechanisms:

- Direct clicks on visualizations
- Drag selections for time ranges
- Filter management panel in top-left corner
- Cross-filtering between all dashboard components

### Data Exploration
Each visualization supports:

- Hover tooltips with detailed information
- Click interactions for filtering
- Reset options to clear selections
- Detailed guides accessible via info icons

## Technical Specifications
### Data Sources
- Primary source: [Tenders Electronic Daily (TED)](https://ted.europa.eu)
- Daily updates from official EU procurement notices
- Multiple data format support (XML, CSV, EForms)

### Data Quality Notes
- Contract volumes vary by country due to national reporting requirements
- Data completeness depends on national procurement practices
- Value thresholds for mandatory reporting vary by [procurement type](procurement-types)

For detailed technical information, consult our [Technical Data Guide](technical-data).