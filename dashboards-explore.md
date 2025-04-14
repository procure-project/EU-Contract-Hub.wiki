# Data Explorer Dashboard

## Overview
The Data Explorer provides powerful search and analysis capabilities for detailed examination of individual procurement contracts. This dashboard helps procurement professionals:

- Search and filter through over 1.6 million contracts
- Customize data views for specific analysis needs
- Access detailed contract information and translations
- Create complex queries for procurement research

All data is sourced from TED (Tenders Electronic Daily) with daily updates.

## Visualization Components

### 1. Results Table
#### Description
Interactive data table providing detailed contract information with customizable columns and powerful sorting capabilities.

#### Technical Specification
- **Visualization Type:** Interactive data table
- **Data Display:**
  - Rows: Individual contract records
  - Columns: Customizable field selection
  - Sorting: Multi-column capability
  - Filtering: Field-specific criteria
- **Time Coverage:** 2017-present
- **Update Schedule:** Daily updates

#### Default Fields
1. **Contract Basics:**
   - Title (with English translation)
   - Description (with English translation)
   - Contract monetary value
   - Contract nature (Works/Supplies/Services)
   - Dispatch date

2. **Classification:**
   - CPV code and description
   - Procurement type and route
   - Number of lots

3. **Authority Information:**
   - Contracting authority name
   - Authority contact details

#### Interactivity
- Column selection and reordering
- Multi-column sorting
- Advanced filtering options
- Row-level detail expansion

### 2. Field Selection Panel
#### Description
Customization panel for managing visible fields and their display properties, allowing focused analysis of specific contract aspects.

#### Technical Specification
- **Visualization Type:** Configuration interface
- **Organization:**
  - Field categories
  - Visibility toggles
  - Drag-and-drop ordering
  - Property controls
- **Field Categories:** Core, Healthcare, Authority, Contact

#### Available Optional Fields
1. **Healthcare-Specific:**
   - Healthcare indicator flag
   - Healthcare authority class
   - Healthcare-specific CPV codes
   - Critical services indicators

2. **Authority Details:**
   - Activity type
   - Full address (Country, Town, NUTS3)
   - Authority classification
   - Contact information
   - National ID

3. **Technical Fields:**
   - Document identifiers
   - Source indices
   - Processing dates
   - Data source indicators

#### Interactivity
- Field visibility toggles
- Category-based filtering
- Display order customization
- Property adjustments

### 3. Filter Management Panel
#### Description
Advanced search interface for creating and combining complex filter conditions to identify specific contract sets.

#### Technical Specification
- **Visualization Type:** Filter builder interface
- **Components:**
  - Field selector
  - Operator chooser
  - Value input
  - Filter group manager
- **Query Types:**
  - Text-based search
  - Numeric comparisons
  - Date ranges
  - Boolean conditions

#### Filter Categories
1. **Text Filters:**
   - Contains
   - Exact match
   - Starts/ends with
   - Regular expressions

2. **Numeric Filters:**
   - Exact values
   - Ranges
   - Greater/less than
   - Logarithmic scales

3. **Date Filters:**
   - Specific dates
   - Date ranges
   - Relative periods
   - Custom intervals

#### Interactivity
- Filter creation and editing
- Group management
- Value range adjustment
- Complex query building

## Additional Features
### Export Capabilities
- Custom field selection
- Multiple export formats
- Filtered dataset export
- Query saving and sharing

### Search Tools
- Free-text search
- Field-specific queries
- Advanced DQL support
- Saved search management

## Additional Resources
- For query syntax help, see our [OpenSearch Query Guide](opensearch-query-syntax)
- For field definitions, visit [Technical Fields](technical-fields)
- For visualization help, check our [OpenSearch guide](opensearch-interactive)
- For CPV code reference, see [CPV Codes Guide](procurement-cpv-codes)
