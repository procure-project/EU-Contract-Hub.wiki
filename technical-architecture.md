# System Architecture Documentation

## Overview
The EU Contract Hub is a digital statistical tool developed to facilitate the analysis of trends in public procurement, with a special focus on healthcare procurement. The system encompasses the complete data cycle, from the collection of contract information to processing and storage, as well as visualization techniques. The system is designed as a document-oriented storage solution that optimizes navigation on structured and unstructured data, facilitates the creation of data visualizations and their integration into interactive dashboards, and provides strong textual searches of contracts' contents.

### Architecture Principles
- Document-oriented storage to optimize navigation on structured and unstructured data
- Efficient text-based search capabilities
- Interactive data visualization and dashboard integration
- Support for multiple data sources and formats
- Multilingual support through translation services

### Design Decisions
- Selection of OpenSearch as the core architecture for its distributed, non-relational database and search engine capabilities
- Implementation of an Extract-Load-Transform (ELT) data processing pipeline
- Integration of Vega and Vega-Lite for flexible visualization options beyond OpenSearch Dashboards' built-in capabilities
- Docker containerization for deployment and management

### Technology Stack
- Ubuntu 22.04.3 LTS (Server OS)
- Docker for containerization
- OpenSearch as the core database and search engine
- OpenSearch Dashboards for visualization interface
- Python 3.11 for data processing pipelines
- Nginx for reverse proxy and SSL/TLS termination
- Google Translate API for multilingual support

## Infrastructure Layer
### Server Environment
- Ubuntu 22.04.3 LTS operating system
- 100GB storage allocation
- Docker environment for containerization
- Python 3.11 for running processing pipelines and analysis

### Storage Systems
- Volume storage for OpenSearch data persistence
- File storage for processing pipeline code and configuration
- Git-based version control for code management

### Network Architecture
- Nginx reverse proxy for routing and SSL termination
- Port forwarding for access to OpenSearch Dashboards
- Public access via the domain https://procure.linkeddata.es/

## Data Layer
### OpenSearch Cluster
- Single node configuration for the current deployment
- Documents represented as JSON objects
- TF-IDF (Term Frequency-Inverse Document Frequency) based algorithm for document relevance ranking
- Both static and dynamic field indexing supported

### Data Storage
- Document store using JSON format
- Index structure based on contract award notices
- Field specifications either statically pre-defined or dynamically based on incoming document formats
- Alias creation in OpenSearch Dashboards for transparent index updates

### Cache Layer
- Query cache for optimization of repeated searches
- Result cache for frequently accessed data
- Translation cache for processed multilingual content

## Processing Layer
### ETL Services
- Python-based ELT (Extract-Load-Transform) data processing pipeline
- Two-stage process:
  1. Raw data ingestion with minimal filtering and type casting
  2. Processing pipeline with data quality improvements and classification

- Data collectors for TED, OpenTender, and statistical sources
- Transformers for data cleaning, normalization, and enrichment
- Loaders for indexing processed data into OpenSearch

### Translation Engine
- Google Translate API integration for multilingual support
- Translation of contract titles and descriptions into English
- Validation using METEOR, BLEU, and COMET metrics
- Language detection and quality assessment

### Analytics Engine
- Data enrichment with additional statistical information
- Generation of derived attributes based on rules
- Integration of demographic, economic, and healthcare statistics from EUROSTAT and OECD

## Application Layer
### OpenSearch Dashboards
- Visualization components for creating interactive data representations
- Discover Tab for table-like views of indexed documents
- Dashboard Tab for displaying multiple visualizations in an interactive format
- Admin console for system configuration and management

### API Services
- REST endpoints for CRUD operations
- DQL (Discover Query Language) for intuitive text-based queries
- SQL and PPL (Piped Processing Language) support for querying
- opensearch-py Python library for programmatic access

### Web Interface
- Interactive dashboards organized into multiple pages:
  - Landing Page for overall volume and data source information
  - Contract Dashboard for procurement techniques, routes, and procedures
  - Statistics Dashboard for demographic, economic, and healthcare statistics
  - CPV Dashboard for Common Procurement Vocabulary Codes
  - Lot Dashboard for lot-aggregated information
  - Country Cards for country-specific analysis
  - Explore Page for detailed table views
  - Wiki for documentation and guidance

## Security Architecture
### Access Control
- Custom authentication settings with read-only permissions for public users
- Admin user maintained for internal use
- Role-based access control

### Data Protection
- HTTPS for transport security
- Access control based on user roles

## Deployment Architecture
### Container Structure
- Two Docker containers launched using Docker Compose:
  1. OpenSearch container
  2. OpenSearch Dashboards container
- Automatic container restart after server reboot

### Environment Setup
- Production environment accessible at https://procure.linkeddata.es/
- Development setup through Git version control
- Testing environment with local copies of OpenSearch

## Integration Points
### External Systems
- TED (Tenders Electronic Daily) integration for contract data
  - XML legacy data with direct access to full-text descriptions
  - Structured CSV data with lot-level summaries
  - eForms (new XML format) implemented from 2023 onward
- OpenTender connection for supplementary data
- EUROSTAT and OECD for statistical reference data

### Repository Structure
The GitHub repository is organized as follows:

- **data/**: Contains geospatial and statistical data files
  - NUTS region GeoJSON files in different projections
  - Statistical metadata CSV files
  
- **exploratory_data_analysis/**: Contains notebooks and scripts for initial data exploration

- **img/**: Contains image assets 
  - **img/app/**: Icons and images for the frontend/UI
  - **img/wiki/**: Visual assets for documentation
  
- **wiki/**: Project documentation and visuals

- **index_specifications/**: Draft schemas and XML-related mappings for OpenSearch indices

- **pipeline/**: Core data processing scripts
  - `csv-pipeline.py`: Transforms CSV datasets for OpenSearch ingestion
  - `xml-pipeline.py`: XML processing and mapping logic
  - `processing-pipeline-eforms.py`: Pipeline for eForms data transformation
  - `processing-pipeline-xml.py`: General-purpose XML parsing
  - `statistics-pipeline.py`: Prepares statistical datasets
  - `translator.py`: Base translation engine
  - `update_translations.py`: Updates translation mappings
  - `upload_translations.py`: Uploads translated content
  - `download_query.py`: Runs basic queries to fetch data
  - `index_download_query.py`: Retrieves data via optimized queries
  - Various Jupyter notebooks for analysis

- **pipelinepackage/**: A modular Python package supporting pipeline operations

The repository is available at https://github.com/procure-project/EU-Contract-Hub.

## Additional Information
- The system is publicly accessible and designed for both internal project use and open access
- Documentation provided through an integrated wiki
- Data processing pipelines consist of three main Python programs 