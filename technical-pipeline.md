# Data Pipeline Documentation

## Overview
The EU Contract Hub is powered by an Extract-Load-Transform (ELT) data processing pipeline that integrates procurement data from multiple sources, with a focus on contract information from the Tenders Electronic Daily (TED) platform. The pipeline follows a structured approach to collect, process, translate, and index data, making it available for analysis through OpenSearch Dashboards.

This document outlines the complete pipeline architecture, highlighting the key components, processing stages, and data flows that enable the EU Contract Hub's functionality.

## Pipeline Architecture
The pipeline follows a five-stage ELT process:

1. Data Collection & Raw Ingestion
2. Processing & Field Mapping
3. Concurrent Translation
4. Final Indexing into Clean OpenSearch Layer
5. Visualization & Dashboard Integration

Each stage is implemented through specific Python scripts that handle different aspects of the data flow, creating a cohesive system for procurement data analysis.

## 1. Data Collection & Dual Index Ingestion
The first stage of the pipeline involves collecting data from primary and supplementary sources and ingesting it into OpenSearch with minimal processing.

### TED Data Collection
TED data is collected in three different formats:

- **XML (Legacy & eForms)**: Downloaded as daily packages from the TED FTP server
- **CSV**: Annual structured datasets summarizing XML attributes at the lot level
- **eForms**: New XML format introduced in 2023

> `xml-pipeline.py` is responsible for downloading and extracting TED XML/eForms data from the official portal: https://ted.europa.eu/packages/daily/. It processes daily packages and extracts contract award notices, filtering out other notice types.

The script handles both legacy XML and the newer eForms format, detecting which is which during processing:

```python
def format_dict(notice):
    is_eforms = True
    if "TED_EXPORT" in notice:
        notice = notice["TED_EXPORT"]
    if "CODED_DATA_SECTION" in notice:
        is_eforms = False
        # Process legacy XML format
    else:
        # Process eForms format
```

### Statistical Data Collection
Statistical data from EUROSTAT and OECD are manually collected and processed through a dedicated script.

> `statistics-pipeline.py` reads CSV files from OECD and EUROSTAT sources, formats the data, and indexes it into OpenSearch. It includes mapping to standardize field names and make the data consistent.

### Raw Ingestion Process
The collected data is ingested into OpenSearch with minimal filtering and type casting:

