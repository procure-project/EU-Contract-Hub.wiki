# CPV Dashboard

## Overview
- Purpose: Analysis of procurement distribution using Common Procurement Vocabulary (CPV) codes
- Scope: Hierarchical classification of products and services
- Data Source: TED (Tenders Electronic Daily)

## Visualization Components

### 1. Sun Chart (Radial Partition)
#### Description
Hierarchical radial partition chart showing CPV code distribution and relationships.

#### Technical Specification
- **Type:** Radial partition chart
- **Encoding:**
  - Rings: CPV hierarchy levels (divisions to details)
  - Segments: Contract volume/value (toggleable)
  - Color: CPV category
  - Size: Contract metrics
- **Data Range:** 2017-present
- **Update Frequency:** Daily
- **Limitations:** Top 1,000 categories per subdivision

#### Interactivity
- Volume/value toggle
- Hierarchy navigation
- Category selection
- Hover for details

#### Use Case
Exploring procurement patterns across product and service categories, identifying dominant sectors.

### 2. Horizontal Bar Chart
#### Description
Scrollable horizontal bar chart for detailed CPV category analysis.

#### Technical Specification
- **Type:** Horizontal bar chart
- **Encoding:**
  - Bars: CPV categories
  - Length: Contract volume/value (toggleable)
  - Color: CPV level
  - Position: Hierarchy
- **Data Range:** 2017-present
- **Update Frequency:** Daily
- **Navigation:** Custom horizontal scrolling

#### Interactivity
- Granularity adjustment
- Category selection
- Value/volume toggle
- Tooltip information

#### Use Case
Detailed analysis of specific CPV categories and their procurement volumes/values.
