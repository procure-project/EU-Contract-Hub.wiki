# Repository Structure Documentation

## Overview
The EU Contract Hub GitHub repository contains all code, configuration, and documentation required to deploy and maintain the public procurement data platform. This document provides a technical overview of the repository structure, with detailed descriptions of the pipeline scripts and deployment instructions.

## Repository Contents

### Top-Level Directories

| Directory/File | Description |
|----------------|-------------|
| `data/` | Contains geospatial and statistical data files |
| `exploratory_data_analysis/` | Notebooks and scripts for data exploration |
| `img/` | Image assets for the application and documentation |
| `wiki/` | Project documentation and visuals |
| `index_specifications/` | Draft schemas and XML mappings for OpenSearch indices |
| `pipeline/` | Core data processing scripts for the ELT pipeline |
| `pipelinepackage/` | Modular Python package supporting pipeline operations |

### Key Data Files

- `data/NUTS_RG_20M_2024_3035.json`: NUTS3 regions in EPSG:3035 projection for cartographic use
- `data/NUTS_RG_20M_2024_4326.json`: NUTS3 regions in EPSG:4326 (WGS 84) projection for web mapping
- `data/Statistical_metadata.csv`: Metadata for statistical datasets used during analysis or transformation

### Documentation Files

The repository includes several documentation files:

- `README.md`: Top-level documentation for repository usage, setup, and contributions
- `.gitignore`: Defines untracked files and directories

## Pipeline Directory

The `pipeline/` directory contains the core scripts that power the EU Contract Hub's ELT (Extract-Load-Transform) pipeline. These scripts are responsible for data collection, processing, translation, and indexing into OpenSearch.

### Pipeline Architecture Overview

The pipeline follows a five-stage ELT process:

1. **Data Collection & Raw Ingestion**: Scripts to fetch and ingest raw data from TED and statistical sources
2. **Processing & Field Mapping**: Transform and normalize data according to the target schema
3. **Translation Processing**: Translate procurement notices to improve accessibility
4. **Indexing**: Load processed data into the final OpenSearch index
5. **Query & Export Tools**: Utilities for data extraction and analysis

### Pipeline Scripts

| Script Name | Purpose | Key Functions | Inputs/Outputs |
|-------------|---------|---------------|----------------|
| `xml-pipeline.py` | Downloads and processes XML notices from TED | `extract_file()`, `format_dict()`, `ted_xml_upload()` | Input: TED XML packages<br>Output: Raw XML index |
| `csv-pipeline.py` | Processes CSV data from TED | Data extraction and transformation | Input: TED CSV dataset<br>Output: CSV data index |
| `statistics-pipeline.py` | Processes statistical data from EUROSTAT and OECD | Data normalization and indexing | Input: CSV statistical files<br>Output: Statistical data index |
| `processing-pipeline-xml.py` | Extracts and normalizes data from XML notices | `extract_notice_data()`, `extract_lots()`, `extract_awarded_contracts()` | Input: Raw XML index<br>Output: Processed contracts |
| `processing-pipeline-eforms.py` | Extracts and normalizes data from eForms notices | Field extraction and mapping | Input: Raw eForms index<br>Output: Processed contracts |
| `translator.py` | Manages translation of text fields | Batch translation processing | Input: Untranslated docs<br>Output: Translated fields |
| `update_translations.py` | Updates documents with translated content | Document update operations | Input: Translations<br>Output: Updated documents |
| `upload_translations.py` | Uploads batch translations | Bulk operations | Input: Translation files<br>Output: Updated index |
| `download_query.py` | Utility for querying OpenSearch | `get_user_query()` | Input: Query JSON<br>Output: CSV export |
| `index_download_query.py` | Downloads data from OpenSearch | Data extraction | Input: Index query<br>Output: Downloaded data |
| `modify_OS_mappings.ipynb` | Edits or refactors OpenSearch index mappings | Schema modification | Input: Index mappings<br>Output: Updated mappings |
| `value_analysis.ipynb` | Exploratory notebook analyzing procurement values | Value analysis | Input: Contract data<br>Output: Analysis results |

