# Contract Dashboard

## Overview
- Purpose: Analysis of EU procurement regulations and procedures
- Scope: Contract classification and procurement methods
- Data Source: TED (Tenders Electronic Daily)

## Visualization Components

### 1. Contract Nature Donut Plot
#### Description
Interactive donut plot showing the distribution of contracts by nature (Works, Supplies, Services).

#### Technical Specification
- **Type:** Donut plot
- **Encoding:**
  - Segment size: Contract volume/value (toggleable)
  - Color: Contract nature
  - Center: Total metrics
- **Data Range:** 2017-present
- **Update Frequency:** Daily

#### Interactivity
- Volume/value toggle
- Hover for detailed figures
- Segment selection
- Filter application

#### Use Case
Quick assessment of procurement focus areas and contract type distribution across regions.

### 2. Procurement Route Bar Plots
#### Description
Stacked horizontal bar plots showing procurement route distribution by volume and value.

#### Technical Specification
- **Type:** Horizontal bar plots (stacked)
- **Encoding:**
  - X-axis: Contract count/value
  - Y-axis: Procurement route categories
  - Color: Route type
  - Stack: Sub-categories
- **Data Range:** 2017-present
- **Update Frequency:** Daily

#### Interactivity
- Hover for detailed metrics
- Route selection
- Value/volume toggle
- Filter application

#### Use Case
Analysis of procurement centralization trends and route preferences across member states.

### 3. Procedure Distribution Plots
#### Description
Comparative horizontal bar plots showing procurement procedure distribution.

#### Technical Specification
- **Type:** Horizontal bar plots
- **Encoding:**
  - X-axis: Procedure frequency/value
  - Y-axis: Procedure types
  - Color: Procedure category
  - Stack: Sub-procedures
- **Data Range:** 2017-present
- **Update Frequency:** Daily

#### Interactivity
- Procedure selection
- Value/volume toggle
- Hover for detailed data
- Filter application

#### Use Case
Monitoring compliance with procurement regulations and identifying preferred procedures.

### 4. Technique Analysis Plots
#### Description
Comparative charts showing procurement technique distribution and impact.

#### Technical Specification
- **Type:** Horizontal bar plots
- **Encoding:**
  - X-axis: Technique frequency/value
  - Y-axis: Technique types
  - Color: Technique category
  - Size: Impact metric
- **Data Range:** 2017-present
- **Update Frequency:** Daily

#### Interactivity
- Technique selection
- Metric comparison
- Hover for details
- Filter application

#### Use Case
Evaluating the effectiveness of different procurement techniques and their adoption rates.
