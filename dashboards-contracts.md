# Contract Dashboard

## Overview
The Contract Dashboard provides comprehensive analysis of EU procurement regulations, procedures, and techniques. This dashboard helps procurement professionals:

- Understand contract classifications under Directive 2014/24/EU
- Analyze procurement routes and their effectiveness
- Monitor compliance with procurement procedures
- Evaluate procurement technique adoption and impact

All data is sourced from TED (Tenders Electronic Daily) with daily updates.

## Visualization Components

### 1. Contract Nature Analysis
#### Description
Interactive donut visualization showing the distribution of contracts across the three main categories defined by EU Directive 2014/24/EU:

- **Works:** Construction and civil engineering projects
- **Supplies:** Product purchases, leases, and rentals
- **Services:** Intellectual and non-intellectual services

#### Technical Specification
- **Visualization Type:** Interactive donut plot
- **Data Display:**
  - Segment size: Proportional to volume or value (toggleable)
  - Color coding: Contract nature categories
  - Center display: Total metrics and toggle controls
- **Time Coverage:** 2017-present
- **Update Schedule:** Daily updates from TED

#### Interactivity
- Volume/value toggle via center click
- Detailed metrics on hover
- Segment selection for filtering
- Cross-dashboard filter application

### 2. Procurement Route Analysis
#### Description
Stacked horizontal bar visualizations showing how procurement activities are organized across different administrative levels and collaboration types.

#### Technical Specification
- **Visualization Type:** Stacked horizontal bar plots
- **Data Display:**
  - Horizontal axis: Contract count or value
  - Vertical axis: Route categories
  - Color coding: Route types
  - Stacking: Administrative levels
- **Time Coverage:** 2017-present
- **Update Schedule:** Daily updates

#### Route Categories
- **Direct Procurement:** Individual authority purchases
- **Centralized Procurement:**
  - National level management
  - Regional level management
  - Unspecified level management
- **Joint Procurement:** Within-country collaboration
- **Cross-Country Procurement:** Multi-country collaboration
- **Other Categories:**
  - Not Applicable
  - Unknown/Undefined

#### Interactivity
- Detailed metrics on hover
- Route category selection
- Value/volume toggle
- Filter synchronization

### 3. Procurement Procedures
#### Description
Comparative visualization of standardized legal procedures used in contract awarding, as defined by EU procurement regulations.

#### Technical Specification
- **Visualization Type:** Horizontal bar plots
- **Data Display:**
  - Horizontal axis: Procedure frequency or value
  - Vertical axis: Procedure types
  - Color coding: Procedure categories
  - Stacking: Sub-procedures where applicable
- **Time Coverage:** 2017-present
- **Update Schedule:** Daily updates

#### Procedure Types
- **Open Procedure:** Universal participation
- **Restricted Procedure:** Criteria-based participation
- **Negotiated Procedures:**
  - With prior publication
  - Without prior publication (exceptional cases)
- **Competitive Dialogue:** Complex contract negotiations
- **Innovation Partnership:** Novel solution development

#### Interactivity
- Procedure type selection
- Value/volume toggle
- Detailed data on hover
- Cross-component filtering

### 4. Procurement Techniques
#### Description
Analysis of specific methodologies and tools employed in the procurement process, showing adoption rates and financial impact.

#### Technical Specification
- **Visualization Type:** Horizontal bar plots
- **Data Display:**
  - Horizontal axis: Technique frequency or value
  - Vertical axis: Technique types
  - Color coding: Technique categories
  - Impact visualization: Size encoding
- **Time Coverage:** 2017-present
- **Update Schedule:** Daily updates

#### Technique Categories
- **Framework Agreement:** Long-term arrangements
- **Dynamic Purchasing Systems:** Flexible supplier integration
- **Electronic Tools:**
  - Electronic auctions
  - Electronic catalogues
- **Collaborative Approaches:**
  - Centralized purchasing activities
  - Occasional joint procurement
  - Cross-border procurement

#### Interactivity
- Technique selection
- Metric comparison options
- Detailed information on hover
- Filter synchronization

## Additional Resources
- For procurement regulation details, see our [Procurement Regulations](procurement-regulations) guide
- For data field definitions, consult the [Technical Fields](technical-fields) documentation
- For advanced filtering, visit the [Data Explorer](dashboards-explore)
- For visualization help, see our [OpenSearch guide](opensearch-interactive)
