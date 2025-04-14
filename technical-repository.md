# Repository Structure Documentation

## Overview
- Repository purpose
- Project scope
- Directory organization
- Development guidelines

## Root Directory Structure
### Core Components
- README.md - Project documentation
- .gitignore - Untracked files configuration
- Environment configuration
- Build settings

## Data Directory (`/data`)
### Geospatial Data
- NUTS_RG_20M_2024_3035.json - EPSG:3035 projection
- NUTS_RG_20M_2024_4326.json - WGS 84 projection
- Update procedures
- Usage guidelines

### Statistical Data
- Statistical_metadata.csv
- Dataset documentation
- Update procedures
- Quality controls

## Analysis Directory (`/exploratory_data_analysis`)
### Notebooks
- Analysis scripts
- Data exploration
- Model testing
- Hypothesis validation

### Documentation
- Analysis methodology
- Results documentation
- Usage guidelines
- Best practices

## Image Assets (`/img`)
### Application Images (`/img/app`)
- UI icons
- Interface assets
- Application graphics
- Brand resources

### Documentation Images (`/img/wiki`)
- Wiki illustrations
- Documentation diagrams
- Visual guides
- Reference images

## Wiki Directory (`/wiki`)
### Documentation
- Technical guides
- User manuals
- Process documentation
- Best practices

### Visual Assets
- Supporting images
- Diagrams
- Charts
- Screenshots

## Index Specifications (`/index_specifications`)
### Schema Definitions
- Draft schemas
- XML mappings
- eForms integration
- Index configurations

### Documentation
- Schema guidelines
- Mapping rules
- Integration guides
- Validation procedures

## Pipeline Directory (`/pipeline`)
### Data Processing Scripts
- csv-pipeline.py - CSV transformation
- xml-pipeline.py - XML processing
- processing-pipeline-eforms.py - eForms handling
- processing-pipeline-xml.py - General XML parsing

### Query Management
- download_query.py - Basic queries
- index_download_query.py - Optimized queries
- modify_OS_mappings.ipynb - Index mapping management

### Translation Tools
- translator.py - Base translation engine
- update_translations.py - Translation updates
- upload_translations.py - Translation deployment

### Analysis Tools
- statistics-pipeline.py - Statistical processing
- value_analysis.ipynb - Procurement analysis

## Pipeline Package (`/pipelinepackage`)
### Module Structure
- Package organization
- Component modules
- Utility functions
- Shared resources

### Configuration
- Package settings
- Dependencies
- Version control
- Build configuration

## Development Tools
### Configuration Files
- Environment setup
- Build configuration
- Test settings
- Deployment configuration

### Quality Assurance
- Testing framework
- Code style guides
- Documentation standards
- Review procedures

## Additional Resources
- Contributing guidelines
- License information
- Support documentation
- Contact information 