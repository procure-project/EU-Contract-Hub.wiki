# OpenSearch Fields

## Overview
This document provides a comprehensive reference for all available fields in the EU Contract Hub's OpenSearch implementation. These fields can be used for searching, filtering, and aggregating procurement data.

## Core Contract Fields
1. **Basic Information**
   - `contract_id`: Unique identifier
   - `title`: Contract title
   - `description`: Detailed description
   - `status`: Current status
   - `type`: Contract type

2. **Value Information**
   - `total_value`: Total contract value
   - `currency`: Value currency
   - `value_with_vat`: Value including VAT
   - `estimated_value`: Estimated value
   - `minimum_value`: Minimum value

3. **Temporal Information**
   - `publication_date`: Publication date
   - `award_date`: Award date
   - `start_date`: Start date
   - `end_date`: End date
   - `duration`: Contract duration

## Procurement Fields
1. **Procedure Information**
   - `procedure_type`: Type of procedure
   - `procedure_stage`: Current stage
   - `award_criteria`: Award criteria
   - `number_of_tenders`: Number of tenders
   - `electronic_auction`: Electronic auction flag

2. **CPV Codes**
   - `main_cpv`: Main CPV code
   - `additional_cpv`: Additional CPV codes
   - `cpv_description`: CPV description
   - `cpv_sector`: CPV sector

3. **Contracting Authority**
   - `authority_id`: Authority identifier
   - `authority_name`: Authority name
   - `authority_type`: Authority type
   - `authority_address`: Authority address
   - `authority_country`: Authority country

## Financial Fields
1. **Budget Information**
   - `budget_code`: Budget code
   - `budget_line`: Budget line
   - `funding_source`: Funding source
   - `financial_year`: Financial year
   - `budget_amount`: Budget amount

2. **Payment Information**
   - `payment_terms`: Payment terms
   - `payment_schedule`: Payment schedule
   - `advance_payment`: Advance payment
   - `retention_amount`: Retention amount
   - `payment_currency`: Payment currency

## Technical Fields
1. **Specifications**
   - `technical_specs`: Technical specifications
   - `quality_requirements`: Quality requirements
   - `environmental_requirements`: Environmental requirements
   - `delivery_requirements`: Delivery requirements
   - `warranty_requirements`: Warranty requirements

2. **Performance**
   - `performance_indicators`: Performance indicators
   - `quality_metrics`: Quality metrics
   - `delivery_times`: Delivery times
   - `service_levels`: Service levels
   - `compliance_metrics`: Compliance metrics

## Metadata Fields
1. **System Information**
   - `created_at`: Creation timestamp
   - `updated_at`: Last update timestamp
   - `version`: Document version
   - `source`: Data source
   - `language`: Document language

2. **Classification**
   - `document_type`: Document type
   - `confidentiality`: Confidentiality level
   - `access_level`: Access level
   - `tags`: Associated tags
   - `categories`: Document categories

## Help Resources
- [OpenSearch DQL Guide](dql.md) - Query language reference
- [OpenSearch Filters](filters.md) - Filtering options
- [OpenSearch Aggregations](aggregations.md) - Aggregation functions
- [Technical Documentation](technical/architecture.md) - Platform architecture
- [FAQ Section](faq.md) - Common questions and answers

## Version Information
- Platform Version: 1.0
- Documentation Version: 1.0
- Last Updated: [Current Date] 