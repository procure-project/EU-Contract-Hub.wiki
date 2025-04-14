# EU Contract Hub Glossary

## Overview
This glossary provides definitions for key terms used throughout the EU Contract Hub documentation. Terms are organized by category and include references to relevant documentation pages where you can find more detailed information.

## Procurement Terms

### Award Criteria
_Definition_: The set of rules and metrics used to evaluate and select winning tenders in procurement procedures. Can be based on lowest price or most economically advantageous tender (MEAT).  
_See also_: `procurement-procedures.md`

### Centralised Purchasing
_Definition_: Procurement technique where a central purchasing body acquires supplies/services for multiple contracting authorities.  
_See also_: `procurement-techniques.md`

### Contract Award Notice (CAN)
_Definition_: Official notification published in TED announcing the winner of a procurement procedure, including details about the winning bid and contractor.  
_See also_: `technical-data.md`

### Contract Nature
_Definition_: The fundamental classification of a public contract as either works, supplies, or services, determining applicable rules and procedures.  
_See also_: `procurement-contract-nature.md`

### Contract Nature - Services
_Definition_: Public contracts having as their object the provision of services (e.g., maintenance, consultancy, training).  
_See also_: `procurement-contract-nature.md`

### Contract Nature - Supplies
_Definition_: Public contracts having as their object the purchase, lease, rental or hire-purchase of products or equipment.  
_See also_: `procurement-contract-nature.md`

### Contract Nature - Works
_Definition_: Public contracts having as their object the execution or design and execution of construction works or civil engineering projects.  
_See also_: `procurement-contract-nature.md`

### Common Procurement Vocabulary (CPV)
_Definition_: Standardized classification system for public procurement, used to describe procurement subject matter using unique numerical codes.  
_See also_: `procurement-cpv-codes.md`

### Dynamic Purchasing System (DPS)
_Definition_: Electronic procurement mechanism for commonly used purchases, allowing new suppliers to join at any time.  
_See also_: `procurement-techniques.md`

### Electronic Auction
_Definition_: Dynamic online procurement process where suppliers can iteratively improve their offers.  
_See also_: `procurement-techniques.md`

### Electronic Catalogue
_Definition_: Digital format for presenting products and services in procurement procedures.  
_See also_: `procurement-techniques.md`

### Framework Agreement
_Definition_: Agreement between contracting authorities and suppliers establishing terms for contracts to be awarded during a given period.  
_See also_: `procurement-types.md`

### Joint Procurement
_Definition_: Procurement procedure conducted by multiple contracting authorities together.  
_See also_: `procurement-techniques.md`

### MEAT (Most Economically Advantageous Tender)
_Definition_: Award criterion that considers multiple factors beyond price, including quality, technical merit, and environmental aspects.  
_See also_: `procurement-procedures.md`

### NUTS (Nomenclature of Territorial Units for Statistics)
_Definition_: Hierarchical system for dividing up EU territory for statistical purposes and managing regional policies.  
_See also_: `procurement-nuts-codes.md`

### Occasional Joint Procurement
_Definition_: Temporary collaboration between contracting authorities for specific procurement procedures.  
_See also_: `procurement-techniques.md`

### Threshold Values
_Definition_: Financial limits determining whether EU public procurement rules apply to specific contracts.  
_See also_: `procurement-thresholds.md`

## Visualization Types

### Area Chart
_Definition_: Visualization showing trends over time with filled areas, useful for cumulative or comparative analysis.  
_See also_: `opensearch-visualizations.md`

### Bar Chart
_Definition_: Visualization using rectangular bars to compare categories or show distributions.  
_See also_: `opensearch-visualizations.md`

### Choropleth Map
_Definition_: Geographic visualization where regions are colored based on data values.  
_See also_: `dashboards-lots.md`

### Data Table
_Definition_: Tabular visualization showing detailed records with sortable columns and filtering capabilities.  
_See also_: `opensearch-visualizations.md`

### Donut Chart
_Definition_: Circular visualization showing proportions with a hollow center, variant of pie chart.  
_See also_: `opensearch-visualizations.md`

### Heat Map
_Definition_: Two-dimensional visualization showing data density using color intensity.  
_See also_: `opensearch-visualizations.md`