### Pipeline Package Modules

The `pipelinepackage/` directory contains reusable modules used by the pipeline scripts:

| Module | Description |
|--------|-------------|
| `extractormodule.py` | Functions for extracting data from OpenSearch |
| `processingmodule.py` | Utilities for data cleaning and transformations |
| `translatormodule.py` | Google Translate API integration for document translation |
| `CPV_Dictionary.csv` | Reference data for Common Procurement Vocabulary codes |

## Deployment Guide

### Server Requirements

- **Operating System**: Ubuntu 22.04.3 LTS
- **Storage**: Minimum 100GB
- **Software Prerequisites**:
  - Docker and Docker Compose
  - Python 3.11
  - Nginx for reverse proxy
  - Git for version control

### Installation Steps

1. **Clone the Repository**
   ```bash
   git clone https://github.com/procure-project/EU-Contract-Hub.git
   cd EU-Contract-Hub
   ```

2. **Configure OpenSearch Environment**
   
   OpenSearch requires two Docker containers:
   
   ```bash
   # Create docker-compose.yml file with OpenSearch and OpenSearch Dashboards configuration
   # Example configuration:
   version: '3'
   services:
     opensearch:
       image: opensearchproject/opensearch:latest
       ports:
         - 9200:9200
       environment:
         - discovery.type=single-node
       volumes:
         - opensearch-data:/usr/share/opensearch/data
       
     opensearch-dashboards:
       image: opensearchproject/opensearch-dashboards:latest
       ports:
         - 5601:5601
       environment:
         - OPENSEARCH_HOSTS=["http://opensearch:9200"]
   
   volumes:
     opensearch-data:
   ```

3. **Launch OpenSearch**
   ```bash
   docker-compose up -d
   ```

4. **Set Up Python Environment**
   ```bash
   # Create and activate virtual environment
   python -m venv venv
   source venv/bin/activate
   
   # Install required packages
   pip install opensearch-py pandas xmltodict wget tqdm google-cloud-translate
   ```

5. **Configure Nginx for External Access**
   
   Create an Nginx configuration to enable access to OpenSearch Dashboards:
   
   ```
   server {
       listen 80;
       server_name your-domain.com;
       
       location / {
           proxy_pass http://localhost:5601;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
       }
   }
   ```
   
   For secure deployment, enable HTTPS using Let's Encrypt or similar service.

### Running the Pipeline

The data pipeline should be executed in the following order:

1. **Data Collection**
   ```bash
   # Collect XML data from TED
   python pipeline/xml-pipeline.py
   
   # Process CSV data
   python pipeline/csv-pipeline.py
   
   # Import statistical data
   python pipeline/statistics-pipeline.py
   ```

2. **Data Processing**
   ```bash
   # Process XML data
   python pipeline/processing-pipeline-xml.py
   
   # Process eForms data
   python pipeline/processing-pipeline-eforms.py
   ```

3. **Translation** (can be run concurrently with other processes)
   ```bash
   # Translate titles and descriptions
   python pipeline/translator.py
   ```

4. **OpenSearch Configuration**
   
   After data ingestion, configure OpenSearch Dashboards with:
   - Index patterns for the created indexes
   - Import dashboard configurations
   - Set up roles and users for access control

### Troubleshooting

- **OpenSearch Connection Issues**: Check Docker container logs and ensure ports are correctly forwarded
- **Data Ingestion Errors**: Check pipeline logs for specific error messages
- **Translation Failures**: Verify Google Translate API credentials and rate limits

## Related Documentation

- [Technical Architecture](technical-architecture)
- [Data Pipeline Documentation](technical-pipeline)
- [OpenSearch Index Fields](technical-fields)
- [Data Sources Documentation](technical-data)

## External Resources

- [OpenSearch Documentation](https://opensearch.org/docs/latest/)
- [Docker Documentation](https://docs.docker.com/)
- [Google Translate API Documentation](https://cloud.google.com/translate/docs) 