1. XML/eForms data is transformed from XML to JSON format using `xmltodict`
2. Preprocessing includes flattening nested text structures (P fields, #text fields)
3. Documents are indexed into either `ted-xml` or `ted-eforms` indexes based on their format
4. Logs are generated to track ingestion success and errors

## 2. Processing & Field Mapping
The second stage processes the raw data, applying data quality improvements and mapping fields to a standardized structure.

### Field Extraction and Normalization
The processing-pipeline scripts (`processing-pipeline-xml.py` and `processing-pipeline-eforms.py`) retrieve data from the raw indexes and transform it into a standardized format:

> These scripts extract key information such as contract details, lot information, award criteria, and contracting authority data from the raw notices, normalizing them into a consistent structure.

The process includes:
- Extracting metadata from the CODED_DATA_SECTION
- Normalizing date formats
- Extracting and structuring lot information
- Processing award criteria and their weights
- Extracting awarded contract details and contractor information
- Formatting contracting authority information

Key extraction functions include:

```python
def extract_notice_data(codeddata):
    # Extracts country, authority type, contract nature, procedure type, and dispatch date
    
def extract_lots(can):
    # Extracts lot numbers, titles, descriptions, and award criteria
    
def extract_awarded_contracts(can):
    # Extracts award information, contractors, and conclusion dates
    
def extract_contracting_authority(can):
    # Extracts contracting body details, addresses, and contact information
```

### Field Derivation and Enhancement
Several fields are derived during the processing stage:

- **Healthcare CPV**: Identifies if contracts relate to healthcare based on CPV codes
- **Health Authority Class**: Classifies contracting authorities as healthcare entities
- **Procurement Route**: Determines the procurement route based on regulatory rules
- **Value Processing**: Applies plausible range filtering (100 to 10 billion euros)

> The pipeline applies predefined rules to derive new attributes. For example, determining if a contract is healthcare-related depends on whether its CPV code is included in a curated list of healthcare-related codes.

## 3. Concurrent Translation
Translation of text fields is handled as a separate parallel process, allowing the main pipeline to proceed without waiting for potentially time-consuming translations.

### Translation Process
The `translator.py` script manages the translation of contract titles and descriptions:

```python
query = {
  "query": {
          "term": {
            "Title (Translation).keyword": "-"
          }
  },
  "size": scroll_size
}
```

> The translation process retrieves documents with untranslated fields, processes them in batches using the Google Translator API, and updates the documents with their translated content.

### Translation Management
The `update_translations.py` and `upload_translations.py` scripts support the translation process:

- Documents are processed in batches to manage API rate limits
- Translation quality is validated using multiple evaluation metrics (METEOR, BLEU, COMET)
- Estimated processing time for complete translation is approximately 2170 hours

## 4. Final Indexing into Clean OpenSearch Layer
Processed and translated data is indexed into the final OpenSearch index (`procure_v4`), which provides the structured data layer for the EU Contract Hub.

### Document Structure
The final index uses a nested document structure to represent complex relationships:

- **Contracting Authority**: Organization issuing the contract
- **Lots**: Individual parts of the contract that can be bid on separately
- **Awarded Contracts**: Outcomes of the procurement process, including winning contractors
- **Procurement Techniques**: Methods used in the procurement process

### Bulk Indexing
The processing pipeline uses the OpenSearch Bulk API for efficient indexing:

```python
actions = [
    {
        "_op_type": "index",
        "_index": index,
        "_id": doc_id,
        **document_body
    }
    for doc_id, document_body in processed_documents
]
helpers.bulk(client, actions)
```

### Index Management
Aliases are created in OpenSearch Dashboards for transparent index updates, allowing new iterations of the data to be prepared while keeping the previous index active.

## 5. Visualization & Dashboard Integration
The final stage involves making the processed data available through OpenSearch Dashboards for visualization and analysis.

### Data Exploration
OpenSearch Dashboards provides several tools for data exploration:

- The Discover Tab for viewing documents
- Visualization tools for creating charts and graphs
- Dashboard capabilities for organizing visualizations

### Integration with Advanced Visualization Tools
For more complex visualizations, such as hierarchical CPV structures, Vega and Vega-Lite are integrated into OpenSearch Dashboards to provide more flexible chart creation.

> The dashboard structure was redesigned based on user feedback to provide a more intuitive experience, with clear links between sections and a guide to help users navigate.

## Pipeline Component Table

| File Name | Function | Pipeline Phase | Source |
|-----------|----------|---------------|--------|
| xml-pipeline.py | Downloads and processes XML notices from TED | Collection & Raw Ingestion | TED XML/eForms |
| csv-pipeline.py | Processes CSV data from TED | Collection & Raw Ingestion | TED CSV |
| statistics-pipeline.py | Processes statistical data from EUROSTAT and OECD | Collection & Raw Ingestion | EUROSTAT/OECD |
| processing-pipeline-xml.py | Extracts and normalizes data from XML notices | Processing & Field Mapping | Raw XML index |
| processing-pipeline-eforms.py | Extracts and normalizes data from eForms notices | Processing & Field Mapping | Raw eForms index |
| translator.py | Manages translation of text fields | Concurrent Translation | Processed index |
| update_translations.py | Updates documents with translated content | Concurrent Translation | Processed index |
| upload_translations.py | Uploads batch translations | Concurrent Translation | Translation files |
| download_query.py | Utility for querying OpenSearch | Data Exploration | Any index |
| index_download_query.py | Downloads data from OpenSearch for external processing | Data Exploration | Any index |


## Pipeline Monitoring and Maintenance
The pipeline includes logging mechanisms to track the processing status and identify errors:

```python
def generate_log(package, doc_id, index, status, error):
    return pd.DataFrame([{
        'package': package,
        '_id': doc_id,
        '_index': index,
        'status': status,
        'error': error,
        'date': dt.now().strftime('%Y-%m-%d %H:%M:%S')
    }])
```

Logs are stored in CSV format for analysis and troubleshooting.

## Related Documentation
- [Data Sources](technical-data)
- [Technical Architecture](technical-architecture)
- [OpenSearch Index Fields](technical-fields)
- [GitHub Repository](https://github.com/procure-project/EU-Contract-Hub) 