### Metric
_Definition_: Single-number visualization displaying key performance indicators or aggregated values.  
_See also_: `opensearch-visualizations.md`

### Pie Chart
_Definition_: Circular visualization showing proportions as segments of a whole.  
_See also_: `opensearch-visualizations.md`

### Radial Partition Chart
_Definition_: Hierarchical visualization showing relationships in a circular layout.  
_See also_: `dashboards-cpv.md`

### Tag Cloud
_Definition_: Visualization showing term frequency through text size variations.  
_See also_: `opensearch-visualizations.md`

## System Components

### Dashboard
_Definition_: Interactive web interface providing visualizations and analysis of procurement data.  
_See also_: `dashboards-main.md`

### Data Query Language (DQL)
_Definition_: Query language used in OpenSearch for retrieving and analyzing procurement data.  
_See also_: `opensearch-dql.md`

### EU Contract Hub
_Definition_: Digital platform for analyzing public procurement trends, focusing on healthcare procurement in the EU.  
_See also_: `home.md`

### OpenSearch Dashboards
_Definition_: Web interface for data visualization and exploration, providing access to procurement analytics.  
_See also_: `opensearch-interactive.md`

### Visualization
_Definition_: Graphical representation of procurement data, including charts, graphs, and maps.  
_See also_: `opensearch-visualizations.md`

## Technical Terms

### Aggregation
_Definition_: Process of analyzing and summarizing data to produce statistical results or metrics.  
_See also_: `opensearch-aggregations.md`

### Boolean Query
_Definition_: Search query combining multiple conditions using AND, OR, and NOT operators.  
_See also_: `opensearch-query-syntax.md`

### Document
_Definition_: Individual procurement record in the OpenSearch index, containing structured data about a contract or notice.  
_See also_: `technical-fields.md`

### ETL (Extract, Transform, Load)
_Definition_: Process of collecting data from sources, converting it to required format, and loading into the system.  
_See also_: `technical-pipeline.md`

### Field Type
_Definition_: Data type specification for individual fields in the OpenSearch index (e.g., text, keyword, date).  
_See also_: `opensearch-field-types.md`

### Filter
_Definition_: Criteria applied to narrow down procurement data based on specific field values or conditions.  
_See also_: `opensearch-filters.md`

### Fuzzy Matching
_Definition_: Search technique that finds approximate matches, allowing for minor spelling variations.  
_See also_: `opensearch-query-syntax.md`

### Index
_Definition_: OpenSearch data structure containing procurement documents and supporting fast search and analysis.  
_See also_: `opensearch-overview.md`

### Okapi BM25
_Definition_: Ranking function used to score document relevance in full-text search queries.  
_See also_: `opensearch-dql.md`

### Pipeline
_Definition_: Automated workflow for processing procurement data from source to searchable index.  
_See also_: `technical-pipeline.md`

### Query
_Definition_: Search request to retrieve specific procurement data matching given criteria.  
_See also_: `opensearch-query-syntax.md`

### Range Query
_Definition_: Search query that matches numeric or date values within a specified range.  
_See also_: `opensearch-query-syntax.md`

### Regular Expression
_Definition_: Pattern-matching syntax for complex text search operations.  
_See also_: `opensearch-query-syntax.md`

### Term Query
_Definition_: Query type that looks for exact matches in keyword fields.  
_See also_: `opensearch-query-syntax.md`

## Data Sources

### TED (Tenders Electronic Daily)
_Definition_: Official EU public procurement journal publishing procurement notices.  
_See also_: `technical-data.md`

### TED-CSV
_Definition_: Structured dataset format for TED procurement data.  
_See also_: `technical-data.md`

### TED-XML
_Definition_: XML format for TED procurement notices, following standardized schema.  
_See also_: `technical-data.md`

### eForms
_Definition_: New standard format for publishing procurement notices in the EU.  
_See also_: `technical-data.md`

## EU Directives

### Directive 2014/24/EU
_Definition_: The main EU directive on public procurement, establishing rules for procurement procedures for public contracts above certain thresholds.  
_See also_: `procurement-regulations.md`

### Directive 2014/25/EU
_Definition_: EU directive governing procurement by entities operating in the water, energy, transport and postal services sectors.  
_See also_: `procurement-regulations.md`

