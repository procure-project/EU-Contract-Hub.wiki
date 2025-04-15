# Data Explorer Dashboard

## Overview

The Data Explorer provides an intuitive interface for detailed exploration of EU procurement contract data. Built on OpenSearch Discover, it enables procurement professionals to search, filter, and analyze contract information with precision and flexibility.

This dashboard serves three key purposes:
* Detailed contract discovery and analysis
* Custom field selection and visualization
* Advanced filtering and search refinement

## User Guide

**Scenario 1**: As a procurement analyst, you want to identify the highest-valued contracts from a specific country, using this dashboard to examine contracting authority details for potential partnerships.

> **Step-by-step guide**:
>
> 1. **Navigate to the Data Explorer Dashboard**
>    * Select the "Data Explorer" tab from the main navigation menu
>
> 2. **Filter by Country**
>    * Click the "Add filter" button in the filter bar
>    * Select "Country" from the field dropdown
>    * Select the operator "is" or "is one of"
>    * Type or select your country of interest (e.g., "France")
>    * Click "Apply"
>
> 3. **Sort by Contract Value**
>    * Click the column header for "Value" to sort in descending order
>    * If the Value column is not visible, use the field selection panel to add it
>
> 4. **Examine Contracting Authority Details**
>    * Click on any contract row to expand and view complete details
>    * Focus on the Contracting Authority fields to review organization information
>    * Note contact details, address information, and authority type for potential outreach
>
> **Outcome**: You can identify the highest-value procurement opportunities in your target country and gather comprehensive details about the contracting authorities for potential business development initiatives.

**Scenario 2**: As a procurement analyst, you want to find all contracts related to a specific organization across different countries, using this dashboard to analyze their procurement patterns.

> **Step-by-step guide**:
>
> 1. **Use the Search Bar for Broad Matches**
>    * In the main search bar, type an organization name (e.g., "Ministerio de Sanidad") 
>    * Press Enter to execute the search
>    * Results will include matches from different fields (title, description, authority names)
>
> 2. **Refine Using Field-Specific DQL Query**
>    * Edit your query in the search bar to search specifically in the Contracting Authority Name field
>    * Use the DQL syntax: "Contracting_Authority_Name:\"Ministerio de Sanidad\""
>    * Press Enter to execute the refined search
>    * Notice how results now only show contracts where this name appears specifically in the authority field
>
> 3. **Analyze Results**
>    * Review the filtered contracts to identify patterns in procurement types, values, and timelines
>    * Sort by different columns to gain different perspectives on the data
>
> **Outcome**: You can identify all contracts associated with a specific organization across countries, enabling analysis of their procurement history, spending patterns, and contract preferences.

## Visualization Components

### 1. Results Table

| Description | Encoding | Interactivity | Notes |
|-------------|----------|----------------|-------|
| <small>Interactive data table showing procurement contracts with customizable columns</small> | <small>`Rows`: Individual contracts<br>`Columns`: Selected contract attributes<br>`Sort`: Multiple column ordering<br>`Pagination`: 10/25/50/100 rows</small> | <small>`Click`: Sort by column<br>`Select`: Choose rows<br>`Scroll`: Navigate results<br>`Configure`: Add/remove columns</small> | <small>Updates in real-time as filters are applied</small> |

#### Key Features
* Displays comprehensive contract details with customizable fields
* Supports multi-column sorting and dynamic filtering
* Shows core procurement attributes by default:
  * Contract title and description (translated)
  * CPV code and description
  * Contract value and nature
  * Contracting authority details
  * Procurement type and route
  * Important dates

### 2. Field Selection Panel

#### Organization
* Fields are grouped by logical categories:
  * Core Contract Information
  * Healthcare Indicators
  * Authority Details
  * Contact Information
* Each field shows:
  * Field name and description
  * Data type indicator
  * Visibility toggle
  * Drag handle for reordering

#### Field Selection Process
* Click the field management icon (columns) to open the field selection panel
* Toggle fields on/off to control their visibility in the results table
* Drag fields to reorder how they appear in the table
* Use the search box to quickly find specific fields

#### Field Limitations
* **Nested Fields:** Nested document structures are not directly available in the table view due to OpenSearch Discover's flat document display model
* **Field Compatibility:** Some fields may not be suitable for certain visualization types
* **Field Descriptions:** For detailed information about each field and its data structure, refer to the [Data Fields Reference](technical-fields)

### 3. Filter Management Panel

#### Filter Types
* Text filters:
  * Contains, exact match, wildcards
  * Multiple value selection
  * Case sensitivity options
* Numeric filters:
  * Range selection
  * Greater/less than
  * Exact values
* Date filters:
  * Date ranges
  * Relative dates (e.g., last 6 months)
  * Custom date formats
* Boolean filters:
  * True/false selection
  * Null/not null checks

#### Advanced Filtering
* Create complex filter combinations using AND/OR logic
* Apply filters across any available field
* For detailed guidance on building effective filters, see the [Filter System Guide](opensearch-filters)
* For advanced query syntax options, refer to the [Query Syntax Guide](opensearch-query-syntax)

## Usage Tips

1. **Efficient Searching**
   * Use the search bar for full-text queries across all fields
   * Combine multiple filters for precise results
   * Save frequently used filter combinations
   * For advanced search techniques, see the [OpenSearch Overview](opensearch-overview)

2. **Field Management**
   * Start with default fields for basic analysis
   * Add specialized fields as needed
   * Group related fields together for easier navigation
   * Consult the [Data Fields Reference](technical-fields) for field definitions and data types

3. **Result Analysis**
   * Sort by multiple columns to identify patterns
   * Export filtered results for further analysis
   * Use column resizing for better data visibility

## Related Resources

* [OpenSearch Overview](opensearch-overview)
* [Data Fields Reference](technical-fields)
* [Query Syntax Guide](opensearch-query-syntax)
* [Filter System Guide](opensearch-filters)
