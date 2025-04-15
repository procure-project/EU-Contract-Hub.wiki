# Lot Dashboard

## Overview
- Purpose: Analysis of contract lot distribution and award criteria
- Scope: Lot-level procurement insights and SME participation
- Data Source: TED (Tenders Electronic Daily)

## Visualization Components

### 1. Distribution Bar Charts
#### Description
Horizontal bar charts showing lot distribution by volume and value.

#### Technical Specification
- **Type:** Horizontal bar charts
- **Encoding:**
  - X-axis: Contract count/value
  - Y-axis: Number of lots
  - Color: Value range
  - Size: Contract metrics
- **Data Range:** 2017-present
- **Update Frequency:** Daily
- **Metrics:** Average 3.82 lots per contract

#### Interactivity
- Value/volume toggle
- Range selection
- Hover for details
- Filter application

#### Use Case
Analyzing lot distribution patterns to optimize procurement strategies for SME participation.

### 2. Award Criteria Chart
#### Description
Bar chart visualization of award criteria distribution across lots.

#### Technical Specification
- **Type:** Bar chart
- **Encoding:**
  - X-axis: Award criteria type
  - Y-axis: Frequency of use
  - Color: Criteria category
  - Size: Impact metric
- **Data Range:** 2017-present
- **Update Frequency:** Daily

#### Interactivity
- Criteria selection
- Metric comparison
- Hover for details
- Filter application

#### Use Case
Evaluating the prevalence of different award criteria and their impact on procurement outcomes.

### 3. Geographic Distribution Map
#### Description
Interactive choropleth map showing contract origin by NUTS regions.

#### Technical Specification
- **Type:** Choropleth map
- **Encoding:**
  - Color intensity: Contract volume
  - Region: NUTS levels (0-3)
  - Size: Contract metrics
  - Position: Geographic location
- **Data Range:** 2017-present
- **Update Frequency:** Daily

#### Interactivity
- Zoom and pan
- Region selection
- Aggregation level adjustment
- Hover for details

#### Use Case
Identifying geographic patterns in procurement activities and regional preferences.