### Directive 2014/23/EU
_Definition_: EU directive on the award of concession contracts, establishing rules for partnerships between public authorities and private companies.  
_See also_: `procurement-regulations.md`

## Procurement Procedures

### Open Procedure
_Definition_: Procurement procedure where any interested economic operator may submit a tender in response to a contract notice.  
_See also_: `procurement-procedures.md`

### Restricted Procedure
_Definition_: Two-stage procurement procedure where only invited economic operators may submit tenders following a selection process.  
_See also_: `procurement-procedures.md`

### Competitive Procedure with Negotiation
_Definition_: Procedure where contracting authorities negotiate the terms of a contract with one or more economic operators selected through a pre-qualification process.  
_See also_: `procurement-procedures.md`

### Competitive Dialogue
_Definition_: Complex procurement procedure used for particularly complex contracts where specifications cannot be established in advance.  
_See also_: `procurement-procedures.md`

### Innovation Partnership
_Definition_: Procedure designed for cases where there is a need to develop innovative products or services not available on the market.  
_See also_: `procurement-procedures.md`

### Negotiated Procedure without Prior Publication
_Definition_: Exceptional procedure used only in specific cases defined by the directives, allowing direct negotiation without prior publication.  
_See also_: `procurement-procedures.md`

## Statistical Indicators

### Birth Rate
_Definition_: Statistical measure showing the number of live births per population in a given time period, used for demographic analysis.  
_See also_: `statistics-dashboard.md`

### GDP per Capita
_Definition_: Economic indicator measuring a country's gross domestic product divided by its total population, used to analyze economic capacity for healthcare spending.  
_See also_: `statistics-dashboard.md`

### Government Health Expenditure
_Definition_: Total spending on healthcare by government entities, broken down by financing schemes, healthcare functions, and providers.  
_See also_: `statistics-dashboard.md`

### Healthy Life Years
_Definition_: Indicator measuring the number of years a person is expected to live in good health, used for healthcare system performance analysis.  
_See also_: `statistics-dashboard.md`

### Life Expectancy
_Definition_: Statistical measure of the average time an individual is expected to live, used as a key healthcare system performance indicator.  
_See also_: `statistics-dashboard.md`

### Mortality Rate
_Definition_: Statistical measure of deaths in a population, calculated per 1000 individuals, used for healthcare system assessment.  
_See also_: `statistics-dashboard.md`

## Procurement Analysis

### Allotment Distribution
_Definition_: Analysis of how contracts are divided into lots, showing the frequency and value distribution of different lot quantities per contract.  
_See also_: `dashboards-lots.md`

### Contract Volume
_Definition_: The number of procurement contracts within a specific category or time period, used as a measure of procurement activity.  
_See also_: `dashboards-main.md`

### Lot
_Definition_: An independent part of a contract that can be awarded separately, used to promote competition and enable SME participation in public procurement.  
_See also_: `dashboards-lots.md`

### Procurement Route
_Definition_: The organizational method chosen for procurement activities, including direct, centralized (national/regional), joint, and cross-country procurement.  
_See also_: `dashboards-contract.md`

## Healthcare Procurement

### Curative Care
_Definition_: Healthcare services aimed at treating and healing illness or injury, representing a significant portion of healthcare procurement spending.  
_See also_: `statistics-dashboard.md`

### Medical Goods
_Definition_: Products and equipment used in healthcare delivery, including pharmaceuticals, medical devices, and consumables.  
_See also_: `statistics-dashboard.md`

### Preventive Care
_Definition_: Healthcare services aimed at disease prevention and health promotion, tracked as a distinct category in healthcare procurement.  
_See also_: `statistics-dashboard.md`

## Technical Features

### Check Digit
_Definition_: The final digit in a CPV code used for validation purposes, ensuring code integrity.  
_See also_: `procurement-cpv-codes.md`

### CPV Division
_Definition_: The highest level of the CPV classification system, identified by the first two digits of the code, representing broad categories of products, services, or works.  
_See also_: `procurement-cpv-codes.md`

### Sun Chart
_Definition_: Interactive radial partition visualization used to display hierarchical CPV code relationships and their relative volumes or values.  
_See also_: `dashboards-cpv.md` 