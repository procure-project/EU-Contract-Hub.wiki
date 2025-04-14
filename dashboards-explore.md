# Data Explorer Dashboard

## Overview
- Purpose: Detailed contract data exploration and analysis
- Scope: Individual contract information and attributes
- Data Source: TED (Tenders Electronic Daily)

## Visualization Components

### 1. Results Table
#### Description
Interactive table displaying contract search results with customizable fields.

#### Technical Specification
- **Type:** Data table
- **Encoding:**
  - Columns: Selected fields
  - Rows: Contract records
  - Sort: Multiple fields
  - Filter: Field-specific
- **Data Range:** 2017-present
- **Update Frequency:** Daily
- **Default Fields:** 12 core attributes

#### Interactivity
- Column selection
- Sorting options
- Filter application
- Row selection

#### Use Case
Detailed contract analysis and comparison across multiple attributes.

### 2. Field Selection Panel
#### Description
Interactive panel for managing displayed fields and their properties.

#### Technical Specification
- **Type:** Configuration panel
- **Encoding:**
  - Groups: Field categories
  - Toggles: Field visibility
  - Order: Drag-and-drop
  - Properties: Field attributes
- **Available Fields:** 30+ attributes
- **Categories:** Core, Healthcare, Authority, Contact

#### Interactivity
- Field toggling
- Order adjustment
- Property modification
- Category filtering

#### Use Case
Customizing the view to focus on specific contract aspects or analysis needs.

### 3. Filter Management Panel
#### Description
Interactive panel for creating and managing search filters.

#### Technical Specification
- **Type:** Filter configuration
- **Encoding:**
  - Fields: Filterable attributes
  - Operators: Comparison types
  - Values: Filter criteria
  - Groups: Filter combinations
- **Filter Types:** Text, numeric, date, boolean
- **Operators:** Equals, contains, range, etc.

#### Interactivity
- Filter creation
- Combination management
- Value adjustment
- Group organization

#### Use Case
Creating complex search queries to isolate specific contract subsets.
