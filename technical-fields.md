# OpenSearch Index Field Documentation

## Overview
- Index name: procure_v4
- Field naming conventions
- Data types
- Mapping principles

## Core Contract Fields
### Identifiers and Metadata
- Document ID
- Dispatch Date (type: date)
- Process Date (type: date)
- Source Tags
  - TED-CSV
  - TED-EFORMS
  - TED-XML

### Basic Contract Information
- Title (type: text)
- Title (Translation) (type: text, keyword)
- Description (type: text)
- Description (Translation) (type: text, keyword)
- Value (type: float)
- Contract Nature (type: keyword)
- Procurement Type (type: keyword)
- Procurement Route (type: keyword)
- Number of Lots (type: integer)

## Classification Fields
### CPV Information
- CPV (type: keyword)
- CPV Description (type: text)
- Critical Services CPV (type: boolean)
- Healthcare CPV (type: boolean)

### Healthcare Classification
- Health Authority Class (type: keyword)
- Healthcare Authority Class (type: text, keyword)

## Geographic Information
### Location Data
- Country (type: keyword)
- NUTS codes (type: keyword)
- Postal codes (type: keyword)
- Town names (type: text)

## Contracting Authority
### Basic Information
- Name (type: text)
- National ID (type: keyword)
- Activity (type: keyword)
- CA Type (type: keyword)

### Contact Details
- Email (type: keyword)
- Phone (type: keyword)
- URL (type: keyword)

### Address
- Address (type: text)
- Country (type: keyword)
- Postal Code (type: keyword)
- Territorial Unit (NUTS3) (type: keyword)
- Town (type: text)

## Lots Structure
### Basic Lot Information
- Lot Number (type: keyword)
- Title (type: text)
- Title (Translation) (type: text, keyword)
- Short Description (type: text)
- Short Description (Translation) (type: text, keyword)
- CPV Codes (type: keyword)

### Criteria Information
- Main Criterion (type: keyword)
- Type (type: text, keyword)
- Weight (type: float)

### Criteria Categories
#### Price Criteria
- Criterion (type: text)
- Weight (type: float)

#### Cost Criteria
- Criterion (type: text)
- Criterion (Translation) (type: text, keyword)
- Weight (type: float)

#### Quality Criteria
- Criterion (type: text)
- Criterion (Translation) (type: text, keyword)
- Weight (type: float)

## Awarded Contracts
### Contract Details
- Awarded Contract Title (type: text)
- Conclusion Date (type: date)
- Corresponding Lot (type: text, keyword)
- Number of Tenders (type: integer)

### Contractor Information
#### Basic Details
- Name (type: text)
- National ID (type: keyword)

#### Contact Information
- Email (type: keyword)
- Phone (type: keyword)
- URL (type: keyword)

#### Address
- Address (type: text)
- Country (type: keyword)
- Postal Code (type: keyword)
- Territorial Unit (NUTS3) (type: keyword)
- Town (type: text)

## Procurement Techniques
### Framework Information
- Framework Agreement (type: boolean)
- Dynamic Purchasing System (type: boolean)
- Electronic Auction (type: boolean)
- Electronic Catalogue (type: boolean)

### Joint Procurement
- Centralised Purchasing Activities (type: boolean)
- Occasional Joint Procurement (type: boolean)
- Procurement Involving Multiple Member States (type: boolean)

## Technical Metadata
### Processing Information
- Process Date (type: date)
- Source Information
  - TED-CSV (type: boolean)
  - TED-EFORMS (type: boolean)
  - TED-XML (type: boolean)

## Field Mappings
### TED XML Mappings
- XML schema version references
- Element path mappings
- Attribute mappings

### TED CSV Mappings
- CSV column mappings
- Value transformations
- Calculation methods

### Additional Mappings
- Field validation rules
- Default values
- Transformation logic 