# Data Sources Documentation

## Overview
The EU Contract Hub integrates a variety of data sources to facilitate comprehensive analysis of public procurement trends across Europe, with particular emphasis on healthcare procurement. This document outlines the data sources, their formats, integration methods, and quality considerations that form the foundation of the EU Contract Hub's data framework.

The primary goal of our data collection is to provide accessible, integrated, and high-quality procurement data that addresses known challenges in the field:
- Accessibility issues with raw, static procurement data
- Integration challenges with related contextual datasets
- Quality concerns with incomplete and inaccurate records
- Consistency problems across multiple source formats
- Multilingual barriers across 24 official EU languages

## Primary Data Sources

### TED (Tenders Electronic Daily)
TED is the primary data source for EU Contract Hub, chosen for its accuracy and proximity to original contract documents. While it has some inconsistencies, it provides a more reliable dataset than alternatives, particularly for award values and lot-level information.

> TED serves as the official online version of the 'Supplement to the Official Journal of the European Union' dedicated to European public procurement. It provides centralized access to contract notices above specified EU thresholds from all member states.

#### XML Format
- **Description**: Raw XML data with one-to-one correspondence to input data from procurement forms
- **Advantages**: Provides direct access to full-text descriptions without size restrictions
- **Update Frequency**: Daily uploads of all entry notices
- **Structure**: 
  - Legacy format (pre-2023): Structured according to R2.0.8 and R2.0.9 schemas
  - eForms format (2023 onward): New XML schema with significant structural changes

#### Structured CSV Data
- **Description**: Summarizes XML attributes at the lot level
- **Advantages**: Contains curated award values based on predefined rules and manual corrections
- **Update Frequency**: Published annually
- **Limitations**: Approximately 1% of notices may be missing from this dataset

#### eForms (New XML Format)
- **Description**: Implemented from 2023 onward, introducing structural changes due to new form specifications
- **Update Frequency**: Daily uploads alongside legacy XML format
- **Integration Challenges**: Requires different processing rules due to schema changes

### OpenTender Platform
While TED is the primary source for EU Contract Hub, OpenTender was considered during the data source evaluation process:
- Contains more duplicate records than TED
- Provides less reliable data for the project's current needs
- May be integrated in future versions if data quality improves

### Public Procurement Data Space (PPDS)
- Currently under development by the European Commission
- Not included in the current iteration as it was not published in time for integration
- Future integration is planned when the data space becomes available

## Supplementary Data Sources

### Statistical Data
Due to the lack of contextual statistical data in contract registers, additional sources were manually integrated to provide demographic, economic, and healthcare indicators for member states.

#### EUROSTAT
- **Description**: Official statistical office of the European Union
- **Data Types**: Demographic, economic, and healthcare statistics
- **Integration Method**: Manual collection with processing into compatible format
- **Update Frequency**: Following EUROSTAT's publication schedules

#### OECD (Organisation for Economic Co-operation and Development)
- **Description**: Intergovernmental economic organization
- **Data Types**: Economic and healthcare indicators
- **Integration Method**: Manual collection with processing into compatible format
- **Update Frequency**: Following OECD's publication schedules

## Data Quality Control

### Validation Framework
Due to the complexity of procurement data, a flexible validation approach is implemented:
- Only 7.6% of contracts are free from all inconsistencies
- Strict validation would exclude the majority of records
- Plausible ranges are defined for key metrics (e.g., contract values between €100 and €10 billion)
- Values outside defined ranges are assigned null values to prevent aggregation errors

### Known Issues
- Contract value inconsistencies: 19.4% of contracts lack a valid value
- Unexpected attribute combinations due to millions of inferred rules
- Missing CSV data for approximately 1% of notices
- Lack of current-year CSV-based estimates (reliance on XML only)
- Translation rate limitations requiring extended processing time

## Comparative Summary

| Source      | Data Coverage          | Formats Available  | Access Type     | Frequency | Notes |
|-------------|------------------------|-------------------|-----------------|-----------|-------|
| TED         | EU-wide contract notices above thresholds | XML (legacy & eForms), CSV | Bulk download | XML: Daily, CSV: Annual | Primary source for EU Contract Hub |
| OpenTender  | EU-wide + national data | Structured data | Web portal | Varies | Contains more duplicates, less accurate for current needs |
| PPDS        | EU pilot participants | TBD | Not yet available | TBD | Future integration planned |
| EUROSTAT    | EU member state statistics | Various statistical formats | Manual download | Per publication schedule | Provides contextual data |
| OECD        | Member country statistics | Various statistical formats | Manual download | Per publication schedule | Provides contextual data |

## Additional Information
For more details on the technical implementation, pipelines, and code structure, please refer to [the project repository](https://github.com/procure-project/EU-Contract-Hub). 