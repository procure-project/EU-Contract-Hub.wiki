# CPV Dashboard

## Overview
The CPV Dashboard provides detailed analysis of European procurement contracts using the Common Procurement Vocabulary (CPV) classification system. This standardized EU classification system helps procurement professionals:

- Navigate the hierarchical structure of procurement categories
- Analyze spending patterns across different product and service sectors
- Identify trends in specific procurement categories
- Compare procurement volumes and values across industries

All data is sourced from TED (Tenders Electronic Daily) with daily updates.

## CPV Classification System
The CPV system uses a hierarchical structure for precise classification:

- **Divisions (2 digits):** Main categories (e.g., 33 for Medical equipment)
- **Groups (3 digits):** Major subcategories
- **Classes (4 digits):** Specific subdivisions
- **Categories (5 digits):** Detailed classifications
- **Subcategories (6-8 digits):** Precise product/service specifications
- **Check Digit (9th digit):** Code validation

**Example CPV Code (33110000-6):**
```
33: Medical, pharmaceutical, and hygiene equipment
331: Medical equipment
3311: Medical imaging equipment
33110: Medical imaging for medical use
33110000: Specific medical imaging equipment
6: Validation check digit
```

## Visualization Components

### 1. Sun Chart (Radial Partition)
#### Description
Interactive radial visualization showing the hierarchical relationship between CPV codes and their procurement distribution.

#### Technical Specification
- **Visualization Type:** Radial partition chart (Sun Chart)
- **Data Display:**
  - Concentric rings: CPV hierarchy levels
  - Segment size: Proportional to volume or value (toggleable)
  - Color coding: CPV categories
  - Ring progression: Outer rings show finer detail
- **Time Coverage:** 2017-present
- **Update Schedule:** Daily updates
- **Display Limit:** Top 1,000 categories per subdivision for optimal performance

#### Interactivity
- Volume/value toggle for segment sizing
- Click-through hierarchy navigation
- Category selection for filtering
- Detailed metrics on hover
- Zoom capability for detailed exploration

### 2. Horizontal Bar Chart
#### Description
Detailed horizontal visualization allowing granular analysis of CPV categories and their procurement metrics.

#### Technical Specification
- **Visualization Type:** Scrollable horizontal bar chart
- **Data Display:**
  - Bar length: Contract volume or value
  - Bar color: CPV hierarchy level
  - Bar position: Hierarchical relationship
  - Labels: CPV codes and descriptions
- **Time Coverage:** 2017-present
- **Update Schedule:** Daily updates
- **Navigation:** Custom horizontal scrolling within chart area

#### Interactivity
- Granularity slider for hierarchy depth
- Category selection for detailed view
- Value/volume metric toggle
- Detailed tooltips on hover
- Horizontal scrolling for extensive data exploration

## Additional Features
### Filtering Capabilities
- Time period selection
- Category-specific filtering
- Value range filtering
- Geographic filtering

### Data Export
- CPV code lists
- Volume/value metrics
- Selected category details
- Custom report generation

## Additional Resources
- For CPV code details, see our [CPV Codes Guide](procurement-cpv-codes)
- For data field definitions, visit [Technical Fields](technical-fields)
- For advanced filtering, check the [Data Explorer](dashboards-explore)
- For visualization help, consult our [OpenSearch guide](opensearch-interactive)
